# 🧵 04 — Threads & Scheduling

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | `ETHREAD` · `KTHREAD` · `TEB` · creation · states · priorities · context switch · fibers · UMS · APCs · IRQL |
| 🔗 Prev | [03 — Process Internals](03-process-internals.md) · **Next:** [05 — Memory Management](05-memory-management.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 4.1 | [`_ETHREAD` / `_KTHREAD` / `_TEB` Anatomy](#41-_ethread--_kthread--_teb-anatomy) |
| 4.2 | [Thread Creation APIs](#42-thread-creation-apis) |
| 4.3 | [The Thread State Machine](#43-the-thread-state-machine) |
| 4.4 | [Priorities & Classes](#44-priorities--classes) |
| 4.5 | [Context Switch](#45-context-switch) |
| 4.6 | [Quantum, Boost & the Balance Set Manager](#46-quantum-boost--the-balance-set-manager) |
| 4.7 | [Affinity, Processor Groups & NUMA](#47-affinity-processor-groups--numa) |
| 4.8 | [Fibers (Cooperative Multithreading)](#48-fibers-cooperative-multithreading) |
| 4.9 | [UMS (User-Mode Scheduling — Historical)](#49-ums-user-mode-scheduling--historical) |
| 4.10 | [APCs (Asynchronous Procedure Calls)](#410-apcs-asynchronous-procedure-calls) |
| 4.11 | [IRQL — The Kernel's Concurrency Regime](#411-irql--the-kernels-concurrency-regime) |

---

## 4.1 `_ETHREAD` / `_KTHREAD` / `_TEB` Anatomy

```mermaid
flowchart TB
    ET["🧵 _ETHREAD (kernel object)"]:::et
    subgraph KT ["_KTHREAD (embedded first — the scheduler's view)"]
        STK["StackBase / StackLimit<br/>(its own small kernel stack)"]:::st
        SVC["ServiceTable<br/>(which syscall table — nt or win32k)"]:::st
        APC["ApcState / KernelApcDisable<br/>(APC queue + delivery state)"]:::st
        ST2["State · WaitIrql · WaitReason<br/>· BasePriority · Priority"]:::st
        TL["ThreadListEntry → EPROCESS.ThreadListHead"]:::st
    end
    TEBP["Teb — user TEB pointer (one per thread, in user space)"]:::u
    CID["Cid = { UniqueProcess, UniqueThread }"]:::u

    ET --> KT
    ET --> TEBP
    ET --> CID

    classDef et fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef st fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef u  fill:#1a5276,stroke:#aed6f1,color:#ffffff
```

- The **kernel stack** is small by design (x64: on the order of 24 KB) and *never* grows — deep recursion or large stack buffers in a driver are themselves a bug class.
- `ServiceTable` points to the syscall dispatch table the thread uses — GUI threads get the `win32k` table for `NtUser*`/`NtGdi*` calls (see [12 — Syscall](12-syscall-native-api.md)).
- The **TEB** is the user-mode mirror of the thread: TLS, error state, stack bounds, SEH chain.

### `_TEB` — the user-mode thread block

| Field | Meaning |
|-------|---------|
| `NtTib.ExceptionList` | SEH chain (x86 `fs:[0]`; x64 uses table-based SEH instead) |
| `NtTib.StackBase` / `StackLimit` | User stack bounds |
| `NtTib.Self` | Linear address of the TEB itself — `gs:[0x30]` on x64 (`fs:[0x18]` on x86) |
| `ClientId` | `{ UniqueProcess, UniqueThread }` |
| `ProcessEnvironmentBlock` | Pointer to the PEB (see [03 — Processes](03-process-internals.md)) |
| `LastErrorValue` / `LastStatusValue` | `GetLastError()` / native status storage |
| `ThreadLocalStoragePointer`, `TlsSlots` | TLS (64 inline slots, then expansion) |
| `Win32ThreadInfo` | `win32k` per-thread state (teardown uses this) |

```c
// Reaching the TEB — the canonical x64 access
PTEB teb = (PTEB)__readgsqword(0x30);          // NtCurrentTeb() compiles to this
HANDLE tid = teb->ClientId.UniqueThread;
```

### Inside `_KTHREAD` — the Full Anatomy

The `KTHREAD` subgraph above is the summary. Here is the structure the way a kernel researcher reads it — field group by field group:

```mermaid
flowchart TB
    KT2["🧵 _KTHREAD (embedded first in _ETHREAD)"]:::kt

    subgraph OWN ["Ownership & identity"]
        PROC["Process → owner KPROCESS<br/>(the back-pointer every walker uses)"]:::o
        CID2["Cid in _ETHREAD = {process, thread}"]:::o
        TEB2["Teb → user TEB"]:::o
        W32["Win32Thread → win32k per-thread state<br/>(NULL for console/native threads)"]:::o
    end

    subgraph STACKY ["Kernel stack"]
        INIT["InitialStack · StackLimit · KernelStack<br/>(fixed-size stack, never grows)"]:::s
        TRAP["TrapFrame<br/>last trap frame — exceptions & syscalls exit through it"]:::s
    end

    subgraph APC2 ["APC machinery"]
        APS["ApcState + ApcStatePointer[2] + SavedApcState<br/>(the attach-safe APC bookkeeping)"]:::a
        DIS["KernelApcDisable + SpecialApcDisable<br/>(= CombinedApcDisable — KeEnterCriticalRegion territory)"]:::a
        SUSP["SuspendApc + SuspendSemaphore<br/>NtSuspendThread/ResumeThread live here"]:::a
    end

    subgraph SCHED ["Scheduling & mode"]
        PRI["Priority · BasePriority · PriorityDecrement · Quantum"]:::q
        STATE["State · WaitIrql · WaitReason · WaitMode"]:::q
        SVC2["ServiceTable → nt or win32k table"]:::q
        PM["PreviousMode<br/>UserMode vs KernelMode — THE Zw/Nt field (see 10 — Security)"]:::q
        AFF2["Affinity · UserAffinity · IdealProcessor"]:::q
    end

    KT2 --> OWN
    KT2 --> STACKY
    KT2 --> APC2
    KT2 --> SCHED

    classDef kt fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef o  fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef s  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef a  fill:#935116,stroke:#f5b041,color:#ffffff
    classDef q  fill:#7d6608,stroke:#f7dc6f,color:#ffffff
```

The elite-researcher reading:

- **`PreviousMode` is one byte that decides trust.** Every `Nt*` path checks it to decide whether pointers must be probed and lengths captured (see [10 — Security](10-security-subsystem.md), [12 — Syscall](12-syscall-native-api.md)). A driver calling `Zw*` flips this to `KernelMode` for the call — a thread whose `PreviousMode` is `KernelMode` while executing user-originated logic is a classic confused-deputy signature.
- **`TrapFrame` is where every story starts.** Exception dispatch, syscall exit, and the KPTI return path all reconstruct state from the last trap frame.
- **`SuspendApc` + `SuspendSemaphore`**: suspension is *not a flag* — `NtSuspendThread` queues the thread's built-in suspend APC; `NtResumeThread` releases the semaphore. The suspend count lives here. This is why suspension is a *delivery-timing* problem (§4.10), not an atomic state bit.
- **`KernelApcDisable` / `SpecialApcDisable`** combine into `CombinedApcDisable`: `KeEnterCriticalRegion` increments the normal-APC disable count, `KeLeaveCriticalRegion` decrements it — imbalance = APCs never deliver again (deadlocks that "fix themselves" after reboot).
- **`ServiceTable`**: nt threads use the system table; GUI threads carry the `win32k` table (`NtUser*`/`NtGdi*`). A mismatch between thread type and table is corruption, not a config.
- **`InitialStack`/`StackLimit`/`KernelStack`**: the fixed-size kernel stack bounds — stack-exhaustion checks and the DPC-level "am I on my own stack?" logic read these. Deep recursion in a driver ends exactly here.
- **`Win32Thread`** is the thread's `win32k` half — GUI object ownership, desktop references. Console/native system threads carry NULL; a `win32k` call from a non-GUI thread is a bugcheck story.

```c
// Research shorthand — what a thread really is, as four numbers:
KPROCESSOR_MODE mode  = thread->PreviousMode;   // who is this thread pretending to be
PVOID          trap   = thread->TrapFrame;     // last trap — start of every story
ULONG          state  = thread->State;         // state-machine slot (§4.3)
ULONG          apcdis = thread->CombinedApcDisable; // are APCs even deliverable?
```

## 4.2 Thread Creation APIs

| API | Layer | Notes |
|-----|-------|-------|
| `CreateThread` / `_beginthreadex` | Win32/CRT | Thread in the calling process |
| `CreateRemoteThread(Ex)` | Win32 | Thread in another process (needs `PROCESS_CREATE_THREAD` + write) |
| `NtCreateThreadEx` | Native | Full control: start routine, attributes, skip-attach flags |

Kernel path: `PspCreateThread` → allocate `ETHREAD` + kernel stack → set initial context (start address from the PE, user stack) → **queue the initial user-mode APC** → scheduler takes over. The thread's first user instruction is always the loader/runtime trampoline (`RtlUserThreadStart`), never your function directly.

## 4.3 The Thread State Machine

```mermaid
flowchart LR
    I["Initialized"]:::i --> R
    R["🟦 Ready<br/>(in a PRCB ready queue)"]:::r
    S["🟡 Standby<br/>(selected for this CPU)"]:::s
    RUN["🟢 Running"]:::run
    W["⏸️ Waiting<br/>(dispatcher object / alertable)"]:::w
    TR["🔁 Transition<br/>(stack pages being brought in)"]:::tr
    X["Terminated"]:::x

    R --> S --> RUN
    RUN -- "preempt / quantum end" --> R
    RUN -- "blocks (wait)" --> W
    W -- "signaled / timeout" --> R
    W -- "kernel stack paged out" --> TR
    TR --> R
    DR["🟪 DeferredReady<br/>(parked on a deferred-ready queue)"]:::dr
    R -- "dispatcher parks the pick" --> DR
    DR -- "flushed at DISPATCH_LEVEL" --> S
    RUN --> X
    W --> X

    classDef i   fill:#566573,stroke:#d5d8dc,color:#ffffff
    classDef r   fill:#2471a3,stroke:#aed6f1,color:#ffffff
    classDef dr  fill:#6c3483,stroke:#d2b4de,color:#ffffff
    classDef s   fill:#b7950b,stroke:#f7dc6f,color:#ffffff
    classDef run fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef w   fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef tr  fill:#935116,stroke:#f5b041,color:#ffffff
    classDef x   fill:#212f3d,stroke:#85929e,color:#ffffff
```

**Eight states** in the modern scheduler: `Initialized, Ready, DeferredReady, Standby, Running, Waiting, Transition, Terminated`. **DeferredReady** is the dispatcher's staging state — a thread that just became runnable can be parked on a processor's *deferred-ready queue* and processed in the same `DISPATCH_LEVEL` pass, instead of doing a full scheduling decision immediately. The **Transition** state exists because a thread's *kernel stack* is itself pageable (non-paged while running, but trimmable while waiting).

## 4.4 Priorities & Classes

Windows uses 32 priority levels. The **dispatcher** runs the highest-priority ready thread; priorities 1–15 are *dynamic* (the kernel adjusts them via boosts), 16–31 are the *realtime* band (never auto-adjusted), and level 0 is reserved for the per-CPU **zero-page thread** (which only runs when nothing else can — it fills free pages with zeros, see [05 — Memory](05-memory-management.md)).

| Priority class (`SetPriorityClass`) | Base priority |
|-------------------------------------|:---:|
| `IDLE_PRIORITY_CLASS` | 4 |
| `BELOW_NORMAL_PRIORITY_CLASS` | 6 |
| `NORMAL_PRIORITY_CLASS` | 8 (foreground-process threads get a *quantum* boost on client SKUs plus temporary win32k wake boosts — the base priority itself stays 8) |
| `ABOVE_NORMAL_PRIORITY_CLASS` | 10 |
| `HIGH_PRIORITY_CLASS` | 13 |
| `REALTIME_PRIORITY_CLASS` | 24 |

- A thread's *current* priority = base + boosts; **boosts never push a dynamic thread into the realtime band**.
- `SetThreadPriority` shifts within/below the class band.
- Memory priority and page priority exist too (affect trimming) — quieter, but real.

## 4.5 Context Switch

```mermaid
sequenceDiagram
    autonumber
    participant A as Thread A (running)
    participant D as Dispatcher (KPRCB)
    participant B as Thread B (ready)

    A->>D: quantum end / preemption / block<br/>(enters dispatcher at DISPATCH_LEVEL)
    D->>D: pick highest-priority ready thread (ReadyQueue 0..31)
    D->>D: save A's context into A's KTHREAD<br/>(kernel stack + register state)
    D->>D: A → Ready queue (or Waiting)
    D->>B: swap kernel stacks<br/>load B's context
    D->>D: if B's process differs → switch CR3 (address space)
    D->>B: resume (iret / return path)
```

- The per-CPU `KPRCB` holds `CurrentThread`, `NextThread`, `IdleThread`.
- An idle CPU is *not* a thread-less CPU: the **Idle thread** loops with interrupts enabled, waiting for work or powering down.
- A switch *between processes* costs an address-space change (CR3 + TLB pressure) — why per-CPU caches and processor affinity matter for perf, and why "which process's context am I in?" matters for research.

## 4.6 Quantum, Boost & the Balance Set Manager

- **Quantum** = how long a thread runs before forced rescheduling, in timer ticks: short/variable on client SKUs, long/fixed on server SKUs.
- **Boosts** raise current priority after events: a thread becoming runnable after a wait, an I/O completing with an increment hint (`IO_NO_INCREMENT`…`IO_*_INCREMENT` values carried in `IoCompleteRequest`), and foreground-window adjustments. Boosts decay over time.
- **Balance set manager**: a once-per-second kernel pass that (a) looks for ready threads starved for seconds and gives them a large temporary boost so they eventually run, and (b) cooperates with memory management on working-set trimming (see [05 — Memory](05-memory-management.md)).
- Net effect: interactive/I/O-heavy threads float up; CPU-bound background threads sink. Every scheduling anomaly you will debug is one of these rules misbehaving.

## 4.7 Affinity, Processor Groups & NUMA

- **Affinity masks** (`KAFFINITY`) pin threads/processes to CPUs (`SetThreadAffinityMask`, `KeSetSystemAffinityThread`).
- Machines with more logical CPUs than one group holds (64 on x64) are split into **processor groups**; most affinity APIs operate within one group unless the group-aware `Ex` variants are used.
- **NUMA nodes** group CPUs by memory locality; the scheduler prefers the *ideal processor* (`KTHREAD.IdealProcessor`) near the thread's memory.

## 4.8 Fibers (Cooperative Multithreading)

Fibers are user-mode "threads" scheduled **by the application**, not the kernel: one OS thread runs many fibers, switching cooperatively (`ConvertThreadToFiber`, `CreateFiber`, `SwitchToFiber`, `FlsAlloc` for fiber-TLS). The kernel does not know which fiber is active — which is why fiber-unsafe libraries (and some anti-analysis logic) misbehave under them.

```c
PVOID mainFiber = ConvertThreadToFiber(NULL);      // current thread becomes fiber-capable
PVOID f = CreateFiber(0, FiberProc, ctx);          // another execution context
SwitchToFiber(f);                                   // cooperative switch — no kernel involvement
```

## 4.9 UMS (User-Mode Scheduling — Historical)

UMS (Windows 7, x64) let user code own blocking: a thread that blocks returns control to a user scheduler with its full context, without kernel mediation. It extended the fiber idea (which predates it by over a decade) with kernel support for user-owned scheduling, and is **deprecated — being removed in recent Windows 11 builds**. Know it exists (it explains some legacy loader/runtime behavior), don't build on it.

## 4.10 APCs (Asynchronous Procedure Calls)

APCs are deferred procedure execution **attached to a specific thread** — the mechanism behind thread start, I/O completion for overlapped I/O, thread suspension, and DLL injection classics.

| APC type | Runs | Delivery rules |
|----------|------|----------------|
| **Kernel (normal)** | Kernel routine at `PASSIVE_LEVEL` | Runs when the thread's kernel-APC state is enabled |
| **Kernel (special)** | Kernel routine at `APC_LEVEL` | Runs even when normal kernel APCs are disabled — used by the kernel itself (e.g. I/O completion cleanup) |
| **User** | User-mode routine | Requires the thread to enter an **alertable wait** (`SleepEx`, `WaitForSingleObjectEx`, `QueueUserAPC` loop) |

```mermaid
flowchart TB
    Q["📨 APC queued to thread T"]:::q
    C{"Thread T running / runnable?"}:::c
    K{"Kernel or User APC?"}:::c
    KR["Kernel APC:<br/>runs at next chance,<br/>per delivery rules"]:::k
    UR["User APC:<br/>waits until T enters<br/>an ALERTABLE wait"]:::u
    EX["▶️ APC routine runs<br/>(user APC: user-mode dispatcher<br/>→ callback → continue)"]:::e

    Q --> C
    C -- "yes" --> K
    C -- "no (waiting elsewhere)" --> K
    K -- "kernel" --> KR --> EX
    K -- "user" --> UR --> EX

    classDef q fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef c fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef k fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef u fill:#935116,stroke:#f5b041,color:#ffffff
    classDef e fill:#1e8449,stroke:#a9dfbf,color:#ffffff
```

```c
// Kernel: queue a kernel APC to a specific thread
KEVENT done; KeInitializeEvent(&done, NotificationEvent, FALSE);
PKAPC apc = (PKAPC)ExAllocatePool2(POOL_FLAG_NON_PAGED, sizeof(KAPC), 'ApcT');

KeInitializeApc(apc,
                TargetThread,
                OriginalApcEnvironment,
                KernelApcKernelRoutine,   // called when APC is finally delivered/removed
                NULL,                     // rundown
                KernelApcNormalRoutine,   // the real work — at PASSIVE_LEVEL
                KernelMode,
                &done);                   // normal-routine context

KeInsertQueueApc(apc, NULL, NULL, IO_NO_INCREMENT);
```

```c
// User: the alertable-wait pair
VOID CALLBACK MyApc(ULONG_PTR arg) { /* runs in the TARGET thread when it waits alertably */ }
QueueUserAPC(MyApc, hTargetThread, 0);
SleepEx(INFINITE, TRUE);          // alertable: user APCs fire now
```

> 🔥 **Researcher's lens:** APCs are *why* "suspend a thread, then `QueueUserAPC`" is a code-injection primitive, why thread suspension has APC-timing bugs, and why `KeEnterCriticalRegion` (disable normal kernel APCs) wraps every `KeWaitFor*` on a resource the APC could free.

## 4.11 IRQL — The Kernel's Concurrency Regime

Interrupt Request Level is the kernel's throttle: **at any instant, a processor runs at exactly one IRQL, and code at IRQL *N* cannot be preempted by anything at IRQL < N.**

```mermaid
flowchart TB
    H15["15 — HIGH · PROFILE<br/>emergency, halt-class"]:::l15
    H14["14 — IPI · POWER · DRS<br/>inter-processor & power"]:::l14
    H13["13 — CLOCK_LEVEL<br/>timer/clock interrupt"]:::l13
    DIRQL["3–12 — DIRQL<br/>device interrupt service"]:::ldq
    CMCI5["5 — CMCI (x64, corrected-machine-check)"]:::lcm
    D2["2 — DISPATCH_LEVEL<br/>DPCs · scheduler · pool/pageable rules ON"]:::d2
    A1["1 — APC_LEVEL<br/>APC delivery blocked"]:::a1
    P0["0 — PASSIVE_LEVEL<br/>normal thread execution · paging OK · waits OK"]:::p0

    H15 --> H14 --> H13 --> DIRQL
    DIRQL --- CMCI5
    DIRQL --> D2 --> A1 --> P0

    classDef l15 fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef l14 fill:#943126,stroke:#f5b7b1,color:#ffffff
    classDef l13 fill:#b03a2e,stroke:#f5b7b1,color:#ffffff
    classDef ldq fill:#b9770e,stroke:#fad7a0,color:#ffffff
    classDef lcm fill:#ca6f1e,stroke:#fad7a0,color:#ffffff
    classDef d2  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef a1  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef p0  fill:#1a5276,stroke:#aed6f1,color:#ffffff
```

> 📌 **x64 exact values (wdm.h):** `IPI_LEVEL`, `DRS_LEVEL` and `POWER_LEVEL` are all **14**; `PROFILE_LEVEL` and `HIGH_LEVEL` sit at **15**. (On x86 the top of the ladder differs: Clock 28, IPI 29, Power 30, High 31.)

The two rules that define everything above level 2:

| Rule | `PASSIVE/APC` | `≥ DISPATCH` |
|------|---------------|--------------|
| Touch **paged** memory | ✅ (faults resolve) | ❌ **fatal** — the page-fault path cannot run at IRQL ≥ 2 |
| **Wait/block** on an event | ✅ | ❌ never — you would freeze the scheduler |
| Call pool APIs | paged or non-paged | **non-paged only** (see [06 — Kernel Pool](06-kernel-pool.md)) |

```c
// The canonical IRQL dance in a driver
KIRQL old;

KeRaiseIrql(DISPATCH_LEVEL, &old);
    // running at DISPATCH_LEVEL:
    //  - cannot fault (paged memory is poison here)
    //  - cannot wait (KeWaitForSingleObject at DISPATCH = bugcheck)
    //  - can touch non-paged pool, spinlocks, DPC machinery
KeLowerIrql(old);
```

---

> 🔗 **Next:** [05 — Memory Management](05-memory-management.md) — the address space, page tables, VADs, heaps and mitigations.
