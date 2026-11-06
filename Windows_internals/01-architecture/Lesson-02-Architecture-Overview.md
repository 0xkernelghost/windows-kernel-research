# 🏗️ Lesson 02 — Architecture Overview

> 🎯 **Goal:** see the complete Windows structure in layers — from hardware to app — identify where each component runs (ring 0 vs ring 3), and understand the privilege boundaries.

**Mental model:** two execution arenas (ring 3 / ring 0), three doors between them (syscall / interrupt / exception), and a stack of layers from hardware upward — every component has a fixed address in this map.

📌 **Contents:** 1 User vs Kernel · 2 Layers · 3 ReadFile Journey · 4 Isolation · 5 IRQL · 6 WinDbg · 7 Myths · 8 2-D Grid · 9 KPCR/KPRCB · 10 IRQL Scenarios · 11 Build Differences · 12 Offense/Defense · 13 Pitfalls · 14 Code Lab · 15 Implications

---

## ⚔️ 1. User vs Kernel — the fundamental split

```
        ┌─────────────────  ring 3 — USER MODE  ──────────────────┐
        │  minimal privilege · per-process isolated address space │
        │  no privileged instructions (mov cr3, wrmsr, cli/sti,   │
        │  lgdt) · cannot read kernel memory directly             │
        └───────────────────────────┬─────────────────────────────┘
                                ┌───┴────┐
              the ONLY 3 doors: │ syscall│ interrupt │ exception
                                └───┬────┘
        ┌───────────────────────────┴─────────────────────────────┐
        │  ring 0 — KERNEL MODE                                   │
        │  full privilege · sees all physical memory (paging on,  │
        │  Owner flag ignored in supervisor mode)                 │
        │  crash here = BSOD                                      │
        └─────────────────────────────────────────────────────────┘
```

- **User mode (ring 3):** minimal privilege, each process sees its own isolated address space. Cannot execute privileged instructions (`mov cr3`, `wrmsr`, `cli/sti`, `lgdt`) and cannot read kernel memory directly.
- **Kernel mode (ring 0):** full privilege — can do anything. A crash here is a **BSOD**.
- **The only three transitions** from user to kernel: the **`syscall`** instruction (deliberate), an **interrupt** (timer, device, IPI), an **exception** (page fault, `#GP`, divide by zero). Everything else — DLL injection, COM remoting, `ReadProcessMemory` — funnels through one of these three on x64.

> 💡 **Trivia:** x86 rings 1 and 2 were never used by Windows (or most OSes). OS/2 1.x used ring 1 for device drivers. The NT model uses only 0 and 3.

---

## 🥞 2. Layers, bottom to top

![Windows NT — layered architectural view](assets/Lesson-02-layers-overview.svg)

**1. Hardware** — CPU + memory + bus.
- Supported architectures: **x86** (legacy; discontinued in Win 11 24H2 client) · **x64/AMD64** (dominant) · **ARM64** (Surface Pro X, Snapdragon laptops, datacenter) · **ARM64EC** (ARM64 mode running emulated x64 code efficiently, with native FFIs).
- CPU mechanisms NT depends on:

| Mechanism | Role for NT |
|---|---|
| GDT / LDT | segment descriptors (legacy; still used for FS/GS base on x86) |
| IDT | interrupt descriptor table — 256 entries; vectors 0–31 are Intel/AMD-reserved exceptions |
| MSRs | `IA32_LSTAR` = syscall target · `IA32_GS_BASE` = per-CPU data · `IA32_EFER` = feature enable |
| Page tables | PML4 → PDPT → PD → PT (detail in Lesson 04-03) |
| APIC / x2APIC | interrupt controller (HAL accesses via MMIO/MSR) |
| TSC, HPET, ACPI timer | time sources |

**2. HAL — Hardware Abstraction Layer** (`hal.dll`): the **only** kernel module that knows platform-specific details; everything above is generic.
- Typical functions: `HalGetInterruptVector` (IRQ→IDT vector) · `HalAcquireDisplayOwnership` (boot graphics) · `HalRequestSoftwareInterrupt` / `HalRaiseIrql` (IRQL management) · `HalAllocateCommonBuffer` (DMA buffer).
- Historically multiple HALs (`halacpi.dll`, `halapic.dll`, `halmps.dll`...); NT 6+ ships one `hal.dll` that detects the platform at runtime.
- Most drivers never call the HAL directly — they call `Ke*` abstractions which delegate internally.

**3. Microkernel (KE)** — the actually-"kernel" part of ntoskrnl (`nt!Ke*`, `nt!Ki*`):

| Responsibility | Symbols |
|---|---|
| Scheduler / dispatcher | `KiSwapContext`, `KiQuantumEnd`, `KeReadyThread`, `KeWaitForSingleObject` |
| Primitive synchronization | spinlocks (`KeAcquireSpinLock`), `KEVENT`, `KMUTEX`, `KSEMAPHORE`, dispatcher header |
| Trap handling | `KiInterruptDispatch`, `KiPageFault`, `KiSystemCall64`, `KiGeneralProtectionFault` |
| IRQL management | who runs at which IRQL determines what can run |
| Per-CPU state | KPCR (Processor Control Region), KPRCB (Processor Control Block) |
| APCs | Asynchronous Procedure Calls (kernel/user, special/regular) |

**4. Executive** — the layer above the microkernel; NT's "subsystems of functionality", all in ring 0 inside the same ntoskrnl.exe:

| Subsystem | Function | Symbols |
|---|---|---|
| Object Manager | object types and instances | `Ob*` |
| Process Manager | creates processes and threads | `Ps*`, `Psp*` |
| Memory Manager | VAS, paging, working sets | `Mm*`, `Mi*` |
| I/O Manager | drivers, IRPs | `Io*`, `Iop*` |
| Cache Manager | file system cache | `Cc*` |
| Configuration Manager | registry | `Cm*` |
| Security Reference Monitor | tokens, ACLs, access checks | `Se*` |
| Plug and Play Manager | enumerates devices, builds tree | `Pp*` |
| Power Manager | power states, S/D-states | `Po*` |
| ALPC | local communication | `Alpc*`, `NtAlpc*` |
| Executive Support | pool, locks, work items, callbacks | `Ex*` |

**5. Drivers (kernel mode)** — loaded via `IopLoadDriver`:

| Start type | Loaded by / when |
|---|---|
| Boot-start | `winload.efi`, before any subsystem |
| System-start | NT during init phase 1 |
| Auto-start | later, by the SCM |
| Demand-start | on demand |

| Framework | Role |
|---|---|
| WDM | original — you implement `DriverEntry`, `MajorFunction[]` |
| KMDF | abstraction over WDM; COM-like `WDFDEVICE`/`WDFREQUEST` — **recommended for new drivers** |
| UMDF | user-mode version (USB, printer) — safer |
| NDIS | network drivers |
| WFP | Windows Filtering Platform — network filtering above NDIS |

**6. Subsystems (user mode):** **Win32** — the default — composed of `csrss.exe` (Client/Server Runtime Subsystem, one per session) + client DLLs (`kernel32`, `user32`, `gdi32`, `advapi32`) + **`win32k.sys` in the kernel** (windowing, GDI — contradicts the "user-mode subsystem" idea, kept for performance) · **Pico** — lightweight substrate for "Linux on NT" (WSL1) · OS/2 and POSIX — historical, removed.

**7. System processes** — OS pieces, not apps:

| Process | Role |
|---|---|
| Idle (PID 0) | per-CPU pseudo-process — one thread per CPU running `HLT` |
| System (PID 4) | parent of all "pure" kernel threads |
| smss.exe | Session Manager |
| csrss.exe | Win32 subsystem (per session) |
| wininit.exe | parent of services / lsass |
| services.exe | SCM (Service Control Manager) |
| lsass.exe | Local Security Authority Subsystem |
| svchost.exe | host for DLL-based services |
| winlogon.exe | login UI host |
| dwm.exe | Desktop Window Manager |

**8. User apps** — `notepad.exe`, `chrome.exe`, … — where your application lives.

---

## 📞 3. How the hierarchy connects — ReadFile, end to end

```
app: ReadFile(hFile, ...)                        (kernel32 — not user32!)
  1. kernel32!ReadFile      → translate handle, prep args
  2. ntdll!NtReadFile       → stub issues syscall
  3. CPU executes syscall   → MSR_LSTAR → nt!KiSystemCall64
  4. KiSystemCall64         → swapgs, build trap frame
  5. KiSystemServiceStart   → compute SSDT index, dispatch
  6. nt!NtReadFile          → ObReferenceObjectByHandle, build IRP, IoCallDriver
  7. driver chain           → processes the IRP
  8. HAL                    → accesses hardware (NVMe / AHCI controller)
  9. hardware completes     → fires IRQ
 10. nt!KiInterruptDispatch → driver ISR → DPC → IoCompleteRequest
 11. IRP returns up the stack to the caller
 12. NtReadFile returns NTSTATUS → sysret → user mode
 13. ntdll → kernel32 → app
```

> 💡 The whole chain runs in **microseconds** — and every arrow is a choke point: EDRs hook on it, rootkits patch it, PatchGuard verifies it.

---

## 🧱 4. "Why all this?" — robustness through isolation

| Crash | Blast radius | Why |
|---|---|---|
| App crash | only its own process (Process + Object + Memory Manager clean up) | ring 3 isolation |
| Driver crash | **the whole system (BSOD)** | ring 0 = full access — driver development is a discipline of paranoia |
| csrss crash | the whole **session** (forced logoff) | subsystem server owns the session |

---

## 🚦 5. IRQL — the kernel's "hidden ring"

| IRQL | Name | Who runs here |
|---|---|---|
| 0 | PASSIVE_LEVEL | normal threads, page faults OK, blocking OK |
| 1 | APC_LEVEL | APC dispatch, page faults OK, paged pool OK |
| 2 | DISPATCH_LEVEL | DPC, scheduler — **NO blocking, NO paged memory** |
| 3–11 | DIRQL | hardware ISRs (each device has its own DIRQL) |
| 12 | PROFILE_LEVEL | profiler |
| 13 | CLOCK_LEVEL | timer interrupt |
| 14 | IPI_LEVEL | inter-processor interrupts |
| 15 | HIGH_LEVEL | machine check, NMI |

**Critical rules:**

> ⚠️ You cannot lower IRQL below current without `KeLowerIrql`.
> ⚠️ Touching paged memory above DISPATCH_LEVEL = **bug check 0xA (IRQL_NOT_LESS_OR_EQUAL)**.
> ⚠️ A spinlock can only be acquired at ≥ DISPATCH_LEVEL (and raises IRQL to ensure it).
> ⚠️ Waits only work at < DISPATCH_LEVEL. **User mode always runs at PASSIVE_LEVEL.**

**IRQL is software, not hardware** — the detail rarely spelled out:
- The CPU itself only knows **CPL** (rings) and the APIC's **Task Priority Register (TPR)** — `CR8` on x64.
- NT maps its 16 IRQL values onto the TPR's upper four bits. `KeRaiseIrql` writes the new value into `KPCR.Irql`, then writes the matching TPR — a couple of MOVs, race-free (preemption cannot tear it).
- A hardware interrupt whose vector implies a **lower** IRQL is silently **held pending in the APIC** until the TPR drops.
- Any code that touches CR8 directly (legitimately: the HAL's own IRQL helpers) must be coordinated with `KPCR.Irql`, or kernel and APIC disagree about who is masked → subtle **ISR starvation under load**.

**LA57 builds:** when ntoskrnl is built against LA57 paging (5-level page tables, **`ntkrla57.exe`**), the layouts of `_KPCR`, `_KPRCB`, and the trap frame all shift for the wider canonical address range. The loader picks the binary via CPUID at boot — so hard-coded offsets scraped from one machine's PDB may not match an LA57 machine.

> 💡 `dt nt!_KPRCB` in WinDbg against **current symbols** is the only durable reference — never trust a hex offset older than three months.

---

## 🐞 6. Examining this in practice — WinDbg on a kernel VM

```
0: kd> !pcr
    KPCR for Processor 0 at fffff803738f0000:
    Irql:                0000000000000000   ; <--- current IRQL
    IDT:                 fffff80372a96000
    CurrentThread:       ffff860007e08080
    IdleThread:          ffff860007e10180

0: kd> dt nt!_KPRCB ffff860007e0c180
    +0x000 LegacyNumber     : 0x0 ''
    +0x180 CurrentThread    : 0xffff8600`07e08080 _KTHREAD
    +0x188 NextThread       : (null)
    +0x190 IdleThread       : 0xffff8600`07e10180 _KTHREAD

0: kd> lm m nt        ; kernel module range (pdb symbols)
0: kd> lm m hal       ; HAL module range
```

`!pcr` = the per-CPU dashboard (IRQL, IDT/GDT/TSS, threads) · `dt` = typed structure dump — no hex offsets needed · `lm` = which address range belongs to which module.

---

## ❌ 7. Common myths — corrected

- "NT is monolithic" — partially true; Microsoft calls it "modified microkernel" / "hybrid kernel".
- "Linux is monolithic, NT is microkernel" — false oversimplification: **both** keep lots of code in ring 0.
- "win32k.sys is part of the user-mode subsystem" — no; it has been in the kernel since NT 4.
- "The Windows kernel is closed, no way to study it" — false: public symbols, official books, headers (`ntddk.h`), WinDbg — more open than many commercial codebases.
- "NTOSKRNL is a single file" — one file, but **editions**: `ntoskrnl.exe`, `ntkrnlmp.exe` (legacy SMP), `ntkrla57.exe` (LA57 paging); the loader chooses.

---

## 🗺️ 8. The 2-D grid — two syscall paths

The layers list flattens components into a stack; reality is a **2-D grid** — categorised by ring *and* by subsystem:

```mermaid
flowchart TB
    subgraph UM[User Mode - Ring 3]
        APP[Your application .exe]
        K32[kernel32.dll / kernelbase.dll]
        U32[user32.dll / gdi32.dll]
        ADV[advapi32.dll / sechost.dll]
        NTDLL[ntdll.dll - Native API]
        W32U[win32u.dll - win32k stubs]
        CSRSS[csrss.exe - subsystem server]
        SMSS[smss.exe]
        WININIT[wininit.exe / services.exe]
        LSASS[lsass.exe]
    end
    subgraph KM[Kernel Mode - Ring 0]
        NT[ntoskrnl.exe - Executive + microkernel]
        HAL[hal.dll]
        W32K[win32k.sys / win32kbase / win32kfull]
        DRV[Drivers - storport/ndis/etc.]
        CI[ci.dll / skci.dll]
    end
    subgraph HW[Hardware]
        CPU[CPU - rings, MSRs, APIC]
        MEM[Memory + IOMMU]
        DEV[Devices on PCI/PCIe]
    end
    APP --> K32
    APP --> U32
    APP --> ADV
    K32 --> NTDLL
    U32 --> W32U
    ADV --> NTDLL
    NTDLL --> NT
    W32U --> W32K
    NT --> HAL
    W32K --> NT
    NT --> DRV
    DRV --> HAL
    HAL --> CPU
    HAL --> DEV
    NT --> MEM
```

**The asymmetry that matters:**
- `user32/gdi32` → **win32u.dll** → **win32k.sys** = the **Shadow SSDT** path
- `kernel32/advapi32` → **ntdll.dll** → **ntoskrnl.exe** = the normal SSDT path
- The two paths converge only at the hardware. **CSRSS** sits in user mode: it talks to the kernel through normal syscalls and to clients via ALPC.

---

## 🧠 9. KPCR and KPRCB — what's actually in them

Per-CPU bookkeeping NT relies on for almost everything: current thread, current IRQL, DPC queue, ready threads, IDT location, TSS, idle thread. Accessed through the **`gs:`** selector in kernel mode (`fs:` on 32-bit x86): KPCR at `gs:[0]`, KPRCB embedded at **`gs:[0x180]`**.

```
+-------- _KPCR (one per logical processor) ---------+
| 0x000  NtTib                : _NT_TIB              |
| 0x008  GdtBase              : _KGDTENTRY64*        |
| 0x010  TssBase              : _KTSS64*             |
| 0x018  UserRsp              : ULONGLONG  ← where SYSCALL parks user RSP
| 0x020  SelfPcr              : _KPCR*               |
| 0x028  CurrentPrcb          : _KPRCB*              |
| 0x030  LockArray            : _KSPIN_LOCK_QUEUE*   |
| 0x040  IdtBase              : _KIDTENTRY64*        |
| 0x180  Prcb                 : _KPRCB (embedded)    |
+----------------------------------------------------+

+-------- _KPRCB (~12KB on modern Win 11) -----------+
| 0x000   LegacyNumber       : UCHAR                 |
| 0x180   CurrentThread      : _KTHREAD*  (running)  |
| 0x188   NextThread         : _KTHREAD*  (picked)   |
| 0x190   IdleThread         : _KTHREAD*             |
| 0x1a8   KernelStackPointer : ULONGLONG             |
|   ReadyQueue (per-CPU ready threads)            |
|   DpcQueue (deferred procedure calls)           |
|   InterruptObject[] (indexed by vector)         |
|   ProcessorState (cr3, msrs at context switch)  |
|   TimerTable · PrcbLock · IpiFrozen             |
|   PageColor/NodeColor (NUMA node index)         |
+----------------------------------------------------+
```

**Why two structures?** A 1993 choice: KPCR was meant to be small and fast (everything hot in the first cache line at `gs:[0]`); KPRCB holds the bulkier scheduler state. In memory they are **co-located** (KPRCB at +0x180 inside the KPCR allocation) — the distinction is mostly historical. Headers define both types because the API surface that takes one or the other is split.

> ⚠️ Exact offsets shift between Win 10, Win 11, and the LA57 variants — `dt nt!_KPRCB` against current symbols, always.

---

## 🎬 10. IRQL in motion — three scenarios

**Scenario A — a thread calls ReadFile on a synchronous file:**

| Step | IRQL | Why |
|---|---|---|
| User mode, app calls ReadFile | PASSIVE (0) | normal thread |
| Syscall transition into nt!NtReadFile | PASSIVE | KiSystemCall64 raises only briefly during entry |
| IoCallDriver to the disk stack | PASSIVE | running in the caller's thread |
| Driver builds IRP, queues it, KeWaitForSingleObject | PASSIVE | the wait blocks |
| Hardware completes I/O, fires IRQ | **DIRQL (~7)** | ISR runs |
| ISR queues a DPC | DIRQL | ISR still high |
| ISR returns, DPC drained on the way out | **DISPATCH (2)** | DPC fires |
| DPC calls IoCompleteRequest | DISPATCH | completion routines run at DISPATCH |
| Completion APC delivered to caller thread | **APC (1)** | KeInsertQueueApc |
| APC runs, signals event | APC | |
| Thread wakes, returns through KiSystemCall64 | PASSIVE | drops back to user mode |

**Scenario B — a driver acquires a spinlock with another contender:**

| Step | IRQL | Notes |
|---|---|---|
| Driver code at PASSIVE | 0 | normal context |
| `KeAcquireSpinLock(&lock, &old)` | **2 (DISPATCH)** | `old` saves the previous IRQL |
| Critical section runs | 2 | cannot touch paged memory |
| `KeReleaseSpinLock(&lock, old)` | back to 0 | restores |

If the lock is held by another CPU, the contender **spins at DISPATCH — never sleeping, never yielding, just burning cycles**. This is why spinlock-protected regions must be tiny.

**Scenario C — an NMI fires during normal code:**

| Step | IRQL | Notes |
|---|---|---|
| Code running at PASSIVE | 0 | |
| NMI vector fires | **HIGH (15)** | NMI is unmaskable |
| Handler runs at HIGH | 15 | no allocations, no paging — every byte touched must be non-paged |
| Handler returns | back to 0 | |

NMIs serve machine-check exceptions and watchdog timers.

---

## 📊 11. Build differences — Win 10, Win 11, ARM64

| Aspect | Win 10 21H2 x64 | Win 11 22H2 x64 | Win 11 24H2 ARM64 |
|---|---|---|---|
| Default kernel | ntoskrnl.exe | ntoskrnl.exe | ntoskrnl.exe (ARM64 build) |
| LA57 build | optional ntkrla57.exe | optional ntkrla57.exe | n/a |
| KPCR access | gs:[0] | gs:[0] | **TPIDR_EL1** |
| Syscall entry | KiSystemCall64 (MSR_LSTAR) | same + KVAS | SVC #0 exception dispatcher |
| Trap frame size | 0x190 | 0x190 (+CET fields) | 0x230 (ARM64 has more regs) |
| Process struct | _EPROCESS (~3000 bytes) | same, extended | same |
| _KPRCB size | ~9.5KB | ~12KB (XFG fields) | ~10KB |
| Default mitigations | KPTI, RetPoline | KPTI, RetPoline, XFG | Pointer Auth, BTI |
| HVCI default | off (client) | on (client) | on |
| CET shadow stack | optional | default for new processes | n/a (uses PAC) |

**The ARM64 column:** instead of segment registers, ARM64 uses dedicated thread-pointer registers — **`TPIDR_EL1`** for kernel per-CPU data (analogue of `gs:` in kernel x64) and **`TPIDR_EL0`** for the user-mode TEB pointer (analogue of `gs:` in user x64). Same semantics, different access: `MRS Xn, TPIDR_EL1` instead of `mov rax, gs:[0]`.

---

## 🛡️ 12. Detection / offense / defense angles

- **Offense — the three gaps an attacker can hide in:**
  1. **Win32→Native gap** — call the Native API directly, bypass kernel32 hooks
  2. **Native→Kernel gap** — issue syscalls directly without ntdll (the classic **SysWhispers** spot)
  3. **User→Kernel gap** — load an unsigned driver — blocked by **DSE/HVCI**
- **Defense — the kernel has callbacks at every major subsystem:** `PsSetCreateProcessNotifyRoutineEx` (process create) · `PsSetCreateThreadNotifyRoutineEx` (thread create) · `CmRegisterCallbackEx` (registry) · `ObRegisterCallbacks` (handle open/duplicate) · `IoRegisterFsRegistrationChange` (filesystem). They fire **in the kernel on behalf of the calling thread** — un-evadable without kernel code execution of your own.

---

## ⚠️ 13. Common pitfalls

- **`KeGetCurrentIrql` vs `KeGetCurrentProcessorNumber`** — both read from KPCR, but they answer different questions.
- **`KeWaitForSingleObject` at DISPATCH_LEVEL** — the most frequent beginner-driver BSOD: the wait path needs the scheduler, which needs IRQL < DISPATCH.
- **DPCs queued during the ISR are drained on IRQ return** — a slow DPC stalls all higher-IRQL work on that CPU. Production DPCs are microseconds, not milliseconds.
- **Reading `KPRCB.CurrentThread` without raising IRQL** — the thread can be context-switched out between your read and your use of the pointer.
- **Trusting `_EPROCESS` offsets across builds** — the layout changes between build numbers; assume nothing without a PDB lookup.
- **Treating `nt!KeServiceDescriptorTable` as patchable** — PatchGuard checks it; the classic SSDT-hook rootkit died in NT 6.0 for this reason.
- **`KeRaiseIrql(HIGH_LEVEL, ...)` "just to be safe"** — at HIGH_LEVEL you can do nothing; even `DbgPrint` becomes unsafe. The only legitimate caller of HIGH is the NMI/MCE path.

---

## 🧪 14. Code Lab — the two probes

### Probe 1 — the layer map (02_layer_map.cpp)

```cpp
// cl /EHsc /W4 02_layer_map.cpp psapi.lib
//
// PROVES: the architecture diagram is a PHYSICAL layout, not a metaphor.
// Enumerates the DLLs mapped into your own process and groups them by layer:
//   ntdll → Native API · win32u → win32k stubs · kernel32/kernelbase → Win32 core
//   user32/gdi32/imm32 → Win32 GUI · advapi32/sechost → security/SCM
//   wow64*/xtajit* → architecture bridge
//
// Expected on a plain console app:
//   1 Native (ntdll) + 2 Win32 core (kernel32 + kernelbase) + ZERO GUI —
//   user32/win32u load lazily on the first GUI call.
//   Run the same binary under WoW64 → the wow64*.dll bridge appears too.
#include <windows.h>
#include <psapi.h>
#include <cstdio>
#include <cwctype>

// classify: map a DLL name to its architectural layer
static int classify(const wchar_t* name) {
    auto eq = [&](const wchar_t* a){ return _wcsicmp(name, a) == 0; };
    if (eq(L"ntdll.dll"))                                  return 0; // Native
    if (eq(L"win32u.dll"))                                 return 1; // win32k stubs (Win10+)
    if (eq(L"kernel32.dll") || eq(L"kernelbase.dll"))      return 2; // Win32 core
    if (eq(L"user32.dll") || eq(L"gdi32.dll") ||
        eq(L"gdi32full.dll") || eq(L"imm32.dll"))          return 3; // Win32 GUI
    if (eq(L"advapi32.dll") || eq(L"sechost.dll"))         return 4; // security/SCM
    if (eq(L"wow64.dll") || eq(L"wow64cpu.dll") ||
        eq(L"wow64win.dll") || eq(L"xtajit.dll") ||
        eq(L"xtajit64.dll"))                               return 5; // arch bridge
    return -1;                                                        // everything else
}

int wmain(void) {
    HMODULE mods[1024];
    DWORD needed = 0;
    HANDLE me = GetCurrentProcess();
    if (!EnumProcessModules(me, mods, sizeof(mods), &needed)) return 1;

    int counts[6] = {0};
    const wchar_t* labels[6] = {
        L"Native (ntdll)", L"win32k stubs", L"Win32 core",
        L"Win32 GUI", L"Win32 security", L"Arch bridge (WoW64/xtajit)"
    };

    DWORD n = needed / sizeof(HMODULE);
    for (DWORD i = 0; i < n; ++i) {
        wchar_t base[MAX_PATH] = L"";
        GetModuleBaseNameW(me, mods[i], base, MAX_PATH);   // module file name only
        int c = classify(base);
        if (c >= 0) {
            wprintf(L"  %-20ls -> %ls\n", base, labels[c]);
            counts[c]++;
        }
    }
    wprintf(L"\nLayer summary:\n");
    for (int i = 0; i < 6; ++i) wprintf(L"  %-30ls : %d\n", labels[i], counts[i]);
    return 0;
}
```

### Probe 2 — thread state & alertable APCs (02b_thread_state.cpp)

```cpp
// cl /EHsc /W4 02b_thread_state.cpp
//
// PROVES: (1) a thread can be pinned to a CPU via group affinity;
//         (2) user-mode APCs are NOT preemptive — they fire only during an
//             ALERTABLE wait. This is the user-mode mirror of the kernel's
//             "APCs deliver at APC_LEVEL on the way out of a syscall" rule.
//
// Expected: the pin moves the thread to CPU 0; SleepEx returns 192
//           (0xC0 = WAIT_IO_COMPLETION) because the queued APC ran.
#include <windows.h>
#include <cstdio>

static VOID CALLBACK ApcCallback(ULONG_PTR ctx) {
    wprintf(L"  [APC] fired with ctx = %llu\n", (unsigned long long)ctx);
}

int wmain(void) {
    // Where is my thread right now? (group + processor number)
    PROCESSOR_NUMBER pn = {};
    GetCurrentProcessorNumberEx(&pn);
    wprintf(L"Initial CPU: group=%u number=%u\n", pn.Group, pn.Number);

    // Migrate to CPU 0 deliberately — Mask bit 0 = first processor of group 0
    GROUP_AFFINITY ga = {};
    ga.Mask = 1;
    ga.Group = 0;
    SetThreadGroupAffinity(GetCurrentThread(), &ga, NULL);
    GetCurrentProcessorNumberEx(&pn);
    wprintf(L"After affinity pin: group=%u number=%u\n", pn.Group, pn.Number);

    // Queue an APC to ourselves, then enter an ALERTABLE sleep.
    // QueueUserAPC alone does nothing — the APC fires only when the thread
    // enters an alertable wait (SleepEx's TRUE parameter).
    HANDLE self = GetCurrentThread();
    QueueUserAPC(ApcCallback, self, 0x1234);
    wprintf(L"Entering alertable sleep; APC should fire...\n");
    DWORD r = SleepEx(500, TRUE);       // TRUE = alertable
    wprintf(L"SleepEx returned %lu (192 = WAIT_IO_COMPLETION = APC ran)\n", r);

    // Ask the kernel whether this thread has outstanding I/O
    BOOL ioPending = FALSE;
    if (GetThreadIOPendingFlag(self, &ioPending)) {
        wprintf(L"GetThreadIOPendingFlag: %s\n", ioPending ? L"yes" : L"no");
    }
    return 0;
}
```

---

## 🧭 15. Implications for you

- **Win32 devs:** everything from kernel32 eventually calls ntdll — which enables bypasses when needed (e.g., malware avoiding kernel32 imports to hide from IAT-scanning EDRs).
- **Driver devs:** understanding who runs at which IRQL is literally life or death (BSOD).
- **Red team:** the layers show where to attack — DLL hijacking acts in the user-mode loader; SSDT hooking acts in the microkernel; PPL needs a signed driver to bypass.
- **Blue team:** the layers show where to instrument — Sysmon uses a kernel-mode driver + ETW; Defender ATP uses Microsoft-Windows-Threat-Intelligence ETW, kernel callbacks, and ELAM.

**Next: Lesson 03 — API Layers → who calls whom between Win32, Native API, NTOS, and drivers.**
