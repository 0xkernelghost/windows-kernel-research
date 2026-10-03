# 📦 07 — Object Manager & Synchronization

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | `OBJECT_HEADER` · optional headers · handle tables · namespace · dispatcher objects · locks · `Interlocked*` · ALPC |
| 🔗 Prev | [06 — Kernel Pool](06-kernel-pool.md) · **Next:** [08 — I/O & File System](08-io-filesystem.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 7.1 | [Overview — The Object Model](#71-overview--the-object-model) |
| 7.2 | [`_OBJECT_HEADER` and the Optional Headers](#72-_object_header-and-the-optional-headers) |
| 7.3 | [Handle Tables](#73-handle-tables) |
| 7.4 | [Namespace, Sessions & Symbolic Links](#74-namespace-sessions--symbolic-links) |
| 7.5 | [Dispatcher Objects](#75-dispatcher-objects) |
| 7.6 | [User-Mode Sync Primitives](#76-user-mode-sync-primitives) |
| 7.7 | [Wait Functions](#77-wait-functions) |
| 7.8 | [Kernel-Side Locks — Choose by IRQL](#78-kernel-side-locks--choose-by-irql) |
| 7.9 | [Lock-free Programming & `Interlocked*`](#79-lock-free-programming--interlocked) |
| 7.10 | [ALPC Overview](#710-alpc-overview) |

---

## 7.1 Overview — The Object Model

Everything with a kernel presence — processes, threads, tokens, files, keys, events, mutants, sections, ALPC ports — is an **object** managed by the Object Manager (OB). Names, quotas, security, refcounts, and lifetimes all route through it.

- Every object has a **type** (`_OBJECT_TYPE`): name, allocator callbacks, `Parse`/`Close`/`Delete` procedures, generic access mapping.
- Objects may be **named** (in a directory namespace, §7.4) or anonymous (like `EPROCESS`).
- The full creation pipeline — where security, naming, and lifetime all get decided:

```mermaid
flowchart TB
    CALL["ObCreateObject(type, size, OBJECT_ATTRIBUTES)"]:::a
    HDR["OBJECT_HEADER allocated<br/>+ optional headers per InfoMask (§7.2)"]:::b
    INIT["Type-specific initialization<br/>(EPROCESS fields · KEVENT body · ...)"]:::c
    INS{"Named?"}:::d
    INS2["ObInsertObject:<br/>directory insert (§7.4) · SeAccessCheck on the namespace (see 10 — Security)<br/>· first handle returned"]:::e
    ANON["Anonymous path:<br/>returned by pointer — no name in any directory<br/>(EPROCESS is anonymous: found by walking, not by name)"]:::f
    RET["🎯 Object alive:<br/>PointerCount + handles manage lifetime (§7.3)"]:::g

    CALL --> HDR --> INIT --> INS
    INS -- "yes" --> INS2 --> RET
    INS -- "no" --> ANON --> RET

    classDef a fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef b fill:#7d3c98,stroke:#d7bde2,color:#ffffff
    classDef c fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef d fill:#b7950b,stroke:#f7dc6f,color:#ffffff
    classDef e fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef f fill:#2471a3,stroke:#aed6f1,color:#ffffff
    classDef g fill:#935116,stroke:#f5b041,color:#ffffff
```

- Every `Nt*` open/create funnels through **`OBJECT_ATTRIBUTES`** — the little struct that carries more security than its size suggests:

```c
OBJECT_ATTRIBUTES oa;
InitializeObjectAttributes(&oa,
    &name,                       // UNICODE_STRING path (absolute or RootDirectory-relative)
    OBJ_CASE_INSENSITIVE | OBJ_KERNEL_HANDLE,
                                 // OBJ_KERNEL_HANDLE → handle valid in ANY process context;
                                 //   forgetting it = a handle that breaks when your IRP
                                 //   completes in someone else's address space (classic bug)
    NULL, NULL);
```

> 💡 **Researcher's lens:** `OBJ_KERNEL_HANDLE` is one of those one-flag differences between a driver that works and a driver that corrupts a random process's handle table on asynchronous completion. Grep every third-party driver for it — or its absence.

## 7.2 `_OBJECT_HEADER` and the Optional Headers

Every object starts with an `OBJECT_HEADER` (x64: `0x30` bytes); the "object pointer" you handle points to the **body** *after* it:

```mermaid
flowchart LR
    subgraph OBJMEM ["Kernel pool memory"]
        direction LR
        OH["📋 _OBJECT_HEADER (0x30 bytes)<br/>· PointerCount (references)<br/>· HandleCount<br/>· TypeIndex → _OBJECT_TYPE<br/>· InfoMask (which optional headers exist)<br/>· Flags"]:::oh
        BODY["🧱 Object BODY<br/>_EPROCESS · _TOKEN · _KEVENT ..."]:::body
    end
    OH --- BODY
    TP["Process / Token / Event<br/>_OBJECT_TYPE objects<br/>(listed in ObTypeIndexTable)"]:::type
    OH -- "TypeIndex" --> TP

    classDef oh   fill:#7d3c98,stroke:#d7bde2,color:#ffffff
    classDef body fill:#21618c,stroke:#aed6f1,color:#ffffff
    classDef type fill:#117864,stroke:#a3e4d7,color:#ffffff
```

- **`PointerCount`** = kernel+user references; **`HandleCount`** = open handles. An object dies when both reach zero (and no outstanding fast refs).
- In **Windows 10+**, `TypeIndex` is **obfuscated**: the stored byte is XOR-encoded with a global cookie combined with the header's address — the plaintext type index no longer sits in memory.
- **`InfoMask`** is a bitmask advertising which **optional headers** sit before the mandatory header (at negative offsets) — creator info, name info (if named), handle info, quota info, process info (creator process), and handle-trace info (leak tracing). The `ObjectCreateInfo` and `SecurityDescriptor` slots are fixed fields of the mandatory header on x64, not InfoMask-gated. The OB reaches optional headers by walking the header chain — knowing this layout is how researchers find an object's name from just the body address.

## 7.3 Handle Tables

A `HANDLE` is **not** a pointer. It is an index into the process's `_HANDLE_TABLE` (`EPROCESS.ObjectTable`), a multi-level (up to three levels on x64) table of 16-byte entries:

```mermaid
flowchart TB
    H["🔖 HANDLE 0x1234<br/>(always a multiple of 4)"]:::h
    HT["_HANDLE_TABLE (EPROCESS.ObjectTable)<br/>multi-level: entry page → mid → top"]:::ht
    subgraph ENTRY ["_HANDLE_TABLE_ENTRY (16 bytes, x64)"]
        OP["object pointer + state bits<br/>(low bits = lock/attr flags)"]:::e
        GA["GrantedAccess mask<br/>(bits like PROCESS_VM_WRITE)"]:::e
    end
    OBJ["🎯 Object body via header"]:::o

    H -- "index = handle value / 4 (low bits are tags)" --> HT --> ENTRY -- "deref" --> OBJ

    classDef h  fill:#b7950b,stroke:#f7dc6f,color:#ffffff
    classDef ht fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef e  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef o  fill:#21618c,stroke:#aed6f1,color:#ffffff
```

- `handle >> 2` is the entry index (low 2 bits are internal tag bits); handle values are always multiples of 4.
- The entry packs **both** the object pointer (with low bits as state/lock flags) and the **granted access** — the mask checked on each use, and the thing `ObRegisterCallbacks` lets defenders strip.
- `CloseHandle` → handle-table entry teardown → decrement `HandleCount`; when it hits zero, the type's `Close`/`Delete` procedures run.

**Reference counting — the lifetime contract:**

```c
// The entire lifetime protocol of a kernel object, in three moves:

PKEVENT ev;                                    // 1. ACQUIRE: increments PointerCount
ObReferenceObjectByPointer(eventBody, 0, NULL, KernelMode);   // returns NTSTATUS
ev = (PKEVENT)eventBody;                       // usable while the reference is held

// ... use the object — it cannot die while you hold a reference ...

ObDereferenceObject(ev);                       // 2. RELEASE: decrements
// 3. When PointerCount==0 AND HandleCount==0 → type's Delete routine runs, memory freed
```

| User mode | Kernel reality |
|-----------|----------------|
| `CreateEventW` / `OpenProcess` | `ObCreateObject` (+ `ObInsertObject` if named) / `ObOpenObjectByPointer` |
| returned `HANDLE` | entry in the caller's `_HANDLE_TABLE` |
| `CloseHandle` | handle-table entry teardown |
| `DuplicateHandle` | copies the entry with (possibly reduced) access mask |

> 🔥 **Researcher's lens:** two exploitation-relevant truths live here. (1) **UAF = refcount mismanagement** — a driver dereferences once too often, or uses an object after releasing it. (2) **Handle rights are the privilege currency** — a handle with `PROCESS_VM_WRITE | PROCESS_CREATE_THREAD` *is* code-execution capability; access-mask stripping callbacks are the modern defensive answer (see [13 — Instrumentation](13-instrumentation.md)).

## 7.4 Namespace, Sessions & Symbolic Links

All named objects live in one hierarchical namespace rooted at `\` — and *which* root you see depends on your session:

```mermaid
flowchart TB
    ROOT["\\ — root directory"]:::root
    DEV["📁 \\Device<br/>device objects: HarddiskVolume3 · Tcp · KsecDD"]:::d
    Q["📁 \\?? (per-logon-session DOS devices map)<br/>symlinks: C: → \\Device\\HarddiskVolume3"]:::q
    BNO["📁 \\BaseNamedObjects<br/>named events/mutexes/sections"]:::b
    SES["📁 \\Sessions<br/>per-session object trees"]:::s
    RPCP["📁 \\RPC Control<br/>ALPC ports backing local RPC endpoints"]:::r
    TYPES["📁 \\ObjectTypes<br/>all _OBJECT_TYPE objects"]:::t
    KO["📁 \\KernelObjects<br/>system-signaled events"]:::k

    ROOT --> DEV
    ROOT --> Q
    ROOT --> BNO
    ROOT --> SES
    ROOT --> RPCP
    ROOT --> TYPES
    ROOT --> KO

    classDef root fill:#154360,stroke:#aed6f1,color:#ffffff
    classDef d  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef q  fill:#2471a3,stroke:#aed6f1,color:#ffffff
    classDef b  fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef s  fill:#6c3483,stroke:#d7bde2,color:#ffffff
    classDef r  fill:#935116,stroke:#f5b041,color:#ffffff
    classDef t  fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef k  fill:#0e6252,stroke:#76d7c4,color:#ffffff
```

- **Directories** (`_OBJECT_DIRECTORY`) hold objects by name; lookups hash the name and walk the bucket.
- **Symbolic links** are objects too: the `C:` drive letter you use is a symlink in `\??\` pointing at a `\Device\HarddiskVolumeN` device. `DosDevices`/`\GLOBAL??` hold the system-wide map.
- **Sessions:** `Local\`/`Global\` prefixes map into `\Sessions\<n>\BaseNamedObjects` vs `\BaseNamedObjects`; session isolation is namespace isolation.
- Names are resolved by the type's **`Parse` procedure** — that is how `\Device\HarddiskVolume3\Windows\System32\ntdll.dll` crosses from object space into file-system space.

## 7.5 Dispatcher Objects

Objects that can be *waited on* share one prefix — the `_DISPATCHER_HEADER` (Type, SignalState, WaitListHead). Signaling semantics differ per type:

| Object | Signaled when | Wait consumes it? |
|--------|---------------|:---:|
| Event (notification) | `KeSetEvent` | No — stays signaled until reset |
| Event (synchronization) | `KeSetEvent` | Yes — one waiter released, then auto-cleared |
| **Mutant** (kernel name for mutex) | Not owned | Yes — `Abandoned` flag if owner died holding it |
| Semaphore | Count > 0 | Yes — count decremented |
| Timer (notification/synchronization) | Due time reached | Sync variant: single release |
| **Process** | All threads terminated | N/A (wait = wait-for-exit) |
| **Thread** | Thread terminated | N/A |
| **Queue** (KQUEUE, IOCP) | Entries queued | Yes — entries dequeued (see [08 — I/O](08-io-filesystem.md)) |

```mermaid
flowchart LR
    W["🧵 KeWaitForSingleObject obj"]:::w
    DH["_DISPATCHER_HEADER<br/>· Type · Size<br/>· SignalState<br/>· WaitListHead"]:::dh
    C{"Signaled?"}:::c
    GO["✅ satisfy wait<br/>(consume if applicable)"]:::g
    WB["➕ append _KWAIT_BLOCK<br/>to WaitListHead · thread blocks"]:::wb
    SIG["🔔 someone signals<br/>(KeSetEvent / release / due)"]:::s
    WAKE["🧵 dispatcher moves waiter(s)<br/>back to Ready"]:::r

    W -- "inspect" --> DH --> C
    C -- "yes" --> GO
    C -- "no" --> WB --> SIG --> WAKE

    classDef w  fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef dh fill:#7d3c98,stroke:#d7bde2,color:#ffffff
    classDef c  fill:#b7950b,stroke:#f7dc6f,color:#ffffff
    classDef g  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef wb fill:#935116,stroke:#f5b041,color:#ffffff
    classDef s  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef r  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
```

The same header sits at the start of `_KEVENT`, `_KMUTANT`, `_KSEMAPHORE`, `_KTIMER`, `_KPROCESS`, `_KTHREAD`, `_KQUEUE` — one wait engine for all of them (APC wakeup details in [04 — Threads](04-threads-scheduling.md)).

## 7.6 User-Mode Sync Primitives

| User API | Kernel object | Behavior note |
|----------|---------------|---------------|
| `CreateEventW(bManualReset, ...)` | `EVENT` | Manual = notification, auto = synchronization |
| `CreateMutexW` | `MUTANT` | `WAIT_ABANDONED` = previous owner died; state was released |
| `CreateSemaphoreW` | `SEMAPHORE` | Count-based; max is fixed at creation |
| `CreateWaitableTimerW` | `TIMER` | `SetWaitableTimer` (+ optional APC completion) |

```c
// Waitable timer with an APC completion — kernel timer + user callback
HANDLE h = CreateWaitableTimerW(NULL, FALSE /*synchronization*/, NULL);
LARGE_INTEGER due; due.QuadPart = -(5 * 10000000LL);   // relative: 5 s (100ns units)
SetWaitableTimer(h, &due, 0, TimerApcRoutine, ctx, FALSE);
WaitForSingleObjectEx(h, INFINITE, TRUE);              // alertable → APC delivered
```

## 7.7 Wait Functions

| Function | Waits on | Alertable? |
|----------|----------|:---:|
| `WaitForSingleObject` | one handle | no |
| `WaitForSingleObjectEx` | one handle | **yes** (user APCs fire) |
| `WaitForMultipleObjects(Ex)` | up to `MAXIMUM_WAIT_OBJECTS` (64) | Ex: yes |
| `MsgWaitForMultipleObjectsEx` | handles + queued messages | yes |

All funnel into `NtWaitForSingleObject`/`NtWaitForMultipleObjects` → `KeWaitForSingleObject` — one dispatcher engine (§7.5). Timeouts use 100-ns units; **negative = relative**, positive = absolute (a common source of "why did my wait return instantly" bugs).

## 7.8 Kernel-Side Locks — Choose by IRQL

| Primitive | IRQL ceiling | Can wait? | Use for |
|-----------|:---:|:---:|---------|
| `KSPIN_LOCK` (`KeAcquireSpinLock`) | raises to DISPATCH | never | short critical sections, DPC-safe state |
| `FAST_MUTEX` (`ExAcquireFastMutex`) | raises to APC_LEVEL | no | medium sections; paging allowed while held |
| `ERESOURCE` (exclusive/shared) | `<= APC_LEVEL` | **yes** (with wait) | read/write shared structures |
| Interlocked ops | any | no | single-word counters/flags |

Misuse of exactly this table produces the two most common driver bugchecks: page fault at DISPATCH (paged structure under spinlock) and deadlock (waiting at DISPATCH). The IRQL ladder itself: [04 — Threads](04-threads-scheduling.md).

## 7.9 Lock-free Programming & `Interlocked*`

On x64 the `Interlocked*` family maps to **`LOCK`-prefixed instructions** — atomic because the CPU locks the cache line, not the bus:

```c
// What each intrinsic compiles to (x64):
InterlockedIncrement(&c);                    // lock xadd [mem] (returns the new value)
InterlockedExchange(&v, n);                  // xchg      [mem], reg (implicit lock)
InterlockedCompareExchange(&v, new, old);    // lock cmpxchg [mem], reg
InterlockedExchangeAdd(&c, 1);               // lock xadd [mem], reg
```

- Aligned loads/stores of 8/16 bytes are atomic on x64; **visibility ordering** is the real issue: use `Interlocked*` or explicit barriers (`MemoryBarrier()`, `_Interlocked*`) when one thread's write must be seen before another's flag read.
- `InterlockedPushEntrySList` (lock-free singly-linked lists) requires the list head to be **16-byte aligned**.
- C/C++ `volatile` is *not* a fence in MSVC beyond acquire/release load-store semantics — never build protocols on `volatile` alone.

## 7.10 ALPC Overview

**Advanced Local Procedure Call (ALPC)** is the kernel's native message-passing between processes — the transport underneath **local RPC**, and the channel for service↔client, LSASS↔logon, win32k→client callbacks and more:

- Port objects (`\RPC Control\...` endpoints): server creates a connection port; clients `NtAlpcConnectPort`; a communication-port pair then carries messages.
- Messages begin with a small **`PORT_MESSAGE` header** (lengths + message id + client info) followed by payload; larger data travels via attributed sections/views rather than copying.
- Security: the connection carries the client's token; servers can impersonate per-message.

> 💡 Kernel-mode **LPC** (legacy) and **ALPC** are the same family; modern code paths use ALPC. `NtAlpc*` is mostly undocumented in the WDK — phnt and public research are the references.

---

> 🔗 **Next:** [08 — I/O & File System](08-io-filesystem.md) — IRPs, device stacks and the file system below them.
