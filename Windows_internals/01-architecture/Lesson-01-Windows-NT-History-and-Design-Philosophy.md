# 🏛️ Lesson 01 — Windows NT History & Design Philosophy

> 🎯 **Goal:** know where NT came from (VMS / RSX-11M / Mach), the founding design decisions, and why they still show up in `ntoskrnl.exe` today.

**Mental model:** NT was never an experiment that survived — it is a 1989 design by DEC veterans, ported to commodity hardware, that everything since has been built **on top of**.

📌 **Contents:** 1 Why History · 2 Lineage · 3 Design Goals · 4 NT vs Unix · 5 Hybrid Kernel · 6 Subsystems · 7 Timeline · 8 Prefixes · 9 Nt vs Zw · 10 Version Truth · 11 Legacy Quirks · 12 LoadLibrary Example · 13 Dead Branches · 14 Pitfalls · 15 Security Angle · 16 Code Lab · 17 Takeaways

---

## 🕰️ 1. Why history matters

- OS engineering is **cumulative** — old decisions stay alive in current code.
- NT was designed (1988–1993) by people from **DEC**, so its DNA is VMS, not Unix.
- Examples: `_EPROCESS.ActiveProcessLinks` exists because VMS's Process Manager kept similar lists · `Nt*/Zw*` make sense only with the Mach heritage in mind · "is Win32 just a subsystem?" is answerable only because NT 3.1 shipped with **three** subsystems (Win32, POSIX, OS/2).
- Many "weird" Windows decisions are not bugs — they are **rational compromises from a different era**: the process primary token being modifiable only with `SeTcbPrivilege` is a 1993, multi-user-VMS-server decision; handles being opaque (not POSIX sequential integers) is the same vintage.

---

## 🧬 2. The lineage — David Cutler

```
RSX-11M (PDP-11, ~1972) ──┐
VMS (VAX, 1977) ──────────┤── David Cutler ──► Windows NT 3.1 (1993)
PRISM/MICA (DEC, ~1988) ──┘                          │
                                                     ▼
              NT 3.5 → 4.0 → 2000 → XP → 2003 → Vista → 7 → 8 → 8.1 → 10 → 11
```

- Cutler — chief architect of RSX-11M, VMS, and MICA — was hired by Microsoft in **1988** and brought ~20 DEC engineers.
- The project's internal name was **"OS/2 NT"** (Cutler was originally hired to build the next OS/2 with IBM); after the split it became Windows NT and the OS/2 subsystem survived only for compatibility.
- **"NT" comes from N-Ten** — the codename of the MIPS R4000 simulator used for the initial boot — *not* from "New Technology".

**What each ancestor contributed to today's kernel:**

| Ancestor | Year | NT artifact today | Why it survived |
|---|---|---|---|
| RSX-11M `$QIO` async I/O | 1972 | `NtReadFile`/`NtWriteFile` + `IO_STATUS_BLOCK` + APC completion | first-class async I/O was non-negotiable for a server OS |
| RSX-11M `$DIR` directives | 1972 | Native API `Nt*` model | "syscall as call to a runtime routine" |
| VMS AST (Async System Traps) | 1977 | APCs (`KeInsertQueueApc`, `KAPC`) | cheaper than signals, more flexible than Unix |
| VMS IPL (Interrupt Priority Levels) | 1977 | IRQLs 0–15 + `KeRaiseIrql`/`KeLowerIrql` | avoids spinlock reentrancy without globally disabling interrupts |
| VMS object names / `\` namespace | 1977 | Object Manager namespace (`\Device`, `\??`, `\BaseNamedObjects`) | decouples names from the filesystem; symbolic links across types |
| VMS logical names | 1977 | DOS device map (`\??`), per-session namespaces | per-process / per-session name overrides |
| VMS Process Privileges | 1977 | LUID-backed privileges (`SeDebugPrivilege`…) on tokens | capability-style rights orthogonal to user ID |
| VMS event flag clusters | 1977 | `KEVENT`, `KSEMAPHORE`, dispatcher header | the "wait on dispatcher object" mechanism is literally VMS |
| Mach ports | 1985 | ALPC ports (`NtAlpcCreatePort`, `\Windows\ApiPort`) | capability-style IPC handles |
| PRISM/MICA portability split | 1988 | HAL (`hal.dll`) separation | same split that targeted MIPS/Alpha/x86 once before |
| PRISM image format | 1988 | PE/COFF (sections, relocations, imports) | replaced VMS shared images and a.out |

> 💡 **Takeaway:** NT 3.1 was not a v1.0 experiment — every one of these primitives had shipped in DEC products for 5–20 years. Cutler's job was porting the combination to commodity hardware and adding the workstation layer (subsystems, loader, Win32 facade).

---

## 🎯 3. Cutler's six design goals

| Goal | Architectural result |
|---|---|
| Extensibility | subsystems as replaceable layers, loadable drivers, no hardware hardcoding in the kernel |
| Portability | **HAL** (`hal.dll`) — all platform-specific code in one place; NT 3.1 shipped on x86 + MIPS R4000 + Alpha AXP with only ~5% platform-specific code |
| Reliability | protected memory, rigid user/kernel separation |
| Compatibility | environment subsystems (DOS, Win16, OS/2, POSIX) |
| Performance | first-class async I/O, **threads** (not processes) as the scheduling unit, IRQL to avoid spinlock reentrancy |
| Scalability | per-CPU KPRCB, per-CPU ready queues, fine-grained dispatcher locking |

---

## ⚖️ 4. NT vs Unix — "everything is an object"

> 💡 **The philosophical fork:** Unix says *everything is a file*; NT says *everything is an **object*** — with a type, a header, a refcount, and its own namespace.

| | NT | Unix-like |
|---|---|---|
| Process identity | `_EPROCESS` — opaque, handle-based | `task_struct` — pid (int) based |
| Thread identity | separate first-class `_ETHREAD` | lightweight `task_struct` (NPTL) |
| "Everything is a file"? | no — Object Manager namespace is separate | yes — `/proc`, `/sys`, `/dev` |
| Loader | `LdrInitializeThunk` in ntdll, IAT/EAT | `ld.so`, ELF GOT/PLT |
| Binary ABI | PE/COFF | ELF |
| Dominant IPC | ALPC, named pipes, RPC | sockets, signals, shm |
| Permissions | DACL/SACL + SIDs | rwx + uid/gid + capabilities |
| Memory mapping | Section objects (Object Manager) | `mmap` (file descriptors) |
| Async I/O | OVERLAPPED + IOCP — first-class since 1993 | epoll / io_uring (recent) |

**Composition pattern (seen everywhere in NT):** `_KPROCESS` is the **first field** of `_EPROCESS`; `_KTHREAD` is the first field of `_ETHREAD`; the `_OBJECT_HEADER` sits immediately before the object body. The Executive embeds the microkernel structures and extends them.

---

## 🔀 5. Hybrid microkernel — what it actually means

```
PURE MICROKERNEL (Mach/L4/QNX)         MONOLITHIC (Linux/BSD)
┌──────────────────────────┐           ┌──────────────────────────┐
│ ring 0: scheduler,       │           │ ring 0: everything —     │
│ primitive IPC, basic MM  │           │ FS, drivers, network,    │
├──────────────────────────┤           │ scheduler, MM            │
│ user-mode servers:       │           └──────────────────────────┘
│ filesystem, drivers, net │
└──────────────────────────┘

HYBRID (NT)
┌──────────────────────────────────────────────┐
│ ring 0: microkernel (Ke/Ki: scheduler, sync, │
│ traps, IPI) + FULL Executive (Ob, Mm, Io,    │
│ Cc, Cm, Se, Po, Pp, Alpc) — ntoskrnl.exe     │
├──────────────────────────────────────────────┤
│ ring 3: environment subsystems (csrss.exe)   │
└──────────────────────────────────────────────┘
```

- A **pure microkernel was prototyped and rejected on performance grounds** — throughput dropped by an order of magnitude on file I/O when Object Manager, Memory Manager and FS ran as user-mode servers via LPC.
- **Drivers must coexist with the Executive** — a Mach-style design would push drivers into the microkernel (defeating it) or into user-mode servers (catastrophic interrupt latency). Ring 0 alongside the Executive was the only realistic option.
- The microkernel-ness still shows: user-mode **environment subsystems** (`csrss.exe`), NTFS as a **loadable driver called via IRPs** (message-like), `win32k` split into `win32kbase`/`win32kfull`.
- **Subsystems are the microkernel idea that survived** — message-passing clients, replaceable servers. Win32 winning was market share, not architecture.
- The HAL split is **vertical** (platform-dependent vs platform-independent), not Mach's horizontal (privileged vs server).

> ⚠️ **The NT 4 trade-off:** NT 3.1 kept the window manager in user mode (csrss) — latency on every `SendMessage` killed it. NT 4 moved `win32k.sys` into the kernel: performance up, **attack surface up** — win32k remains the #1 LPE (Local Privilege Escalation) surface, and the Shadow SSDT exists because of this move.

---

## 🌍 6. Environment subsystems — rise and fall

| Subsystem | Server EXE | Client DLL | Native API used | Lifespan |
|---|---|---|---|---|
| Win32 | csrss.exe | kernel32.dll + family | full `Nt*` set | 1993 – present |
| POSIX 1.0 | psxss.exe | psxdll.dll | subset (no GUI — gov FIPS certification) | 1993 – XP/2003 |
| OS/2 1.x | os2srv.exe | doscalls.dll | subset (16-bit) | 1993 – 2000 |
| SUA | psxss.exe | libc | richer than POSIX 1.0 | Vista – Win7 |
| **WSL1** | **lxss.sys (kernel driver!)** | none — Linux ELFs run unchanged | **Pico Provider** — syscall interception | 2016 – present |
| **WSL2** | real Linux kernel in a Hyper-V utility VM | none | none — full Linux ABI in VM (9P over VMBus) | 2019 – present |

- The original idea: run foreign binaries **natively** on NT — each subsystem = server process + client DLL + an `Nt*` subset. Win32 absorbed everything.
- **Pico Provider** = a kernel driver (`PsRegisterPicoProvider`) that diverts the entire syscall path of marked processes to translate non-NT syscalls on the fly (implemented by Alex Ionescu et al.). Pico processes have a strange `_EPROCESS` — no PEB, no `Wow64Process`, special flags.
- **WSL1** is the only subsystem that ever used Pico; POSIX and OS/2 always called real `Nt*` services. **WSL2 abandoned the subsystem model entirely** — it is a VM, not a subsystem.

> 💡 **Pattern:** subsystems and CPU architectures fall to the **market**, not to architecture. MIPS/Alpha/PowerPC worked fine and stopped being sold; POSIX 1.0 worked and nobody used it; WSL1 worked and WSL2 was faster for real workloads.

---

## 📅 7. Version timeline (kernel-relevant)

- **NT 3.1 (1993)** — original architecture; win32k in user mode (slow) · **3.5 (1994)** — Mm performance rewrite · **NT 4 (1996)** — **win32k.sys moved into the kernel** (the single biggest architectural change ever) · **2000 (5.0)** — PnP, WDM, Active Directory, Mm rewrite · **XP/2003 (5.1/5.2)** — SxS, PAE, NUMA · **Vista (6.0)** — UAC, ASLR, ALPC, KMDF, MinWin · **7 (6.1)** — processor groups, UMS · **8 (6.2)** — AppContainer, ELAM, Secure Boot · **8.1** — PPL formalized · **10 (2015)** — service splitting, CFG, HVCI, ApiSet v6 · **1607** — Pico/WSL1 · **1809** — KPTI/RetPoline · **2004** — Segment Heap, `ExAllocatePool2`, ARM64 · **11** — TPM 2.0, HVCI default, XFG/CET · **24H2** — x86 client deprecated, hot-patching.

> ⚠️ **The version freeze:** since 2015 the internal version is **10.0 for Win 10 AND Win 11** — differentiate by **build number** (10240 → 19041 → 22000 → 22631 → 26100). Code branching on `dwMajorVersion >= 11` silently takes the wrong path forever.
> 💡 **The two API-affecting discontinuities:** NT 4 (win32k → kernel — defines the Shadow SSDT) and Vista (UAC, KMDF, ALPC — defines the modern user-mode security model). Everything since is incremental from a programmer's perspective.

---

## 🏷️ 8. Prefix cheat sheet

| Prefix | Meaning | Example |
|---|---|---|
| `Ke` / `Ki` | kernel core / kernel **internal** (non-exported) | `KeWaitForSingleObject` / `KiSystemCall64` |
| `Ob` | Object Manager | `ObReferenceObjectByHandle` |
| `Ps` / `Psp` | process & thread / internal | `PsCreateSystemThread` / `PspAllocateProcess` |
| `Mm` / `Mi` | memory manager / internal | `MmMapIoSpace` / `MiAllocateVad` |
| `Io` / `Iop` | I/O manager / internal | `IoCallDriver` / `IopLoadDriver` |
| `Cc` | cache manager | `CcCopyRead` |
| `Cm` | configuration manager (registry) | `CmRegisterCallbackEx` |
| `Se` | security | `SeAccessCheck` |
| `Po` / `Pp` | power / plug & play | `PoSetPowerState` / `PpInitSystem` |
| `Ex` | executive support (pool, locks) | `ExAllocatePool2` |
| `Rtl` | runtime library — **shared by ntdll AND ntoskrnl** (same `librtl.lib`) | `RtlInitUnicodeString`, `RtlGetVersion` |
| `Hal` | hardware abstraction | `HalGetInterruptVector` |
| `Wmi`/`Etw` | tracing | `EtwRegister` |
| `Alpc` | ALPC | `AlpcSendWaitReceivePort` |

In **ntdll** (user mode): `Nt*` = syscall stub · `Zw*` = alias · `Ldr*` = loader · `Rtl*` = runtime library · `Csr*` = subsystem client.

---

## 👮 9. Nt\* vs Zw\* — the classic (details in Lesson 03)

- **User mode (ntdll):** identical — same stub, same RVA; user code cannot set `PreviousMode` anyway.
- **Kernel mode (ntoskrnl):** `NtFoo` = real implementation; `ZwFoo` = trampoline forcing **`PreviousMode = KernelMode`** before dispatch. Both share one service table.
- `PreviousMode` gates `ProbeForRead/Write`, `OBJ_KERNEL_HANDLE` handling, `SeAccessCheck`, `MmCopyVirtualMemory`.

> 💡 **Golden rule:** in a driver, always `Zw*`.
> ⚠️ **Trap:** `Zw*` skips *probing*, **not** access checking — the DACL is still enforced.

---

## 🔍 10. Version truth — GetVersionExW lies

- `GetVersionExW` (kernel32) is **intentionally shimmed since Windows 8.1**: without a compatibility manifest it reports **6.2.9200** (Windows 8) on any modern Windows — a lie for app compatibility.
- **`RtlGetVersion` (ntdll, 1993 vintage)** returns the truth: Win 11 23H2 → **10.0.22631**. The same `Rtl*` function exists identically in the kernel — both binaries link the same `librtl.lib`.

**Even faster — `KUSER_SHARED_DATA`:**

```
KUSER_SHARED_DATA — read-only page mapped at the FIXED address 0x7FFE0000
                    in EVERY process since NT 4 (same address, every install)
0x260  NtBuildNumber      e.g. 22631
0x264  NtProductType      1 = WinNT · 2 = LanManNt · 3 = Server
0x26C  NtMajorVersion     10
0x270  NtMinorVersion     0
```

> 🔥 One memory read — **no syscall, no DLL call, no IAT entry**. This is how shellcode fingerprints the OS version with zero imports, and how the C runtime startup does fast time/version reads.

---

## 🦴 11. Legacy quirks — "why is it still this way?"

- `HKEY` is **32-bit even on x64** — binary compatibility with 32-bit apps; `Reg*` functions translate to 64-bit handles internally.
- `LPCSTR`/`LPCWSTR` — "Long Pointer" is 16-bit far/near-pointer heritage; every pointer is "near" today but the type persists.
- `HRESULT` vs `NTSTATUS` — both 32-bit, never unified (ABI break). Trap: `NT_SUCCESS(hr)` can evaluate true for a failed COM call because the sign bit is unset.
- `CreateFile` returns a handle to a **`_FILE_OBJECT`** — not a section (common confusion).
- `CRITICAL_SECTION` (NT 3.1, recursive) vs `SRWLOCK` (Vista+, cheaper) — both coexist.
- `STARTUPINFOEX` exists because `STARTUPINFO` could never be extended (ABI compatibility with old callers).
- `UNICODE_STRING` / UTF-16 everywhere — UCS-2 was the only Unicode encoding that existed in 1991; changing it now would cost more than porting NT to a new CPU.
- Kernel paths need the **`\??\`** prefix — `C:` is a symbolic link in the DOS device map pointing to `\Device\HarddiskVolume3`.

---

## 📮 12. Worked example — LoadLibraryW("kernel32.dll")

```
LoadLibraryW(L"kernel32.dll")
  └─ kernel32!LoadLibraryW ──forwarder──► kernelbase!LoadLibraryW   (MinWin split, 2007)
       └─ LdrLoadDll (ntdll — name & signature unchanged since 1993)
            ├─ LdrpApplyFileNameRedirection      (ApiSet schema check, Win 7+)
            ├─ KnownDlls hit: \KnownDlls\kernel32.dll            (pre-mapped, VMS-style)
            └─ LDR_DATA_TABLE_ENTRY inserted into PEB.Ldr
               triple lists (InLoad / InMemory / InInitialization order — 1993 design)

GetProcAddress(h, "CreateFileW")
  └─ LdrGetProcedureAddress → walk export directory
       └─ RVA inside the export dir = forwarder string "KERNELBASE.CreateFileW"
            └─ kernelbase!CreateFileW → normalize "\??\C:\..." → NtCreateFile
                 └─ ntdll stub:  mov r10, rcx ; mov eax, SSN ; syscall
```

> 💡 One innocent pair of Win32 calls touches **30 years of architecture in microseconds**: 1993 (Ldr names, KnownDlls, PE forwarders, native stubs) + 2007 (ApiSet schema, MinWin/kernelbase split).

---

## 💀 13. Dead branches — features that did not survive

| Feature | Shipped in | Removed in | Why it died |
|---|---|---|---|
| POSIX 1.0 subsystem | NT 3.1 | XP/2003 | too small a feature set (no fork, no TTY); no demand |
| OS/2 1.x subsystem | NT 3.1 | Win 2000 | IBM/Microsoft split killed it |
| MIPS R4000 support | NT 3.1 | NT 4 SP3 | DEC dropped MIPS; no market |
| Alpha AXP support | NT 3.1 | Win 2000 | DEC bought by Compaq; Alpha killed |
| PowerPC support | NT 3.51 | NT 4 | IBM/Motorola partnership stalled |
| Itanium (IA-64) | XP/2003 | 2010 | x64 won the 64-bit market |
| Win32 16-bit (WoW16) | NT 3.1 (x86) | Win 7 x64 | 16-bit binaries rare in the NT era |
| Csrss window manager | NT 3.1 | NT 4 (→ win32k.sys) | latency on every SendMessage |
| Single global SSDT for win32k | NT 4 | Win 10 (filter API) | LPE attack surface too wide |
| LPC | NT 3.1 | Vista (renamed → ALPC) | renamed; ALPC adds features |
| Old `NtCreateProcess` | NT 3.1 | Vista (`NtCreateUserProcess`) | could not carry extended attributes |
| SUA / Interix | Vista, Win 7 | Win 8 | replaced by the WSL idea |
| WSA (Android subsystem) | Win 11 21H2 | Win 11 24H2 | discontinued |

> 💡 **The pattern:** subsystems and architectures fall to the **market**, not to architecture. Architectural elegance is not enough — the only ecosystem that has consistently cared about NT is Win32 + x64 (and now ARM64).

---

## ⚠️ 14. Pitfalls — historical baggage you must respect

- Branching on `dwMajorVersion >= 11` — there **is no 11**; Win 10/11 are both NT 10.0 + build number (§7).
- Calling `Nt*` from a driver → `PreviousMode = UserMode` → `ProbeForRead` rejects kernel pointers → bugcheck `KMODE_EXCEPTION_NOT_HANDLED` / `STATUS_ACCESS_VIOLATION` (§9).
- Trusting `Zw*` as a security bypass — it skips probing, **not** the DACL walk (§9).
- Trusting `GetVersionExW` — it lies; use `RtlGetVersion` / `KUSER_SHARED_DATA` (§10).
- **Hardcoding SSNs** — they change per build; resolve at runtime from ntdll.
- Forgetting **`OBJ_KERNEL_HANDLE`** — the handle leaks into a user process's handle table when running in its worker-thread context.
- `Wow64DisableWow64FsRedirection` is **per-thread** (state at `TEB->Wow64Reserved`) — lost across thread-pool switches.
- `SeDebugPrivilege` is present-but-**disabled** for administrators — enable via `AdjustTokenPrivileges`. **Admin ≠ root.**
- `RegSaveKey`/`RegLoadKey` need `SeBackupPrivilege`/`SeRestorePrivilege` **independent of the DACL** — a 1993 VMS-style decision.
- Win 10 1809+: **Segment Heap** changes allocation alignment vs the old LFH — Win 7 assumptions break.
- `CreateProcessAsUser` does not inherit the environment — call `CreateEnvironmentBlock` (the #1 reason scheduled tasks fail under another account).

---

## 🛡️ 15. Security angle — why this lesson matters

- **Offense:** attackers reach down to the Native API to shrink their footprint — shellcode calling `NtAllocateVirtualMemory` via a hand-rolled stub needs **no kernel32 imports** and bypasses user-mode hooks at the Win32 facade. Tools that monitor only `kernel32!VirtualAllocEx` miss this entirely; kernel-mode `Ps*`/`Ob*` callbacks + ETW Threat Intelligence win unconditionally — the syscall must reach the kernel.
- **Defense:** `RtlGetVersion` is the ground-truth version source · `KUSER_SHARED_DATA` at `0x7FFE0000` gives fast reads with no syscall · **`\KnownDlls`** is the canonical can't-hijack list — auditing its membership catches a class of LPE.
- `_KPCR` is kernel-only; the user-mode analogue is the **TEB** (`gs:[0x30]` x64, `fs:[0x18]` x86).
- EDR code registering `Ps*`/`Cm*`/`Ob*` callbacks is literally **weaving itself into the NT subsystems**.

---

## 🧪 16. Code Lab — the two probes

### Probe 1 — the honest version read (01_rtl_get_version.cpp)

```cpp
// cl /EHsc /W4 01_rtl_get_version.cpp
//
// PROVES: the Native API outlives the Win32 facade's honesty.
//   RtlGetVersion (ntdll, 1993 vintage) → ground truth (reads KUSER_SHARED_DATA)
//   GetVersionExW (kernel32)            → shimmed since Win 8.1: without a
//   compatibility manifest it reports 6.2.9200 (Windows 8) on ANY modern Windows.
//
// Expected on Win 11 23H2 without a manifest:
//   RtlGetVersion → 10.0.22631        GetVersionExW → 6.2.9200  (the lie)
#include <windows.h>
#include <winternl.h>
#include <cstdio>

typedef NTSTATUS (WINAPI *RtlGetVersion_t)(PRTL_OSVERSIONINFOW);

int wmain(void) {
    RTL_OSVERSIONINFOW rovi = { sizeof(rovi) };       // cbSize must be set first

    // Resolve dynamically — one more proof that ntdll exports are the stable layer
    HMODULE hNtdll = GetModuleHandleW(L"ntdll.dll");
    if (!hNtdll) { fwprintf(stderr, L"ntdll missing?\n"); return 1; }
    auto pRtlGetVersion = reinterpret_cast<RtlGetVersion_t>(
        GetProcAddress(hNtdll, "RtlGetVersion"));
    if (!pRtlGetVersion) { fwprintf(stderr, L"RtlGetVersion not found\n"); return 1; }

    NTSTATUS s = pRtlGetVersion(&rovi);               // NTSTATUS 0 = success
    if (s != 0) { fwprintf(stderr, L"RtlGetVersion failed: 0x%08lx\n", s); return 1; }

    wprintf(L"RtlGetVersion (ntdll, 1993 vintage):\n");
    wprintf(L"  Major.Minor.Build = %lu.%lu.%lu\n",
            rovi.dwMajorVersion, rovi.dwMinorVersion, rovi.dwBuildNumber);

    // Now the documented Win32 call — watch it lie without a compat manifest
    OSVERSIONINFOEXW osvi = { sizeof(osvi) };
#pragma warning(push)
#pragma warning(disable: 4996)                        // GetVersionExW is deprecated
    BOOL ok = GetVersionExW(reinterpret_cast<LPOSVERSIONINFOW>(&osvi));
#pragma warning(pop)
    wprintf(L"\nGetVersionExW (kernel32, manifest-shimmed):\n");
    wprintf(L"  ok=%d  Major.Minor.Build = %lu.%lu.%lu\n",
            ok, osvi.dwMajorVersion, osvi.dwMinorVersion, osvi.dwBuildNumber);
    return 0;
}
```

### Probe 2 — the zero-import version read (01b_kuser_shared_data.cpp)

```cpp
// cl /EHsc /W4 01b_kuser_shared_data.cpp
//
// PROVES: KUSER_SHARED_DATA at 0x7FFE0000 is mapped read-only at the SAME
//         address in EVERY process since NT 4. Reading the OS version costs
//         ONE memory read — no syscall, no DLL call, no IAT entry.
// This is how shellcode fingerprints the OS with zero imports.
#include <windows.h>
#include <cstdio>
#include <cstdint>

#pragma pack(push, 1)
struct KUSER_SHARED_DATA_MIN {
    UCHAR  pad0[0x260];          // skip to the fields we need
    ULONG  NtBuildNumber;        // 0x260  e.g. 22631
    LONG   NtProductType;        // 0x264  1=WinNT 2=LanManNt 3=Server
    UCHAR  ProductTypeIsValid;   // 0x268
    UCHAR  pad1[3];
    ULONG  NtMajorVersion;       // 0x26C  10
    ULONG  NtMinorVersion;       // 0x270  0
};
#pragma pack(pop)

int wmain(void) {
    // The mapping is ALWAYS at this address — just cast and read
    const auto* kusd = reinterpret_cast<const KUSER_SHARED_DATA_MIN*>(0x7FFE0000ULL);

    wprintf(L"KUSER_SHARED_DATA at 0x7FFE0000 (Cutler-era fixed mapping)\n");
    wprintf(L"  NtMajorVersion = %lu\n", kusd->NtMajorVersion);
    wprintf(L"  NtMinorVersion = %lu\n", kusd->NtMinorVersion);
    wprintf(L"  NtBuildNumber  = %lu\n", kusd->NtBuildNumber);
    wprintf(L"  NtProductType  = %ld  (1=WinNT, 2=LanManNt, 3=Server)\n",
            kusd->NtProductType);
    return 0;
}
```

Expected on Win 11 23H2: `10.0.22631 (product 1)` — from one memory read.

---

## 🏁 17. Takeaways

1. NT's expensive-to-redesign parts are exactly what Cutler shipped in 1993 — `_EPROCESS` shape, Object Manager namespace, PE format, IRQL ladder, Native API are unchanged in outline.
2. **Knowledge transfers across decades** on Windows (a 1995 `_EPROCESS` article is still ~80% accurate) — unlike Linux, where the scheduler was rewritten three times (O(1) → CFS → EEVDF).
3. Subsystems and CPU architectures died from **market forces, not architecture** (§13).
4. Bet on the long-lived primitives: `Rtl*`, `KUSER_SHARED_DATA`, KnownDlls, the Native API.
