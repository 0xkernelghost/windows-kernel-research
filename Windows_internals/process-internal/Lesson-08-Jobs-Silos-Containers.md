# Lesson 08 — Jobs, Silos & Containers

> **Goal**: understand `_EJOB`, nested jobs, Server Silos (the basis of Windows containers), AppContainer, and how each isolates processes.

---

## Job Objects

![Job, Silo, Container](assets/Lesson-08-job-silo-server-silo.svg)

A Job is a kernel object that groups one or more processes and applies common limits and policies. Useful for:

- Resource quotas (memory, CPU time, I/O bandwidth).
- UI restrictions (no clipboard, no `SetWindowsHookEx`, no global atoms).
- Forced termination of all members on close.
- Processor affinity / scheduling class.

`HANDLE CreateJobObjectW(LPSECURITY_ATTRIBUTES, LPCWSTR name)` creates one. `AssignProcessToJobObject(hJob, hProc)` adds a process.

---

## Limits

```c
JOBOBJECT_EXTENDED_LIMIT_INFORMATION info = {0};
info.BasicLimitInformation.LimitFlags =
    JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE |
    JOB_OBJECT_LIMIT_PROCESS_MEMORY     |
    JOB_OBJECT_LIMIT_ACTIVE_PROCESS;
info.ProcessMemoryLimit = 100 * 1024 * 1024;   // 100MB per process
info.BasicLimitInformation.ActiveProcessLimit = 5;

SetInformationJobObject(hJob, JobObjectExtendedLimitInformation, &info, sizeof(info));
```

---

## UI Restrictions

```c
JOBOBJECT_BASIC_UI_RESTRICTIONS ui;
ui.UIRestrictionsClass =
    JOB_OBJECT_UILIMIT_HANDLES |
    JOB_OBJECT_UILIMIT_READCLIPBOARD |
    JOB_OBJECT_UILIMIT_WRITECLIPBOARD |
    JOB_OBJECT_UILIMIT_SYSTEMPARAMETERS |
    JOB_OBJECT_UILIMIT_DESKTOP;
SetInformationJobObject(hJob, JobObjectBasicUIRestrictions, &ui, sizeof(ui));
```

---

## IOCP Completion

You can register an IOCP to receive notifications when processes are added/removed/exited:

```c
JOBOBJECT_ASSOCIATE_COMPLETION_PORT cp = { ctx, hCompletionPort };
SetInformationJobObject(hJob, JobObjectAssociateCompletionPortInformation, &cp, sizeof(cp));
GetQueuedCompletionStatus(hCompletionPort, ...);
```

---

## Nested Jobs (Win 8+)

Before Win 8, a process could be in only one job. Win 8+ allows nesting: a process can be in a tree of jobs. Each level applies its limits intersected with parent's.

Internally each `_EPROCESS` has a single `Job` pointer plus a `JobLinks` `LIST_ENTRY` threaded through that job's `ProcessListHead`. Nested-job support didn't add a second `Job` field — instead, `_EJOB.ParentJob` chains the tree, and `PsGetProcessJob` returns the deepest (innermost) job a process belongs to. When you call `AssignProcessToJobObject` against a process that's already in a job, the kernel checks that the new job is a descendant of the existing one (or vice versa) and reorders the chain via `PspJobInsertProcess`. If the new job conflicts with the existing hierarchy, you get `STATUS_ACCESS_DENIED`. A subtle consequence: `IsProcessInJob(hProc, hJob)` returns `TRUE` even if `hJob` is an ancestor of the process's direct job — useful for "is this process anywhere in my sandbox?" queries.

`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` deserves its own callout: the kill happens not just when the handle closes via `CloseHandle`, but when the **last open handle** to the job closes anywhere in the system. If you create a named job with `CreateJobObjectW(NULL, L"\\BaseNamedObjects\\Sandbox")` and any other process holds a handle to that name, your `CloseHandle` won't trigger termination. The kernel-side mechanic is `PspExitProcessFromJob` invoked from `IopProcessRundown` on the job object. Sandbox authors use this to guarantee orphan-cleanup: if their controller crashes, the OS unwinds the job and tears down the sandboxed children for free.

---

## `_EJOB` Structure (Top-Level)

```
+0x000 Event : KEVENT
+0x040 ProcessListHead : LIST_ENTRY  (linked via EPROCESS.JobLinks)
+0x050 BasicLimits / LimitFlags
+0x080 IoInfo
+0x0A0 ProcessMemoryLimit, JobMemoryLimit
+0x0C0 UIRestrictionsClass : ULONG
+0x100 NetRateControl, CpuRateControl, IoRateControl (Win10+)
+0x150 SchedulingClass
```

---

## Server Silos — The Basis of Windows Containers

A Server Silo is a special kind of job that creates a separate OS namespace. Components per silo:

- Its own Object Manager namespace — different `\??`, `\BaseNamedObjects`.
- Its own session + LSA.
- Its own services table (a separate `services.exe`).
- Its own registry (hive overlay).
- Network compartments (NSI silo).

Created via `NtSetInformationJobObject(JobObjectCreateSilo)`. The host service is `vmcompute.exe` (Host Compute Service, HCS).

---

## Container Types

- **Argon** (process-isolated) — silo only; kernel shared with host. Lower overhead but weaker isolation.
- **Xenon** (Hyper-V isolated) — silo + dedicated Hyper-V utility VM. Strong isolation.

---

## Why Use Silos

Run multiple "logical Windows servers" inside one OS image (lower overhead than full VM). The basis of:

- Windows Server Containers (Argon).
- Hyper-V Containers (Xenon).
- Docker Desktop on Windows uses both.

---

## AppContainer — The User-Mode Sandbox

Used by:

- UWP apps (Microsoft Store).
- Microsoft Edge sandbox.
- Office Protected View.
- WDAG (Windows Defender Application Guard) — combines AppContainer + Hyper-V.

An AppContainer process has:

- A **Lowbox token** — a special token derived from the user with:
  - Integrity Level = Low.
  - A Package SID (`S-1-15-2-...`) derived from the AppId.
  - Capability SIDs (`S-1-15-3-...`) for resources (e.g., `internetClient`, `picturesLibrary`).
- Restricted access — every resource access checks DACL with the Lowbox SID + capability SIDs.
- Reduced privileges.
- Optional Less Privileged AppContainer (LPAC).

Create:

```c
SID_AND_ATTRIBUTES caps[1] = { ... };  // capabilities
HANDLE token;
CreateAppContainerToken(...);
NtCreateLowBoxToken(&token, ...);
```

Used in conjunction with `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES` in `CreateProcessW`.

---

## Comparison

| Mechanism | Isolation level | Use case |
|---|---|---|
| Job (no silo) | Resource limits, UI restrictions, killable as group | Sandbox-lite, app management |
| AppContainer | Token-based ACL restrictions + Low IL | UWP, Edge sandbox |
| Server Silo (Argon) | Namespace isolation, kernel shared | Windows Containers |
| Hyper-V Container (Xenon) | Full VM | Untrusted workloads |

---

## Inspecting

```powershell
PS> Get-Process | Where-Object {$_.JobObject -ne $null} | Format-List ...
```

```
0: kd> !process <addr>
   Job: ffffaa1234567890   ← if non-zero, process is in a job
0: kd> dt nt!_EJOB ffffaa1234567890
```

---

## APIs Reference

| API | Layer | Purpose |
|---|---|---|
| `CreateJobObjectW` | Win32 | Create job |
| `AssignProcessToJobObject` | Win32 | Add process |
| `SetInformationJobObject` | Win32 | Set limits/policies |
| `QueryInformationJobObject` | Win32 | Read |
| `IsProcessInJob` | Win32 | Check membership |
| `TerminateJobObject` | Win32 | Kill all in job |
| `NtCreateJobObject` | Native | |
| `NtAssignProcessToJobObject` | Native | |
| `NtCreateLowBoxToken` | Native | AppContainer token |
| `NtSetInformationJobObject(JobObjectCreateSilo)` | Native | Server Silo |

---

## Code in Practice — sandbox_job.cpp

The 05-create-job.cpp sample shows the basics of a job. This snippet builds a stricter sandbox: a job with `KILL_ON_JOB_CLOSE`, a per-process memory cap, an active-process cap, and a child-process limit, then spawns a child inside the job atomically via `PROC_THREAD_ATTRIBUTE_JOB_LIST`. The atomic assignment closes the race where a child briefly runs outside the job between `CreateProcess` and `AssignProcessToJobObject`.

```cpp
// cl /EHsc /std:c++17 sandbox_job.cpp
#include <windows.h>
#include <stdio.h>

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { wprintf(L"usage: %s <child.exe>\n", argv[0]); return 1; }

    HANDLE hJob = CreateJobObjectW(NULL, NULL);
    if (!hJob) { wprintf(L"CreateJobObject %lu\n", GetLastError()); return 2; }

    JOBOBJECT_EXTENDED_LIMIT_INFORMATION jeli = {};
    jeli.BasicLimitInformation.LimitFlags =
        JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE |
        JOB_OBJECT_LIMIT_PROCESS_MEMORY    |
        JOB_OBJECT_LIMIT_ACTIVE_PROCESS    |
        JOB_OBJECT_LIMIT_BREAKAWAY_OK;
    jeli.ProcessMemoryLimit                = 64ULL * 1024 * 1024;  // 64MB
    jeli.BasicLimitInformation.ActiveProcessLimit = 3;

    if (!SetInformationJobObject(hJob,
            JobObjectExtendedLimitInformation, &jeli, sizeof(jeli))) {
        wprintf(L"SetInformationJobObject %lu\n", GetLastError());
        return 3;
    }

    // Atomic job assignment at create-time via attribute list.
    SIZE_T sz = 0;
    InitializeProcThreadAttributeList(NULL, 1, 0, &sz);
    auto attrs = (LPPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(GetProcessHeap(), 0, sz);
    InitializeProcThreadAttributeList(attrs, 1, 0, &sz);

    HANDLE jobs[1] = { hJob };
    UpdateProcThreadAttribute(attrs, 0,
        PROC_THREAD_ATTRIBUTE_JOB_LIST, jobs, sizeof(jobs), NULL, NULL);

    STARTUPINFOEXW si = {};
    si.StartupInfo.cb = sizeof(si);
    si.lpAttributeList = attrs;
    PROCESS_INFORMATION pi = {};

    WCHAR cmd[MAX_PATH * 2];
    wcsncpy_s(cmd, argv[1], _TRUNCATE);

    if (!CreateProcessW(NULL, cmd, NULL, NULL, FALSE,
            EXTENDED_STARTUPINFO_PRESENT | CREATE_SUSPENDED,
            NULL, NULL, &si.StartupInfo, &pi)) {
        wprintf(L"CreateProcess %lu\n", GetLastError());
        return 4;
    }

    BOOL inJob = FALSE;
    IsProcessInJob(pi.hProcess, hJob, &inJob);
    wprintf(L"Child PID %lu in-job=%d\n", pi.dwProcessId, inJob);

    ResumeThread(pi.hThread);
    WaitForSingleObject(pi.hProcess, INFINITE);

    DeleteProcThreadAttributeList(attrs);
    HeapFree(GetProcessHeap(), 0, attrs);
    CloseHandle(pi.hThread);
    CloseHandle(pi.hProcess);
    CloseHandle(hJob);  // KILL_ON_JOB_CLOSE — any survivors die here
    return 0;
}
```

**What to look for**: `IsProcessInJob` reports `TRUE` immediately — the child is in the job before its first instruction runs, eliminating the breakaway race. Try running `sandbox_job.exe "cmd.exe /c start cmd.exe & start cmd.exe & start cmd.exe & start cmd.exe"` — the fourth `start` fails because `ActiveProcessLimit = 3`. Try allocating a 200MB heap inside the child — `HeapAlloc` returns `NULL` once you cross 64MB private commit. Finally, kill the parent abruptly: the entire job tree dies with it, even orphaned grandchildren, because the kernel's `IopProcessRundown` invoked `PspExitProcessFromJob` when the last handle closed.

---

## JOB_OBJECT_LIMIT_* Complete Flag Table

| Flag | Value | Effect |
|---|---|---|
| `JOB_OBJECT_LIMIT_WORKINGSET` | `0x0001` | Apply MinimumWorkingSetSize/MaximumWorkingSetSize to every process |
| `JOB_OBJECT_LIMIT_PROCESS_TIME` | `0x0002` | Per-process CPU time limit |
| `JOB_OBJECT_LIMIT_JOB_TIME` | `0x0004` | Aggregate CPU time across all processes |
| `JOB_OBJECT_LIMIT_ACTIVE_PROCESS` | `0x0008` | Cap on simultaneous member processes |
| `JOB_OBJECT_LIMIT_AFFINITY` | `0x0010` | Force a CPU affinity mask |
| `JOB_OBJECT_LIMIT_PRIORITY_CLASS` | `0x0020` | Force a priority class |
| `JOB_OBJECT_LIMIT_PRESERVE_JOB_TIME` | `0x0040` | Don't reset JobTime on SetInformationJobObject |
| `JOB_OBJECT_LIMIT_SCHEDULING_CLASS` | `0x0080` | Force a scheduling class (0..9) |
| `JOB_OBJECT_LIMIT_PROCESS_MEMORY` | `0x0100` | Per-process VM cap |
| `JOB_OBJECT_LIMIT_JOB_MEMORY` | `0x0200` | Aggregate VM cap (deprecated alias of JOB_MEMORY_HIGH) |
| `JOB_OBJECT_LIMIT_DIE_ON_UNHANDLED_EXCEPTION` | `0x0400` | Disable default error handlers for member processes |
| `JOB_OBJECT_LIMIT_BREAKAWAY_OK` | `0x0800` | Allow children to break away with `CREATE_BREAKAWAY_FROM_JOB` |
| `JOB_OBJECT_LIMIT_SILENT_BREAKAWAY_OK` | `0x1000` | Children break away by default (no flag needed) |
| `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` | `0x2000` | Kill all member processes when last handle closes |
| `JOB_OBJECT_LIMIT_SUBSET_AFFINITY` | `0x4000` | Allow subset of job affinity |
| `JOB_OBJECT_LIMIT_JOB_MEMORY_LOW` | `0x8000` | Soft limit (low watermark) |
| `JOB_OBJECT_LIMIT_JOB_READ_BYTES` | `0x10000` | I/O read bytes cap (Win10+) |
| `JOB_OBJECT_LIMIT_JOB_WRITE_BYTES` | `0x20000` | I/O write bytes cap (Win10+) |
| `JOB_OBJECT_LIMIT_RATE_CONTROL` | `0x40000` | CPU rate control (deprecated; use CpuRateControl) |
| `JOB_OBJECT_LIMIT_CPU_RATE_CONTROL` | `0x80000` | CpuRateControlInformation in effect |
| `JOB_OBJECT_LIMIT_IO_RATE_CONTROL` | `0x100000` | IoRateControlInformation in effect |
| `JOB_OBJECT_LIMIT_NET_RATE_CONTROL` | `0x200000` | NetRateControlInformation in effect |

---

## JOBOBJECT_BASIC_UI_RESTRICTIONS Flags

| Flag | Effect |
|---|---|
| `JOB_OBJECT_UILIMIT_HANDLES` | Block use of USER handles owned outside the job |
| `JOB_OBJECT_UILIMIT_READCLIPBOARD` | Cannot read clipboard |
| `JOB_OBJECT_UILIMIT_WRITECLIPBOARD` | Cannot write clipboard |
| `JOB_OBJECT_UILIMIT_SYSTEMPARAMETERS` | Cannot call `SystemParametersInfo` |
| `JOB_OBJECT_UILIMIT_DISPLAYSETTINGS` | Cannot change display settings |
| `JOB_OBJECT_UILIMIT_GLOBALATOMS` | Cannot use global atoms |
| `JOB_OBJECT_UILIMIT_DESKTOP` | Cannot create desktops or switch them |
| `JOB_OBJECT_UILIMIT_EXITWINDOWS` | Cannot call `ExitWindowsEx` |

These map to bits in `_EJOB.UIRestrictionsClass`. The UI restrictions were the original sandbox primitive — Chrome's first sandbox used them before AppContainer existed.

---

## `_EJOB` Full Layout (Win11 24H2)

```
+0x000 Event                  : _KEVENT                  // signalled when job state changes
+0x040 JobLock                : _ERESOURCE
+0x080 ProcessListHead        : _LIST_ENTRY              // threaded via EPROCESS.JobLinks
+0x090 JobList                : _LIST_ENTRY              // links into sibling jobs
+0x0a0 ParentJob              : Ptr64 _EJOB              // nesting parent
+0x0a8 RootJob                : Ptr64 _EJOB              // topmost ancestor
+0x0b0 IteratorList           : _LIST_ENTRY              // active enumerators
+0x0c0 TotalUserTime          : _LARGE_INTEGER
+0x0c8 TotalKernelTime        : _LARGE_INTEGER
+0x0d0 TotalCycleTime         : _LARGE_INTEGER
+0x0d8 ThisPeriodTotalUserTime: _LARGE_INTEGER
+0x0e0 ThisPeriodTotalKernelTime: _LARGE_INTEGER
+0x0e8 TotalContextSwitches   : Uint8B
+0x0f0 TotalPageFaultCount    : Uint4B
+0x0f4 TotalProcesses         : Uint4B
+0x0f8 ActiveProcesses        : Uint4B
+0x0fc TotalTerminatedProcesses : Uint4B
+0x100 PerProcessUserTimeLimit: _LARGE_INTEGER
+0x108 PerJobUserTimeLimit    : _LARGE_INTEGER
+0x110 MinimumWorkingSetSize  : Uint8B
+0x118 MaximumWorkingSetSize  : Uint8B
+0x120 LimitFlags             : Uint4B                   // JOB_OBJECT_LIMIT_* (see table)
+0x124 ActiveProcessLimit     : Uint4B
+0x128 Affinity               : _KAFFINITY_EX
+0x158 AccessState            : Ptr64 _ACCESS_STATE
+0x160 AccessStateQuotaReference : Ptr64 Void
+0x168 UIRestrictionsClass    : Uint4B                   // UILIMIT_* bits
+0x16c EndOfJobTimeAction     : Uint4B
+0x170 CompletionPort         : Ptr64 Void               // IOCP for notifications
+0x178 CompletionKey          : Ptr64 Void
+0x180 CompletionCount        : Uint4B
+0x184 SessionId              : Uint4B
+0x188 SchedulingClass        : Uint4B
+0x190 ReadOperationCount     : Uint8B
+0x198 WriteOperationCount    : Uint8B
+0x1a0 OtherOperationCount    : Uint8B
+0x1a8 ReadTransferCount      : Uint8B
+0x1b0 WriteTransferCount     : Uint8B
+0x1b8 OtherTransferCount     : Uint8B
+0x1c0 ProcessMemoryLimit     : Uint8B
+0x1c8 JobMemoryLimit         : Uint8B
+0x1d0 JobTotalMemoryUsed     : Uint8B
+0x1d8 PeakProcessMemoryUsed  : Uint8B
+0x1e0 PeakJobMemoryUsed      : Uint8B
+0x1f0 EffectiveLimitFlags    : Uint4B
+0x1f4 EffectiveMinimumWorkingSetSize : Uint8B
+0x1fc EffectiveMaximumWorkingSetSize : Uint8B
+0x230 CpuRateControl         : _JOBOBJECT_CPU_RATE_CONTROL_INFORMATION
+0x250 NetRateControl         : _JOBOBJECT_NET_RATE_CONTROL_INFORMATION
+0x290 IoRateControl          : _JOBOBJECT_IO_RATE_CONTROL_INFORMATION
+0x2b8 IoAttributionContext   : Ptr64 _PSP_STORAGE
+0x350 Silo                   : Ptr64 _ESILO             // non-NULL if this job is a silo
+0x358 SiloContext            : _JOB_SILO_CONTEXT        // namespace, registry redirection, ...
+0x420 NotificationFilterBits : Uint8B
+0x428 SectionObject          : Ptr64 _SECTION_OBJECT
+0x430 SharedCommitCharge     : Uint8B
```

The `Silo` pointer is what differentiates a plain job from a Server Silo. `ESILO` is itself a kernel object type (`SiloObjectType`) that owns the silo's object-manager root, registry redirection table, services table, and DNS/NetBIOS settings. Each silo has its own `\BaseNamedObjects`, `\Sessions`, `\GLOBAL??` directories.

---

## `_ESILO` (Server Silo) Layout

```
+0x000 Header              : _OBJECT_HEADER
+0x030 Job                 : Ptr64 _EJOB               // back-pointer
+0x038 SiloRootDirectory   : Ptr64 _OBJECT_DIRECTORY   // namespace root
+0x040 ReferenceCount      : Uint4B
+0x044 Flags               : Uint4B
+0x048 SiloIdentifier      : Uint8B
+0x050 SiloDeviceMap       : Ptr64 _DEVICE_MAP         // device letters
+0x058 SecuritySource      : Ptr64 _SECURITY_DESCRIPTOR
+0x060 SiloHives           : _LIST_ENTRY               // registry hive overlays
+0x070 NameMapping         : _LIST_ENTRY               // object name redirection
+0x080 NetworkCompartment  : Uint4B                    // NSI compartment id
+0x088 InitialServices     : Ptr64 _SCM_DATABASE       // services.exe table snapshot
```

`SiloRootDirectory` is the magic field — it's a separate `\` root for the silo. Calls to `NtOpenFile(L"\\??\\C:\\")` from inside the silo resolve via this directory, which may be redirected to a layer file on disk. Server Containers (Argon) use this for the writable scratch space; the read-only image layers come from the host's `\BaseLayer`.

---

## Silo Creation Call Graph

![Silo Architecture](assets/Lesson-08-silo-architecture.svg)

```
NtSetInformationJobObject(hJob, JobObjectCreateSilo, NULL, 0)
 │  required: caller has SeTcbPrivilege OR is in PPL-Windows
 │
 ├─ PspCreateSilo
 │   │ allocate ESILO (ObCreateObject(SiloObjectType))
 │   │ set Job->Silo = silo
 │   │ ObInitializeSiloDirectory       // \BaseNamedObjects, \Sessions, \GLOBAL??
 │   │ CmCreateSiloRegistryRedirection
 │   │ NSI silo compartment allocate
 │   └─ insert into PspSiloList (under PspSiloListLock)
 │
NtSetInformationJobObject(hJob, JobObjectInitializeSilo, &init, sizeof(init))
 │  populates the per-silo services snapshot, hives, namespace bindings
 │
HCS!HcsCreateContainer → vmcompute → calls these on a freshly-created job
```

`vmcompute.exe` (Host Compute Service) is the user-mode orchestrator for containers. Docker Desktop, Windows Sandbox, and Hyper-V Manager all interact with it via the HCS RPC interface (`Win32_HostComputeSystem` WMI + COM).

---

## AppContainer Lowbox Token Internals

```
NtCreateLowBoxToken(hExistingToken,
                    &PackageSid,            // S-1-15-2-...
                    nCapabilities, Caps,
                    nHandles, Handles,
                    &hLowboxToken)
 │
 ├─ SepCreateLowBoxToken
 │   │ duplicate base token
 │   │ allocate AppContainer lowbox number (per-package, system-wide)
 │   │ insert into SepLowBoxNumberTree (AVL by package SID)
 │   │ assign LowboxHandlesEntry for the namespace handles
 │   │ set TokenFlags |= TOKEN_LOWBOX
 │   │ apply ACL transform: every access check now includes Package SID + capability SIDs
 │   └─ return
```

The Package SID is derived from the AppId via SHA-2 — same AppId always yields same Package SID. Capability SIDs (`S-1-15-3-...`) are the well-known capabilities (`internetClient`, `picturesLibrary`, `documentsLibrary`, etc.) plus custom ones declared in the package manifest.

When an AppContainer process accesses a resource:

1. Kernel walks the resource's DACL.
2. For each ACE, checks if any of the token's SIDs (User, groups, Package SID, capability SIDs) match.
3. Adds the access bits granted.

So `picturesLibrary` capability adds an entry that matches the well-known capability SID, granting read access to `%USERPROFILE%\Pictures` ACL entries that explicitly enumerate that SID. Resources lacking the SID in their ACL are inaccessible.

---

## Capability SID List (Selected)

| Capability | SID |
|---|---|
| `internetClient` | `S-1-15-3-1` |
| `internetClientServer` | `S-1-15-3-2` |
| `privateNetworkClientServer` | `S-1-15-3-3` |
| `picturesLibrary` | `S-1-15-3-4` |
| `videosLibrary` | `S-1-15-3-5` |
| `musicLibrary` | `S-1-15-3-6` |
| `documentsLibrary` | `S-1-15-3-7` |
| `enterpriseAuthentication` | `S-1-15-3-8` |
| `sharedUserCertificates` | `S-1-15-3-9` |
| `removableStorage` | `S-1-15-3-10` |
| `appointments` | `S-1-15-3-11` |
| `contacts` | `S-1-15-3-12` |

LPAC adds `S-1-15-3-1024-...` (the "constrained capability" namespace) — these SIDs are explicitly required for any access, defaulting to deny.

---

## Variant B — Layered Sandbox (layered_sandbox.cpp)

Some sandboxes layer multiple isolation primitives. The snippet below builds: (1) a restricted token with most privileges stripped, (2) an AppContainer-style alternate desktop, and (3) a job with `KILL_ON_JOB_CLOSE`, `BREAKAWAY_OK`, UI restrictions, and an IOCP for notifications. This is closer to a real production sandbox shape.

```cpp
// cl /EHsc /std:c++17 layered_sandbox.cpp /link advapi32.lib user32.lib
#include <windows.h>
#include <stdio.h>

static HANDLE make_job() {
    HANDLE j = CreateJobObjectW(NULL, NULL);
    JOBOBJECT_EXTENDED_LIMIT_INFORMATION jeli = {};
    jeli.BasicLimitInformation.LimitFlags =
        JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE |
        JOB_OBJECT_LIMIT_DIE_ON_UNHANDLED_EXCEPTION |
        JOB_OBJECT_LIMIT_PROCESS_MEMORY |
        JOB_OBJECT_LIMIT_ACTIVE_PROCESS |
        JOB_OBJECT_LIMIT_BREAKAWAY_OK;
    jeli.ProcessMemoryLimit = 128ULL * 1024 * 1024;
    jeli.BasicLimitInformation.ActiveProcessLimit = 2;
    SetInformationJobObject(j, JobObjectExtendedLimitInformation, &jeli, sizeof(jeli));

    JOBOBJECT_BASIC_UI_RESTRICTIONS ui = {};
    ui.UIRestrictionsClass =
        JOB_OBJECT_UILIMIT_HANDLES | JOB_OBJECT_UILIMIT_READCLIPBOARD |
        JOB_OBJECT_UILIMIT_WRITECLIPBOARD | JOB_OBJECT_UILIMIT_GLOBALATOMS |
        JOB_OBJECT_UILIMIT_EXITWINDOWS | JOB_OBJECT_UILIMIT_DESKTOP;
    SetInformationJobObject(j, JobObjectBasicUIRestrictions, &ui, sizeof(ui));

    // CPU rate cap (10%)
    JOBOBJECT_CPU_RATE_CONTROL_INFORMATION cpu = {};
    cpu.ControlFlags = JOB_OBJECT_CPU_RATE_CONTROL_ENABLE |
                       JOB_OBJECT_CPU_RATE_CONTROL_HARD_CAP;
    cpu.CpuRate = 10 * 100;       // 0.01% units → 10%
    SetInformationJobObject(j, JobObjectCpuRateControlInformation, &cpu, sizeof(cpu));
    return j;
}

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { wprintf(L"usage: %s <child.exe>\n", argv[0]); return 1; }

    HANDLE iocp = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, 1);
    HANDLE hJob = make_job();

    JOBOBJECT_ASSOCIATE_COMPLETION_PORT cp = { (PVOID)0xCAFEBABE, iocp };
    SetInformationJobObject(hJob, JobObjectAssociateCompletionPortInformation,
        &cp, sizeof(cp));

    SIZE_T sz = 0;
    InitializeProcThreadAttributeList(NULL, 1, 0, &sz);
    auto attrs = (LPPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(GetProcessHeap(), 0, sz);
    InitializeProcThreadAttributeList(attrs, 1, 0, &sz);
    HANDLE jobs[1] = { hJob };
    UpdateProcThreadAttribute(attrs, 0,
        PROC_THREAD_ATTRIBUTE_JOB_LIST, jobs, sizeof(jobs), NULL, NULL);

    STARTUPINFOEXW si = {};
    si.StartupInfo.cb = sizeof(si);
    si.lpAttributeList = attrs;
    PROCESS_INFORMATION pi = {};

    WCHAR cmd[MAX_PATH * 2];
    wcsncpy_s(cmd, argv[1], _TRUNCATE);

    if (!CreateProcessW(NULL, cmd, NULL, NULL, FALSE,
            EXTENDED_STARTUPINFO_PRESENT, NULL, NULL, &si.StartupInfo, &pi)) {
        wprintf(L"CreateProcessW %lu\n", GetLastError());
        return 2;
    }

    wprintf(L"Sandboxed PID %lu — watching IOCP\n", pi.dwProcessId);
    for (;;) {
        DWORD bytes = 0; ULONG_PTR key = 0; LPOVERLAPPED ov = NULL;
        if (!GetQueuedCompletionStatus(iocp, &bytes, &key, &ov, INFINITE)) continue;
        DWORD msg = (DWORD)(ULONG_PTR)ov;
        wprintf(L"IOCP key=0x%llX msg=%lu bytes=%lu\n",
            (ULONGLONG)key, msg, bytes);
        if (msg == JOB_OBJECT_MSG_EXIT_PROCESS ||
            msg == JOB_OBJECT_MSG_ABNORMAL_EXIT_PROCESS) {
            wprintf(L"  process exited (PID %lu)\n", bytes);
            break;
        }
    }

    DeleteProcThreadAttributeList(attrs);
    HeapFree(GetProcessHeap(), 0, attrs);
    CloseHandle(pi.hThread); CloseHandle(pi.hProcess);
    CloseHandle(hJob); CloseHandle(iocp);
    return 0;
}
```

**What to look for**: the IOCP receives `JOB_OBJECT_MSG_NEW_PROCESS` when the child enters the job, `JOB_OBJECT_MSG_ACTIVE_PROCESS_LIMIT` if the child tries to spawn beyond the limit, `JOB_OBJECT_MSG_PROCESS_MEMORY_LIMIT` on VM overcommit, and `JOB_OBJECT_MSG_END_OF_PROCESS_TIME` on per-process CPU exhaustion. The CPU rate cap is visible in taskmgr — the child's CPU usage flatlines at 10% even if it loops `while(1)`.

---

## Worked Trace — Docker Desktop Windows Container Start

```
docker run mcr.microsoft.com/windows/nanoserver:ltsc2022 cmd /c hostname
```

1. Docker CLI talks to `dockerd` (Linux VM if Linux containers, otherwise Windows host service).
2. For a Windows container, `dockerd` calls HCS via the `Win32_HostComputeSystem` interface (`hcs.dll`).
3. HCS (`vmcompute.exe`) configures a fresh container:
   - Creates a job object.
   - `NtSetInformationJobObject(JobObjectCreateSilo)` — turns it into a silo.
   - `NtSetInformationJobObject(JobObjectInitializeSilo)` — populates namespace, registry, services.
   - Sets up the layer chain: read-only base layer (Nano image) + writable scratch layer (sparse VHD).
   - Allocates a network compartment via NSI.
4. HCS spawns `wininit.exe` inside the silo as the silo's "init". This wininit boots a stripped-down service set: `services.exe` (silo-scoped), `lsass.exe`, `csrss.exe`. Each of these has `_EJOB.Silo == myEsilo`.
5. The user's command (`cmd /c hostname`) is launched as a child of the silo's services.
6. From the host's perspective, `tasklist` shows the container processes with normal PIDs but their `_EPROCESS.Job->Silo` points to the silo's `ESILO`.
7. When the container exits, `vmcompute` calls `TerminateJobObject` — every silo member dies, the silo namespace is torn down, scratch VHD is discarded (unless `--commit`).

---

## Version Differences

| Version | Job/Silo/Container feature |
|---|---|
| Win2000 | Job objects introduced; basic limits + UI restrictions |
| Win2003 | Job IOCP notifications |
| WinXP | AppCompat layered atop jobs |
| Win7 | Job-aware Task Manager column |
| Win8 | Nested jobs; `PROC_THREAD_ATTRIBUTE_JOB_LIST` |
| Win8.1 | AppContainer (lowbox tokens) |
| Win10 1507 | CPU rate control |
| Win10 1607 | I/O and Network rate control |
| Win10 1607 (Server 2016) | Server Silos — Windows Containers |
| Win10 1709 | LPAC (less-privileged AppContainer) |
| Win10 1803 | Process-isolated container improvements |
| Win10 1809 | Windows Sandbox (Containers + dynamic image) |
| Win10 19H1 | BnoIsolation for app silos (BaseNamedObjects per-AppContainer) |
| Win11 21H2 | WDAG converged with Edge sandbox |
| Win11 22H2 | Win32 app isolation (preview) |
| Win11 23H2 | App isolation GA — combines AppContainer + lightweight Hyper-V |
| Win11 24H2 / Server 2025 | Pluton-attested silos for confidential containers |

---

## Detection / Forensic Angles

1. **`!job <addr>`** WinDbg — list job processes, limits, IOCP, silo pointer.
2. **`!silo`** — enumerate silos system-wide.
3. **`Get-WmiObject Win32_Process`** — basic enumeration; doesn't show job membership.
4. **Sysmon EID 1** — doesn't surface job info; correlate via process tree.
5. **EtwTi JobAssociate event** — fires on `AssignProcessToJobObject`; useful for sandbox-escape detection (when a process leaves the expected job).
6. **`OpenJobObjectW`** on a named job from another process — sometimes used to inject into another sandbox; restricted by job's ACL.
7. **Forensic**: a memory dump's `EPROCESS.Job` chain identifies sandboxed processes. Volatility `joblinks` plugin walks it.

---

## Pitfalls

1. **Closing the job handle while children run** — `KILL_ON_JOB_CLOSE` kills them. If you actually wanted them to outlive, set `BREAKAWAY_OK` and remove from job before close.
2. **Spawning into a job after `CreateProcess`** — there's a race window before `AssignProcessToJobObject`. Use `PROC_THREAD_ATTRIBUTE_JOB_LIST` for atomic assignment.
3. **Nested job limits intersect** — a child job's `JobMemoryLimit` is bounded by the parent's; you can't relax limits going down.
4. **AppContainer + `CreateProcess` without lowbox token** — the new process inherits the lowbox by default, but if you accidentally clear `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES`, the spawn fails with `ERROR_INVALID_PARAMETER`.
5. **Silos can't be created without TCB** — `JobObjectCreateSilo` requires `SeTcbPrivilege` or PPL-Windows. Normal admin is not enough.
6. **UI restrictions and child windows** — `JOB_OBJECT_UILIMIT_HANDLES` blocks the child from using USER handles created outside the job. A child that needs to draw to a parent-supplied window must not have this flag.
7. **CPU rate control rounding** — `CpuRate` is in 0.01% units, so 5000 = 50%. Specifying 10 gets you 0.1%, not 10%.
8. **`OpenJobObject` ACL** — by default named jobs have a permissive DACL; if you want isolation you must set an explicit `SECURITY_ATTRIBUTES` with a tight DACL on creation.

---

## WinDbg Commands

```
!job <addr>                                 ; list processes, limits, silo pointer
!silo                                       ; enumerate all silos
dt nt!_EJOB <addr>                          ; full structure dump
dt nt!_EJOB <addr> Silo                     ; check if silo (non-NULL)
dt nt!_EJOB <addr> LimitFlags               ; active limits
dt nt!_EJOB <addr> ProcessListHead          ; walk member processes
dt nt!_EJOB <addr> ParentJob                ; nesting chain
dt nt!_ESILO <addr>                         ; silo internals
dt nt!_ESILO <addr> SiloRootDirectory       ; namespace root
dt nt!_EPROCESS <addr> Job                  ; which job this process is in
bp nt!PspJobInsertProcess                   ; catch job assignment
bp nt!PspCreateSilo                         ; catch silo creation
```

---

## Quick Revision Summary

| Concept | Key Point |
|---|---|
| `_EJOB` | Kernel object grouping processes with common limits/policies |
| `ProcessListHead` | `LIST_ENTRY` linking member `EPROCESS.JobLinks` |
| Nested jobs (Win8+) | `ParentJob` chain; limits intersect going down |
| `KILL_ON_JOB_CLOSE` | Kills all members when **last** handle closes system-wide |
| `PROC_THREAD_ATTRIBUTE_JOB_LIST` | Atomic job assignment at create-time (no race) |
| Server Silo | `_EJOB.Silo → _ESILO` — separate namespace, registry, services |
| Argon vs Xenon | Process-isolated (shared kernel) vs Hyper-V isolated (own kernel) |
| `SiloRootDirectory` | Separate `\` root for silo — file/registry redirection |
| AppContainer | Lowbox token + Package SID + Capability SIDs + Low IL |
| `NtCreateLowBoxToken` | Creates lowbox token; `TOKEN_LOWBOX` flag set |
| Capability SIDs | `S-1-15-3-N` — grant access to specific resource categories |
| LPAC | `S-1-15-3-1024-...` — constrained capabilities, default deny |
| `vmcompute.exe` | Host Compute Service — orchestrates container lifecycle |
| `CpuRate` units | 0.01% — 5000 = 50%, not 50 |

![AppContainer Token Flow](assets/Lesson-08-appcontainer-token-flow.svg)

![Job Nesting & Limits](assets/Lesson-08-job-nesting-limits.svg)
