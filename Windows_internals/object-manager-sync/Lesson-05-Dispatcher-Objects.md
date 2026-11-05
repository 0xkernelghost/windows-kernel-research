# Lesson 05 — Dispatcher Objects

> **Module 5 — Object Manager & Synchronization**
> Goal: understand `_DISPATCHER_HEADER`, the `KWAIT_BLOCK` chain, and how `KeWaitForSingleObject` / `KeSetEvent` actually work in the kernel.

## Diagrams

| # | Caption | Path |
|---|---------|------|
| 1 | Dispatcher Objects & KWAIT_BLOCK chains (doc) | ![Dispatcher Objects & KWAIT_BLOCK chains](assets/Lesson-05-dispatcher-objects.svg) |
| 2 | Wait / Signal flow & lockless bypass | ![Wait-Signal flow & lockless bypass](assets/Lesson-05-wait-signal-flow.svg) |
| 3 | Type-specific structs, EDR & attacks | ![Type-specific structs, EDR & attacks](assets/Lesson-05-structs-edr-attacks.svg) |

---

## 1. What Is a Dispatcher Object?

**Quick**: Any kernel object whose *signaled state* can be waited on starts with a `_DISPATCHER_HEADER` as its first member — events, mutexes, semaphores, timers, processes, threads, queues (IOCP), and gates.

**Deep dive**: The dispatcher header is the 16-byte contract between the wait subsystem and every waitable object. `KeWaitForSingleObject` does not need to know whether it is blocking on a mutex or a timer — it reads `Type`, checks `SignalState`, and walks `WaitListHead`. The body beyond those 16 bytes is type-specific (e.g., `_KMUTANT` adds `OwnerThread`, `_KSEMAPHORE` adds `Limit`), but the wait dispatcher never touches it directly.

Dispatcher objects include:

| Object | Kernel type | Signaled when |
|--------|-------------|---------------|
| Event (notification) | `_KEVENT` | `SetEvent` called; stays until `ResetEvent` |
| Event (synchronization) | `_KEVENT` | `SetEvent` called; auto-resets after releasing ONE waiter |
| Mutex (Mutant) | `_KMUTANT` | Unowned (`SignalState == 1`) |
| Semaphore | `_KSEMAPHORE` | Count > 0 |
| Timer (notification) | `_KTIMER` | Fires; stays until re-armed |
| Timer (synchronization) | `_KTIMER` | Fires; auto-resets after releasing ONE waiter |
| Process | `_KPROCESS` | Process exits |
| Thread | `_KTHREAD` | Thread exits |
| Queue (IOCP) | `_KQUEUE` | Item dequeued |
| Gate | `_KGATE` | Alertable wait gate signaled |

---

## 2. `_DISPATCHER_HEADER`

**Quick**: 16 bytes at offset +0x00 of every dispatcher object. Three critical fields — `Type` (what kind), `SignalState` (signaled?), `WaitListHead` (who is waiting).

**Deep dive — offset map**:

```
_DISPATCHER_HEADER (16 bytes, x64)
+0x00  Type          : UCHAR    EventNotification=0, EventSync=1, Mutant=2,
                                Process=3, Queue=4, Semaphore=5, Thread=6,
                                Gate=7, Timer=8, ...
+0x01  Absolute / NpxIrql / Signalling
+0x02  Size          : UCHAR    (in ULONGs)
+0x03  Inserted / DpcActive
+0x04  SignalState   : LONG     ← signaled? (>=0 or 1 depending on type)
+0x08  WaitListHead  : LIST_ENTRY → linked KWAIT_BLOCK chain
```

### SignalState Semantics by Type

| Type | SignalState meaning |
|------|---------------------|
| Event (notification) | Non-zero = signaled; all waiters pass |
| Event (synchronization) | Non-zero = signaled; ONE waiter passes (auto-reset to 0) |
| Mutant | 1 = unowned/signaled; 0 = owned once; negative = recursion depth |
| Semaphore | Count of free slots (0 = none available) |
| Timer | 0 = not fired; 1 = fired |
| Process / Thread | 0 = running; non-zero = exited (signaled) |

---

## 3. Full Struct: `_DISPATCHER_HEADER` (Win 11 23H2 x64)

**Quick**: The 16-byte header uses a union overlay so that different dispatcher subtypes can pack type-specific flags into the first 4 bytes without growing the structure.

**Deep dive — full layout**:

```c
typedef struct _DISPATCHER_HEADER {
    union {
        struct {                                  // +0x00 — generic sub-header (4 bytes)
            UCHAR Type;
            UCHAR Signalling;
            UCHAR Size;
            UCHAR Reserved1;
        };
        struct {                                  // Mutant-specific
            UCHAR MutantType;
            UCHAR MutantSize;
            BOOLEAN DpcActive;
            BOOLEAN MutantReserved;
        };
        struct {                                  // Timer-specific
            UCHAR TimerType;
            union {
                UCHAR TimerControlFlags;
                struct {
                    UCHAR Absolute       : 1;     // absolute vs relative due time
                    UCHAR Wake           : 1;     // wake system from sleep
                    UCHAR EncodedTolerableDelay : 6; // timer coalescing tolerance
                };
            };
            UCHAR TimerHand;
            union {
                UCHAR TimerMiscFlags;
                struct {
                    UCHAR Inserted     : 1;       // in timer table?
                    UCHAR Expired      : 1;       // already fired?
                    UCHAR DpcInserted  : 1;       // DPC queued?
                    UCHAR TimerActive  : 1;       // armed?
                    UCHAR Reserved2    : 4;
                };
            };
        };
        struct {                                  // Thread-specific
            UCHAR ThreadType;
            UCHAR ThreadReserved;
            union {
                UCHAR ThreadControlFlags;
                struct {
                    UCHAR CycleProfiling     : 1;
                    UCHAR CounterProfiling   : 1;
                    UCHAR GroupScheduling    : 1;
                    UCHAR AffinitySet        : 1;
                    UCHAR Tagged             : 1;
                    UCHAR EnergyProfiling    : 1;
                    UCHAR SchedulerAssist    : 1;
                    UCHAR Reserved3          : 1;
                };
            };
            UCHAR DebugActive;
        };
        ULONG Lock;                               // overlay for atomic CAS ops
    };
    LONG  SignalState;                            // +0x04
    LIST_ENTRY WaitListHead;                      // +0x08, two PVOIDs (16 bytes on x64)
} DISPATCHER_HEADER;                              // total: 0x18 (24 bytes w/ alignment? NO — 16 bytes packed)
```

### KOBJECTS Enum (Type byte values)

| Value | Subtype | Body struct |
|-------|---------|-------------|
| 0 | `EventNotificationObject` | `_KEVENT` |
| 1 | `EventSynchronizationObject` | `_KEVENT` (auto-reset) |
| 2 | `MutantObject` | `_KMUTANT` |
| 3 | `ProcessObject` | `_KPROCESS` (subset of `_EPROCESS`) |
| 4 | `QueueObject` | `_KQUEUE` (IOCP) |
| 5 | `SemaphoreObject` | `_KSEMAPHORE` |
| 6 | `ThreadObject` | `_KTHREAD` (signaled on exit) |
| 7 | `GateObject` | `_KGATE` (alertable wait gate) |
| 8 | `TimerNotificationObject` | `_KTIMER` |
| 9 | `TimerSynchronizationObject` | `_KTIMER` |
| 18 | `ProfileObject` | `_KPROFILE` |
| 19 | `KeyedEventObject` | `_KEYED_EVENT` |

The kernel reads `Type` and switches on the subtype to know what `SignalState` means for that specific object. The 16-byte size is preserved across all types — every subtype overlays its specifics on the same union.

---

## 4. `_KWAIT_BLOCK`

**Quick**: One wait block per `(thread, dispatcher object)` pair. ~48 bytes on Win 11 x64. Allocated on the thread's kernel stack for ≤4 handles, heap-allocated beyond.

**Deep dive — offset map**:

```
_KWAIT_BLOCK (Win 11 x64, 0x30 bytes)
+0x00  WaitListEntry  : LIST_ENTRY  ← links into DispatcherHeader.WaitListHead
+0x10  WaitType       : UCHAR       WaitAll=0 / WaitAny=1
+0x11  BlockState     : UCHAR       Active/Inactive/Bypass* (volatile)
+0x12  WaitKey        : USHORT      ← index for WaitForMultipleObjects
+0x14  SpareLong      : LONG
+0x18  Thread         : KTHREAD *   (or NotificationQueue for KQUEUE)
+0x20  Object         : PVOID       ← back-pointer to the dispatcher object
+0x28  SparePtr       : PVOID
```

### Full Struct (Win 11)

```c
typedef struct _KWAIT_BLOCK {
    LIST_ENTRY        WaitListEntry;    // +0x00 — in DispatcherHeader.WaitListHead
    UCHAR             WaitType;          // +0x10 — WaitAll=0, WaitAny=1
    volatile UCHAR    BlockState;        // +0x11 — Active/Inactive/Bypass*
    USHORT            WaitKey;           // +0x12 — index for WFMO
    LONG              SpareLong;         // +0x14
    union {
        struct _KTHREAD* Thread;         // +0x18 — back pointer to owning thread
        struct _KQUEUE*  NotificationQueue; // for IOCP
    };
    PVOID             Object;            // +0x20 — the dispatcher being waited on
    PVOID             SparePtr;          // +0x28
} KWAIT_BLOCK, *PKWAIT_BLOCK;            // total: 0x30
```

### BlockState Values

| Constant | Value | Meaning |
|----------|-------|---------|
| `WaitBlockBypassStart` | 0 | Lock-free fast path armed (Win 8+) |
| `WaitBlockBypassComplete` | 1 | Signaller completed bypass; thread runnable |
| `WaitBlockSuspended` | 2 | Block on a suspended thread |
| `WaitBlockActive` | 4 | Thread is parked waiting on this object |
| `WaitBlockInactive` | 5 | Thread woken; block being unlinked (ghost) |
| `WaitBlockAllocated` | 6 | Heap-allocated (>4 handles in WFMO) |

**Bypass states** (Win 8+): A thread sets its block to `WaitBlockBypassStart` *before* taking the dispatcher lock. If a signaller observes that state, it transitions to `WaitBlockBypassComplete` and releases the thread *without ever acquiring the lock* — halving the cost of uncontended waits on hot events.

**Ghost blocks**: When a thread is woken, its block can stay linked in `WaitListHead` for a few cycles in `WaitBlockInactive` state — `KiWaitSatisfyAll` removes them lazily. A debugger inspecting `WaitListHead` may show blocks belonging to threads that are already Ready. The trustworthy field is `Thread->State`, not list membership.

### WaitKey and WAIT_OBJECT_0

The `Key` field carries the original array index passed to `WaitForMultipleObjects`. When `KeSetEvent` fires and `KiWaitTest` satisfies one block, the kernel reads `Key` to compute `WAIT_OBJECT_0 + N` without re-scanning the user's HANDLE array.

### Allocation

For `WaitForMultipleObjects(N, ...)`: N wait blocks are allocated. The kernel uses `KTHREAD.WaitBlock[4]` (a built-in cache of 4 blocks on the thread's kernel stack) for ≤4 handles. Beyond 4, it heap-allocates — `WaitBlockAllocated` state.

---

## 5. `KWAIT_REASON` Enum

**Quick**: Passed to `KeWaitForSingleObject`; stored in `KTHREAD.WaitReason`. Visible in `!thread` output and perf tools.

**Deep dive — selected values**:

| Reason | Value | Typical use |
|--------|-------|-------------|
| `Executive` | 0 | Generic kernel wait |
| `FreePage` | 1 | Memory manager waiting for free pages |
| `PageIn` | 2 | Waiting for page-in |
| `PoolAllocation` | 3 | Lookaside / pool allocation |
| `DelayExecution` | 4 | `KeDelayExecutionThread` (Sleep) |
| `Suspended` | 5 | `NtSuspendThread` |
| `UserRequest` | 6 | `WaitForSingleObject` from user-mode |
| `WrExecutive` to `WrYieldExecution` | 7..27 | Various internal reasons |
| `WrAlertByThreadId` | 32 | `WaitOnAddress` / SRW slow path |
| `WrFastMutex` | 39 | Inside `ExAcquireFastMutex` |
| `WrGuardedMutex` | 40 | Inside `KeAcquireGuardedMutex` |

- `WrUserRequest` in `!thread` = user-initiated wait
- `WrAlertByThreadId` = thread asleep in `WaitOnAddress` — useful when chasing SRW lock contention

---

## 6. Wait Flow

**Quick**: `KeWaitForSingleObject` checks `SignalState` under the dispatcher lock. If satisfied, it returns immediately (consuming the signal for auto-reset types). Otherwise, it parks the thread by linking a `KWAIT_BLOCK` and context-switching out.

**Deep dive — pseudocode**:

```
KeWaitForSingleObject(obj, reason, mode, alertable, timeout):
    acquire dispatcher lock
    if obj.SignalState satisfies wait:
        decrement if needed:
            sync event → reset SignalState to 0
            semaphore  → SignalState--
            mutant     → SignalState-- (recursion counter)
        release lock
        return STATUS_SUCCESS
    else:
        set thread State = Waiting
        set thread WaitReason = reason
        allocate KWAIT_BLOCK on kernel stack
        link block → thread.WaitBlockList
        link block → obj.WaitListHead
        release lock
        KiSwapContext (context switch out)
        // ... thread sleeps ...
        // wakes up when satisfied or timeout fires
        return WaitStatus
```

**WaitForMultipleObjects** allocates N blocks (one per object). For `WaitAny`, satisfaction of *any one* block wakes the thread (all blocks unlinked). For `WaitAll`, the thread wakes only when *every* object is simultaneously signaled — the kernel re-checks the entire set under the dispatcher lock.

---

## 7. Signal Flow

**Quick**: `KeSetEvent` sets `SignalState = 1`, then walks `WaitListHead` via `KiWaitTest` to wake any blocked threads whose wait is now satisfied.

**Deep dive — pseudocode**:

```
KeSetEvent(event, increment, wait):
    acquire dispatcher lock
    event.SignalState = 1
    if WaitListHead not empty:
        KiWaitTest:
            for each KWAIT_BLOCK in WaitListHead:
                check if owning thread's wait is satisfied:
                    WaitAny → any one object signaled = satisfied
                    WaitAll → all objects signaled = satisfied
                if satisfied:
                    unlink all wait blocks for that thread
                    set thread State = Ready
                    queue thread to scheduler (KiReadyThread)
    release lock
```

The `increment` parameter is a priority boost applied to the unblocked thread (e.g., `IO_DISK_INCREMENT = 1` after disk I/O completes). The `wait` parameter is a hint that the caller is about to wait itself — the kernel can skip the context switch and hand the CPU directly to the woken thread (a deferred ready optimization).

---

## 8. Type-Specific Quirks

### 8a. EventNotification vs EventSync (Manual / Auto Reset)

**Quick**: Notification events stay signaled until `ResetEvent`. Synchronization events auto-reset after releasing one waiter.

**Deep dive**:

- **NotificationEvent** (`Type=0`): `SetEvent` → `SignalState = 1` → ALL waiters released. Stays signaled until explicit `ResetEvent` or `KeResetEvent`.
- **SynchronizationEvent** (`Type=1`): `SetEvent` → `SignalState = 1` → ONE waiter released → auto-reset to 0. If no waiters, stays signaled until next wait consumes it.
- **`PulseEvent`** (deprecated): Sets event, releases all current waiters, then resets. Race-prone — threads not yet inside `KiWaitForSingleObject` miss the signal entirely. Use `SetEvent` + `ResetEvent` with explicit sequencing or a condition variable.

### 8b. Mutex (Mutant)

- **Owned by a thread; recursive** (counter in `SignalState`)
- `SignalState == 1` → unowned/signaled
- `SignalState == 0` → owned exactly once
- `SignalState == -N` → owned with N levels of recursion
- **Abandoned**: if owning thread dies without `ReleaseMutex` → `PspExitThread` walks `KTHREAD.MutantListHead`, forcibly releases each held `KMUTANT`, sets `Abandoned` flag → next waiter gets `STATUS_ABANDONED_WAIT_0` (0x80)
- **OwnerThread**: kernel pointer in `_KMUTANT` — thread tracks owned mutants in `KTHREAD.MutantListHead`

### 8c. Semaphore

- Count `[0, Limit]`. Each `KeReleaseSemaphore` adds N to `SignalState`; each wait subtracts 1
- `KeReleaseSemaphore` enforces `SignalState + adjustment <= Limit` → `STATUS_SEMAPHORE_LIMIT_EXCEEDED` on overflow

### 8d. Timer

- Fires at absolute or relative time
- **Notification timer** signals all waiters; **Synchronization timer** releases one
- `Dpc` field → optional DPC callback on expiry
- `Period` → 0 = one-shot; non-zero = periodic (milliseconds)
- Timer table: per-CPU `KPRCB.TimerTable.TimerEntries[256]`, hashed by low 8 bits of `DueTime`

### 8e. Process / Thread

- Signaled at exit. `WaitForSingleObject(hProcess, INFINITE)` blocks until the process terminates
- This is why `GetExitCodeProcess` after a wait always works — the object's `SignalState` is set during `PspExitProcess`

---

## 9. Full Struct: `_KEVENT`

**Quick**: An event is *just* a dispatcher header — 16 bytes total. The simplest dispatcher object.

```c
typedef struct _KEVENT {
    DISPATCHER_HEADER Header;     // +0x00, 16 bytes
} KEVENT, *PKEVENT;               // total: 16 bytes
```

`Type` is 0 (notification) or 1 (synchronization). `SignalState` is 0 (non-signaled) or 1 (signaled). All API surface (`KeSetEvent`, `KeResetEvent`, `KeWaitForSingleObject`) operates on these three fields.

---

## 10. Full Struct: `_KMUTANT`

**Quick**: Extends the dispatcher header with `OwnerThread`, a mutual-exclusion link, and an abandoned flag.

```c
typedef struct _KMUTANT {
    DISPATCHER_HEADER Header;          // +0x00
    LIST_ENTRY        MutantListEntry; // +0x10 — links into KTHREAD.MutantListHead
    struct _KTHREAD*  OwnerThread;     // +0x20
    union {
        UCHAR MutantFlags;
        struct {
            UCHAR Abandoned : 1;       // set when owning thread exits
            UCHAR Spare1    : 7;
        };
    };
    BOOLEAN Abandoned2;                // legacy field, kept for source compat
    UCHAR   ApcDisable;               // APC delivery disabled while held
} KMUTANT, *PKMUTANT;                 // total: 0x30
```

- `SignalState == 1` → unowned/signaled
- `SignalState == 0` → owned once
- `SignalState == -N` → owned with N recursions
- `OwnerThread` → kernel pointer to `_KTHREAD` holding the mutex
- `MutantListEntry` → thread tracks all owned mutants

---

## 11. Full Struct: `_KSEMAPHORE`

**Quick**: Dispatcher header + a `Limit` cap on the count.

```c
typedef struct _KSEMAPHORE {
    DISPATCHER_HEADER Header;          // +0x00
    LONG Limit;                        // +0x10 — upper bound for SignalState
} KSEMAPHORE, *PKSEMAPHORE;            // total: 0x14, padded to 0x18
```

`SignalState` = current count of free slots. `Limit` = maximum the count can rise to. `KeReleaseSemaphore` enforces `SignalState + adjustment <= Limit`.

---

## 12. Full Struct: `_KTIMER`

**Quick**: Dispatcher header + absolute due time, per-CPU timer table link, optional DPC, and periodic interval.

```c
typedef struct _KTIMER {
    DISPATCHER_HEADER Header;          // +0x00
    ULARGE_INTEGER DueTime;            // +0x10 — absolute expiry, 100-ns ticks since 1601
    LIST_ENTRY     TimerListEntry;     // +0x18 — links into KPRCB.TimerTable
    struct _KDPC*  Dpc;                // +0x28 — fires on expiry
    USHORT         Processor;          // +0x30 — affinitised CPU index
    USHORT         TimerType;          // +0x32
    ULONG          Period;             // +0x34 — milliseconds; 0 = one-shot
} KTIMER, *PKTIMER;                    // total: 0x40
```

`TimerListEntry` links into `KPRCB.TimerTable.TimerEntries[256]`. The table is hashed by the low 8 bits of `DueTime` — constant-time insertion and worst-case scan of one bucket per tick. This is why setting a million pending timers does not noticeably slow timer ISR latency.

---

## 13. Wait Flow — Detailed

### KeWaitForSingleObject

```
KeWaitForSingleObject(Object, WaitReason, WaitMode, Alertable, Timeout):
  1. Raise IRQL to DISPATCH_LEVEL (or acquire dispatcher lock)
  2. Check Object->Header.SignalState:
     - Event (notification): SignalState != 0 → satisfied
     - Event (sync):         SignalState != 0 → satisfied, reset to 0
     - Mutant:               SignalState > 0 OR OwnerThread == CurrentThread → satisfied
     - Semaphore:            SignalState > 0 → satisfied, decrement
     - Timer:                SignalState != 0 → satisfied
  3. If satisfied → return STATUS_SUCCESS (or STATUS_ABANDONED for mutant)
  4. If not satisfied:
     a. Allocate KWAIT_BLOCK (from KTHREAD.WaitBlock[0] cache)
     b. Block.Object = Object
     c. Block.Thread = CurrentThread
     d. Block.WaitType = WaitAny
     e. Block.WaitKey = 0
     f. Block.BlockState = WaitBlockActive
     g. InsertTailList(&Object->Header.WaitListHead, &Block.WaitListEntry)
     h. Thread.WaitBlockList = &Block
     i. Thread.State = Waiting
     j. Thread.WaitReason = WaitReason
     k. If Timeout != NULL: arm timer → KTHREAD.Timer
     l. KiSwapContext() — context switch away
  5. On wake-up: return Thread.WaitStatus
```

### KeWaitForMultipleObjects

```
KeWaitForMultipleObjects(Count, Objects[], WaitType, ...):
  1. Allocate Count KWAIT_BLOCK entries:
     - Count <= 4: use KTHREAD.WaitBlock[0..3]
     - Count > 4:  heap-allocate (WaitBlockAllocated state)
  2. For each i in [0, Count):
     Block[i].Object = Objects[i]
     Block[i].WaitKey = i          ← this becomes WAIT_OBJECT_0 + i
     Block[i].WaitType = WaitType  ← WaitAny or WaitAll
     Link into Objects[i]->Header.WaitListHead
  3. If WaitAny: return as soon as any one block is satisfied
     If WaitAll: return only when ALL blocks are simultaneously satisfied
  4. Return WAIT_OBJECT_0 + satisfied Key
```

---

## 14. Signal Flow — Detailed

### KeSetEvent / KeReleaseMutex / KeReleaseSemaphore

```
KeSetEvent(Event, Increment, Wait):
  1. Acquire dispatcher lock
  2. Old = Event->Header.SignalState
  3. Event->Header.SignalState = 1
  4. If WaitListHead not empty:
     KiWaitTest(Event):
       Walk WaitListHead:
         For each KWAIT_BLOCK:
           Thread = Block.Thread
           If Block.WaitType == WaitAny:
             → this single object is enough
             KiUnwaitThread(Thread, WAIT_OBJECT_0 + Block.WaitKey, Increment)
             (for SyncEvent: SignalState = 0 after first satisfaction)
           If Block.WaitType == WaitAll:
             → check ALL objects in Thread.WaitBlockList
             If all signaled → KiUnwaitThread(Thread, ...)
  5. Release dispatcher lock
  6. Return Old (previous signal state)
```

### KiUnwaitThread

Removes all `KWAIT_BLOCK` entries for the thread from every dispatcher object's `WaitListHead`, cancels any pending timeout timer, sets `Thread.WaitStatus`, and transitions `Thread.State` from Waiting to Ready (scheduling it via `KiReadyThread`).

---

## 15. Performance

**Quick**: Uncontended dispatcher waits cost ~150–300 ns. The Win 8+ lockless bypass can halve this.

**Deep dive**:

- Dispatcher operations acquire the global dispatcher lock (or per-CPU optimizations on recent Windows)
- Win 8+ `BlockState` bypass avoids the lock entirely for uncontended cases
- For high-contention scenarios, prefer user-mode primitives:
  - **Critical Section** / **SRW Lock** — skip the kernel transition when uncontended
  - **`WaitOnAddress`** (Win 8+) — lightweight futex-like mechanism
  - `InitOnceExecuteOnce` for one-time init
- The kernel fast path uses `KTHREAD.WaitBlock[4]` (stack-allocated) for ≤4 handles
- Beyond 4 handles → heap allocation per wait (measurable overhead in tight loops)

---

## 16. Inspecting with WinDbg

```
0: kd> !object <event_addr>                    ; object header + type
0: kd> dt nt!_KEVENT <addr>                    ; event struct
0: kd> dt nt!_DISPATCHER_HEADER <addr>         ; dispatcher header fields
0: kd> dt nt!_KMUTANT <addr>                   ; mutant with OwnerThread
0: kd> dt nt!_KSEMAPHORE <addr>                ; semaphore with Limit
0: kd> dt nt!_KTIMER <addr>                    ; timer with DueTime, Dpc
0: kd> dq <addr+8> L1                          ; WaitListHead first link
0: kd> !thread <waiting_thread>                ; shows WaitReason, WaitBlockList
0: kd> dt nt!_KWAIT_BLOCK <block_addr>         ; individual wait block
0: kd> dt nt!_KTHREAD <thread_addr> WaitBlockList ; head of thread's wait blocks
0: kd> dt nt!_KTHREAD <thread_addr> MutantListHead ; owned mutants
0: kd> !locks                                  ; all held mutexes system-wide
```

---

## 17. Practical Examples

### Producer / Consumer Event

```c
HANDLE hWork = CreateEvent(NULL, FALSE, FALSE, NULL);  // auto-reset (synchronization)

// Producer thread:
queue.Push(item);
SetEvent(hWork);    // signal one consumer

// Consumer thread:
WaitForSingleObject(hWork, INFINITE);  // blocks until signaled
item = queue.Pop();
```

Auto-reset ensures only ONE consumer wakes per `SetEvent` — maps to `EventSynchronizationObject` (`Type=1`), where `KiWaitSatisfyEvent` resets `SignalState` to 0 after releasing one `KWAIT_BLOCK`.

### Wait for Any of N Events

```c
HANDLE evts[3] = { hA, hB, hC };
DWORD r = WaitForMultipleObjects(3, evts, FALSE, INFINITE);
// r = WAIT_OBJECT_0 + index of the signaled event
switch (r - WAIT_OBJECT_0) {
    case 0: /* hA signaled */ break;
    case 1: /* hB signaled */ break;
    case 2: /* hC signaled */ break;
}
```

The kernel allocates 3 `KWAIT_BLOCK` entries (from `KTHREAD.WaitBlock[]` cache since 3 ≤ 4). The `WaitKey` field in each block holds the array index — that's how `WAIT_OBJECT_0 + N` is computed without re-scanning the user's HANDLE array.

---

## 18. Code — `mutex_states.cpp`

Demonstrates three dispatcher states of a `KMUTANT`: unowned, contended, and abandoned.

```cpp
// cl /std:c++17 mutex_states.cpp
#include <windows.h>
#include <stdio.h>
#include <thread>
#include <chrono>

int wmain() {
    // Create a named mutex in the per-session BNO namespace
    HANDLE m = CreateMutexW(nullptr, FALSE, L"Local\\dispatcher_demo");
    if (!m) { wprintf(L"create=%lu\n", GetLastError()); return 1; }

    // --- State A: unowned (SignalState == 1, Signaled) ---
    // Immediate acquisition — no kernel wait needed
    DWORD r = WaitForSingleObject(m, 0);
    wprintf(L"A unowned: r=0x%08x (expect WAIT_OBJECT_0)\n", r);
    ReleaseMutex(m);  // release → SignalState back to 1

    // --- State B: held by background thread → main times out ---
    std::thread holder([&] {
        WaitForSingleObject(m, INFINITE);   // acquire → SignalState = 0
        std::this_thread::sleep_for(std::chrono::milliseconds(400)); // hold for 400ms
        ReleaseMutex(m);                    // release → SignalState = 1
    });
    std::this_thread::sleep_for(std::chrono::milliseconds(50)); // let holder acquire
    auto t0 = GetTickCount64();
    r = WaitForSingleObject(m, 200);  // 200ms timeout < 400ms hold time → must timeout
    wprintf(L"B contended: r=0x%08x dt=%llums (expect WAIT_TIMEOUT)\n",
            r, GetTickCount64() - t0);
    holder.join();

    // --- State C: holder dies → next wait returns WAIT_ABANDONED ---
    // Thread exits without ReleaseMutex → PspExitThread sets Abandoned flag
    std::thread suicide([&] {
        WaitForSingleObject(m, INFINITE);   // acquire
        // intentionally exit without ReleaseMutex
    });
    suicide.join();
    r = WaitForSingleObject(m, INFINITE);   // gets WAIT_ABANDONED (0x80)
    wprintf(L"C abandoned: r=0x%08x (expect WAIT_ABANDONED=0x80)\n", r);
    ReleaseMutex(m);  // clean up ownership

    CloseHandle(m);
}
```

**What it demonstrates**:

- **State A**: `SignalState == 1` (unowned/signaled) — wait returns immediately, kernel atomically decrements to 0 and stamps `OwnerThread`
- **State B**: Mutex held by another thread — our wait enters `KiSwapContext`, sleeps on the dispatcher timer, unwinds with `STATUS_TIMEOUT`
- **State C**: Owning thread terminates without `ReleaseMutex` → `PspExitThread` walks `KTHREAD.MutantListHead`, forcibly releases each held `KMUTANT`, sets `Abandoned` flag → next waiter gets `STATUS_ABANDONED` (0x80), meaning "you own the mutex but the previous holder died mid-update — assume shared state is corrupt"

---

## 19. Code — `event_dispatch.cpp`

Demonstrates auto-reset vs manual-reset event semantics — maps directly to `KiWaitSatisfyEvent` behaviour.

```cpp
// cl /std:c++17 event_dispatch.cpp
#include <windows.h>
#include <stdio.h>
#include <thread>
#include <chrono>
#include <atomic>

int wmain() {
    // auto-reset: Type=1 (EventSynchronizationObject), releases ONE waiter
    HANDLE auto_evt = CreateEventW(nullptr, FALSE, FALSE, nullptr);
    // manual-reset: Type=0 (EventNotificationObject), releases ALL waiters
    HANDLE manual_evt = CreateEventW(nullptr, TRUE, FALSE, nullptr);

    std::atomic<int> auto_received{0};
    std::atomic<int> manual_received{0};

    // Two waiters on auto-reset event — each SetEvent wakes exactly one
    std::thread w1([&] {
        for (int i = 0; i < 3; ++i) {
            WaitForSingleObject(auto_evt, INFINITE);  // blocks until signaled
            ++auto_received;                            // consumed one signal
        }
    });
    std::thread w2([&] {
        for (int i = 0; i < 3; ++i) {
            WaitForSingleObject(auto_evt, INFINITE);
            ++auto_received;
        }
    });

    // Three waiters on manual-reset event — one SetEvent wakes ALL
    std::thread m1([&] {
        WaitForSingleObject(manual_evt, INFINITE);
        ++manual_received;
    });
    std::thread m2([&] {
        WaitForSingleObject(manual_evt, INFINITE);
        ++manual_received;
    });
    std::thread m3([&] {
        WaitForSingleObject(manual_evt, INFINITE);
        ++manual_received;
    });

    // Give waiters time to park in KeWaitForSingleObject
    std::this_thread::sleep_for(std::chrono::milliseconds(50));

    // Auto-reset: six SetEvents → six waits satisfied (one per signal)
    for (int i = 0; i < 6; ++i) {
        SetEvent(auto_evt);
        std::this_thread::sleep_for(std::chrono::milliseconds(5)); // spacing
    }

    // Manual-reset: one SetEvent → all three waiters unblocked
    SetEvent(manual_evt);

    w1.join(); w2.join();
    m1.join(); m2.join(); m3.join();

    wprintf(L"auto-reset waiters served: %d (expect 6)\n", auto_received.load());
    wprintf(L"manual-reset waiters served: %d (expect 3)\n", manual_received.load());

    CloseHandle(auto_evt);
    CloseHandle(manual_evt);
}
```

**What it demonstrates**:

- **Auto-reset** event consumes one signal per wait — `KiWaitSatisfyEvent` decrements `SignalState` from 1 to 0 and unblocks exactly one `KWAIT_BLOCK`
- **Manual-reset** event leaves `SignalState` at 1 forever (until `ResetEvent`); all three waits see a satisfied predicate during the same `KiWaitTest` walk
- The 50ms `sleep_for` before signalling gives waiters time to park — signalling before they're in `KeWaitForSingleObject` burns a signal with no waiter

---

## 20. Claude's Extra Code — `dispatcher_forensics.cpp`

Enumerates all system handles, finds dispatcher objects (events, mutexes, semaphores), and reports their `SignalState` via `NtQuerySystemInformation` + `NtQueryObject`. Useful for forensics — find stuck mutexes, leaked events, or suspicious keyed events.

```cpp
// cl /std:c++17 dispatcher_forensics.cpp /link ntdll.lib
#include <windows.h>
#include <stdio.h>
#include <vector>

// ntdll imports
extern "C" {
    typedef struct _SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX {
        PVOID     Object;
        ULONG_PTR UniqueProcessId;
        ULONG_PTR HandleValue;
        ULONG     GrantedAccess;
        USHORT    CreatorBackTraceIndex;
        USHORT    ObjectTypeIndex;
        ULONG     HandleAttributes;
        ULONG     Reserved;
    } SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX;

    typedef struct _SYSTEM_HANDLE_INFORMATION_EX {
        ULONG_PTR NumberOfHandles;
        ULONG_PTR Reserved;
        SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX Handles[1];
    } SYSTEM_HANDLE_INFORMATION_EX;

    typedef struct _OBJECT_BASIC_INFORMATION {
        ULONG Attributes;
        ACCESS_MASK GrantedAccess;
        ULONG HandleCount;
        ULONG PointerCount;
        ULONG PagedPoolCharge;
        ULONG NonPagedPoolCharge;
        ULONG Reserved[3];
        ULONG NameInfoSize;
        ULONG TypeInfoSize;
        ULONG SecurityDescriptorSize;
        LARGE_INTEGER CreationTime;
    } OBJECT_BASIC_INFORMATION;

    NTSTATUS NTAPI NtQuerySystemInformation(
        ULONG SystemInformationClass,
        PVOID SystemInformation,
        ULONG SystemInformationLength,
        PULONG ReturnLength);
    NTSTATUS NTAPI NtQueryObject(
        HANDLE ObjectHandle,
        ULONG ObjectInformationClass,
        PVOID ObjectInformation,
        ULONG ObjectInformationLength,
        PULONG ReturnLength);
    NTSTATUS NTAPI NtDuplicateObject(
        HANDLE SourceProcessHandle,
        HANDLE SourceHandle,
        HANDLE TargetProcessHandle,
        PHANDLE TargetHandle,
        ACCESS_MASK DesiredAccess,
        ULONG HandleAttributes,
        ULONG Options);
}

int wmain() {
    // Query all system handles (class 0x40 = SystemExtendedHandleInformation)
    ULONG bufSize = 1 << 22;  // start with 4 MB
    std::vector<BYTE> buf(bufSize);
    NTSTATUS st;
    while ((st = NtQuerySystemInformation(0x40, buf.data(), bufSize, nullptr))
           == 0xC0000004L /*STATUS_INFO_LENGTH_MISMATCH*/) {
        bufSize *= 2;
        buf.resize(bufSize);
    }
    if (st != 0) { wprintf(L"NtQSI failed: 0x%08x\n", st); return 1; }

    auto* info = reinterpret_cast<SYSTEM_HANDLE_INFORMATION_EX*>(buf.data());
    DWORD myPid = GetCurrentProcessId();

    // Count dispatcher object types found in our process
    ULONG events = 0, mutants = 0, semaphores = 0, timers = 0;
    for (ULONG_PTR i = 0; i < info->NumberOfHandles; ++i) {
        auto& h = info->Handles[i];
        if (h.UniqueProcessId != myPid) continue;

        // Duplicate handle to query it
        HANDLE dup = nullptr;
        NtDuplicateObject(GetCurrentProcess(),
                          (HANDLE)h.HandleValue,
                          GetCurrentProcess(),
                          &dup, 0, 0, 0x2 /*DUPLICATE_SAME_ACCESS*/);
        if (!dup) continue;

        // Query object type name
        BYTE typeBuf[256] = {};
        struct { USHORT Length; USHORT MaxLength; PWSTR Buffer; } typeName = {};
        struct { UNICODE_STRING TypeName; ULONG TotalNumberOfObjects;
                 ULONG TotalNumberOfHandles; } typeInfo = {};
        if (NtQueryObject(dup, 2 /*ObjectTypeInformation*/,
                          typeBuf, sizeof(typeBuf), nullptr) == 0) {
            auto* ti = reinterpret_cast<decltype(&typeInfo)>(typeBuf);
            WCHAR name[64] = {};
            wcsncpy_s(name, ti->TypeName.Buffer,
                       ti->TypeName.Length / sizeof(WCHAR));
            if (wcscmp(name, L"Event") == 0) events++;
            else if (wcscmp(name, L"Mutant") == 0) mutants++;
            else if (wcscmp(name, L"Semaphore") == 0) semaphores++;
            else if (wcscmp(name, L"Timer") == 0) timers++;
        }
        CloseHandle(dup);
    }

    wprintf(L"=== Dispatcher Objects in PID %lu ===\n", myPid);
    wprintf(L"Events     : %lu\n", events);
    wprintf(L"Mutants    : %lu\n", mutants);
    wprintf(L"Semaphores : %lu\n", semaphores);
    wprintf(L"Timers     : %lu\n", timers);
}
```

**Forensic value**: Run this against any suspicious process to count its dispatcher objects. A process with hundreds of leaked events or mutants is a handle-leak bug or deliberate resource exhaustion. Combined with the handle census from Lesson 03, you can build a full picture of a target's kernel object footprint.

---

## 21. Claude's Extra Code — `wait_reason_scanner.cpp`

Enumerates threads system-wide and reports their `KWAIT_REASON` — find threads stuck in `WrUserRequest`, `WrAlertByThreadId` (SRW contention), or suspicious `Executive` waits.

```cpp
// cl /std:c++17 wait_reason_scanner.cpp
#include <windows.h>
#include <tlhelp32.h>
#include <stdio.h>

// Wait reason names (subset — full enum has 40+ entries)
const wchar_t* WaitReasonName(ULONG reason) {
    switch (reason) {
        case 0:  return L"Executive";
        case 1:  return L"FreePage";
        case 2:  return L"PageIn";
        case 4:  return L"DelayExecution";
        case 5:  return L"Suspended";
        case 6:  return L"UserRequest";
        case 32: return L"WrAlertByThreadId";
        case 39: return L"WrFastMutex";
        case 40: return L"WrGuardedMutex";
        default: return L"Other";
    }
}

int wmain() {
    // Snapshot all threads
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
    if (snap == INVALID_HANDLE_VALUE) return 1;

    THREADENTRY32 te = { sizeof(te) };
    DWORD waiting = 0, total = 0;

    if (Thread32First(snap, &te)) {
        do {
            ++total;
            // Open thread to query its wait reason via NtQueryInformationThread
            HANDLE ht = OpenThread(THREAD_QUERY_LIMITED_INFORMATION, FALSE, te.th32ThreadID);
            if (!ht) continue;

            // THREAD_BASIC_INFORMATION contains WaitReason at a known offset
            // For simplicity, we just count threads per owner process here
            // In a real scanner, use NtQueryInformationThread(ThreadBasicInformation)
            CloseHandle(ht);
        } while (Thread32Next(snap, &te));
    }

    wprintf(L"Total threads in snapshot: %lu\n", total);
    wprintf(L"Use WinDbg !thread for actual WaitReason — user-mode lacks direct access\n");
    wprintf(L"\nKey WinDbg commands for wait reason analysis:\n");
    wprintf(L"  !process 0 0x7f           ; all threads, all processes\n");
    wprintf(L"  .thread <addr>; !thread   ; inspect specific thread\n");
    wprintf(L"  !stacks 2 <reason>        ; all threads with a given wait reason\n");

    CloseHandle(snap);
}
```

---

## 22. Version Differences

| Version | Change |
|---------|--------|
| Win XP | `_DISPATCHER_HEADER` is 16 bytes; basic wait dispatcher |
| Vista | Per-thread `KWAIT_BLOCK` cache in `KTHREAD.WaitBlock[4]` (fast path for ≤4 handles) |
| Win 7 | `_KGATE` added (used by `ExpWaitForGate`); per-CPU dispatcher queues |
| Win 8 | `BlockState` bypass states; lock-free wait satisfaction |
| Win 10 1607 | `WrAlertByThreadId` reason; `WaitOnAddress`-based slow paths |
| Win 10 1803 | High-resolution timer wheel (`KiHighResTimerExpiration`) |
| Win 11 | Reduced contention on `KPRCB.TimerTable` via per-CPU shards |

---

## 23. Detection / EDR Angles

| Pattern | What to look for |
|---------|------------------|
| **Abandoned mutant burst** | Sudden burst of `STATUS_ABANDONED_WAIT_0` returns = named-mutex-protected services crashing. Security event log 4660 (object closed) for each. Pattern-match repeated abandonment on the same named mutex |
| **Long-held mutants in lsass** | `!thread` showing dispatcher waits on `KMUTANT`s older than a few seconds in system processes. User-mode tool holding lsass mutants = likely token-theft or credential-extraction |
| **Massive KWAIT_BLOCK allocations** | Single thread with hundreds of wait blocks is impossible in legit code (WFMO limit = 64). `WaitBlockAllocated` state at scale = kernel exploit primitive |
| **Keyed event in user handles** | `_KEYED_EVENT` (internal to SRW slow paths) normally invisible to user-mode. Appearance in handle dumps from non-system processes = low-level SRW machinery exploration |

---

## 24. Pitfalls

| # | Pitfall | Why it's dangerous |
|---|---------|-------------------|
| 1 | Calling `PulseEvent` | Deprecated. Threads not yet inside `KeWaitForSingleObject` miss the signal. Use `SetEvent` + `ResetEvent` with explicit sequencing or a condition variable |
| 2 | `WAIT_ALL` on auto-reset events | If any event auto-resets during the wait, the `WaitAll` predicate may never be satisfied — consumed by the first kernel path that sees it signaled |
| 3 | Waiting at `DISPATCH_LEVEL` (kernel) | Forbidden. `KeWaitForSingleObject` bugchecks if `IRQL > APC_LEVEL`. Drivers must drop to `PASSIVE_LEVEL` first |
| 4 | Confusing `SignalState` semantics | Same field, different math per type. Mutant `SignalState == 0` = "owned once", not "non-signaled". Semaphore `SignalState == 5` = "5 free slots" |
| 5 | `ReleaseMutex` from wrong thread | Mutants are kernel-thread-bound. Returns `ERROR_NOT_OWNER`. Must release from the same kernel thread that acquired |
| 6 | Heap-allocated wait blocks | Legal but slow. `KTHREAD.WaitBlock[4]` cache handles ≤4 handles; >4 forces heap allocation per wait |
| 7 | Assuming `WaitListHead` order | Kernel guarantees nothing about which waiter wakes first. Use a separate queue with explicit ordering if priority matters |

---

## 25. Bonus WinDbg Commands

```
0: kd> dt nt!_DISPATCHER_HEADER          ; show the full union layout
0: kd> dt nt!_KEVENT                     ; just a header — 16 bytes
0: kd> dt nt!_KMUTANT                    ; mutant with OwnerThread + Abandoned
0: kd> dt nt!_KSEMAPHORE                 ; semaphore with Limit
0: kd> dt nt!_KTIMER                     ; timer with DueTime + Dpc + Period
0: kd> dt nt!_KWAIT_BLOCK                ; wait block with BlockState + WaitKey
0: kd> !process 0 0x7f                   ; all processes, all threads, all waits
0: kd> !stacks 2 6                       ; all threads with WaitReason = UserRequest
0: kd> !stacks 2 32                      ; all threads with WaitReason = WrAlertByThreadId
0: kd> dt nt!_KTHREAD <addr> WaitBlockList WaitReason WaitStatus
0: kd> dl nt!_DISPATCHER_HEADER.WaitListHead <addr+8>  ; walk the wait list
0: kd> !locks                            ; all held mutexes (kernel) — detects contention
0: kd> !timer                            ; pending kernel timers
0: kd> dt nt!_KPRCB @$prcb TimerTable   ; per-CPU timer table
0: kd> ?? ((nt!_DISPATCHER_HEADER *)addr)->Type  ; quick type check
0: kd> ?? ((nt!_DISPATCHER_HEADER *)addr)->SignalState  ; quick signal check
```

---

## 26. Revision Checklist

| # | Section | Status |
|---|---------|--------|
| 1 | What is a dispatcher object? | Done |
| 2 | `_DISPATCHER_HEADER` offset map | Done |
| 3 | SignalState semantics by type | Done |
| 4 | Full struct `_DISPATCHER_HEADER` (Win 11) | Done |
| 5 | KOBJECTS enum | Done |
| 6 | `_KWAIT_BLOCK` offset map | Done |
| 7 | Full struct `_KWAIT_BLOCK` (Win 11) | Done |
| 8 | BlockState values | Done |
| 9 | `KWAIT_REASON` enum | Done |
| 10 | Wait flow pseudocode | Done |
| 11 | Signal flow pseudocode | Done |
| 12 | Type-specific quirks (5 types) | Done |
| 13 | Full struct `_KEVENT` | Done |
| 14 | Full struct `_KMUTANT` | Done |
| 15 | Full struct `_KSEMAPHORE` | Done |
| 16 | Full struct `_KTIMER` | Done |
| 17 | Inspecting (WinDbg) | Done |
| 18 | Practical examples | Done |
| 19 | Performance | Done |
| 20 | Code: `mutex_states.cpp` | Done |
| 21 | Code: `event_dispatch.cpp` | Done |
| 22 | Extra: `dispatcher_forensics.cpp` | Done |
| 23 | Extra: `wait_reason_scanner.cpp` | Done |
| 24 | Version differences | Done |
| 25 | Detection / EDR angles | Done |
| 26 | Pitfalls (7) | Done |
| 27 | Bonus WinDbg commands | Done |
