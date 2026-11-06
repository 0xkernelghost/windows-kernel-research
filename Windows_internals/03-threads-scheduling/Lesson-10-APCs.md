# Lesson 10 — APCs (Asynchronous Procedure Calls)

> **Module 3 — Threads & Scheduling**
> Master APCs — special vs regular kernel APCs, user APCs, alertable wait, QueueUserAPC, NtQueueApcThread, and APC injection.

---

## 1. What's an APC?

An APC is a function that gets executed in the context of a target thread, usually as a side-effect of an event. They are fundamental in:

- **I/O completion routines.**
- **Thread suspension/resumption mechanism.**
- **ALPC dispatch.**
- **DLL loading on threads.**

---

## 2. Categories

### Kernel-mode Special APCs

- Run at **IRQL = APC_LEVEL**.
- Cannot be disabled by user-mode.
- Used for forced operations (delete pending, async I/O completion).

### Kernel-mode Regular APCs

- Run at **IRQL = APC_LEVEL**.
- Can be disabled by `KeEnterCriticalRegion` / `KeLeaveCriticalRegion`.

### User-mode APCs

- Run at **IRQL = PASSIVE_LEVEL**, in user-mode (right before returning from a wait).
- Only delivered when the thread does an **alertable wait** (`*Ex` family with `bAlertable=TRUE`).
- Used by I/O completion routines (`ReadFileEx`, `WriteFileEx`).

---

## 3. `_KAPC_STATE`

```
KTHREAD.ApcState : KAPC_STATE
   ApcListHead[2]    ; [0] = kernel APCs, [1] = user APCs
   Process           ; back-ptr
   KernelApcInProgress
   KernelApcPending
   UserApcPending
```

The dual `ApcListHead` — index 0 for kernel, 1 for user.

---

## 4. Queueing

### Kernel-mode (driver)

```c
PKAPC apc = ExAllocatePool2(POOL_FLAG_NON_PAGED, sizeof(KAPC), 'kapc');
KeInitializeApc(apc, targetThread, OriginalApcEnvironment,
    KernelRoutine, RundownRoutine, NormalRoutine,
    UserMode,    // or KernelMode
    arg1);
KeInsertQueueApc(apc, arg2, arg3, 0);
```

### User-mode

```c
QueueUserAPC(MyApcFunc, hThread, (ULONG_PTR)arg);
```

The target thread will execute `MyApcFunc(arg)` only when it does an alertable wait:

```c
WaitForSingleObjectEx(h, INFINITE, TRUE);   // alertable
SleepEx(0, TRUE);                             // alertable
WaitForMultipleObjectsEx(..., TRUE);
MsgWaitForMultipleObjectsEx(..., MWMO_ALERTABLE);
```

Returns `WAIT_IO_COMPLETION` (0xC0) when the wait was woken by APC.

---

## 5. `NtQueueApcThread` — Native

Lower-level than `QueueUserAPC`. Used by some loaders:

```c
NtQueueApcThread(hThread, ApcRoutine, arg1, arg2, arg3);
```

Variant `NtQueueApcThreadEx` (Win 8+) supports alertable + special flag.

---

## 6. APC Injection

A classical injection technique:

1. Find a thread of target process that is in alertable wait (e.g., a worker thread waiting on IOCP — it's alertable).
2. `OpenThread(THREAD_SET_CONTEXT, ...)`.
3. Allocate memory in target with `VirtualAllocEx`, write shellcode.
4. `QueueUserAPC` with `LoadLibraryW` + path-to-evil-DLL, OR with shellcode pointer directly.
5. Wait for the alertable wait to fire.

---

## 7. EarlyBird APC Injection

Variant: target a freshly-spawned process (`CREATE_SUSPENDED`) before its initial thread runs anything. Queue APC, then resume thread. APC fires before any anti-malware DLL gets a chance to set up hooks.

---

## 8. Why APC over `CreateRemoteThread`?

- Less suspicious in EDR (no Sysmon EID 8).
- Works against PPL kernel-side if you can inject the APC from kernel (driver).

---

## 9. `NtAlertThreadByThreadId` (Win 8+)

A simpler way to wake an alertable thread without queueing actual APC:

```c
NtAlertThreadByThreadId(tid);
```

Less powerful (no callback) but useful for cancellation patterns.

---

## 10. Pseudocode for APC Dispatch

```
KiDeliverApc:
  if KernelApcPending and IRQL <= APC_LEVEL:
    deliver kernel APCs (raise IRQL = APC_LEVEL)
  if UserApcPending and was alertable wait:
    transition to user-mode
    push KiUserApcDispatcher frame
    set RIP to KiUserApcDispatcher
```

`KiUserApcDispatcher` (in ntdll) calls the user APC routine, then unwinds to the wait return point with `WAIT_IO_COMPLETION` status.

A few mechanics make this concrete. `QueueUserAPC` is a thin wrapper around `NtQueueApcThread`, which allocates a `KAPC` (or pulls one from a per-thread cache) and calls `KeInsertQueueApc`. That routine acquires the target's APC queue spinlock, sets `_KAPC_STATE.UserApcPending = TRUE`, links the APC into `ApcListHead[1]`, and — crucially — checks whether the target is currently in an alertable kernel wait. If yes, the kernel issues a `KeAlertThread`-equivalent which transitions the wait to `STATUS_USER_APC`, unblocks the thread, and the eventual return to user-mode passes through `KiUserApcDispatcher`. If the target is not alertable, the APC just sits on the list — exactly the behaviour you observe below.

The dispatcher itself is one of the few ntdll routines whose entry RIP is constructed manually by the kernel via `KeInitializeApc(... NormalRoutine=KiUserApcDispatcher ...)`. The kernel pushes a synthetic trap frame onto the user stack containing the original `CONTEXT` (so the wait return can be resumed), and seeds `RCX` = user-APC function, `RDX`/`R8`/`R9` = the three `ULONG_PTR` arguments. After your routine returns, `KiUserApcDispatcher` calls `NtContinue` with the saved `CONTEXT`, which the kernel uses to atomically restore registers and resume the wait, this time returning `WAIT_IO_COMPLETION` (0xC0) to the caller.

---

## 11. Detection

- Cross-process `NtQueueApcThread` → ETW + EDR notify.
- Sysmon doesn't have a specific event for APC (yet); some EDRs hook `NtQueueApcThread`.
- Look for unbacked-memory APC routines (RIP outside any module).

---

## 12. Deep Dive — APC Injection Variants

### Classic APC Injection

1. `OpenProcess(PROCESS_VM_OPERATION | PROCESS_VM_WRITE | PROCESS_QUERY_INFORMATION, ..., pid)`.
2. `VirtualAllocEx` in target with `PAGE_EXECUTE_READWRITE` → write shellcode.
3. Open a thread of target: `OpenThread(THREAD_SET_CONTEXT, ..., tid)`.
4. `QueueUserAPC(shellcode, hThread, 0)`.
5. Wait for the target thread to enter alertable wait — when it does, the APC fires.

The catch: many threads NEVER enter alertable wait (most worker threads call `WaitForSingleObject(h, INFINITE)`, NOT the `Ex` variant). So APC injection often picks specific known-alertable threads (e.g., `RpcServerListen` workers).

### `NtQueueApcThreadEx` — Non-Alertable Bypass (Win 7+)

```c
NtQueueApcThreadEx(hThread,
    QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC,    // (or NULL)
    pfn, arg1, arg2, arg3);
```

With `QueueUserAPC2(..., QUEUE_USER_APC_CALLBACK_DATA_CONTEXT)` (Win 11+) or `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC`, the APC fires even without an alertable wait — at the next safe user-mode transition.

This is called a "**special user APC**". Adversaries love it because they don't need to wait/find an alertable thread.

### EarlyBird APC Injection

Variant of APC injection targeting a freshly-spawned (suspended) process:

1. `CreateProcessW(L"target.exe", ..., CREATE_SUSPENDED, ..., &pi)`.
2. Allocate memory in target, write shellcode.
3. `QueueUserAPC(shellcode, pi.hThread, 0)`.
4. `ResumeThread(pi.hThread)`.

When the initial thread starts running, it first goes through `LdrInitializeThunk`. Once it does an alertable wait (which `LdrpInitializeProcess` does internally during DLL init), the queued APC fires — BEFORE `main()` runs, often before EDR DLLs even get a chance to fully initialize.

### Atom Bombing (Historical, Now Mostly Blocked)

A famous APC-injection variant (BreakingMalware 2016):

1. Write shellcode to target via Global Atom Table (a shared per-session storage).
2. `NtQueueApcThread` to call `NtSetContextThread` in the target → controls RIP.
3. RIP set to a small ROP stub that calls `GlobalGetAtomName` → retrieves attacker's data.

Microsoft mitigated atom-table abuse via various means. Still illustrates the creativity around APC.

---

## 13. Earlier vs Special User APC Threat-Modeling

| Variant | Needs alertable wait? | EDR visibility |
|---------|-----------------------|----------------|
| Classic `QueueUserAPC` | yes | low (most EDRs don't alert on routine APCs) |
| `NtQueueApcThreadEx` with `SPECIAL_USER_APC` | no | higher (Win 11 EDR catches this flag) |
| Kernel APC via driver | n/a | depends on driver visibility |

---

## 14. Defense via Callbacks

- `PsSetCreateThreadNotifyRoutineEx` fires when threads are created, NOT on APC queue.
- `ObRegisterCallbacks` can intercept `OpenThread(THREAD_SET_CONTEXT)` — the typical predecessor to APC injection. Strip the access mask.
- Microsoft Defender hooks `NtQueueApcThread` in its in-process minifilter component for telemetry.

---

## 15. APIs Reference

| API | Use |
|-----|-----|
| `QueueUserAPC` | User-mode injection |
| `QueueUserAPC2` (Win 11+) | With special-user-mode flag |
| `NtQueueApcThread` | Native |
| `NtQueueApcThreadEx` | + flags |
| `NtAlertThread` | Wake target |
| `NtTestAlert` | Self-deliver pending alert |
| `KeInitializeApc` / `KeInsertQueueApc` | Kernel |
| `IoQueueWorkItem` | Queue work to system worker thread |
| `WaitForSingleObjectEx`, `SleepEx` | Alertable wait |

---

## 16. Code in Practice — `apc_demo.cpp`

This snippet demonstrates the alertable-wait gating of user APCs. A worker thread first sits in a non-alertable `WaitForSingleObject` for 1 second — during this window the main thread queues an APC against it, which the kernel parks in `ApcListHead[1]` and never delivers. The worker then drops into an alertable `SleepEx(INFINITE, TRUE)`, at which point the kernel immediately fires the queued APC, the routine runs, and `SleepEx` returns `WAIT_IO_COMPLETION`.

```cpp
// cl /W4 /EHsc apc_demo.cpp
#include <windows.h>
#include <stdio.h>

static volatile LONG g_apcRan = 0;

static VOID CALLBACK MyApc(ULONG_PTR p) {
    InterlockedExchange(&g_apcRan, 1);
    printf("[apc] tid=%lu arg=0x%zx\n", GetCurrentThreadId(), (size_t)p);
}

static DWORD WINAPI Worker(LPVOID) {
    printf("[worker] tid=%lu non-alertable wait...\n", GetCurrentThreadId());
    HANDLE ev = CreateEventW(NULL, FALSE, FALSE, NULL);
    DWORD r1 = WaitForSingleObject(ev, 1000);   // NOT alertable
    printf("[worker] non-alertable returned %lu  apcRan=%ld\n", r1, g_apcRan);

    printf("[worker] alertable sleep...\n");
    DWORD r2 = SleepEx(INFINITE, TRUE);         // alertable
    printf("[worker] alertable returned 0x%lx  apcRan=%ld\n", r2, g_apcRan);
    CloseHandle(ev);
    return 0;
}

int main(void) {
    HANDLE h = CreateThread(NULL, 0, Worker, NULL, 0, NULL);
    Sleep(200);  // let worker enter the non-alertable wait
    DWORD ok = QueueUserAPC(MyApc, h, 0xDEAD);
    printf("[main] QueueUserAPC ok=%lu\n", ok);
    WaitForSingleObject(h, INFINITE);
    CloseHandle(h);
    return 0;
}
```

The expected output sequence: the non-alertable wait times out after 1000 ms with `r1 = WAIT_TIMEOUT` (0x102) and `apcRan = 0` (the APC is queued but undelivered), then `SleepEx` returns `r2 = WAIT_IO_COMPLETION` (0xC0) with `apcRan = 1` after the routine fires. `SleepEx(INFINITE, TRUE)` is the canonical way to "drain pending APCs and continue" — replace the worker's wait targets with completion ports or events as appropriate, but keep the `bAlertable = TRUE` to participate in APC delivery.

---

## 17. `_KAPC` Layout

```
nt!_KAPC
   +0x000 Type                : UChar               ; ApcObject = 0x12
   +0x001 AllFlags            : UChar
   +0x002 Size                : UInt2B              ; sizeof(_KAPC)
   +0x004 SpareByte0          : UChar
   +0x008 Thread              : Ptr64 _KTHREAD     ; target
   +0x010 ApcListEntry        : _LIST_ENTRY        ; on KAPC_STATE.ApcListHead
   +0x020 Reserved            : [3] Ptr64 Void
   +0x038 NormalRoutine       : Ptr64               ; the "user" callback
   +0x040 RundownRoutine      : Ptr64               ; cancellation path
   +0x048 KernelRoutine       : Ptr64               ; runs before NormalRoutine
   +0x050 NormalContext       : Ptr64 Void          ; arg passed to NormalRoutine
   +0x058 SystemArgument1     : Ptr64 Void
   +0x060 SystemArgument2     : Ptr64 Void
   +0x068 ApcStateIndex       : Char                ; 0 = original, 1 = attached
   +0x069 ApcMode             : Char                ; UserMode/KernelMode
   +0x06A Inserted            : UChar               ; 1 if on a list
```

Five callback slots warrant attention:

- **`KernelRoutine`** runs at `APC_LEVEL` in kernel mode regardless of `ApcMode`. It is the "preamble" — typically used to do per-APC bookkeeping or to free the `KAPC` structure itself.
- **`NormalRoutine`** is the actual user-visible callback. For a user-mode APC, this is the `PAPCFUNC` pointed at by `QueueUserAPC`. The kernel does not call it directly; it stashes the pointer in the trap frame and lets `KiUserApcDispatcher` invoke it in user mode.
- **`RundownRoutine`** runs if the thread terminates while the APC is queued. The `KAPC` is removed from the list, the routine fires (still at `APC_LEVEL` kernel mode), and the structure can be freed.
- **`NormalContext`** is the first argument passed to `NormalRoutine`. For user APCs, this is the `ULONG_PTR dwData` argument to `QueueUserAPC`.
- **`SystemArgument1`/`2`** are two additional `ULONG_PTR`s passed to `NormalRoutine`. Used by `NtQueueApcThreadEx` to forward extra args.

---

## 18. `_KAPC_STATE` Layout

```
nt!_KAPC_STATE
   +0x000 ApcListHead         : [2] _LIST_ENTRY    ; [0] = kernel, [1] = user
   +0x020 Process             : Ptr64 _KPROCESS
   +0x028 InProgressFlags     : UChar              ; KernelApcInProgress, etc.
   +0x029 KernelApcPending    : UChar              ; bit set when any kernel APC ready
   +0x02A SpecialApcPending   : UChar              ; for special user APCs (Win 11)
   +0x02B UserApcPending      : UChar              ; bit set when any user APC ready
```

Each thread has two `KAPC_STATE`s. `_KTHREAD.ApcState` is the active one (typically the original — the one matching `_KTHREAD.Process`). `_KTHREAD.SavedApcState` holds the previous state when the thread is attached to a different process via `KeStackAttachProcess`. The two-state design is how cross-process operations preserve the original thread's APC queue: attaching saves to `SavedApcState`, switches `ApcState.Process` to the target, and after detach restores.

Critically, `UserApcPending` is the bit that `KiSystemServiceExit` checks before returning to user mode. If set and the thread is in an alertable state, the return path detours through `KiInitializeUserApc` → `KiUserApcDispatcher` instead of straight back to the caller. That single bit is the gate for all user-mode APC delivery.

---

## 19. Full APC Dispatch Call Graph

```
KeInitializeApc                        ; user code or driver builds KAPC
   |
   v
KeInsertQueueApc                       ; link onto ApcListHead, set Pending bit
   |
   v
(target thread later transitions to alertable wait, or returns to user mode)
   |
   +-- if target is in alertable wait:
   |     KiSignalApcInProgress
   |        KiUnwaitThread (STATUS_USER_APC)
   |        KiDeferredReadyThread -> Ready
   |
   v
(thread runs, reaches a kernel-to-user transition such as KiServiceExit2)
   |
   v
KiCheckForKernelApcDelivery            ; flush kernel APCs first
   |
   v
KiInitializeUserApc                    ; set up the user-mode trap frame
   |   - Save caller's CONTEXT to user stack
   |   - Push KiUserApcDispatcher as the trampoline RIP
   |   - RCX = NormalRoutine, RDX/R8 = SystemArgument1/2,
   |     R9 = saved CONTEXT pointer (for NtContinue)
   |
   v
(return to user mode at KiUserApcDispatcher)
   |
   v
ntdll!KiUserApcDispatcher
   |   - Invoke NormalRoutine(NormalContext, SystemArgument1, SystemArgument2)
   |   - When it returns, call NtContinue(savedContext)
   |
   v
nt!NtContinue                          ; restore the original wait return path
   |
   v
(wait returns to caller with STATUS_USER_APC -> WAIT_IO_COMPLETION)
```

The single most-important detail is what triggers user APC delivery:

1. **Thread is in an alertable wait** (`bAlertable = TRUE` in `WaitForSingleObjectEx`/etc.). The kernel breaks the wait and runs the APC immediately.
2. **Thread returns from a syscall** (`KiSystemServiceExit`) and `UserApcPending == TRUE`. The kernel detours via `KiInitializeUserApc` before resuming user code.
3. **(Win 11+) Thread runs `NtTestAlert`**, which forcibly drains pending APCs. Used by `KiUserApcDispatcher` after running an APC to check for chained delivery.

Without any of these, a queued user APC sits indefinitely. That's exactly the behaviour the code-in-practice snippet demonstrates.

---

## 20. `KWAIT_REASON`s Relevant to APC Delivery

| Reason | Alertable? | APC delivered? |
|--------|-----------|----------------|
| `UserRequest` (non-alertable) | No | No |
| `WrUserRequest` | Yes | Yes |
| `DelayExecution` (Sleep) | No | No |
| `WrDelayExecution` (SleepEx) | Yes | Yes |
| `Queue` (GetQueuedCompletionStatus) | No | No |
| `WrQueue` (GetQueuedCompletionStatusEx with alertable) | Yes | Yes |
| `WrLpcReceive` | Yes | Yes |
| `Suspended` | No | No |
| `WrAlertByThreadId` (WaitOnAddress) | Yes (since 24H2) | Yes (since 24H2) |

The "Wr" (Wait Reason, paired) variants indicate the user-mode-paired version of the wait; they are inherently alertable. The non-Wr variants are kernel-internal waits and not alertable.

---

## 21. Special User APCs (Win 8.1+)

Classic APCs need an alertable wait. Special user APCs (introduced in Win 8.1, broadly usable via `NtQueueApcThreadEx` with `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC` on Win 11 22H2+) bypass the alertable requirement. The dispatch happens on **any user-mode transition**, alertable or not.

**Mechanism:**

- Queueing path is identical, except `_KAPC_STATE.SpecialApcPending` is set instead of `UserApcPending`.
- `KiSystemServiceExit` and `KiServiceExit2` check `SpecialApcPending` **before** the alertable check. If set, dispatch unconditionally.
- The user-mode trampoline is the same `KiUserApcDispatcher`.

The implication for adversaries: special user APCs land on any thread of the target process at the next kernel-to-user transition, which happens on every syscall — frequently. Classical user APCs sat unfired on most threads because most threads never alertable-wait. Special APCs fire reliably and stealthily.

**Defensive controls in Win 11 22H2+:**

- ETW-Ti event 21 (`QueueApcThreadEx` with special flag) — fires on every special-APC queue, captures source/target/routine.
- `PsSetCreateProcessNotifyRoutineEx2` lets EDR observe special-APC-related state changes per-process.

---

## 22. Worked Example — Special User APC Injection Lifecycle

Adversary in `attacker.exe` (PID 5000) targets `victim.exe` (PID 6000). Goal: run shellcode in victim without `CreateRemoteThread`.

1. Attacker `OpenProcess(PROCESS_VM_OPERATION | PROCESS_VM_WRITE | PROCESS_QUERY_INFORMATION, FALSE, 6000)` → `hProc`.
2. `VirtualAllocEx(hProc, NULL, sizeof(shellcode), MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE)` → `remoteAddr`.
3. `WriteProcessMemory(hProc, remoteAddr, shellcode, sizeof(shellcode), NULL)`.
4. Enumerate victim threads via `Thread32First`/`Next` over `CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0)`. Pick **any thread** (no need to find alertable one).
5. `OpenThread(THREAD_SET_CONTEXT, FALSE, tid)` → `hThread`.
6. `NtQueueApcThreadEx(hThread, QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC, remoteAddr, 0, 0, 0)`.
7. Kernel queues a `KAPC` with `NormalRoutine = remoteAddr`, sets `SpecialApcPending = TRUE` on the target thread.
8. Next time the victim thread does anything requiring a kernel transition — a syscall for any reason — the special-APC check fires, dispatches `KiUserApcDispatcher`, runs `remoteAddr` in user mode.
9. Shellcode executes inside victim. After return, `NtContinue` resumes the thread at the syscall return point as if nothing happened.

**What the defender sees:**

- `Microsoft-Windows-Kernel-Process` ETW event 21 (since 22H2): special-APC queue with source PID 5000, target PID 6000, routine `remoteAddr` (which is not a known module — red flag).
- No `CreateRemoteThread`, no thread-create callbacks, no Sysmon EID 8.
- Optional EDR-side `ObRegisterCallbacks` on `OpenThread` may catch step 5 if `THREAD_SET_CONTEXT` is requested.

This is why special-APC injection is the modern preferred technique for advanced adversaries — and why ETW-Ti event 21 became a high-priority detection signal in defender stacks.

---

## 23. APC Type Matrix

| APC type | IRQL | Mode | Triggered by | Disable mechanism |
|----------|------|------|-------------|-------------------|
| Kernel Special APC | `APC_LEVEL` | KernelMode | direct queue from driver | none (cannot disable) |
| Kernel Regular APC | `APC_LEVEL` | KernelMode | direct queue from driver | `KeEnterCriticalRegion` |
| User Regular APC | `PASSIVE_LEVEL` (in user mode) | UserMode | `QueueUserAPC` | non-alertable wait |
| Special User APC (Win 11+) | `PASSIVE_LEVEL` | UserMode | `NtQueueApcThreadEx` + `SPECIAL_USER_APC` | none — fires on any kernel-to-user transition |

The "disable" column matters for kernel work: a driver wanting to prevent kernel-mode APC reentrancy enters a critical region (`KeEnterCriticalRegion`) which blocks regular kernel APCs but not special ones. For special kernel APCs, the driver must raise IRQL above `APC_LEVEL`.

---

## 24. Pitfalls

1. **Non-alertable wait swallows classical user APCs.** The most common cause of "my APC never fires": the target thread is in `WaitForSingleObject` instead of `WaitForSingleObjectEx(... TRUE)`. The APC waits, the wait completes, the APC still sits queued. The thread must explicitly enter alertable state.

2. **APC ordering is FIFO per queue.** Multiple APCs queued to the same thread fire in queueing order — but kernel APCs always before user APCs (separate lists). Don't rely on cross-list ordering.

3. **`NtAlertThread` and `NtTestAlert` are not the same as APC.** `NtAlertThread` sets an alert flag; an alertable wait returns `STATUS_ALERTED` (not `WAIT_IO_COMPLETION`). `NtTestAlert` checks for and clears that flag, also draining queued APCs. These are not interchangeable with APC delivery.

4. **Special user APCs bypass `bAlertable` gating but not all controls.** Threads with `THREAD_HIDE_FROM_DEBUGGER` set still receive special APCs; the only way to opt out is via dedicated mitigation policy (Win 11 22H2 `ProcessUserApcInformation`).

5. **APC during `DllMain` is dangerous.** The loader lock is held during `DllMain`. An APC firing inside `DllMain` (possible with EarlyBird) can deadlock if the APC tries to load another DLL.

6. **`QueueUserAPC` doesn't preserve nonvolatile regs across the APC routine.** The routine is called as a normal function, so callee-save regs are restored on its return. But the caller (in the wait) sees nonvolatiles as preserved across the entire wait — including the APC. This works because `KiUserApcDispatcher` saves and restores the wait's `CONTEXT` around the call.

7. **APC routine cannot return through `KiUserApcDispatcher` if it modifies the saved `CONTEXT`.** If the routine wants to redirect execution (e.g., to shellcode), it should call `NtContinue` itself or modify the `CONTEXT*` argument — direct return uses the unmodified saved context.

8. **EarlyBird timing window is shrinking.** Modern Win 11 EDRs hook `NtQueueApcThread` and inspect the `ApcRoutine` early in process startup. The "fire before EDR initializes" trick works only on slow EDRs.

---

## 25. FAQ

**Q. What's the difference between `QueueUserAPC` and `QueueUserAPC2`?**

`QueueUserAPC2` (Win 11+) accepts a flags parameter, including `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC` and `QUEUE_USER_APC_CALLBACK_DATA_CONTEXT`. The latter changes the callback signature to receive a `PAPC_CALLBACK_DATA` pointer with extended info. Classical `QueueUserAPC` is unchanged.

**Q. Why does `WAIT_IO_COMPLETION` have value 0xC0?**

That's `STATUS_USER_APC` rendered as a Win32 wait return. `STATUS_USER_APC = 0x000000C0` (informational, not error). Watch out: `0xC0000022` (`STATUS_ACCESS_DENIED`) starts the same way but is a full `NTSTATUS` error.

**Q. Can I queue an APC to my own thread?**

Yes — pass `GetCurrentThread()` as the handle. It will fire next time you enter an alertable wait. Useful for deferred cleanup patterns.

**Q. How many APCs can be queued?**

No hard limit beyond available memory. Each `KAPC` is ~120 bytes from non-paged pool. In practice, queueing thousands creates a backlog that the alertable-wait drain may take noticeable time to flush — observable as a multi-millisecond stall on the first `SleepEx` call.

**Q. Does `SuspendThread` clear queued APCs?**

No. The thread is parked but the APC queue is intact. On `ResumeThread`, if the thread is in an alertable wait, the APCs fire on resume.

**Q. Are APCs charged against any quota?**

The `KAPC` itself comes from non-paged pool, so it counts against `_EPROCESS.QuotaPoolUsage[NonPagedPool]`. A process queueing many APCs can run into quota limits. Not common in practice.

---

## 26. Version Differences

| Version | Change |
|---------|--------|
| **Win XP** | Classical APC mechanism; `QueueUserAPC` and alertable-wait gating |
| **Win Vista** | `NtQueueApcThreadEx` added with `UserApcOption` parameter |
| **Win 7** | `KAPC_STATE.SpecialApcPending` field exists but only used for kernel APCs |
| **Win 8** | `NtAlertThreadByThreadId` introduced. `NtTestAlert` semantics refined |
| **Win 8.1** | Special user APC plumbing first present (limited internal use) |
| **Win 10 1607** | `QueueUserAPC2` API introduced (limited surface) |
| **Win 11 22H2** | Special user APC made broadly accessible via `NtQueueApcThreadEx` + `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC` |
| **Win 11 23H2** | ETW-Ti event 21 added — emits on every special-APC queue |
| **Win 11 24H2** | APC delivery on `WrAlertByThreadId` (WaitOnAddress) waits enabled; AutoBoost coverage extended to APC-released keyed events. `ProcessUserApcInformation` mitigation policy added — a process can opt out of accepting special user APCs from non-protected callers |

---

## 27. Code in Practice — Variant B (`special_apc.cpp`)

This snippet illustrates the alertable-bypass property of special user APCs from a single-process self-test. The classical `QueueUserAPC` route is shown first as a control, then `NtQueueApcThreadEx` with `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC` shows the bypass.

```cpp
// cl /W4 /EHsc /O2 special_apc.cpp ntdll.lib
#include <windows.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

#define QUEUE_USER_APC_FLAGS_NONE              0x0
#define QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC  0x1

typedef NTSTATUS (NTAPI *PFN_NtQueueApcThreadEx)(
    HANDLE, ULONG, PVOID, PVOID, PVOID, PVOID);

static volatile LONG g_apcCount = 0;

static VOID NTAPI MyApc(ULONG_PTR p) {
    InterlockedIncrement(&g_apcCount);
    printf("[apc] tid=%lu arg=0x%zx count=%ld\n",
           GetCurrentThreadId(), (size_t)p, g_apcCount);
}

static DWORD WINAPI Worker(LPVOID) {
    // Phase 1: non-alertable wait. Classical APC will NOT fire.
    printf("[w] non-alertable WFSO for 600 ms\n");
    HANDLE ev = CreateEventW(NULL, FALSE, FALSE, NULL);
    WaitForSingleObject(ev, 600);
    printf("[w] phase 1 done, classical count=%ld\n", g_apcCount);

    // Phase 2: still non-alertable. Special APC SHOULD fire on syscall return.
    printf("[w] another non-alertable WFSO for 600 ms\n");
    WaitForSingleObject(ev, 600);
    printf("[w] phase 2 done, count=%ld\n", g_apcCount);

    CloseHandle(ev);
    return 0;
}

int main(void) {
    HANDLE ntdll = GetModuleHandleW(L"ntdll.dll");
    auto pNt = (PFN_NtQueueApcThreadEx)
        GetProcAddress(ntdll, "NtQueueApcThreadEx");
    if (!pNt) { puts("no NtQueueApcThreadEx"); return 1; }

    DWORD tid = 0;
    HANDLE h = CreateThread(NULL, 0, Worker, NULL, 0, &tid);

    Sleep(100);  // wait for worker to enter phase 1
    printf("[main] classical QueueUserAPC\n");
    QueueUserAPC(MyApc, h, 0x1111);

    Sleep(700);  // phase 1 has now completed without APC firing
    printf("[main] special APC via NtQueueApcThreadEx\n");
    NTSTATUS st = pNt(h, QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC,
                      (PVOID)MyApc, (PVOID)0x2222, NULL, NULL);
    printf("[main] NtQueueApcThreadEx status=0x%08lx\n", st);

    WaitForSingleObject(h, INFINITE);
    CloseHandle(h);
    printf("[main] final count=%ld\n", g_apcCount);
    return 0;
}
```

Expected output: after phase 1, `count == 0` (classical APC never fired because worker was non-alertable). After phase 2, `count == 1` (special APC fired on the next syscall return). On a system that does not support special user APCs (pre-22H2), the special path returns `STATUS_NOT_SUPPORTED` and the count stays at zero. The takeaway is that special APCs are unconditional delivery — the alertable gate has been removed for the special class.

---

## 28. Detection / Red-Team / Blue-Team

1. **Cross-process special-APC queue is the highest-fidelity injection signal on Win 11 22H2+.** ETW-Ti event 21 captures source/target PID, target TID, and the routine address. Routines outside any loaded module = injection.

2. **`OpenThread(THREAD_SET_CONTEXT)` followed by `NtQueueApcThread`** is the classical pattern; `ObRegisterCallbacks` can intercept the open call and strip `THREAD_SET_CONTEXT` from the access mask.

3. **APC routine in writable+executable memory is unconditionally suspicious.** Even legitimate APC use (CRT, threadpool) never has the routine in `PAGE_EXECUTE_READWRITE`. Enforce via `PROCESS_DEP_ENABLE` and `PROCESS_MITIGATION_DYNAMIC_CODE_POLICY`.

4. **EarlyBird detection:** hook process creation, scan for queued APCs on the initial thread before `ResumeThread`. If any are queued and the source is not the parent process (which legitimately queues setup APCs), flag.

5. **`ProcessUserApcInformation` mitigation (Win 11 24H2)** blocks special user APCs from non-PPL callers. Setting this on hardened processes (browsers, security agents) defeats the entire special-APC technique.

6. **Kernel-side APC visibility:** kernel APCs from drivers are invisible to user-mode telemetry but observable via DTrace or kernel ETW providers. APT actors using rootkits to queue kernel APCs evade user-mode EDR entirely.

---

## 29. Bonus — WinDbg Commands for APCs

```
0: kd> dt nt!_KAPC_STATE @$thread ApcState               ; active APC state
0: kd> dt nt!_KAPC_STATE @$thread SavedApcState           ; saved during attach
0: kd> !apc                                                ; dump pending APCs system-wide
0: kd> dl nt!_KAPC_STATE @$thread ApcState.ApcListHead[0] ; walk kernel APC list
0: kd> dl nt!_KAPC_STATE @$thread ApcState.ApcListHead[1] ; walk user APC list
0: kd> dt nt!_KAPC <apc_addr>                              ; inspect single APC
0: kd> dt nt!_KTHREAD @$thread ApcQueueable                ; can thread accept APCs?
0: kd> dt nt!_KTHREAD @$thread SpecialApcDisable           ; special APC disable count
0: kd> dt nt!_KTHREAD @$thread KernelApcDisable            ; regular kernel APC disable
0: kd> bp nt!KiUserApcDispatcher                           ; break on user APC dispatch
0: kd> bp nt!KeInsertQueueApc                              ; break on APC queue
0: kd> x ntdll!KiUserApcDispatcher                         ; user-mode dispatcher address
```

---

## 30. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | What's an APC | Function executed in target thread's context; fundamental to I/O, suspension, ALPC, DLL loading |
| 2 | Categories | 3 types: kernel special (forced), kernel regular (disableable), user (alertable-gated) |
| 3 | `_KAPC_STATE` | Dual `ApcListHead[2]`: [0]=kernel, [1]=user; `UserApcPending` is the delivery gate |
| 4 | Queueing | Kernel: `KeInitializeApc`+`KeInsertQueueApc`; User: `QueueUserAPC` (needs alertable wait) |
| 5 | `NtQueueApcThread` | Native lower-level; `NtQueueApcThreadEx` adds flags for special APCs |
| 6 | APC injection | Classic: `VirtualAllocEx` + `QueueUserAPC` to alertable thread |
| 7 | EarlyBird | `CREATE_SUSPENDED` → queue APC → `ResumeThread`; fires before EDR hooks |
| 8 | Why APC > `CreateRemoteThread` | No Sysmon EID 8; works against PPL from kernel |
| 9 | `NtAlertThreadByThreadId` | Wake alertable thread without APC; cancellation pattern |
| 10 | APC dispatch pseudocode | `KiDeliverApc` → `KiUserApcDispatcher` → `NtContinue`; synthetic trap frame |
| 11 | Detection | Cross-process `NtQueueApcThread` ETW; unbacked-memory routine = red flag |
| 12 | Injection variants | Classic, `NtQueueApcThreadEx` (no alertable needed), EarlyBird, Atom Bombing |
| 13 | Threat-modeling table | Classic=low EDR vis; Special=higher; Kernel APC=driver-dependent |
| 14 | Defense callbacks | `ObRegisterCallbacks` strips `THREAD_SET_CONTEXT`; Defender hooks `NtQueueApcThread` |
| 15 | API reference | 9 APIs: `QueueUserAPC`/`2`, `NtQueueApcThread`/`Ex`, `NtAlertThread`, `NtTestAlert`, kernel APIs |
| 16 | `apc_demo.cpp` | Non-alertable wait → APC parked; alertable `SleepEx` → APC fires, returns 0xC0 |
| 17 | `_KAPC` layout | 5 callbacks: `KernelRoutine`, `NormalRoutine`, `RundownRoutine`, `NormalContext`, `SystemArgument1/2` |
| 18 | `_KAPC_STATE` layout | Dual states: `ApcState` (active) + `SavedApcState` (during attach); `SpecialApcPending` (Win 11) |
| 19 | Full dispatch call graph | `KeInsertQueueApc` → `KiInitializeUserApc` → `KiUserApcDispatcher` → `NtContinue` |
| 20 | `KWAIT_REASON`s | "Wr" variants = alertable + APC delivered; non-Wr = not alertable |
| 21 | Special user APCs | Win 8.1+; bypass alertable; `SpecialApcPending` checked before `UserApcPending` |
| 22 | Special APC injection lifecycle | 9-step attack: pick any thread, `NtQueueApcThreadEx` + SPECIAL flag, fires on next syscall |
| 23 | APC type matrix | 4 types × IRQL × mode × trigger × disable mechanism |
| 24 | Pitfalls | 8 items: non-alertable swallow, FIFO ordering, `DllMain` deadlock, EarlyBird window shrinking |
| 25 | FAQ | 6 Q&A: `QueueUserAPC2`, 0xC0 value, self-APC, no limit, suspend ≠ clear, pool quota |
| 26 | Version differences | 10 entries: XP classical → 24H2 `ProcessUserApcInformation` mitigation |
| 27 | `special_apc.cpp` | Proves special APC fires on non-alertable thread; classical APC does not |
| 28 | Detection signals | 6 signals: ETW-Ti event 21, `ObRegisterCallbacks`, RWX memory, EarlyBird hook, `ProcessUserApcInformation`, kernel DTrace |

![APC Architecture & Dispatch](assets/Lesson-10-apc-architecture-dispatch.svg)

![APC Injection & Detection](assets/Lesson-10-apc-injection-detection.svg)
