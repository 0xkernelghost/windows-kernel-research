# Lesson 02 — Thread Creation APIs

> **Goal:** all the ways to create a thread — local and remote, Win32 and Native, kernel-mode — with their tradeoffs.

---

## 1. CreateThread (Win32, Local)

```c
HANDLE CreateThread(
    LPSECURITY_ATTRIBUTES lpAttrs,
    SIZE_T dwStackSize,           // 0 = use PE default
    LPTHREAD_START_ROUTINE proc,
    LPVOID param,
    DWORD dwCreationFlags,        // CREATE_SUSPENDED, STACK_SIZE_PARAM_IS_A_RESERVATION
    LPDWORD lpThreadId);
```

**Internal call chain:**

```
kernel32!CreateThread → kernel32!CreateRemoteThreadEx(GetCurrentProcess(), ...)
                       → ntdll!NtCreateThreadEx → kernel
```

For modern code with custom attributes, use `CreateRemoteThreadEx` directly with `PROC_THREAD_ATTRIBUTE_LIST`.

---

## 2. CreateRemoteThread(Ex) (Win32, Cross-Process)

The classical injection primitive:

```c
HANDLE hRemote = CreateRemoteThread(hProc, NULL, 0,
    (LPTHREAD_START_ROUTINE)remoteFunc, remoteArg, 0, &tid);
```

For the standard "DLL inject" trick: `hProc = target`, `remoteFunc = LoadLibraryW`, `remoteArg = pointer to wide-string of DLL path written via WriteProcessMemory`.

**Detection:** thread create callback (`PsSetCreateThreadNotifyRoutineEx`) fires with `CreatingThread.Process != Process` → cross-process. Sysmon Event 8.

---

## 3. Lifecycle: CreateThread → Entry Point

Every Win32-level thread-creation API funnels through the same sequence inside the kernel. Full pipeline on 23H2/24H2:

1. **User-mode** `kernel32!CreateThread` stuffs its arguments into a `PROC_THREAD_ATTRIBUTE_LIST` (if non-NULL) and calls `kernel32!CreateRemoteThreadEx(GetCurrentProcess(), ...)`.

2. `kernel32!CreateRemoteThreadEx` converts attributes into a `PS_ATTRIBUTE_LIST`, allocates a stack-allocated `OBJECT_ATTRIBUTES`, and calls `ntdll!NtCreateThreadEx`.

3. `ntdll!NtCreateThreadEx` is a syscall stub — it puts the syscall number into EAX, places arguments per the syscall ABI (RCX, RDX, R8, R9 + stack), and issues `syscall`.

4. `nt!KiSystemCall64` dispatches into `nt!NtCreateThreadEx`.

5. `nt!NtCreateThreadEx` parameter-checks, captures user buffers, and calls `nt!PsCreateThread` / `nt!PspCreateThread`.

6. **`nt!PspCreateThread`:**
   - Allocates an `_ETHREAD` from the Executive process pool (lookaside-cached for typical sizes).
   - Calls `KeInitThread`, which fills in the `_KTHREAD` (Tcb), allocates the kernel stack with `MmCreateKernelStack`, sets initial `_KTHREAD.State = Initialized`, and seeds the initial kernel context to `KiStartUserThread`.
   - Calls `MmCreateTeb` to allocate the `_TEB` in the target process's VAS.
   - Calls `MmCreateUserStack` to reserve/commit the user stack at the requested size.
   - Calls `KeStartThread`, which inserts the new `_KTHREAD` into the scheduler structures, queues a KAPC (the "initial thread" APC) that will run `PspUserThreadStartup` at first dispatch.
   - Fires thread-create notifications via `PspCreateThreadNotifyRoutine` callbacks (this is what EDRs hook with `PsSetCreateThreadNotifyRoutineEx`).
   - Returns the handle.

7. **First dispatch:** when the scheduler picks the new `_KTHREAD`, `KiSwapContext` lands on `KiStartUserThread`, which pops the queued initial APC. The APC's KernelRoutine is `PspUserThreadStartup`.

8. **`nt!PspUserThreadStartup`** sets up the user-mode trap frame:
   - `RIP = ntdll!LdrInitializeThunk` for the first thread of a process (so DLLs initialize).
   - `RIP = ntdll!RtlUserThreadStart` for subsequent threads.
   - RCX and RDX are seeded with the user-supplied `StartRoutine` and `Argument`.
   - Issues `KiServiceExit2`, which becomes the user-mode entry.

9. **`ntdll!RtlUserThreadStart`** is a small assembly wrapper:

```asm
RtlUserThreadStart:
    mov  r10, rcx         ; StartRoutine
    mov  rdx, rdx         ; Argument
    call BaseThreadInitThunk  ; via kernel32 fixup, or direct StartRoutine
    call NtTerminateThread
```

   It guards the call with a `__try/__except` that catches unhandled exceptions and forwards them to `RtlReportException` so that they reach the unhandled-exception filter (Watson dialogs and JIT debuggers hook here).

10. **`kernel32!BaseThreadInitThunk`** (the actual kernel32 thread entry) sets up SEH frame, calls `StartRoutine(Argument)`, and on return calls `ExitThread(returnValue)`.

11. **User `StartRoutine` executes.**

The whole sequence is what makes the syscall API behaviour coherent: passing `StartRoutine = Worker` works because `PspUserThreadStartup` puts `Worker` in RCX before jumping to `RtlUserThreadStart`, which then calls it. If you pass `StartRoutine = RtlUserThreadStart` yourself, the kernel will not double-wrap — you must hand it the right ABI.

---

## 4. NtCreateThreadEx (Native)

```c
NTSTATUS NtCreateThreadEx(
    PHANDLE ThreadHandle,
    ACCESS_MASK DesiredAccess,
    POBJECT_ATTRIBUTES ObjectAttributes,
    HANDLE ProcessHandle,
    PVOID StartRoutine,
    PVOID Argument,
    ULONG CreateFlags,             // THREAD_CREATE_FLAGS_*
    SIZE_T ZeroBits,
    SIZE_T StackSize,
    SIZE_T MaximumStackSize,
    PPS_ATTRIBUTE_LIST AttributeList);
```

**Flags include:**

| Flag | Value | Effect |
|------|-------|--------|
| `THREAD_CREATE_FLAGS_CREATE_SUSPENDED` | 1 | Start in suspended state |
| `THREAD_CREATE_FLAGS_SKIP_THREAD_ATTACH` | 2 | Skip `DllMain` `THREAD_ATTACH` notifications |
| `THREAD_CREATE_FLAGS_HIDE_FROM_DEBUGGER` | 4 | Set `ThreadHideFromDebugger` |
| `THREAD_CREATE_FLAGS_HAS_SECURITY_DESCRIPTOR` | 0x10 | SD comes from `ObjectAttributes` |

**`SKIP_THREAD_ATTACH`** is interesting: by default DLLs get notified about new threads via `DllMain(DLL_THREAD_ATTACH)`. For "stealth" thread creation, malware sets this flag — DLL hooks installed via DllMain won't trigger.

**Under the hood:** every `CreateThread`-family call funnels into `NtCreateThreadEx`, which validates the start address against the target's VAS, allocates the `_ETHREAD/_KTHREAD` from the executive process pool, sets up a kernel stack (commit two pages, guard one), and a user stack (reserve `MaximumStackSize`, commit `StackSize`). The kernel then constructs an initial machine `CONTEXT` whose RIP is `ntdll!RtlUserThreadStart` — not the caller's start address. `RtlUserThreadStart(StartRoutine, Argument)` is what calls your routine inside a `__try` that swallows unhandled exceptions and ultimately invokes `RtlExitUserThread`. RCX/RDX (per x64 ABI) are seeded with `StartRoutine` and `Argument` so the dispatcher can invoke them.

**Cross-process creation** differs in one major way: the kernel attaches the creating thread to the target `EPROCESS` via `KeStackAttachProcess` long enough to map the new thread's stacks and TEB into the target's VAS. Thread-create notify callbacks (`PsSetCreateThreadNotifyRoutineEx`) fire with `Create=TRUE`, `Thread=<target's ETHREAD>`, and `Process=<target's EPROCESS>`, and EDRs use the mismatch between `PsGetCurrentProcessId()` (the creator) and the callback's process to flag injection.

---

## 5. PS_ATTRIBUTE_LIST for Threads

The 11th argument of `NtCreateThreadEx` is a `PPS_ATTRIBUTE_LIST` — an array of `PS_ATTRIBUTE` records of the form `{ ULONG Attribute; SIZE_T Size; ULONG_PTR Value; PSIZE_T ReturnLength; }`. Most thread-creation paths pass `NULL`, but the modern surface exposes a handful of attributes via `UpdateProcThreadAttribute(PROC_THREAD_ATTRIBUTE_*)` that translate to entries in this list.

### Most Relevant Thread Attributes

| PsAttribute* (kernel name) | PROC_THREAD_ATTRIBUTE_* (Win32) | Effect |
|----|----|----|
| `PsAttributeClientId` | (kernel internal) | OUT — receives the new `CLIENT_ID` |
| `PsAttributeTebAddress` | (kernel internal) | OUT — receives the new TEB pointer |
| `PsAttributeIdealProcessor` | `IDEAL_PROCESSOR` | Initial `IdealProcessor` hint |
| `PsAttributeGroupAffinity` | `GROUP_AFFINITY` | Initial group affinity |
| `PsAttributeUmsThread` | (UMS, removed 24H2) | Mark as UMS worker |
| `PsAttributeBnoIsolation` | `BNO_ISOLATION` | (process-level only) |
| `PsAttributeJobList` | `JOB_LIST` | (process-level only) |
| `PsAttributeMitigationOptions` | `MITIGATION_POLICY` | (process-level only) |

The list is terminated by `PS_ATTRIBUTE_LIST.TotalLength`, not a sentinel. Each entry's `Attribute` is a packed value: low 16 bits = number, bit 17 = "thread attribute" flag, bit 18 = "input/output direction", bit 19 = "additive". The macro `PsAttributeValue(Number, Thread, Input, Additive)` builds these.

### PS_ATTRIBUTE_LIST Usage Example

```c
PS_ATTRIBUTE_LIST list;
PS_ATTRIBUTE       attrs[2];
CLIENT_ID          cid = {0};
TEB*               teb = NULL;

attrs[0].Attribute   = PsAttributeValue(PsAttributeClientId, TRUE, FALSE, FALSE);
attrs[0].Size        = sizeof(cid);
attrs[0].ValuePtr    = &cid;
attrs[1].Attribute   = PsAttributeValue(PsAttributeTebAddress, TRUE, FALSE, FALSE);
attrs[1].Size        = sizeof(teb);
attrs[1].ValuePtr    = &teb;

list.TotalLength = sizeof(PS_ATTRIBUTE_LIST) + sizeof(attrs) - sizeof(PS_ATTRIBUTE);
memcpy(list.Attributes, attrs, sizeof(attrs));

NtCreateThreadEx(&h, THREAD_ALL_ACCESS, NULL, GetCurrentProcess(),
                 (PVOID)Worker, NULL, 0, 0, 0, 0, &list);
// after return: cid.UniqueThread is the new TID; teb points at its TEB
```

---

## 6. RtlCreateUserThread (ntdll Wrapper)

```c
NTSTATUS RtlCreateUserThread(
    HANDLE Process, PSECURITY_DESCRIPTOR Sd, BOOLEAN Suspended,
    ULONG StackZeroBits, PSIZE_T StackReserve, PSIZE_T StackCommit,
    PVOID StartAddress, PVOID Parameter,
    PHANDLE Thread, PCLIENT_ID ClientId);
```

Higher-level than `NtCreateThreadEx`. Used internally by some APIs.

---

## 7. Suspended-Thread Start Sequence — KiStartUserThread Shim

When a thread is created with `THREAD_CREATE_FLAGS_CREATE_SUSPENDED` (`CREATE_SUSPENDED` in Win32), the kernel still finishes most of the construction: the `_ETHREAD/_KTHREAD` are fully built, the stacks are allocated, and the initial-thread APC is queued. What it does **not** do is move the thread to Ready. Instead, `_KTHREAD.SuspendCount = 1`, and the thread sits in Initialized state. The internal `_KSEMAPHORE _KTHREAD.SuspendSemaphore` is used as the "stop" handle: when `KeResumeThread` (the kernel side of `NtResumeThread`/`ResumeThread`) decrements `SuspendCount` to zero, it releases the semaphore and transitions the thread to Ready.

**`KiStartUserThread`** is the kernel-stack landing pad that the initial trap frame points at:

```asm
KiStartUserThread:
    lock dec dword ptr [thread+SuspendCount]    ; emulate first ResumeThread
    jz   ki_initial_dispatch                    ; if zero, run the user routine
    ; else block on SuspendSemaphore until resumed
    ...
ki_initial_dispatch:
    ; pop initial KAPC; PspUserThreadStartup runs as that APC's KernelRoutine
    ; APC unwinds, eventually KiServiceExit2 returns to RtlUserThreadStart
```

The suspended-start sequence is what makes `CreateThread(... CREATE_SUSPENDED ...)` so cheap to use as an injection primitive: the thread is fully formed and ready to go, but no user code has executed. You can call `GetThreadContext`, `SetThreadContext`, `QueueUserAPC`, or write the stack — all before any image bytes have run. `ResumeThread` then releases the semaphore and the standard pipeline takes over from there.

---

## 8. PsCreateSystemThread (Kernel)

For kernel-mode threads (run inside the System process):

```c
HANDLE thread;
PsCreateSystemThread(&thread, THREAD_ALL_ACCESS, NULL,
    NULL, NULL, MyKernelThreadFunc, context);
ZwClose(thread);   // dereference the handle; thread keeps running
```

The thread runs at `IRQL = PASSIVE_LEVEL` by default; it runs until `PsTerminateSystemThread(STATUS_SUCCESS)` (called from within the thread).

---

## 9. Stack Semantics

- `StackSize` = commit size (initially committed pages).
- `MaximumStackSize` = reserve (max it can grow to).

When the stack approaches the reserved limit and tries to grow past, a guard page triggers a fault → kernel commits another page. When reserve is exhausted, `EXCEPTION_STACK_OVERFLOW`.

For deeply-recursive code, increase `dwStackSize` reservation (or commit). Default reserve is **1 MB** on x64.

---

## 10. Thread Name (Win10 1607+)

```c
SetThreadDescription(GetCurrentThread(), L"WorkerThreadA");
```

Pre-Win 10, the trick was to raise an exception with the magic code `0x406D1388` and a name struct — Visual Studio debugger would catch it and rename. Modern code: use `SetThreadDescription` (proper API, debuggers and ETW both pick it up).

---

## 11. Stopping / Suspending

```c
SuspendThread(hThread);
ResumeThread(hThread);
GetThreadContext(hThread, &ctx);
SetThreadContext(hThread, &ctx);
TerminateThread(hThread, exitCode);   // dangerous; no cleanup
ExitThread(exitCode);                 // self
```

- `SuspendThread` increments a counter; `ResumeThread` decrements.
- Suspended thread doesn't run until counter hits 0.
- `TerminateThread` is violently abrupt — no `DLL THREAD_DETACH`, no destructor, may leave locks held. **Avoid.**

---

## 12. Native Equivalents

| Win32 | Native |
|-------|--------|
| `CreateThread` | `NtCreateThreadEx` |
| `CreateRemoteThread` | `NtCreateThreadEx` |
| `OpenThread` | `NtOpenThread` |
| `SuspendThread` | `NtSuspendThread` |
| `ResumeThread` | `NtResumeThread` |
| `TerminateThread` | `NtTerminateThread` |
| `GetThreadContext` | `NtGetContextThread` |
| `SetThreadContext` | `NtSetContextThread` |
| `WaitForSingleObject` | `NtWaitForSingleObject` |
| `OpenThreadToken` | `NtOpenThreadTokenEx` |
| `ImpersonateLoggedOnUser` | `NtSetInformationThread(ThreadImpersonationToken)` |
| `GetThreadIdealProcessorEx` | `NtQueryInformationThread(ThreadIdealProcessorEx)` |
| `SetThreadIdealProcessorEx` | `NtSetInformationThread(ThreadIdealProcessorEx)` |
| `QueueUserAPC` | `NtQueueApcThread` |
| `QueueUserAPC2` | `NtQueueApcThreadEx2` |

`NtSetInformationThread` is the catch-all for per-thread state. The `THREADINFOCLASS` enum has roughly 50 values; the most relevant ones for thread creation diagnostics are `ThreadBasicInformation` (the TEB, `_ETHREAD.Cid`, base priority, and process), `ThreadTimes` (`KernelTime`, `UserTime`, `CreateTime`, `ExitTime`), `ThreadQuerySetWin32StartAddress` (the original entry stored at `_ETHREAD.Win32StartAddress`), `ThreadAffinityMask`, and `ThreadPriority`.

---

## 13. BaseThreadInitThunk — kernel32's Thread Entry

When `kernel32!CreateThread` queues a thread, the actual entry point passed to the kernel is `kernel32!BaseThreadInitThunk`, not the user routine. The arrangement is:

```
PspUserThreadStartup            ← kernel, runs at PASSIVE_LEVEL via APC
  ↓ KiServiceExit2 (user-mode return)
RtlUserThreadStart(StartAddr, Arg)   ← ntdll
  ↓ call
BaseThreadInitThunk(0, StartAddr, Arg)  ← kernel32
  ↓ SEH frame, locale init, hook for AppCompat
StartAddr(Arg)                       ← user code
  ↓ return
ExitThread(returnValue)
```

The reason for the extra kernel32 shim is twofold:
1. It wraps the user routine in a top-level `__try/__except` that catches unhandled exceptions and routes them to `UnhandledExceptionFilter`, which is what triggers WER/Watson.
2. It gives AppCompat shims a hook point: shim engines patch `BaseThreadInitThunk` to prepend per-process compatibility fixups.

If you compile with `/SUBSYSTEM:NATIVE` and bypass kernel32, threads created with `NtCreateThreadEx` go straight from `RtlUserThreadStart` to your routine — `BaseThreadInitThunk` is skipped. The exception handler still exists (it is part of `RtlUserThreadStart`), but AppCompat shims do not run.

---

## 14. Cross-Process Attach Machinery

`NtCreateThreadEx(ProcessHandle = <other PID>)` requires the kernel to temporarily switch CR3 to the target process's page tables so that the new TEB and user stack can be mapped into the right VAS. The function calls `KeStackAttachProcess(targetEprocess, &apcState)` which:

1. Saves the caller thread's current `KAPC_STATE` into the supplied stack buffer.
2. Loads a fresh `KAPC_STATE` whose `Process` field is `targetEprocess`.
3. Writes the target's `DirectoryTableBase` into CR3 (or signals an IPI on systems where CR3 is shared via PCID).

After the TEB/stack are mapped, `KeUnstackDetachProcess` reverses everything. The whole window is short, but during it, any APC delivery against the caller thread is queued and delayed. That is why `KeStackAttachProcess` raises IRQL to `APC_LEVEL` for its duration — to prevent the caller's own APCs from interleaving.

The thread-create notify callbacks fire **after** `KeUnstackDetachProcess`, with `_KTHREAD.Process` set to the target. EDRs that hook these callbacks see two key facts:
- `Process != PsGetCurrentProcess()` (cross-process)
- `CreatingThreadId = caller TID` (so they can correlate to the injector)

---

## 15. THREAD_CREATE_FLAGS_* — Full Enum

The `CreateFlags` argument of `NtCreateThreadEx` is a bitmask of:

| Bit | Name | Meaning |
|-----|------|---------|
| `0x01` | `THREAD_CREATE_FLAGS_CREATE_SUSPENDED` | Start in suspended state |
| `0x02` | `THREAD_CREATE_FLAGS_SKIP_THREAD_ATTACH` | Skip `DllMain(THREAD_ATTACH)` |
| `0x04` | `THREAD_CREATE_FLAGS_HIDE_FROM_DEBUGGER` | Set `ThreadHideFromDebugger` |
| `0x08` | `THREAD_CREATE_FLAGS_HAS_SECURITY_DESCRIPTOR` | Unused; SD comes from `ObjectAttributes` |
| `0x10` | `THREAD_CREATE_FLAGS_ACCESS_CHECK_IN_TARGET` | Check token against target process |
| `0x20` | `THREAD_CREATE_FLAGS_INITIAL_THREAD` | Thread is the process's primary; reserved |
| `0x40` | `THREAD_CREATE_FLAGS_SKIP_LOADER_INIT` | Bypass `LdrInitializeThunk` (Win 8.1+, internal) |
| `0x80` | `THREAD_CREATE_FLAGS_BYPASS_PROCESS_FREEZE` | Run even when process is frozen (Win 10 1809+) |

### SKIP_THREAD_ATTACH (0x02)

A popular stealth bit because it neuters `DllMain`-based monitoring: an EDR DLL that relies on `DLL_THREAD_ATTACH` will not be notified when a new thread is spawned with that flag. EDRs counter by hooking `NtCreateThreadEx` directly and inspecting the flag.

### SKIP_LOADER_INIT (0x40)

Fascinating: it bypasses the per-thread loader init step, which means the new thread does not actually go through `LdrInitializeThunk`. Combined with `HIDE_FROM_DEBUGGER`, this is the **"ghost thread" recipe** — the kernel-mode `_ETHREAD` exists, the thread is Ready and gets dispatched, but no debug event or `DLL THREAD_ATTACH` fires. Implementation note: `LdrpInitializeThread` checks `_TEB.SkipLoaderInit` before running per-DLL `DLL_THREAD_ATTACH` calls.

---

## 16. Suspend Count Semantics

`SuspendThread` returns the **previous** suspend count (or `(DWORD)-1` on error — distinguish via `GetLastError`). Each call increments `_KTHREAD.SuspendCount` by 1; the kernel caps it at `MAXIMUM_SUSPEND_COUNT = 127`. A thread runs only when `SuspendCount == 0`. Every `ResumeThread` decrements by 1 — calling it more times than `SuspendThread` returns `(DWORD)-1`.

**`Wow64SuspendThread`** is the dedicated entry for Wow64 processes — it ensures the 32-bit context (not the 64-bit one) is captured for a subsequent `Wow64GetThreadContext`. Without it, `SuspendThread` on a 32-bit thread from a 64-bit caller can capture the 64-bit syscall trap-frame context instead of the 32-bit user context.

---

## 17. Detection (Red Team / Blue Team)

1. `CreateRemoteThread` → **Sysmon Event 8** / EDR.
2. `NtCreateThreadEx` with `THREAD_CREATE_FLAGS_HIDE_FROM_DEBUGGER` → suspicious.
3. Thread `Win32StartAddress` outside any loaded module → injection.
4. Thread `Win32StartAddress` pointing to `LoadLibraryW` in another process → DLL injection.
5. Cross-process thread creation: `PsSetCreateThreadNotifyRoutineEx` callback with `Create=TRUE` and `CreatingProcess != Process`. EDRs almost always alert on this combination.
6. `NtCreateThreadEx` with `SKIP_THREAD_ATTACH` or `SKIP_LOADER_INIT` → mid-to-high signal. Defender's MAPS uses this as a heuristic for thread-injection campaigns.

---

## 18. Code in Practice — create_thread.cpp

Creates a thread two ways in the current process: first the high-level `CreateRemoteThread(GetCurrentProcess(), ...)`, then the low-level `NtCreateThreadEx` resolved dynamically from ntdll. Both ultimately wire into the same kernel routine, but `NtCreateThreadEx` requires you to know the calling convention. We intentionally call it in-process so the snippet is safe to run anywhere; the same `NtCreateThreadEx` works cross-process by passing a foreign `HANDLE`.

```cpp
// cl /W4 /EHsc create_thread.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef NTSTATUS (NTAPI *PFN_NtCreateThreadEx)(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES, HANDLE,
    PVOID, PVOID, ULONG, SIZE_T, SIZE_T, SIZE_T, PVOID);

static DWORD WINAPI Worker(LPVOID p) {
    printf("[worker] tid=%lu arg=%p\n", GetCurrentThreadId(), p);
    return 0;
}

int main(void) {
    DWORD tid = 0;
    HANDLE h1 = CreateRemoteThread(GetCurrentProcess(), NULL, 0,
                                   Worker, (LPVOID)0xAAAA, 0, &tid);
    printf("CreateRemoteThread -> tid=%lu\n", tid);
    WaitForSingleObject(h1, INFINITE);
    CloseHandle(h1);

    HMODULE ntdll = GetModuleHandleW(L"ntdll.dll");
    auto pNtCreateThreadEx = (PFN_NtCreateThreadEx)
        GetProcAddress(ntdll, "NtCreateThreadEx");
    if (!pNtCreateThreadEx) { puts("no NtCreateThreadEx"); return 1; }

    HANDLE h2 = NULL;
    NTSTATUS st = pNtCreateThreadEx(&h2, THREAD_ALL_ACCESS, NULL,
                                    GetCurrentProcess(),
                                    (PVOID)Worker, (PVOID)0xBBBB,
                                    0, 0, 0, 0, NULL);
    printf("NtCreateThreadEx status=0x%08lx tid=%lu\n",
           st, GetThreadId(h2));
    WaitForSingleObject(h2, INFINITE);
    CloseHandle(h2);
    return 0;
}
```

Watch the two TIDs in the output: both threads ran the same `Worker` and `WaitForSingleObject` returned after each `return 0`. Note that `NtCreateThreadEx` accepted `Worker` directly as `StartRoutine` here because Windows' implementation sets `RtlUserThreadStart` as the actual RIP and forwards `StartRoutine`/`Argument` for you when the `THREAD_CREATE_FLAGS_INITIAL_THREAD` flag is **not** set — set that flag and you must point at `RtlUserThreadStart` yourself.

---

## 19. Code in Practice — Extended Attribute List (create_thread_attrs.cpp)

Uses `NtCreateThreadEx` directly with a `PS_ATTRIBUTE_LIST` to retrieve the kernel-returned `CLIENT_ID` (TID) and TEB address. This requires going one rung lower than `CreateThread`, because the high-level API does not expose `PsAttributeTebAddress`.

```cpp
// cl /W4 /EHsc create_thread_attrs.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef struct _PS_ATTRIBUTE {
    ULONG_PTR Attribute;
    SIZE_T    Size;
    union { ULONG_PTR Value; PVOID ValuePtr; };
    PSIZE_T   ReturnLength;
} PS_ATTRIBUTE, *PPS_ATTRIBUTE;

typedef struct _PS_ATTRIBUTE_LIST {
    SIZE_T       TotalLength;
    PS_ATTRIBUTE Attributes[2];
} PS_ATTRIBUTE_LIST, *PPS_ATTRIBUTE_LIST;

#define PsAttributeNumber(n)   ((n) & 0xFFFF)
#define PsAttributeThread      0x00010000
#define PsAttributeInput       0x00020000
#define PsAttributeAdditive    0x00040000
#define PsAttributeValue(n,t,i,a) \
    (PsAttributeNumber(n) | ((t)?PsAttributeThread:0) \
                          | ((i)?PsAttributeInput  :0) \
                          | ((a)?PsAttributeAdditive:0))

#define PsAttributeClientId      3
#define PsAttributeTebAddress    8

typedef NTSTATUS (NTAPI *PFN_NtCreateThreadEx)(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES, HANDLE,
    PVOID, PVOID, ULONG, SIZE_T, SIZE_T, SIZE_T, PPS_ATTRIBUTE_LIST);

static DWORD WINAPI Worker(LPVOID p) {
    printf("[worker] tid=%lu teb=%p\n", GetCurrentThreadId(), NtCurrentTeb());
    return 0;
}

int main(void) {
    HMODULE ntdll = GetModuleHandleW(L"ntdll.dll");
    auto pNtCreateThreadEx = (PFN_NtCreateThreadEx)
        GetProcAddress(ntdll, "NtCreateThreadEx");

    CLIENT_ID cid = {0};
    PVOID     teb = NULL;
    PS_ATTRIBUTE_LIST list = {0};
    list.TotalLength = sizeof(list);
    list.Attributes[0].Attribute = PsAttributeValue(PsAttributeClientId,   1, 0, 0);
    list.Attributes[0].Size      = sizeof(cid);
    list.Attributes[0].ValuePtr  = &cid;
    list.Attributes[1].Attribute = PsAttributeValue(PsAttributeTebAddress, 1, 0, 0);
    list.Attributes[1].Size      = sizeof(teb);
    list.Attributes[1].ValuePtr  = &teb;

    HANDLE h = NULL;
    NTSTATUS st = pNtCreateThreadEx(&h, THREAD_ALL_ACCESS, NULL,
                                    GetCurrentProcess(),
                                    (PVOID)Worker, NULL,
                                    0, 0, 0, 0, &list);
    printf("NtCreateThreadEx status=0x%08lx\n", st);
    printf("returned: TID=%lu  TEB=%p\n",
           HandleToULong(cid.UniqueThread), teb);
    WaitForSingleObject(h, INFINITE);
    CloseHandle(h);
    return 0;
}
```

Compare the returned TEB pointer with what the worker prints from inside (`NtCurrentTeb()`) — they should match exactly. The pattern is what `kernel32!CreateRemoteThreadEx` uses under the hood to populate the `lpThreadId` output and to set up post-create work such as registering the new thread with the Win32 subsystem.

---

## 20. Version Differences

| Version | Change |
|---------|--------|
| **Win 7** | `NtCreateThreadEx` exists but `PS_ATTRIBUTE_LIST` is narrower; no `BYPASS_PROCESS_FREEZE`, no `SKIP_LOADER_INIT`. |
| **Win 8.1** | Introduces `THREAD_CREATE_FLAGS_SKIP_LOADER_INIT`. `Wow64SuspendThread` made public. |
| **Win 10 1607** | `SetThreadDescription` added — the proper way to name threads. The pre-existing exception-based naming (`0x406D1388`) still works but is supplemental. |
| **Win 10 1809** | `THREAD_CREATE_FLAGS_BYPASS_PROCESS_FREEZE` for `PROCESS_FREEZE` (used by container/silo/UWP suspension). New process attribute `PROC_THREAD_ATTRIBUTE_COMPONENT_FILTER`. |
| **Win 11** | `SetProcessInformation(ProcessPowerThrottling)` accepts per-process EcoQoS hint; new threads inherit by default. |
| **Win 11 24H2** | UMS attribute removed from `PS_ATTRIBUTE_LIST` validation; using it returns `STATUS_NOT_SUPPORTED`. |

---

## 21. Pitfalls

1. **Stack reserve vs commit:** `dwStackSize == 0` uses the PE-header `SizeOfStackReserve` (default 1 MiB) and `SizeOfStackCommit` (default 4 KiB). Passing only `dwStackSize` with `STACK_SIZE_PARAM_IS_A_RESERVATION` makes it reserve; without the flag it is commit. A 16 MiB-commit thread is far more expensive than a 16 MiB-reserve thread, since commit charges against the page file.

2. **TerminateThread is unsafe:** it skips `THREAD_DETACH`, leaks locks, and can break the heap if the target is mid-`HeapAlloc`. Prefer cooperative cancellation via an event or `CancelSynchronousIo`.

3. **CreateRemoteThread to PPL/PP:** blocked by Protected Process Light. The call fails with `STATUS_INVALID_HANDLE` (or `ACCESS_DENIED`) before reaching the kernel-side create path.

4. **Wow64 thread context confusion:** `GetThreadContext` on a 32-bit thread from a 64-bit process returns the 64-bit context (the syscall trap frame). Use `Wow64GetThreadContext` + `WOW64_CONTEXT` for the 32-bit user context.

5. **THREAD_CREATE_FLAGS_HIDE_FROM_DEBUGGER:** hides debug events but does **not** hide ETW. Telemetry pipelines still see the thread create.

6. **DLL `DLL_THREAD_ATTACH`:** every loaded DLL's `DllMain` runs on every new thread — unless `DisableThreadLibraryCalls` was called or the thread was created with `SKIP_THREAD_ATTACH`. CRT init code in DLLs can be a measurable overhead on thread-heavy workloads.

7. **Initial APC ordering:** `QueueUserAPC` against a `CREATE_SUSPENDED` thread is delivered before `ntdll!LdrInitializeThunk` finishes if the APC is special. EarlyBird abuses this; defensive code should resist running user APCs before the loader is fully initialized.

---

## 22. WinDbg Commands (Bonus)

```
dt nt!_ETHREAD <addr>                           ; dump full ETHREAD
dt nt!_ETHREAD <addr> Win32StartAddress          ; original CreateThread entry
dt nt!_KTHREAD <addr> SuspendCount               ; current suspend depth
!thread <addr>                                   ; formatted thread summary
!thread <addr> 1e                                ; verbose + user stack
.thread <addr>                                   ; switch implicit thread
!ready                                           ; per-CPU ready queues (see all Standby/Ready)
~*k                                              ; all threads stacks (user-mode debugger)
~*e !teb                                         ; TEB for every thread in process
bp ntdll!NtCreateThreadEx                        ; break on native thread create
bp nt!PspCreateThread                            ; kernel-side: fires for every thread create
ba r1 nt!_KTHREAD+<SuspendCount offset>          ; hardware BP on suspend count changes
!process 0 4                                     ; all processes + their threads
dx @$curthread.KernelObject->Tcb.State           ; current thread's scheduler state
dx Debugger.Sessions.First().Processes.SelectMany(p => p.Threads).Where(t => t.KernelObject.Win32StartAddress != 0)
```

---

## 23. Quick Revision Summary (Bonus)

| # | Topic | Key Fact |
|---|-------|----------|
| 1 | `CreateThread` | → `CreateRemoteThreadEx(GetCurrentProcess())` → `NtCreateThreadEx` |
| 2 | `CreateRemoteThread` | Classical injection primitive; Sysmon Event 8 |
| 3 | Lifecycle | 11-step pipeline: `CreateThread` → kernel `PspCreateThread` → APC → `RtlUserThreadStart` → `BaseThreadInitThunk` → user code |
| 4 | `NtCreateThreadEx` | Native syscall; 11 params; `CreateFlags` bitmask; `PS_ATTRIBUTE_LIST` |
| 5 | `PS_ATTRIBUTE_LIST` | `PsAttributeClientId` (OUT TID), `PsAttributeTebAddress` (OUT TEB ptr) |
| 6 | `RtlCreateUserThread` | ntdll convenience wrapper over `NtCreateThreadEx` |
| 7 | Suspended start | `SuspendCount = 1`; `KiStartUserThread` blocks on `SuspendSemaphore`; `ResumeThread` releases |
| 8 | `PsCreateSystemThread` | Kernel-mode thread; runs at `PASSIVE_LEVEL`; must call `PsTerminateSystemThread` |
| 9 | Stack semantics | Reserve (1 MB default) vs commit (4 KiB default); guard page growth |
| 10 | Thread name | `SetThreadDescription` (1607+); legacy: exception `0x406D1388` |
| 11 | `TerminateThread` | Unsafe — skips `THREAD_DETACH`, leaks locks, may corrupt heap |
| 12 | Native equivalents | 15 Win32→Nt pairs; `NtSetInformationThread` is the catch-all |
| 13 | `BaseThreadInitThunk` | kernel32 shim: SEH + AppCompat hook; skipped with `/SUBSYSTEM:NATIVE` |
| 14 | Cross-process attach | `KeStackAttachProcess` swaps CR3 → map TEB + stack → `KeUnstackDetachProcess` |
| 15 | `THREAD_CREATE_FLAGS` | 8 flags; `SKIP_THREAD_ATTACH` + `SKIP_LOADER_INIT` + `HIDE_FROM_DEBUGGER` = ghost thread |
| 16 | Suspend count | Max 127; `SuspendThread` returns previous count; `Wow64SuspendThread` for 32-bit context |
| 17 | Detection | Cross-process callback mismatch; `Win32StartAddress` outside modules; `SKIP_THREAD_ATTACH` flag |
| 18 | `create_thread.cpp` | Dual demo: `CreateRemoteThread` + raw `NtCreateThreadEx` in-process |
| 19 | `create_thread_attrs.cpp` | `PS_ATTRIBUTE_LIST` demo: retrieve TID + TEB from kernel |
| 20 | Version changes | Win 8.1 `SKIP_LOADER_INIT`; 1607 `SetThreadDescription`; 1809 `BYPASS_PROCESS_FREEZE`; 24H2 UMS removed |
| 21 | Pitfalls | Reserve vs commit; `TerminateThread` unsafe; PPL blocks remote; Wow64 context trap; EarlyBird APC |

---

*Diagrams:*
- [`assets/Lesson-02-thread-creation-pipeline.svg`](assets/Lesson-02-thread-creation-pipeline.svg) — Full lifecycle from CreateThread through kernel to user code entry
- [`assets/Lesson-02-flags-detection-crossproc.svg`](assets/Lesson-02-flags-detection-crossproc.svg) — THREAD_CREATE_FLAGS enum, cross-process machinery, detection signals, suspend mechanics
