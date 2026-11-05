# Lesson 03 — Thread State Machine

> **Goal:** know all thread states, transitions, and WaitReason values; learn to inspect them with WinDbg `!thread`.

![Thread State Machine](assets/Lesson-03-thread-states.svg)

---

## 1. States (KTHREAD.State)

| Value | Name | Description |
|-------|------|-------------|
| 0 | Initialized | Created, not yet runnable |
| 1 | Ready | On a ready queue; waiting for CPU |
| 2 | Running | Executing on a CPU |
| 3 | Standby | Next chosen for a CPU (one per CPU) |
| 4 | Terminated | Exited; waiting for cleanup |
| 5 | Waiting | Blocked on a dispatcher object or APC |
| 6 | Transition | Blocked on a kernel stack page-in |
| 7 | DeferredReady | Waiting for scheduler decision |

---

## 2. Transitions

```
Initialized → Ready                    KeReadyThread
Ready → Standby                        scheduler picks for a CPU
Standby → Running                      context switch in
Running → Ready                        preempted by higher priority
Running → Waiting                      called Wait*; signaled object
Running → Terminated                   ExitThread / kill
Waiting → Ready / DeferredReady        signal arrived
DeferredReady → Ready                  scheduler picks CPU
Transition → Ready                     stack paged in
```

---

## 3. WaitReason Values

When `State = Waiting`, `KTHREAD.WaitReason` tells you why:

| Value | Name | Meaning |
|-------|------|---------|
| 0 | Executive | Generic `Wait*` call |
| 1 | FreePage | Waiting for a free page |
| 2 | PageIn | Resolving a page fault |
| 3 | PoolAllocation | Waiting for pool |
| 4 | DelayExecution | `Sleep` / `KeDelayExecutionThread` |
| 5 | Suspended | `SuspendThread` |
| 6 | UserRequest | `WaitForSingleObject` etc. |
| 7 | EventPair | Event pair (rare) |
| 8 | Queue | I/O completion port |
| 9 | LpcReceive | ALPC / LPC receive |
| 10 | LpcReply | ALPC reply |
| 11 | VirtualMemory | VM operations |
| 12 | PageOut | Flushing pages out |
| 13 | RendezVous | Rendezvous primitive |
| 14 | Spare1..N | Reserved |

---

## 4. KWAIT_BLOCK Chain

When a thread waits on N objects (e.g., `WaitForMultipleObjects(N, ...)`):

- N `KWAIT_BLOCK`s allocated (typically on the thread's kernel stack).
- Each block linked to the corresponding object's `DispatcherHeader.WaitListHead`.
- `KTHREAD.WaitBlockList` points to the chain.
- When ANY object signals (and `WaitAny` mode), all blocks are unlinked atomically and the thread becomes Ready.

---

## 5. Inspecting

```
0: kd> !thread <ETHREAD>
THREAD ffffe50106e3f080  Cid 0150.0158  Teb: 00007ff8`...  Win32Thread: 0000000000000000
WAIT: (UserRequest) UserMode Non-Alertable
    ffff860007a8c920  NotificationEvent
Not impersonating
DeviceMap                 ffff8c0...
Owning Process            ffffe50106e2f080  Image:         smss.exe
...

0: kd> !ready
Processor 0: Ready Threads at priority 8
THREAD ...
THREAD ...

0: kd> dt nt!_KTHREAD <addr> State WaitReason WaitMode Alertable
   +0x184 State            : 0x5 ''
   +0x239 WaitReason       : 0x6 ''
   +0x23a WaitMode         : 0x1 ''
   +0x238 Alertable        : 0 ''
```

---

## 6. Wait Modes

- **KernelMode vs UserMode** — affects whether APCs can break the wait.
- **Alertable vs Non-Alertable** — alertable wait can be interrupted by user APC (returns `WAIT_IO_COMPLETION`).

```c
// alertable wait — can be interrupted by QueueUserAPC
WaitForSingleObjectEx(h, INFINITE, TRUE);
```

---

## 7. Scheduler & State Changes

State changes happen at `IRQL = DISPATCH_LEVEL` (with the scheduler dispatcher lock held). Code path:

- `KeWaitForXxx` → `KiCommitThreadWait` → `state = Waiting`.
- Object signals → `KiUnwaitThread` → `state = Ready/DeferredReady`.
- `KiSwapContext` → `state = Running`.

### Ready (1) vs DeferredReady (7)

The distinction is subtle and worth understanding. When `KiUnwaitThread` unblocks a thread, the scheduler does **not** immediately decide which CPU it will run on — that would require taking the per-CPU scheduler lock for the chosen LP, which the unblocker may not hold. Instead the thread is parked in **DeferredReady** and a `KiDeferredReadyThread` pass runs (usually on quantum end, on the wake path, or as a DPC) to evaluate `IdealProcessor`, current per-CPU load, NUMA affinity, and group affinity, then transitions it to **Ready** on the chosen CPU's `KPRCB.ReadyListHead[priority]` queue.

### Standby (3)

At most one thread per CPU sits in Standby, meaning "this is the next thread the dispatcher will switch to on this LP". If a higher-priority thread becomes ready before the switch occurs, the standby thread is bumped back to Ready without ever having run.

### Transition (6)

Rare on modern systems because kernel stacks are now usually resident, but historically the `BalanceSetManager` could swap an idle thread's kernel stack out to the page file. If something then needs to dispatch that thread, the state transitions to Transition while a page-in is requested; once the stack is back, the thread becomes Ready. You will mostly see this state on heavily memory-pressured systems.

---

## 8. Common Patterns

### A typical IOCP worker

```
Running → Waiting (Queue) → Ready → Running ...
```

### A CPU-bound thread getting preempted

```
Running → Ready (preempt by higher priority) → Standby → Running
```

### A thread that died unexpectedly

```
Running → Terminated (rundown pending refs)
```

---

## 9. Practical Relevance

- **Hung process diagnosis:** `!thread` on each thread reveals what each is waiting for. Stuck on `LpcReceive` to a server = server problem. Stuck on `Mutant` = deadlock.
- **CPU usage analysis:** `!ready` shows scheduler queues per CPU. If priority N has many ready threads, that's contention.
- **Detect anomalous threads:** a thread `Suspended` for hours with `Win32StartAddress` in heap memory = injection candidate.

---

## 10. Code in Practice — thread_states.cpp

`NtQuerySystemInformation(SystemProcessInformation, ...)` returns a chain of `SYSTEM_PROCESS_INFORMATION` records, each followed by an array of `SYSTEM_THREAD_INFORMATION` entries. The thread record exposes `ThreadState` (the `KTHREAD.State` value above) and `WaitReason` directly, which is how Task Manager and Process Explorer light up their state columns without a kernel debugger. The snippet walks the current process's threads and prints these two fields.

```cpp
// cl /W4 /EHsc thread_states.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <vector>

#pragma comment(lib, "ntdll.lib")

extern "C" NTSTATUS NTAPI NtQuerySystemInformation(
    ULONG, PVOID, ULONG, PULONG);

static const char* StateName(ULONG s) {
    static const char* n[] = {"Initialized","Ready","Running","Standby",
        "Terminated","Waiting","Transition","DeferredReady"};
    return s < 8 ? n[s] : "?";
}

int main(void) {
    std::vector<BYTE> buf(1 << 20);
    ULONG ret = 0;
    NTSTATUS st;
    while ((st = NtQuerySystemInformation(5 /*SystemProcessInformation*/,
            buf.data(), (ULONG)buf.size(), &ret)) == 0xC0000004 /*INFO_LENGTH*/)
        buf.resize(buf.size() * 2);
    if (st < 0) { printf("NTSTATUS=0x%08lx\n", st); return 1; }

    DWORD myPid = GetCurrentProcessId();
    auto* p = (SYSTEM_PROCESS_INFORMATION*)buf.data();
    while (true) {
        if (HandleToULong(p->UniqueProcessId) == myPid) {
            printf("PID %lu  Threads=%lu\n", myPid, p->NumberOfThreads);
            auto* t = (SYSTEM_THREAD_INFORMATION*)(p + 1);
            for (ULONG i = 0; i < p->NumberOfThreads; ++i) {
                printf("  TID %5lu  State=%-13s  WaitReason=%lu\n",
                       HandleToULong(t[i].ClientId.UniqueThread),
                       StateName(t[i].ThreadState),
                       (ULONG)t[i].WaitReason);
            }
            break;
        }
        if (!p->NextEntryOffset) break;
        p = (SYSTEM_PROCESS_INFORMATION*)((BYTE*)p + p->NextEntryOffset);
    }
    return 0;
}
```

When you run it from a single-threaded console app you will see your main thread as `Running` (it is the one calling `NtQuerySystemInformation`) and any worker threads typically as `Waiting` with `WaitReason = 6` (`UserRequest`). Spawn a `CreateThread(... Sleep(INFINITE) ...)` before the call to see `WaitReason = 4` (`DelayExecution`). The snapshot is a single point in time and per-thread state may have changed by the time you print it, but the distribution across many runs reveals what each subsystem (TLS, runtime, CRT, threadpool) keeps doing.

---

## 11. Scheduler Call Graph for State Transitions

The state field of `_KTHREAD.State` is one of the most-frequently-updated bytes in the kernel because every single scheduler decision either flips it or reads it. The relevant entry points form a small but tightly-coupled call graph:

```
KeWaitForSingleObject / KeWaitForMultipleObjects
  -> KiCommitThreadWait
     -> Sets KTHREAD.State = Waiting
     -> Links KWAIT_BLOCKs into each object's DispatcherHeader.WaitListHead
     -> Inserts thread into the per-CPU "wait list" via KiInsertWaitList
     -> Yields with KiSwapThread (calls KiSelectNextThread, KiSwapContext)

<object signaled> e.g. KeSetEvent, KeReleaseMutex, KeReleaseSemaphore
  -> KiWaitTest / KiSignalThread
     -> walks DispatcherHeader.WaitListHead
     -> picks satisfied wait blocks
     -> calls KiUnwaitThread for each waiter

KiUnwaitThread
  -> KTHREAD.State = DeferredReady
  -> KiDeferredReadyThread
     -> Evaluates IdealProcessor, GroupAffinity, current LP load
     -> Chooses target LP
     -> Acquires KPRCB.PrcbLock for the chosen LP
     -> KiQueueReadyThread: KTHREAD.State = Ready;
        inserts into KPRCB.ReadyListHead[priority]
     -> If incoming priority > current LP's running thread's priority,
        request preemption via KiRequestSoftwareInterrupt(DISPATCH_LEVEL)

KiDispatchInterrupt (the DPC/dispatch ISR)
  -> Drains DPC queue
  -> If KPRCB.NextThread != NULL, run KiSwapThread to context-switch in
  -> Otherwise call KiSelectNextThread to pick the head of ReadyListHead
  -> KiQueueReadyThread re-parks the outgoing thread (or marks it Waiting/Terminated)
  -> KiSwapContext performs the register/CR3/FPU mechanics

KiQuantumEnd (from clock-tick ISR when thread.Quantum <= 0)
  -> If KTHREAD.Saturation == 0 and KTHREAD.Priority > BasePriority,
     drop Priority by 1 (boost decay)
  -> If KiSelectNextThread on this LP returns a thread with priority >= current,
     mark current thread Ready (re-queue), context-switch
  -> Else: refill thread.Quantum, keep running

PspExitThread (called from NtTerminateThread or natural ExitThread)
  -> KTHREAD.State = Terminated
  -> Run thread-exit notify callbacks
  -> Schedule rundown DPC
  -> KiSwapThread (will not re-queue this thread)
```

The two routines worth memorizing are **`KiDeferredReadyThread`** and **`KiSelectNextThread`**. The first decides **where** a freshly-unwaited thread should run; the second decides **what** the current LP should run next. Together they implement the global scheduling policy without ever taking a global lock — both operate on a per-LP basis with brief excursions into peer LPs' `KPRCB.PrcbLock` when load-balancing.

---

## 12. Full _KTHREAD (Tcb) Layout — Fields Relevant to State

```
nt!_KTHREAD (truncated to state-relevant fields, 24H2 offsets)
   +0x000 Header              : _DISPATCHER_HEADER
   +0x028 SListFaultAddress   : Ptr64 Void
   +0x030 QuantumTarget       : Uint8B            ; tick count at quantum start
   +0x038 InitialStack        : Ptr64 Void
   +0x040 StackLimit          : Ptr64 Void
   +0x048 StackBase           : Ptr64 Void
   +0x050 ThreadLock          : Uint8B
   +0x058 CycleTime           : Uint8B            ; total cycles, for accounting
   +0x060 CurrentRunTime      : Uint4B
   +0x070 KernelStack         : Ptr64 Void
   +0x098 ApcState            : _KAPC_STATE
   +0x100 WaitStatus          : Int8B             ; what wake-up returned (NTSTATUS)
   +0x108 WaitBlockList       : Ptr64 _KWAIT_BLOCK
   +0x110 WaitListEntry       : _LIST_ENTRY       ; on the per-CPU wait list
   +0x120 Queue               : Ptr64 _KQUEUE
   +0x128 Teb                 : Ptr64 Void
   +0x180 State               : UChar             ; KTHREAD_STATE enum 0..7
   +0x181 Spare0              : UChar
   +0x182 WaitIrql            : UChar
   +0x183 WaitMode            : Char              ; KernelMode (0) / UserMode (1)
   +0x184 WaitReason          : UChar             ; KWAIT_REASON enum
   +0x185 SpareByte           : UChar
   +0x186 Priority            : Char              ; current (boosted) priority
   +0x187 BasePriority        : Char
   +0x188 Saturation          : Char
   +0x189 SystemCallNumber    : UInt2B
   +0x18C FreezeCount         : Char
   +0x18D UserAffinity        : _GROUP_AFFINITY
   +0x1A0 Affinity            : _GROUP_AFFINITY
   +0x1B0 Process             : Ptr64 _KPROCESS
   +0x1B8 SuspendCount        : Char
   +0x1BA Quantum             : UChar             ; remaining quantum, 3-tick units
   +0x1C8 KernelTime          : Uint4B
   +0x1CC UserTime            : Uint4B
   +0x1D0 ThreadName          : Ptr64 _UNICODE_STRING  ; SetThreadDescription
   +0x1E0 WaitBlock           : [4] _KWAIT_BLOCK  ; embedded for the common case
   ...
```

The four embedded `KWAIT_BLOCK`s mean any wait on up to four objects allocates zero heap and never touches the pool — a `WaitForMultipleObjects(4, ...)` is essentially a register save away from being free. Above four objects the kernel either spills into the thread's kernel stack or, for very large waits, into pool.

---

## 13. Full _ETHREAD Layout — Executive Wrapper

```
nt!_ETHREAD (state-relevant subset)
   +0x000 Tcb                  : _KTHREAD           ; the KTHREAD above
   +0x430 CreateTime           : _LARGE_INTEGER
   +0x438 ExitTime             : _LARGE_INTEGER
   +0x440 ChargeOnlySession    : Ptr64 Void
   +0x448 PostBlockList        : _LIST_ENTRY
   +0x460 Cid                  : _CLIENT_ID         ; {PID, TID}
   +0x470 KeyedWaitSemaphore   : _KSEMAPHORE
   +0x498 ClientSecurity       : _PS_CLIENT_SECURITY_CONTEXT
   +0x4A0 IrpList              : _LIST_ENTRY
   +0x4B0 TopLevelIrp          : Uint8B
   +0x4B8 DeviceToVerify       : Ptr64 _DEVICE_OBJECT
   +0x4C0 Win32StartAddress    : Ptr64 Void         ; original CreateThread entry
   +0x4C8 ChargeOnlyProcess    : Ptr64 _EPROCESS
   +0x500 ThreadsProcess       : Ptr64 _EPROCESS
   +0x510 ExitStatus           : Int4B
   +0x518 PoolQuotaCookie      : Uint4B
   +0x520 EnergyValues         : Ptr64 _THREAD_ENERGY_VALUES
   +0x550 LastSoftParkElectionQpc : Uint8B
   ...
```

`Win32StartAddress` is the field defenders and debuggers use to identify "what was this thread originally meant to run". It is captured by `PspCreateThread` before any kernel-side wrapping; the actual kernel entry remains `RtlUserThreadStart`, but `_ETHREAD.Win32StartAddress` stores the user-supplied entry verbatim. Threads whose `Win32StartAddress` falls outside any loaded module are an immediate red flag.

---

## 14. Full KWAIT_REASON Enum

| Value | Symbolic | Triggered by |
|-------|----------|-------------|
| 0 | `Executive` | `KeWaitForXxx` (generic) |
| 1 | `FreePage` | Waiting for a free page (`MiWaitForFreePage`) |
| 2 | `PageIn` | Hard page fault in progress |
| 3 | `PoolAllocation` | Waiting for non-paged pool |
| 4 | `DelayExecution` | `KeDelayExecutionThread` (`Sleep`/`SleepEx`) |
| 5 | `Suspended` | `SuspendThread`/`KeSuspendThread` |
| 6 | `UserRequest` | `WaitForSingleObject`/Ex family from user mode |
| 7 | `WrExecutive` | Kernel executive wait (alertable) |
| 8 | `WrFreePage` | (paired user-mode) |
| 9 | `WrPageIn` | (paired user-mode) |
| 10 | `WrPoolAllocation` | (paired user-mode) |
| 11 | `WrDelayExecution` | (paired user-mode) |
| 12 | `WrSuspended` | (paired user-mode) |
| 13 | `WrUserRequest` | (paired user-mode) |
| 14 | `WrEventPair` | Event pair primitives (legacy) |
| 15 | `WrQueue` | I/O completion port / `_KQUEUE` |
| 16 | `WrLpcReceive` | ALPC receive |
| 17 | `WrLpcReply` | ALPC reply |
| 18 | `WrVirtualMemory` | VM operations (`MiWaitForVm`) |
| 19 | `WrPageOut` | Flushing pages out |
| 20 | `WrRendezvous` | Rendezvous primitive |
| 21 | `WrKeyedEvent` | `NtWaitForKeyedEvent` (critical sections fallback) |
| 22 | `WrTerminated` | Waiting on a terminated thread |
| 23 | `WrProcessInSwap` | Swap in / out |
| 24 | `WrCpuRateControl` | DFSS / CPU rate control |
| 25 | `WrCalloutStack` | Callout stack swap |
| 26 | `WrKernel` | Misc kernel wait |
| 27 | `WrResource` | `ExAcquireResourceXxx` |
| 28 | `WrPushLock` | Push-lock acquisition |
| 29 | `WrMutex` | Mutex acquisition |
| 30 | `WrQuantumEnd` | (debug build only) quantum-end park |
| 31 | `WrDispatchInt` | (debug build only) dispatch interrupt park |
| 32 | `WrPreempted` | Preempted, parked on ready list |
| 33 | `WrYieldExecution` | `SwitchToThread` voluntary yield |
| 34 | `WrFastMutex` | Fast mutex acquisition |
| 35 | `WrGuardedMutex` | Guarded mutex acquisition |
| 36 | `WrRundown` | Object rundown wait |
| 37 | `WrAlertByThreadId` | `NtWaitForAlertByThreadId` (`WaitOnAddress`) |
| 38 | `WrDeferredPreempt` | Parked awaiting deferred preempt |
| 39 | `WrPhysicalFault` | Physical-memory fault |
| 40 | `WrIoRing` | IoRing completion wait |
| 41 | `WrMdlCache` | MDL cache wait |
| 42 | `WrRcu` | RCU grace period (Win 11) |
| 43+ | spares | Reserved |
| — | `MaximumWaitReason` | Terminator |

The `Wr*` prefix marks the user-mode-paired variant. The kernel uses this to know whether to deliver user-mode APCs on wake (it does, for `Wr*`; it does not for the non-paired ones). This is also the field that `!thread` echoes as the parenthetical after `WAIT:`.

---

## 15. _KWAIT_BLOCK Layout

```
nt!_KWAIT_BLOCK
   +0x000 WaitListEntry       : _LIST_ENTRY        ; on object's WaitListHead
   +0x010 WaitType            : UChar              ; WaitAny / WaitAll
   +0x011 BlockState          : UChar              ; Bypassed / Active / etc
   +0x012 WaitKey             : UInt2B             ; index in the wait array
   +0x014 SpareLong           : Uint4B
   +0x018 Thread              : Ptr64 _KTHREAD     ; back-pointer
   +0x020 Object              : Ptr64 Void         ; the dispatcher object
   +0x028 SparePtr            : Ptr64 Void
```

Each block lives inside the waiting thread's `_KTHREAD.WaitBlock[4]` (the embedded array) for the common case. When you walk a dispatcher object's `WaitListHead`, you can reach the thread via `CONTAINING_RECORD(entry, KWAIT_BLOCK, WaitListEntry)->Thread`. The `WaitKey` value is what `WaitForMultipleObjects` returns — it identifies which object woke the wait. `BlockState` distinguishes a still-active wait from one that has been satisfied but not yet unlinked.

---

## 16. State-by-State Diagnostic Checklist

| State | What to Ask Next | Where to Look |
|-------|-----------------|---------------|
| Initialized (0) | Why hasn't it dispatched? Process freeze? SuspendCount nonzero? | `_KTHREAD.SuspendCount`, `_KPROCESS.Flags` & `PROCESS_FREEZE` |
| Ready (1) | Why hasn't a CPU picked it? Is its priority below current LP's runner? Affinity restricted? | `Priority`, `Affinity`, `KPRCB.ReadyListHead[]` |
| Running (2) | Hot path or stuck loop? Check call stack and CycleTime. | `!thread`, ETW CPU sampling |
| Standby (3) | Which LP is about to take it? | `KPRCB.NextThread` on each LP |
| Terminated (4) | When did it exit? Who waits on it? | `_ETHREAD.ExitTime`, `ExitStatus` |
| Waiting (5) | What's it waiting on? WaitReason? Object signaled? | `_KTHREAD.WaitBlockList`, `WaitReason` |
| Transition (6) | Kernel stack swapped out. Memory pressure? | `MmAvailablePages`, `BalanceSetManager` activity |
| DeferredReady (7) | Recently signaled; which LP is being chosen? | `KiDeferredReadyThread` DPC queue |

---

## 17. Pitfalls

1. **WaitReason = UserRequest is uninformative.** It only says "user mode called Wait*". The interesting question is **what object** — look at `_KTHREAD.WaitBlockList` and follow each `KWAIT_BLOCK.Object` pointer.

2. **Terminated threads linger.** `_ETHREAD` is reference-counted; any open `HANDLE` from user mode keeps the executive object alive. A long-lived terminated thread usually means a handle leak by the parent.

3. **Standby should be brief.** A thread parked in Standby for milliseconds is normal; one parked for seconds means an LP is jammed in a non-preemptable section (typically `KeRaiseIrql(DISPATCH_LEVEL)` deadlock or a `cli;hlt` driver bug).

4. **Suspended counts mask state.** A thread can be Waiting **and** have `SuspendCount > 0`. The wait return won't release the thread until `SuspendCount` drops to zero — easy to misdiagnose as "wait never completes".

5. **Alertable vs non-alertable matters.** A thread in non-alertable Waiting with a queued user APC is not going anywhere — the APC sits on `ApcListHead[1]` until the next alertable wait. This is the load-bearing fact for APC injection success.

6. **Transition is not deprecated.** It is rare on healthy modern systems but absolutely live on memory-pressured boxes. If you see Transition consistently, raise `MmAvailablePages` or trim background working sets.

7. **DeferredReady can lag.** On heavily-loaded LPs, the `KiDeferredReadyThread` DPC can sit in the queue behind device DPCs. Watch for `KeIsExecutingDpc` returning `TRUE` for extended windows.

---

## 18. FAQ

**Q. Why are there two "ready" states (Ready and DeferredReady)?**
Because the unblocking code may not be running on the LP that will dispatch the thread, and reaching into another LP's per-CPU lock from a soft IRQL is expensive. DeferredReady is the staging state that decouples "this thread is woken" from "this thread is enqueued on a specific LP". The transition happens in `KiDeferredReadyThread`, which is itself a DPC running on the chosen LP.

**Q. Can a thread go straight from Initialized to Running without Ready?**
No. Every thread must transit Ready, even if briefly. `KeStartThread` always inserts into `ReadyListHead`, and the dispatcher always pulls from that list. The shortest path is `Initialized -> Ready -> Standby -> Running`, which on an idle LP can complete in a few hundred cycles.

**Q. What's the difference between Suspended and a "real" wait?**
Suspended is implemented as a wait on `_KTHREAD.SuspendSemaphore`. It **is** a real wait, just one the thread cannot satisfy itself. `_KTHREAD.SuspendCount` counts the number of `SuspendThread` calls; the semaphore is released when count drops to zero. `_KTHREAD.WaitReason = Suspended` is what `!thread` shows.

**Q. How fast do state transitions happen?**
A typical `Running -> Waiting -> Ready -> Running` cycle on a quiet system takes 2-10 microseconds: a few hundred nanoseconds for the wait setup (`KiCommitThreadWait`), then the wait time (variable), then a few hundred nanoseconds for the unwait (`KiUnwaitThread`), then the context switch (1-5 microseconds dominated by FPU save/restore).

**Q. Does setting SetThreadDescription change any state field?**
No. It writes to `_KTHREAD.ThreadName` (a pointer to a `_UNICODE_STRING`), which is informational only. It does not affect priority, affinity, or scheduling.

---

## 19. Code in Practice — Variant B (Live State Polling with Cycle Counts)

The earlier snippet returns `ThreadState` as captured at the moment of the query. To watch transitions in flight, we poll repeatedly and read `CycleTime` to see when a thread is actually burning cycles versus being parked. `NtQueryInformationThread(ThreadCycleTime)` returns the per-thread cycle counter, which advances only while the thread is Running.

```cpp
// cl /W4 /EHsc /O2 thread_state_poll.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <vector>

#pragma comment(lib, "ntdll.lib")

extern "C" NTSTATUS NTAPI NtQuerySystemInformation(ULONG, PVOID, ULONG, PULONG);
extern "C" NTSTATUS NTAPI NtQueryInformationThread(HANDLE, ULONG, PVOID, ULONG, PULONG);

typedef struct {
    ULONGLONG AccumulatedCycles;
    ULONGLONG CurrentCycleCount;
} THREAD_CYCLE_TIME_INFORMATION_T;

static const char* StateName(ULONG s) {
    static const char* n[] = { "Init","Ready","Run","Standby",
                               "Term","Wait","Trans","DefRdy" };
    return s < 8 ? n[s] : "?";
}

static DWORD WINAPI Spinner(LPVOID) {
    volatile ULONGLONG x = 0;
    for (ULONGLONG i = 0; i < 50000000ULL; ++i) x += i;
    Sleep(500);
    for (ULONGLONG i = 0; i < 50000000ULL; ++i) x += i;
    return 0;
}

int main(void) {
    DWORD tid = 0;
    HANDLE h = CreateThread(NULL, 0, Spinner, NULL, 0, &tid);

    for (int sample = 0; sample < 30; ++sample) {
        std::vector<BYTE> buf(1 << 20);
        ULONG ret = 0;
        NTSTATUS st = NtQuerySystemInformation(5, buf.data(),
                                               (ULONG)buf.size(), &ret);
        if (st < 0) break;
        DWORD myPid = GetCurrentProcessId();
        auto* p = (SYSTEM_PROCESS_INFORMATION*)buf.data();
        while (p) {
            if (HandleToULong(p->UniqueProcessId) == myPid) {
                auto* t = (SYSTEM_THREAD_INFORMATION*)(p + 1);
                for (ULONG i = 0; i < p->NumberOfThreads; ++i) {
                    if (HandleToULong(t[i].ClientId.UniqueThread) == tid) {
                        THREAD_CYCLE_TIME_INFORMATION_T cyc = {0};
                        NtQueryInformationThread(h, 23 /*ThreadCycleTime*/,
                                                 &cyc, sizeof(cyc), NULL);
                        printf("[%2d] state=%-7s reason=%2lu cycles=%llu\n",
                               sample,
                               StateName(t[i].ThreadState),
                               (ULONG)t[i].WaitReason,
                               cyc.AccumulatedCycles);
                    }
                }
                break;
            }
            if (!p->NextEntryOffset) break;
            p = (SYSTEM_PROCESS_INFORMATION*)((BYTE*)p + p->NextEntryOffset);
        }
        Sleep(50);
    }

    WaitForSingleObject(h, INFINITE);
    CloseHandle(h);
    return 0;
}
```

Run this and you will see a rapid transition: the first half of the spinner shows `state=Run` (or `Ready` while the polling thread is itself running), cycle count growing fast; the `Sleep(500)` window shows `state=Wait reason=4` (`DelayExecution`) with the cycle counter frozen; then it resumes. This is the canonical "watch the state field move" exercise — Process Explorer's per-thread state column polls the same `NtQuerySystemInformation` data at roughly 1 Hz.

---

## 20. Detection Angle — State-Based Heuristics

Several common detections rely on reading thread state rather than hook-based callbacks:

1. **Long-suspended threads with shellcode-looking Win32StartAddress:** walk all threads, filter `State == Initialized || (Waiting && WaitReason == Suspended)`, check that `Win32StartAddress` is inside a known module's `.text` section. Mismatches are injection candidates.

2. **Cross-process Waiting on an unbacked event handle:** a thread blocked on an event whose creator is a process that has long since died, or whose name pattern is suspicious, is a common C2 wakeup primitive.

3. **Threads stuck in Transition for prolonged windows:** usually benign on memory-pressured boxes, but on a desktop with plenty of RAM, persistent Transition can indicate driver-induced kernel-stack swap (rare and worth investigating).

4. **High DeferredReady residency:** indicates DPC starvation. EDR with DPC-level visibility can detect this; on the blue side, `xperf -on Latency` is the canonical investigation.

5. **State == Waiting with WaitReason == WrAlertByThreadId:** a thread parked on `WaitOnAddress`. This is the modern userland-spin replacement, and benign; but unusual creation patterns (e.g., a worker thread of a service process spawning hundreds of these) can indicate keyed-event abuse.

---

## 21. WinDbg Commands (Bonus)

```
!thread <ETHREAD>                                ; full thread dump (state, wait, stacks)
!thread <ETHREAD> 1e                             ; verbose + user stack
!ready                                           ; per-CPU ready queues
!running                                         ; threads currently running on each CPU
dt nt!_KTHREAD <addr> State WaitReason WaitMode Alertable
dt nt!_KTHREAD <addr> WaitBlockList              ; follow KWAIT_BLOCK chain
dt nt!_KWAIT_BLOCK <addr> Object Thread WaitKey  ; what object, which thread, which index
!object <dispatcher_object_addr>                 ; identify the object being waited on
dt nt!_KEVENT <addr> Header.SignalState           ; is the event signaled?
dx @$curthread.KernelObject->Tcb.WaitReason      ; current thread's wait reason
dx @$curthread.KernelObject->Tcb.State            ; current thread's state
!locks                                           ; ERESOURCE locks (deadlock diagnosis)
!stacks                                          ; all threads stacks grouped by function
!pcr                                             ; current KPCR (→ KPRCB.CurrentThread, .NextThread)
dt nt!_KPRCB <prcb_addr> NextThread CurrentThread ReadySummary
!ready 0                                         ; ready queue for CPU 0 only
```

---

## 22. Quick Revision Summary (Bonus)

| # | Topic | Key Fact |
|---|-------|----------|
| 1 | States | 8 values: Initialized(0), Ready(1), Running(2), Standby(3), Terminated(4), Waiting(5), Transition(6), DeferredReady(7) |
| 2 | Transitions | 9 edges; every thread must pass through Ready |
| 3 | WaitReason (basic) | 14 core values: Executive(0) through Spare(14) |
| 4 | KWAIT_BLOCK chain | N blocks for N objects; linked via `DispatcherHeader.WaitListHead` |
| 5 | Inspecting | `!thread`, `!ready`, `dt nt!_KTHREAD State WaitReason` |
| 6 | Wait modes | KernelMode/UserMode; Alertable lets user APCs break the wait |
| 7 | Scheduler mechanics | State changes at `DISPATCH_LEVEL`; DeferredReady decouples wake from LP selection |
| 8 | Common patterns | IOCP: Run→Wait(Queue)→Ready→Run; CPU-bound: Run→Ready(preempt)→Standby→Run |
| 9 | Practical relevance | `!thread` for hung; `!ready` for contention; Suspended+heap addr = injection |
| 10 | thread_states.cpp | `NtQuerySystemInformation(5)` → `SYSTEM_THREAD_INFORMATION.ThreadState` / `.WaitReason` |
| 11 | Scheduler call graph | `KiCommitThreadWait`→`KiUnwaitThread`→`KiDeferredReadyThread`→`KiSelectNextThread`→`KiSwapContext` |
| 12 | _KTHREAD state offsets | +0x180 State, +0x184 WaitReason, +0x183 WaitMode, +0x108 WaitBlockList, +0x1E0 WaitBlock[4] |
| 13 | _ETHREAD extras | +0x4C0 Win32StartAddress (original entry); +0x510 ExitStatus |
| 14 | Full KWAIT_REASON | 43+ values; `Wr*` prefix = user-mode-paired (APCs delivered on wake) |
| 15 | _KWAIT_BLOCK | +0x010 WaitType, +0x012 WaitKey (return index), +0x018 Thread, +0x020 Object |
| 16 | Diagnostic checklist | Per-state playbook: Initialized→SuspendCount; Ready→Priority/Affinity; Waiting→WaitBlockList |
| 17 | Pitfalls | UserRequest uninformative; Terminated lingers (handle leak); Suspended masks wait return; alertable matters for APC injection |
| 18 | FAQ | DeferredReady decouples wake/enqueue; Suspended = wait on SuspendSemaphore; transitions ~2-10 µs |
| 19 | thread_state_poll.cpp | Poll `ThreadState` + `ThreadCycleTime` — cycles frozen during Wait, growing during Run |
| 20 | Detection heuristics | Long-suspended+heap start addr; unbacked event C2; Transition on non-pressured system; DPC starvation |

---

*Diagrams:*
- [`assets/Lesson-03-thread-states.svg`](assets/Lesson-03-thread-states.svg) — Doc SVG: state machine with wait reasons
- [`assets/Lesson-03-scheduler-call-graph.svg`](assets/Lesson-03-scheduler-call-graph.svg) — Scheduler call graph: KiCommitThreadWait → KiUnwaitThread → KiDeferredReadyThread → KiSwapContext
- [`assets/Lesson-03-wait-diagnostics.svg`](assets/Lesson-03-wait-diagnostics.svg) — KWAIT_BLOCK chain, KWAIT_REASON highlights, diagnostic checklist, detection heuristics
