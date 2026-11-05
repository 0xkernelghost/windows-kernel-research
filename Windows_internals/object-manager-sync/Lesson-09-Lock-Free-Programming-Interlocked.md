# Lesson 09 — Lock-free Programming & Interlocked*

> Module 5 · Object Manager & Synchronization
> Interlocked\* family, MemoryBarrier, \_ReadWriteBarrier, SLIST, x64 TSO vs ARM64 weak model, ABA problem, lock-free patterns.

---

## Diagram Table

| # | Diagram | Link |
|---|---------|------|
| 1 | Interlocked\* family, instruction map, memory barriers | ![Interlocked & barriers](assets/Lesson-09-interlocked-barriers.svg) |
| 2 | x64 TSO vs ARM64, SLIST internals, ABA problem | ![Memory model & SLIST](assets/Lesson-09-memory-model-slist.svg) |
| 3 | Patterns, anti-patterns, EDR angles, pitfalls, version timeline | ![Patterns, EDR & pitfalls](assets/Lesson-09-patterns-edr-pitfalls.svg) |

---

## 1. Atomic Primitives — Interlocked\* Family

### Quick Revision

Windows provides the `Interlocked*` family for lock-free atomic operations: increment, decrement, exchange, compare-and-swap, and bitwise ops. Each maps to a single `lock`-prefixed x86 instruction — hardware-guaranteed atomic.

### Deep Dive

**Core functions**:

```c
LONG InterlockedIncrement(LONG volatile* dst);           // *dst += 1; return new
LONG InterlockedDecrement(LONG volatile*);               // *dst -= 1; return new
LONG InterlockedExchange(LONG volatile*, LONG val);      // *dst = val; return old
LONG InterlockedExchangeAdd(LONG volatile*, LONG val);   // *dst += val; return old

LONG InterlockedCompareExchange(LONG volatile*, LONG exchange, LONG compare);
// if (*dst == compare) { *dst = exchange; } return previous *dst

__int64 InterlockedCompareExchange64(LONGLONG volatile*, LONGLONG, LONGLONG);
PVOID   InterlockedCompareExchangePointer(PVOID volatile*, PVOID, PVOID);

LONG InterlockedAnd(LONG volatile*, LONG mask);   // *dst &= mask; return old
LONG InterlockedOr (LONG volatile*, LONG mask);   // *dst |= mask; return old
LONG InterlockedXor(LONG volatile*, LONG mask);   // *dst ^= mask; return old
LONG InterlockedAdd(LONG volatile*, LONG val);    // *dst += val; return new
```

**Instruction mapping**:

| Interlocked Function | x86/x64 Instruction | Notes |
|---------------------|---------------------|-------|
| InterlockedIncrement/Add | `lock xadd` | Atomic add with exchange |
| InterlockedCompareExchange | `lock cmpxchg` | Compare-and-swap |
| InterlockedCompareExchange128 | `lock cmpxchg16b` | 128-bit double-word CAS |
| InterlockedAnd/Or/Xor | `lock and`/`lock or`/`lock xor` | Bitwise atomic ops |
| InterlockedExchange | `lock xchg` | Unconditional swap |

**Width variants**: `8`, `16`, `64`, `128` suffixes extend the same operation. `InterlockedCompareExchange128` requires the `CMPXCHG16B` instruction and returns success/failure rather than a value.

**Critical insight**: Every `lock`-prefixed instruction on x86/x64 is a **full memory fence** as a side effect. This means `InterlockedExchange` after a store to address A doubles as the missing `mfence` barrier — you rarely need a standalone `MemoryBarrier()` if you're using Interlocked\* anyway.

---

## 2. Memory Barriers

### Quick Revision

Barriers prevent instruction reordering — either by the compiler or by the CPU. Windows provides both hardware fences and compiler-only fences.

### Deep Dive

```c
MemoryBarrier();      // mfence — full hardware fence (prevents CPU reordering)
_ReadWriteBarrier();  // compiler-only (prevents compiler reordering, no CPU instruction)
_ReadBarrier();       // compiler-only read fence
_WriteBarrier();      // compiler-only write fence
YieldProcessor();     // pause hint for spin loops (helps hyperthread sibling)
```

**When do you actually need `MemoryBarrier()` on x64?**

x64 is TSO (Total Store Order) — the **only legal reordering** is **Store-then-Load**: a write to address A followed by a read of unrelated address B can appear, to a remote core, as the read happening first.

This bites in **Peterson-lock style algorithms** where two threads each write their own "I'm interested" flag and then read the other's. The fix: one `mfence` on each thread between the store and the subsequent unrelated load.

But since every `lock`-prefixed instruction is already a full fence, if you use an `InterlockedExchange` to write the flag, the barrier is implicit. The standalone `MemoryBarrier()` is needed only when you do a raw `volatile` write followed by a raw `volatile` read of a different address — which is rare when you're using Interlocked\*.

---

## 3. Memory Model — x64 TSO vs ARM64

### Quick Revision

x64 has a strong memory model (TSO) where most reorderings are impossible. ARM64 has a weak model requiring explicit barriers. Code that works on x64 can fail on ARM64.

### Deep Dive

**Reordering comparison**:

| Reordering | x64 allows? | ARM64 allows? |
|-----------|-------------|---------------|
| Load → Load | No | Yes |
| Store → Store | No | Yes |
| Load → Store | No | Yes |
| Store → Load (different addresses) | **Yes** | Yes |
| Independent atomic vs unrelated load | No | Yes |
| Same-address load reordering | No | No |

**ARM64 barriers**:

| Barrier | Instruction | Purpose |
|---------|------------|---------|
| Full fence | `dmb ish` | Data memory barrier, inner-shareable |
| Load-acquire | `ldar` | Subsequent reads cannot float before |
| Store-release | `stlr` | Prior writes cannot float after |
| Instruction sync | `isb` | Instruction pipeline flush |

The Interlocked\* intrinsics on ARM64 lower to `casa`/`casal`/`casl` instructions with correct semantics. But **raw `volatile` reads on ARM64 are NOT atomic and NOT ordered** — this is the source of the most common "works on x64, fails on Surface Pro X" bug class.

**Performance comparison**:

| Memory Order | x64 Cost | ARM64 Cost |
|-------------|----------|-----------|
| `memory_order_relaxed` | Same as volatile | Same as volatile |
| `memory_order_acquire` | Same as relaxed (free) | `ldar` (~1.5x relaxed) |
| `memory_order_release` | Same as relaxed (free) | `stlr` (~1.5x relaxed) |
| `memory_order_seq_cst` | lock-prefixed (~10x relaxed) | `dmb ish` (~4x relaxed) |

On x64 the cheapest correct code uses relaxed for atomic increments and one explicit `MemoryBarrier()` at the publication point. On ARM64, release/acquire semantics are significantly faster than default seq\_cst.

---

## 4. SLIST — Interlocked Singly-Linked List

### Quick Revision

Lock-free LIFO queue using `lock cmpxchg16b` on a 16-byte head (pointer + sequence number to defeat ABA). Used heavily internally (lookaside lists, work queues).

### Deep Dive

```c
SLIST_HEADER head;
InitializeSListHead(&head);

struct Node { SLIST_ENTRY entry; int data; };
auto* n = (Node*)_aligned_malloc(sizeof(Node), MEMORY_ALLOCATION_ALIGNMENT);
n->data = 42;
InterlockedPushEntrySList(&head, &n->entry);   // lock-free push

SLIST_ENTRY* e = InterlockedPopEntrySList(&head);   // lock-free pop
Node* popped = CONTAINING_RECORD(e, Node, entry);
```

The 16-byte head requires alignment (`MEMORY_ALLOCATION_ALIGNMENT = 16` on x64).

**SLIST family functions**:

| Function | Operation |
|----------|-----------|
| `InitializeSListHead` | Initialise 16-byte aligned head |
| `InterlockedPushEntrySList` | Push one node |
| `InterlockedPushListSListEx` | Push pre-linked chain (one CAS) |
| `InterlockedPopEntrySList` | Pop one node |
| `InterlockedFlushSList` | Atomically detach entire list |
| `QueryDepthSList` | Read depth (snapshot, no sync) |

**SLIST\_HEADER layout** (x64, 16 bytes):

```c
typedef union {
    struct {
        ULONG64 Alignment;   // sequence/depth packed
        ULONG64 Region;      // pointer (low 12 bits = depth, high = ptr)
    };
    struct {
        ULONG64 Depth    : 16;   // approximate depth
        ULONG64 Sequence : 48;   // ABA-defeating counter
        ULONG64 NextEntry : 64;  // pointer to top node
    } HeaderX64;
} SLIST_HEADER;
```

Every push/pop uses `cmpxchg16b` on the entire 16-byte head. The sequence number bumps on every operation; ABA-safe because a CAS only succeeds if both pointer and sequence match. With 48 bits of sequence, wrap-around takes ~280 trillion operations — effectively never.

The depth field is **approximate**. Concurrent producers/consumers update it racily; `QueryDepthSList` returns a snapshot that may be off by ±N. It's a "hint" for diagnostics, not a correctness primitive. The kernel's lookaside lists use depth thresholds (refill/trim) tied to system load.

---

## 5. ABA Problem

### Quick Revision

Classic lock-free pitfall: thread A reads pointer P, gets preempted; other threads pop P, free it, push it back; thread A's CAS succeeds on stale state.

### Deep Dive

**The ABA scenario**:

1. Thread A reads head = P (node at address 0x1000)
2. Thread A gets preempted
3. Thread B pops P (0x1000), frees it
4. Thread C allocates a new node — allocator reuses 0x1000
5. Thread C pushes 0x1000 back onto the list
6. Thread A resumes — `CAS(head, new_head, P)` succeeds because head == 0x1000 again
7. But the list structure has **changed** — corruption

**Solutions**:

| Solution | How | Used by |
|----------|-----|---------|
| Sequence numbers | Pack counter alongside pointer; bump on every op | SLIST (48-bit counter) |
| Hazard pointers | Publish "I'm reading this pointer" — prevents reclamation | Lock-free queues |
| Epoch-based reclamation | Delay freeing until all threads have passed a quiescent point | RCU-like systems |
| Tagged pointers | Use unused pointer bits as version counter | Compact structures |

SLIST's 16-byte head + `cmpxchg16b` is the Windows-native ABA solution. For custom lock-free structures, consider epoch-based reclamation or C++20 `std::atomic<shared_ptr>`.

---

## 6. C++20 std::atomic

### Quick Revision

Portable, compiler-supported atomics. Generates correct memory barriers per `std::memory_order` argument.

### Deep Dive

```cpp
std::atomic<int> counter{0};
counter.fetch_add(1, std::memory_order_relaxed);   // no ordering constraint
counter.fetch_add(1, std::memory_order_seq_cst);   // full fence (default)
counter.store(42, std::memory_order_release);       // release semantics
int val = counter.load(std::memory_order_acquire);  // acquire semantics
```

For most code, prefer `std::atomic` over raw Interlocked\* for readability and portability. The compiler generates the same instructions (`lock xadd`, `lock cmpxchg`) on x64.

On ARM64, `std::atomic` with proper `memory_order` generates the correct `ldar`/`stlr`/`dmb` instructions automatically — no manual barrier insertion needed.

---

## 7. Full Interlocked\* Family Reference

### Atomic-Update Primitives

| Function | Operation | Returns |
|----------|-----------|---------|
| `InterlockedIncrement` | `*p += 1` | New value |
| `InterlockedDecrement` | `*p -= 1` | New value |
| `InterlockedExchange` | `*p = v` | Previous value |
| `InterlockedExchangeAdd` | `*p += v` | Previous value |
| `InterlockedAdd` | `*p += v` | New value |
| `InterlockedAnd` | `*p &= mask` | Previous value |
| `InterlockedOr` | `*p |= mask` | Previous value |
| `InterlockedXor` | `*p ^= mask` | Previous value |
| `InterlockedCompareExchange` | `if *p == c then *p = e` | Previous value |
| `InterlockedBitTestAndSet` | Bit set, returns prior bit | Prior bit value |
| `InterlockedBitTestAndReset` | Bit clear, returns prior bit | Prior bit value |
| `InterlockedBitTestAndComplement` | Bit toggle, returns prior bit | Prior bit value |

Width suffixes: `8`, `16`, `64`, `128` extend the same operation. `InterlockedCompareExchange128` requires `CMPXCHG16B` and returns success/failure.

### Pointer-Typed Variants

| Function | Notes |
|----------|-------|
| `InterlockedExchangePointer` | Type-safe wrapper, no integer/pointer cast hazard |
| `InterlockedCompareExchangePointer` | Same for CAS |
| `InterlockedExchangeAddPointer` | Add `LONG_PTR` to pointer (rare) |

### Memory-Order Variants (Win 8+)

Each Interlocked\* has `*Acquire`, `*Release`, `*NoFence` variants:

```c
LONG InterlockedAddAcquire(LONG volatile* p, LONG v);   // load-acquire barrier
LONG InterlockedAddRelease(LONG volatile* p, LONG v);   // store-release barrier
LONG InterlockedAddNoFence(LONG volatile* p, LONG v);   // unordered (relaxed)
```

On x64, all variants lower to the same `lock xadd` etc. (lock prefix is full fence). On ARM64 these matter significantly:

| Variant | ARM64 Lowering | Performance |
|---------|---------------|-------------|
| Default (seq\_cst) | `casa`/`casal` + `dmb ish` | Slowest |
| `*Acquire` | `ldaxr`/`stlxr` | ~2x faster than default |
| `*Release` | `ldxr`/`stlxr` | ~2x faster than default |
| `*NoFence` | `ldxr`/`stxr` | Fastest, no ordering |

---

## 8. Anti-patterns

1. **Busy-loop without `YieldProcessor`**: Burns CPU, hurts hyperthread sibling. `pause` (x64) / `yield` (ARM64) lets the sibling logical core grab pipeline resources.

2. **Spin too long**: Better to fall back to `WaitOnAddress` / `Sleep` if contention detected. Spinning wastes cycles when the holder is descheduled.

3. **CAS in tight loop without backoff**: Cache-line bouncing kills perf — every failed CAS invalidates the line on all cores.

4. **Mixing `volatile` and atomics**: `volatile` is for memory-mapped I/O, NOT thread synchronisation. Does not guarantee atomicity or ordering on multi-core. Use `std::atomic` or Interlocked\*.

---

## 9. Patterns

### Lock-free Counter

```c
LONG counter = 0;
InterlockedIncrement(&counter);               // atomic increment
LONG snapshot = InterlockedAdd(&counter, 0);  // atomic read (add 0 returns new = current)
```

### Compare-and-Swap Loop (CAS Retry)

```c
LONG cur, neu;
do {
    cur = state;                // read current state
    neu = compute_new(cur);     // derive new state from current
} while (InterlockedCompareExchange(&state, neu, cur) != cur);
// Loop retries if another thread changed state between read and CAS
```

### Spin with Exponential Backoff

```c
for (int i = 0; ; ++i) {
    if (InterlockedCompareExchange(&lock, 1, 0) == 0) break;  // acquired
    if (i < 16) { YieldProcessor(); continue; }    // fast spin: pause hint
    if (i < 32) { SwitchToThread(); continue; }    // yield to same-priority
    Sleep(0);                                       // yield to any thread
    // Beyond 32: consider WaitOnAddress for proper blocking
}
```

### Inspecting in WinDbg / Disassembly

```
0:000> u counter_increment
   lock xadd dword ptr [rip+counter], 1    ; InterlockedIncrement
   ...
```

---

## 10. Code — `spsc_ring.cpp` (from doc)

```cpp
// cl /std:c++17 /O2 spsc_ring.cpp
// Single-producer single-consumer ring buffer using InterlockedCompareExchange64.
// ABA-safe via generation counter packed in upper 32 bits.
#include <windows.h>
#include <stdio.h>
#include <atomic>
#include <thread>
#include <chrono>

constexpr size_t CAP = 1024;          // power of two for fast modulo

struct Ring {
    alignas(64) volatile LONG64 head; // producer index: upper 32=gen, lower 32=pos
    alignas(64) volatile LONG64 tail; // consumer index: same packing
    int                       buf[CAP];
};

// Unpack position and generation from packed 64-bit value
static inline uint32_t pos(LONG64 v) { return (uint32_t)v; }
static inline uint32_t gen(LONG64 v) { return (uint32_t)(v >> 32); }
static inline LONG64   pack(uint32_t g, uint32_t p) { return ((LONG64)g << 32) | p; }

bool push(Ring& r, int x) {
    LONG64 h = r.head;                              // read current head
    uint32_t p = pos(h), g = gen(h);
    LONG64 t = r.tail;
    if ((p + 1) % CAP == pos(t)) return false;      // full — cannot push
    r.buf[p] = x;                                    // write data BEFORE advancing head
    LONG64 hn = pack(g + ((p + 1 == CAP) ? 1 : 0),  // bump gen on wrap
                     (p + 1) % CAP);
    return InterlockedCompareExchange64(&r.head, hn, h) == h;  // CAS: advance head
}

bool pop(Ring& r, int& out) {
    LONG64 t = r.tail;                              // read current tail
    uint32_t p = pos(t), g = gen(t);
    LONG64 h = r.head;
    if (p == pos(h)) return false;                  // empty — nothing to pop
    out = r.buf[p];                                  // read data BEFORE advancing tail
    LONG64 tn = pack(g + ((p + 1 == CAP) ? 1 : 0),  // bump gen on wrap
                     (p + 1) % CAP);
    return InterlockedCompareExchange64(&r.tail, tn, t) == t;  // CAS: advance tail
}

int main() {
    static Ring r{};
    std::thread prod([&] {
        for (int i = 0; i < 1'000'000; ) {
            if (push(r, i)) ++i;           // retry on CAS failure
            else            YieldProcessor();  // pause hint to save power
        }
    });
    long long sum = 0;
    std::thread cons([&] {
        int v;
        for (int i = 0; i < 1'000'000; ) {
            if (pop(r, v)) { sum += v; ++i; }
            else            YieldProcessor();
        }
    });
    auto t0 = std::chrono::high_resolution_clock::now();
    prod.join(); cons.join();
    auto dt = std::chrono::duration<double>(
        std::chrono::high_resolution_clock::now() - t0).count();
    printf("sum=%lld in %.3fs  rate=%.2fMops/s\n",
           sum, dt, 1.0 / dt);
}
```

**Key design decisions**:

1. **`alignas(64)` on head and tail**: Separate 64-byte cache lines. Without this, producer's CAS on head invalidates consumer's read of tail (false sharing) — throughput halves.

2. **Generation counter in upper 32 bits**: Makes ABA impossible. Positions repeat thousands of times in 1M items through 1K buffer; without generation, stale CAS values succeed and corrupt state.

3. **`YieldProcessor()`**: `pause` on x64, `yield` on ARM64. Hints CPU this is a spin loop; lets hyperthread sibling grab pipeline resources. Removing it doesn't break correctness but typically halves throughput.

---

## 11. Code — `sharded_counter.cpp` (from doc)

```cpp
// cl /std:c++17 /O2 sharded_counter.cpp
// Wait-free sharded counter: each thread owns one shard,
// eliminating cross-thread cache-line contention.
#include <windows.h>
#include <stdio.h>
#include <atomic>
#include <thread>
#include <vector>
#include <chrono>

constexpr int SHARDS = 64;

struct alignas(64) Shard {   // one shard per cache line
    volatile LONG64 v;
    char pad[64 - sizeof(LONG64)];  // pad to fill cache line
};

struct ShardedCounter {
    Shard shard[SHARDS];

    void inc(int thread_idx) {
        // Each thread writes ONLY to its own shard — zero contention.
        // InterlockedIncrement64 for cross-thread safety (worker handoff).
        InterlockedIncrement64(&shard[thread_idx % SHARDS].v);
    }

    LONG64 read() const {
        LONG64 total = 0;
        for (int i = 0; i < SHARDS; ++i) {
            // 64-bit aligned reads are atomic on x64 (hardware guarantee).
            // On ARM64: need InterlockedExchangeAddNoFence64(&shard[i].v, 0).
            total += shard[i].v;
        }
        return total;   // snapshot — may be slightly stale
    }
};

int main() {
    static ShardedCounter c{};
    constexpr int THREADS = 32;
    constexpr int OPS_PER_THREAD = 1'000'000;

    std::atomic<bool> go{false};
    std::vector<std::thread> writers;
    for (int t = 0; t < THREADS; ++t) {
        writers.emplace_back([&, t] {
            while (!go.load()) YieldProcessor();  // spin until start signal
            for (int i = 0; i < OPS_PER_THREAD; ++i) c.inc(t);
        });
    }

    auto t0 = std::chrono::high_resolution_clock::now();
    go = true;   // release all writers
    for (auto& t : writers) t.join();
    auto dt = std::chrono::duration<double>(
        std::chrono::high_resolution_clock::now() - t0).count();

    LONG64 final_val = c.read();
    printf("expected=%lld got=%lld in %.3fs rate=%.2fMops/s\n",
           (long long)THREADS * OPS_PER_THREAD, final_val, dt,
           (double)final_val / dt / 1e6);
}
```

**Key insights**:

1. **~50x faster** than single `InterlockedIncrement64(&total)` at 32 threads on 8-core server. Cost: `read()` is O(SHARDS).

2. **64-bit aligned reads on x64 are atomic** by hardware. ARM64 requires explicit `__iso_volatile_load64` or `std::atomic_ref` with `load()`. Cross-platform portable code should use `std::atomic<LONG64>` with `.load(memory_order_relaxed)`.

3. Without `alignas(64)`, multiple shards land on the same cache line — every writer's `lock inc` invalidates every other writer's line, turning wait-free design into serialised cache-coherency storm.

---

## 12. Code — `slist_pool.cpp` (from doc)

```cpp
// cl /std:c++17 /O2 slist_pool.cpp
// ABA-safe free-list of fixed-size buffers using SLIST.
// 8 worker threads push/pop concurrently — lock-free, ABA-safe via 48-bit sequence.
#include <windows.h>
#include <stdio.h>
#include <thread>
#include <atomic>
#include <vector>

struct alignas(MEMORY_ALLOCATION_ALIGNMENT) Buffer {
    SLIST_ENTRY entry;          // must be first for trivial CONTAINING_RECORD
    char        data[1024];     // payload
};

static SLIST_HEADER g_free;                        // global free-list head
static std::atomic<long long> g_pops{0}, g_pushes{0};

static void worker(int n) {
    std::vector<Buffer*> local;
    local.reserve(64);
    for (int i = 0; i < n; ++i) {
        Buffer* b;
        // Try to grab from free list; allocate if empty
        if (auto* e = InterlockedPopEntrySList(&g_free)) {
            b = CONTAINING_RECORD(e, Buffer, entry);  // safe: entry is first field
            ++g_pops;
        } else {
            b = (Buffer*)_aligned_malloc(sizeof(Buffer),
                                          MEMORY_ALLOCATION_ALIGNMENT);
        }
        memset(b->data, i & 0xFF, sizeof(b->data));  // use buffer
        local.push_back(b);

        // Periodically return buffers to pool (batch push)
        if (local.size() >= 32) {
            for (auto* p : local) {
                InterlockedPushEntrySList(&g_free, &p->entry);
                ++g_pushes;
            }
            local.clear();
        }
    }
    // Return remainder
    for (auto* p : local) {
        InterlockedPushEntrySList(&g_free, &p->entry);
        ++g_pushes;
    }
}

int main() {
    InitializeSListHead(&g_free);   // MUST init before use (zeroes 16-byte head)
    std::vector<std::thread> ts;
    for (int i = 0; i < 8; ++i) ts.emplace_back(worker, 100000);
    for (auto& t : ts) t.join();
    printf("pops=%lld pushes=%lld depth=%u\n",
           g_pops.load(), g_pushes.load(),
           (unsigned)QueryDepthSList(&g_free));   // approximate depth
}
```

`SLIST_ENTRY` as first field makes `CONTAINING_RECORD` trivial. `_aligned_malloc` with `MEMORY_ALLOCATION_ALIGNMENT` ensures 16-byte alignment required by `cmpxchg16b`. `QueryDepthSList` depth is approximate — concurrent ops make it fluctuate.

---

## 13. Extra Code — `lockfree_stack.cpp` (Claude)

```cpp
// cl /std:c++17 /O2 lockfree_stack.cpp
// Demonstrates CAS-retry pattern for a custom lock-free stack,
// shows the ABA problem, and how SLIST avoids it.
#include <windows.h>
#include <stdio.h>
#include <thread>
#include <atomic>

// NAIVE lock-free stack (ABA-vulnerable!)
struct NaiveNode {
    NaiveNode* next;
    int data;
};

struct NaiveStack {
    std::atomic<NaiveNode*> top{nullptr};

    void push(NaiveNode* n) {
        NaiveNode* old_top;
        do {
            old_top = top.load(std::memory_order_relaxed);
            n->next = old_top;
        } while (!top.compare_exchange_weak(n->next, n,
                     std::memory_order_release,
                     std::memory_order_relaxed));
    }

    NaiveNode* pop() {
        NaiveNode* old_top;
        do {
            old_top = top.load(std::memory_order_acquire);
            if (!old_top) return nullptr;
        } while (!top.compare_exchange_weak(old_top, old_top->next,
                     std::memory_order_release,
                     std::memory_order_relaxed));
        // WARNING: ABA-vulnerable! If old_top was freed and reallocated
        // between load and CAS, old_top->next is garbage.
        return old_top;
    }
};

// SAFE version using Windows SLIST (ABA-proof)
struct SafeNode {
    SLIST_ENTRY entry;
    int data;
};

int wmain() {
    // --- Demo 1: CAS retry pattern ---
    wprintf(L"=== CAS Retry Demo ===\n");
    volatile LONG state = 100;
    LONG cur, neu;
    do {
        cur = state;
        neu = cur * 2 + 1;  // arbitrary transform
    } while (InterlockedCompareExchange((LONG*)&state, neu, cur) != cur);
    wprintf(L"  state: 100 → %ld (expected 201)\n", state);

    // --- Demo 2: Spin with backoff ---
    wprintf(L"\n=== Spin with Backoff ===\n");
    volatile LONG spinlock = 0;
    for (int i = 0; ; ++i) {
        if (InterlockedCompareExchange((LONG*)&spinlock, 1, 0) == 0) {
            wprintf(L"  Acquired spinlock after %d iterations\n", i);
            break;
        }
        if (i < 16) YieldProcessor();
        else if (i < 32) SwitchToThread();
        else Sleep(0);
    }
    InterlockedExchange((LONG*)&spinlock, 0);  // release

    // --- Demo 3: SLIST safe pool ---
    wprintf(L"\n=== SLIST Pool Demo ===\n");
    SLIST_HEADER pool;
    InitializeSListHead(&pool);

    for (int i = 0; i < 5; i++) {
        auto* n = (SafeNode*)_aligned_malloc(sizeof(SafeNode),
                                              MEMORY_ALLOCATION_ALIGNMENT);
        n->data = i * 10;
        InterlockedPushEntrySList(&pool, &n->entry);
    }
    wprintf(L"  Pushed 5 nodes, depth=%u\n", (unsigned)QueryDepthSList(&pool));

    // Pop all
    while (auto* e = InterlockedPopEntrySList(&pool)) {
        auto* n = CONTAINING_RECORD(e, SafeNode, entry);
        wprintf(L"  Popped: data=%d\n", n->data);
        _aligned_free(n);
    }
    wprintf(L"  After flush: depth=%u\n", (unsigned)QueryDepthSList(&pool));
}
```

---

## 14. Extra Code — `memory_order_demo.cpp` (Claude)

```cpp
// cl /std:c++17 /O2 memory_order_demo.cpp
// Shows how memory ordering affects correctness.
// On x64 all orderings are "free" (lock prefix = full fence).
// On ARM64 only relaxed is free; acquire/release/seq_cst add barriers.
#include <windows.h>
#include <stdio.h>
#include <atomic>
#include <thread>

std::atomic<int> data{0};
std::atomic<bool> ready{false};

// --- Demo 1: Release-Acquire pattern (correct) ---
void producer_ra() {
    data.store(42, std::memory_order_release);    // all prior writes visible
    ready.store(true, std::memory_order_release); // publish "ready" flag
}

void consumer_ra() {
    while (!ready.load(std::memory_order_acquire)) // acquire: sees all prior writes
        YieldProcessor();
    int val = data.load(std::memory_order_acquire);
    printf("  Release-Acquire: data=%d (expect 42)\n", val);
}

// --- Demo 2: Interlocked* as barrier ---
volatile LONG flag_a = 0;
volatile LONG flag_b = 0;
volatile LONG observed_a = 0, observed_b = 0;

void thread_a_interlocked() {
    // InterlockedExchange acts as full fence on x64
    InterlockedExchange(&flag_a, 1);  // store + full fence
    observed_b = flag_b;               // load after fence — ordered
}

void thread_b_interlocked() {
    InterlockedExchange(&flag_b, 1);
    observed_a = flag_a;
}

// --- Demo 3: Compare Interlocked* vs std::atomic perf ---
void perf_comparison() {
    constexpr int N = 10'000'000;

    volatile LONG interlocked_counter = 0;
    auto t0 = std::chrono::high_resolution_clock::now();
    for (int i = 0; i < N; i++) InterlockedIncrement(&interlocked_counter);
    auto t1 = std::chrono::high_resolution_clock::now();

    std::atomic<int> atomic_counter{0};
    auto t2 = std::chrono::high_resolution_clock::now();
    for (int i = 0; i < N; i++) atomic_counter.fetch_add(1, std::memory_order_seq_cst);
    auto t3 = std::chrono::high_resolution_clock::now();

    auto dt1 = std::chrono::duration<double>(t1 - t0).count();
    auto dt2 = std::chrono::duration<double>(t3 - t2).count();
    printf("  Interlocked: %.3fs  std::atomic: %.3fs  (same on x64)\n", dt1, dt2);
}

int main() {
    printf("=== Release-Acquire ===\n");
    std::thread p(producer_ra), c(consumer_ra);
    p.join(); c.join();

    printf("\n=== Interlocked as Barrier ===\n");
    std::thread a(thread_a_interlocked), b(thread_b_interlocked);
    a.join(); b.join();
    printf("  observed_a=%ld observed_b=%ld (at least one must be 1)\n",
           observed_a, observed_b);

    printf("\n=== Performance ===\n");
    perf_comparison();
}
```

---

## 15. Detection / EDR Angles

1. **`InterlockedCompareExchange128` from non-system processes**: Rare in legitimate code; common in concurrent C++ libraries. Presence in a process not known to use such libraries can indicate a custom lock-free design — worth noting in process profiling.

2. **Tight CAS-retry loops without `YieldProcessor`**: Visible in profiler traces as high CPU on a single function. Sign of poor lock-free design that thrashes the cache coherency protocol.

3. **SLIST head pointer with valid kernel address**: In kernel-mode exploits, an SLIST head is corrupted to point at a kernel structure, allowing arbitrary read via subsequent pops. Detection: validate SLIST pointers against user/kernel address ranges.

---

## 16. Pitfalls

1. **Mixing `volatile` and `std::atomic`**: `volatile` is for memory-mapped I/O; does not guarantee atomicity or ordering for thread sync on multi-core. Use `std::atomic` or Interlocked\*.

2. **CAS without backoff under heavy contention**: Producers/consumers stuck in CAS retry burn CPU and starve other threads. Add exponential backoff (`Sleep(0)` after N retries, `Sleep(1)` after more).

3. **Non-aligned 64-bit operations**: `InterlockedIncrement64` on misaligned `LONG64` → undefined behaviour on x86 (split lock penalty on x64; segfault on ARM64).

4. **SLIST entries not aligned to `MEMORY_ALLOCATION_ALIGNMENT`**: Bug-checks kernel in driver use; in user-mode triggers "list became corrupt" silent failure. Always use `_aligned_malloc(size, MEMORY_ALLOCATION_ALIGNMENT)`.

5. **Spinning forever on Interlocked\* flag set under kernel lock**: If the producer is descheduled while you spin, you spin for the entire scheduler quantum. Pair with `WaitOnAddress` for proper blocking.

6. **ABA via custom lock-free structures**: Handcrafted lock-free queues without sequence numbers can suffer ABA — pointer reuse causes CAS to succeed against stale state. Use SLIST or epoch-based reclamation.

7. **Reading kernel state pointers from hijacked SLIST**: Known kernel-exploit technique. Never expose raw SLIST heads to less-privileged contexts.

---

## 17. Version Differences

| Version | Change |
|---------|--------|
| Win 2000 | Original Interlocked\* set (8/16/32-bit) |
| XP / 2003 | 64-bit variants on x64 |
| Vista | `Interlocked*Acquire` / `*Release` / `*NoFence` ordered variants |
| Win 7 | `_InterlockedCompareExchange128` intrinsic |
| Win 8 | `WaitOnAddress` / `WakeByAddress*` for futex-style waits |
| Win 10 1607 | ARM64 support; `casa`/`casal`/`casl` lowerings |
| Win 11 | Improved per-CPU SLIST hot-spot mitigation |

---

## 18. WinDbg Commands

```
0:000> u <function>                           ; disassemble — look for lock xadd, lock cmpxchg
0:000> u counter_increment                    ; verify lock prefix on atomic op
0:000> dt nt!_SLIST_HEADER <addr>             ; inspect SLIST head (Depth, Sequence, NextEntry)
0:000> !slist <addr>                          ; walk SLIST and display nodes
0:000> dq <addr> L2                           ; dump 16-byte SLIST_HEADER as two QWORDs
0: kd> dt nt!_GENERAL_LOOKASIDE_POOL          ; kernel lookaside list (uses SLIST internally)
0:000> !analyze -v                            ; if bugcheck from misaligned SLIST access
0:000> .writemem slist_dump.bin <addr> L<size> ; dump SLIST for offline analysis
```

---

## 19. Revision Checklist

- [ ] Interlocked\* family: Increment, Decrement, Exchange, ExchangeAdd, CompareExchange, And/Or/Xor, Add, BitTest\*
- [ ] Instruction mapping: `lock xadd`, `lock cmpxchg`, `lock cmpxchg16b`
- [ ] Memory barriers: `MemoryBarrier()` (mfence), `_ReadWriteBarrier()` (compiler-only), `YieldProcessor()` (pause)
- [ ] x64 TSO: only Store→Load reordering allowed; lock prefix = full fence
- [ ] ARM64 weak model: all reorderings possible; needs `dmb ish`, `ldar`/`stlr`
- [ ] Performance: relaxed free on both; acquire/release free on x64, ~1.5x on ARM64; seq\_cst ~10x on x64, ~4x on ARM64
- [ ] SLIST: 16-byte head, `cmpxchg16b`, 48-bit sequence, `MEMORY_ALLOCATION_ALIGNMENT`
- [ ] ABA problem: sequence numbers, hazard pointers, epoch-based reclamation
- [ ] C++20 `std::atomic`: portable, generates correct barriers per `memory_order`
- [ ] Full reference: atomic-update, pointer-typed, memory-order variants (*Acquire/*Release/*NoFence)
- [ ] Patterns: lock-free counter, CAS retry loop, spin with backoff
- [ ] Anti-patterns: no YieldProcessor, spinning too long, CAS without backoff, volatile != atomic
- [ ] Code: `spsc_ring.cpp` (SPSC ring, gen counter, false sharing), `sharded_counter.cpp` (wait-free sharded), `slist_pool.cpp` (SLIST free-list)
- [ ] Extra: `lockfree_stack.cpp` (CAS pattern + SLIST safe), `memory_order_demo.cpp` (release-acquire + perf)
- [ ] 3 EDR angles, 7 pitfalls, 7 version differences, 8+ WinDbg commands
