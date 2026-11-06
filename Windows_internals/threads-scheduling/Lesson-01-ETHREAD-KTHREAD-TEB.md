# Lesson 01 — _ETHREAD, _KTHREAD, _TEB Anatomy

> **Goal**: understand the kernel and user-mode representation of a thread — `_ETHREAD` (Executive Thread) with embedded `_KTHREAD`, and the user-mode `_TEB`.

---

## Three Structures, One Thread

![ETHREAD / KTHREAD / TEB Anatomy](assets/Lesson-01-ethread-teb.svg)

Every thread has:

- **`_KTHREAD`** — kernel/scheduler view; embedded as `Tcb` at offset 0 of `_ETHREAD`.
- **`_ETHREAD`** — Executive view; richer, with rundown, IRP list, etc. Lives in non-paged kernel memory.
- **`_TEB`** — Thread Environment Block; lives in user-mode (mapped per process). Accessed via `gs:[0]` on x64.

The `_KTHREAD` field `Teb` (offset ~`0x100`) points to the user-mode `_TEB`.

---

## `_KTHREAD` (Win 11 23H2 x64) — Selected Fields

```
+0x000 Header : DISPATCHER_HEADER  (Type=Thread; signaled when thread terminates)
+0x018 SListFaultAddress / Quantum
+0x028 InitialStack / StackBase / StackLimit  ← kernel stack
+0x048 KernelStack : PVOID
+0x070 Process : _KPROCESS *  ← back-pointer
+0x080 NextProcessor / IdealProcessor
+0x098 WaitBlockList / Alertable
+0x100 Teb : PVOID  ← user-mode TEB
+0x180 SchedulingGroup, Priority, BasePriority, Saturation
+0x1B0 ApcState : KAPC_STATE
+0x200 PreviousMode : KPROCESSOR_MODE
+0x230 WaitStatus, WaitReason, WaitMode
+0x260 Win32Thread : PVOID                 ← W32THREAD
+0x300 KernelTime, UserTime
+0x340 ThreadListEntry (in EPROCESS.ThreadListHead)
+0x380 ServiceTable : PVOID                ← SSDT Normal vs Shadow
```

**ServiceTable switching** is how a thread "becomes" a GUI thread — first call to win32k flips `ServiceTable` from `KeServiceDescriptorTable` to `KeServiceDescriptorTableShadow`.

---

## Scheduling Fields Detail

A few `_KTHREAD` fields drive day-to-day scheduling:

- **`NextProcessor`** — the LP the scheduler currently intends to use for this thread on next dispatch.
- **`IdealProcessor`** — soft preference set via `SetThreadIdealProcessor`, which the scheduler uses when more than one LP is idle in the same node.
- **`WaitBlockList`** — chains `KWAIT_BLOCK` entries embedded inside the kernel stack frame of the waiting call; on a `WaitForMultipleObjects(N, ...)`, you will see N blocks linked there and linked again into each `DispatcherHeader.WaitListHead` of the target objects.
- **`ApcState.ApcListHead[2]`** — dual-list head: index 0 is the kernel-APC list, index 1 is the user-APC list — both are scanned by `KiDeliverApc` on the right transition.

---

## Priority / BasePriority / Saturation Triplet

- **`Priority`** — current effective level (after boost).
- **`BasePriority`** — what you set via `SetThreadPriority` plus the process class.
- **`Saturation`** — signed byte: `-1`, `0`, `+1` — tells the scheduler to snap to the floor or ceiling of the process priority class regardless of base.

The scheduler decays `Priority` toward `BasePriority` one step per quantum, so a boosted thread quickly returns to its base unless the boost is re-applied.

---

## `_ETHREAD` Extras (After Embedded Tcb)

```
+0x440 CreateTime / ExitTime
+0x450 ChargeOnlySession / Cid : CLIENT_ID  (PID, TID)
+0x470 KeyedWaitChain / KeyedWaitValue
+0x498 LpcReplyChain
+0x4A8 ThreadListEntry (per-process, vs per-CPU above)
+0x4F0 RundownProtect
+0x510 ThreadLock
+0x540 CmCellReferences (registry refs)
+0x580 IrpList (in-flight IRPs)
+0x600 Win32StartAddress : PVOID    ← what the thread was created with
+0x6F0 CrossThreadFlags
```

`CrossThreadFlags` includes `HideFromDebugger` — set via `NtSetInformationThread(ThreadHideFromDebugger)` to prevent debug events from this thread reaching attached debugger.

---

## Full CrossThreadFlags Bit Map (23H2)

| Bit | Name | Effect |
|---|---|---|
| 0 | Terminated | thread has been told to die |
| 1 | ThreadInserted | `PspInsertThread` finished — visible to enumerators |
| 2 | HideFromDebugger | suppress debug events |
| 3 | ActiveImpersonationInfo | token impersonation active |
| 4 | HardErrorsAreDisabled | suppress hard errors |
| 5 | BreakOnTermination | bugcheck if this thread exits |
| 6 | SkipCreationMsg | DLL `THREAD_ATTACH` skipped |
| 7 | SkipTerminationMsg | DLL `THREAD_DETACH` skipped |
| 8 | IndirectCpuSets | indirect CPU set membership |
| 9 | DisableDynamicCodeOpt | per-thread DEP for JIT |
| 10 | ExplicitCaseSensitive | per-thread case-sensitive lookups |
| 11 | SystemThread | created by `PsCreateSystemThread` |
| 12 | ProcessHasLocks | thread owns process-scope locks |
| 13 | SkipLoaderInit | initial thread skips LDR init |

The bit-vector is updated atomically with `InterlockedOr`/`InterlockedAnd` because two threads (the target itself and a remote setter) can race on flag changes.

---

## `_TEB` (User-Mode, Accessed via `gs:[0]`) — Selected Fields

```
+0x000 NtTib : NT_TIB
   +0x000 ExceptionList (SEH x86)
   +0x008 StackBase / +0x010 StackLimit
   +0x018 SubSystemTib
   +0x020 FiberData / Version
   +0x028 ArbitraryUserPointer
   +0x030 Self : PTEB                 ← self-reference
+0x038 EnvironmentPointer
+0x040 ClientId : CLIENT_ID           ← PID, TID
+0x050 ActiveRpcHandle
+0x058 ThreadLocalStoragePointer      ← TLS slots
+0x060 ProcessEnvironmentBlock : PPEB ← PEB pointer
+0x068 LastErrorValue : ULONG          ← GetLastError()
+0x06C CountOfOwnedCriticalSections
+0x078 Win32ThreadInfo
+0x1480 LastStatusValue : NTSTATUS
+0x14B0 StaticUnicodeString
+0x1748 DeallocationStack
+0x1750 TlsSlots[64] : PVOID
+0x18B0 InstrumentationCallbackSp
+0x1A50 ActivationContextStackPointer
+0x1AC0 TlsExpansionSlots : PVOID *   (1024 extras)
```

TEB is ~8 KiB on x64.

---

## TLS Internals on Top of the TEB

`TEB.TlsSlots[64]` is the initial static slot array. When a DLL or executable uses `__declspec(thread)` data, the linker emits a `_tls_index` global that holds the assigned TLS index; access to the variable expands to `*(*(TEB->ThreadLocalStoragePointer + _tls_index) + offset)`. The `ThreadLocalStoragePointer` is a per-thread pointer to an array of per-module TLS blocks; `LdrpAllocateTls` allocates and initializes it from the `.tls` section of each module when the thread starts.

`TlsAlloc`/`TlsGetValue`/`TlsSetValue` use the 64-slot static array directly. When the 64 slots are exhausted, the loader allocates `TlsExpansionSlots` (1024 extra pointers, lazily allocated as a single heap block) — `TlsAlloc` returns indices 64..1087. After `TlsFree`, the slot is just marked free in `TEB.TlsExpansionSlotsBitmap`; the underlying pointer is not zeroed until reuse.

`FlsAlloc`/`FlsGetValue` use a separate mechanism — `TEB.FlsData` — because fiber-local storage must rotate per fiber, not per thread. See Lesson 08.

---

## `_TEB32` and Wow64 Dual TEBs

For 32-bit processes running under Wow64, each thread has both a 64-bit `_TEB` (used by the 64-bit ntdll/Wow64 thunks) and a 32-bit `_TEB32` (used by the 32-bit ntdll32). The 64-bit TEB has a `WowTebOffset` field that points at the 32-bit twin. The Wow64 layer copies the relevant fields back and forth around each syscall transition so 32-bit code sees the values it expects. This is why `NtCurrentTeb()` in 32-bit code returns the 32-bit TEB, but a 64-bit debugger attached to the same process can see both via `!teb`.

---

## Win32Thread (W32THREAD) — The GUI Extension

Until a thread invokes a user32/gdi32 function, `_KTHREAD.Win32Thread` is `NULL`. The first GUI call triggers `PsConvertToGuiThread`, which:

1. Grows the kernel stack to 60 KiB (because GDI is recursive-heavy).
2. Allocates a `W32THREAD` block from the `win32k.sys` session pool and assigns it.
3. Flips `_KTHREAD.ServiceTable` from `KeServiceDescriptorTable` (NT API only) to `KeServiceDescriptorTableShadow` (NT + Win32k).
4. Marks `_ETHREAD.SystemThread = 0` and `_KTHREAD.GdiBatchCount = 0`.

After conversion, the thread is forever a "GUI thread" — there is no path back to a non-GUI state without exiting the thread. The `ServiceTable` switch is what makes win32k syscalls (numbers `0x1000+`) reach `win32k.sys` instead of bug-checking with `STATUS_INVALID_SYSTEM_SERVICE`.

---

## Inspecting

### User-mode (in your code)

```c
PTEB teb = NtCurrentTeb();
PPEB peb = teb->ProcessEnvironmentBlock;
DWORD pid = HandleToULong(teb->ClientId.UniqueProcess);
DWORD tid = HandleToULong(teb->ClientId.UniqueThread);
```

### WinDbg user-mode

```
0:000> dt ntdll!_TEB @$teb
0:000> !teb
```

### WinDbg kernel-mode

```
0: kd> !thread <ETHREAD>
0: kd> dt nt!_ETHREAD <addr>
0: kd> dt nt!_KTHREAD <addr>
0: kd> .thread <ETHREAD>
0: kd> dt _TEB @$teb
```

---

## CID — Client ID

`CLIENT_ID` is `{ HANDLE UniqueProcess; HANDLE UniqueThread; }`. The pair (PID, TID) globally identifies a thread.

- `ETHREAD.Cid` is the truth (kernel-side).
- User-mode `TEB.ClientId` mirrors it but **can be modified by the process itself** — used for "TID spoofing" by some malware.
- **Defensive**: trust kernel-side `ETHREAD.Cid` (via `NtQuerySystemInformation`).

---

## How PIDs and TIDs Are Allocated

`PspCidTable` is a handle table (the same `_HANDLE_TABLE` structure used for object handles, but rooted globally) maintained by ntoskrnl. Every new process and thread inserts into this table; the handle index assigned is the PID/TID. Indices grow in increments of 4 (the low two bits encode handle-table tag bits), which is why on a fresh boot all PIDs and TIDs are multiples of 4. The same table is the lookup root for `PsLookupProcessByProcessId` / `PsLookupThreadByThreadId` — both walk `PspCidTable` and follow the entry to the `_EPROCESS`/`_ETHREAD`. The TID space is global, not per-process; you cannot have two threads with the same TID even across different processes.

---

## Stack

Each thread has **TWO** stacks:

| Stack | Location | Size | Fields |
|---|---|---|---|
| **Kernel stack** | non-paged kernel pool | ~12-24 KiB (fixed) | `KTHREAD.KernelStack`, `StackBase`, `StackLimit` |
| **User stack** | user VAS | 1 MB reserve default (commit grows) | `TEB.NtTib.StackBase`, `StackLimit` |

Configure user stack: `CreateThread(.., dwStackSize, ..)` or PE header `SizeOfStackReserve`.

---

## Stack Guard Pages and Growth

User stack reservation does not commit pages upfront. The kernel maps `SizeOfStackReserve` as `MEM_RESERVE`, commits `SizeOfStackCommit` worth at the high end, and places a single guard page (`PAGE_GUARD`) immediately below the committed region. When a function tries to write below the current `StackLimit`, the guard page faults, the page-fault handler commits another page, places a new guard page below it, and returns. When the next-to-last page is reached, the page-fault handler raises `EXCEPTION_STACK_OVERFLOW` instead — leaving one final page reserved so that the SEH handler can still execute without immediately re-faulting. `_TEB.GuaranteedStackBytes` controls how much "tail" is reserved for the overflow handler (raised via `SetThreadStackGuarantee`).

The kernel stack works very differently: it is allocated up front (24 KiB on x64 Win 11 23H2) as one contiguous range from the non-paged pool, with no guard page and no growth. Driver stack overflows bugcheck immediately. `_KTHREAD.LargeStack` flag, set via `IoAllocateMdl`-style helpers or `KeExpandKernelStackAndCallout`, lets a driver request a larger temporary kernel stack for deep call chains (signing verification, filter callouts).

---

## x64 ABI Shadow Space and Home Registers

The x64 calling convention reserves 32 bytes of "shadow space" on the stack above the return address for the callee to spill `RCX`/`RDX`/`R8`/`R9`. Every function prologue subtracts at least 32 from `RSP` before any other allocation. This is why even an empty leaf function on x64 Windows uses 40+ bytes of stack. The TEB's `StackBase`/`StackLimit` reflect the full reserved range; `StackLimit` rises as guard pages commit downward.

---

## Thread "Current"

In kernel:

```c
PETHREAD t = PsGetCurrentThread();           // == KeGetCurrentThread() cast
HANDLE tid = PsGetCurrentThreadId();
PEPROCESS p = PsGetCurrentProcess();
```

`KeGetCurrentThread` reads `gs:[KPCR.Prcb.CurrentThread]`.

---

## Full `_KTHREAD.State` Enum

`_KTHREAD.State` is a `UCHAR` at offset `0x184` on 23H2 x64 (it has shifted by a few bytes between releases — never hardcode the offset; resolve via `dt nt!_KTHREAD State` in your debugger). The enum values match `KTHREAD_STATE`:

| Value | Symbol | Meaning |
|---|---|---|
| 0 | Initialized | created via `PspAllocateThread`, not yet on a ready queue |
| 1 | Ready | linked on `_KPRCB.ReadyListHead[Priority]` of some LP |
| 2 | Running | the LP's `KPRCB.CurrentThread` points at it |
| 3 | Standby | `KPRCB.NextThread`; one per LP at most |
| 4 | Terminated | `KiCommitThreadWait`/`PspExitThread` set this on exit |
| 5 | Waiting | blocked in `KiCommitThreadWait`; `_KTHREAD.WaitBlockList` populated |
| 6 | Transition | kernel stack swapped out (rare on modern boxes) |
| 7 | DeferredReady | unblocked but the wake LP not yet picked |
| 8 | GateWaitObsolete | legacy gate object wait (unused since Win 8) |
| 9 | WaitingForProcessInSwap | new in Win 8.1, used by `BalanceSetManager` |

- `KiSelectNextThread` only ever reads value 1 (Ready).
- `KiDeferredReadyThread` reads 7 and converts to 1.
- The wait subsystem flips between 2/5/7.
- Anything sitting in Initialized means the creating thread never called `KeReadyThread` — typically a `CREATE_SUSPENDED` thread whose initial APC chain has not yet been primed.

---

## `CONTAINING_RECORD` Math — Finding `_ETHREAD` from `_KTHREAD`

Because `_KTHREAD` is at offset 0 of `_ETHREAD` (the embedded `Tcb` member), the kernel uses the identity `PETHREAD = (PETHREAD)PKTHREAD`. But for fields after `Tcb`, you traverse with `CONTAINING_RECORD`:

```c
// hypothetical: given a KAPC_STATE pointer, recover its ETHREAD
KAPC_STATE* apcState = ...;
PKTHREAD kth = CONTAINING_RECORD(apcState, KTHREAD, ApcState);
PETHREAD eth = (PETHREAD)kth;     // because Tcb is at offset 0
```

The `KeGetCurrentThread` intrinsic boils down to `__readgsqword(0x188)` in x64 kernel mode, where `0x188` is `KPCR.Prcb.CurrentThread`. `PsGetCurrentThread` is a public, type-safe wrapper around the same read. From there, `PsGetCurrentProcess` reads `_ETHREAD.Tcb.Process` (which is a `_KPROCESS*`, immediately followed by `_EPROCESS` since `_KPROCESS` is embedded at offset 0 of `_EPROCESS`).

---

## TEB Self-Pointer Proof

On x64, `gs:[0x30]` is `TEB.NtTib.Self`, populated to point at the TEB itself. This circular self-reference exists because some legacy code copies the `NT_TIB` to the stack and still needs to recover the TEB base address through the `Self` field. You can prove it:

```c
PTEB t1 = NtCurrentTeb();                       // __readgsqword(0x30)
PTEB t2 = (PTEB)__readgsqword(0x30);
assert(t1 == t2 && t1->NtTib.Self == t1);
```

On x86 (legacy 32-bit), the equivalent is `fs:[0x18]`. `NtCurrentTeb()` is one of the very few CRT/Win32 functions that compiles down to a single instruction with no syscall and no DLL call.

---

## `_KAPC_STATE` and the Dual List

`KAPC_STATE` is embedded at `_KTHREAD.ApcState` and again at `_KTHREAD.SavedApcState`. The structure:

```
+0x000 ApcListHead[2]    : LIST_ENTRY   ; [0]=kernel APCs, [1]=user APCs
+0x020 Process           : PKPROCESS    ; back-ptr (used during cross-process attach)
+0x028 InProgressFlags   : UCHAR
+0x029 KernelApcPending  : UCHAR
+0x02A SpecialApcPending : UCHAR        ; "special user APC", Win 7+
+0x02B UserApcPendingAll : UCHAR
+0x02C UserApcPending    : UCHAR
```

`KeStackAttachProcess` (used when a thread temporarily acts inside another process — e.g., `MmProbeAndLockPages` for cross-process I/O, or `CreateRemoteThread` to map the new thread's stack into the target's VAS) saves the current `ApcState` into `SavedApcState`, swaps in a fresh `KAPC_STATE` whose `Process` points at the target, and queues kernel APCs locally for the duration of the attach. `KeUnstackDetachProcess` reverses it.

---

## `_KWAIT_BLOCK` Layout

Each thread that calls `WaitForMultipleObjects(N, ...)` reserves N `KWAIT_BLOCK`s — typically on its own kernel stack — and links them both into `_KTHREAD.WaitBlockList` and into each waited object's `DispatcherHeader.WaitListHead`. The structure (23H2 x64):

```
+0x000 WaitListEntry        : LIST_ENTRY     ; link into object's wait list
+0x010 WaitType             : UCHAR          ; WaitAll / WaitAny
+0x011 BlockState           : UCHAR          ; Active / Bypass / NotActive
+0x012 WaitKey              : USHORT         ; index returned to caller
+0x014 SpareLong            : ULONG
+0x018 Thread               : PKTHREAD       ; back-pointer to the waiter
+0x020 Object               : PVOID          ; the waited dispatcher object
+0x028 NextWaitBlock        : PKWAIT_BLOCK
+0x030 WaitTime             : ULONGLONG
```

`BlockState` is the central concurrency primitive in `KiCommitThreadWait` / `KiUnwaitThread`. A wait is satisfied only when all linked blocks' `BlockState` transitions to `WaitBlockBypassStart`, atomically, via interlocked compare-exchange. This is how the scheduler avoids holding a giant global lock while delivering signals to N waiters across multiple CPUs.

---

## `_KSCB` — Scheduling Control Block (Win 8.1+)

Introduced for Distributed Fair Share Scheduling (DFSS), `_KSCB` accounts CPU time per session/job. Each `_KTHREAD` has a `SchedulingGroup` pointer; threads in the same group share a `_KSCB` that tracks consumed cycles. The scheduler uses this to demote groups that exceeded their share, achieving rough fairness across RDP sessions or job objects. Field of note: `_KSCB.RankBias`, the live priority adjustment applied when `_KTHREAD.Priority` is read by `KiSelectNextThread`.

---

## Practical Importance

- **Forensics**: thread `Win32StartAddress` reveals what code was meant to run — useful for detecting injection (start address points outside any loaded module = suspicious).
- **EDR**: thread create callbacks (`PsSetCreateThreadNotifyRoutineEx`) get called with start address.
- **Debugging**: `~* k` in WinDbg shows all threads' stacks.

---

## Code in Practice — `teb_dump.cpp`

The TEB is per-thread and lives in user-mode VAS, so you can read its fields directly from your own thread without any syscall. The snippet below grabs the current TEB via `NtCurrentTeb()` (which on x64 expands to a `gs:[0x30]` self-reference read) and prints the most relevant fields: stack base/limit, TLS pointer, last-error, PEB pointer, and the kernel-mirrored client id.

```cpp
// cl /W4 /EHsc teb_dump.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

int main(void) {
    PTEB teb = NtCurrentTeb();
    PNT_TIB tib = &teb->NtTib;

    printf("TEB           = %p\n", (void*)teb);
    printf("TEB.Self      = %p\n", (void*)tib->Self);
    printf("StackBase     = %p\n", tib->StackBase);
    printf("StackLimit    = %p\n", tib->StackLimit);
    printf("StackSize     = 0x%zx bytes\n",
           (size_t)((BYTE*)tib->StackBase - (BYTE*)tib->StackLimit));
    printf("ClientId.PID  = %lu\n", HandleToULong(teb->ClientId.UniqueProcess));
    printf("ClientId.TID  = %lu\n", HandleToULong(teb->ClientId.UniqueThread));
    printf("PEB           = %p\n", (void*)teb->ProcessEnvironmentBlock);
    printf("LastError     = %lu\n", teb->LastErrorValue);

    // ThreadLocalStoragePointer is at TEB+0x58 on x64.
    PVOID tlsPtr = *(PVOID*)((BYTE*)teb + 0x58);
    printf("TlsPointer    = %p\n", tlsPtr);

    // Force LastError to a known value and re-read.
    SetLastError(0xC0DE);
    printf("LastError now = 0x%lx\n", teb->LastErrorValue);
    return 0;
}
```

**What to look for**: `StackBase > StackLimit` (stack grows downward), `ClientId` matches `GetCurrentProcessId()` / `GetCurrentThreadId()`, and `SetLastError` writes straight into `TEB.LastErrorValue` with no syscall — `GetLastError`/`SetLastError` are pure TEB accessors. The `ThreadLocalStoragePointer` is non-NULL once any DLL or your binary has declared `__declspec(thread)` data; otherwise it may be NULL until first TLS use.

---

## Code in Practice — `thread_inspect.cpp`

The kernel reflects most `_ETHREAD`/`_KTHREAD` fields back to user-mode via `NtQuerySystemInformation(SystemProcessInformation)` (class 5) and `NtQueryInformationThread`. The snippet below uses both to print a per-thread summary of the current process: start address, base/current priority, kernel/user CPU time, wait reason, and thread state. No driver required.

```cpp
// cl /W4 /EHsc thread_inspect.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <vector>

#pragma comment(lib, "ntdll.lib")

extern "C" {
NTSTATUS NTAPI NtQuerySystemInformation(ULONG, PVOID, ULONG, PULONG);
NTSTATUS NTAPI NtQueryInformationThread(HANDLE, ULONG, PVOID, ULONG, PULONG);
}

#define ThreadQuerySetWin32StartAddress 9

static const char* StateName(ULONG s) {
    static const char* n[] = { "Initialized","Ready","Running","Standby",
        "Terminated","Waiting","Transition","DeferredReady",
        "GateWait","WaitingProcInSwap" };
    return s < 10 ? n[s] : "?";
}
static const char* WaitReasonName(ULONG r) {
    static const char* n[] = { "Executive","FreePage","PageIn","PoolAlloc",
        "DelayExec","Suspended","UserReq","WrEventPair","WrQueue",
        "WrLpcReceive","WrLpcReply","WrVirtualMemory","WrPageOut",
        "WrRendezVous","Spare","WrGuardedMutex" };
    return r < 16 ? n[r] : "?";
}

int main(void) {
    std::vector<BYTE> buf(2 << 20);
    ULONG ret = 0;
    NTSTATUS st;
    while ((st = NtQuerySystemInformation(
            /*SystemProcessInformation*/ 5,
            buf.data(), (ULONG)buf.size(), &ret)) == (NTSTATUS)0xC0000004) {
        buf.resize(buf.size() * 2);
    }
    if (st < 0) { printf("NtQSI=0x%08lx\n", st); return 1; }

    DWORD me = GetCurrentProcessId();
    auto* p = (SYSTEM_PROCESS_INFORMATION*)buf.data();
    while (true) {
        if (HandleToULong(p->UniqueProcessId) == me) {
            printf("Process PID=%lu  Threads=%lu\n", me, p->NumberOfThreads);
            auto* t = (SYSTEM_THREAD_INFORMATION*)(p + 1);
            for (ULONG i = 0; i < p->NumberOfThreads; ++i) {
                DWORD tid = HandleToULong(t[i].ClientId.UniqueThread);
                HANDLE h = OpenThread(THREAD_QUERY_LIMITED_INFORMATION,
                                      FALSE, tid);
                PVOID startAddr = NULL;
                if (h) {
                    NtQueryInformationThread(h, ThreadQuerySetWin32StartAddress,
                        &startAddr, sizeof(startAddr), NULL);
                    CloseHandle(h);
                }
                printf("  TID=%5lu  Pri=%2ld(base=%2ld)  State=%-9s "
                       "Wait=%-12s  Start=%p  U=%lluus K=%lluus\n",
                       tid,
                       t[i].Priority, t[i].BasePriority,
                       StateName(t[i].ThreadState),
                       WaitReasonName(t[i].WaitReason),
                       startAddr,
                       (unsigned long long)(t[i].UserTime.QuadPart / 10),
                       (unsigned long long)(t[i].KernelTime.QuadPart / 10));
            }
            break;
        }
        if (!p->NextEntryOffset) break;
        p = (SYSTEM_PROCESS_INFORMATION*)((BYTE*)p + p->NextEntryOffset);
    }
    return 0;
}
```

**What to look for**: Spawn two extra threads — one stuck in `Sleep(INFINITE)`, one busy-looping — and observe how their `WaitReason` (`DelayExec` vs none, with `State=Running` for the busy one) and CPU times diverge. `UserTime`/`KernelTime` are reported in 100-nanosecond ticks; dividing by 10 yields microseconds. The `Win32StartAddress` field returned through `ThreadQuerySetWin32StartAddress = 9` is exactly the value `_ETHREAD.Win32StartAddress` stored at thread create time — overwrite it from a debugger and you get the IOC every "process hollowing" detector keys on.

---

## `_KPRCB.ReadyListHead` — Where Ready Threads Actually Live

Every CPU has a `_KPRCB` (Processor Control Block) accessible from kernel mode via `KeGetCurrentPrcb()`. Inside it, `ReadyListHead[32]` is an array of doubly-linked list heads, indexed by priority 0..31. A Ready thread sits in `_KPRCB.ReadyListHead[Priority]` of whichever LP the scheduler picked. The links use the same `_KTHREAD.WaitListEntry` field (overloaded with `_KTHREAD.QueueListEntry` depending on context). `KiSelectNextThread` scans this array from index 31 downward and picks the head of the first non-empty list. `_KPRCB.ReadySummary` is a bitmask of non-empty priority indices — the scan is therefore a `_BitScanReverse` over a `ULONG`, not a 32-iteration loop.

`KiQueueReadyThread` is the inverse: given an incoming Ready thread, it locks `_KPRCB.PrcbLock`, inserts at the tail of the right `ReadyListHead[Priority]`, sets the bit in `ReadySummary`, and (if the new thread's priority is higher than the running thread's) raises an IPI to force a re-dispatch. The per-CPU lock granularity is the headline change from the pre-Win 7 scheduler, which used a single global dispatcher database lock that became the bottleneck on >32-LP boxes.

---

## Win 7 Scheduler Rewrite — What Changed

Pre-Vista, the scheduler protected its data structures with a single `KiDispatcherLock` spinlock. On large systems this dominated under contention. Win 7 split this into:

1. **Per-CPU `_KPRCB.PrcbLock`** — for the local ready queues, scheduler counters, and `NextThread`/`CurrentThread` updates.
2. **Per-thread `_KTHREAD.ThreadLock`** — for state transitions and APC delivery.
3. **Per-object `DISPATCHER_HEADER.SignalState`** / wait list lock — for wait/signal primitives.

The dispatcher database lock survives only for global rebalancing (`BalanceSetManager`) and is held briefly in `KiCheckForKernelApcDelivery` for some legacy paths. The wake fast-path on signal now grabs only the unblocker's `ThreadLock`, parks the woken thread in `DeferredReady`, and queues a DPC against the target CPU — no global serialization required.

---

## Walking the EPROCESS Thread List

Every `_ETHREAD` is doubly-linked into its parent `_EPROCESS.ThreadListHead` via `_ETHREAD.ThreadListEntry` (at offset `0x4A8` on 23H2 x64). The lookup walker has the canonical pattern:

```c
// kernel-mode driver — iterate threads of a target EPROCESS
PLIST_ENTRY head = &targetProcess->ThreadListHead;
for (PLIST_ENTRY le = head->Flink; le != head; le = le->Flink) {
    PETHREAD eth = CONTAINING_RECORD(le, ETHREAD, ThreadListEntry);
    HANDLE tid = eth->Cid.UniqueThread;
    UCHAR  state = eth->Tcb.State;
    // ...
}
```

The walk has to be done while holding the `_EPROCESS.RundownProtect` rundown reference (via `ExAcquireRundownProtection`) or under `PsLookupThreadByThreadId`'s reference scheme — otherwise an `_ETHREAD` could be freed mid-iteration. `_KTHREAD.ThreadListEntry` at offset `0x340` is a separate link — it threads into `_KPRCB`'s per-CPU thread tracker, used by `BalanceSetManager` to scan threads owned by a given LP.

---

## Version Differences in the Layout

The field offsets above are 23H2-specific; significant moves include:

| Version Change | What Moved |
|---|---|
| Win 7 → Win 8 | `_KTHREAD.ApcState` shifted by 16 bytes to accommodate a new `WaitRegisterContext` field used by the AutoBoost mechanism |
| Win 10 1607 | `_KTHREAD.SchedulingGroup` added (for `_KSCB` and DFSS) |
| Win 10 1709 | `_KTHREAD.PicoContext` added (Pico processes — WSL1) |
| Win 11 22H2 | `_TEB.LowFragHeapDataSlot` and several mitigation-control fields appended at the end of the TEB |
| Win 11 24H2 | `_KTHREAD.UmsContext` removed (UMS deletion); the bytes are now reused for unrelated bookkeeping. Any kernel module that hardcodes the UMS offset will read garbage |

---

## Detection / Red-Team Angles

1. **Win32StartAddress heuristic**: `_ETHREAD.Win32StartAddress` (at `0x600`) is set by `PspUserThreadStartup` to the original entry the caller asked for. Compare against `NtQuerySystemInformation(SystemModuleInformation)` ranges — start addresses inside unbacked memory (`MEM_PRIVATE`) are a classic injection IOC.
2. **ThreadHideFromDebugger flag**: bit 2 of `_ETHREAD.CrossThreadFlags`. Set via `NtSetInformationThread(ThreadHideFromDebugger)`. Defensive scanners scan for threads with this bit set in attached debuggers.
3. **`KTHREAD.Teb == NULL` for system threads** (those created by `PsCreateSystemThread`); a non-system process with a thread whose TEB is NULL is very unusual.
4. **TID spoofing**: `TEB.ClientId` is writable from user-mode (the process owns its TEBs). Loggers that key off the TEB will be fooled. Always cross-check with `GetThreadId(hThread)` (which goes through `NtQueryInformationThread(ThreadBasicInformation)`).

---

## Blue-Team Checks

- `_ETHREAD.CreateTime` (offset `0x440`) should be >= the parent process's `CreateTime`. A thread older than its process is a red flag — likely the result of `NtCreateThreadEx` against a target whose `_EPROCESS.CreateTime` was rolled.
- `_ETHREAD.Cid.UniqueProcess == _EPROCESS.UniqueProcessId`. If they diverge, the thread was attached or migrated using `NtCreateThreadEx` cross-process and someone hand-patched the CID.
- `_ETHREAD.IrpList` (offset `0x580`) lists in-flight IRPs; a thread that exited while holding an IRP causes `BUGCODE_PSS_MESSAGE_SIGNATURE` — handy when triaging crash dumps.

---

## Pitfalls

1. **Hardcoding offsets**: every Windows minor release shifts `_KTHREAD` fields. Always resolve at runtime with `RtlGetVersion` + a per-version offset table, or with `dt` in a debugger.
2. **Forgetting `KeStackAttachProcess`**: reading user-mode TEB fields of another process while attached to the wrong `KPROCESS` reads the current address space's data. Always attach first.
3. **Dereferencing `_KTHREAD.Teb` from a system thread**: it is `NULL`. Will bugcheck `KERNEL_MODE_EXCEPTION_NOT_HANDLED`.
4. **Mixing `_KPROCESS` and `_EPROCESS` pointers**: `_KTHREAD.Process` is `PKPROCESS`. To get the Executive view, cast: `(PEPROCESS)kth->Process` — safe only because `_KPROCESS` is at offset 0 of `_EPROCESS`.
5. **Walking `ThreadListHead` without rundown protection**: races against `PspExitThread`; deref-after-free is the typical fallout.
6. **Confusing the two `ThreadListEntry`s**: `_KTHREAD` has one (per-CPU) and `_ETHREAD` has one (per-process). They live at different offsets and link different lists.

---

## WinDbg Commands

```
!thread <ETHREAD>                               ; dump thread details
dt nt!_ETHREAD <addr>                           ; full ETHREAD layout
dt nt!_KTHREAD <addr>                           ; full KTHREAD layout
dt ntdll!_TEB @$teb                             ; TEB from user-mode context
!teb                                            ; formatted TEB dump
!apc <ETHREAD>                                  ; pending APCs
!ready                                          ; ready queues per CPU
!running                                        ; currently running threads per CPU
~* k                                            ; all threads' call stacks (user-mode)
.thread <ETHREAD>                               ; set implicit thread context
dt nt!_KAPC_STATE <addr>                        ; APC state dump
dt nt!_KWAIT_BLOCK <addr>                       ; wait block layout
!process 0 4                                    ; all processes with thread details
dps nt!KeServiceDescriptorTable                 ; SSDT base (normal)
dps nt!KeServiceDescriptorTableShadow           ; SSDT shadow (win32k)
```

---

## Quick Revision Summary

| Concept | Key Point |
|---|---|
| `_KTHREAD` | Scheduler view; embedded as `Tcb` at offset 0 of `_ETHREAD` |
| `_ETHREAD` | Executive view; `Cid`, `Win32StartAddress`, `CrossThreadFlags`, `IrpList` |
| `_TEB` | User-mode; `gs:[0]` on x64; `ClientId`, `PEB`, `TlsSlots`, `LastErrorValue` |
| `KTHREAD.Teb` | Pointer from kernel struct to user-mode TEB |
| `TEB.Self` | Circular self-reference at `NtTib.Self` (`gs:[0x30]`) |
| `ServiceTable` | Normal SSDT vs Shadow (win32k); flipped by `PsConvertToGuiThread` |
| `ApcState` | Dual list: `[0]`=kernel APCs, `[1]`=user APCs; saved during `KeStackAttachProcess` |
| `Priority` triplet | `Priority` (effective) / `BasePriority` (set) / `Saturation` (-1/0/+1 snap) |
| `CrossThreadFlags` | 14-bit atomic field; `HideFromDebugger` (bit 2), `BreakOnTermination` (bit 5) |
| `KTHREAD.State` | 10 values: Initialized/Ready/Running/Standby/Terminated/Waiting/... |
| `KWAIT_BLOCK` | Per-wait-object block; `BlockState` transitions atomically for wait satisfaction |
| `_KSCB` | DFSS scheduling control block; `RankBias` adjusts effective priority |
| `PspCidTable` | Global handle table for PID/TID allocation; increments of 4 |
| Dual stacks | Kernel (~24 KiB fixed, non-paged) + User (1 MB reserve, guard-page growth) |
| `Win32StartAddress` | Injection IOC: address outside any module = suspicious |
| TID spoofing | `TEB.ClientId` writable from user-mode; trust `ETHREAD.Cid` |
| `KPRCB.ReadyListHead[32]` | Per-CPU priority-indexed ready queues; `ReadySummary` bitmask |
| Win 7 scheduler | Split `KiDispatcherLock` into per-CPU, per-thread, per-object locks |
| `!thread` / `!teb` | Primary WinDbg inspection commands |

![Thread State Machine](assets/Lesson-01-thread-state-machine.svg)

![TEB & TLS Internals](assets/Lesson-01-teb-tls-internals.svg)
