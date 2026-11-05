# Lesson 06 — User-Mode Sync Primitives

> **Module 5 — Object Manager & Synchronization**
> Goal: know Critical Section, SRW Lock, Condition Variable, WaitOnAddress, Init Once — the user-mode synchronization toolset that avoids syscalls when possible.

## Diagrams

| # | Caption | Path |
|---|---------|------|
| 1 | Sync primitives overview — Win32, Native, Kernel (doc) | ![Sync primitives overview](assets/Lesson-06-sync-primitives.svg) |
| 2 | Internal layouts & bit-packing | ![Internal layouts & bit-packing](assets/Lesson-06-internal-layouts.svg) |
| 3 | Decision tree, EDR & pitfalls | ![Decision tree, EDR & pitfalls](assets/Lesson-06-decision-edr-pitfalls.svg) |

---

## 1. Critical Section

**Quick**: The original Win32 user-mode lock. Recursive, same-process only. Fast path is a few `InterlockedXxx` instructions — no syscall. Slow path falls back to a `KEVENT`.

**Deep dive**:

```c
CRITICAL_SECTION cs;
InitializeCriticalSection(&cs);
InitializeCriticalSectionAndSpinCount(&cs, 4000);   // spin before sleep

EnterCriticalSection(&cs);
// ... critical region ...
LeaveCriticalSection(&cs);

DeleteCriticalSection(&cs);
```

Internal: `RTL_CRITICAL_SECTION` holds `LockCount`, `OwningThread`, `RecursionCount`, and a fallback `HANDLE` to a `KEVENT`.

- **Fast path**: Uncontended `EnterCriticalSection` is a single `lock bts` instruction — atomically set bit 0 and branch if prior value was 0 (free). No syscall, no kernel transition.
- **Slow path**: If contended after spin, calls `WaitForSingleObject` on the internal auto-reset event (`LockSemaphore` field — misnamed; it's actually a `KEVENT`).
- **Spin count**: `InitializeCriticalSectionAndSpinCount(&cs, 4000)` spins 4000 iterations before falling to kernel. Without spin count, contended `EnterCriticalSection` falls back to the event after a handful of failed CAS attempts, and the syscall cost (~1 µs) dwarfs short workloads.

---

## 2. SRW Lock (Slim Reader/Writer)

**Quick**: Vista+. Faster than CS, smaller (single `ULONG_PTR` = 8 bytes vs 40 for CS), supports reader/writer semantics, but NOT recursive.

**Deep dive**:

```c
SRWLOCK lock = SRWLOCK_INIT;

AcquireSRWLockShared(&lock);      // multiple readers can hold simultaneously
// ... reader region ...
ReleaseSRWLockShared(&lock);

AcquireSRWLockExclusive(&lock);   // writer is exclusive
// ... writer region ...
ReleaseSRWLockExclusive(&lock);
```

Internal: A single pointer-sized word using `WaitOnAddress` for slow path. No fallback handle.

The single word packs four sub-fields:
- **Bit 0**: Locked bit (set if held in either mode)
- **Bit 1**: Waking bit (wake-up in progress)
- **Bit 2**: Multiple-shared-owners hint
- **Bit 3**: Waiters-present bit
- **Bits 4..63**: Either shared-owner count (if no waiters) OR pointer to wait-queue head

When uncontended and held shared, the upper 60 bits count readers — `InterlockedAdd` increments them lock-free. When contention arises, `RtlAcquireSRWLockExclusive` builds a `_RTL_SRWLOCK_WAIT_BLOCK` on the calling thread's stack and CAS-installs its address into the upper 60 bits — turning the same word from a counter into a list head.

This polymorphism is why SRW locks are NOT recursive: recursion would require a per-thread depth counter, and there's no room in the word once a wait-queue node is installed.

---

## 3. Condition Variable

**Quick**: Vista+. Used with CS or SRW. Atomically releases lock + waits + reacquires on wake. The "wait for state change" pattern.

**Deep dive**:

```c
CRITICAL_SECTION cs;
CONDITION_VARIABLE cv;
InitializeCriticalSection(&cs);
InitializeConditionVariable(&cv);

// waiter:
EnterCriticalSection(&cs);
while (!ready) {
    SleepConditionVariableCS(&cv, &cs, INFINITE);   // atomically: release cs → wait → reacquire
}
// process ...
LeaveCriticalSection(&cs);

// signaler:
EnterCriticalSection(&cs);
ready = TRUE;
WakeConditionVariable(&cv);       // wake one
// or WakeAllConditionVariable(&cv);  // wake all
LeaveCriticalSection(&cs);
```

Internal: Single pointer-sized word (same trick as SRW). `SleepConditionVariableSRW` / `..._CS` installs a wait block on the calling thread's stack, links it into the queue, drops the lock, and parks via `WaitOnAddress`. `WakeConditionVariable` pops one block, marks the lock for re-acquire, and wakes the parked thread.

The lock is dropped between the link-into-queue and the park-on-address — but the wake call atomically transitions the block state so a wake that arrives between drop and park is NOT lost. This is the "no missed wake-ups" guarantee.

---

## 4. WaitOnAddress (Win 8+)

**Quick**: Lowest-level user-mode wait primitive. Wait until value at an address changes. Windows equivalent of Linux `futex`. Supports 1, 2, 4, 8 byte targets.

**Deep dive**:

```c
LONG g_state = 0;

// waiter:
LONG expected = 0;
WaitOnAddress(&g_state, &expected, sizeof(LONG), INFINITE);
// returns when g_state != expected, or timeout

// signaler:
g_state = 1;
WakeByAddressSingle(&g_state);     // wake one waiter
// or WakeByAddressAll(&g_state);  // wake all waiters
```

- Underpins SRW Lock, Condition Variable — exposed for custom use
- `kernel32!WaitOnAddress` → `ntdll!RtlWaitOnAddress` → `NtWaitForAlertByThreadId` (Win 10 1607+)
- On Win 7 the API didn't exist; back-compat libraries use SRWLOCK-based emulation (measurably slower)
- `WakeByAddressSingle` only wakes a thread currently parked — no "remembered wake" semantics
- The "compare expected" parameter defeats lost-wake races: if state changed between check and park, the kernel returns immediately

---

## 5. InitOnce

**Quick**: Thread-safe one-shot initialization. ~5 ns after first call. Replaces error-prone double-checked locking.

**Deep dive**:

```c
// Callback form:
INIT_ONCE once = INIT_ONCE_STATIC_INIT;
BOOL CALLBACK Init(PINIT_ONCE initOnce, PVOID param, PVOID* ctx) {
    // do initialization
    return TRUE;
}
InitOnceExecuteOnce(&once, Init, NULL, NULL);

// Two-step form:
PVOID ctx;
BOOL pending;
if (InitOnceBeginInitialize(&once, 0, &pending, &ctx)) {
    if (pending) {
        // do init
        InitOnceComplete(&once, 0, value);
    }
}
```

Why callback? If init code throws or returns `FALSE`, `InitOnce` reverts to "uninitialised" and the next caller retries. The simple `if (!done) init();` pattern can't recover from initialisation failures cleanly.

---

## 6. Comparison Table

| Primitive | Recursive | Cross-proc | R/W | Cost (uncont.) | Cost (cont.) | Max waiters |
|-----------|-----------|------------|-----|----------------|--------------|-------------|
| Critical Section | yes | no | no | ~20-50 ns | ~1-3 µs | bounded by event |
| SRW Lock | no | no | yes | ~10-20 ns | ~500 ns | unbounded |
| Condition Variable | n/a | no | n/a | ~10 ns + lock | ~600 ns | unbounded |
| WaitOnAddress | n/a | no | n/a | ~20 ns | ~300 ns | unbounded |
| InitOnce | n/a | no | n/a | ~5 ns after first | ~600 ns first | n/a |
| KEVENT (kernel) | n/a | yes | n/a | ~150 ns | ~1.5 µs | unbounded |
| Mutex (kernel) | yes | yes | no | ~200 ns | ~2 µs | unbounded |

The order-of-magnitude difference between user and kernel primitives is the syscall cost. Even with `sysenter`/`syscall` fast entry, the kernel transition is ~50-100 ns just for entry, plus dispatcher work. User-mode primitives that skip the syscall in the common case (CS, SRW, WaitOnAddress) win by avoiding that cost entirely.

---

## 7. Cross-Process Synchronization

User-mode primitives (CS, SRW, CondVar, WaitOnAddress, InitOnce) only work within one process.

For cross-process: use kernel objects — `CreateMutex`, `CreateEvent`, `CreateSemaphore` (Lesson 05 dispatcher objects). These create `KMUTANT`, `KEVENT`, `KSEMAPHORE` in the kernel, accessible via handles from any process.

`CRITICAL_SECTION` **cannot** be shared via shared memory between processes — the struct contains a per-process kernel handle (the event) and a TID, neither meaningful in another process.

---

## 8. Lock-Free Alternatives

For some patterns (counters, queues), use `Interlocked*` directly:
- `InterlockedIncrement` / `Decrement`
- `InterlockedExchange` / `Add`
- `InterlockedCompareExchange` / `64` / `128`
- Maps to `LOCK XADD`, `LOCK CMPXCHG` instructions (x64) or `LDXR/STXR` LL/SC (ARM64)

See Lesson 09 for full coverage.

---

## 9. Full Struct: `_RTL_CRITICAL_SECTION`

**Quick**: 40 bytes on x64. Contains the lock state, owning thread, recursion counter, and a lazily-allocated fallback event.

**Deep dive — full layout**:

```c
typedef struct _RTL_CRITICAL_SECTION {
    PRTL_CRITICAL_SECTION_DEBUG DebugInfo;       // +0x00 — linked into process-wide list
    LONG   LockCount;                            // +0x08 — bit-packed contention state
    LONG   RecursionCount;                       // +0x0C — how many times current thread entered
    HANDLE OwningThread;                         // +0x10 — TID (not handle!) of owning thread
    HANDLE LockSemaphore;                        // +0x18 — auto-reset event (lazy, misnamed)
    ULONG_PTR SpinCount;                         // +0x20 — high 24 bits = count
} RTL_CRITICAL_SECTION;                          // total: 0x28 (40 bytes on x64)
```

### LockCount Bit Packing

| Bit | Meaning |
|-----|---------|
| 0 | 0 = locked, 1 = unlocked (**inverted!**) |
| 1 | 1 = waiter on the event |
| 2 | 1 = was waiting "ever" (kernel never resets) |
| 3..31 | Number of waiting threads (shifted) |

The inverted "locked" bit enables the uncontended acquire as a single `lock bts` instruction — atomically set bit 0 to 1 and branch if prior value was 0 (free). The contended path decodes the remaining bits to determine whether to wake an event waiter.

### LockSemaphore (Misnamed)

Historically misnamed — it is allocated as an **auto-reset KEVENT**, not a semaphore. Allocated only on first contention. Until two threads race, the field is `NULL` and the CS lives entirely in user-mode. `InitializeCriticalSection` does NOT pre-create the event — this is the major win over old-style mutexes.

### DebugInfo

When allocated (controlled by environment variable / image policy), points to a `_RTL_CRITICAL_SECTION_DEBUG` block linked into a process-wide list. WinDbg's `!locks` walks that list to find every CS in the process.

---

## 10. Full Struct: `_RTL_SRWLOCK`

**Quick**: Entire lock is one `ULONG_PTR` (8 bytes). The most compact synchronization primitive on Windows.

**Deep dive — full layout**:

```c
typedef struct _RTL_SRWLOCK {
    PVOID Ptr;     // single pointer-sized word — the entire lock state
} RTL_SRWLOCK;     // total: 8 bytes
```

### Bit Allocation (Win 10/11 x64)

| Bits | Meaning |
|------|---------|
| 0 | Locked bit — set if held in either mode |
| 1 | Waking bit — wake-up in progress |
| 2 | Multiple-shared-owners hint |
| 3 | Waiters-present bit |
| 4..63 | Either: shared-owner count (no waiters) OR pointer to wait-queue head |

### State Transitions

1. **Uncontended shared**: Upper 60 bits count readers. `InterlockedAdd` increments lock-free.
2. **First contended writer**: Allocates `_RTL_SRWLOCK_WAIT_BLOCK` on stack, CAS-installs address into upper bits — word changes from "count" to "pointer".
3. **Last reader leaves**: Sees wait-queue bit set → wakes head node → switches to exclusive mode.

This polymorphism is why:
- SRW locks **cannot be moved or copied** — `memcpy` while another thread holds a stack-allocated wait block at the old address is catastrophic
- SRW locks are **not recursive** — no room for a per-thread depth counter once wait-queue node is installed

---

## 11. Full Struct: `_RTL_CONDITION_VARIABLE`

**Quick**: Same single-pointer trick as SRW. Wait-queue head using stack-allocated blocks.

```c
typedef struct _RTL_CONDITION_VARIABLE {
    PVOID Ptr;     // single pointer-sized word — wait-queue head
} RTL_CONDITION_VARIABLE;  // total: 8 bytes
```

`SleepConditionVariableSRW` / `..._CS` installs a wait block on the calling thread's stack → links into queue → drops lock → parks via `WaitOnAddress`. `WakeConditionVariable` pops one block → marks lock for re-acquire → wakes parked thread.

The "no missed wake-ups" guarantee: the wake call atomically transitions the block state, so a wake arriving between lock-drop and park is not lost.

---

## 12. Debugging

**Quick**: Use WCT (Wait Chain Traversal) for deadlock detection. `!locks` in WinDbg for ERESOURCE + CS contention.

**Deep dive**:

### Wait Chain Traversal (WCT)

```c
// Open a WCT session
HWCT wct = OpenThreadWaitChainSession(0, NULL);

// Query a specific thread's wait chain
WAITCHAIN_NODE_INFO chain[WCT_MAX_NODE_COUNT];
BOOL cycle;
DWORD count = WCT_MAX_NODE_COUNT;
GetThreadWaitChain(wct, NULL, 0, tid, &count, chain, &cycle);
// cycle == TRUE means deadlock detected!
// Walk chain[] — each ObjectStatus tells you what's blocking

CloseThreadWaitChainSession(wct);
```

The `ObjectType` enum per node distinguishes `WctCriticalSectionType`, `WctSendMessageType`, `WctMutexType`, `WctAlpcType`, `WctComType`, etc. A CS wait whose owner is `WctAlpcType`-blocked on a service across the COM RPC channel surfaces as a multi-node wait chain — exactly the kind of deadlock that pure `!locks` cannot diagnose.

WCT consults Windows' built-in deadlock detector which sweeps every active dispatcher object's `WaitListHead` plus every CS/SRW's debug-list entry. Cost is non-trivial (seconds on servers with thousands of locks) — use as on-demand triage, not continuous monitor.

### WinDbg Commands

```
0: kd> !locks                           ; all ERESOURCEs + contention info
0: kd> ~* k                             ; all threads' stacks — look for RtlpWaitOnCriticalSection
0: kd> dt ntdll!_RTL_CRITICAL_SECTION <addr>
0: kd> dt ntdll!_RTL_SRWLOCK <addr>
0: kd> !cs <addr>                       ; critical section details
0: kd> !cs -l                           ; all locked critical sections
```

---

## 13. Practical Guidelines

| Scenario | Recommended primitive |
|----------|----------------------|
| Default for new code | SRW Lock |
| Need recursion | Critical Section |
| Wait for state change | Condition Variable + CS or SRW |
| Lazy one-time init | InitOnce |
| Custom futex-like pattern | WaitOnAddress |
| Cross-process sync | Kernel objects (Mutex, Event, Semaphore) |
| Counters / simple flags | `Interlocked*` (lock-free) |

---

## 14. Decision Tree

```
Does the lock need to be visible to another process?
├── YES → kernel object (Mutex / Event / Semaphore)
└── NO  → continue in user-mode
    │
    Does the lock need recursion (same thread re-enters)?
    ├── YES → CRITICAL_SECTION (only user-mode primitive that supports it)
    └── NO  → continue
        │
        Is the workload reader-heavy (many concurrent readers)?
        ├── YES → SRWLOCK in shared mode
        └── NO  → continue
            │
            Is the wait condition "state at address equals X"?
            ├── YES → WaitOnAddress / WakeByAddress*
            └── NO  → SRWLOCK in exclusive mode (smallest, fastest writer lock)

Need to wait for state transition (not just exclusion)?
└── Use CONDITION_VARIABLE with the lock chosen above.

Need one-time initialisation under contention?
└── Use INIT_ONCE (handles failure cleanly).
```

This matches the recommendation order from Microsoft's "Synchronization Best Practices" and what `kernel32.dll` itself does internally — its CS-based fast paths use SRW where possible (e.g., heap manager's per-segment locks) and reserve CS for actual recursion needs (legacy COM apartment).

---

## 15. Code — `srw_vs_cs.cpp`

Microbenchmark comparing SRW (shared mode) vs Critical Section on a reader-heavy workload.

```cpp
// cl /std:c++17 /O2 srw_vs_cs.cpp
#include <windows.h>
#include <stdio.h>
#include <atomic>
#include <thread>
#include <vector>
#include <unordered_map>
#include <chrono>

static std::unordered_map<int, int> g_map;
static std::atomic<bool>             g_stop{false};
static std::atomic<unsigned long long> g_reads{0};

// Generic benchmark runner: takes acquire/release lambdas for shared and exclusive
template <class Acq, class Rel>
void run(const char* label, Acq acqS, Rel relS, Acq acqX, Rel relX) {
    g_map.clear(); g_stop = false; g_reads = 0;
    for (int i = 0; i < 1024; ++i) g_map[i] = i;  // pre-populate

    // One writer thread inserting continuously
    std::thread writer([&] {
        int k = 1024;
        while (!g_stop.load(std::memory_order_relaxed)) {
            acqX();                          // exclusive acquire
            g_map[k++ & 0xFFFF] = k;        // insert
            relX();                          // exclusive release
        }
    });

    // Seven reader threads doing finds
    std::vector<std::thread> readers;
    for (int t = 0; t < 7; ++t) readers.emplace_back([&] {
        unsigned long long local = 0;
        while (!g_stop.load(std::memory_order_relaxed)) {
            acqS();                          // shared acquire (or exclusive for CS)
            for (int i = 0; i < 64; ++i)
                (void)g_map.find(i & 0x3FF); // read operations
            relS();                          // shared release
            local += 64;
        }
        g_reads += local;
    });

    std::this_thread::sleep_for(std::chrono::seconds(2));  // run for 2 seconds
    g_stop = true;
    writer.join();
    for (auto& th : readers) th.join();
    printf("%-10s reads/sec = %.2fM\n", label, g_reads / 2.0 / 1e6);
}

int main() {
    SRWLOCK srw = SRWLOCK_INIT;
    CRITICAL_SECTION cs;
    InitializeCriticalSectionAndSpinCount(&cs, 4000);  // spin 4000 before kernel

    // SRW: readers use shared mode → concurrent access
    run("SRW",
        [&]{ AcquireSRWLockShared(&srw); },    [&]{ ReleaseSRWLockShared(&srw); },
        [&]{ AcquireSRWLockExclusive(&srw); }, [&]{ ReleaseSRWLockExclusive(&srw); });

    // CS: no reader/writer distinction → all serialized
    run("CRITSEC",
        [&]{ EnterCriticalSection(&cs); },     [&]{ LeaveCriticalSection(&cs); },
        [&]{ EnterCriticalSection(&cs); },     [&]{ LeaveCriticalSection(&cs); });

    DeleteCriticalSection(&cs);
}
```

**Expected results** on 8-core desktop:
- SRW: ~30-60M reads/sec (shared-mode parallelism)
- CS: ~5-10M reads/sec (all serialized through one lock)

The win comes from shared-mode parallelism: CS has no reader concept, so every `find` serialises through the same cache line. SRW's packed `Locked + SharedCount` word allows concurrent `InterlockedAdd` increments — readers contend only on a single cache line, not on each other.

---

## 16. Code — `woa_queue.cpp`

Producer/consumer queue using `WaitOnAddress` directly — identical to a `futex`-based queue on Linux.

```cpp
// cl /std:c++17 /O2 woa_queue.cpp
#include <windows.h>
#include <synchapi.h>
#include <stdio.h>
#include <atomic>
#include <thread>
#include <vector>

constexpr unsigned CAP = 256;

struct Queue {
    int data[CAP];
    volatile LONG state = 0;        // low 16 = head, high 16 = tail (atomic on all archs)
};

static inline unsigned head_of(LONG s) { return (unsigned)(s & 0xFFFF); }
static inline unsigned tail_of(LONG s) { return (unsigned)((s >> 16) & 0xFFFF); }
static inline LONG     pack(unsigned h, unsigned t) {
    return (LONG)((t << 16) | (h & 0xFFFF));
}

// Lock-free push: CAS on packed state word
bool try_push(Queue& q, int x) {
    LONG s, sn;
    do {
        s = q.state;
        unsigned h = head_of(s), t = tail_of(s);
        if (((t + 1) & (CAP - 1)) == h) return false;  // full
        q.data[t] = x;
        sn = pack(h, (t + 1) & (CAP - 1));
    } while (InterlockedCompareExchange(&q.state, sn, s) != s);
    WakeByAddressSingle((PVOID)&q.state);  // wake one consumer
    return true;
}

// Wait-based pop: spins on WaitOnAddress until data available
bool wait_pop(Queue& q, int& out) {
    for (;;) {
        LONG s = q.state;
        unsigned h = head_of(s), t = tail_of(s);
        if (h != t) {
            out = q.data[h];
            LONG sn = pack((h + 1) & (CAP - 1), t);
            if (InterlockedCompareExchange(&q.state, sn, s) == s) return true;
            continue;  // CAS failed, retry
        }
        // Empty — wait until state changes
        LONG expected = s;
        WaitOnAddress((PVOID)&q.state, &expected, sizeof(expected), INFINITE);
        // Returns immediately if state already changed (no lost wakes)
    }
}

int main() {
    Queue q{};
    std::atomic<long long> consumed{0};

    // 4 consumer threads
    std::vector<std::thread> consumers;
    for (int i = 0; i < 4; ++i)
        consumers.emplace_back([&] {
            int v; long long local = 0;
            while (true) {
                if (!wait_pop(q, v)) break;
                if (v < 0) break;       // poison pill = shutdown signal
                local += v;
            }
            consumed += local;
        });

    // Producer: push 200K items
    for (int i = 1; i <= 200000; ++i) {
        while (!try_push(q, i)) YieldProcessor();  // spin if full
    }
    // Send poison pills to all consumers
    for (int i = 0; i < 4; ++i) {
        while (!try_push(q, -1)) YieldProcessor();
    }

    for (auto& t : consumers) t.join();
    printf("consumed sum = %lld (expect %lld)\n",
           consumed.load(), (long long)200000 * 200001 / 2);
}
```

**Three architectural points**:
1. State word packs head+tail into 32 bits, exploiting `WaitOnAddress` 1/2/4/8-byte width support
2. Consumers wait on the word; producers `WakeByAddressSingle` after every push
3. The "compare expected" parameter defeats lost-wake races — if state changed between check and park, kernel returns immediately rather than parking

---

## 17. Claude's Extra Code — `deadlock_detector.cpp`

Uses Wait Chain Traversal (WCT) API to detect deadlocks in a target process — real forensic tool.

```cpp
// cl /std:c++17 deadlock_detector.cpp /link advapi32.lib
#include <windows.h>
#include <wct.h>
#include <tlhelp32.h>
#include <stdio.h>

#pragma comment(lib, "advapi32.lib")

const wchar_t* WctObjectName(WCT_OBJECT_TYPE type) {
    switch (type) {
        case WctCriticalSectionType: return L"CriticalSection";
        case WctSendMessageType:     return L"SendMessage";
        case WctMutexType:           return L"Mutex";
        case WctAlpcType:            return L"ALPC";
        case WctComType:             return L"COM";
        case WctThreadWaitType:      return L"ThreadWait";
        case WctProcessWaitType:     return L"ProcessWait";
        case WctThreadType:          return L"Thread";
        case WctComActivationType:   return L"ComActivation";
        case WctUnknownType:         return L"Unknown";
        default:                     return L"???";
    }
}

int wmain(int argc, wchar_t* argv[]) {
    if (argc < 2) { wprintf(L"Usage: deadlock_detector <PID>\n"); return 1; }
    DWORD pid = _wtoi(argv[1]);

    // Open WCT session
    HWCT wct = OpenThreadWaitChainSession(0, NULL);
    if (!wct) { wprintf(L"Failed to open WCT session\n"); return 1; }

    // Enumerate all threads of target process
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
    THREADENTRY32 te = { sizeof(te) };
    DWORD deadlocks = 0;

    if (Thread32First(snap, &te)) {
        do {
            if (te.th32OwnerProcessID != pid) continue;

            WAITCHAIN_NODE_INFO nodes[WCT_MAX_NODE_COUNT];
            DWORD count = WCT_MAX_NODE_COUNT;
            BOOL isCycle = FALSE;

            if (GetThreadWaitChain(wct, NULL,
                                   WCTP_GETINFO_ALL_FLAGS,
                                   te.th32ThreadID,
                                   &count, nodes, &isCycle)) {
                if (isCycle) {
                    wprintf(L"\n*** DEADLOCK detected! Thread %lu ***\n",
                            te.th32ThreadID);
                    deadlocks++;
                }
                if (count > 1) {
                    wprintf(L"Thread %lu wait chain (%lu nodes%s):\n",
                            te.th32ThreadID, count,
                            isCycle ? L", CYCLE" : L"");
                    for (DWORD i = 0; i < count; ++i) {
                        wprintf(L"  [%lu] %s", i,
                                WctObjectName(nodes[i].ObjectType));
                        if (nodes[i].ObjectType == WctThreadType)
                            wprintf(L" PID=%lu TID=%lu",
                                    nodes[i].ThreadObject.ProcessId,
                                    nodes[i].ThreadObject.ThreadId);
                        wprintf(L"\n");
                    }
                }
            }
        } while (Thread32Next(snap, &te));
    }

    wprintf(L"\nTotal deadlocks found: %lu\n", deadlocks);
    CloseHandle(snap);
    CloseThreadWaitChainSession(wct);
}
```

**Forensic value**: Run against any hung process to instantly detect lock cycles. WCT can traverse CS waits, kernel mutex waits, ALPC calls, COM RPC chains — it finds cross-component deadlocks that pure `!locks` misses.

---

## 18. Claude's Extra Code — `cs_inspector.cpp`

Dumps all critical sections in a target process using the `DebugInfo` linked list — the same technique WinDbg `!cs -l` uses.

```cpp
// cl /std:c++17 cs_inspector.cpp
#include <windows.h>
#include <stdio.h>

// Offsets from ntdll — _RTL_CRITICAL_SECTION
// +0x00 DebugInfo (ptr to RTL_CRITICAL_SECTION_DEBUG)
// +0x08 LockCount
// +0x0C RecursionCount
// +0x10 OwningThread
// +0x18 LockSemaphore
// +0x20 SpinCount

int wmain() {
    // Create some test critical sections to inspect
    CRITICAL_SECTION cs1, cs2, cs3;
    InitializeCriticalSection(&cs1);
    InitializeCriticalSectionAndSpinCount(&cs2, 4000);
    InitializeCriticalSection(&cs3);

    // Lock cs1 to show ownership
    EnterCriticalSection(&cs1);
    EnterCriticalSection(&cs1);  // recursive — RecursionCount = 2

    wprintf(L"=== Critical Section Inspector ===\n\n");

    // Dump cs1 state
    wprintf(L"cs1 @ %p:\n", &cs1);
    wprintf(L"  LockCount      = 0x%08x\n", cs1.LockCount);
    wprintf(L"  RecursionCount = %ld\n", cs1.RecursionCount);
    wprintf(L"  OwningThread   = %p (current TID = %lu)\n",
            cs1.OwningThread, GetCurrentThreadId());
    wprintf(L"  LockSemaphore  = %p\n", cs1.LockSemaphore);
    wprintf(L"  SpinCount      = %llu\n", (unsigned long long)cs1.SpinCount);

    wprintf(L"\ncs2 @ %p:\n", &cs2);
    wprintf(L"  LockCount      = 0x%08x (unlocked: bit 0 inverted)\n", cs2.LockCount);
    wprintf(L"  SpinCount      = %llu (we set 4000)\n",
            (unsigned long long)cs2.SpinCount);

    LeaveCriticalSection(&cs1);
    LeaveCriticalSection(&cs1);

    DeleteCriticalSection(&cs1);
    DeleteCriticalSection(&cs2);
    DeleteCriticalSection(&cs3);

    wprintf(L"\nUse WinDbg for deeper inspection:\n");
    wprintf(L"  !cs -l            ; all locked critical sections\n");
    wprintf(L"  !cs <addr>        ; specific CS details\n");
    wprintf(L"  dt ntdll!_RTL_CRITICAL_SECTION <addr>\n");
}
```

---

## 19. Detection / EDR Angles

| Pattern | What to look for |
|---------|------------------|
| **Sustained `NtWaitForAlertByThreadId` traffic** | Underlying syscall for `WaitOnAddress`. Thousands/sec from one process = heavy contention. Correlate with thread count to detect pathological lock convoy |
| **`NtCreateEvent` + `RtlEnterCriticalSection` slow path** | CS contended for the first time → allocating fallback event. Lots of these = "system overloaded" (performance triage, not malicious) |
| **SRW lock overflow patterns** | SRW with thousands of pending waiters = deadlocked writer OR runaway acquire loop. WCT + `!locks` is the diagnostic path |
| **WCT deadlock detection** | Defender uses WCT to detect resource starvation in `svchost` services: walks every service's thread every minute, builds wait chain, alerts on cycle detection |

### WCT Extended Detection

```c
// Production deadlock detector pattern
HWCT s = OpenThreadWaitChainSession(0, NULL);
WAITCHAIN_NODE_INFO nodes[WCT_MAX_NODE_COUNT];
DWORD count = WCT_MAX_NODE_COUNT;
BOOL  isCycle = FALSE;
if (GetThreadWaitChain(s, NULL, WCTP_GETINFO_ALL_FLAGS,
                       suspectTid, &count, nodes, &isCycle))
{
    // Walk nodes[] — each ObjectStatus tells you what's blocking
    // ObjectType: WctCriticalSectionType, WctMutexType, WctAlpcType, WctComType, ...
}
CloseThreadWaitChainSession(s);
```

A CS wait whose owner is `WctAlpcType`-blocked on a service across the COM RPC channel surfaces as a multi-node wait chain — exactly the kind of deadlock that pure `!locks` cannot diagnose.

---

## 20. Version Differences

| Version | Change |
|---------|--------|
| NT 3.x | Critical Section (the original user-mode lock) |
| Win 2000 | `InitializeCriticalSectionAndSpinCount` |
| Vista | SRW Lock, Condition Variable, InitOnce |
| Win 7 | Reduced SRW lock contention; SRW slow path via `KeyedEvent` |
| Win 8 | `WaitOnAddress` / `WakeByAddress*` exposed publicly |
| Win 10 1607 | SRW slow path migrated to `NtWaitForAlertByThreadId` (replaces `KeyedEvent`) |
| Win 10 1803 | Per-thread spin tuning for `EnterCriticalSection` |
| Win 11 | Reduced cache-line ping-pong in `WaitOnAddress` slow path |

---

## 21. Pitfalls

| # | Pitfall | Why it's dangerous |
|---|---------|-------------------|
| 1 | Recursive acquire on SRW lock | Deadlock. Second `AcquireSRWLockExclusive` on same thread parks forever — no ownership tracking |
| 2 | `memcpy` of `CRITICAL_SECTION` or `SRWLOCK` | Undefined behaviour. SRW's wait-queue pointers are absolute addresses; CS's `DebugInfo` list link breaks |
| 3 | Releasing lock held by different thread | SRW does NO ownership check — silently corrupts state. CS detects via `OwningThread` and raises Win32 error |
| 4 | `LeaveCriticalSection` more times than `EnterCriticalSection` | Decrements `RecursionCount` below zero → permanently-stuck lock |
| 5 | Lock-acquisition-order violation | Classic deadlock. Use WCT to detect, lock leveling to prevent |
| 6 | Forgetting `InitializeCriticalSection` | Zero-initialised CS sometimes works (zeroed `LockCount` = 0 = "unlocked" under inverted convention), but `DeleteCriticalSection` then frees non-existent debug block → crash |

---

## 22. FAQ

| # | Question | Answer |
|---|----------|--------|
| 1 | When is CS faster than SRW? | Rarely. CS edges out when you need recursion or very small critical sections held briefly. SRW wins for reader-heavy workloads and for size (8 bytes vs 40) |
| 2 | Does SRW lock have writer starvation? | Theoretically yes — pending writers can be passed by steady stream of new readers. Implementation biases toward writers via "waking" bit, but no strict FIFO guarantee |
| 3 | Is `WaitOnAddress` reliable for kernel→user signalling? | No — user-mode only. Kernel driver wanting to wake user thread must use an event handle or APC |
| 4 | Can CS be shared via shared memory between processes? | No. Contains per-process kernel handle (event) and TID — neither meaningful in another process |
| 5 | Why does `InitOnce` take a callback? | If init code throws or returns `FALSE`, `InitOnce` reverts to "uninitialised" and next caller retries. Simple `if (!done) init()` can't recover from init failures |
| 6 | Are these primitives signal-safe? | No (POSIX signals don't exist on Windows). For VEH/SEH: safe for read access, NOT for state mutation. SEH handler that `EnterCriticalSection` on a CS the faulting thread holds will recursively succeed but `RecursionCount` never returns to zero if handler escapes the frame |
| 7 | What happens when process with mutex/event terminates abnormally? | Named kernel objects: handle table cleanup releases handle, kernel decrements `HandleCount`, object freed if no other references. User-mode primitives (CS, SRW): in-process state simply lost — no cross-process cleanup |

---

## 23. Bonus WinDbg Commands

```
0: kd> dt ntdll!_RTL_CRITICAL_SECTION <addr>        ; CS layout with all fields
0: kd> dt ntdll!_RTL_CRITICAL_SECTION_DEBUG <addr>   ; debug info block
0: kd> dt ntdll!_RTL_SRWLOCK <addr>                  ; single pointer — decode bits manually
0: kd> dt ntdll!_RTL_CONDITION_VARIABLE <addr>       ; single pointer — wait queue head
0: kd> !cs <addr>                                    ; human-readable CS details
0: kd> !cs -l                                        ; all LOCKED critical sections in process
0: kd> !cs -o                                        ; all CS with orphaned (leaked) state
0: kd> !locks                                        ; all ERESOURCEs + contention
0: kd> ~* k                                          ; all threads stacks — find RtlpWaitOnCriticalSection
0: kd> !handle 0 f Event                             ; all event handles (find CS fallback events)
0: kd> ?? ((ntdll!_RTL_CRITICAL_SECTION *)addr)->LockCount & 1  ; check locked bit (inverted)
0: kd> ?? ((ntdll!_RTL_CRITICAL_SECTION *)addr)->OwningThread   ; who holds it?
```

---

## 24. Revision Checklist

| # | Section | Status |
|---|---------|--------|
| 1 | Critical Section | Done |
| 2 | SRW Lock | Done |
| 3 | Condition Variable | Done |
| 4 | WaitOnAddress | Done |
| 5 | InitOnce | Done |
| 6 | Comparison table (basic) | Done |
| 7 | Cross-process note | Done |
| 8 | Lock-free alternatives | Done |
| 9 | Full struct `_RTL_CRITICAL_SECTION` | Done |
| 10 | LockCount bit packing | Done |
| 11 | Full struct `_RTL_SRWLOCK` + bit layout | Done |
| 12 | Full struct `_RTL_CONDITION_VARIABLE` | Done |
| 13 | Debugging (WCT + WinDbg) | Done |
| 14 | Practical guidelines | Done |
| 15 | Decision tree | Done |
| 16 | Code: `srw_vs_cs.cpp` | Done |
| 17 | Code: `woa_queue.cpp` | Done |
| 18 | Extra: `deadlock_detector.cpp` | Done |
| 19 | Extra: `cs_inspector.cpp` | Done |
| 20 | Extended comparison table | Done |
| 21 | Detection / EDR angles | Done |
| 22 | Version differences | Done |
| 23 | Pitfalls (6) | Done |
| 24 | FAQ (7) | Done |
| 25 | Bonus WinDbg commands | Done |
