# 🚪 12 — Syscall & Native API

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | `syscall` end-to-end · service tables · direct syscalls · native API corners |
| 🔗 Prev | [11 — PE, Loader & Services](11-pe-loader-services.md) · **Next:** [13 — Instrumentation](13-instrumentation.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 12.1 | [End-to-End: One `CreateFileW` Call](#121-end-to-end-one-createfilew-call) |
| 12.2 | [Service Tables & the Anatomy of a Stub](#122-service-tables--the-anatomy-of-a-stub) |
| 12.3 | [Calling the Gate Directly](#123-calling-the-gate-directly) |
| 12.4 | [Native API: The Useful Undocumented Corners](#124-native-api-the-useful-undocumented-corners) |

---

## 12.1 End-to-End: One `CreateFileW` Call

```mermaid
sequenceDiagram
    autonumber
    participant T as User thread
    participant KB as KernelBase/kernel32
    participant NT as ntdll
    participant CPU as CPU (syscall)
    participant K as Kernel entry (KiSystemCall64)
    participant SC as KiSystemService
    participant NF as NtCreateFile + I/O manager

    T->>KB: CreateFileW(...)
    KB->>NT: NtCreateFile(...)
    NT->>CPU: mov r10,rcx; mov eax,SSN; syscall
    CPU->>K: switch Ring3→Ring0,<br/>save user RIP/RSP into KPCR/KTHREAD,<br/>switch CR3 if KPTI active
    K->>SC: KiSystemService:<br/>index = SSN (12 bits) → KiServiceTable
    Note over SC: GUI syscalls (SSN ≥ 0x1000) dispatch<br/>to the win32k service table via KTHREAD.ServiceTable
    SC->>NF: call NtCreateFile(args...)
    NF->>NF: capture buffers (probe/capture)<br/>→ Ob reference → SeAccessCheck (see 10 — Security)<br/>→ build IRP (see 08 — I/O) → driver stack
    NF->>SC: NTSTATUS back
    SC->>CPU: sysret path: restore user CR3/RIP/RSP
    CPU-->>T: return to ntdll stub → caller
```

## 12.2 Service Tables & the Anatomy of a Stub

```asm
; ntdll!NtCreateFile — the entire "API" is 4 instructions
mov     r10, rcx          ; syscall ABI requires args in r10 (rcx is clobbered)
mov     eax, 55h          ; system service number (SSN) — varies by build
syscall                   ; CPU: switch to Ring 0, jump to kernel entry
ret
```

- The **SSN** encodes table + index; GUI threads carry a different `KTHREAD.ServiceTable`, which is how `NtUser*` calls find `win32k` handlers (see [04 — Threads](04-threads-scheduling.md)).
- Arguments are **copied from the user stack** into kernel-side capture storage per the syscall's documented argument capture — which is why malformed argument *lengths* matter: capture sizing is kernel code.
- On **KPTI** systems, entry/exit run through shadow variants (`KiSystemCall64Shadow`) performing the `CR3` flip — transparent to the SSN (see [05 — Memory](05-memory-management.md)).
- `Zw*` vs `Nt*` from kernel mode: `Zw` sets previous mode to `KernelMode` for the call; `Nt` preserves it — same APIs, different trust context (see [10 — Security](10-security-subsystem.md)).

## 12.3 Calling the Gate Directly

The full direct-syscall pattern, done the way researchers actually do it — three steps, each with a reason:

```c
// STEP 1 — prototype the native API (phnt/winternl-style, exact argument order matters)
typedef LONG (NTAPI *PFN_NtAllocateVirtualMemory)(
    HANDLE      ProcessHandle,
    PVOID      *BaseAddress,
    ULONG_PTR   ZeroBits,
    PSIZE_T     RegionSize,         // only BaseAddress & RegionSize are pointers
    ULONG       AllocationType,
    ULONG       Protect);
```

```asm
; STEP 2 — the stub itself (MASM, x64). Identical to what ntdll emits.
SysNtAllocateVirtualMemory proc
    mov     r10, rcx          ; syscall clobbers rcx with RIP — ABI moves args to r10
    mov     eax, 18h          ; SSN — INJECTED per build (never trust a constant)
    syscall
    ret
SysNtAllocateVirtualMemory endp
```

```c
// STEP 3 — resolve the SSN at runtime, never hard-code it:
//   stub = locate "NtAllocateVirtualMemory" export inside a clean ntdll mapping
//   ssn  = *(DWORD*)((BYTE*)stub + 4);   // the 'mov eax, imm32' immediate at stub+4
//   → then either patch the stub above with the SSN, or emit syscall bytes as code.
//
// Why a CLEAN mapping? A hooked ntdll (see 13 — Instrumentation) may have rewritten
// the stub — resolving from a fresh on-disk section is the difference between the
// real SSN and a jump instruction masquerading as one.
```

Three details worth their weight in offsets:

- **`mov r10, rcx` is ABI, not style** — `syscall` overwrites `RCX` with the return address, so the 4th-register calling convention is re-routed through `R10`.
- **SSNs are build-specific and ordered unpredictably** — the same API can be `0x18` on one build and something else on the next; runtime extraction from `stub+4` (or sorting/hell's-gate style probing) is the stable answer.
- **`syscall` returns via `rcx`/`r11`** — both are scratch after the call; anything you care about must live in non-volatile registers or memory across it.

## 12.4 Native API: The Useful Undocumented Corners

| API | Class/value | Research use |
|-----|-------------|--------------|
| `NtQuerySystemInformation` | `SystemProcessInformation` (5) | process/thread list |
| | `SystemHandleInformation` (16) / `SystemExtendedHandleInformation` (64) | system-wide handle table dumps |
| | `SystemModuleInformation` (11) | loaded kernel modules |
| `NtQueryInformationProcess` | `ProcessBasicInformation` (0) | PEB pointer, parent PID |
| | `ProcessDebugPort` (7) / `ProcessDebugObjectHandle` (30) / `ProcessDebugFlags` (31) | debugger detection (see [13 — Instrumentation](13-instrumentation.md)) |
| `NtQueryVirtualMemory` | `MemoryBasicInformation` | `VirtualQuery`'s native form |
| `NtQueryObject` | `ObjectBasicInformation`, `ObjectNameInformation`, `ObjectTypeInformation` | object/handle introspection |
| `NtQueryInformationThread` | `ThreadQuerySetWin32StartAddress` | a thread's user start address |

> 💡 These are the primitives behind Process Explorer, handle viewers, and most telemetry tools — a researcher's vocabulary is *classes and their numeric values*, because tooling (and anti-analysis) reference the numbers.

---

> 🔗 **Next:** [13 — Instrumentation](13-instrumentation.md) — hooking, ETW, kernel callbacks and the EDR game.
