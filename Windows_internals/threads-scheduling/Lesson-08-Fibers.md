# Lesson 08 — Fibers (Cooperative Multithreading)

> **Module 3 — Threads & Scheduling**
> Understand fibers — what they are, when to use them, how `SwitchToFiber` works, FLS (Fiber Local Storage), and why they're rare today.

---

## 1. What's a Fiber? — Fibers vs UMS

![Fibers vs UMS vs OS Threads](assets/Lesson-08-fibers-ums.svg)

A fiber is a unit of execution scheduled **cooperatively** within a thread. Multiple fibers share one OS thread. Each fiber has:

- Its own **user stack**.
- Its own **CONTEXT** (saved registers).
- Its own **FlsSlots** (Fiber Local Storage).

Switching between fibers is purely user-mode, **~50 ns** (no syscall). Compare to OS thread switch: **~1–5 µs**.

---

## 2. Lifecycle

```c
// turn the current thread into a fiber:
LPVOID mainFiber = ConvertThreadToFiber(NULL);

// create another fiber (not running yet):
LPVOID workFiber = CreateFiber(0, MyFiberFunc, ctx);

// switch to it (this fiber pauses, MyFiberFunc starts):
SwitchToFiber(workFiber);

// in MyFiberFunc, switch back:
SwitchToFiber(mainFiber);

// cleanup:
DeleteFiber(workFiber);
ConvertFiberToThread();
```

`MyFiberFunc` should have signature `VOID CALLBACK(LPVOID lpFiberParameter)`. It must **NEVER return** — once done, it should call `DeleteFiber(GetCurrentFiber())` after switching to another fiber, OR loop forever.

---

## 3. When Fibers Help

- **Coroutines / generators** — pause work, resume later, all in one thread (no synchronization needed).
- **Game engines** — task systems where work units yield voluntarily.
- **Simulating M:N scheduling** — goroutines in user-mode for languages without OS support.
- **SQL Server "fiber mode"** (deprecated in 2022) — used to reduce thread overhead.

---

## 4. Pitfalls (Overview)

- **Blocking syscall blocks the whole thread**, hence ALL fibers on it.
  - Solution: use async I/O (IOCP), never blocking calls.
- **TLS doesn't switch with fiber** — use FLS (`FlsAlloc`/`FlsGetValue`/`FlsSetValue`).
- **Exception handlers** unwind through the thread's stack — not fiber-aware. Custom handling needed.
- **Debugging** — `~* k` shows the current thread; you'd need fiber-aware debug ext.

---

## 5. FLS (Fiber Local Storage)

```c
DWORD slot = FlsAlloc(NULL);          // optional callback at fiber exit
FlsSetValue(slot, ptr);
PVOID p = FlsGetValue(slot);
FlsFree(slot);
```

The callback (passed to `FlsAlloc`) runs at fiber/thread exit for cleanup.

---

## 6. Internals — How `SwitchToFiber` Works

`SwitchToFiber`:

1. Saves current fiber's `CONTEXT` (regs, stack pointer) into its `_FIBER` struct.
2. Loads target fiber's `CONTEXT`.
3. Updates `TEB.NtTib.FiberData` to point to new fiber.
4. Updates `TEB.NtTib.StackBase`, `StackLimit` (each fiber has own stack range).
5. Returns — but now we're "in" the new fiber.

The structure `_FIBER` is undocumented; layout includes `Parameter`, `ExceptionList`, stack base/limit, FLS data, `CONTEXT`.

Critically, `SwitchToFiber` is implemented entirely in **user-mode ntdll**: there is no syscall, no IRQL transition, no `KiSwapContext` involvement, no per-CPU `KPRCB.CurrentThread` update — the thread, from the kernel's perspective, never blocks or moves. The kernel-side `_KTHREAD.Teb` still points at the same TEB; only the contents of `TEB.NtTib.{StackBase,StackLimit,FiberData}` rotate. That is also why `WaitForSingleObject` from inside a fiber blocks the entire OS thread: the kernel sees one `_KTHREAD` going into a wait state and has no notion of the other fibers parked on the side.

The first `ConvertThreadToFiber` allocates the initial `_FIBER`, copies the thread's current `NtTib` into it, and stores a pointer in `TEB.NtTib.FiberData`. `IsThreadAFiber` is therefore a one-liner: `return NtCurrentTeb()->NtTib.FiberData != NULL`.

---

## 7. Compared to Alternatives

| Mechanism | Concurrency | Switch Cost | Blocking-Safe |
|-----------|-------------|-------------|---------------|
| **OS Thread** | preemptive, parallel | ~1–5 µs (syscall) | yes |
| **Fiber** | cooperative, serial | ~50 ns | NO (blocks all) |
| **C++20 Coroutine** | cooperative, serial | ~10 ns | NO (per scheduler) |
| **Threadpool** | preemptive, parallel | as OS thread + reuse | yes |
| **IOCP** | event-driven | as OS thread | yes (async I/O) |

---

## 8. Modern Alternative: C++20 Coroutines

`co_await`, `co_yield`, `co_return` give similar capabilities but at compile-time, with state machine generation. No fiber overhead, plays well with executor frameworks. **Recommended for new code**.

---

## 9. APIs Reference

| API | Use |
|-----|-----|
| `ConvertThreadToFiber` / `Ex` | Promote thread to fiber |
| `ConvertFiberToThread` | Demote |
| `CreateFiber` / `Ex` | Create new fiber |
| `DeleteFiber` | Free |
| `SwitchToFiber` | Cooperative yield |
| `GetCurrentFiber` | Self |
| `GetFiberData` | Param |
| `IsThreadAFiber` | Check |
| `FlsAlloc` / `FlsFree` / `FlsGetValue` / `FlsSetValue` | FLS |

Native: no direct equivalent — fibers are built on `RtlSwapFiberContext` and saved `CONTEXT` structures.

---

## 10. Code in Practice — `fibers_demo.cpp`

A minimal two-fiber demo. The main thread converts itself into a fiber, creates a worker fiber, and the two cooperatively yield three times each. Notice how stack base/limit observed inside each fiber differ even though both run on the same OS thread.

```cpp
// cl /W4 /EHsc fibers_demo.cpp
#include <windows.h>
#include <stdio.h>
#include <winternl.h>

static LPVOID g_main;
static LPVOID g_work;

static VOID CALLBACK WorkerFiber(LPVOID p) {
    for (int i = 0; i < 3; ++i) {
        PNT_TIB tib = (PNT_TIB)NtCurrentTeb();
        printf("[worker %d] tid=%lu stack=[%p..%p] fiber=%p arg=%p\n",
               i, GetCurrentThreadId(),
               tib->StackLimit, tib->StackBase,
               GetCurrentFiber(), p);
        SwitchToFiber(g_main);
    }
    // Final yield; never return from a fiber.
    SwitchToFiber(g_main);
}

int main(void) {
    g_main = ConvertThreadToFiber(NULL);
    if (!g_main) { printf("ConvertThreadToFiber=%lu\n", GetLastError()); return 1; }

    g_work = CreateFiber(64 * 1024, WorkerFiber, (LPVOID)0xCAFE);
    if (!g_work) { printf("CreateFiber=%lu\n", GetLastError()); return 1; }

    for (int i = 0; i < 3; ++i) {
        PNT_TIB tib = (PNT_TIB)NtCurrentTeb();
        printf("[main   %d] tid=%lu stack=[%p..%p] fiber=%p IsFiber=%d\n",
               i, GetCurrentThreadId(),
               tib->StackLimit, tib->StackBase,
               GetCurrentFiber(), IsThreadAFiber());
        SwitchToFiber(g_work);
    }

    DeleteFiber(g_work);
    ConvertFiberToThread();
    return 0;
}
```

---

## 11. `fibers_demo.cpp` Behaviour

The TID stays constant across all output lines — the kernel sees a single thread the whole time. The stack range, however, flips between two distinct intervals: the original thread stack (used by `g_main`) and the heap-allocated fiber stack (used by `g_work`). `GetCurrentFiber` reads `TEB.NtTib.FiberData` directly, so it returns the active fiber pointer with no syscall.

---

## 12. `_FIBER` Layout

The structure is undocumented but well-mapped from ntdll symbols. On x64 Windows 10/11 it looks roughly like this:

```c
struct _FIBER {
    PVOID    Parameter;                  // arg passed to fiber routine
    PVOID    ExceptionList;              // saved exception chain
    PVOID    StackBase;                  // top of fiber stack
    PVOID    StackLimit;                 // bottom of committed pages
    PVOID    DeallocationStack;          // top of reserved region (for cleanup)
    CONTEXT  FiberContext;               // saved CPU state
    PVOID    Wx86Tib;                    // Wow64 TIB
    PVOID    Activation;                 // activation-context stack
    DWORD    Flags;                      // FIBER_FLAG_*
    PVOID    FlsData;                    // Fiber-Local Storage block
    PVOID    GuaranteedStackBytes;       // SetThreadStackGuarantee equivalent
};
```

Layout is set in `ntdll!RtlAllocateFiber` (used by `ConvertThreadToFiberEx` and `CreateFiberEx`). The structure is allocated from the process heap by `CreateFiber`; for `ConvertThreadToFiber`, the structure is allocated separately and the current thread's state is captured into it.

`FiberContext` is a full `CONTEXT` record (~1232 bytes on x64 with XSAVE). This is what `SwitchToFiber` saves/restores. It is **not** the same as the kernel-mode trap frame — fibers are entirely user-mode.

---

## 13. `SwitchToFiber` in Detail — Assembly Pseudocode

The implementation is in `ntdll!RtlSwapFiberContext`, a tiny assembly routine. Pseudocode:

```asm
; rcx = target fiber (new)
SwitchToFiber:
    mov  rax, gs:[0x20]              ; NtCurrentTeb()->NtTib.FiberData
    ; Save current fiber's state into *rax
    mov  [rax + Fiber.StackBase], rsp
    mov  [rax + Fiber.StackLimit], gs:[NtTib.StackLimit]
    ; Save nonvolatile regs into Fiber.FiberContext
    mov  [rax + Fiber.FiberContext.Rbx], rbx
    mov  [rax + Fiber.FiberContext.Rbp], rbp
    mov  [rax + Fiber.FiberContext.R12], r12
    mov  [rax + Fiber.FiberContext.R13], r13
    mov  [rax + Fiber.FiberContext.R14], r14
    mov  [rax + Fiber.FiberContext.R15], r15
    ; Save RSP and RIP (RIP comes from return address on stack)
    mov  [rax + Fiber.FiberContext.Rsp], rsp
    mov  rdx, [rsp]                  ; ret addr
    mov  [rax + Fiber.FiberContext.Rip], rdx
    ; Save FPU state -- XSAVE into FiberContext
    xsave [rax + Fiber.FiberContext.FltSave]

    ; Now swap to target
    mov  gs:[0x20], rcx              ; TEB.FiberData <- new fiber
    ; Update TEB.NtTib stack range from new fiber's record
    mov  rdx, [rcx + Fiber.StackBase]
    mov  gs:[NtTib.StackBase], rdx
    mov  rdx, [rcx + Fiber.StackLimit]
    mov  gs:[NtTib.StackLimit], rdx
    mov  rdx, [rcx + Fiber.DeallocationStack]
    mov  gs:[NtTib.DeallocationStack], rdx
    ; Restore FPU
    xrstor [rcx + Fiber.FiberContext.FltSave]
    ; Restore nonvolatiles
    mov  rbx, [rcx + Fiber.FiberContext.Rbx]
    mov  rbp, [rcx + Fiber.FiberContext.Rbp]
    mov  r12, [rcx + Fiber.FiberContext.R12]
    mov  r13, [rcx + Fiber.FiberContext.R13]
    mov  r14, [rcx + Fiber.FiberContext.R14]
    mov  r15, [rcx + Fiber.FiberContext.R15]
    ; Swap RSP, push RIP, return
    mov  rsp, [rcx + Fiber.FiberContext.Rsp]
    mov  rax, [rcx + Fiber.FiberContext.Rip]
    jmp  rax
```

The cost is dominated by the FPU save/restore (`XSAVE` is ~150–300 ns on modern silicon with AVX state). The register save/restore is ~20 ns. There is **no syscall, no IRQL transition, no kernel involvement** at any point.

Compare to a thread context switch: ~1500–5000 ns end-to-end, with most of the cost in kernel transitions, scheduler bookkeeping, and the same FPU save/restore. The "fibers are 30× faster than threads" claim refers exactly to this delta.

---

## 14. Fiber Local Storage (FLS) Machinery

FLS provides per-fiber storage, analogous to TLS per-thread. Each fiber has its own FLS slot array. The API:

```c
DWORD slot = FlsAlloc(callback);     // global slot index
FlsSetValue(slot, ptr);              // current fiber only
PVOID v = FlsGetValue(slot);         // current fiber only
FlsFree(slot);                       // global free
```

**Internal mechanics:**

- `FlsAlloc` allocates a slot index from a **process-wide bitmap**. Slot 0 is reserved.
- `_FIBER.FlsData` points to a `FLS_DATA` block, allocated on first `FlsSetValue` for that fiber. The block holds **128 slot values** (with chained extension blocks for higher slot counts).
- `SwitchToFiber` does **not** swap FLS — the FLS data is per-fiber and reached via `TEB.FlsData` after the switch updates `TEB.FiberData`.
- `FlsAlloc(callback)`: the callback runs at fiber deletion (or thread exit if the fiber is also a thread) for each non-NULL slot value.

When a fiber is deleted via `DeleteFiber`, its FLS callbacks run, the FLS data block is freed, and the fiber stack is unmapped. When a thread that contains a fiber exits, the thread-exit path calls `FlsCleanup` which iterates the current fiber's FLS data.

**TLS still works inside fibers, but it's per-thread** — switching fibers does not switch TLS. Code that depends on per-execution-context state (e.g., `errno`-like) must use FLS, not TLS.

---

## 15. Worked Example — Coroutine-Style Cooperative Scheduler

A minimal cooperative scheduler that runs N tasks round-robin on one thread.

1. The scheduler thread converts itself to fiber (`schedFiber`).
2. For each task, allocate a fiber (`workFiber[i]`) and store in a list.
3. Scheduler loop: for each `workFiber`: `SwitchToFiber(workFiber[i])`.
4. Each task does work, calls `SwitchToFiber(schedFiber)` to yield.
5. Tasks that finish set a flag; scheduler skips them next pass.

This is exactly how **Boost.Coroutine**, **libco**, and (historically) SQL Server fiber mode work. The scheduler is single-threaded — **no synchronization between tasks** because they cannot run concurrently. The cost per yield is one `SwitchToFiber` (~150 ns + FPU), dramatically lower than a kernel thread switch.

The pattern breaks down for **blocking I/O**: a task that calls `WaitForSingleObject` blocks the OS thread, hence the scheduler, hence all tasks. The fix is to integrate async I/O (IOCP or io_uring-style on Linux) and have tasks `SwitchToFiber(schedFiber)` immediately after issuing an async op, with the scheduler tracking which fiber resumes on which completion.

---

## 16. Pitfalls (Detailed — 8 Items)

1. **Returning from a fiber function**. A fiber routine that returns calls `RtlpExitThread` on its own stack, which terminates the entire thread. Always either loop forever or `SwitchToFiber` away before reaching the end.

2. **Blocking syscalls block all fibers**. The kernel sees one thread; if that thread waits, all fibers parked on it wait too. This is the fundamental limitation; mitigate with async I/O.

3. **TLS confusion**. CRT TLS variables (`errno`, locale) are per-thread, not per-fiber. Two fibers reading the same `errno` share state — usually wrong. Mitigate with FLS.

4. **Exception handling**. Native SEH walks the thread stack; on a fiber, the stack is the fiber stack, not the original thread stack. SEH works within a fiber but not across fiber switches. C++ exceptions thrown in one fiber, unhandled, propagating across a `SwitchToFiber`, end up in undefined territory.

5. **Debugger view**. WinDbg `~* k` shows one thread; you have to manually inspect each fiber's saved `CONTEXT` to see other fibers' stacks. Process Explorer doesn't surface fibers at all.

6. **Stack guard pages aren't fiber-aware**. Each fiber stack has its own guard page, but stack overflow detection only fires for the currently executing fiber's stack. A fiber that has switched away cannot stack-overflow.

7. **Memory pressure from many fibers**. Each fiber needs at least one committed page (4 KiB) for stack + the `_FIBER` struct (~1.5 KiB with `CONTEXT`). 100K fibers = ~550 MiB just in stack overhead, even though they're cooperative. Far less than 100K threads (~50 GiB), but not free.

8. **No multi-LP scheduling**. Fibers run on exactly one thread, hence one LP at a time. To use multiple cores, run multiple cooperative schedulers on multiple threads (M:N scheduling).

---

## 17. FAQ

**Q. Why aren't fibers used more?**
The benefit (cheap switch) is real, but the cost (no blocking calls, custom exception handling, debugger blindness) is significant. Modern alternatives — C++20 coroutines, async/await in Rust, goroutines in Go — solve the same problem at the language level with better integration. SQL Server pulled fiber mode in 2022. Most new code should use coroutines.

**Q. Are fibers faster than coroutines?**
Roughly equivalent. Both are user-mode context switches. C++20 coroutines may be faster because the compiler can inline the state-machine transformation and avoid FPU save/restore entirely; fibers always do `xsave`/`xrstor`. For pure register-only state, coroutines win by ~5×.

**Q. Can I mix fibers and threads?**
Yes. Each thread can have its own set of fibers. Inter-thread communication still uses normal sync primitives (events, mutexes). The cost of cross-thread fiber wakeup is the cost of a thread wake plus a fiber switch.

**Q. Do fibers participate in priority/affinity?**
No. The kernel sees one `_KTHREAD`. Priority, affinity, NUMA placement, and all scheduler state are per-thread. Switching fibers does not change any of these.

**Q. How big is a fiber stack?**
The first argument to `CreateFiber` is the commit size; the second to `CreateFiberEx` is the reserve. Default: 4 KiB commit, 1 MiB reserve. For coroutine-style use with small stacks (no deep recursion), 16–64 KiB reserves are common.

**Q. Is UMS related to fibers?**
UMS (User-Mode Scheduling) was kernel-supported M:N scheduling, similar in spirit to fibers but with kernel cooperation for blocking calls. UMS allowed a fiber-like primitive to handle blocking I/O by yielding control back to a "scheduler thread" in user mode, with the kernel rescheduling on its own when the blocking call completed. UMS was **removed in Windows 11 24H2** — fiber-based code unaffected, but UMS-specific code (rare) is broken.

---

## 18. Code in Practice — Variant B (`fls_demo.cpp`)

The next snippet illustrates the two most-common fiber pitfalls in one program: FLS values are per-fiber while TLS values are not, and SEH unwind is per-fiber-stack. We allocate one FLS slot and one TLS slot, set per-fiber values, switch between fibers, and observe that FLS swaps correctly while TLS does not.

```cpp
// cl /W4 /EHsc /O2 fls_demo.cpp
#include <windows.h>
#include <stdio.h>

static DWORD g_tls;
static DWORD g_fls;

static LPVOID g_main;
static LPVOID g_a;
static LPVOID g_b;

static VOID CALLBACK FlsCleanup(PVOID v) {
    printf("[fls-cleanup] value=%p\n", v);
}

static VOID CALLBACK FiberA(LPVOID) {
    TlsSetValue(g_tls, (LPVOID)0xAAAA);
    FlsSetValue(g_fls, (LPVOID)0xAAAA);
    for (int i = 0; i < 3; ++i) {
        printf("[A %d] TLS=%p FLS=%p\n", i,
               TlsGetValue(g_tls), FlsGetValue(g_fls));
        SwitchToFiber(g_main);
    }
    SwitchToFiber(g_main);
}

static VOID CALLBACK FiberB(LPVOID) {
    TlsSetValue(g_tls, (LPVOID)0xBBBB);
    FlsSetValue(g_fls, (LPVOID)0xBBBB);
    for (int i = 0; i < 3; ++i) {
        printf("[B %d] TLS=%p FLS=%p\n", i,
               TlsGetValue(g_tls), FlsGetValue(g_fls));
        SwitchToFiber(g_main);
    }
    SwitchToFiber(g_main);
}

int main(void) {
    g_tls = TlsAlloc();
    g_fls = FlsAlloc(FlsCleanup);

    g_main = ConvertThreadToFiber(NULL);
    g_a = CreateFiber(64 * 1024, FiberA, NULL);
    g_b = CreateFiber(64 * 1024, FiberB, NULL);

    TlsSetValue(g_tls, (LPVOID)0xCCCC);
    FlsSetValue(g_fls, (LPVOID)0xCCCC);

    for (int i = 0; i < 3; ++i) {
        printf("[main %d before A] TLS=%p FLS=%p\n", i,
               TlsGetValue(g_tls), FlsGetValue(g_fls));
        SwitchToFiber(g_a);
        printf("[main %d before B] TLS=%p FLS=%p\n", i,
               TlsGetValue(g_tls), FlsGetValue(g_fls));
        SwitchToFiber(g_b);
    }

    DeleteFiber(g_a);
    DeleteFiber(g_b);
    FlsFree(g_fls);
    TlsFree(g_tls);
    ConvertFiberToThread();
    return 0;
}
```

---

## 19. `fls_demo.cpp` Behaviour

Watch the output: TLS reads will show `0xCCCC` when main runs (set by main), but inside FiberA you'll see `0xAAAA` only on the first visit — because TLS is per-thread, the last `TlsSetValue` from any fiber clobbers it for all fibers. FLS reads correctly show `0xAAAA` in A, `0xBBBB` in B, `0xCCCC` in main — values are **per-fiber**. On `DeleteFiber`, the `FlsCleanup` callback fires twice, once per fiber, with that fiber's saved FLS value.

---

## 20. Detection / Red-Team / Blue-Team

1. **Fiber-based stack pivoting**. A `ConvertThreadToFiber` + `CreateFiber` with an attacker-controlled stack lets the attacker pivot to a fully custom stack frame layout without using `SetThreadContext`. Less noisy than `SetThreadContext` because **no kernel transition**. Detection: `Microsoft-Windows-Kernel-Process/ETW-Ti` doesn't emit fiber events; defenders rely on stack-walk anomalies (`Win32StartAddress` mismatch with currently-running RIP) at debugger snapshot time.

2. **Fiber-based anti-debug**. Code that runs entirely in fibers can confuse stack-based debuggers because `~* k` shows only the currently-running fiber's stack. A debugger that breaks on a fiber switch sees one stack at the time of break and a different one a microsecond later. Mitigation: WinDbg `!fiber` extension (rare) or manual `CONTEXT` extraction.

3. **FLS callbacks for cleanup hijack**. `FlsAlloc(callback)` registers a callback that runs at fiber/thread exit. If an attacker can control the callback pointer and trigger fiber cleanup, they get a **deferred execution primitive**. Defenders should monitor `RtlFlsAlloc` in long-lived processes.

4. **Long-lived fibers as evasion**. A worker thread that hosts hundreds of fibers cycling through small tasks can look like a single low-activity thread to behavioural analytics that count per-thread CPU. Detection: **high cycle delta on a thread with low context-switch count** is suspicious.

---

## 21. Version Differences

| Version | Change |
|---------|--------|
| **Win XP** | Original fiber API. `FlsAlloc` introduced in Win 2000. |
| **Win Vista** | `ConvertThreadToFiberEx`, `CreateFiberEx` with `FIBER_FLAG_FLOAT_SWITCH` flag for opt-in FPU save/restore (default was not to save FPU; major footgun). |
| **Win 7** | `FIBER_FLAG_FLOAT_SWITCH` became the default behavior — FPU state always saved. |
| **Win 8** | UMS added (orthogonal but related cooperative scheduling). |
| **Win 8.1** | Fiber-aware AppCompat shims for legacy apps. |
| **Win 10 1607** | `SetThreadDescription` works on fibers' host threads but does not per-fiber-name (fibers have no kernel identity to name). |
| **Win 10 1809** | FLS cleanup ordering tightened during process exit to avoid double-free regressions. |
| **Win 11 21H2** | No fiber-specific changes; minor internal cleanup in `RtlSwapFiberContext`. |
| **Win 11 24H2** | UMS removed (note: this is the kernel-supported UMS, not user-mode fibers). Fiber API unchanged. |

---

## 22. Stack Management for Fibers

Each fiber has its own user stack — separately reserved, separately committed, separately guarded. The lifecycle:

1. `CreateFiber(commit, function, arg)` → `RtlAllocateFiber` → `NtAllocateVirtualMemory` with `MEM_RESERVE | MEM_TOP_DOWN` for the reserve size (default 1 MiB), then `NtAllocateVirtualMemory` again with `MEM_COMMIT` for the commit size (default the same as the calling thread's commit). One guard page is installed just below the committed region.

2. On `SwitchToFiber`, the TEB's `StackBase`/`StackLimit`/`DeallocationStack` are updated to point at the target fiber's stack range.

3. **Stack growth**: a guard-page fault while running fiber X commits one more page within X's reserve and re-arms the guard one page lower. Identical mechanics to thread stack growth, but per-fiber.

4. **Stack overflow**: if the guard fault occurs in X's last reserve page, `EXCEPTION_STACK_OVERFLOW` is raised on that fiber's stack. Crucially, the exception is **local to the fiber** — switching to another fiber and resuming would expose its (presumably healthy) stack.

5. `DeleteFiber(X)` → `RtlFreeFiber` → `NtFreeVirtualMemory` with `MEM_RELEASE` for both the stack region and the `_FIBER` struct.

For coroutine-heavy workloads (thousands of small fibers), the 1 MiB default reserve is wasteful — total VAS pressure scales linearly. Use `CreateFiberEx(commit=4096, reserve=65536, ...)` for ~64 KiB fibers, which fits 16K fibers in 1 GiB VAS. For x86 (4 GiB VAS limit), going below the 1 MiB default is often mandatory.

---

## 23. Worked Example — Coroutine via Fibers, with Yield Protocol

A practical pattern: generator-style code producing values one at a time, with a `yield_value(v)` operation that pauses the generator and returns to the consumer.

The protocol uses two fibers — consumer (the original thread converted to fiber) and generator (the new fiber):

1. Consumer fiber calls a `next()` API.
2. `next()` switches to generator fiber.
3. Generator produces a value, stores it in a shared slot, switches back to consumer.
4. Consumer reads the slot, returns the value.

**Implementation:**

```c
struct Gen {
    LPVOID consumer_fiber;
    LPVOID generator_fiber;
    int    current_value;
    int    done;
};

static VOID CALLBACK GenBody(LPVOID p) {
    Gen* g = (Gen*)p;
    for (int i = 0; i < 5; ++i) {
        g->current_value = i * i;
        SwitchToFiber(g->consumer_fiber);    // "yield"
    }
    g->done = 1;
    SwitchToFiber(g->consumer_fiber);
}

static int next(Gen* g, int* out) {
    if (g->done) return 0;
    SwitchToFiber(g->generator_fiber);
    if (g->done) return 0;
    *out = g->current_value;
    return 1;
}

int main(void) {
    Gen g = {0};
    g.consumer_fiber = ConvertThreadToFiber(NULL);
    g.generator_fiber = CreateFiber(16 * 1024, GenBody, &g);
    int v;
    while (next(&g, &v)) printf("got %d\n", v);
    DeleteFiber(g.generator_fiber);
    ConvertFiberToThread();
    return 0;
}
```

The output is `0 1 4 9 16` — the generator produces five squares and signals done. This is structurally equivalent to a Python generator (`yield`) or a C++20 generator coroutine, but implemented entirely in user mode without compiler support. The cost per yield is one `SwitchToFiber` (~200 ns on modern silicon), versus ~30 ns for a C++20 coroutine — fibers are slower but require no compiler magic and work in C code that can't use C++20.

---

## 24. FLS Callback Timing

The `FlsAlloc(callback)` callback runs in specific situations:

1. **Fiber deletion**: `DeleteFiber(f)` iterates `f->FlsData` and calls the callback for each non-NULL slot value with that value as argument. The callback runs on the **calling thread**, not on the deleted fiber — important because the deleted fiber's stack is being freed.

2. **Thread exit on a fibered thread**: when a thread that contains fibers exits, `RtlFlsCleanup` iterates the current fiber's FLS slots and calls each callback. Other fibers on the same thread are **not cleaned up automatically** — they're orphaned.

3. **`FlsFree(slot)`**: does **not** call callbacks. The slot is freed system-wide but per-fiber values are not torn down. (This contrasts with `TlsFree`, which has the same behaviour — both are surprising.)

**Pattern**: if you want per-fiber cleanup, do `FlsAlloc(callback)` once, call `FlsSetValue` per fiber, and rely on `DeleteFiber` to trigger callbacks. Avoid `FlsFree` during runtime — only at process shutdown.

---

## 25. When Fibers Still Make Sense in 2025

Even with C++20 coroutines, async/await, and `std::execution`, fibers retain niche value:

- **Pure-C codebases** that cannot adopt C++20. The fiber API is C-only.
- **Stack-state-heavy code** where the coroutine state-machine transformation explodes the captured state. Fibers capture an entire stack snapshot in one go; for deeply nested call chains, that's smaller than coroutine frames per await point.
- **Existing native code that yields cooperatively** — game engines, scripting interpreters embedded in larger apps. Migrating to coroutines requires invasive surgery; fibers can wrap existing code with minimal changes.
- **Legacy SQL Server fiber-mode workloads** — though deprecated, some shops still run it.
- **Cross-platform abstraction** via libraries like Boost.Context that use fibers as the Windows backend.

For new C++ code with the freedom to use coroutines, **prefer coroutines** — better compiler integration, better debugging, lower switch cost. Fibers are an oldie-but-goodie tool.

---

## 26. Fiber-Flag Enumeration

```c
// CreateFiberEx flags
#define FIBER_FLAG_FLOAT_SWITCH   0x1    // save/restore FPU on switch
```

That's the only flag. Pre-Vista, the default was not to save FPU — bug-prone. Vista+ implicitly sets `FIBER_FLAG_FLOAT_SWITCH` on every fiber, making `CreateFiberEx` and `CreateFiber` behaviourally identical for FPU. The flag remains in the API for backward compatibility but has no off-state on modern Windows.

`ConvertThreadToFiberEx` accepts the same flag, with identical no-op semantics. If you maintain old code that explicitly toggles the FPU flag, you can simplify — it has no effect on any supported Windows version.

---

## 27. Bonus — WinDbg Commands for Fibers

```
0: kd> dt nt!_TEB @$teb NtTib.FiberData             ; is this thread a fiber?
0: kd> dt nt!_TEB @$teb FlsSlots                     ; FLS data pointer
0: kd> !teb                                           ; full TEB dump (shows FiberData)
0: kd> dp poi(@$teb+0x20)                             ; _FIBER struct contents
0: kd> dt ntdll!_FIBER poi(@$teb+0x20)                ; typed dump (if symbols available)
0: kd> .cxr poi(poi(@$teb+0x20)+FiberContext_offset)  ; switch to fiber's saved CONTEXT
0: kd> k                                              ; then view that fiber's call stack
0: kd> ~* k                                           ; all threads (shows only current fiber each)
```

**User-mode** (from debugger or code):
```c
GetCurrentFiber()       // reads TEB.NtTib.FiberData directly, no syscall
IsThreadAFiber()        // returns FiberData != NULL
GetFiberData()          // reads _FIBER.Parameter
```

---

## 28. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | What's a fiber | Cooperative execution unit; shares OS thread; own stack + CONTEXT + FLS |
| 2 | Lifecycle | `ConvertThreadToFiber` → `CreateFiber` → `SwitchToFiber` → `DeleteFiber` |
| 3 | When fibers help | Coroutines, game engines, M:N scheduling, SQL Server fiber mode |
| 4 | Pitfalls overview | Blocking blocks all, TLS not per-fiber, exceptions not fiber-aware |
| 5 | FLS | `FlsAlloc`/`FlsSetValue`/`FlsGetValue` — per-fiber storage (vs TLS = per-thread) |
| 6 | Internals | `SwitchToFiber` = pure user-mode, updates TEB.NtTib fields, no syscall |
| 7 | Alternatives table | Thread ~1–5µs, Fiber ~50ns, Coroutine ~10ns, Threadpool, IOCP |
| 8 | C++20 coroutines | `co_await`/`co_yield` — compile-time, recommended for new code |
| 9 | APIs | 9 APIs: Convert, Create, Delete, Switch, Get, Is, FLS×4 |
| 10 | `fibers_demo.cpp` | 2-fiber demo: same TID, different stack ranges, `GetCurrentFiber` = no syscall |
| 11 | `_FIBER` layout | Parameter, ExceptionList, StackBase/Limit, FiberContext (~1232B), FlsData |
| 12 | `SwitchToFiber` asm | `RtlSwapFiberContext`: save nonvolatiles + XSAVE → swap TEB → XRSTOR + load + jmp |
| 13 | FLS machinery | Process-wide bitmap, 128-slot blocks, callbacks on DeleteFiber, NOT on FlsFree |
| 14 | Cooperative scheduler | Round-robin N fibers on 1 thread; breaks on blocking I/O → use IOCP |
| 15 | Pitfalls (8) | Return=crash, block=all, TLS shared, SEH per-fiber, debugger blind, guard pages, memory, no multi-LP |
| 16 | FAQ (6) | Why rare, fiber vs coroutine speed, mix threads, no priority/affinity, stack size, UMS relation |
| 17 | `fls_demo.cpp` | TLS clobbers across fibers, FLS correctly per-fiber, FlsCleanup fires on DeleteFiber |
| 18 | Detection (4) | Stack pivot, anti-debug, FLS callback hijack, low-switch high-cycle evasion |
| 19 | Versions (9) | XP→Vista FPU flag, Win 7 default save, Win 8 UMS, 24H2 UMS removed |
| 20 | Stack management | Reserve/commit/guard per fiber; `CreateFiberEx(4K, 64K)` for thousands |
| 21 | Generator example | `yield_value` protocol: consumer ↔ generator via `SwitchToFiber` |
| 22 | FLS callback timing | DeleteFiber=yes, thread exit=current fiber only, FlsFree=no |
| 23 | Fibers in 2025 | Pure-C, deep stacks, legacy engines, Boost.Context backend |
| 24 | Fiber flags | `FIBER_FLAG_FLOAT_SWITCH` — only flag, no-op on Vista+ (always saves FPU) |

![SwitchToFiber Internals](assets/Lesson-08-switchtofiber-internals.svg)

![Detection, Pitfalls & Versions](assets/Lesson-08-detection-pitfalls-versions.svg)
