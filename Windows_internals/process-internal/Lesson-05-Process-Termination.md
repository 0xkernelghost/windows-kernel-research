# Lesson 05 — Process Termination

> **Goal**: understand the death of a process — `ExitProcess`, `TerminateProcess`, `NtTerminateProcess`, runtime cleanup, `DLL_PROCESS_DETACH`, FLS callbacks, `atexit`, and rundown protection.

---

## The Two Ways to Die

![Termination Call Graph](assets/Lesson-05-termination-call-graph.svg)

### Voluntary — ExitProcess

A thread calls `ExitProcess(code)`:

1. **CRT** runs `atexit()` handlers and global destructors.
2. **ntdll!RtlExitUserProcess**:
   - Terminates all other threads (`NtTerminateProcess(self, code)` essentially).
   - Calls `DllMain(DLL_PROCESS_DETACH)` of each loaded DLL in **reverse load order**.
3. **Kernel cleanup — PspProcessDelete**:
   - Rundown handle table (close every handle).
   - Notify `PsSetCreateProcessNotifyRoutineEx` callbacks (`Create=FALSE`).
   - Dereference `_EPROCESS` (refcount → 0 eventually frees it).

### Forced — TerminateProcess

Caller (other process, or self) calls `TerminateProcess(hProc, code)`:

- **No** `DllMain` DETACH calls. **No** FLS callbacks. **No** `atexit` handlers.
- `NtTerminateProcess` directly:
  - Signals the process dispatcher object → all waiters wake.
  - Terminates each thread.
  - Kernel cleanup.

`TerminateProcess(self, code)` is rude but legitimate when you want to avoid running cleanup code (e.g., faster exit, avoiding a crashing destructor).

---

## NtTerminateProcess Internals

Under the hood, `kernel32!TerminateProcess` does essentially `NtTerminateProcess(hProc, code)` after a `PROCESS_TERMINATE` access check. The interesting case is `NtTerminateProcess(NULL, code)` — passing `NULL` as the handle terminates the current process via a **fast-path** that doesn't even need a handle dereference, and that path is what `RtlExitUserProcess` uses internally after running DLL detach. Conversely, `NtTerminateProcess(hProc, code)` with a non-`NULL` handle and a non-current target calls `PspTerminateProcess` → which iterates `EPROCESS.ThreadListHead` calling `PsTerminateThreadByPointer` on each. Each thread then receives a special user-mode-APC-equivalent that unwinds at the first opportunity. If a thread is in a **non-alertable kernel wait** (e.g., stuck inside a busted file system filter), termination hangs — this is the classic "process won't die in Task Manager" symptom, and it's invisible to user-mode termination tools. The kernel will eventually wait on `EPROCESS.RundownProtect` forever.

### ExitStatus Divergence

A second nuance: the `ExitStatus` you pass to `NtTerminateProcess` ends up in two places — `EPROCESS.ExitStatus` (for `GetExitCodeProcess`) and as the wait-status of the process dispatcher object. But every thread's `ETHREAD.ExitStatus` is overwritten with `STATUS_PROCESS_IS_TERMINATING` (`0xC000010A`), **not** with your code. So `GetExitCodeThread(hThread, &code)` after a forced kill returns `0xC000010A`, while `GetExitCodeProcess(hProc, &code)` returns whatever you passed. EDR thread-exit telemetry often surfaces `0xC000010A` as a tell that a process was killed externally rather than exiting cleanly.

---

## Rundown Protection

![Rundown Protection State Machine](assets/Lesson-05-rundown-protection.svg)

`_EPROCESS.RundownProtect` is an `EX_RUNDOWN_REF`. It ensures that operations using the `EPROCESS` pointer can't run after the process is being torn down.

Drivers acquiring an `EPROCESS` for arbitrary work should use:

```c
if (ExAcquireRundownProtection(&proc->RundownProtect)) {
    // safe to use proc
    ExReleaseRundownProtection(&proc->RundownProtect);
}
```

Once `ExWaitForRundownProtectionRelease` is called by `PspProcessDelete`, no new acquires succeed.

### `_EX_RUNDOWN_REF` Structure

```c
typedef struct _EX_RUNDOWN_REF {
    union {
        ULONG_PTR Count;          // bit 0 = "active rundown", upper bits = ref count
        PVOID Ptr;                // when rundown is active, points to a wait block
    };
} EX_RUNDOWN_REF;
```

### States

| Count value | Meaning |
|---|---|
| `0` | No references, no rundown in progress |
| `2, 4, 6, …` | Each pair of bits = one outstanding reference (shifted by 1) |
| `1` (low bit set) | Rundown in progress; `ExAcquireRundownProtection` returns `FALSE` |

`ExAcquireRundownProtection` is essentially a `lock cmpxchg` loop that bumps the ref count if bit 0 is clear. `ExWaitForRundownProtectionRelease` sets bit 0 and blocks on a `KEVENT` embedded in a wait-block pointed to by `Ptr` until all outstanding refs drop. This is why a driver that holds a reference forever (e.g. by forgetting to call `ExReleaseRundownProtection` in an error path) makes the target process undeletable — tasklist keeps showing it as "Terminating" with `ETHREAD.State = Terminated` but `EPROCESS` still allocated.

---

## Timing of Cleanup

After `ExitProcess`/`TerminateProcess`:

1. All threads marked terminated.
2. Handles in handle table closed (each Object's `CloseProcedure` runs).
3. Memory mappings unmapped.
4. Critical resources (sockets, files, mutexes) freed.
5. Event log: **Event ID 4689** (Process Exit) on Security log if auditing enabled.
6. Sysmon **Event 5** (Process Terminated).

The actual `_EPROCESS` may persist briefly until refcount reaches 0 (other processes may still hold a handle to it).

---

## WaitForSingleObject on the Process Handle

The process is a dispatcher object — you can wait on its handle:

```c
WaitForSingleObject(hProc, INFINITE);
DWORD code;
GetExitCodeProcess(hProc, &code);
```

The process becomes **signaled** when it terminates.

---

## STILL_ACTIVE

`GetExitCodeProcess` returns `STILL_ACTIVE` (`0x103`) if process is still running. But beware: if the actual exit code **is** `0x103`, you can't tell. Use `WaitForSingleObject(hProc, 0) == WAIT_OBJECT_0` to disambiguate.

---

## FLS Callbacks

If you used `FlsAlloc(callback)`, the callback runs for each fiber's slot at thread/process exit (cleanup). Useful for cleaning per-fiber resources.

---

## DLL_PROCESS_DETACH Gotchas

When `DllMain(DLL_PROCESS_DETACH)` runs:

- Other threads have already been killed (in process exit case).
- The `lpReserved` parameter is **NON-NULL** → indicates "process exit", not `FreeLibrary`.
- **Don't** call `WaitForSingleObject` on threads (they're dead).
- **Don't** allocate from heap (heap may be in inconsistent state).
- **Don't** acquire locks (the holder may be dead).

This is why it's commonly said: "DllMain should do almost nothing".

---

## Critical Processes

If `_EPROCESS.Flags3.Critical = 1`, killing the process triggers bug check **CRITICAL_PROCESS_DIED** (`0xEF`). Set via:

```c
RtlSetProcessIsCritical(TRUE, NULL, FALSE);
```

OR via:

```c
NtSetInformationProcess(hProc, ProcessBreakOnTermination, &one, sizeof(one));
```

**CSRSS**, **smss**, **wininit**, **services**, **lsass** — all critical. Their death is unrecoverable.

---

## Self-Deletion of Binaries

A common red-team trick: a process needs to delete its own EXE on exit. `DeleteFile` fails because the EXE is mapped. Workarounds:

1. **Move-on-reboot** via `MoveFileEx(L"my.exe", NULL, MOVEFILE_DELAY_UNTIL_REBOOT)`.
2. **Hot self-delete** via `NtSetInformationFile(FileDispositionInformationEx)` with rename + delete-on-close (Win 10 1809+).
3. **Spawn a helper script** (`cmd /c ping ... & del my.exe`) that waits for the process to exit then deletes.

---

## Key APIs

| API | Use |
|---|---|
| `ExitProcess` | Voluntary exit |
| `TerminateProcess` | Force kill |
| `NtTerminateProcess` | Native equivalent |
| `OpenProcess(PROCESS_TERMINATE)` | Get handle to kill |
| `GetExitCodeProcess` | Read exit status |
| `RtlSetProcessIsCritical` | Mark critical |
| `_exit` / `exit` | CRT helpers |
| `abort` | Abnormal exit |
| `RaiseException(STATUS_ACCESS_VIOLATION)` | Exits via SEH |

---

## Code in Practice — kill_two_ways.cpp

The snippet below spawns a child, then demonstrates both flavors of termination side-by-side: a clean `ExitProcess`-style request via `WM_QUIT` simulation isn't available for console apps, so we use `GenerateConsoleCtrlEvent` for the soft path and `TerminateProcess` for the hard kill. After each, we read `GetExitCodeProcess` and `GetExitCodeThread` to expose the kernel's bookkeeping divergence.

```cpp
// cl /EHsc kill_two_ways.cpp
#include <windows.h>
#include <stdio.h>

static BOOL launch(const wchar_t* exe, PROCESS_INFORMATION* pi) {
    STARTUPINFOW si = { sizeof(si) };
    WCHAR cmd[MAX_PATH];
    wcsncpy_s(cmd, exe, _TRUNCATE);
    return CreateProcessW(NULL, cmd, NULL, NULL, FALSE,
        CREATE_NEW_CONSOLE, NULL, NULL, &si, pi);
}

static void report(const wchar_t* tag, HANDLE hProc, HANDLE hThread) {
    DWORD pcode = 0, tcode = 0;
    WaitForSingleObject(hProc, INFINITE);
    GetExitCodeProcess(hProc, &pcode);
    GetExitCodeThread(hThread, &tcode);
    wprintf(L"[%s] ExitCodeProcess=0x%08lX  ExitCodeThread=0x%08lX\n",
        tag, pcode, tcode);
}

int wmain(void) {
    PROCESS_INFORMATION pi1 = {}, pi2 = {};

    // path A: ExitProcess from inside the child (simulated by cmd /c exit 42)
    if (!launch(L"cmd.exe /c exit 42", &pi1)) return 1;
    report(L"voluntary", pi1.hProcess, pi1.hThread);
    CloseHandle(pi1.hProcess); CloseHandle(pi1.hThread);

    // path B: TerminateProcess forced kill
    if (!launch(L"cmd.exe /c pause", &pi2)) return 2;
    Sleep(500);
    if (!TerminateProcess(pi2.hProcess, 0x1337)) {
        wprintf(L"TerminateProcess failed: %lu\n", GetLastError());
        return 3;
    }
    report(L"forced  ", pi2.hProcess, pi2.hThread);
    CloseHandle(pi2.hProcess); CloseHandle(pi2.hThread);

    return 0;
}
```

**What to look for**: the voluntary exit shows `ExitCodeProcess = 42` and `ExitCodeThread = 42` (cmd.exe's CRT propagates the exit code to the thread's exit status). The forced kill shows `ExitCodeProcess = 0x1337` but `ExitCodeThread = 0xC000010A` (`STATUS_PROCESS_IS_TERMINATING`). That mismatch is a reliable forensic indicator of external termination — Sysmon Event 5 records the process exit code, but ETW thread-stop events carry the per-thread status, and SOC analysts pivot on `0xC000010A` to find kill-chain attempts targeting AV/EDR processes.

---

## Full Termination Call Graph

```
ExitProcess(code)                                       [kernel32 wrapper]
 │
 ├─ RtlExitUserProcess(code)                            [ntdll]
 │   │ acquire PEB.LoaderLock (critical section)
 │   │ LdrShutdownProcess
 │   │   ├─ run FLS callbacks for each fiber slot (FlsSetValue + cb)
 │   │   ├─ walk PEB_LDR_DATA.InMemoryOrderModuleList in REVERSE order
 │   │   │    └─ DllMain(hMod, DLL_PROCESS_DETACH, /*lpReserved=*/1)
 │   │   └─ release LoaderLock
 │   └─ NtTerminateProcess(NtCurrentProcess(), code)    // handle 0xFFFFFFFFFFFFFFFF
 │
 └─ NtTerminateProcess in kernel:
      ├─ PsTerminateProcess(self, code)
      │   ├─ if (handle == self) → fast path, skip ObReferenceObjectByHandle
      │   ├─ ExAcquireRundownProtection(&Process->RundownProtect) — fails new acquires
      │   ├─ EPROCESS.ExitStatus = code
      │   ├─ for each thread in Process->ThreadListHead:
      │   │     PsTerminateThreadByPointer
      │   │       ├─ ETHREAD.ExitStatus = STATUS_PROCESS_IS_TERMINATING (0xC000010A)
      │   │       ├─ KeForceResumeThread (unstick frozen threads)
      │   │       └─ queue user-APC: KiSchedulerApcTerminate
      │   ├─ PspCallProcessNotifyRoutines(Process, Create=FALSE)
      │   ├─ KeSetProcess(Process) — wakes process-handle waiters
      │   └─ ExWaitForRundownProtectionRelease (wait for in-flight users)
      │
      └─ PspProcessDelete (fires when EPROCESS refcount → 0)
            ├─ ObKillProcess: rundown handle table (each Object's CloseProcedure)
            ├─ MmDeleteProcessAddressSpace
            ├─ SeDeassignPrimaryToken (drop _TOKEN reference)
            ├─ PspRemoveProcessFromJob (unlink JobLinks)
            ├─ PsLeaveCriticalRegion / dereference Section objects
            └─ ExFreePool(Process)
```

---

## `_EPROCESS.Flags3` Bitfield (Win11 24H2)

```c
struct {
    ULONG Minimal              : 1;   // PROCESS_CREATE_FLAGS_MINIMAL
    ULONG ReplacingPageRoot    : 1;
    ULONG Crashed              : 1;
    ULONG JobVadsAreTracked    : 1;
    ULONG VadTrackingDisabled  : 1;
    ULONG AuxiliaryProcess     : 1;
    ULONG SubsystemProcess     : 1;
    ULONG IndirectCpuSets      : 1;
    ULONG RelinquishedCommit   : 1;
    ULONG HighGraphicsPriority : 1;
    ULONG CommitFailLogged     : 1;
    ULONG ReserveFailLogged    : 1;
    ULONG SystemProcess        : 1;
    ULONG HideImageBaseAddrs   : 1;
    ULONG AddressPolicyFrozen  : 1;
    ULONG ProcessFirstResume   : 1;
    ULONG ForegroundExternal   : 1;
    ULONG ForegroundSystem     : 1;
    ULONG HighMemoryPriority   : 1;
    ULONG EnableProcessSuspendResumeLogging : 1;
    ULONG EnableThreadSuspendResumeLogging  : 1;
    ULONG SecurityDomainChanged : 1;
    ULONG SecurityFreezeComplete : 1;
    ULONG VmProcessorHost      : 1;
    ULONG VmProcessorHostTransition : 1;
    ULONG AltSyscall           : 1;
    ULONG TimerResolutionIgnore : 1;
    ULONG DisallowUserTerminate : 1;  // Win11 22H2 — kills self-terminate
    ULONG Critical             : 1;   // <-- the famous bit
    ULONG SystemMandatoryLabel : 1;
    ULONG SyscallProvider      : 1;   // Win11 22H2 — alt-syscall registration
    ULONG WriteVmOnInitiationSuspended : 1;
};
```

**DisallowUserTerminate** (Win11 22H2+) is set on certain critical Win32 subsystem processes; calling `TerminateProcess` from user-mode against them returns `STATUS_PROCESS_IS_PROTECTED`. Combined with `Critical = 1` the process is essentially un-killable from user-mode and crashes the box if killed from kernel.

---

## The "Process Won't Die" Diagnosis Tree

![Process Won't Die Diagnosis](assets/Lesson-05-process-wont-die.svg)

```
Process appears in Task Manager but says "Suspended"/"Terminating"
 │
 ├─ Check EPROCESS.ExitTime via `!process 0 1`:
 │     0 → still alive, not terminating; user-mode hang
 │   nonzero → in termination
 │
 ├─ Check each ETHREAD.State:
 │     Waiting (KernelMode, WrUserRequest) → stuck in a filesystem filter or driver
 │     Waiting (UserMode, alertable)       → would unwind on next signal — but no signal
 │     Running                              → CPU pinned, not yet rescheduled
 │
 ├─ Check ETHREAD.WaitReason for the stuck thread:
 │     Executive       → driver/IRP stuck
 │     UserRequest     → waiting on app-level handle
 │     WrPushLock      → push-lock contention
 │
 └─ Check EPROCESS.RundownProtect.Count:
       Has low bit set + nonzero ref count → a driver hasn't released its ref
```

### Classic Culprit List (In Order of Frequency)

1. Antivirus minifilter holding an IRP open on a file being scanned.
2. Backup software with a delete-pending VSS provider waiting on flush.
3. USB driver for a removed device — common with thumb drives ripped out mid-write.
4. Network filter (e.g., WFP callout) holding a TCB.
5. Kernel debugger breakpoint stuck on `nt!PspExitProcess`.

---

## STATUS_* Codes at Termination

| Status | Hex | When |
|---|---|---|
| `STATUS_SUCCESS` | `0x00000000` | Voluntary clean exit |
| `STATUS_PROCESS_IS_TERMINATING` | `0xC000010A` | Default thread status during forced kill |
| `STATUS_DLL_INIT_FAILED` | `0xC0000142` | A `DllMain` returned `FALSE` during init |
| `STATUS_DLL_INIT_FAILED_LOGOFF` | `0xC000026B` | `DllMain` failed during logoff |
| `STATUS_NONCONTINUABLE_EXCEPTION` | `0xC0000025` | Unhandled SEH non-continuable |
| `STATUS_ACCESS_VIOLATION` | `0xC0000005` | Classic page-fault crash |
| `STATUS_STACK_BUFFER_OVERRUN` | `0xC0000409` | `/GS` cookie failed; also abused for FastFail termination |
| `STATUS_HEAP_CORRUPTION` | `0xC0000374` | Heap manager tripwire |
| `STATUS_CONTROL_C_EXIT` | `0xC000013A` | CTRL+C with no handler |
| `STATUS_BAD_IMPERSONATION_LEVEL` | `0xC00000A5` | Impersonation token type mismatch on assign |
| `STATUS_PROCESS_IS_PROTECTED` | `0xC0000712` | `TerminateProcess` against PPL/Critical+DisallowUserTerminate |

These are what end up in `EPROCESS.ExitStatus` (process) and `ETHREAD.ExitStatus` (thread). `GetExitCodeProcess` exposes the former; `GetExitCodeThread` the latter.

---

## FastFail — The Structured Suicide

Modern CRT and many Windows components use `__fastfail(code)` (intrinsic to `int 0x29`) to terminate the process **bypassing every cleanup handler**. It's the safest way to die when state is corrupted: it can't be caught by SEH, vectored exception handlers, or `SetUnhandledExceptionFilter`. The kernel handler `KiFastFailDispatch` reads the code from `RCX`, builds an exception record with `ExceptionCode = STATUS_STACK_BUFFER_OVERRUN`, and immediately calls `NtTerminateProcess`. WER may capture a minidump if the system policy allows.

### FAST_FAIL_* Codes Worth Knowing

| Code | Decimal | Meaning |
|---|---|---|
| `FAST_FAIL_LEGACY_GS_VIOLATION` | 0 | `/GS` cookie mismatch |
| `FAST_FAIL_VTGUARD_CHECK_FAILURE` | 1 | vtable guard fail |
| `FAST_FAIL_STACK_COOKIE_CHECK_FAILURE` | 2 | Stack cookie mismatch |
| `FAST_FAIL_CORRUPT_LIST_ENTRY` | 3 | `LIST_ENTRY` validation failed |
| `FAST_FAIL_INCORRECT_STACK` | 4 | Stack base/limit mismatch |
| `FAST_FAIL_INVALID_ARG` | 5 | C runtime invalid parameter handler |
| `FAST_FAIL_GS_COOKIE_INIT` | 6 | Cookie init race |
| `FAST_FAIL_FATAL_APP_EXIT` | 7 | `std::terminate` |
| `FAST_FAIL_RANGE_CHECK_FAILURE` | 8 | `__std_terminate_range_check` |
| `FAST_FAIL_UNSAFE_REGISTRY_ACCESS` | 9 | Race on a registry key |
| `FAST_FAIL_GUARD_ICALL_CHECK_FAILURE` | 10 | CFG indirect call rejected |
| `FAST_FAIL_GUARD_WRITE_CHECK_FAILURE` | 11 | CFG write rejected |
| `FAST_FAIL_INVALID_FIBER_SWITCH` | 12 | Fiber control violation |
| `FAST_FAIL_INVALID_SET_OF_CONTEXT` | 13 | `SetThreadContext` to bad `CONTEXT` |
| `FAST_FAIL_INVALID_REFERENCE_COUNT` | 14 | RefCount overflow |
| `FAST_FAIL_INVALID_JUMP_BUFFER` | 18 | `longjmp` to corrupted `jmp_buf` |
| `FAST_FAIL_MRDATA_MODIFIED` | 19 | Mitigation read-only data tampered |
| `FAST_FAIL_CERTIFICATION_FAILURE` | 20 | Code-integrity check failed |
| `FAST_FAIL_INVALID_EXCEPTION_CHAIN` | 21 | Corrupt SEH chain (x86) |
| `FAST_FAIL_CRYPTO_LIBRARY` | 22 | BCrypt detected corruption |
| `FAST_FAIL_INVALID_CALL_IN_DLL_CALLOUT` | 23 | Disallowed call during `DllMain` |
| `FAST_FAIL_INVALID_IMAGE_BASE` | 24 | Image base manipulated |
| `FAST_FAIL_DLOAD_PROTECTION_FAILURE` | 25 | Delay-load guard |
| `FAST_FAIL_GUARD_JUMPTABLE` | 28 | CFG jump-table violation |
| `FAST_FAIL_LPAC_ACCESS_DENIED` | 30 | LPAC capability missing |
| `FAST_FAIL_GUARD_SS_FAILURE` | 31 | CET shadow-stack mismatch (Win11+) |

---

## Variant B — Orderly Shutdown Using a Console Control Handler

Many real-world services and CLI tools want a clean shutdown when the user hits Ctrl+C: drain in-flight work, flush logs, close sockets, then call `ExitProcess`. The snippet below installs a `SetConsoleCtrlHandler` that signals a graceful-shutdown event, lets the main thread drain its queue, and exits cleanly. Compare with `TerminateProcess` paths above to see how user-mode handles the difference.

```cpp
// cl /EHsc /std:c++17 graceful_shutdown.cpp
#include <windows.h>
#include <stdio.h>
#include <atomic>
#include <chrono>
#include <thread>

static HANDLE g_shutdownEvent;
static std::atomic<int> g_inflight{0};

static BOOL WINAPI CtrlHandler(DWORD ctrl) {
    switch (ctrl) {
        case CTRL_C_EVENT:
        case CTRL_BREAK_EVENT:
        case CTRL_CLOSE_EVENT:    // console window X
        case CTRL_LOGOFF_EVENT:
        case CTRL_SHUTDOWN_EVENT:
            wprintf(L"[%lu] shutdown requested (ctrl=%lu)\n",
                GetTickCount(), ctrl);
            SetEvent(g_shutdownEvent);
            // Block here long enough for the main loop to react.
            // OS gives us ~5s before forcibly terminating on CLOSE.
            for (int i = 0; i < 50; ++i) {
                if (g_inflight.load() == 0) break;
                Sleep(100);
            }
            return TRUE;          // handled
    }
    return FALSE;
}

static void worker(int id) {
    g_inflight.fetch_add(1);
    wprintf(L"  worker %d start\n", id);
    // Simulate I/O bound work that needs to be drained.
    for (int i = 0; i < 30; ++i) {
        if (WaitForSingleObject(g_shutdownEvent, 100) == WAIT_OBJECT_0) break;
    }
    wprintf(L"  worker %d done\n", id);
    g_inflight.fetch_sub(1);
}

int wmain(void) {
    g_shutdownEvent = CreateEventW(NULL, TRUE, FALSE, NULL);
    SetConsoleCtrlHandler(CtrlHandler, TRUE);

    std::thread t1(worker, 1), t2(worker, 2), t3(worker, 3);

    wprintf(L"Running. Press Ctrl+C.\n");
    WaitForSingleObject(g_shutdownEvent, INFINITE);

    t1.join(); t2.join(); t3.join();
    wprintf(L"All workers drained. ExitProcess(0).\n");
    return 0;            // CRT calls ExitProcess(0) → clean
}
```

**What to look for**: hit Ctrl+C while workers are running. The handler logs the timestamp, sets the event, then blocks until `g_inflight == 0`. Main thread observes the event, joins the workers, returns from `wmain`. The CRT then calls `ExitProcess(0)`, which runs `RtlExitUserProcess` → DLL detach → kernel cleanup. `GetExitCodeProcess` returns `0`; `GetExitCodeThread` for the worker threads returns `0` (clean). Contrast with `TerminateProcess`-from-outside which leaves worker threads at `0xC000010A` and skips `DllMain(DETACH)` entirely.

---

## DllMain DETACH — The Rules in Detail

When the second argument to `DllMain` is `DLL_PROCESS_DETACH`:

| `lpReserved` | Means | What you must do |
|---|---|---|
| `NULL` | The DLL is being unloaded via `FreeLibrary` (or `FreeLibraryAndExitThread`) | Free heap, close handles, signal threads to exit, wait for them. |
| non-`NULL` | The process is exiting | Do nothing. Kernel will reclaim everything. Touching globals risks deadlock. |

Even when `lpReserved == NULL`, you must not:

- Acquire `LoaderLock` recursively (it's already held by the loader thread).
- Call `CreateThread` and wait on it (the loader lock blocks new thread initialisation).
- Make COM calls (COM may already be uninitialised).
- Call `LoadLibrary`/`FreeLibrary` on other DLLs.

The MSDN list of "DllMain Best Practices" is essentially a list of things people did and crashed on. Microsoft's recommended pattern is: do `DLL_PROCESS_ATTACH` initialisation lazily on first use, and do nothing on detach.

---

## CRT Teardown Ordering

`mainCRTStartup` → `main` → `return n` triggers:

1. C++ static destructors registered in `.CRT$XCU..XCZ` (atexit-style).
2. `atexit()`-registered functions (LIFO).
3. `_cexit()`:
   - Flush all stdio streams.
   - Run termination functions in `.CRT$XPU..XPZ`.
4. `_exit(n)`:
   - Run `at_quick_exit` if reached via `quick_exit` (skips static dtors).
   - `ExitProcess(n)`.

`abort()` skips 1 and 2, calls `signal(SIGABRT)` handler if any, then `ExitProcess(3)`. `_exit(n)` skips 1, 2, 3 — straight to `ExitProcess(n)`. Use when you know your global state is poisoned.

---

## Detection / Forensic Angles

1. **Sysmon EID 5** (Process Terminated) — only the PID/Image/exit, no exit code in older versions; newer Sysmon includes `ExitCode`.
2. **Security EID 4689** — Process exit with subject, exit code, image. Requires audit policy.
3. **WER** (`werfault.exe`) spawn — appearance of WER as child of the exiting process indicates an unhandled exception or `FAST_FAIL`. Inspect `C:\ProgramData\Microsoft\Windows\WER\ReportQueue` for the dump.
4. **EtwTi ProcessTerminate** — fires only for forced termination of protected processes; available to PPL-Antimalware consumers.
5. **Mismatched exit codes** — `ExitCodeProcess ≠ ExitCodeThread` (specifically `0xC000010A` on threads) is a forced-kill tell.
6. **Hanging termination** — `EPROCESS` with non-zero `ExitTime` but still in `PsActiveProcessHead` after 30s is a driver bug indicator.

---

## Pitfalls

1. **Calling `ExitProcess` from `DllMain`**. It's documented as undefined behaviour and will likely deadlock on `LoaderLock`. Use `TerminateProcess(GetCurrentProcess(), code)` if you absolutely must die from a DLL.
2. **Returning from `main` after spawning detached threads**. They get killed mid-execution. Either `_endthreadex` them or `WaitForMultipleObjects` first.
3. **Relying on destructors during `TerminateProcess`**. They never run. RAII handles leak (they don't matter, the kernel frees them) but external resources (named pipes, server connections) drop without graceful close.
4. **`abort()` triggering WER unexpectedly**. WER dumps on `FAST_FAIL` and on `abort()` unless `_set_abort_behavior(0, _CALL_REPORTFAULT)` is called.
5. **Killing a process that holds the only handle to a named kernel object**. The object isn't freed until all handles close, including those duplicated into other processes.
6. **`STATUS_DLL_INIT_FAILED` cascade**. A DLL's `DllMain(ATTACH)` returning `FALSE` causes the new process to die with `0xC0000142` before `main` runs. Common when a CRT runtime is missing.
7. **Closing handles in the wrong order**. Closing `pi.hProcess` while `pi.hThread` is still open is fine — but closing them before `WaitForSingleObject` returns leaves you unable to read the exit code afterwards.
8. **Self-deletion via `MoveFileEx`** writes a `PendingFileRenameOperations` registry value that survives across reboots if the system crashes — your binary deletion can leak into next boot.

---

## WinDbg Commands

```
!process 0 0                          ; list all processes (PID, image, dirbase)
!process 0 1                          ; verbose — includes ExitTime, ExitStatus
!process <addr> 7                     ; full dump with thread stacks
dt nt!_EPROCESS <addr> ExitStatus     ; read exit code
dt nt!_EPROCESS <addr> Flags3         ; check Critical / DisallowUserTerminate
dt nt!_EPROCESS <addr> RundownProtect ; inspect rundown ref state
dt nt!_EX_RUNDOWN_REF <addr>          ; decode Count / Ptr
!thread <addr>                        ; see ETHREAD.ExitStatus, WaitReason
.process /i <addr>; g; .reload /user  ; switch context for PEB inspection
!handle 0 7 <pid>                     ; enumerate remaining handles
bp nt!PspProcessDelete                ; break when EPROCESS refcount → 0
bp nt!NtTerminateProcess              ; catch all termination attempts
bp nt!KiFastFailDispatch              ; catch __fastfail
```

---

## Quick Revision Summary

| Concept | Key Point |
|---|---|
| ExitProcess | CRT cleanup → DLL detach → `NtTerminateProcess(self)` |
| TerminateProcess | No cleanup, no DLL detach, direct kernel kill |
| NtTerminateProcess(NULL) | Fast-path for self-termination, no handle dereference |
| ExitStatus divergence | Process gets your code; threads get `0xC000010A` on forced kill |
| EX_RUNDOWN_REF | Bit 0 = rundown active; upper bits = ref count shifted by 1 |
| Flags3.Critical | Kill = BSOD `0xEF` (CRITICAL_PROCESS_DIED) |
| Flags3.DisallowUserTerminate | User-mode `TerminateProcess` returns `STATUS_PROCESS_IS_PROTECTED` |
| "Won't die" | Thread stuck in non-alertable kernel wait or driver holding RundownProtect |
| `__fastfail(code)` | `int 0x29` → uncatchable, bypasses SEH/VEH, WER dump |
| Self-deletion | `FileDispositionInformationEx` rename+delete (1809+) |
| DllMain DETACH | `lpReserved` non-NULL = process dying — do nothing |
| CRT ordering | static dtors → atexit → `_cexit` flush → `ExitProcess` |
