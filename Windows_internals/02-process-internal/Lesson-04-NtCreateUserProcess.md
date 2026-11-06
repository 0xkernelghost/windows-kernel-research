# Lesson 04 — Process Creation (Native — NtCreateUserProcess)

> **Goal**: Look at the native layer of process creation — `NtCreateUserProcess`, the kernel side (`PspAllocateProcess`, `PspInsertProcess`), and what each step does.

---

## NtCreateUserProcess Call Graph Diagram

![NtCreateUserProcess Call Graph](assets/Lesson-04-ntcreate-call-graph.svg)

---

## The Function (Vista+)

```c
NTSTATUS NTAPI NtCreateUserProcess(
    PHANDLE                ProcessHandle,
    PHANDLE                ThreadHandle,
    ACCESS_MASK            ProcessDesiredAccess,
    ACCESS_MASK            ThreadDesiredAccess,
    POBJECT_ATTRIBUTES     ProcessObjectAttributes,  // can be NULL
    POBJECT_ATTRIBUTES     ThreadObjectAttributes,
    ULONG                  ProcessFlags,             // PROCESS_CREATE_FLAGS_*
    ULONG                  ThreadFlags,              // THREAD_CREATE_FLAGS_*
    PRTL_USER_PROCESS_PARAMETERS ProcessParameters,
    PPS_CREATE_INFO        CreateInfo,
    PPS_ATTRIBUTE_LIST     AttributeList);           // attributes
```

`PS_ATTRIBUTE_LIST` is the kernel-side equivalent of `PROC_THREAD_ATTRIBUTE_LIST`. Each `PS_ATTRIBUTE` has an Attribute enum, Size, and either inline value or pointer.

---

## Important PS_ATTRIBUTE_*

| Attribute | Purpose |
|-----------|---------|
| `PsAttributeImageName` | Path to EXE |
| `PsAttributeParentProcess` | Parent (spoofing) |
| `PsAttributeToken` | Token to use for the new process |
| `PsAttributeClientId` | Returned PID/TID |
| `PsAttributeProtectionLevel` | PPL |
| `PsAttributeMitigationOptions` | Process mitigations |
| `PsAttributeJobList` | Assign to jobs |

---

## What the Kernel Does

```
NtCreateUserProcess
  → PspBuildCreateProcessContext            ← parses PS_ATTRIBUTE_LIST
  → opens EXE FILE_OBJECT (ObReferenceObjectByHandle / IoCreateFileEx)
  → creates SECTION_OBJECT for the EXE (NtCreateSection internal)
  → PspAllocateProcess
       → ObCreateObject(PsProcessType)        ← gets _EPROCESS
       → KeInitializeProcess(KPROCESS)
       → MmCreateProcessAddressSpace          ← allocates CR3, kernel mapping
       → MmInitializeProcessAddressSpace      ← maps ntdll, ApiSet, PEB, TEB
       → SeAssignPrimaryToken                 ← token
  → PspInsertProcess
       → inserts in PspCidTable               ← gives PID
       → inserts in ActiveProcessLinks
  → PspCreateThread (initial thread)
       → KiInitializeContextThread → trap frame → RIP = LdrInitializeThunk
  → PspCallProcessNotifyRoutines (creation)   ← drivers see this
  → returns PROCESS handle, THREAD handle
```

### PspBuildCreateProcessContext — Early Validation

`PspBuildCreateProcessContext` is where mitigation policies, signing requirements, and the protection level get baked into the in-progress `_EPROCESS` before the section is even opened. That's why a `PsAttributeProtectionLevel` requesting WinTcb on an unsigned EXE fails with `STATUS_INVALID_IMAGE_HASH` instantly — the section open is short-circuited.

The `PsAttributeChpe` (Compiled Hybrid PE) attribute handles ARM64EC binaries on ARM64; on x64 it's silently ignored. Across builds, ntoskrnl adds new `PS_ATTRIBUTE_*` values almost every release — `PsAttributeBnoIsolation` (Win10 1809), `PsAttributeMachineType` (Win11), `PsAttributeComponentFilter` (Win11 22H2) — so production tooling that calls `NtCreateUserProcess` directly should validate the attribute list length against the running build's `KUSER_SHARED_DATA.NtBuildNumber`.

### Image-Load Callback Ordering Quirk

Between `PspAllocateProcess` and `PspInsertProcess`, the kernel calls `PsCallImageNotifyRoutines` for the primary image but **not yet for ntdll** — that fires from the loader's first call to `NtMapViewOfSection` inside the new process.

This single ordering quirk is what some **bootkit-style implants abuse**: by patching `EPROCESS.Win32Process` or installing an APC on the initial thread before user-mode runs, the implant gets execution before the first image-load callback ever sees ntdll. EDRs counter this with `PsSetCreateProcessNotifyRoutineEx2` and pre-create handle interception via `ObRegisterCallbacks` on the PROCESS object type.

---

## What Happens in the New Process

Initial thread wakes up at `LdrInitializeThunk` (in user-mode ntdll). Then:

1. **`LdrpInitialize`** — sets up basic state.
2. **`LdrpInitializeProcess`**:
   - Walks IAT for static imports → loads each dependent DLL.
   - Calls `DllMain(DLL_PROCESS_ATTACH)` of each.
   - Runs TLS callbacks (`.tls` section) — common code-execution trick for malware.
   - Jumps to `AddressOfEntryPoint` of the EXE → typically `mainCRTStartup` → `main()`.

If `CREATE_SUSPENDED`, the thread is suspended just before this — handle returned to caller. Caller can:

- Modify memory before execution starts (process hollowing, thread injection, etc.).
- Resume with `ResumeThread`.

---

## Process Hollowing Diagram

![Process Hollowing](assets/Lesson-04-process-hollowing.svg)

## Process Hollowing — How It Works

Classic technique:

1. `CreateProcessW(L"legitimate.exe", ..., CREATE_SUSPENDED, ..., &pi)`.
2. `NtUnmapViewOfSection(pi.hProcess, ImageBaseAddress)` — unmaps the EXE.
3. `VirtualAllocEx(pi.hProcess, ImageBaseAddress, ...)` — allocates with same base.
4. `WriteProcessMemory(pi.hProcess, ...)` — writes attacker PE (sections).
5. `SetThreadContext(pi.hThread, ...)` — points RIP to attacker entry.
6. `ResumeThread(pi.hThread)`.

The process appears to OS as `legitimate.exe` but executes attacker code.

**Detection**: image-load ETW events show original mapping, but in-memory image is different. Memory scan + image hash comparison catches this.

---

## Useful Native APIs in Process Creation Context

| API | Use |
|-----|-----|
| `NtCreateUserProcess` | Modern create |
| `NtCreateProcessEx` | Legacy (deprecated) |
| `NtCreateProcess` | Even older |
| `RtlCreateProcessParametersEx` | Build the `RTL_USER_PROCESS_PARAMETERS` |
| `RtlCreateUserProcess` | High-level wrapper around `NtCreateUserProcess` |
| `NtTerminateProcess` | Kill |
| `NtSuspendProcess` / `NtResumeProcess` | All-threads suspend |
| `NtQueryInformationProcess` | Query ProcessBasic, ProcessHandleCount, ProcessProtection, etc. |
| `NtSetInformationProcess` | Set various |

---

## Driver-Side Process Creation

In a driver, you don't call `NtCreateUserProcess` — instead, use `RtlCreateUserProcess` (which wraps it) or build IRPs to call into the I/O layer to create a worker process.

For system threads (kernel-mode), use `PsCreateSystemThread` — these threads run inside the System process.

---

## Detection Touchpoints

1. **`PsSetCreateProcessNotifyRoutineEx`** (driver) — called both at creation (`Create=TRUE`) and exit (`Create=FALSE`).
2. **ETW `Microsoft-Windows-Kernel-Process`** Event 1.
3. **ETW Threat Intelligence** — for protected processes.
4. **Sysmon Event 1** (uses ETW above).
5. **WMI `__InstanceCreationEvent Win32_Process`**.
6. **EDR ELAM driver** (boot-time).

---

## Code in Practice — native_spawn.cpp (RtlCreateUserProcess)

Calling `NtCreateUserProcess` raw is a sizable wrench job — you must build `RTL_USER_PROCESS_PARAMETERS`, populate a `PS_CREATE_INFO`, and assemble a `PS_ATTRIBUTE_LIST` with at least the image-name and client-id attributes. The shorter, real-world approach to "bypass kernel32's `CreateProcessInternalW`" is `RtlCreateUserProcess` — a thin ntdll wrapper that does the parameter packing for you but still avoids kernel32/kernelbase entirely. Useful when you want to skip CSRSS notification or shim engine entry.

```cpp
// cl /EHsc /std:c++17 native_spawn.cpp /link ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

typedef struct _RTL_USER_PROCESS_INFORMATION {
    ULONG Length;
    HANDLE ProcessHandle;
    HANDLE ThreadHandle;
    CLIENT_ID ClientId;
    SECTION_IMAGE_INFORMATION ImageInformation;
} RTL_USER_PROCESS_INFORMATION, *PRTL_USER_PROCESS_INFORMATION;

extern "C" {
NTSTATUS NTAPI RtlCreateProcessParametersEx(
    PRTL_USER_PROCESS_PARAMETERS *pp, PUNICODE_STRING ImagePathName,
    PUNICODE_STRING DllPath, PUNICODE_STRING CurrentDirectory,
    PUNICODE_STRING CommandLine, PVOID Environment,
    PUNICODE_STRING WindowTitle, PUNICODE_STRING DesktopInfo,
    PUNICODE_STRING ShellInfo, PUNICODE_STRING RuntimeData, ULONG Flags);

NTSTATUS NTAPI RtlCreateUserProcess(
    PUNICODE_STRING ImagePath, ULONG ObjectAttributes,
    PRTL_USER_PROCESS_PARAMETERS pp,
    PSECURITY_DESCRIPTOR ProcSD, PSECURITY_DESCRIPTOR ThreadSD,
    HANDLE ParentProcess, BOOLEAN InheritHandles,
    HANDLE DebugPort, HANDLE TokenHandle,
    PRTL_USER_PROCESS_INFORMATION ProcessInfo);

VOID NTAPI RtlInitUnicodeString(PUNICODE_STRING, PCWSTR);
NTSTATUS NTAPI NtResumeThread(HANDLE, PULONG);
NTSTATUS NTAPI RtlDestroyProcessParameters(PRTL_USER_PROCESS_PARAMETERS);
}

int wmain(void) {
    UNICODE_STRING image, cmdline;
    RtlInitUnicodeString(&image, L"\\??\\C:\\Windows\\System32\\notepad.exe");
    RtlInitUnicodeString(&cmdline, L"notepad.exe");

    PRTL_USER_PROCESS_PARAMETERS pp = NULL;
    NTSTATUS s = RtlCreateProcessParametersEx(&pp, &image, NULL, NULL,
        &cmdline, NULL, NULL, NULL, NULL, NULL, 0x01 /* RTL_USER_PROC_PARAMS_NORMALIZED */);
    if (s < 0) { wprintf(L"RtlCreateProcessParametersEx 0x%08lX\n", s); return 1; }

    RTL_USER_PROCESS_INFORMATION pi = { sizeof(pi) };
    s = RtlCreateUserProcess(&image, OBJ_CASE_INSENSITIVE, pp,
        NULL, NULL, NULL, FALSE, NULL, NULL, &pi);
    RtlDestroyProcessParameters(pp);
    if (s < 0) { wprintf(L"RtlCreateUserProcess 0x%08lX\n", s); return 2; }

    wprintf(L"Native spawn PID %llu TID %llu\n",
        (ULONGLONG)(ULONG_PTR)pi.ClientId.UniqueProcess,
        (ULONGLONG)(ULONG_PTR)pi.ClientId.UniqueThread);

    NtResumeThread(pi.ThreadHandle, NULL);
    WaitForSingleObject(pi.ProcessHandle, 5000);
    CloseHandle(pi.ProcessHandle);
    CloseHandle(pi.ThreadHandle);
    return 0;
}
```

**What to look for**: this path skips `BasepNotifyCsrss`, so the new process is unknown to CSRSS — that means it has no console (even with the CONSOLE subsystem flag), `GetConsoleWindow()` returns `NULL`, and `BaseSrvCreateProcess` never logs it. Sysmon Event 1 still fires because that's driven by the kernel process callback, but tools that key off CSRSS bookkeeping (older debuggers, classic taskmgr columns) may behave oddly. This is the same code path malware uses to launch children that don't show up cleanly in `tasklist.exe /v` (which queries CSRSS for window titles).

---

## Full Nt → Ps → Psp → Ke Call Graph (Annotated)

```
NtCreateUserProcess(...)                              [ntoskrnl, syscall entry]
 │  ProbeForRead on every user pointer (handles, OA, params, attr-list).
 │  Copies AttributeList into kernel pool (`PspAllocateAttributeList`).
 │
 ├─ PspBuildCreateProcessContext(&Ctx, AttrList, Flags, ParentHandle)
 │     │ parses PS_ATTRIBUTE_LIST entries into Ctx.Properties.
 │     │ resolves ParentProcess handle → PEPROCESS via ObReferenceObjectByHandle
 │     │ validates ProtectionLevel + MitigationOptions vs caller protection.
 │     │ acquires PspMitigationOptionsLock (push-lock) while baking policy.
 │     └─ returns Ctx with: SectionHandle=NULL, Token=NULL, Job list, ProtFlags.
 │
 ├─ PspOpenImageFileForExec(&Ctx)                    [acquires Ctx.FileObject]
 │     └─ IoCreateFileEx with FILE_SHARE_READ|DELETE, SL_OPEN_TARGET_DIRECTORY off.
 │
 ├─ NtCreateSection (internal) over the FILE_OBJECT  [returns SectionObject]
 │     │ Mm enforces ImageLoadConfig directory, CFG bitmap, CETShadowStack.
 │     │ MiVerifyImageHeader rejects malformed PE early.
 │     └─ section is image-mapped, copy-on-write, with PAGE_EXECUTE_WRITECOPY.
 │
 ├─ PspAllocateProcess(&Process, &Ctx, SectionObject)
 │     │ ObCreateObject(PsProcessType, &Process)        // _EPROCESS slab
 │     │ KeInitializeProcess(&Process->Pcb)             // KPROCESS embedded
 │     │ MmCreateProcessAddressSpace                    // new PML4, kernel half shared
 │     │ MmInitializeProcessAddressSpace                // maps ntdll, ApiSetMap, KUSER_SHARED_DATA, PEB
 │     │ PspSetupUserProcessAddressSpace               // RTL_USER_PROCESS_PARAMETERS copied into PEB
 │     │ SeAssignPrimaryToken                          // _TOKEN attached via EX_FAST_REF
 │     │ PspInheritJobs                                // walks parent jobs, links new EPROCESS into each
 │     └─ PspApplyMitigationOptions                    // sets EPROCESS.MitigationFlags / Flags2 / Flags3
 │
 ├─ PspInsertProcess(Process, ParentProcess)
 │     │ ExAcquirePushLockExclusive(&PspActiveProcessMutex)
 │     │ PspAssignPidAndTid(Process)                  // bumps PspCidTable
 │     │ InsertTailList(&PsActiveProcessHead, &Process->ActiveProcessLinks)
 │     │ ExReleasePushLockExclusive(&PspActiveProcessMutex)
 │     │ CmProcessCreate                              // hive references, Cm tracking
 │     └─ PspCallProcessNotifyRoutines(Process, /*Create=*/ TRUE, NotifyInfo)
 │
 ├─ PspCreateThread(InitialThread, Process, &Ctx)
 │     │ ObCreateObject(PsThreadType)
 │     │ KeInitThread                                  // KTHREAD body, kernel stack alloc
 │     │ KiInitializeContextThread                     // CONTEXT seeded: RIP = LdrInitializeThunk, CS=0x33 (Wow64=0x23)
 │     │ PspInsertThread                               // links into EPROCESS->ThreadListHead
 │     └─ PspCallThreadNotifyRoutines(Tid, /*Create=*/ TRUE)
 │
 └─ Returns to user with Process+Thread handles in caller's handle table.
```

---

## Locks Worth Memorising

| Lock | Type | Held When |
|------|------|-----------|
| `PspActiveProcessMutex` | `EX_PUSH_LOCK` | Walking/inserting `PsActiveProcessHead` |
| `PspCidTable->HandleTableLock` | `EX_PUSH_LOCK` | Allocating/recycling PIDs/TIDs |
| `PspNotifyRoutinesLock` | `EX_PUSH_LOCK` | Registering/firing notify callbacks |
| `Process->ProcessLock` | `EX_PUSH_LOCK` | Per-EPROCESS field updates (threads list, jobs) |
| `Process->Pcb.ProcessLock` | `KSPIN_LOCK` | KPROCESS scheduling state |
| `MmAddressSpaceMutex` | `KGUARDED_MUTEX` | Address-space mutation during `MmCreateProcessAddressSpace` |

---

## PROCESS_CREATE_FLAGS_* (NtCreateUserProcess) Full Table

| Constant | Value | Effect |
|----------|-------|--------|
| `PROCESS_CREATE_FLAGS_BREAKAWAY` | `0x00000001` | Detach from parent job (if `JOB_OBJECT_LIMIT_BREAKAWAY_OK` allows) |
| `PROCESS_CREATE_FLAGS_NO_DEBUG_INHERIT` | `0x00000002` | Don't inherit debug port |
| `PROCESS_CREATE_FLAGS_INHERIT_HANDLES` | `0x00000004` | Inherit inheritable handles from parent |
| `PROCESS_CREATE_FLAGS_OVERRIDE_ADDRESS_SPACE` | `0x00000008` | Replace child VA space (used by `NtCreateProcessEx` legacy) |
| `PROCESS_CREATE_FLAGS_LARGE_PAGES` | `0x00000010` | Map image with large pages (`SE_LOCK_MEMORY_PRIVILEGE` required) |
| `PROCESS_CREATE_FLAGS_LARGE_PAGE_SYSTEM_DLL` | `0x00000020` | Map ntdll with large pages |
| `PROCESS_CREATE_FLAGS_PROTECTED_PROCESS` | `0x00000040` | Spawn as Protected (signing check) |
| `PROCESS_CREATE_FLAGS_CREATE_SESSION` | `0x00000080` | Create new session (smss only) |
| `PROCESS_CREATE_FLAGS_INHERIT_FROM_PARENT` | `0x00000100` | Use parent's address space layout (forking-ish) |
| `PROCESS_CREATE_FLAGS_SUSPENDED` | `0x00000200` | Suspend initial thread |
| `PROCESS_CREATE_FLAGS_FORCE_BREAKAWAY` | `0x00000400` | Force breakaway even without job permission (TCB only) |
| `PROCESS_CREATE_FLAGS_MINIMAL` | `0x00000800` | Minimal process (no ntdll, no PEB) — used by memory compression, Pico |
| `PROCESS_CREATE_FLAGS_RELEASE_SECTION` | `0x00001000` | Drop the section after image map |

---

## THREAD_CREATE_FLAGS_*

| Constant | Value | Effect |
|----------|-------|--------|
| `CREATE_SUSPENDED` | `0x1` | Suspend initial thread |
| `SKIP_THREAD_ATTACH` | `0x2` | Skip `DllMain(DLL_THREAD_ATTACH)` for this thread |
| `HIDE_FROM_DEBUGGER` | `0x4` | Set `ETHREAD.CrossThreadFlags & PS_CROSS_THREAD_FLAGS_HIDEFROMDBG` — debuggers won't see thread-create/exit events |
| `HAS_SECURITY_DESCRIPTOR` | `0x10` | Thread has explicit SD |
| `ACCESS_CHECK_IN_TARGET` | `0x20` | Access check in target process context |
| `INITIAL_THREAD` | `0x80` | Marks as initial thread of process |

---

## _EPROCESS Create-Time Fields (Win11 24H2, Build 26100)

```
+0x000 Pcb                   : _KPROCESS
+0x438 ProcessLock           : _EX_PUSH_LOCK
+0x440 UniqueProcessId       : Ptr64 Void
+0x448 ActiveProcessLinks    : _LIST_ENTRY
+0x458 RundownProtect        : _EX_RUNDOWN_REF
+0x460 Flags2                : Uint4B          // see bit map below
+0x464 Flags                 : Uint4B          // legacy flag word
+0x468 CreateTime            : _LARGE_INTEGER  // KeQuerySystemTime() snap
+0x470 ProcessQuotaUsage     : [2] Uint8B
+0x480 InheritedFromUniqueProcessId : Ptr64 Void  // PPID
+0x488 Token                 : _EX_FAST_REF    // primary _TOKEN ptr (low 4 bits = refs)
+0x4a0 ImageFilePointer      : Ptr64 _FILE_OBJECT
+0x4a8 ImageFileName         : [15] UChar      // truncated 15-char name (PsGetProcessImageFileName)
+0x4c0 ImagePathHash         : Uint4B
+0x540 Peb                   : Ptr64 _PEB
+0x680 MitigationFlags       : Uint4B          // DEP, ASLR, CFG, …
+0x684 MitigationFlags2      : Uint4B          // CETShadowStack, RestrictBranch, …
+0x6a8 Job                   : Ptr64 _EJOB     // innermost job; chain via _EJOB.ParentJob
+0x870 Protection            : _PS_PROTECTION  // 1 byte (Type:3, Audit:1, Signer:4)
+0x88c SignatureLevel        : UChar           // image signer level (SE_SIGNING_LEVEL_*)
+0x88d SectionSignatureLevel : UChar
+0x88e ProtectionFlags       : _PS_PROTECTION  // duplicated for fast read
```

---

## Build-Specific Deltas Diagram

![EPROCESS Create-Time Offsets](assets/Lesson-04-eprocess-create-offsets.svg)

## Build-Specific Deltas

| Field | Win10 1809 | Win10 21H2 | Win11 22H2 | Win11 24H2 / Server 2025 |
|-------|-----------|-----------|-----------|--------------------------|
| `ImageFileName` offset | `0x450` | `0x5a8` | `0x5a8` | `0x4a8` |
| `Peb` offset | `0x3f8` | `0x550` | `0x550` | `0x540` |
| `Protection` offset | `0x6fa` | `0x87a` | `0x87a` | `0x870` |
| `MitigationFlags2` introduced | yes | yes | yes (CET added) | yes (HW shadow stack ABI) |
| `TrustletIdentity` field | n/a | n/a | added (VBS) | yes (Pluton tie-in) |

Always confirm with `dt nt!_EPROCESS` on the live target — these shift between cumulative updates.

---

## _RTL_USER_PROCESS_PARAMETERS (What Gets Handed to the Child)

```c
typedef struct _RTL_USER_PROCESS_PARAMETERS {
    ULONG MaximumLength;                  // size of the block
    ULONG Length;                         // actual used size
    ULONG Flags;                          // RTL_USER_PROC_PARAMS_NORMALIZED etc.
    ULONG DebugFlags;
    HANDLE ConsoleHandle;                 // 0 if no console
    ULONG ConsoleFlags;
    HANDLE StandardInput;
    HANDLE StandardOutput;
    HANDLE StandardError;                 // these three feed GetStdHandle()
    CURDIR CurrentDirectory;              // Path + Handle
    UNICODE_STRING DllPath;
    UNICODE_STRING ImagePathName;         // \??\C:\...\foo.exe
    UNICODE_STRING CommandLine;           // the raw cmdline (NOT argv-split)
    PVOID Environment;                    // pointer to env block
    ULONG StartingX, StartingY;
    ULONG CountX, CountY;
    ULONG CountCharsX, CountCharsY;
    ULONG FillAttribute;
    ULONG WindowFlags;                    // STARTF_*
    ULONG ShowWindowFlags;                // SW_SHOW*
    UNICODE_STRING WindowTitle;
    UNICODE_STRING DesktopInfo;           // "WinSta0\Default" etc.
    UNICODE_STRING ShellInfo;
    UNICODE_STRING RuntimeData;
    RTL_DRIVE_LETTER_CURDIR CurrentDirectories[32];
    ULONG_PTR EnvironmentSize;
    ULONG_PTR EnvironmentVersion;
    PVOID PackageDependencyData;          // UWP only
    ULONG ProcessGroupId;
    ULONG LoaderThreads;                  // parallel loader (Win10+)
    UNICODE_STRING RedirectionDllName;    // app-compat DLL redirection (Win10 RS1+)
    UNICODE_STRING HeapPartitionName;     // segment heap (Win10 19H1+)
    ULONG_PTR DefaultThreadpoolCpuSetMasks;
    ULONG DefaultThreadpoolCpuSetMaskCount;
    ULONG DefaultThreadpoolThreadMaximum;
    ULONG HeapMemoryTypeMask;             // 24H2: segment-heap memory tagging mask
} RTL_USER_PROCESS_PARAMETERS;
```

### Normalized vs De-Normalized

The block is built in the parent's address space (by `RtlCreateProcessParametersEx` or `CreateProcessInternalW`'s `BasepConstructSxsCreateProcessMessage`), then mapped into the child at `PEB+0x20` (`PEB.ProcessParameters`). The strings inside are **de-normalised**: their `Buffer` pointers are offsets relative to the block until `RtlNormalizeProcessParams` is called by ntdll inside the child.

If you build the block manually and forget the `RTL_USER_PROC_PARAMS_NORMALIZED` flag, the child crashes on the first `wcslen(ImagePathName.Buffer)` because the "pointer" is a small integer.

---

## Code in Practice — nt_create_user_process.cpp (Manual NtCreateUserProcess)

This bypasses even `RtlCreateUserProcess` for full control over attributes — useful for parent-spoofing PoCs or for skipping any ntdll wrapper that has been hooked.

```cpp
// cl /EHsc /std:c++17 /Zi nt_create_user_process.cpp /link ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

// PS_ATTRIBUTE numbering (from phnt)
#define PS_ATTRIBUTE_NUMBER_MASK  0x0000ffff
#define PS_ATTRIBUTE_THREAD       0x00010000
#define PS_ATTRIBUTE_INPUT        0x00020000
#define PS_ATTRIBUTE_ADDITIVE     0x00040000

#define PsAttributeImageName        (0x05 | PS_ATTRIBUTE_INPUT)
#define PsAttributeClientId         (0x03 | PS_ATTRIBUTE_THREAD)
#define PsAttributeParentProcess    (0x00 | PS_ATTRIBUTE_INPUT | PS_ATTRIBUTE_ADDITIVE)
#define PsAttributeImageInfo        (0x07)

typedef struct _PS_ATTRIBUTE {
    ULONG_PTR Attribute;
    SIZE_T    Size;
    union { ULONG_PTR Value; PVOID ValuePtr; };
    PSIZE_T   ReturnLength;
} PS_ATTRIBUTE, *PPS_ATTRIBUTE;

typedef struct _PS_ATTRIBUTE_LIST {
    SIZE_T TotalLength;
    PS_ATTRIBUTE Attributes[3];
} PS_ATTRIBUTE_LIST, *PPS_ATTRIBUTE_LIST;

typedef enum _PS_CREATE_STATE {
    PsCreateInitialState, PsCreateFailOnFileOpen, PsCreateFailOnSectionCreate,
    PsCreateFailExeFormat, PsCreateFailMachineMismatch, PsCreateFailExeName,
    PsCreateSuccess, PsCreateMaximumStates
} PS_CREATE_STATE;

typedef struct _PS_CREATE_INFO {
    SIZE_T Size;
    PS_CREATE_STATE State;
    union { /* truncated; only PsCreateInitialState branch needed */
        struct { ULONG InitFlags; ACCESS_MASK AdditionalFileAccess; } InitState;
        struct { HANDLE FileHandle; } FailSection;
        struct {
            HANDLE FileHandle; HANDLE SectionHandle; ULONGLONG UserProcessParametersNative;
            ULONG  UserProcessParametersWow64; ULONG CurrentParameterFlags;
            ULONGLONG PebAddressNative; ULONG PebAddressWow64;
            ULONGLONG ManifestAddress; ULONG ManifestSize;
        } SuccessState;
    };
} PS_CREATE_INFO, *PPS_CREATE_INFO;

extern "C" NTSTATUS NTAPI NtCreateUserProcess(
    PHANDLE ProcessHandle, PHANDLE ThreadHandle,
    ACCESS_MASK ProcessDesiredAccess, ACCESS_MASK ThreadDesiredAccess,
    POBJECT_ATTRIBUTES ProcessObjectAttributes, POBJECT_ATTRIBUTES ThreadObjectAttributes,
    ULONG ProcessFlags, ULONG ThreadFlags,
    PVOID ProcessParameters, PPS_CREATE_INFO CreateInfo,
    PPS_ATTRIBUTE_LIST AttributeList);

extern "C" NTSTATUS NTAPI RtlCreateProcessParametersEx(
    PRTL_USER_PROCESS_PARAMETERS*, PUNICODE_STRING, PUNICODE_STRING, PUNICODE_STRING,
    PUNICODE_STRING, PVOID, PUNICODE_STRING, PUNICODE_STRING, PUNICODE_STRING,
    PUNICODE_STRING, ULONG);

int wmain(int argc, wchar_t** argv) {
    UNICODE_STRING img, cmd;
    RtlInitUnicodeString(&img, L"\\??\\C:\\Windows\\System32\\notepad.exe");
    RtlInitUnicodeString(&cmd, L"notepad.exe");

    PRTL_USER_PROCESS_PARAMETERS pp = NULL;
    RtlCreateProcessParametersEx(&pp, &img, NULL, NULL, &cmd, NULL,
        NULL, NULL, NULL, NULL, 1 /* NORMALIZED */);

    // Parent-spoof: open explorer.exe as parent if argv[1] given.
    HANDLE hParent = NULL;
    if (argc > 1) {
        DWORD ppid = _wtoi(argv[1]);
        hParent = OpenProcess(PROCESS_CREATE_PROCESS, FALSE, ppid);
    }

    CLIENT_ID cid = {};
    PS_CREATE_INFO ci = { sizeof(PS_CREATE_INFO), PsCreateInitialState };

    PS_ATTRIBUTE_LIST al = {};
    int n = 0;
    al.Attributes[n].Attribute = PsAttributeImageName;
    al.Attributes[n].Size      = img.Length;
    al.Attributes[n].ValuePtr  = img.Buffer; ++n;

    al.Attributes[n].Attribute = PsAttributeClientId;
    al.Attributes[n].Size      = sizeof(CLIENT_ID);
    al.Attributes[n].ValuePtr  = &cid; ++n;

    if (hParent) {
        al.Attributes[n].Attribute = PsAttributeParentProcess;
        al.Attributes[n].Size      = sizeof(HANDLE);
        al.Attributes[n].ValuePtr  = hParent; ++n;
    }
    al.TotalLength = FIELD_OFFSET(PS_ATTRIBUTE_LIST, Attributes) + n * sizeof(PS_ATTRIBUTE);

    HANDLE hProc = NULL, hThread = NULL;
    NTSTATUS s = NtCreateUserProcess(&hProc, &hThread,
        PROCESS_ALL_ACCESS, THREAD_ALL_ACCESS,
        NULL, NULL, 0, 0, pp, &ci, &al);

    if (s < 0) { wprintf(L"NtCreateUserProcess 0x%08lX state=%u\n", s, ci.State); return 1; }
    wprintf(L"OK PID=%lu TID=%lu (parent=%p)\n",
        (DWORD)(ULONG_PTR)cid.UniqueProcess, (DWORD)(ULONG_PTR)cid.UniqueThread, hParent);

    WaitForSingleObject(hProc, 5000);
    if (hParent) CloseHandle(hParent);
    CloseHandle(hProc); CloseHandle(hThread);
    return 0;
}
```

### What This Exercises

Two things this exercises that the `RtlCreateUserProcess` wrapper hides:

1. **`PS_CREATE_INFO.State` post-mortem.** On failure the kernel writes one of the `PsCreateFail*` values telling you where it gave up — `FailOnFileOpen` (path invalid), `FailOnSectionCreate` (PE format error), `FailExeFormat` (architecture mismatch), `FailMachineMismatch` (Wow64 fork). This is far more useful than the bare NTSTATUS.

2. **Parent-spoof via `PsAttributeParentProcess`.** `_EPROCESS.InheritedFromUniqueProcessId` is set from the attribute's process — so tools that inspect "parent PID" see the spoofed parent. EDRs that correlate spawn chains by PPID-only get fooled. Defenders counter this with the **EtwTi event ProcessCreate** which carries the real creating thread/PID (set from `PsAttributeClientId` on the calling thread, which the attacker cannot forge).

---

## Worked Trace — cmd.exe → notepad.exe

1. `cmd!ExecutePgm` parses the command, calls `CreateProcessW(L"notepad.exe", ...)`.
2. `kernel32!CreateProcessW` → `CreateProcessInternalW`. This is the CSRSS-aware kernel32 path. It builds the `RTL_USER_PROCESS_PARAMETERS`, packs a `PROC_THREAD_ATTRIBUTE_LIST`, and calls `NtCreateUserProcess`.
3. Kernel enters `NtCreateUserProcess`. `PspBuildCreateProcessContext` reads the attribute list, notes there's no explicit protection level so the child inherits "None" by default.
4. `IoCreateFileEx` opens `C:\Windows\System32\notepad.exe` — a minifilter (e.g. AV) gets the I/O at this point and can deny via `FltSetCallbackDataDirty+STATUS_ACCESS_DENIED`.
5. `MmCreateSection` builds the image section. ImageLoadConfig directives apply: CFG bitmap allocated, XFG hashes mapped, EH continuation metadata loaded.
6. `PspAllocateProcess` builds `_EPROCESS` and a fresh `_PEB` at a randomised user-mode address (ASLR + HighEntropy).
7. `SeAssignPrimaryToken` copies the parent's token by reference (no duplication unless `PsAttributeToken` overrode it).
8. `PspInsertProcess` takes `PspActiveProcessMutex`, assigns PID (next free in `PspCidTable`), links into `PsActiveProcessHead`. **Notify routines fire here** — `MsMpEng.sys`, `SysmonDrv.sys`, the EDR driver each get their `MyProcessNotify(PEPROCESS, pid, info)` call. Any of them can set `info->CreationStatus = STATUS_VIRUS_INFECTED` and the kernel will unwind everything done so far.
9. `PspCreateThread` builds the initial `_ETHREAD`. `KiInitializeContextThread` writes the trap frame: `RIP = ntdll!LdrInitializeThunk`, `RSP` at the top of the stack, `RCX = &ContextRecord` (so `LdrInitializeThunk` gets the context pointer in arg0).
10. Return to user. `CreateProcessInternalW` does the CSRSS handshake (`BasepNotifyCsrss` → `BaseSrvCreateProcess` LPC message). CSRSS adds the PID to its tables, allocates console resources.
11. `kernel32!ResumeThread(pi.hThread)` runs (unless `CREATE_SUSPENDED`). Initial thread now executes user-mode for the first time.
12. Inside notepad: `LdrpInitialize` → `LdrpInitializeProcess` → IAT walk → loads `user32.dll`, `gdi32.dll`, `comctl32.dll`, `combase.dll`, etc., each firing image-load notify routines (`PsSetLoadImageNotifyRoutine`). TLS callbacks fire. Then jump to `notepad!WinMainCRTStartup` → `WinMain`.

Total wall-clock on a modern SSD + average EDR: **~30-80ms**. Most of that budget is image loads (step 12).

---

## Version Differences

| Win Version | Notable Process-Creation Change |
|-------------|-------------------------------|
| NT 4 / 2000 | `NtCreateProcess` only. Section built by caller. |
| XP | `NtCreateProcessEx` adds JobMember/SectionHandle parameters. |
| Vista | `NtCreateUserProcess` introduced; PEB built kernel-side; user-mode loader simplified. |
| Win7 | `RtlCreateUserProcess` retired in favour of `NtCreateUserProcess` internally. |
| Win8 | Nested jobs, `PROC_THREAD_ATTRIBUTE_JOB_LIST`, AppContainer (lowbox tokens). |
| Win8.1 | PPL signers expanded; `PROTECTION_LEVEL_*` exposed to user-mode. |
| Win10 1507 | `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` for ACG/CFG/font/binary-signature. |
| Win10 1607 | `PsAttributeChildProcessPolicy` (`AllowedChildProcessCreation`). |
| Win10 1709 | CFG suppression bitmap; `PsAttributeSafeOpenPromptOriginClaim`. |
| Win10 1809 | `PROC_THREAD_ATTRIBUTE_DESKTOP_APP_POLICY`; `PsAttributeBnoIsolation`. |
| Win10 19H1 | Segment heap default for inbox apps; `LoaderThreads` field exposed. |
| Win11 21H2 | CET shadow stacks (`MitigationFlags2`). |
| Win11 22H2 | `PsAttributeComponentFilter` (component-signing enforcement). |
| Win11 23H2 | Win32 app-isolation (AppContainer + lightweight Hyper-V). |
| Win11 24H2 / Server 2025 | Pluton trustlet identity; XFG enabled by default; HW-shadow-stack ABI tightened. |

---

## Detection & Forensic Angles

1. **Sysmon EID 1** — Image, CommandLine, ParentImage, ParentCommandLine, IntegrityLevel, Hashes, User, LogonId. Pivot on `ParentImage` mismatch vs `OriginalFileName`.
2. **EtwTi ProcessCreate** — only available to PPL-Antimalware consumers; carries `CreatingProcessId` (real creator, defeats PPID-spoof).
3. **`Microsoft-Windows-Kernel-Process` EID 1** — kernel-level; cheaper and tamper-resistant.
4. **Image-load EID 7** — pair "rare DLL loaded into common process" with the process-create event for injection chains.
5. **`EPROCESS.InheritedFromUniqueProcessId` vs `CreatingThreadId`** — divergence indicates parent-spoof.
6. **Section signing level vs image path** — a binary in `C:\Windows\System32` with `SectionSignatureLevel < SE_SIGNING_LEVEL_MICROSOFT` is suspicious (replaced system file).

---

## Pitfalls

1. **Forgetting `RTL_USER_PROC_PARAMS_NORMALIZED`.** Strings stay as offsets; child crashes on first dereference.
2. **`PsAttributeImageName` with a Win32 path.** Must be NT path (`\??\C:\...`), not `C:\...`.
3. **Calling `RtlCreateUserProcess` then `ResumeThread`.** That wrapper already resumes the thread; calling resume again is harmless but a sign you didn't read the docs.
4. **Inheriting handles you didn't mean to.** `PROCESS_CREATE_FLAGS_INHERIT_HANDLES` inherits every inheritable handle in the parent's table. Use `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` instead.
5. **Parent-spoofing while the EDR uses EtwTi.** Your process-create event still carries the real creator — you only fooled tools that read `InheritedFromUniqueProcessId`.
6. **Skipping the CSRSS notify path and then using console APIs.** `AllocConsole` will fail or attach to the wrong subsystem.
7. **Setting `PROCESS_CREATE_FLAGS_MINIMAL` without understanding it.** A minimal process has no ntdll mapped, no PEB; you must inject everything manually. Used by memory compression (`MemCompression` process, PID varies) and the Pico provider for WSL1.

---

## Examining in WinDbg

```
// Break on NtCreateUserProcess syscall entry
bp nt!NtCreateUserProcess

// Watch PspBuildCreateProcessContext parse attributes
bp nt!PspBuildCreateProcessContext

// Watch PspAllocateProcess (EPROCESS creation)
bp nt!PspAllocateProcess

// Watch PspInsertProcess (PID assignment + ActiveProcessLinks insertion)
bp nt!PspInsertProcess

// Watch process-notify callbacks fire
bp nt!PspCallProcessNotifyRoutines

// Watch image section creation
bp nt!MmCreateSection

// Inspect EPROCESS after creation
!process 0 0 notepad.exe
dt nt!_EPROCESS <addr> ImageFileName UniqueProcessId InheritedFromUniqueProcessId
dt nt!_EPROCESS <addr> MitigationFlags MitigationFlags2 Protection SignatureLevel

// Inspect locks
!locks PspActiveProcessMutex

// Check PS_CREATE_INFO state on failure
// (set bp, then inspect rcx+8 after NtCreateUserProcess returns)
bp nt!NtCreateUserProcess "gu; r @rax; .if(@rax < 0) { dt PS_CREATE_INFO poi(@rsp+0x50) State }"
```

---

## Quick Revision Summary

| Concept | Key Takeaway |
|---------|-------------|
| `NtCreateUserProcess` | Vista+ native syscall; 11 parameters; kernel does most setup |
| `PS_ATTRIBUTE_LIST` | Kernel-side equivalent of `PROC_THREAD_ATTRIBUTE_LIST`; each attribute = enum + size + value |
| `PspBuildCreateProcessContext` | Parses attributes, bakes mitigation/protection BEFORE section open; unsigned PPL → instant reject |
| `PspAllocateProcess` | `ObCreateObject` → `KeInitializeProcess` → `MmCreateProcessAddressSpace` (CR3) → `MmInitializeProcessAddressSpace` (ntdll, PEB) → `SeAssignPrimaryToken` |
| `PspInsertProcess` | `PspCidTable` PID → `ActiveProcessLinks` → notify routines fire (EDR sees it here) |
| Image-load ordering | Primary image notify fires before `PspInsertProcess`; ntdll notify fires later from child's `NtMapViewOfSection` — bootkit window |
| Process hollowing | `CREATE_SUSPENDED` → `NtUnmapViewOfSection` → `WriteProcessMemory` → `SetThreadContext` → `ResumeThread` |
| `RtlCreateUserProcess` | Thin ntdll wrapper; skips CSRSS notification; malware favorite for stealth spawn |
| `PROCESS_CREATE_FLAGS_MINIMAL` | No ntdll, no PEB — used by `MemCompression` and WSL1 Pico provider |
| `THREAD_CREATE_FLAGS` `HIDE_FROM_DEBUGGER` | `PS_CROSS_THREAD_FLAGS_HIDEFROMDBG` — debugger blind to that thread |
| `PS_CREATE_INFO.State` | On failure: `FailOnFileOpen`, `FailOnSectionCreate`, `FailExeFormat`, `FailMachineMismatch` — far more diagnostic than bare NTSTATUS |
| `RTL_USER_PROCESS_PARAMETERS` | Mapped at `PEB+0x20`; strings are de-normalised offsets until `RtlNormalizeProcessParams` |
| Locks | `PspActiveProcessMutex` (process list), `PspCidTable->HandleTableLock` (PID/TID), `MmAddressSpaceMutex` (VA) |
| Build deltas | `ImageFileName`: 0x450 → 0x5a8 → 0x4a8 across Win10→Win11; always `dt` on live target |
| Top pitfall | Forgetting `RTL_USER_PROC_PARAMS_NORMALIZED` → child crashes on first string access |
