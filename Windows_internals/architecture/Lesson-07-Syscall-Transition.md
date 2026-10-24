# Lesson 07 — Syscall Transition (User → Kernel on x64)

Understanding the complete lifecycle of a system call on 64-bit Windows: from the `NtClose(handle)` in your process to the kernel executing the handler and returning via `sysret`.

---

## Table of Contents

1. [The Mental Picture](#the-mental-picture)
2. [The ntdll Stub](#the-ntdll-stub)
3. [Finding SSNs Dynamically](#finding-ssns-dynamically)
4. [The syscall Instruction (x64)](#the-syscall-instruction-x64)
5. [KiSystemCall64 — The Handler](#kisystemcall64--the-handler)
6. [KiSystemServiceStart — SSDT Dispatch](#kisystemservicestart--ssdt-dispatch)
7. [KeServiceDescriptorTable](#keservicedescriptortable)
8. [System Service Numbers (SSN)](#system-service-numbers-ssn)
9. [KPTI — Kernel Page Table Isolation](#kpti--kernel-page-table-isolation)
10. [MSR Table — The Syscall ABI](#msr-table--the-syscall-abi)
11. [KPTI Struct — Dual CR3](#kpti-struct--dual-cr3)
12. [sysret — Return to User Mode](#sysret--return-to-user-mode)
13. [Other Kernel Entry Mechanisms](#other-kernel-entry-mechanisms)
14. [ETW Threat Intelligence](#etw-threat-intelligence)
15. [Security Implications](#security-implications)
16. [Worked Example — NtClose(0x1A4)](#worked-example--ntclose0x1a4-from-rip-to-rip)
17. [Code Templates](#code-templates)
18. [WinDbg Commands Reference](#windbg-commands-reference)
19. [Version Differences](#version-differences)
20. [Pitfalls](#pitfalls)

---

## Diagrams

- [Syscall Transition Overview](assets/Lesson-07-syscall-transition.svg) — Complete user→kernel→user flow
- [SSDT Dispatch Flow](assets/Lesson-07-ssdt-dispatch.svg) — How EAX routes through KeServiceDescriptorTable
- [KPTI + MSR ABI](assets/Lesson-07-kpti-msr.svg) — Dual CR3 switching and MSR register layout

---

## The Mental Picture

When user-mode code calls `NtClose(handle)`, the following sequence executes:

1. User mode (CPL=3) executes the `syscall` instruction inside the ntdll stub
2. CPU hardware switches CPL to 0 and jumps to `MSR_LSTAR` → `nt!KiSystemCall64`
3. Kernel saves context (trap frame), dispatches via SSDT, executes `nt!NtClose`
4. Returns via `sysret`, restoring CPL=3

Each of these steps involves registers, MSRs, page table switches, and security boundaries.

---

## The ntdll Stub

Every `Nt*` function exported by `ntdll.dll` is a short stub (approximately 10 bytes of meaningful code). Example for `NtClose` on Windows 11 23H2:

```asm
ntdll!NtClose:
    mov  r10, rcx                ; rcx is clobbered by syscall — save arg1 to r10
    mov  eax, 0Fh                ; SSN = 0x0F (System Service Number for NtClose)
    test byte [7FFE0308h], 1     ; SharedUserData!SystemCall flag
                                 ; bit set = 1 → Hyper-V VBS active → use hypercall
    jne  short alt_path          ; if VBS is active, take alternate path
    syscall                      ; ring 3 → ring 0 transition
    ret                          ; returns here after sysret from kernel
alt_path:
    int  2Eh                     ; legacy IDT-based fallback (never used on modern hw)
    ret
```

### SharedUserData!SystemCall Flag

The `test byte [7FFE0308h], 1` instruction checks a flag installed by Hyper-V when Virtualization-Based Security (VBS) is enabled. Address `0x7FFE0308` is within `SharedUserData` (`KUSER_SHARED_DATA`), which is mapped at a fixed user-mode address in every process. When VBS is active, the syscall is redirected through a Hyper-V hypercall instead of a direct `syscall` instruction.

On hardware without VBS, the flag is 0 and execution falls through to the direct `syscall`.

---

## Finding SSNs Dynamically

### The Classic Pattern

The ntdll stub has a recognizable 8-byte prologue:

```
4C 8B D1    →  mov r10, rcx
B8 NN NN NN NN  →  mov eax, <SSN>
```

### HellsGate / HalosGate / TartarusGate

These are red team techniques for extracting SSNs at runtime:

```c
DWORD GetSyscallNumber(LPCSTR funcName) {
    HMODULE h = GetModuleHandleW(L"ntdll.dll");
    BYTE* fn = (BYTE*)GetProcAddress(h, funcName);
    // Match pattern: 4C 8B D1 B8 NN NN NN NN
    if (fn[0]==0x4C && fn[1]==0x8B && fn[2]==0xD1 && fn[3]==0xB8)
        return *(DWORD*)(fn+4);
    return 0;  // hooked or unrecognized
}
```

**HellsGate** — Parses the stub directly. Fails if the stub is hooked (first bytes overwritten with `jmp`).

**HalosGate** — When the target stub is hooked, examines neighboring stubs (above/below in memory). SSNs are sequential within a version, so the target SSN can be computed by interpolation from an unhooked neighbor.

**TartarusGate** — Extended neighbor scanning in both directions with handling for partial hooks.

### Hook Detection

When an EDR (CrowdStrike, Defender ATP, etc.) hooks a stub, the first bytes are replaced:

```
E9 NN NN NN NN  →  jmp rel32  (redirects to EDR DLL)
```

This replaces the `mov r10, rcx; mov eax, SSN` prologue entirely.

---

## The syscall Instruction (x64)

Defined by AMD. The hardware performs these steps atomically:

| Step | Action | Detail |
|------|--------|--------|
| 1 | CPL ← 0 | Switch to ring 0 |
| 2 | RCX ← current RIP | Save return address |
| 3 | R11 ← current RFLAGS | Save flags |
| 4 | RIP ← MSR_LSTAR | Jump to KiSystemCall64 |
| 5 | CS ← MSR_STAR[63:48] | Kernel code segment, RPL=0 |
| 6 | SS ← MSR_STAR[63:48] + 8 | Kernel stack segment, RPL=0 |
| 7 | RFLAGS &= ~MSR_FMASK | Clear IF, DF, TF (interrupts disabled) |

**Critical:** The `syscall` instruction does **not** switch RSP. You are still on the user stack when `KiSystemCall64` begins. The very first thing the handler does is `swapgs` followed by a manual stack switch.

---

## KiSystemCall64 — The Handler

Annotated pseudo-assembly of the syscall entry point:

```asm
KiSystemCall64:
    swapgs                              ; swap GS.base:
                                        ;   before: GS → TEB (user)
                                        ;   after:  GS → KPCR (kernel)

    mov gs:[KPRCB.UserRsp], rsp         ; save user-mode RSP into KPRCB
    mov rsp, gs:[KTHREAD.InitialStack]  ; load kernel stack pointer
                                        ; (per-thread, from gs:[0x1A8] on Win11)

    ; Build _KTRAP_FRAME on kernel stack:
    push  qword 2Bh                     ; user SS  (0x2B = user data segment)
    push  qword [gs:UserRsp]            ; user RSP (the value we just saved)
    push  r11                           ; RFLAGS   (saved by syscall hardware)
    push  qword 33h                     ; user CS  (0x33 = user code segment 64-bit)
    push  rcx                           ; user RIP (return address, saved by syscall)
    sub   rsp, sizeof(KTRAP_FRAME) - bytes_already_pushed

    ; Save all general-purpose registers into the trap frame
    ; (rax, rbx, rcx, rdx, rsi, rdi, rbp, r8-r15)

    ; KPTI (if active): switch CR3 to kernel page table
    ;   Read current CR3
    ;   Mask out user PCID bits
    ;   Write _KPROCESS.DirectoryTableBase into CR3
    ;   This gives access to full kernel address space

    sti                                 ; re-enable interrupts

    jmp KiSystemServiceStart            ; proceed to SSDT dispatch
```

### Trap Frame Layout

The trap frame constructed by `KiSystemCall64` is deliberately identical in layout to the frame an IDT-based interrupt would produce. This allows the rest of the kernel (structured exception handling, `KeContextFromKframes`, stack unwinding) to treat all ring-0 entries uniformly, whether the entry was via `syscall`, `int 2E`, or a page fault.

### RSP Switch Details

The kernel stack pointer comes from `KPRCB.RspBaseSelf` (kernel mode) and `KTHREAD.InitialStack` (per-thread). The exact offset from GS varies between builds (e.g., `gs:[0x1A8]` on Windows 10 1809 vs. a different offset on Windows 11 23H2). The saved user RSP in the trap frame is the only record of the user-mode call site.

---

## KiSystemServiceStart — SSDT Dispatch

```asm
KiSystemServiceStart:
    ; eax = SSN (System Service Number)
    ; bit 12 determines which table to use

    mov  rdi, rax                       ; preserve SSN

    test eax, 0x1000                    ; check bit 12
    jne  shadow                         ; if set → win32k table
    lea  r10, [nt!KeServiceDescriptorTable]
    jmp  cont
shadow:
    lea  r10, [nt!KeServiceDescriptorTableShadow]
cont:

    and  eax, 0xFFF                     ; mask to 12-bit index

    mov  r11, [r10 + KSTD.Base]         ; r11 = array of function pointers
    mov  rax, [r11 + rax*8]             ; rax = target function address

    ; Check parameter count from Number table
    ; If params > 4: copy args 5+ from user stack via ProbeForRead
    ;   ProbeForRead validates the user pointer
    ;   Invalid pointer → STATUS_ACCESS_VIOLATION (clean return, not crash)

    call rax                            ; invoke nt!NtClose (or target function)

    ; Return value (NTSTATUS) is in RAX
```

### Bit 12 — Normal vs Shadow

- **Bit 12 = 0** → Normal SSDT (`KeServiceDescriptorTable`) — native kernel APIs (`Nt*` of ntoskrnl)
- **Bit 12 = 1** → Shadow SSDT (`KeServiceDescriptorTableShadow`) — includes win32k.sys GUI syscalls

GUI threads (those that have previously called into win32k) have `KTHREAD.ServiceTable` pointing to `KeServiceDescriptorTableShadow`. Non-GUI threads point to `KeServiceDescriptorTable`.

### Argument Handling

Arguments 1–4 travel in registers (R10/RCX, RDX, R8, R9) and require no copy. Arguments 5 and above reside on the user-mode stack and must be copied to the kernel stack. The copy uses `ProbeForRead` with `PreviousMode == UserMode`, which throws `STATUS_ACCESS_VIOLATION` if the user pointer is invalid. The exception is caught by `try/except` around `KiSystemServiceHandler` and returned as the syscall's NTSTATUS. This is a clean error propagation, not a kernel crash.

---

## KeServiceDescriptorTable

### Structure Layout

```c
typedef struct _KSERVICE_TABLE_DESCRIPTOR {
    ULONG_PTR* Base;        // Array of function pointers (PVOIDs)
    ULONG_PTR* Count;       // Debug-only count (NULL in retail builds)
    ULONG_PTR  Limit;       // Number of entries in the table
    UCHAR*     Number;      // Array of parameter counts (each * 4 = bytes)
} KSERVICE_TABLE_DESCRIPTOR;
```

### Field Details

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| +0x00 | 8 | Base | Pointer to array of function pointers |
| +0x08 | 8 | Count | Optional debug count (NULL in retail) |
| +0x10 | 8 | Limit | Number of SSNs in table (~0x21F on Win 11 23H2) |
| +0x18 | 8 | Number | Pointer to array of UCHAR parameter counts |

### Table Instances

```c
KSERVICE_TABLE_DESCRIPTOR KeServiceDescriptorTable[2];
//   [0] = Normal (Nt* APIs from ntoskrnl)      ~544 entries
//   [1] = (empty on x64)

KSERVICE_TABLE_DESCRIPTOR KeServiceDescriptorTableShadow[4];
//   [0] = Normal (same as above)
//   [1] = win32k (filled when win32k.sys loads) ~1880 entries
//   [2] = (reserved / future)
//   [3] = (reserved / future)
```

On Windows 11 23H2:
- `KeServiceDescriptorTable[0].Base` → ~544 native API function pointers
- `KeServiceDescriptorTableShadow[1].Base` → ~1880 win32k function pointers

The total count grows by a handful per Windows release as new syscalls are added.

---

## System Service Numbers (SSN)

SSNs are assigned in alphabetical order within each category (Native API, win32k) per Windows version. They are stable within a major release but shift between releases.

### SSN Examples (Always Verify at Runtime!)

| Function | Win 7 SP1 | Win 10 1809 | Win 11 23H2 |
|----------|-----------|-------------|-------------|
| NtClose | 0x000C | 0x000F | 0x000F |
| NtOpenProcess | 0x0023 | 0x0026 | 0x0026 |
| NtCreateFile | 0x0042 | 0x0055 | 0x0055 |
| NtReadFile | 0x0006 | 0x0006 | 0x0006 |
| NtWriteFile | 0x0008 | 0x0008 | 0x0008 |

Reference: [j00ru/windows-syscalls](https://github.com/j00ru/windows-syscalls) — exhaustive table of SSNs across all Windows versions.

---

## KPTI — Kernel Page Table Isolation

### Meltdown Mitigation

To mitigate Meltdown (CVE-2017-5754), Windows implements KPTI: each process has two CR3 values — a "user" CR3 (with kernel pages unmapped or minimally mapped) and a "kernel" CR3 (full mappings).

### How It Works

1. In user mode: CR3 = `UserDirectoryTableBase` — kernel pages are inaccessible
2. On `syscall` entry: `KiSystemCall64` switches CR3 to `DirectoryTableBase` (kernel page table)
3. On `sysret` exit: CR3 switches back to `UserDirectoryTableBase`

### Performance Cost

| Configuration | Extra Cost per Syscall |
|--------------|----------------------|
| No KPTI | 0 cycles |
| KPTI without PCID | ~300 cycles (full TLB flush both ways) |
| KPTI with PCID + INVPCID | ~30 cycles (selective TLB invalidation) |

PCID (Process-Context Identifier) tags TLB entries so that switching CR3 does not flush entries belonging to a different PCID. The `INVPCID` instruction provides fine-grained TLB invalidation.

### Verification

```powershell
# Check if KPTI is active
PS> Get-SpeculationControlSettings
# Or via systeminfo
PS> systeminfo | Select-String "Hyper-V"
```

---

## MSR Table — The Syscall ABI

These Model-Specific Registers are configured at boot by `KiInitializeBootStructures`:

| MSR | Address | Set By | Purpose |
|-----|---------|--------|---------|
| IA32_STAR | 0xC0000081 | KiInitializeBootStructures | CS/SS encoding for syscall/sysret (high 32 bits) |
| IA32_LSTAR | 0xC0000082 | KiInitializeBootStructures | RIP target → `nt!KiSystemCall64` |
| IA32_CSTAR | 0xC0000083 | (unused on Windows) | Would be 32-bit compat syscall handler |
| IA32_FMASK | 0xC0000084 | KiInitializeBootStructures | RFLAGS mask cleared on syscall (IF, DF, TF) |
| IA32_KERNEL_GS_BASE | 0xC0000102 | Per-LP at boot | Kernel GS staged for `swapgs` |
| IA32_GS_BASE | 0xC0000101 | swapgs source | Current GS base (TEB in user, KPCR in kernel) |

### Segment Selector Encoding in IA32_STAR

```
On syscall:
  CS = STAR[63:48]       → kernel code segment
  SS = STAR[63:48] + 8   → kernel stack segment

On sysret:
  CS = STAR[63:48] + 16  → user code segment
  SS = STAR[63:48] + 24  → user stack segment
```

The hardware performs no stack switch — the OS must do it manually via `swapgs` and reading the kernel RSP from `gs:[offset]`.

---

## KPTI Struct — Dual CR3

KPTI adds a second CR3 value per process, stored in `_KPROCESS`:

| Offset | Field | Description |
|--------|-------|-------------|
| +0x028 | DirectoryTableBase | Kernel CR3 — full kernel mappings |
| +0x388 | UserDirectoryTableBase | User CR3 — minimal kernel mappings (just trampoline) |

### CR3 Switch Mechanism

`KiSystemCall64`'s "switch CR3 to kernel" step reads `_KTHREAD.Process.DirectoryTableBase` (or a per-thread cache) and writes it to CR3. `sysret` reverses the operation, writing `UserDirectoryTableBase` before `sysretq`.

With PCID support, CR3 writes do not flush TLB entries tagged with a different PCID. Net effect: ~30 extra cycles for the CR3 switch on a PCID-capable CPU vs. ~300 cycles on a non-PCID CPU where the full TLB flushes both ways.

---

## sysret — Return to User Mode

```asm
KiSystemServiceExit:
    ; restore all non-volatile registers from trap frame

    ; KPTI: switch CR3 to user page table
    ;   Write UserDirectoryTableBase into CR3

    swapgs                               ; restore GS: KPCR → TEB

    sysretq                              ; hardware performs:
                                         ;   CPL ← 3
                                         ;   RIP ← RCX  (saved return address)
                                         ;   RFLAGS ← R11  (saved flags)
                                         ;   CS ← STAR[63:48] + 16  (user CS)
                                         ;   SS ← STAR[63:48] + 24  (user SS)
```

After `sysretq`, execution resumes at the instruction immediately following `syscall` in the ntdll stub (the `ret` instruction), which returns to the original caller.

---

## Other Kernel Entry Mechanisms

| Mechanism | Instruction | Use Case |
|-----------|------------|----------|
| syscall | `syscall` | Standard x64 syscall (current) |
| int 2E | `int 0x2E` | Legacy IDT-based syscall (NT 4, Win 2000) |
| sysenter | `sysenter` | x86 32-bit fast syscall (WinXP+, Pentium II) |
| Interrupt | IDT vector | Timer, device IRQ, IPI |
| Exception | IDT vector | Page fault, divide-by-zero, #GP |
| SVC #0 | ARM64 | Supervisor call on ARM64 Windows |

On x64, `int 0x2E` still works (the IDT entry is wired to `KiSystemCall64`) but performs an extra register-save sequence and is measurably slower. Modern code should always use `syscall`.

---

## ETW Threat Intelligence

### Provider Details

| Provider | GUID | What It Logs |
|----------|------|-------------|
| Microsoft-Windows-Threat-Intelligence | `{F4E1897C-BB5D-5668-F1D8-040F4D8DD344}` | Sensitive syscalls (PsCreate, ImageLoad, RWX changes) |
| Microsoft-Windows-Kernel-Process | `{22FB2CD6-0E7B-422B-A0C7-2FAD1FD0E716}` | Process/thread/image events |
| Microsoft-Windows-Kernel-Audit-API-Calls | `{E02A841C-75A3-4FA7-AFC8-AE09CF9B7F23}` | OpenProcess, OpenThread (audit subset) |
| Microsoft-Windows-Kernel-General | `{A68CA8B7-004F-D7B6-A698-07E2DE0F1F5D}` | KernelGeneral subsystem events |

### ETW TI Access Restriction

ETW Threat Intelligence is PPL-restricted (Protected Process Light). Only processes with `PsProtectedSignerAntimalware` can enable it. This is why EDR drivers must register as ELAM and load early enough to claim PPL status.

### Kernel-Side Logging

The logging functions are `EtwTiLogXxx` in ntoskrnl. These fire on the kernel side of the syscall path, meaning they cannot be bypassed by user-mode techniques like direct syscalls or ntdll unhooking.

---

## Security Implications

### Offense — Direct Syscalls

Calling `syscall` directly from user code (without going through ntdll) bypasses user-mode hooks installed by EDR/AV products:

```asm
; Direct syscall stub — bypasses ntdll hooks
my_NtClose:
    mov  r10, rcx        ; MUST preserve arg1 in r10
    mov  eax, 0Fh        ; SSN for NtClose (VERSION-SPECIFIC!)
    syscall              ; direct ring transition
    ret
```

Tools using this technique:
- **SysWhispers** (and variants 2/3) — compile-time SSN tables per version
- **HellsGate** family — runtime SSN extraction
- **Donut**, **Cobalt Strike BOFs** — shellcode with embedded direct syscalls

**Problem:** SSN changes between versions. Hardcoding is fragile.

### Defense — Detection Methods

1. **ETW TI** — Kernel-side event logging that cannot be bypassed by user-mode hooks
2. **RIP validation** — EDR checks that the RIP issuing `syscall` is inside `ntdll!.text`. Direct syscall from any other module = anomaly
3. **KiSystemServiceStartCallback** (Win 11+) — Kernel callback invoked before dispatch; EDR can intercept and inspect
4. **CFG/XFG** — Control Flow Guard on `KeServiceDescriptorTable.Base` callers; raw syscall stubs without valid XFG signatures can trip this

---

## Worked Example — NtClose(0x1A4) from RIP to RIP

A step-by-step trace of `NtClose` closing handle `0x1A4` on Windows 11 23H2:

| Step | Mode | RIP | Action |
|------|------|-----|--------|
| 1 | Ring 3 | 0x7FFE0B12_3050 | `mov r10, rcx` (rcx = 0x1A4) |
| 2 | Ring 3 | 0x7FFE0B12_3053 | `mov eax, 0xF` (SSN for NtClose) |
| 3 | Ring 3 | 0x7FFE0B12_3058 | `test byte [7FFE0308h], 1` |
| 4 | Ring 3 | 0x7FFE0B12_305F | `jne` not taken (VBS off) |
| 5 | Ring 3→0 | 0x7FFE0B12_3061 | `syscall` — CPL flips to 0 |
| 6 | Ring 0 | KiSystemCall64 | `swapgs` — GS.base → KPCR |
| 7 | Ring 0 | KiSystemCall64+0x3 | `mov gs:[0x10], rsp` — save user RSP |
| 8 | Ring 0 | KiSystemCall64+0xB | `mov rsp, gs:[0x1A8]` — load kernel RSP |
| 9 | Ring 0 | (next 16 instrs) | Build `_KTRAP_FRAME` on kernel stack |
| 10 | Ring 0 | KiSystemServiceStart | `eax = 0xF`, mask with `0xFFF` |
| 11 | Ring 0 | (same) | `rax = Base[0xF*8] = &nt!NtClose` |
| 12 | Ring 0 | (same) | Param count for SSN 0xF = 4 bytes → no stack copy |
| 13 | Ring 0 | call rax | Enter `nt!NtClose` |
| 14 | Ring 0 | NtClose+0 | Build `OBJECT_HANDLE_INFORMATION` from handle table |
| 15 | Ring 0 | ObCloseHandleTableEntry | Walk handle table; call type's CloseProcedure |
| 16 | Ring 0 | ExpReleaseHandleTableEntry | Clear slot, free fast-ref bits |
| 17 | Ring 0 | ret from NtClose | `rax = STATUS_SUCCESS (0)` |
| 18 | Ring 0 | KiSystemServiceExit | Restore regs, `swapgs` again |
| 19 | Ring 0→3 | sysretq | CPL → 3, RIP ← saved RCX, RFLAGS ← saved R11 |
| 20 | Ring 3 | 0x7FFE0B12_3063 | `ret` to caller of NtClose |

### Timing Breakdown

Total time on modern hardware: ~250–400 ns. Component breakdown:
- KTRAP_FRAME build: ~80 ns
- Handle table walk: ~60 ns
- CR3 switch (if KPTI): ~150 ns
- Pipeline overhead (privilege transitions): remainder

---

## Code Templates

### Template A — Syscall Stub Dump and SSN Extractor

```cpp
// cl /EHsc /W4 07_syscall_stub_dump.cpp
#include <windows.h>
#include <cstdio>

int wmain(void) {
    HMODULE h = GetModuleHandleW(L"ntdll.dll");
    if (!h) return 1;
    BYTE* fn = reinterpret_cast<BYTE*>(GetProcAddress(h, "NtClose"));
    if (!fn) return 1;

    wprintf(L"ntdll!NtClose @ %p\n", fn);
    wprintf(L"  bytes: ");
    for (int i = 0; i < 16; ++i) wprintf(L"%02X ", fn[i]);
    wprintf(L"\n");

    // Classic prologue: 4C 8B D1 B8 (mov r10,rcx; mov eax, SSN)
    if (fn[0] == 0x4C && fn[1] == 0x8B && fn[2] == 0xD1 && fn[3] == 0xB8) {
        DWORD ssn = *reinterpret_cast<DWORD*>(fn + 4);
        wprintf(L"  decoded: mov r10, rcx ; mov eax, 0x%X (SSN)\n", ssn);
        BYTE* p = fn + 8;
        if (p[0] == 0x0F && p[1] == 0x05) {
            wprintf(L"  next: syscall (direct, no VBS redirection)\n");
        } else if (p[0] == 0xF6 && p[1] == 0x04 && p[2] == 0x25) {
            wprintf(L"  next: test SharedUserData!SystemCall (VBS-aware path)\n");
        } else {
            wprintf(L"  next: unrecognized (modern Win11 trampoline?)\n");
        }
    } else if (fn[0] == 0xE9) {
        DWORD rel = *reinterpret_cast<DWORD*>(fn + 1);
        BYTE* tgt = fn + 5 + static_cast<int32_t>(rel);
        wprintf(L"  HOOKED: jmp rel32 -> %p (EDR/AV inline hook)\n", tgt);
    } else {
        wprintf(L"  prologue does not match any known shape\n");
    }
    return 0;
}
```

### Template B — Syscall Cost Benchmark

```cpp
// cl /EHsc /W4 07b_syscall_cost.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <intrin.h>
#include <cstdio>

extern "C" NTSTATUS NTAPI NtClose(HANDLE);

__declspec(noinline) static int EmptyFn(int x) { return x + 1; }

static unsigned __int64 Rdtscp(void) {
    unsigned int aux;
    return __rdtscp(&aux);
}

int wmain(void) {
    SetProcessAffinityMask(GetCurrentProcess(), 1);
    SetThreadAffinityMask(GetCurrentThread(), 1);
    Sleep(10);

    const int N = 1000000;

    unsigned __int64 t0 = Rdtscp();
    int sum = 0;
    for (int i = 0; i < N; ++i) sum += EmptyFn(i);
    unsigned __int64 t1 = Rdtscp();
    unsigned __int64 fnCycles = t1 - t0;

    t0 = Rdtscp();
    for (int i = 0; i < N; ++i) {
        (void)NtClose(reinterpret_cast<HANDLE>(0xDEADBEEFDEADBEEFULL));
    }
    t1 = Rdtscp();
    unsigned __int64 syscallCycles = t1 - t0;

    wprintf(L"Iterations: %d (pinned to LP0)\n", N);
    wprintf(L"EmptyFn:    %.1f cycles/call  (sum=%d)\n",
            (double)fnCycles / N, sum);
    wprintf(L"NtClose:    %.1f cycles/call  (syscall round-trip)\n",
            (double)syscallCycles / N);
    wprintf(L"Ratio:      %.1fx\n",
            (double)syscallCycles / (double)fnCycles);
    return 0;
}
```

### Template C — Generic SSN Resolver (Multi-Function)

```cpp
// Additional template: resolve SSN for any Nt* function at runtime
#include <windows.h>
#include <cstdio>

struct SyscallInfo {
    DWORD  ssn;
    BOOL   hooked;
    PVOID  hookTarget;
};

BOOL ResolveSyscall(LPCSTR funcName, SyscallInfo* info) {
    HMODULE h = GetModuleHandleW(L"ntdll.dll");
    if (!h) return FALSE;
    BYTE* fn = (BYTE*)GetProcAddress(h, funcName);
    if (!fn) return FALSE;

    ZeroMemory(info, sizeof(*info));

    // Check for inline hook (E9 = jmp rel32)
    if (fn[0] == 0xE9) {
        info->hooked = TRUE;
        DWORD rel = *(DWORD*)(fn + 1);
        info->hookTarget = fn + 5 + (int32_t)rel;
        // Attempt HalosGate: check neighbors
        for (int delta = 1; delta < 32; ++delta) {
            // Check stub above (lower address = lower SSN)
            BYTE* up = fn - (delta * 32);  // approximate stub spacing
            if (up[0] == 0x4C && up[1] == 0x8B && up[2] == 0xD1 && up[3] == 0xB8) {
                info->ssn = *(DWORD*)(up + 4) + delta;
                return TRUE;
            }
            // Check stub below
            BYTE* dn = fn + (delta * 32);
            if (dn[0] == 0x4C && dn[1] == 0x8B && dn[2] == 0xD1 && dn[3] == 0xB8) {
                info->ssn = *(DWORD*)(dn + 4) - delta;
                return TRUE;
            }
        }
        return FALSE;  // Could not resolve via neighbors
    }

    // Classic prologue
    if (fn[0] == 0x4C && fn[1] == 0x8B && fn[2] == 0xD1 && fn[3] == 0xB8) {
        info->ssn = *(DWORD*)(fn + 4);
        info->hooked = FALSE;
        return TRUE;
    }

    return FALSE;
}

int wmain(void) {
    const char* funcs[] = {
        "NtClose", "NtOpenProcess", "NtCreateFile",
        "NtReadFile", "NtWriteFile", "NtAllocateVirtualMemory"
    };
    for (auto f : funcs) {
        SyscallInfo si;
        if (ResolveSyscall(f, &si)) {
            wprintf(L"%-30S  SSN=0x%04X  %s\n", f, si.ssn,
                    si.hooked ? L"[HOOKED]" : L"[clean]");
        } else {
            wprintf(L"%-30S  FAILED to resolve\n", f);
        }
    }
    return 0;
}
```

### Template D — WinDbg SSDT Walker Script

```
$$ WinDbg script: walk SSDT and dump first N entries with names
$$ Usage: $$>a< ssdt_walk.wds N

r @$t0 = poi(nt!KeServiceDescriptorTable)        $$ Base pointer
r @$t1 = poi(nt!KeServiceDescriptorTable + 0x10)  $$ Limit
r @$t2 = 0                                        $$ counter

.printf "SSDT Base = %p, Limit = %d\n", @$t0, @$t1

.while (@$t2 < @$t1) {
    r @$t3 = poi(@$t0 + @$t2 * 8)
    .printf "SSN[0x%03X] = %p  ", @$t2, @$t3
    ln @$t3
    r @$t2 = @$t2 + 1
    .if (@$t2 >= ${$arg1}) { .break }
}
```

---

## WinDbg Commands Reference

### MSR and LSTAR

```
0: kd> rdmsr c0000082                    ; Read LSTAR (syscall target)
msr[c0000082] = fffff803`72b56500

0: kd> ln fffff803`72b56500              ; Resolve to symbol
(fffff803`72b56500)   nt!KiSystemCall64

0: kd> rdmsr c0000081                    ; Read STAR (CS/SS encoding)
0: kd> rdmsr c0000084                    ; Read FMASK
0: kd> rdmsr c0000102                    ; Read KERNEL_GS_BASE
```

### Disassemble KiSystemCall64

```
0: kd> u nt!KiSystemCall64 L20           ; First 32 instructions
nt!KiSystemCall64:
fffff803`72b56500  swapgs
fffff803`72b56503  mov     gs:[10h],rsp
...
```

### SSDT Inspection

```
0: kd> dx -r1 (*((nt!_KSERVICE_TABLE_DESCRIPTOR*)&nt!KeServiceDescriptorTable))
+0x000 Base             : 0xfffff80372a01000
+0x008 Count            : 0x0
+0x010 Limit            : 0x21f
+0x018 Number           : 0xfffff80372a02100

0: kd> dq poi(nt!KeServiceDescriptorTable) L8      ; First 8 SSDT entries
0: kd> ln poi(poi(nt!KeServiceDescriptorTable) + 0xF * 8)   ; SSN 0xF → NtClose
```

### KPTI and CR3

```
0: kd> dt nt!_KPROCESS DirectoryTableBase UserDirectoryTableBase @$proc
   +0x028 DirectoryTableBase       : 0x1aa000
   +0x388 UserDirectoryTableBase   : 0x1ab000

0: kd> r cr3                             ; Current CR3 value
0: kd> !pte <address>                    ; Check page table entry
```

### GS Base and KPCR

```
0: kd> rdmsr c0000101                    ; Current GS base
0: kd> rdmsr c0000102                    ; Kernel GS base (for swapgs)
0: kd> !pcr                              ; Dump current KPCR
0: kd> dt nt!_KPCR @$pcr                 ; Full KPCR struct
```

### Hook Detection

```
0: kd> u ntdll!NtClose L5                ; Check if stub is hooked
;; If first byte is E9 (jmp) instead of 4C (mov r10,rcx) → hooked

0: kd> !chkimg ntdll                     ; Compare ntdll on disk vs in memory
;; Reports any patches (inline hooks)
```

---

## Version Differences

| Release | Syscall Path Change |
|---------|-------------------|
| NT 3.1–4 | `int 2E` (interrupt) on x86; no `syscall` instruction |
| NT 5.0 / Win 2000 | `int 2E` still; kernel beginning to optimize entry |
| Windows XP | `sysenter` introduced on x86 (Pentium II+); MSRs `SYSENTER_*` |
| WinXP-64 / Server 2003 x64 | `syscall` on x64; `KiSystemCall64` written from scratch |
| Windows Vista | Added `KiServiceLinkage` for FsRtl/Cc-style call indirection |
| Windows 7 | Hardened parameter count checking |
| Windows 8 | Win32k filter introduced (per-process syscall masking) |
| Windows 10 1507 | XFG groundwork; CFG on `KeServiceDescriptorTable.Base` callers |
| Windows 10 1809 | KPTI mitigations matured |
| Windows 11 21H2 | `SharedUserData!SystemCall` flag path for VBS |
| Windows 11 22H2 | CET shadow stack on syscall path |
| Windows 11 24H2 | Faster trampoline; reduced cycle count on Intel meltdown-fixed cores |

---

## Pitfalls

1. **Hardcoding SSNs in tooling.** SSNs are stable within a major release but shift on cumulative updates as new syscalls are added. Always resolve at runtime by parsing ntdll's exported stubs or using phnt headers.

2. **Reading registers after syscall and assuming they survive.** RCX and R11 are clobbered by `syscall` (used for saved RIP and RFLAGS). Compilers know this; hand-written stubs must not rely on RCX/R11 surviving.

3. **Calling syscalls from a CFG-protected indirect call site.** XFG on Windows 11 checks the type signature of the call target. A raw syscall from a generic function pointer can trip this. The ntdll stubs are explicitly XFG-valid; custom stubs must claim a valid signature.

4. **Forgetting that KiSystemServiceStart arg-copy only copies args 5+.** Arguments 1–4 ride in registers. If your stub passes them wrong, you get garbage on the kernel side but no probe error.

5. **Direct syscall stubs that omit `mov r10, rcx`.** The kernel reads argument 1 from R10, not RCX. Forgetting this instruction means arg1 is whatever R10 happened to contain — usually garbage. This is the most common shellcode bug reported by bounty researchers.

6. **Using `int 0x2E` on x64.** The IDT entry still exists and routes to `KiSystemCall64`, but the legacy path performs an extra register-save sequence and is measurably slower. Always use `syscall` on x64.

7. **Misinterpreting STATUS_ACCESS_VIOLATION from ProbeForRead.** When a user pointer is invalid, the probe throws inside the kernel, caught by `try/except` around `KiSystemServiceHandler`, and returns `0xC0000005` as the syscall's return code. This is clean error propagation, not a kernel crash.

---

*Assets: [syscall-transition.svg](assets/Lesson-07-syscall-transition.svg) · [ssdt-dispatch.svg](assets/Lesson-07-ssdt-dispatch.svg) · [kpti-msr.svg](assets/Lesson-07-kpti-msr.svg)*
