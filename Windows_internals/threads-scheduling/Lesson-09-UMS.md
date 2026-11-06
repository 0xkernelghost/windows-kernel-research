# Lesson 09 — UMS (User-Mode Scheduling — Historical)

> **Module 3 — Threads & Scheduling**
> Understand the UMS model — a hybrid between OS threads and fibers introduced in Win 7 x64, used briefly by Concrt/PPL, and now deprecated. Know its concepts because they recur in modern systems.

---

## 1. The Problem UMS Solved

- **OS threads** are preemptive but expensive to context-switch.
- **Fibers** are cheap but blocking syscall blocks the whole thread, killing parallelism.

**UMS combines both:**

- **UMS Worker threads** — actual OS threads that execute work.
- **UMS Scheduler thread** — your custom user-mode scheduler that decides which worker runs next.
- When a worker **blocks in a syscall**, the kernel returns the thread to the scheduler's "**completion list**" instead of suspending it OS-style.
- The scheduler picks another worker to run, in user-mode (**no syscall overhead**).

Result: **M workers : N OS threads** ratio, with cheap user-mode switching when possible.

---

## 2. Lifecycle

```c
// Create completion list:
PUMS_COMPLETION_LIST list;
CreateUmsCompletionList(&list);

// Create scheduler thread:
UMS_SCHEDULER_STARTUP_INFO ssi = { 0 };
ssi.UmsVersion = UMS_VERSION;
ssi.CompletionList = list;
ssi.SchedulerProc = MyScheduler;
EnterUmsSchedulingMode(&ssi);   // current thread becomes scheduler

// In MyScheduler:
PUMS_CONTEXT worker = NULL;
DequeueUmsCompletionListItems(list, INFINITE, &worker);
ExecuteUmsThread(worker);   // runs the worker until it blocks/yields

// Inside the worker:
UmsThreadYield(NULL);   // returns control to scheduler
```

---

## 3. Concepts

| Concept | Role |
|---------|------|
| **UMS Worker** | OS thread set to UMS mode. Runs work. |
| **UMS Scheduler** | Thread that decides which worker runs (custom code). |
| **Completion List** | Queue where blocked workers land. |
| **ExecuteUmsThread** | Switch CPU to a chosen worker. |
| **UmsThreadYield** | Worker yields back to scheduler. |

---

## 4. Why Deprecated

- API is complex, debugging hard.
- Few users (Microsoft Concrt/PPL was the main one).
- Modern alternatives: C++20 coroutines + thread pools, Go-style runtimes, Java Loom virtual threads.
- In **Win 11 24H2+, UMS is removed**.

The removal was not just a deprecation marker — the kernel-side support (`KiUmsCallEntry`, `NtUmsThreadYield`, the `_UMS_CONTROL_BLOCK` carried inside `_KTHREAD.UmsContext`, and the trap-flag-driven scheduler bounce) was **deleted from ntoskrnl**. As a result, the exported `kernel32!EnterUmsSchedulingMode` and friends are either still present but return `STATUS_NOT_SUPPORTED` from the underlying syscall, or have been removed from the export table entirely depending on build.

The right way to probe for UMS availability today is to resolve the entry point dynamically with `LoadLibrary`/`GetProcAddress`. If the symbol exists at all, try a no-op call and inspect `GetLastError`/the returned status — anything other than success means UMS is gone on this kernel. Hardcoding a link-time import would either fail at process startup or succeed silently and then break at first use.

---

## 5. Conceptual Relevance Today

UMS pioneered the **M:N scheduling** idea on Windows. Today similar in:

- **Go runtime** — goroutines on top of OS threads.
- **Java 21 Virtual Threads (Loom)** — same.
- **Linux M:N pthreads** experiments.
- **C# async/await** — task-based on top of threadpool.

The lesson: **cooperative + preemptive hybrids are powerful but require careful API design to be usable**.

---

## 6. API Reference (Deprecated — Historical)

| API | Purpose |
|-----|---------|
| `EnterUmsSchedulingMode` | Promote thread to UMS scheduler |
| `CreateUmsThreadContext` | Allocate worker context |
| `CreateUmsCompletionList` | Queue for blocked workers |
| `DequeueUmsCompletionListItems` | Pull from queue |
| `ExecuteUmsThread` | Switch to worker |
| `UmsThreadYield` | Yield back |
| `GetUmsCompletionListEvent` | Event when list non-empty |
| `DeleteUmsThreadContext` | Free |
| `DeleteUmsCompletionList` | Free |

---

## 7. Code in Practice — `ums_probe.cpp`

Since UMS is gone in 24H2 and unreliable everywhere else, the only safe way to interact with it is detection. The snippet `LoadLibrary`s `kernel32.dll` (already loaded — `LoadLibrary` increments its refcount and hands back the existing module), resolves the UMS entry points with `GetProcAddress`, and reports which ones are present. On a 23H2 kernel you typically see all of them; on 24H2 they may resolve but fail at runtime, or be missing entirely.

```cpp
// cl /W4 /EHsc ums_probe.cpp
#include <windows.h>
#include <stdio.h>

static void Probe(HMODULE m, const char* name) {
    FARPROC p = GetProcAddress(m, name);
    printf("  %-32s = %p\n", name, (void*)p);
}

int main(void) {
    HMODULE k32 = LoadLibraryW(L"kernel32.dll");
    if (!k32) { printf("LoadLibrary failed=%lu\n", GetLastError()); return 1; }
    printf("kernel32.dll = %p\n", (void*)k32);

    Probe(k32, "EnterUmsSchedulingMode");
    Probe(k32, "ExecuteUmsThread");
    Probe(k32, "UmsThreadYield");
    Probe(k32, "CreateUmsThreadContext");
    Probe(k32, "CreateUmsCompletionList");
    Probe(k32, "DequeueUmsCompletionListItems");
    Probe(k32, "GetUmsCompletionListEvent");
    Probe(k32, "DeleteUmsThreadContext");
    Probe(k32, "DeleteUmsCompletionList");

    // Compare against an always-present function, so a NULL above is
    // unambiguously a UMS-specific removal, not a broken module handle.
    Probe(k32, "CreateThread");

    FreeLibrary(k32);
    return 0;
}
```

---

## 8. `ums_probe.cpp` Behaviour

`LoadLibrary` is the dynamic-loading entry point — it returns an `HMODULE` for the named DLL (mapping it first if not yet loaded). `GetProcAddress` walks the export directory of that module by name and returns the function pointer, or NULL if the name is not exported. On a current 23H2 system every UMS probe resolves to a non-NULL address; on 24H2 expect at least `EnterUmsSchedulingMode` to be NULL while `CreateThread` is still present.

---

## 9. Kernel-Side Machinery (Win 7 — 23H2)

UMS was not a pure user-mode trick. The kernel had to know about it for one reason: when a UMS worker enters a blocking syscall, the dispatcher must transparently switch the CPU off that worker and onto its associated scheduler thread, without taking the worker out of the per-process ready-queue infrastructure. That cooperation was implemented through three pieces of state in the kernel:

| Structure | Where It Lived | Purpose |
|-----------|---------------|---------|
| `_UMS_CONTROL_BLOCK` | Allocated in pool, pointer cached in `_KTHREAD.UmsContext` (offset varies per build, ~0x368 on Win 10 1903 x64) | Per-worker state: completion list pointer, parking event, last `_KTRAP_FRAME` snapshot, fast-context-switch flag. |
| `_KUMS_CONTEXT_HEADER` | First field of the worker's TEB extension area (`TEB+0x1788` on Win 7, shifted later) | User-visible portion exposed via `GetCurrentUmsThread()`. Holds the public `UmsContext` handle and worker state bits. |
| **Completion list** | Pool-allocated linked list of `_KUMS_CONTEXT_HEADER` pointers | Singly-linked, drained by `DequeueUmsCompletionListItems`. Synchronized with a `KEVENT` for the "data available" wake. |

When a UMS worker called a syscall that would block (e.g., `NtWaitForSingleObject`, `NtReadFile` synchronous), the dispatcher's wait path checked `_KTHREAD.UmsContext` in `KiCommitThreadWait`. If non-NULL, instead of leaving the worker in the `WaitListHead` chain of the waited-upon dispatcher object, the kernel:

1. Captured the worker's current trap frame into the `_UMS_CONTROL_BLOCK`.
2. Pushed the worker onto the completion list.
3. Set the completion-list `KEVENT`.
4. Reloaded the scheduler thread's context via `KiSwapContext` — a normal context switch from the kernel's point of view, but transparent to the worker.

When the scheduler later called `ExecuteUmsThread(workerCtx)`, the inverse happened: `NtUmsThreadYield` (issued by the scheduler) set up a synthetic return path, the kernel rebuilt the worker's trap frame from the saved snapshot, and `iretq` returned to the worker exactly where it had paused. From the worker's perspective, the syscall simply "took a long time" — the same illusion `_KTHREAD.WaitListHead`-driven waits provide for normal threads, but with a user-mode scheduler in the middle.

`KiUmsCallEntry` was the central syscall dispatcher addition. It sat at the front of every syscall path on Win 7 x64 (`KiSystemCall64` → check UMS bit → if set jump to `KiUmsCallEntry`). The bit it checked lived in `_KTHREAD.MiscFlags` (`KTHREAD_UMS_SCHEDULER_THREAD` or `KTHREAD_UMS_WORKER_THREAD`). The branch cost was negligible (one bit test), but the audit trail it left — and the testing burden across 10+ years of dispatcher rewrites — was what finally killed the feature.

---

## 10. What 24H2 Actually Removed

In `ntoskrnl.exe` for Windows 11 24H2 (build 26100+) and Server 2025, the following are gone:

- `KiUmsCallEntry`, `KiUmsCallEntryReturn`, `KiUmsExceptionEntry`
- `NtUmsThreadYield`, `NtCreateUserProcessUms`, `NtSetInformationThread(ThreadUmsInformation)` (the IC class itself is still defined but returns `STATUS_NOT_SUPPORTED`)
- The `UmsContext` field in `_KTHREAD` is reused or removed depending on the build (verify with `dt nt!_KTHREAD` against the symbol package)
- `KTHREAD_UMS_SCHEDULER_THREAD` and `KTHREAD_UMS_WORKER_THREAD` bits in `_KTHREAD.MiscFlags`

In `kernel32.dll` for 24H2, the exports may or may not remain depending on the SDK manifest. When present, they uniformly fail with `ERROR_NOT_SUPPORTED` (1296) or `ERROR_CALL_NOT_IMPLEMENTED` (120). Code that link-time-imports them will load on 24H2 (the symbol is still in the IAT) but every call fails — which is the worst case, because the failure is silent unless you check `GetLastError`.

---

## 11. Why M:N Scheduling Is Hard on Windows

Looking back at UMS's failure helps explain why Go's goroutines and Java's Project Loom virtual threads succeed where UMS did not:

1. **Blocking surface area**. On Linux, the syscalls that block are well-known and concentrated (`futex`, `epoll`, `read`/`write` on file descriptors). Go intercepts those at the runtime level — `netpoll` parks goroutines on `epoll`, `runtime.entersyscall` marks the M as "in syscall" so the P (logical processor) can be stolen by another M. On Windows, blocking calls are everywhere and reach into `win32k.sys`, RPC, COM apartments, etc. — many of them with non-obvious side effects (alertable waits, queued APCs, message-pump semantics). UMS tried to cover all of this and the corner cases overwhelmed the design.

2. **The COM/STA threading model**. A thread that enters a Single-Threaded Apartment must service window messages — switching that thread out via UMS and not delivering messages causes deadlocks. A user-mode scheduler with no awareness of `CoInitialize` STA state cannot safely run COM code, which by Vista's era was already most enterprise code.

3. **Debugging**. Tools like WinDbg/`!process`/`!threads` had no model of UMS workers. They saw scheduler threads and worker threads as siblings with no parent/child relationship, with confusing stacks (the worker stack ends in a synthetic frame that has no return RIP into kernel code), and call-stack symbolication broke.

4. **Per-thread state synchronization**. Win32 TLS, FLS, CRT thread-locals, structured exception handler chains — all of them are anchored on the OS thread, not the worker. If your scheduler ran two workers on the same OS thread in succession, all of that state contaminated across workers. UMS made workers their own OS threads to dodge this, which then reintroduced full thread costs that fibers had avoided.

Go's runtime accepts the cost of having an entire managed runtime to mediate these issues. UMS tried to be a thin facility on top of Win32, and couldn't.

---

## 12. Where UMS State Still Leaks into the Present

Even on builds where UMS is "gone," fragments survive:

- The Concurrency Runtime headers (`<concrt.h>`, `<concrtrm.h>`) still reference `IUMSScheduler*` interfaces. The implementations in `concrt140.dll` ignore the UMS path and fall back to thread-pool workers.
- `_TEB.UmsThreadInfo` may still be a non-zero offset in the public symbol PDBs even though the field is unused.
- Some Microsoft documentation pages on Learn still describe UMS with no deprecation banner — verify against current SDK headers (`winbase.h` is the source of truth: if `UmsContext` is missing from the relevant prototypes, the OS doesn't have it).
- The `Microsoft-Windows-Kernel-Process` ETW provider has retired the UMS-related event IDs (those previously fired on `KiUmsCallEntry`). Detection rules that triggered on those event IDs should be removed.

---

## 13. Code in Practice — Detecting UMS Availability Robustly (`ums_runtime_probe.cpp`)

Pure `GetProcAddress` probing is necessary but not sufficient — on some 24H2 SDKs the export survives. The robust check is to attempt the simplest UMS call that has no side effects, observe the result, and clean up if anything was allocated.

```cpp
// cl /W4 /EHsc ums_runtime_probe.cpp
#include <windows.h>
#include <stdio.h>

typedef BOOL (WINAPI *PFN_CreateUmsCompletionList)(PUMS_COMPLETION_LIST*);
typedef BOOL (WINAPI *PFN_DeleteUmsCompletionList)(PUMS_COMPLETION_LIST);

enum UmsStatus {
    UMS_FULLY_SUPPORTED,   // exports exist and a create/delete cycle succeeds
    UMS_EXPORTS_ONLY,      // GetProcAddress works but create fails
    UMS_REMOVED            // export missing entirely
};

static enum UmsStatus DetectUms(void) {
    HMODULE k32 = GetModuleHandleW(L"kernel32.dll");
    if (!k32) return UMS_REMOVED;

    PFN_CreateUmsCompletionList pCreate =
        (PFN_CreateUmsCompletionList)GetProcAddress(k32, "CreateUmsCompletionList");
    PFN_DeleteUmsCompletionList pDelete =
        (PFN_DeleteUmsCompletionList)GetProcAddress(k32, "DeleteUmsCompletionList");

    if (!pCreate || !pDelete) return UMS_REMOVED;

    PUMS_COMPLETION_LIST list = NULL;
    SetLastError(0);
    BOOL ok = pCreate(&list);
    DWORD err = GetLastError();

    if (ok && list) {
        pDelete(list);   // clean up on the success path
        return UMS_FULLY_SUPPORTED;
    }

    printf("CreateUmsCompletionList failed: err=%lu (%s)\n",
           err,
           err == ERROR_NOT_SUPPORTED ? "NOT_SUPPORTED — UMS stub kernel" :
           err == ERROR_CALL_NOT_IMPLEMENTED ? "CALL_NOT_IMPLEMENTED" :
           "other");
    return UMS_EXPORTS_ONLY;
}

int main(void) {
    enum UmsStatus s = DetectUms();
    const char* label = s == UMS_FULLY_SUPPORTED ? "FULLY_SUPPORTED"
                      : s == UMS_EXPORTS_ONLY    ? "EXPORTS_ONLY (stub kernel)"
                                                 : "REMOVED";
    printf("UMS status on this host: %s\n", label);
    return 0;
}
```

This tells you which of three states the host is in. On Server 2022 / Win 11 23H2 you get `FULLY_SUPPORTED`. On Win 11 24H2 you get either `EXPORTS_ONLY` (the syscall returns `STATUS_NOT_SUPPORTED`) or `REMOVED`. Detection rules that assume UMS is gone everywhere are wrong; rules that assume it's everywhere are also wrong.

---

## 14. Worked Example — What Concrt/PPL Did

Concurrency Runtime's `Concrt::IUMSScheduler` implementation was the only nontrivial UMS consumer Microsoft ever shipped. Its shape was roughly:

1. **Bootstrap**. `concrt140!CSchedulerBase::Initialize` allocated a completion list, called `EnterUmsSchedulingMode`, and the calling thread became the scheduler.
2. **Worker pool**. For each logical processor, allocate a worker context via `CreateUmsThreadContext`, set up a thread with `CreateRemoteThreadEx(GetCurrentProcess(), ..., PROC_THREAD_ATTRIBUTE_UMS_THREAD, &workerCtx, ...)`. The new OS thread was created suspended and immediately attached to UMS.
3. **Scheduler loop**. Pull from completion list with `DequeueUmsCompletionListItems(list, INFINITE, &worker)`. If worker arrived because a previous syscall completed, resume it with `ExecuteUmsThread(worker)`. If completion list was empty for too long, steal from a sibling scheduler's local queue (one scheduler per LP in Concrt).
4. **User work**. Each PPL `task<T>` continuation eventually called `Concrt::Yield()`, which lowered into `UmsThreadYield(NULL)` if the current OS thread was a UMS worker.

The system never delivered a clean 2× speedup over a vanilla thread-pool, the corner cases (COM apartments, alertable waits, structured exceptions) were endless, and by Win 8 Microsoft was already pivoting to a managed concurrency story.

---

## 15. Modern Equivalents — What to Use Today

| Need | Modern API |
|------|-----------|
| Cheap cooperative tasks | C++20 `std::coroutine` / WIL `co_await` / Concrt `task` (still usable, just no UMS underneath) |
| M:N parallel work | Thread Pool API (`CreateThreadpoolWork`/`SubmitThreadpoolWork`) — kernel manages thread count |
| Async IO | IOCP + `CreateThreadpoolIo` — same scheduler-decoupled model UMS aimed at |
| File/network polling | `BindIoCompletionCallback` (legacy) or IORING (Win 11 22000+) |
| Cross-thread continuation | `_beginthreadex` + `QueueUserAPC` for one-shots; thread-pool for steady-state |

The conceptual lesson is preserved: **decouple work units from OS threads**. The implementation lesson is also preserved: **do it in the kernel-managed thread pool, not a user-mode scheduler with custom kernel hooks**.

---

## 16. Pitfalls

1. **Linking against UMS imports on a 24H2-target binary**. The linker resolves the IAT, the process loads, the first UMS call returns NULL or `STATUS_NOT_SUPPORTED`. Always dynamic-resolve.

2. **Assuming `IsThreadAFiber` reports UMS**. It does not. Fibers and UMS workers are distinct. The check for UMS is `GetCurrentUmsThread() != NULL` (and that function itself can be missing — wrap in a `GetProcAddress` probe).

3. **Mixing fibers and UMS in the same process**. Officially undefined behavior; in practice the fiber data on a UMS worker becomes stale when the worker is migrated.

4. **Relying on `_TEB.UmsThreadInfo` for detection**. The field offset has drifted across builds. Use the public API surface.

5. **Old EDR rules**. Some early-2010s detection rules looked for `KiUmsCallEntry` in stack traces as a marker of certain malicious schedulers. Those events never fire on 24H2 — rules anchored on UMS-specific ETW events should be retired.

6. **Code review red flag**. Any new code that calls `EnterUmsSchedulingMode` in 2024+ should be rewritten before merging — the API has no future.

7. **Performance regression on migration**. Some workloads built on the assumption of UMS scheduling have a measurable regression on 24H2 because the thread-pool fallback in concrt is heavier per-task. Profile before/after.

---

## 17. FAQ

**Q: Is there a way to bring back UMS for a single legacy app?**
No. The kernel-side support is gone — there is no boot flag, registry key, or compatibility shim that re-enables it. Recompile against the thread pool.

**Q: Did UMS ever work on 32-bit Windows?**
No. UMS was **x64-only** from inception (Win 7). Same reason ARM64 never grew it: too tied to the x64 trap-frame layout.

**Q: Were there security vulns specific to UMS?**
Yes — there were research findings around `_UMS_CONTROL_BLOCK` lifetime bugs (use-after-free if the worker exited while a scheduler held a stale `PUMS_CONTEXT`). The removal cleared the entire surface.

**Q: Do Pico processes (WSL1) use UMS?**
No. Pico processes use a completely different model (`PsRegisterPicoProvider`) where the driver provides syscall dispatch. They are unrelated.

**Q: What about ARM64EC — does it have UMS?**
No. ARM64EC inherits the modern Windows scheduling model only.

---

## 18. Comparison Table — Fiber, UMS Worker, OS Thread

| Aspect | Fiber | UMS Worker (≤23H2) | OS Thread |
|--------|-------|---------------------|-----------|
| Kernel cost per switch | 0 (pure user-mode `SwitchToFiber`) | 1 syscall + dispatcher work via `KiUmsCallEntry` | Full `KiSwapContext` + IRQL change + dispatcher decision |
| TLS isolation | Shared with thread | Shared with worker's underlying OS thread | Native per-thread |
| FLS support | Yes (`FlsAlloc`) | Yes via the underlying thread's FLS slots | Yes (but FLS exists primarily for fibers) |
| Blocks the whole carrier on syscall? | Yes | No (other workers run) | No (it's the unit of scheduling) |
| Debuggable in WinDbg | Partially (`!fiber` extension) | Poorly | Yes |
| Available on ARM64 | Yes | No (x64 only) | Yes |
| Available on 24H2 | Yes | No (removed) | Yes |
| Recommended for new code | No (use `co_await`/coroutines) | No (removed) | Yes (via thread pool) |

---

## 19. Code in Practice — Variant B (`ums_demo.cpp`)

If you're running on 23H2 or earlier and want to see UMS work end-to-end before the feature dies, here is a minimal correct scheduler. It creates two workers, runs them round-robin, and exits after each prints a message. Do not ship this — it's a museum piece.

```cpp
// cl /W4 /EHsc ums_demo.cpp
// NOTE: Will not run on Windows 11 24H2 or Server 2025. Lab only.
#include <windows.h>
#include <stdio.h>

static PUMS_COMPLETION_LIST g_list;

static DWORD WINAPI Worker(LPVOID arg) {
    int id = (int)(INT_PTR)arg;
    for (int i = 0; i < 3; ++i) {
        printf("[worker %d] tick %d (tid=%lu)\n", id, i, GetCurrentThreadId());
        Sleep(50);   // blocking syscall — exits UMS scheduler via completion list
    }
    return 0;
}

static void __stdcall SchedulerProc(RTL_UMS_SCHEDULER_REASON reason,
                                    ULONG_PTR activationPayload,
                                    PVOID schedulerParam) {
    (void)activationPayload; (void)schedulerParam;
    if (reason == UmsSchedulerStartup)
        printf("[sched] startup\n");

    for (;;) {
        PUMS_CONTEXT next = NULL;
        if (!DequeueUmsCompletionListItems(g_list, INFINITE, &next))
            return;
        for (PUMS_CONTEXT w = next; w; w = GetNextUmsListItem(w)) {
            BOOLEAN terminated = FALSE;
            ULONG sz = sizeof(terminated);
            QueryUmsThreadInformation(w, UmsThreadIsTerminated,
                                      &terminated, sz, NULL);
            if (terminated) {
                DeleteUmsThreadContext(w);
                continue;
            }
            ExecuteUmsThread(w);   // returns when worker blocks/exits
        }
    }
}

int main(void) {
    if (!CreateUmsCompletionList(&g_list)) {
        printf("UMS unavailable: %lu\n", GetLastError());
        return 1;
    }

    PUMS_CONTEXT w1 = NULL, w2 = NULL;
    CreateUmsThreadContext(&w1);
    CreateUmsThreadContext(&w2);

    SIZE_T attrSz = 0;
    InitializeProcThreadAttributeList(NULL, 1, 0, &attrSz);
    LPPROC_THREAD_ATTRIBUTE_LIST attrs =
        (LPPROC_THREAD_ATTRIBUTE_LIST)malloc(attrSz);
    InitializeProcThreadAttributeList(attrs, 1, 0, &attrSz);

    UMS_CREATE_THREAD_ATTRIBUTES uts = { UMS_VERSION, w1, g_list };
    UpdateProcThreadAttribute(attrs, 0, PROC_THREAD_ATTRIBUTE_UMS_THREAD,
                              &uts, sizeof(uts), NULL, NULL);
    CreateRemoteThreadEx(GetCurrentProcess(), NULL, 0,
                         Worker, (LPVOID)1, 0, attrs, NULL);

    uts.UmsContext = w2;
    UpdateProcThreadAttribute(attrs, 0, PROC_THREAD_ATTRIBUTE_UMS_THREAD,
                              &uts, sizeof(uts), NULL, NULL);
    CreateRemoteThreadEx(GetCurrentProcess(), NULL, 0,
                         Worker, (LPVOID)2, 0, attrs, NULL);

    UMS_SCHEDULER_STARTUP_INFO ssi = { 0 };
    ssi.UmsVersion = UMS_VERSION;
    ssi.CompletionList = g_list;
    ssi.SchedulerProc = SchedulerProc;
    EnterUmsSchedulingMode(&ssi);   // never returns until all workers exit

    DeleteProcThreadAttributeList(attrs);
    free(attrs);
    DeleteUmsCompletionList(g_list);
    return 0;
}
```

---

## 20. `ums_demo.cpp` Observations

What to observe when this runs on a 23H2 host:

- Both workers print interleaved output, but only one runs at a time (UMS is M:1 in this skeleton — the calling thread is the only scheduler).
- The thread IDs of the two workers **differ** — UMS workers are real OS threads under the hood.
- `Sleep(50)` triggers the scheduler bounce. If you replace it with a CPU-only loop, the workers never yield and you see only worker 1 finish before worker 2 starts.

---

## 21. Glossary Note

The "concepts" table above (§3) contains terms unique to UMS — they are not duplicated in the course-wide vocabulary because the surface area is dead. Treat the names as **historical artifacts**.

---

## 22. Timeline of UMS in Windows

| Year | Build | Event |
|------|-------|-------|
| 2009 | Win 7 / Server 2008 R2 | UMS introduced; kernel32 exports + `KiUmsCallEntry` shipped |
| 2010 | Win 7 SP1 | Bug fixes around scheduler-exit cleanup; no API changes |
| 2012 | Win 8 / Server 2012 | UMS unchanged; Concrt extended to use it where present |
| 2015 | Win 10 1507 | Documentation flagged Concrt's use as the canonical example |
| 2018 | Win 10 1809 / Server 2019 | Internal review identifies UMS as a long-tail maintenance burden |
| 2021 | Win 11 21H2 | No deprecation marker yet; API still functional |
| 2023 | Win 11 23H2 / Server 2022 | Last build with full UMS support |
| 2024 | Win 11 24H2 / Server 2025 | `KiUmsCallEntry` removed; syscalls return `STATUS_NOT_SUPPORTED` |

---

## 23. Build-to-Build Offset Notes

These offsets are not stable contract — they're recorded here so that someone reading an old crash dump can locate UMS state. Always verify against the matching PDB:

| Build | `_KTHREAD.UmsContext` | `_TEB.UmsThreadInfo` | Notes |
|-------|----------------------|---------------------|-------|
| Win 7 SP1 x64 | 0x4D0 | 0x1788 | Original layout |
| Win 8.1 x64 | 0x550 | 0x17A0 | KTHREAD growth |
| Win 10 1607 x64 | 0x668 | 0x1810 | Major KTHREAD restructuring |
| Win 10 1903 x64 | 0x368 (moved into union) | 0x1838 | Shuffled into MiscFlags-adjacent area |
| Win 10 21H2 x64 | 0x368 | 0x1838 | Stable |
| Win 11 23H2 x64 | 0x370 | 0x1838 | Minor drift |
| Win 11 24H2 x64 | (removed) | (reused / removed) | UMS gone |

Read the offset from the kernel PDB with WinDbg `dt nt!_KTHREAD UmsContext` and `dt ntdll!_TEB UmsThreadInfo`. Do not hardcode.

---

## 24. Detection — What to Look For in Legacy Dumps

If you inherit a 23H2-or-earlier crash dump and want to know whether the involved process was using UMS, the cheapest test is:

```
0: kd> dx -r1 Debugger.Sessions.First().Processes.Where(p => p.Name == "concrt_demo.exe").First().Threads.Select(t => @"TID=" + t.Id.ToString() + " UmsContext=" + @$ctx = (nt!_KTHREAD*)t.KernelObject; @$ctx->UmsContext.ToString())
```

Any thread with a non-NULL `UmsContext` is either a UMS scheduler or worker. Use `dt nt!_UMS_CONTROL_BLOCK <addr>` to inspect — the `Flags` bitfield discriminates scheduler vs worker.

---

## 25. Final Closing Notes

UMS was the last major attempt by Microsoft to push scheduling responsibility into user-mode within Win32. Subsequent efforts (Task Parallel Library, async/await, virtual threads) all moved in the opposite direction — pushing more responsibility into the **runtime** rather than into the OS surface. The fact that the kernel work, the API surface, and the only major consumer (Concrt) all simultaneously decayed is a coherent story: when the customer base never grew past one product, the maintenance debt eventually closed the feature out.

For someone reading this lesson in 2026+, the practical takeaway is short: **never call any UMS function in new code**. The conceptual takeaway is longer: the same engineering tensions (cooperative vs preemptive, fast switch vs syscall transparency, debugger support, exception safety) recur in every M:N runtime you'll touch — Go, Java Loom, the C++ executors proposal, Rust async — and knowing how UMS hit each constraint helps you read those modern designs with sharper eyes.

---

## 26. Code in Practice — Minimal UMS Self-Test (`ums_self_test.cpp`)

```cpp
// cl /W4 /EHsc ums_self_test.cpp
#include <windows.h>
#include <stdio.h>

typedef PUMS_CONTEXT (WINAPI *PFN_GetCurrentUmsThread)(void);

int main(void) {
    HMODULE k32 = GetModuleHandleW(L"kernel32.dll");
    PFN_GetCurrentUmsThread p =
        (PFN_GetCurrentUmsThread)GetProcAddress(k32, "GetCurrentUmsThread");
    if (!p) { printf("GetCurrentUmsThread missing — UMS removed\n"); return 0; }
    PUMS_CONTEXT ctx = p();
    printf("UmsContext for tid=%lu: %p (%s)\n",
           GetCurrentThreadId(), (void*)ctx,
           ctx ? "thread is a UMS worker" : "not a UMS worker");
    return 0;
}
```

The output cleanly distinguishes three states: API missing (24H2), API present but returns NULL (normal thread on supported OS), API present and returns non-NULL (you're inside a UMS worker — rare).

---

## 27. Bonus — WinDbg Commands for UMS

```
0: kd> dt nt!_KTHREAD @$thread UmsContext                ; non-NULL = UMS thread
0: kd> dt nt!_KTHREAD @$thread MiscFlags                 ; check UMS bits
0: kd> dt nt!_UMS_CONTROL_BLOCK <addr>                   ; inspect UMS state
0: kd> dt ntdll!_TEB @$teb UmsThreadInfo                 ; TEB-side UMS info
0: kd> !process 0 17                                     ; full process dump (shows all threads)
0: kd> x nt!KiUmsCallEntry                               ; present on ≤23H2, gone on 24H2
0: kd> x kernel32!EnterUmsSchedulingMode                 ; export check
0: kd> dx Debugger.Sessions.First().Processes             ; LINQ for UMS detection
```

---

## 28. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | Problem UMS solved | OS threads expensive, fibers can't block; UMS = hybrid M:N |
| 2 | Lifecycle | `CreateUmsCompletionList` → `EnterUmsSchedulingMode` → `ExecuteUmsThread` → `UmsThreadYield` |
| 3 | Concepts | 5 terms: Worker, Scheduler, Completion List, ExecuteUmsThread, UmsThreadYield |
| 4 | Why deprecated | Complex API, few users (only Concrt), modern alternatives better |
| 5 | 24H2 removal | `KiUmsCallEntry` deleted from ntoskrnl, syscalls return `STATUS_NOT_SUPPORTED` |
| 6 | Conceptual relevance | M:N pioneered on Windows → Go, Java Loom, C# async/await |
| 7 | API reference | 9 APIs (all deprecated) |
| 8 | `ums_probe.cpp` | `GetProcAddress` to detect UMS exports |
| 9 | Kernel machinery | `_UMS_CONTROL_BLOCK` + `_KUMS_CONTEXT_HEADER` + completion list |
| 10 | What 24H2 removed | `KiUmsCallEntry`, `NtUmsThreadYield`, `_KTHREAD.UmsContext`, MiscFlags bits |
| 11 | Why M:N hard on Windows | Blocking surface, COM/STA, debugging, per-thread state |
| 12 | UMS state leaks | `<concrt.h>` interfaces, `_TEB.UmsThreadInfo`, retired ETW events |
| 13 | `ums_runtime_probe.cpp` | Robust 3-state detection: FULLY_SUPPORTED / EXPORTS_ONLY / REMOVED |
| 14 | Concrt/PPL | Only major consumer; 4-step pattern; never delivered 2× speedup |
| 15 | Modern equivalents | Thread Pool, IOCP, C++20 coroutines, IORING |
| 16 | Pitfalls | 7 items: IAT link, `IsThreadAFiber` ≠ UMS, fiber mixing, EDR rules, perf regression |
| 17 | FAQ | 5 Q&A: no bring-back, x64-only, security vulns, not WSL1, not ARM64EC |
| 18 | Comparison table | Fiber vs UMS vs Thread: 8 aspects |
| 19 | `ums_demo.cpp` | Museum-piece scheduler: 2 workers, round-robin, Sleep triggers bounce |
| 20 | Timeline | 8 entries: 2009 introduction → 2024 removal |
| 21 | Offset notes | 7 builds: `_KTHREAD.UmsContext` from 0x4D0 (Win 7) to removed (24H2) |
| 22 | Legacy dump detection | `dx` LINQ for non-NULL `UmsContext` |
| 23 | Closing notes | Never call UMS in new code; learn the M:N tensions for modern runtimes |
| 24 | `ums_self_test.cpp` | 3-state one-shot: API missing, NULL (normal), non-NULL (UMS worker) |

![UMS Architecture & Kernel](assets/Lesson-09-ums-architecture-kernel.svg)

![UMS Detection, Pitfalls & Timeline](assets/Lesson-09-ums-detection-pitfalls-timeline.svg)
