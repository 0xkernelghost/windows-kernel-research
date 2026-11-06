# Lesson 08 — Wait Functions

> Module 5 · Object Manager & Synchronization
> WaitForSingleObject, WaitForMultipleObjects, alertable variants, MsgWait, RegisterWait, kernel KeWait*, return codes, KWAIT_REASON, full open-path trace.

---

## Diagram Table

| # | Diagram | Link |
|---|---------|------|
| 1 | Wait APIs, return codes, limits, alertable variants | ![Wait APIs overview](assets/Lesson-08-wait-apis-overview.svg) |
| 2 | Ob* call graph, kernel wait path, worked example | ![Ob call graph & wait path](assets/Lesson-08-ob-callgraph-wait-path.svg) |
| 3 | KWAIT_REASON enum, EDR angles, pitfalls, version timeline | ![KWAIT_REASON, EDR & pitfalls](assets/Lesson-08-kwait-reason-edr-pitfalls.svg) |

---

## 1. Basic Waits

### Quick Revision

Two fundamental wait functions: `WaitForSingleObject` (one handle) and `WaitForMultipleObjects` (up to 64 handles, WaitAny or WaitAll). Both take a timeout in milliseconds. Return codes encode which handle signaled, whether a mutex was abandoned, or whether the call timed out.

### Deep Dive

```c
DWORD WaitForSingleObject(HANDLE h, DWORD timeoutMs);
DWORD WaitForMultipleObjects(DWORD count, const HANDLE* arr, BOOL waitAll, DWORD timeoutMs);
```

**Return codes**:

| Return | Constant | Meaning |
|--------|----------|---------|
| `0x00000000` | `WAIT_OBJECT_0` | Handle 0 satisfied; or (WFMO + WaitAny) index 0 |
| `0x00000000+N` | `WAIT_OBJECT_0 + N` | (WFMO + WaitAny) handle N satisfied, `N < count` |
| `0x00000080` | `WAIT_ABANDONED_0` | Mutex 0 was abandoned |
| `0x00000080+N` | `WAIT_ABANDONED_0 + N` | Mutex N was abandoned |
| `0x000000C0` | `WAIT_IO_COMPLETION` | Alertable wait interrupted by user APC |
| `0x00000102` | `WAIT_TIMEOUT` | Timeout elapsed before any object signaled |
| `0xFFFFFFFF` | `WAIT_FAILED` | Error; check `GetLastError()` |

**Correct decoding** (critical for production code):

```c
// CORRECT:
if (r >= WAIT_OBJECT_0 && r < WAIT_OBJECT_0 + count)       // satisfied
if (r >= WAIT_ABANDONED_0 && r < WAIT_ABANDONED_0 + count)  // abandoned mutex

// WRONG — silently treats abandoned as success:
if (r == WAIT_OBJECT_0) { ... }  // misses WAIT_ABANDONED_0 (0x80)!
```

The trap: `WAIT_ABANDONED_0` is `0x80` (`STATUS_ABANDONED_WAIT_0`). Code that does `if (r == WAIT_OBJECT_0)` and ignores the abandonment family will silently treat an abandoned mutex acquisition as successful — operating on potentially-corrupted protected state.

`WAIT_IO_COMPLETION` (`0xC0`) is returned only when `bAlertable = TRUE`. Code that calls `SleepEx(INFINITE, TRUE)` and ignores this enters an infinite loop of APCs satisfying the wait without making progress; always check for `0xC0` and either re-wait or handle the APC explicitly.

---

## 2. Timeout

### Quick Revision

- `0` — poll (no block, immediate return)
- `INFINITE` (`0xFFFFFFFF`) — block forever
- Else: milliseconds

### Deep Dive

Win32 `WaitFor*` takes a `DWORD` timeout in milliseconds. The kernel converts this to a 100-ns `LARGE_INTEGER` by multiplying by `-10000` (negative = relative in `NtWaitForSingleObject`'s convention). The wait deadline is stored **absolute**, not relative; the kernel's per-CPU timer wheel handles expiry.

**Resolution caveats**:

- Default system tick is **15.625 ms**. A timeout of 1ms typically returns ~15ms later — the timer wheel doesn't fire mid-tick on default systems
- `timeBeginPeriod(1)` (from `winmm.dll`) raises the global tick rate to 1ms but increases power consumption
- High-resolution timers (`CREATE_WAITABLE_TIMER_HIGH_RESOLUTION`) bypass tick coalescing for that specific timer but don't help generic `WaitFor*` timeouts
- A timeout of `0` does **not** enter the timer wheel — the syscall returns immediately if the object is non-signaled
- A timeout of `INFINITE` (`0xFFFFFFFF`) maps to absolute deadline `LLONG_MIN`, which the timer wheel ignores
- For sub-millisecond wait precision, the only reliable option is a busy-wait with `YieldProcessor` (costs CPU). `KQUEUE` (IOCP) is more sub-tick-friendly because it doesn't enter the timer wheel for short-timeout dequeues

---

## 3. Alertable Variants

### Quick Revision

When `bAlertable = TRUE`, user-mode APCs can deliver during the wait — returns `WAIT_IO_COMPLETION`. Required for `ReadFileEx`/`WriteFileEx` completion callbacks.

### Deep Dive

```c
DWORD WaitForSingleObjectEx(HANDLE h, DWORD timeoutMs, BOOL bAlertable);
DWORD WaitForMultipleObjectsEx(DWORD c, const HANDLE* arr, BOOL all, DWORD t, BOOL bAlertable);
DWORD SleepEx(DWORD ms, BOOL bAlertable);
DWORD MsgWaitForMultipleObjectsEx(DWORD c, const HANDLE* arr, DWORD t,
    DWORD wakeMask, DWORD flags);
```

When `bAlertable = TRUE`, the thread enters an "alertable" state in the kernel (`KTHREAD.Alertable = TRUE`). User-mode APCs queued to `KTHREAD.ApcState.ApcListHead[UserMode]` can then be dispatched, which wakes the thread with `WAIT_IO_COMPLETION`.

**Use case**: `ReadFileEx` queues a user APC for completion — thread sleeps `SleepEx(INFINITE, TRUE)` waiting for it.

---

## 4. MsgWait — UI Thread Waits

### Quick Revision

UI threads need to pump messages while waiting. `MsgWaitForMultipleObjectsEx` combines dispatcher-object waits with Windows message queue monitoring.

### Deep Dive

```c
DWORD r = MsgWaitForMultipleObjectsEx(
    1, &hEvent,
    INFINITE,
    QS_ALLINPUT,                  // any message wakes
    MWMO_ALERTABLE | MWMO_INPUTAVAILABLE);

if (r == WAIT_OBJECT_0 + 1) {   // message available (count + 0 = index after handles)
    MSG msg;
    while (PeekMessage(&msg, NULL, 0, 0, PM_REMOVE)) {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
    }
}
```

The message queue is **not** a true dispatcher object — it's a special slot appended at index `count`. This is also why `WAIT_ALL` cannot be combined with `MsgWaitForMultipleObjectsEx`: the kernel can't synthesise a satisfaction predicate over message queues and dispatcher objects together.

---

## 5. RegisterWaitForSingleObject

### Quick Revision

Offloads the wait to a system threadpool worker thread. Callback fires on signal or timeout. Dramatically more scalable than one-thread-per-handle.

### Deep Dive

```c
HANDLE wait;
RegisterWaitForSingleObject(&wait, h, MyCallback, ctx,
    INFINITE, WT_EXECUTEDEFAULT | WT_EXECUTEONLYONCE);

VOID CALLBACK MyCallback(PVOID ctx, BOOLEAN timeout) {
    // runs in threadpool worker
}
UnregisterWait(wait);          // asynchronous teardown
// UnregisterWaitEx(wait, event); // synchronous — blocks until callback done
```

**WT flags**:

| Flag | Meaning |
|------|---------|
| `WT_EXECUTEDEFAULT` | Default threadpool thread; long-running OK |
| `WT_EXECUTEINIOTHREAD` | I/O completion thread; must return fast |
| `WT_EXECUTEINPERSISTENTTHREAD` | Dedicated thread for life; costly |
| `WT_EXECUTEONLYONCE` | Auto-unregister after first signal |

Internally uses `_TP_WAIT` objects (visible as type "TpWorkerFactory" in WinObj). Each handle adds a `_KWAIT_BLOCK` to the underlying dispatcher's `WaitListHead`; signal dispatches a threadpool callback rather than waking a dedicated thread — scales to **thousands** of handles without thread-per-handle explosion.

**Critical teardown**: `UnregisterWaitEx` with a completion-event handle is the **only safe way** to tear down a registration while a callback may be running. Without it, you risk freeing context while the callback is still dereferencing it — classic **use-after-free**.

---

## 6. WaitForInputIdle

### Quick Revision

For child UI processes — returns when the child's UI message loop is idle:

```c
WaitForInputIdle(pi.hProcess, INFINITE);   // returns when child UI is ready
```

---

## 7. Limits — 64-Handle Ceiling

### Quick Revision

`WaitForMultipleObjects` supports max `MAXIMUM_WAIT_OBJECTS = 64` handles. For more, batch or use IOCP-based design.

### Deep Dive

The 64-handle ceiling falls out of the kernel's wait-block allocation strategy:

- `NtWaitForMultipleObjects` reserves space for N `KWAIT_BLOCK` entries:
  - **Fast path** (≤4 handles): uses `KTHREAD.WaitBlock[4]` (preallocated, on-stack, no allocation)
  - **5-64 handles**: `_THREAD_LOCK_STACK_RESERVED` slab
  - **>64**: the linked-list traversal in `KiWaitTest` becomes long enough to hurt scheduler latency on every signal of any object in the wait set → API hard-rejects with `STATUS_INVALID_PARAMETER`

For larger fan-in, design with **I/O Completion Ports** — IOCP coalesces an arbitrary number of signal sources onto a single dequeue API.

**WAIT_ALL triples the kernel cost**: every wait block has `WaitType = WaitAll`, and the satisfaction predicate in `KiWaitTest` must walk **every block** of the thread's wait set on each signal to confirm the conjunction. With `WAIT_ANY` the very first satisfied block short-circuits the test.

---

## 8. Native Equivalents

| Win32 | Native |
|-------|--------|
| `WaitForSingleObject` | `NtWaitForSingleObject` |
| `WaitForMultipleObjects` | `NtWaitForMultipleObjects` |
| `WaitForSingleObjectEx` | same + alertable parameter |
| `MsgWaitForMultipleObjectsEx` | `NtWaitForMultipleObjects32` + user32 |

---

## 9. Kernel-Mode Wait Functions

### Quick Revision

In drivers, use `KeWaitForSingleObject` / `KeWaitForMultipleObjects` with explicit mode, reason, and timeout parameters.

### Deep Dive

```c
KeWaitForSingleObject(obj, reason, mode, alertable, timeout);
KeWaitForMultipleObjects(count, objs, type, reason, mode, alertable, timeout, waitBlocks);
```

- `mode`: `KernelMode` or `UserMode`. `KernelMode` blocks user APCs from interrupting
- `reason`: `KWAIT_REASON` enum value — ends up in `KTHREAD.WaitReason`

**IRQL constraints**:
- `KeWaitFor*` only at `PASSIVE_LEVEL` or `APC_LEVEL`
- At `DISPATCH_LEVEL+`, you **cannot wait** (scheduler is suspended)
- Violating this → **BugCheck** (IRQL_NOT_LESS_OR_EQUAL or similar)

---

## 10. Ob* / Obp* Call Graph for WaitForSingleObject

```
WaitForSingleObject (kernel32)
  → WaitForSingleObjectEx (kernel32)
    → NtWaitForSingleObject (ntdll syscall stub)
      → NtWaitForSingleObject (kernel side)
        → ObReferenceObjectByHandle(handle, SYNCHRONIZE, NULL, mode, &object, NULL)
          → ExpLookupHandleTableEntry
          → check entry.GrantedAccess & SYNCHRONIZE
          → reconstruct DISPATCHER_HEADER address
          → bump _OBJECT_HEADER.PointerCount
        → KeWaitForSingleObject(object, UserRequest, mode, alertable, timeout)
          → KiAcquireDispatcherLock
          → if SignalState satisfies wait:
              → KiWaitSatisfyAny: decrement state, unlink, return STATUS_SUCCESS
          → else:
              → KiAllocateWaitBlock (from KTHREAD.WaitBlock[4] or heap)
              → link block to thread.WaitBlockList and object.WaitListHead
              → KTHREAD.State = Waiting
              → KiReleaseDispatcherLock
              → KiSwapContext (yield to next runnable thread)
              ... eventually wakes ...
              → return KTHREAD.WaitStatus
        → ObDereferenceObject(object)
        → return wait status to user
```

**Key insight**: `ObReferenceObjectByHandle` runs on **every** wait — the kernel cannot trust a stale pointer cached from a previous syscall. The handle table is the source of truth, and access is rechecked every entry. This is also why `DuplicateHandle` with a stripped `SYNCHRONIZE` bit yields a handle that can't be waited on even by the original creator.

---

## 11. Worked Example — Full Open Path

A complete trace for `WaitForSingleObject(hEvent, 500)`:

```
0. User-mode caller has HANDLE hEvent = 0x0148.

1. WaitForSingleObject(0x0148, 500)
   → WaitForSingleObjectEx(0x0148, 500, FALSE)
   → NtWaitForSingleObject(0x0148, FALSE, &timeout_li)
     where timeout_li.QuadPart = -5000000 (500ms in 100-ns ticks)

2. Kernel entry via syscall stub. PreviousMode = UserMode.

3. ObReferenceObjectByHandle(0x0148, SYNCHRONIZE, NULL, UserMode, &obj, NULL):
   a. ExpLookupHandleTableEntry walks current process's handle table.
   b. Reads entry.LowValue, reconstructs object header pointer.
   c. Reads entry.GrantedAccess = 0x1F0003 (EVENT_ALL_ACCESS).
   d. Checks (GrantedAccess & SYNCHRONIZE) — yes.
   e. Bumps _OBJECT_HEADER.PointerCount.
   f. Returns pointer to body (KEVENT, 16 bytes).

4. KeWaitForSingleObject(kevent, UserRequest, UserMode, FALSE, &timeout_li):
   a. KiAcquireDispatcherLock (per-CPU spinlock).
   b. Reads kevent.Header.SignalState.
      If 1 (signaled): KiWaitSatisfyEvent decrements to 0 (auto-reset)
                       or leaves at 1 (notification); releases lock;
                       returns STATUS_SUCCESS.
      If 0 (non-signaled): proceed to park.
   c. KiAllocateWaitBlock — uses KTHREAD.WaitBlock[0] (preallocated slot).
   d. Initialise block: WaitType=WaitAny, BlockState=WaitBlockActive,
      Object=kevent, Thread=current.
   e. InsertTailList(&kevent.Header.WaitListHead, &block.WaitListEntry).
   f. Set KTHREAD.WaitStatus = STATUS_TIMEOUT (default).
   g. Install timer in per-CPU timer wheel with deadline = now + 500ms.
   h. KTHREAD.State = Waiting; KTHREAD.WaitReason = UserRequest.
   i. KiReleaseDispatcherLock.
   j. KiSwapContext: pick next runnable thread; this thread blocked.

5. ... time passes; either the event is signaled or the timer fires ...

6a. SIGNALED PATH (KeSetEvent called by another thread):
    → KiAcquireDispatcherLock
    → kevent.Header.SignalState = 1
    → KiWaitTest walks WaitListHead, finds our block, sees predicate
      now satisfied. Decrements SignalState to 0 (auto-reset).
    → KiSignalThread: unlink block, set thread State = Ready,
      WaitStatus = STATUS_SUCCESS (== 0 == WAIT_OBJECT_0).
    → Cancel pending timer wheel entry.
    → Release lock.
    → Scheduler eventually runs us; return STATUS_SUCCESS.

6b. TIMEOUT PATH (timer fires first):
    → KiTimerExpiration runs as DPC.
    → KiSignalThreadForTimeout sets WaitStatus = STATUS_TIMEOUT,
      unlinks block, marks Ready.
    → Resume; kernel32 maps STATUS_TIMEOUT (0x102) to WAIT_TIMEOUT.

7. ObDereferenceObject(kevent) drops the PointerCount bump.
8. Return code propagated to user-mode.
```

Every wait follows this exact pattern. The differences across `WaitForSingleObject` / `WaitForMultipleObjects` / `WaitForSingleObjectEx` / alertable variants are confined to **step 4**: how many wait blocks are allocated, what wait type (Any/All), and whether the thread enters the "alertable" state that lets user APCs interrupt the park.

---

## 12. KWAIT_REASON Enumeration

`KeWaitForSingleObject` takes a `KWAIT_REASON` parameter; the value ends up in `KTHREAD.WaitReason` and is what `!thread` and PerfView's "thread time" view display.

**Full enum (Win 11 23H2)**:

| Reason | Value | Triggered by |
|--------|-------|-------------|
| `Executive` | 0 | Default in `KeWaitForSingleObject` when reason not specified |
| `FreePage` | 1 | Memory manager waiting for free page list |
| `PageIn` | 2 | Waiting for a soft page fault |
| `PoolAllocation` | 3 | Pool allocator low-memory wait |
| `DelayExecution` | 4 | `KeDelayExecutionThread` (Sleep/SleepEx) |
| `Suspended` | 5 | `NtSuspendThread` |
| `UserRequest` | 6 | `WaitForSingleObject` / `WaitForMultipleObjects` |
| `WrExecutive` | 7 | Same as Executive, suspended thread |
| `WrFreePage` | 8 | Same as FreePage, suspended |
| `WrPageIn` | 9 | Suspended page-in |
| `WrPoolAllocation` | 10 | Suspended pool wait |
| `WrDelayExecution` | 11 | Suspended Sleep |
| `WrSuspended` | 12 | (legacy) |
| `WrUserRequest` | 13 | Suspended user wait |
| `WrEventPair` | 14 | (legacy event pair primitive) |
| `WrQueue` | 15 | I/O completion port wait |
| `WrLpcReceive` | 16 | ALPC receive |
| `WrLpcReply` | 17 | ALPC reply wait |
| `WrVirtualMemory` | 18 | Virtual memory operation |
| `WrPageOut` | 19 | Page-out completion |
| `WrRendezvous` | 20 | `KeRendezvous` synchronisation |
| `WrKeyedEvent` | 21 | (legacy) keyed event |
| `WrTerminated` | 22 | Thread termination wait |
| `WrProcessInSwap` | 23 | Process swap completion |
| `WrCpuRateControl` | 24 | CPU rate control throttling |
| `WrCalloutStack` | 25 | Callout stack wait |
| `WrKernel` | 26 | Generic kernel-internal wait |
| `WrResource` | 27 | `ERESOURCE` wait |
| `WrPushLock` | 28 | `EX_PUSH_LOCK` contention |
| `WrMutex` | 29 | `KMUTANT` wait |
| `WrQuantumEnd` | 30 | Quantum-end yield |
| `WrDispatchInt` | 31 | Dispatch interrupt wait |
| `WrPreempted` | 32 | Preempted by higher-priority thread |
| `WrYieldExecution` | 33 | `SwitchToThread` / `Sleep(0)` |
| `WrFastMutex` | 34 | `ExAcquireFastMutex` slow path |
| `WrGuardedMutex` | 35 | `KeAcquireGuardedMutex` slow path |
| `WrRundown` | 36 | Rundown protection wait |
| `WrAlertByThreadId` | 37 | `WaitOnAddress` / SRW lock slow path |
| `WrDeferredPreempt` | 38 | Deferred preemption |
| `WrPhysicalFault` | 39 | Hardware fault wait |
| `WrIoRing` | 40 | I/O Ring (`IoRing` API) wait |

**Debugging**: `!thread <addr>` shows the reason in human-readable form. `WrUserRequest` is the default for user-mode `WaitFor*`; anything else = the kernel telling you "this thread is stuck for a system reason, not a wait you initiated".

---

## 13. Code — `wait_modes.cpp` (from doc)

```cpp
// cl /std:c++17 wait_modes.cpp
// Demonstrates WAIT_ANY, WAIT_ALL, WAIT_TIMEOUT, and WAIT_ABANDONED.
#include <windows.h>
#include <stdio.h>
#include <thread>
#include <chrono>

// Helper to decode wait return codes
static const wchar_t* DecodeWait(DWORD r) {
    if (r >= WAIT_ABANDONED_0 && r < WAIT_ABANDONED_0 + 64)
        return L"WAIT_ABANDONED";        // 0x80+N — mutex abandoned
    if (r == WAIT_TIMEOUT)        return L"WAIT_TIMEOUT";    // 0x102
    if (r == WAIT_FAILED)         return L"WAIT_FAILED";     // 0xFFFFFFFF
    if (r < WAIT_OBJECT_0 + 64)   return L"WAIT_OBJECT_0+N"; // 0x00+N
    return L"?";
}

int wmain() {
    HANDLE evt = CreateEventW(nullptr, FALSE, FALSE, nullptr);     // auto-reset
    HANDLE mtx = CreateMutexW(nullptr, FALSE, nullptr);            // unowned
    HANDLE sem = CreateSemaphoreW(nullptr, 0, 4, nullptr);         // count=0
    HANDLE all[3] = { evt, mtx, sem };

    // Test 1: WAIT_ANY — timer signals event after 100ms
    std::thread([&] {
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
        SetEvent(evt);   // signal handle at index 0
    }).detach();
    DWORD r = WaitForMultipleObjects(3, all, FALSE /*WaitAny*/, 1000);
    wprintf(L"WAIT_ANY:   r=0x%08x (%s, index=%lu)\n",
            r, DecodeWait(r), r - WAIT_OBJECT_0);
    // Expect: r=0x00000000 (WAIT_OBJECT_0+0, index=0 — event was signaled)

    // Test 2: WAIT_ALL — signal all three simultaneously
    SetEvent(evt);                         // event signaled
    ReleaseSemaphore(sem, 1, nullptr);     // semaphore count=1
    // mutex is already unowned (SignalState=1) — all three now satisfied
    r = WaitForMultipleObjects(3, all, TRUE /*WaitAll*/, 1000);
    wprintf(L"WAIT_ALL:   r=0x%08x (%s)\n", r, DecodeWait(r));
    // Expect: r=0x00000000 (WAIT_OBJECT_0 — all satisfied simultaneously)
    ReleaseMutex(mtx);  // release mutex we just acquired via WaitAll

    // Test 3: WAIT_TIMEOUT — nothing signalled within 150ms
    r = WaitForMultipleObjects(3, all, FALSE, 150);
    wprintf(L"timeout:    r=0x%08x (%s)\n", r, DecodeWait(r));
    // Expect: r=0x00000102 (WAIT_TIMEOUT)

    // Test 4: WAIT_ABANDONED — thread holds mutex then dies
    std::thread suicide([&] { WaitForSingleObject(mtx, INFINITE); });
    suicide.join();   // thread exits while owning mutex → abandoned
    r = WaitForMultipleObjects(3, all, FALSE, INFINITE);
    wprintf(L"abandoned:  r=0x%08x (%s, mtx idx=1)\n", r, DecodeWait(r));
    // Expect: r=0x00000081 (WAIT_ABANDONED_0+1, index=1 — mutex at slot 1)
    ReleaseMutex(mtx);  // must release after acquiring abandoned mutex

    CloseHandle(evt); CloseHandle(mtx); CloseHandle(sem);
}
```

**Two return-code semantics worth highlighting**:

1. **WAIT_ANY**: return value minus `WAIT_OBJECT_0` is the index of the **first** satisfied object — specifically the **lowest-indexed** one. The kernel walks wait blocks in order, so if `event[0]` and `event[1]` are both signalled simultaneously, you always see index 0. Exploitable for priority: put the high-priority handle in slot 0.

2. **WAIT_ALL**: requires every handle to be in its satisfied state **simultaneously**, checked **atomically** under the dispatcher lock. If an auto-reset event consumed itself in a previous wait, WAIT_ALL blocks forever even though "at some point" all three were ready. The atomic snapshot semantics = transactional "all-or-nothing" gate.

---

## 14. Code — `pool_wait.cpp` (from doc)

```cpp
// cl /std:c++17 pool_wait.cpp
// Realistic threadpool wait with RegisterWaitForSingleObject,
// controlled cancellation, and safe teardown.
#include <windows.h>
#include <stdio.h>
#include <vector>
#include <atomic>

struct Ctx {
    HANDLE  hStop;                     // (unused in this demo)
    HANDLE  hWait;                     // registration handle from RegisterWait
    HANDLE  hEvent;                    // the event we wait on
    std::atomic<int> fires{0};         // callback fire counter
    const wchar_t* label;
};

// Threadpool callback — runs in worker thread context
static VOID CALLBACK OnSignaled(PVOID p, BOOLEAN timedOut) {
    auto* c = (Ctx*)p;
    if (timedOut) wprintf(L"  [%s] timeout\n", c->label);
    else {
        ++c->fires;
        wprintf(L"  [%s] signal #%d\n", c->label, c->fires.load());
    }
}

int wmain() {
    // Five events; one threadpool registration each.
    constexpr int N = 5;
    Ctx ctx[N];
    for (int i = 0; i < N; ++i) {
        ctx[i].hStop  = nullptr;
        ctx[i].hEvent = CreateEventW(nullptr, FALSE, FALSE, nullptr);  // auto-reset
        ctx[i].label  = L"evt";
        // Register: kernel monitors hEvent; when signaled, calls OnSignaled
        if (!RegisterWaitForSingleObject(
                &ctx[i].hWait, ctx[i].hEvent,
                OnSignaled, &ctx[i],
                INFINITE,                     // no timeout
                WT_EXECUTEDEFAULT))           // default threadpool thread
        {
            wprintf(L"register err=%lu\n", GetLastError());
            return 1;
        }
    }

    // Fire each event twice.
    for (int round = 0; round < 2; ++round) {
        for (int i = 0; i < N; ++i) {
            SetEvent(ctx[i].hEvent);   // trigger callback
            Sleep(20);                 // slight delay between fires
        }
    }
    Sleep(200);  // let pool callbacks drain

    // Unregister cleanly with synchronous wait for outstanding callbacks.
    // UnregisterWaitEx with completion event = ONLY SAFE teardown when
    // callback might be running (prevents use-after-free of ctx).
    HANDLE done = CreateEvent(nullptr, TRUE, FALSE, nullptr);
    for (int i = 0; i < N; ++i) {
        UnregisterWaitEx(ctx[i].hWait, done);   // blocks until callback done
        WaitForSingleObject(done, INFINITE);     // wait for completion
        ResetEvent(done);                        // reset for next iteration
        CloseHandle(ctx[i].hEvent);
    }
    CloseHandle(done);

    int total = 0;
    for (auto& c : ctx) total += c.fires.load();
    wprintf(L"total fires=%d (expect %d)\n", total, N * 2);
}
```

---

## 15. Extra Code — `alertable_wait_demo.cpp` (Claude)

```cpp
// cl /std:c++17 alertable_wait_demo.cpp
// Demonstrates alertable waits, APC delivery, and MsgWait pattern.
#include <windows.h>
#include <stdio.h>
#include <thread>

// User-mode APC callback
static VOID CALLBACK MyApc(ULONG_PTR param) {
    wprintf(L"  APC delivered! param=0x%llx\n", (unsigned long long)param);
}

// ReadFileEx completion callback (user APC)
static VOID CALLBACK ReadDone(DWORD err, DWORD bytes, LPOVERLAPPED ov) {
    wprintf(L"  ReadFileEx complete: err=%lu bytes=%lu\n", err, bytes);
}

int wmain() {
    // --- Demo 1: QueueUserAPC + alertable SleepEx ---
    wprintf(L"=== Demo 1: QueueUserAPC ===\n");
    HANDLE self = GetCurrentThread();

    // Queue APC to ourselves
    QueueUserAPC(MyApc, self, 0xDEADBEEF);

    // Non-alertable sleep — APC does NOT fire
    DWORD r = SleepEx(100, FALSE);
    wprintf(L"  SleepEx(FALSE) returned %lu (not WAIT_IO_COMPLETION)\n", r);

    // Alertable sleep — APC fires
    r = SleepEx(100, TRUE);
    wprintf(L"  SleepEx(TRUE) returned %lu (expect 0xC0 = WAIT_IO_COMPLETION)\n", r);

    // --- Demo 2: Cancellable wait pattern ---
    wprintf(L"\n=== Demo 2: Cancellable Wait ===\n");
    HANDLE hWork = CreateEventW(NULL, FALSE, FALSE, NULL);
    HANDLE hStop = CreateEventW(NULL, TRUE, FALSE, NULL);

    // Worker thread signals after 200ms
    std::thread([&] {
        Sleep(200);
        SetEvent(hWork);
    }).detach();

    HANDLE objs[2] = { hWork, hStop };
    r = WaitForMultipleObjects(2, objs, FALSE, INFINITE);
    if (r == WAIT_OBJECT_0) {
        wprintf(L"  Work signaled (index 0)\n");
    } else if (r == WAIT_OBJECT_0 + 1) {
        wprintf(L"  Stop requested (index 1)\n");
    }

    // --- Demo 3: Timeout retry loop ---
    wprintf(L"\n=== Demo 3: Timeout Retry ===\n");
    HANDLE hDelayed = CreateEventW(NULL, FALSE, FALSE, NULL);
    std::thread([&] {
        Sleep(350);
        SetEvent(hDelayed);
    }).detach();

    int attempts = 0;
    while ((r = WaitForSingleObject(hDelayed, 100)) == WAIT_TIMEOUT) {
        wprintf(L"  Attempt %d: timeout, retrying...\n", ++attempts);
    }
    wprintf(L"  Signaled after %d retries\n", attempts);

    CloseHandle(hWork);
    CloseHandle(hStop);
    CloseHandle(hDelayed);
    return 0;
}
```

---

## 16. Extra Code — `wait_chain_analyzer.cpp` (Claude)

```cpp
// cl /std:c++17 wait_chain_analyzer.cpp advapi32.lib
// Walks wait chains for all threads in a target process.
// Shows what each thread is waiting on and detects deadlocks.
#include <windows.h>
#include <wct.h>
#include <tlhelp32.h>
#include <stdio.h>
#pragma comment(lib, "advapi32.lib")

int wmain(int argc, wchar_t* argv[]) {
    if (argc < 2) { wprintf(L"Usage: wait_chain_analyzer <pid>\n"); return 1; }
    DWORD pid = _wtoi(argv[1]);

    // Open WCT session
    HWCT hWct = OpenThreadWaitChainSession(0, NULL);
    if (!hWct) { wprintf(L"OpenWCT failed err=%lu\n", GetLastError()); return 1; }

    // Enumerate threads in target process
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
    THREADENTRY32 te = { sizeof(te) };
    int deadlocks = 0;

    if (Thread32First(snap, &te)) {
        do {
            if (te.th32OwnerProcessID != pid) continue;

            WAITCHAIN_NODE_INFO nodes[WCT_MAX_NODE_COUNT];
            DWORD nodeCount = WCT_MAX_NODE_COUNT;
            BOOL isCycle = FALSE;

            if (GetThreadWaitChain(hWct, NULL,
                    WCTP_GETINFO_ALL_FLAGS,
                    te.th32ThreadID, &nodeCount, nodes, &isCycle))
            {
                if (nodeCount > 1 || isCycle) {
                    wprintf(L"\n  TID %lu: %lu nodes%s\n",
                        te.th32ThreadID, nodeCount,
                        isCycle ? L" [DEADLOCK!]" : L"");
                    if (isCycle) deadlocks++;

                    for (DWORD i = 0; i < nodeCount; i++) {
                        auto& n = nodes[i];
                        if (n.ObjectType == WctThreadType) {
                            wprintf(L"    [%lu] Thread PID=%lu TID=%lu status=%d\n",
                                i, n.ThreadObject.ProcessId,
                                n.ThreadObject.ThreadId,
                                n.ObjectStatus);
                        } else {
                            wprintf(L"    [%lu] ObjectType=%d name=%.*s status=%d\n",
                                i, n.ObjectType,
                                n.LockObject.ObjectName[0] ?
                                    (int)wcslen(n.LockObject.ObjectName) : 4,
                                n.LockObject.ObjectName[0] ?
                                    n.LockObject.ObjectName : L"(no name)",
                                n.ObjectStatus);
                        }
                    }
                }
            }
        } while (Thread32Next(snap, &te));
    }

    wprintf(L"\nTotal deadlocks detected: %d\n", deadlocks);
    CloseHandle(snap);
    CloseThreadWaitChainSession(hWct);
    return 0;
}
```

---

## 17. Practical Patterns

### Cancellable Wait

```c
HANDLE objs[2] = { hWork, hStop };
DWORD r = WaitForMultipleObjects(2, objs, FALSE, INFINITE);
if (r == WAIT_OBJECT_0) {
    // work to do
} else if (r == WAIT_OBJECT_0 + 1) {
    // shutdown requested
    return;
}
```

### Timeout Retry

```c
while (WaitForSingleObject(h, 1000) == WAIT_TIMEOUT) {
    if (ShouldGiveUp()) return ERROR_TIMEOUT;
}
```

---

## 18. Detection / EDR Angles

1. **`NtWaitForMultipleObjects` with N=64 repeatedly**: Hitting the maximum is rare in well-designed code; programs near the limit usually have a fan-in problem and may be vulnerable to slowdown via signal flood
2. **Alertable waits on stdin from a non-console process**: Legitimate console apps use `SleepEx(_, TRUE)` for `ReadFileEx` completion; non-console processes doing the same may be using stdin-redirected pipes for C2
3. **`MsgWaitForMultipleObjectsEx` in a service**: Services should not have a UI message pump; presence of `MsgWait*` in service stacks is a strong signal of UI-injection or a misconfigured service that deadlocks when its session-0 message queue receives nothing
4. **Long-standing waits on thread handles**: Thread waiting on another thread's handle indefinitely often indicates orphaned worker threads. Walk the wait chain with WCT to find the originator

---

## 19. Version Differences

| Version | Change |
|---------|--------|
| NT 3.x | `WaitForSingleObject` / `WaitForMultipleObjects` |
| NT 4 | `MsgWaitForMultipleObjects` (UI message support) |
| Win 2000 | `RegisterWaitForSingleObject` (threadpool waits) |
| Vista | `WT_EXECUTEINWAITTHREAD` removed; modern threadpool integration |
| Win 8 | `WaitOnAddress` becomes user-mode wait primitive |
| Win 10 1607 | `WrAlertByThreadId` reason for WaitOnAddress-based waits |
| Win 11 | Reduced kernel transition cost via kernelbase fast-path stubs for short-timeout waits |

---

## 20. Pitfalls

1. **Mixing WAIT_ALL with auto-reset events**: Auto-reset semantics consume the signal on first satisfaction; the kernel may never observe all events signaled simultaneously → blocks forever
2. **Forgetting `bAlertable` for `ReadFileEx`/`WriteFileEx` completions**: The APC is queued but never delivered. Use `WaitForSingleObjectEx(..., TRUE)` or `SleepEx(INFINITE, TRUE)`
3. **Calling `WaitFor*` at `DISPATCH_LEVEL` in kernel code**: Bugcheck. Drivers must wait at `PASSIVE_LEVEL` or `APC_LEVEL`
4. **`WaitForSingleObject(thread, INFINITE)` on the calling thread**: Deadlocks. The kernel does not detect self-waits
5. **Treating `WAIT_TIMEOUT` as an error**: It's the normal expiry case. Don't unwind on it unless the call was supposed to be `INFINITE`
6. **`WaitForMultipleObjects` with NULL handle in array**: Returns `WAIT_FAILED` and `GetLastError() = ERROR_INVALID_HANDLE`. Validate all handles before the call
7. **Holding a lock across a `WaitFor*` call**: Classic deadlock pattern. Release the lock, wait, reacquire — or use a `CONDITION_VARIABLE` which does this atomically

---

## 21. Bonus WinDbg Commands

```
0: kd> !thread <addr>                                    ; shows WaitReason, WaitBlockList, State
0: kd> dt nt!_KTHREAD <addr> State WaitReason WaitBlockList Alertable
0: kd> dt nt!_KWAIT_BLOCK <addr>                          ; inspect wait block: Object, WaitType, Thread
0: kd> !process 0 0                                       ; list all processes
0: kd> !process <eproc> 2                                 ; show all threads + wait reasons
0: kd> .foreach (t {!process <eproc> 2}) { !thread t }    ; walk all threads
0: kd> dx @$cursession.Processes[<pid>].Threads.Where(t => t.KernelObject.State == 5)
                                                          ; LINQ: all Waiting threads (State=5)
0: kd> !handle 0 7 <pid>                                  ; all handles + access masks
0: kd> dt nt!_DISPATCHER_HEADER <addr> Type SignalState WaitListHead
0: kd> !wctx <tid>                                        ; Wait Chain Traversal (WinDbg Preview)
```

---

## 22. Revision Checklist

- [ ] Basic waits: `WaitForSingleObject`, `WaitForMultipleObjects`, return codes matrix (7 values)
- [ ] Timeout: 0=poll, INFINITE=forever, conversion to 100-ns ticks, resolution caveats (15.625ms tick)
- [ ] Alertable variants: `WaitForSingleObjectEx`, `SleepEx`, `MsgWaitForMultipleObjectsEx`, `WAIT_IO_COMPLETION`
- [ ] MsgWait: UI thread pump, message queue not a true dispatcher object, incompatible with WAIT_ALL
- [ ] RegisterWait: threadpool pattern, WT flags, `UnregisterWaitEx` safe teardown
- [ ] 64-handle limit: `KTHREAD.WaitBlock[4]` fast path, WAIT_ALL cost, IOCP alternative
- [ ] Native equivalents: `NtWaitForSingleObject`, `NtWaitForMultipleObjects`
- [ ] Kernel-mode: `KeWaitFor*`, mode, IRQL constraints (PASSIVE/APC only)
- [ ] Ob* call graph: `ObReferenceObjectByHandle` → `KeWaitForSingleObject` → `KiSwapContext`
- [ ] Worked example: full 8-step trace (handle lookup → park → signal/timeout path)
- [ ] KWAIT_REASON: full enum (41 values, Executive through WrIoRing)
- [ ] Code: `wait_modes.cpp` (WAIT_ANY/ALL/TIMEOUT/ABANDONED), `pool_wait.cpp` (RegisterWait)
- [ ] Extra: `alertable_wait_demo.cpp` (APC + cancellable + retry), `wait_chain_analyzer.cpp` (WCT walker)
- [ ] 4 EDR angles, 7 pitfalls, 7 version differences, 10+ WinDbg commands
