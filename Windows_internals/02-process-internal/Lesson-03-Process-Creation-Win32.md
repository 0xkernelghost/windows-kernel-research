# Lesson 03 — Process Creation (Win32 Layer)

> **Goal**: Master `CreateProcessW`, its parameters, `STARTUPINFOEX`, `PROC_THREAD_ATTRIBUTE_LIST`, parent process spoofing, and the path from Win32 down to ntdll.

---

## Process Creation Flow Diagram

![CreateProcess full path](assets/Lesson-03-process-creation-flow.svg)

---

## CreateProcessW Signature

```c
BOOL CreateProcessW(
    LPCWSTR              lpApplicationName,        // optional path to EXE
    LPWSTR               lpCommandLine,            // EXE + args; mutable!
    LPSECURITY_ATTRIBUTES lpProcessAttributes,
    LPSECURITY_ATTRIBUTES lpThreadAttributes,
    BOOL                 bInheritHandles,
    DWORD                dwCreationFlags,
    LPVOID               lpEnvironment,
    LPCWSTR              lpCurrentDirectory,
    LPSTARTUPINFOW       lpStartupInfo,
    LPPROCESS_INFORMATION lpProcessInformation);
```

| Parameter | Purpose |
|-----------|---------|
| `lpApplicationName` | Optional full path to the EXE. If `NULL`, the EXE is parsed from `lpCommandLine`. |
| `lpCommandLine` | EXE + arguments. **Must be a writable buffer** — Win32 may temporarily modify it during parsing. |
| `lpProcessAttributes` | Security descriptor for the new process object. `NULL` = default DACL. |
| `lpThreadAttributes` | Security descriptor for the initial thread. `NULL` = default DACL. |
| `bInheritHandles` | If `TRUE`, every inheritable handle in the parent is duplicated into the child. Prefer `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` to limit which handles inherit. |
| `dwCreationFlags` | Creation flags + priority class. See complete table below. |
| `lpEnvironment` | `NULL` = inherit parent's env block. Otherwise a `NAME=VALUE\0...\0\0` sequence. |
| `lpCurrentDirectory` | Working directory for the child. `NULL` = inherit parent's. |
| `lpStartupInfo` | Pointer to `STARTUPINFOW` or `STARTUPINFOEXW` (if `EXTENDED_STARTUPINFO_PRESENT` is set). |
| `lpProcessInformation` | Receives the child's process handle, thread handle, PID, and TID. |

---

## Important dwCreationFlags

| Flag | Value | Purpose |
|------|-------|---------|
| `CREATE_SUSPENDED` | `0x00000004` | Primary thread starts suspended; resume via `ResumeThread`. Used for process hollowing and many injection techniques. |
| `CREATE_NO_WINDOW` | `0x08000000` | No console window. |
| `CREATE_NEW_PROCESS_GROUP` | `0x00000200` | For Ctrl+C handling. |
| `DETACHED_PROCESS` | `0x00000008` | No console at all. |
| `CREATE_PROTECTED_PROCESS` | `0x00040000` | Request PPL (needs valid signing). |
| `EXTENDED_STARTUPINFO_PRESENT` | `0x00080000` | `lpStartupInfo` is actually `STARTUPINFOEXW`. |

---

## Internal Flow Inside CreateProcessInternalW

```
kernel32!CreateProcessW
  → kernel32!CreateProcessInternalW (in kernelbase since Win 7+)
       → opens the EXE: NtOpenFile
       → NtCreateSection(SEC_IMAGE) on the file
       → builds RTL_USER_PROCESS_PARAMETERS:
           - CommandLine, ImagePathName, EnvironmentBlock
           - CurrentDirectory, StandardInput/Output/Error
       → handles STARTUPINFOEX → PS_ATTRIBUTE_LIST translation
       → resolves the parent token (impersonation? primary?)
       → calls NtCreateUserProcess(...)
```

`NtCreateUserProcess` is the modern native call (Vista+). Older `NtCreateProcessEx` is deprecated.

### AppCompat Shim Injection — The Hidden DLL Load

A subtle but important step happens between the section-create and the `NtCreateUserProcess` call: `BasepIsImageVersionOk` / `BasepCheckBadapp` are invoked against the AppCompat database (`sysmain.sdb`). If the EXE matches an entry, a shim DLL is recorded in the `PS_ATTRIBUTE_LIST` (via `PsAttributeImageInfo` and the AppCompat redirection attribute). The shim DLL is then mapped into the child by `LdrpLoadShimEngine` during `LdrpInitializeProcess`.

This is why some **"process injection by AppCompat shim"** techniques work — they install a private `.sdb` so `kernelbase.dll` itself does the DLL load, leaving no `LoadLibrary` call in the child. EDRs that only hook user-mode `LoadLibraryW` miss this entirely; **image-load callbacks in kernel** are the reliable detection.

### CSRSS Notification

Another nuance: `CreateProcessInternalW` also calls `CsrClientCallServer` to notify CSRSS of the new process before the child's initial thread runs. The CSRSS-side `BaseSrvCreateProcess` updates its own list of known processes and creates the per-process console host association.

If you spawn a `CONSOLE_SUBSYSTEM` child with `CREATE_NO_WINDOW | CREATE_NEW_CONSOLE`, the `conhost.exe` instance is in fact launched by CSRSS, not by your process — which is why some defenders see `conhost.exe` parented to `csrss.exe` (legitimate) versus parented to the offending user process (suspicious if `STARTF_USESTDHANDLES` was abused).

---

## STARTUPINFOEX and PROC_THREAD_ATTRIBUTE_LIST

`STARTUPINFOEXW` extends `STARTUPINFOW` with an attribute list:

```c
typedef struct _STARTUPINFOEXW {
    STARTUPINFOW              StartupInfo;
    LPPROC_THREAD_ATTRIBUTE_LIST lpAttributeList;
} STARTUPINFOEXW;
```

The attribute list is built with:

```c
SIZE_T sz = 0;
InitializeProcThreadAttributeList(NULL, 1, 0, &sz);
auto* attrs = (PPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(GetProcessHeap(), 0, sz);
InitializeProcThreadAttributeList(attrs, 1, 0, &sz);

// add attribute(s):
HANDLE parent = OpenProcess(PROCESS_CREATE_PROCESS, FALSE, parentPid);
UpdateProcThreadAttribute(attrs, 0,
    PROC_THREAD_ATTRIBUTE_PARENT_PROCESS,
    &parent, sizeof(parent), NULL, NULL);

STARTUPINFOEXW si = { 0 };
si.StartupInfo.cb = sizeof(si);
si.lpAttributeList = attrs;

PROCESS_INFORMATION pi = {};
CreateProcessW(L"C:\\Windows\\System32\\notepad.exe", NULL, NULL, NULL, FALSE,
    EXTENDED_STARTUPINFO_PRESENT, NULL, NULL, &si.StartupInfo, &pi);

DeleteProcThreadAttributeList(attrs);
CloseHandle(parent);
```

---

## Attribute List Flow Diagram

![Attribute List Flow](assets/Lesson-03-attribute-list-flow.svg)

## Available Attributes — Complete Enumeration

| Attribute | Value | Purpose | Available Since |
|-----------|-------|---------|-----------------|
| `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` | 0 | Parent spoofing — set parent process handle | Vista |
| `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` | 2 | Explicit list of inheritable handles (more secure than `bInheritHandles=TRUE`) | Vista |
| `PROC_THREAD_ATTRIBUTE_GROUP_AFFINITY` | 3 | Pin to processor group | Win 7 |
| `PROC_THREAD_ATTRIBUTE_PREFERRED_NODE` | 4 | Preferred NUMA node | Win 7 |
| `PROC_THREAD_ATTRIBUTE_IDEAL_PROCESSOR` | 5 | Ideal LP for initial thread | Win 7 |
| `PROC_THREAD_ATTRIBUTE_UMS_THREAD` | 6 | UMS thread params (deprecated) | Win 7 |
| `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` | 7 | Set process mitigation policies at create | Win 7 |
| `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES` | 9 | AppContainer + capabilities | Win 8 |
| `PROC_THREAD_ATTRIBUTE_PROTECTION_LEVEL` | 11 | Request PP/PPL (needs valid signing) | Win 8.1 |
| `PROC_THREAD_ATTRIBUTE_JOB_LIST` | 13 | Assign to jobs at create | Win 10 |
| `PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY` | 14 | Block child process creation entirely | Win 10 1703 |
| `PROC_THREAD_ATTRIBUTE_ALL_APPLICATION_PACKAGES_POLICY` | 15 | LPAC | Win 10 |
| `PROC_THREAD_ATTRIBUTE_WIN32K_FILTER` | 16 | Block win32k syscalls (sandbox) | Win 10 |
| `PROC_THREAD_ATTRIBUTE_DESKTOP_APP_POLICY` | 18 | Desktop app from UWP host | Win 10 |
| `PROC_THREAD_ATTRIBUTE_BNO_ISOLATION` | 19 | Per-process BaseNamedObjects isolation | Win 10 |
| `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE` | 22 | ConPTY (modern pseudo-console) | Win 10 1809 |
| `PROC_THREAD_ATTRIBUTE_MITIGATION_AUDIT_POLICY` | 24 | Mitigation audit settings | Win 10 |
| `PROC_THREAD_ATTRIBUTE_MACHINE_TYPE` | 25 | Force architecture | Win 11 |
| `PROC_THREAD_ATTRIBUTE_COMPONENT_FILTER` | 26 | Sign-policy on child | Win 11 |
| `PROC_THREAD_ATTRIBUTE_ENABLE_OPTIONAL_XSTATE_FEATURES` | 27 | Enable AVX-512/AMX in child | Win 11 |
| `PROC_THREAD_ATTRIBUTE_CREATE_STORE` | 28 | UWP store reg | Win 11 |
| `PROC_THREAD_ATTRIBUTE_TRUSTED_APP` | 29 | Trusted app marker | Win 11 |

---

## Mitigation Policy Attribute — Example

Lock down DEP, force-ASLR, CFG at create:

```c
DWORD64 policy =
    PROCESS_CREATION_MITIGATION_POLICY_DEP_ENABLE |
    PROCESS_CREATION_MITIGATION_POLICY_DEP_ATL_THUNK_ENABLE |
    PROCESS_CREATION_MITIGATION_POLICY_FORCE_RELOCATE_IMAGES_ALWAYS_ON |
    PROCESS_CREATION_MITIGATION_POLICY_HEAP_TERMINATE_ALWAYS_ON |
    PROCESS_CREATION_MITIGATION_POLICY_BOTTOM_UP_ASLR_ALWAYS_ON |
    PROCESS_CREATION_MITIGATION_POLICY_HIGH_ENTROPY_ASLR_ALWAYS_ON |
    PROCESS_CREATION_MITIGATION_POLICY_STRICT_HANDLE_CHECKS_ALWAYS_ON |
    PROCESS_CREATION_MITIGATION_POLICY_EXTENSION_POINT_DISABLE_ALWAYS_ON |
    PROCESS_CREATION_MITIGATION_POLICY_CONTROL_FLOW_GUARD_ALWAYS_ON |
    PROCESS_CREATION_MITIGATION_POLICY_BLOCK_NON_MICROSOFT_BINARIES_ALWAYS_ON;

UpdateProcThreadAttribute(attrs, 0,
    PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY,
    &policy, sizeof(policy), NULL, NULL);
```

There's also a second 64-bit `policy2` for newer mitigations (CET, XFG, etc.) — set both:

```c
DWORD64 policies[2] = { policy, policy2 };
UpdateProcThreadAttribute(attrs, 0,
    PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY,
    policies, sizeof(policies), NULL, NULL);
```

---

## PROC_THREAD_ATTRIBUTE_HANDLE_LIST — Explicit Inheritance

```c
HANDLE handlesToInherit[2] = { hStdOut, hChildPipe };
UpdateProcThreadAttribute(attrs, 0,
    PROC_THREAD_ATTRIBUTE_HANDLE_LIST,
    handlesToInherit, sizeof(handlesToInherit), NULL, NULL);

CreateProcessW(..., bInheritHandles=TRUE, EXTENDED_STARTUPINFO_PRESENT, ...);
```

**ONLY those 2 handles inherit**, instead of all flagged-inheritable handles. Plug for sensitive-data leakage.

---

## PROC_THREAD_ATTRIBUTE_BNO_ISOLATION — Per-App BNO

Win 10+: assign the child its own `BaseNamedObjects` directory. Mutexes, events created with non-Global names don't collide with other apps. Used by some sandboxes.

---

## Parent Process Spoofing — Attack & Detection Diagram

![Parent Spoofing Detection](assets/Lesson-03-parent-spoofing-detection.svg)

## Parent Process Spoofing

A common red team trick: launch `evil.exe` as a child of `explorer.exe` so EDR/Sysmon Event 1 sees the parent as legitimate.

```c
// open explorer.exe with PROCESS_CREATE_PROCESS
HANDLE hExplorer = OpenProcess(PROCESS_CREATE_PROCESS, FALSE, GetExplorerPid());
UpdateProcThreadAttribute(attrs, 0,
    PROC_THREAD_ATTRIBUTE_PARENT_PROCESS,
    &hExplorer, sizeof(hExplorer), NULL, NULL);
CreateProcessW(L"C:\\evil.exe", ...);
```

Sysmon Event 1 will show `ParentImage = explorer.exe`. However, it logs `OriginalParent` since v11+ → **easy to detect by comparing**.

---

## Detection Points

When a process is created:

1. **Kernel notifies registered callbacks** (`PsSetCreateProcessNotifyRoutineEx`) — drivers like EDR see this.
2. **ETW provider** `Microsoft-Windows-Kernel-Process` fires Event ID 1 → Sysmon picks up → Event Log.
3. **ETW Threat Intelligence** (TI provider) fires for protected/PPL contexts.

---

## APIs Related

| API | Purpose |
|-----|---------|
| `CreateProcessW` | Standard create |
| `CreateProcessAsUserW` | With explicit token (needs `SeAssignPrimaryTokenPrivilege`) |
| `CreateProcessWithTokenW` | With duplicated token (needs `SeImpersonatePrivilege`) |
| `CreateProcessWithLogonW` | With explicit credentials |
| `ShellExecuteEx` | Higher-level (handles UAC, file associations) |
| `WinExec` | Legacy, still works |
| `system()` | CRT, calls `cmd.exe /c` |

---

## Code in Practice — hardened_child.cpp

Combines `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` and `PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY` to spawn a hardened child that refuses to load non-Microsoft DLLs and cannot itself spawn further children — a one-line sandbox useful for browser-style renderers.

```cpp
// cl /EHsc /std:c++17 hardened_child.cpp /link advapi32.lib
#include <windows.h>
#include <stdio.h>

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { wprintf(L"usage: %s <cmd>\n", argv[0]); return 1; }

    SIZE_T attrSize = 0;
    InitializeProcThreadAttributeList(NULL, 2, 0, &attrSize);
    auto attrs = (LPPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(GetProcessHeap(), 0, attrSize);
    if (!attrs) return 2;
    if (!InitializeProcThreadAttributeList(attrs, 2, 0, &attrSize)) return 3;

    DWORD64 mitigation =
        PROCESS_CREATION_MITIGATION_POLICY_BLOCK_NON_MICROSOFT_BINARIES_ALWAYS_ON |
        PROCESS_CREATION_MITIGATION_POLICY_FORCE_RELOCATE_IMAGES_ALWAYS_ON       |
        PROCESS_CREATION_MITIGATION_POLICY_HEAP_TERMINATE_ALWAYS_ON              |
        PROCESS_CREATION_MITIGATION_POLICY_HIGH_ENTROPY_ASLR_ALWAYS_ON           |
        PROCESS_CREATION_MITIGATION_POLICY_CONTROL_FLOW_GUARD_ALWAYS_ON;
    if (!UpdateProcThreadAttribute(attrs, 0,
            PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY,
            &mitigation, sizeof(mitigation), NULL, NULL)) return 4;

    DWORD childPolicy = PROCESS_CREATION_CHILD_PROCESS_RESTRICTED;
    if (!UpdateProcThreadAttribute(attrs, 0,
            PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY,
            &childPolicy, sizeof(childPolicy), NULL, NULL)) return 5;

    STARTUPINFOEXW si = {};
    si.StartupInfo.cb = sizeof(si);
    si.lpAttributeList = attrs;
    PROCESS_INFORMATION pi = {};

    WCHAR cmd[MAX_PATH * 2];
    wcsncpy_s(cmd, argv[1], _TRUNCATE);

    BOOL ok = CreateProcessW(NULL, cmd, NULL, NULL, FALSE,
        EXTENDED_STARTUPINFO_PRESENT, NULL, NULL,
        &si.StartupInfo, &pi);
    if (!ok) { wprintf(L"CreateProcess failed: %lu\n", GetLastError()); return 6; }

    wprintf(L"Spawned hardened PID %lu\n", pi.dwProcessId);
    WaitForSingleObject(pi.hProcess, INFINITE);
    DWORD code;
    GetExitCodeProcess(pi.hProcess, &code);
    wprintf(L"Exit code: 0x%08lX\n", code);
    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
    DeleteProcThreadAttributeList(attrs);
    HeapFree(GetProcessHeap(), 0, attrs);
    return 0;
}
```

**What to look for**: try `hardened_child.exe "cmd.exe /c notepad.exe"` — `cmd.exe` will spawn but `notepad.exe` will fail with `STATUS_CHILD_PROCESS_BLOCKED` because the child-process policy prevents the second `CreateProcess`. Try injecting an unsigned DLL with AppInit_DLLs or a manual `LoadLibrary` — the loader refuses with `ERROR_INVALID_IMAGE_HASH`. The same mitigation bits also appear in `EPROCESS.MitigationFlags` (lesson 01), so a kernel inspector can confirm they were truly applied and not silently dropped.

---

## Worked Example: Tracing One CreateProcessW End-to-End

Trace a single call: `CreateProcessW(L"C:\\Windows\\System32\\notepad.exe", NULL, NULL, NULL, FALSE, 0, NULL, NULL, &si, &pi)` from a default user process. Every layer the call passes through, every kernel routine that fires, every callback that observers see:

```
[user-mode, parent process]
kernel32!CreateProcessW
  -> kernelbase!CreateProcessW
       -> kernelbase!CreateProcessInternalW
            1. parse cmd line, resolve image path via SearchPathW
            2. BasepIsImageVersionOk + BasepCheckBadapp  ; AppCompat / IFEO
            3. ntdll!NtOpenFile  (image)                 ; SYNCHRONIZE | READ_DATA
            4. ntdll!NtCreateSection(SEC_IMAGE | SEC_NOCACHE)
            5. ntdll!NtQuerySection(SectionImageInformation)
            6. RtlCreateProcessParametersEx              ; build the params block
            7. translate STARTUPINFOEX -> PS_ATTRIBUTE_LIST
            8. resolve token (impersonation / linked / primary)
            9. ntdll!NtCreateUserProcess                 ; <-- transition into kernel

[kernel-mode]
nt!NtCreateUserProcess
  -> nt!PspBuildCreateProcessContext                    ; parse PS_ATTRIBUTE_LIST
  -> nt!PspAllocateProcess
       -> nt!ObCreateObject(PsProcessType)
       -> nt!KeInitializeProcess (sets up KPROCESS)
       -> nt!MmCreateProcessAddressSpace                ; allocate CR3
       -> nt!MmInitializeProcessAddressSpace            ; map ntdll, ApiSet, PEB, TEB
       -> nt!SeAssignPrimaryToken (or inherit parent's)
       -> nt!CcInitializeCacheMap (if needed)
  -> nt!PspInsertProcess
       -> insert into PspCidTable (gives PID)
       -> insert into PsActiveProcessHead (ActiveProcessLinks)
  -> nt!PspCreateThread (initial thread)
       -> nt!KeInitThread
       -> nt!KiInitializeContextThread
            ; trap frame: RIP = ntdll!LdrInitializeThunk
       -> nt!PspInsertThread
            -> nt!PspCallThreadNotifyRoutines           ; thread create callbacks fire
  -> nt!PspCallProcessNotifyRoutines(Create=TRUE)       ; process create callbacks fire
                                                          ; EDR sees the new process here
  -> return handles in *ProcessHandle and *ThreadHandle

[back in user-mode, parent]
kernelbase!CreateProcessInternalW (continued)
  -> CsrClientCallServer(BaseSrvCreateProcess)          ; tell CSRSS
       ; CSRSS does its own bookkeeping; allocates console host if console subsystem
  -> populate PROCESS_INFORMATION
  -> return TRUE

[asynchronously: initial thread of new process resumes (if not CREATE_SUSPENDED)]
ntdll!LdrInitializeThunk
  -> LdrpInitialize
       -> LdrpInitializeProcess
            -> LdrpInitializeApplicationVerifierPackage (if shim attached)
            -> LdrpEnableSecurityCookies
            -> LdrpLoadDependentModules (walks IAT)
                 ; for each import:
                 ;   LdrpFindOrMapDependency
                 ;   nt!NtMapViewOfSection (kernel calls image-load callback)
            -> LdrpCallTlsInitializers (process attach)
            -> LdrpCallInitRoutines (DllMain for each DLL, in load order)
            -> jump to ImageBaseAddress + AddressOfEntryPoint
                 ; usually mainCRTStartup -> main()
```

The two callback sites in **bold**: **process-create** runs inline on the parent's thread inside `NtCreateUserProcess`; **image-load** runs on the child's thread each time `NtMapViewOfSection` succeeds for an IMAGE-type section. An EDR sees the parent making a syscall, the new process appearing, then a flurry of image-load events. If any callback returns a non-success in its `CreationStatus`, the kernel rolls back and `CreateProcessW` returns `FALSE` with `GetLastError() == ERROR_VIRUS_INFECTED` or similar.

---

## STARTUPINFOW Field Reference

The non-extended `STARTUPINFOW` is the older sibling — useful to know because much malware constructs it instead of `STARTUPINFOEXW`.

```c
typedef struct _STARTUPINFOW {
    DWORD  cb;                 // size of this struct
    LPWSTR lpReserved;
    LPWSTR lpDesktop;          // "WinSta0\\Default", or empty for inherit
    LPWSTR lpTitle;            // window title (console)
    DWORD  dwX, dwY;          // window position
    DWORD  dwXSize, dwYSize;
    DWORD  dwXCountChars;
    DWORD  dwYCountChars;
    DWORD  dwFillAttribute;   // console color
    DWORD  dwFlags;           // STARTF_*
    WORD   wShowWindow;       // nCmdShow value
    WORD   cbReserved2;       // ignored unless using lpReserved2 (legacy)
    LPBYTE lpReserved2;       // CRT private data (handles inheritance hack)
    HANDLE hStdInput;         // only if STARTF_USESTDHANDLES
    HANDLE hStdOutput;
    HANDLE hStdError;
} STARTUPINFOW;
```

---

## dwFlags Bits (STARTF_*)

```
STARTF_USESHOWWINDOW           0x00000001
STARTF_USESIZE                 0x00000002
STARTF_USEPOSITION             0x00000004
STARTF_USECOUNTCHARS           0x00000008
STARTF_USEFILLATTRIBUTE        0x00000010
STARTF_RUNFULLSCREEN           0x00000020
STARTF_FORCEONFEEDBACK         0x00000040
STARTF_FORCEOFFFEEDBACK        0x00000080
STARTF_USESTDHANDLES           0x00000100       // populate hStd*
STARTF_USEHOTKEY               0x00000200
STARTF_TITLEISLINKNAME         0x00000800
STARTF_TITLEISAPPID            0x00001000       // lpTitle = AppUserModelID
STARTF_PREVENTPINNING          0x00002000
STARTF_UNTRUSTEDSOURCE         0x00008000       // Mark of the Web equivalent
STARTF_RUNNINGINPROTECTEDMODE  0x00200000
```

`STARTF_USESTDHANDLES` interacts with `bInheritHandles` — the three `hStd*` handles must be flagged inheritable (`SetHandleInformation(..., HANDLE_FLAG_INHERIT, HANDLE_FLAG_INHERIT)`) and `bInheritHandles=TRUE`. A common bug: forgetting either side and ending up with `GetStdHandle(STD_OUTPUT_HANDLE) == INVALID_HANDLE_VALUE` in the child.

`STARTF_UNTRUSTEDSOURCE` is a relatively new bit (Win 10 1809+). Setting it propagates the Mark-of-the-Web zone identifier to the new process — Office uses this when spawning helpers from documents downloaded from the internet, which is how Protected View determines whether to open in restricted mode.

---

## Complete dwCreationFlags Table

```
DEBUG_PROCESS                              0x00000001
DEBUG_ONLY_THIS_PROCESS                    0x00000002
CREATE_SUSPENDED                           0x00000004
DETACHED_PROCESS                           0x00000008
CREATE_NEW_CONSOLE                         0x00000010
NORMAL_PRIORITY_CLASS                      0x00000020
IDLE_PRIORITY_CLASS                        0x00000040
HIGH_PRIORITY_CLASS                        0x00000080
REALTIME_PRIORITY_CLASS                    0x00000100
CREATE_NEW_PROCESS_GROUP                   0x00000200
CREATE_UNICODE_ENVIRONMENT                 0x00000400
CREATE_SEPARATE_WOW_VDM                    0x00000800
CREATE_SHARED_WOW_VDM                      0x00001000
CREATE_FORCEDOS                            0x00002000        // legacy
BELOW_NORMAL_PRIORITY_CLASS                0x00004000
ABOVE_NORMAL_PRIORITY_CLASS                0x00008000
INHERIT_PARENT_AFFINITY                    0x00010000
INHERIT_CALLER_PRIORITY                    0x00020000        // deprecated
CREATE_PROTECTED_PROCESS                   0x00040000
EXTENDED_STARTUPINFO_PRESENT               0x00080000
PROCESS_MODE_BACKGROUND_BEGIN              0x00100000
PROCESS_MODE_BACKGROUND_END                0x00200000
CREATE_SECURE_PROCESS                      0x00400000        // VBS / IUM
CREATE_BREAKAWAY_FROM_JOB                  0x01000000
CREATE_PRESERVE_CODE_AUTHZ_LEVEL           0x02000000
CREATE_DEFAULT_ERROR_MODE                  0x04000000
CREATE_NO_WINDOW                           0x08000000
PROFILE_USER                               0x10000000
PROFILE_KERNEL                             0x20000000
PROFILE_SERVER                             0x40000000
CREATE_IGNORE_SYSTEM_DEFAULT               0x80000000
```

### Less-Known Flags

- **`CREATE_BREAKAWAY_FROM_JOB`** (`0x01000000`): child escapes the parent's job. Only works if the parent's job permits breakaway (`JOB_OBJECT_LIMIT_BREAKAWAY_OK`). Used by installers to spawn helpers that should outlive the installer's session sandbox.
- **`CREATE_SECURE_PROCESS`** (`0x00400000`): Win 10 1709+. Hints to the kernel that the new process belongs to a Virtual Trust Level (VTL1) container. Requires VBS active and specific signing.
- **`CREATE_PRESERVE_CODE_AUTHZ_LEVEL`** (`0x02000000`): rare. Keeps the AppLocker / WDAC code-authorization level from the parent. Without it the child re-evaluates against the user's policy.

---

## Mitigation Policy Architecture Diagram

![Mitigation Policy Bits](assets/Lesson-03-mitigation-policy-bits.svg)

## Mitigation Policy Bits — Complete Reference

The `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` attribute carries one or two 64-bit values. The first 64 bits and the second 64 bits collectively control over 40 process-wide hardening features.

### First DWORD64 — PROCESS_CREATION_MITIGATION_POLICY_*

```
DEP_ENABLE                                                    bit 0
DEP_ATL_THUNK_ENABLE                                          bit 1
SEHOP_ENABLE                                                  bit 2
FORCE_RELOCATE_IMAGES_ALWAYS_ON                               bit 8
FORCE_RELOCATE_IMAGES_ALWAYS_ON_REQ_RELOCS                    bit 9
FORCE_RELOCATE_IMAGES_ALWAYS_OFF                              bit 10
HEAP_TERMINATE_ALWAYS_ON                                      bit 12
HEAP_TERMINATE_ALWAYS_OFF                                     bit 13
BOTTOM_UP_ASLR_ALWAYS_ON                                      bit 16
BOTTOM_UP_ASLR_ALWAYS_OFF                                     bit 17
HIGH_ENTROPY_ASLR_ALWAYS_ON                                   bit 20
HIGH_ENTROPY_ASLR_ALWAYS_OFF                                  bit 21
STRICT_HANDLE_CHECKS_ALWAYS_ON                                bit 24
WIN32K_SYSTEM_CALL_DISABLE_ALWAYS_ON                          bit 28
EXTENSION_POINT_DISABLE_ALWAYS_ON                             bit 32
CONTROL_FLOW_GUARD_ALWAYS_ON                                  bit 36
CONTROL_FLOW_GUARD_EXPORT_SUPPRESSION                         bit 38
BLOCK_NON_MICROSOFT_BINARIES_ALWAYS_ON                        bit 44
BLOCK_NON_MICROSOFT_BINARIES_ALLOW_STORE                      bit 46
FONT_DISABLE_ALWAYS_ON                                        bit 48
IMAGE_LOAD_NO_REMOTE_ALWAYS_ON                                bit 52
IMAGE_LOAD_NO_LOW_LABEL_ALWAYS_ON                             bit 56
IMAGE_LOAD_PREFER_SYSTEM32_ALWAYS_ON                          bit 60
```

### Second DWORD64 — PROCESS_CREATION_MITIGATION_POLICY2_*

```
LOADER_INTEGRITY_CONTINUITY_ALWAYS_ON                         bit 4
STRICT_CONTROL_FLOW_GUARD_ALWAYS_ON                           bit 8
MODULE_TAMPERING_PROTECTION_ALWAYS_ON                         bit 12
RESTRICT_INDIRECT_BRANCH_PREDICTION_ALWAYS_ON                 bit 16
ALLOW_DOWNGRADE_DYNAMIC_CODE_POLICY_ALWAYS_ON                 bit 20
SPECULATIVE_STORE_BYPASS_DISABLE_ALWAYS_ON                    bit 24
CET_USER_SHADOW_STACKS_ALWAYS_ON                              bit 28
USER_CET_SET_CONTEXT_IP_VALIDATION_ALWAYS_ON                  bit 32
BLOCK_NON_CET_BINARIES_ALWAYS_ON                              bit 36
XTENDED_CONTROL_FLOW_GUARD_ALWAYS_ON                          bit 40    // XFG
CET_DYNAMIC_APIS_OUT_OF_PROC_ONLY                             bit 48
REDIRECTION_TRUST_ALWAYS_ON                                   bit 52
RESTRICT_CORE_SHARING_ALWAYS_ON                               bit 56
```

**CET** (Control-flow Enforcement Technology) is the Intel-and-AMD hardware shadow stack — when enabled, every `ret` instruction is validated against a kernel-managed shadow stack. **XFG** (eXtended Flow Guard) is the strict version of CFG with per-call-target signature checks. `BLOCK_NON_CET_BINARIES_ALWAYS_ON` refuses to load any DLL that wasn't compiled with `/CETCOMPAT`, which is how Microsoft enforces CET-pure renderers in Edge.

---

## CFG and CET Inheritance Across Process Create

A subtle interaction: mitigation policies set in the parent **do not automatically propagate** to the child. The child gets whatever its EXE's `IMAGE_LOAD_CONFIG_DIRECTORY` flags request, plus whatever the parent explicitly sets via `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY`. There is no "inherit from parent" mode.

### IMAGE_LOAD_CONFIG_DIRECTORY.GuardFlags

`IMAGE_LOAD_CONFIG_DIRECTORY.GuardFlags` carries the EXE's compile-time opt-ins:

```
IMAGE_GUARD_CF_INSTRUMENTED               0x00000100   // module compiled with /guard:cf
IMAGE_GUARD_CFW_INSTRUMENTED              0x00000200   // /guard:cf + write-protected indirect calls
IMAGE_GUARD_CF_FUNCTION_TABLE_PRESENT     0x00000400
IMAGE_GUARD_SECURITY_COOKIE_UNUSED        0x00000800
IMAGE_GUARD_PROTECT_DELAYLOAD_IAT         0x00001000
IMAGE_GUARD_DELAYLOAD_IAT_IN_ITS_OWN_SECTION 0x00002000
IMAGE_GUARD_CF_EXPORT_SUPPRESSION_INFO_PRESENT 0x00004000
IMAGE_GUARD_CF_ENABLE_EXPORT_SUPPRESSION  0x00008000
IMAGE_GUARD_CF_LONGJUMP_TABLE_PRESENT     0x00010000
IMAGE_GUARD_RF_INSTRUMENTED               0x00020000   // Return Flow Guard (deprecated)
IMAGE_GUARD_RF_ENABLE                     0x00040000
IMAGE_GUARD_RF_STRICT                     0x00080000
IMAGE_GUARD_RETPOLINE_PRESENT             0x00100000
IMAGE_GUARD_EH_CONTINUATION_TABLE_PRESENT 0x00400000   // EHCONT
IMAGE_GUARD_XFG_ENABLED                   0x00800000
IMAGE_GUARD_CASTGUARD_PRESENT             0x01000000
IMAGE_GUARD_MEMCPY_PRESENT                0x02000000
```

A process that opts into CFG via mitigation policy but loads a DLL without `IMAGE_GUARD_CF_INSTRUMENTED` either (a) refuses the load if `STRICT_CONTROL_FLOW_GUARD_ALWAYS_ON` is set, or (b) allows the load but the DLL's indirect calls are not validated. EDR vendors lean on this: their injected DLLs are always CFG-instrumented so they don't accidentally weaken targets.

---

## Code in Practice — inherit_audit.cpp (Handle Inheritance Audit)

Focuses on `PROC_THREAD_ATTRIBUTE_HANDLE_LIST`. Spawns `cmd.exe /c set` with redirected stdout to an anonymous pipe, and explicitly limits inheritance to that one pipe. This prevents accidental handle leaks (a recurring CVE pattern — CVE-2018-0986 and friends).

```cpp
// cl /EHsc /std:c++17 inherit_audit.cpp
#include <windows.h>
#include <stdio.h>

int wmain(void) {
    SECURITY_ATTRIBUTES sa = { sizeof(sa), NULL, TRUE };
    HANDLE rd = NULL, wr = NULL;
    if (!CreatePipe(&rd, &wr, &sa, 0)) return 1;
    // make read end NON-inheritable -- only the write end goes to the child
    SetHandleInformation(rd, HANDLE_FLAG_INHERIT, 0);

    // Open a second, unrelated handle that is inheritable -- the bug we are avoiding.
    HANDLE secret = CreateFileW(L".\\secrets.txt",
        GENERIC_READ, FILE_SHARE_READ, &sa, OPEN_EXISTING, 0, NULL);
    // (sa.bInheritHandle == TRUE here -- normally this would leak to the child)

    SIZE_T sz = 0;
    InitializeProcThreadAttributeList(NULL, 1, 0, &sz);
    auto* attrs = (LPPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(GetProcessHeap(), 0, sz);
    InitializeProcThreadAttributeList(attrs, 1, 0, &sz);

    HANDLE allowed[1] = { wr };
    UpdateProcThreadAttribute(attrs, 0,
        PROC_THREAD_ATTRIBUTE_HANDLE_LIST,
        allowed, sizeof(allowed), NULL, NULL);

    STARTUPINFOEXW si = {};
    si.StartupInfo.cb = sizeof(si);
    si.lpAttributeList = attrs;
    si.StartupInfo.dwFlags = STARTF_USESTDHANDLES;
    si.StartupInfo.hStdOutput = wr;
    si.StartupInfo.hStdError  = wr;
    si.StartupInfo.hStdInput  = GetStdHandle(STD_INPUT_HANDLE);
    PROCESS_INFORMATION pi = {};

    WCHAR cmd[] = L"cmd.exe /c set";
    if (!CreateProcessW(NULL, cmd, NULL, NULL, TRUE,
            EXTENDED_STARTUPINFO_PRESENT, NULL, NULL,
            &si.StartupInfo, &pi)) {
        wprintf(L"CreateProcess %lu\n", GetLastError());
        return 2;
    }
    CloseHandle(wr);   // parent's copy

    char buf[4096]; DWORD n;
    while (ReadFile(rd, buf, sizeof(buf)-1, &n, NULL) && n) {
        buf[n] = 0;
        fwrite(buf, 1, n, stdout);
    }
    WaitForSingleObject(pi.hProcess, INFINITE);
    CloseHandle(pi.hProcess); CloseHandle(pi.hThread);
    DeleteProcThreadAttributeList(attrs);
    HeapFree(GetProcessHeap(), 0, attrs);
    if (secret) CloseHandle(secret);
    CloseHandle(rd);
    return 0;
}
```

**What to look for**: the child sees the pipe (its env-dump goes through stdout) but does **not** receive a handle to `secrets.txt`, even though `secrets.txt`'s handle is inheritable and `bInheritHandles=TRUE`. The `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` takes priority — it's an allow-list, not an addition. Without the attribute, both handles would inherit. Process Hacker's "Handles" view confirms: the child has only one extra handle beyond its default set, and it's the pipe.

---

## Code in Practice — conpty_host.cpp (PSEUDOCONSOLE / ConPTY)

ConPTY is the modern way to embed a console — used by Windows Terminal, VS Code's integrated terminal, OpenSSH server, and tmux-style multiplexers. It avoids the historical mess of `AllocConsole`/`AttachConsole` and gives a clean PTY surface.

```cpp
// cl /EHsc /std:c++17 conpty_host.cpp
#include <windows.h>
#include <stdio.h>

static HRESULT setup_pty(HPCON* out_pty, HANDLE* in_rd, HANDLE* out_wr) {
    HANDLE p_in_rd = NULL, p_in_wr = NULL;
    HANDLE p_out_rd = NULL, p_out_wr = NULL;
    SECURITY_ATTRIBUTES sa = { sizeof(sa), NULL, FALSE };
    if (!CreatePipe(&p_in_rd, &p_in_wr, &sa, 0)) return E_FAIL;
    if (!CreatePipe(&p_out_rd, &p_out_wr, &sa, 0)) return E_FAIL;
    COORD size = { 80, 25 };
    HRESULT hr = CreatePseudoConsole(size, p_in_rd, p_out_wr, 0, out_pty);
    CloseHandle(p_in_rd);  // owned by PTY
    CloseHandle(p_out_wr); // owned by PTY
    *in_rd = p_out_rd;     // host reads child output here
    *out_wr = p_in_wr;     // host writes child input here
    return hr;
}

int wmain(void) {
    HPCON pty = NULL;
    HANDLE child_out = NULL, child_in = NULL;
    if (FAILED(setup_pty(&pty, &child_out, &child_in))) {
        wprintf(L"setup_pty failed\n"); return 1;
    }

    SIZE_T sz = 0;
    InitializeProcThreadAttributeList(NULL, 1, 0, &sz);
    auto* attrs = (LPPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(GetProcessHeap(), 0, sz);
    InitializeProcThreadAttributeList(attrs, 1, 0, &sz);
    UpdateProcThreadAttribute(attrs, 0,
        PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE,
        pty, sizeof(pty), NULL, NULL);

    STARTUPINFOEXW si = {};
    si.StartupInfo.cb = sizeof(si);
    si.lpAttributeList = attrs;
    PROCESS_INFORMATION pi = {};
    WCHAR cmd[] = L"cmd.exe";
    if (!CreateProcessW(NULL, cmd, NULL, NULL, FALSE,
            EXTENDED_STARTUPINFO_PRESENT, NULL, NULL,
            &si.StartupInfo, &pi)) {
        wprintf(L"CreateProcess %lu\n", GetLastError()); return 2;
    }

    // simple pump: read 1KB chunks and print
    char buf[1024]; DWORD n;
    for (int i = 0; i < 5; ++i) {
        if (ReadFile(child_out, buf, sizeof(buf)-1, &n, NULL) && n) {
            buf[n] = 0;
            fwrite(buf, 1, n, stdout);
            fflush(stdout);
        }
    }

    ClosePseudoConsole(pty);
    WaitForSingleObject(pi.hProcess, 1000);
    CloseHandle(pi.hProcess); CloseHandle(pi.hThread);
    DeleteProcThreadAttributeList(attrs);
    HeapFree(GetProcessHeap(), 0, attrs);
    return 0;
}
```

**What to look for**: the host program receives ANSI escape sequences (`\x1b[...`) instead of raw text — ConPTY translates the child's `WriteConsoleW` calls into VT sequences. That's the unified abstraction that lets one host serve `cmd.exe`, PowerShell, and WSL through the same pipe. Sysmon Event 1 records the child with `conhost.exe` as a sibling rather than parent (because ConPTY embeds conhost differently).

---

## Version Differences in Process Create

| Windows Version | Primary Call | Notes |
|-----------------|-------------|-------|
| NT 3.51 — XP | `kernel32!CreateProcess` → `NtCreateProcess` | Old "raw" syscall; many setup steps in user-mode |
| Server 2003 — Vista | `kernel32!CreateProcess` → `NtCreateProcessEx` | Added attributes, section opt-out |
| Vista — Win 7 | `kernel32!CreateProcessInternalW` → `NtCreateUserProcess` | Modern model; kernel owns more setup |
| Win 8.1+ | Same syscall, added `PsAttributeProtectionLevel`, `PsAttributeChildProcessPolicy` | PPL spawn supported |
| Win 10 1607 | `PsAttributeMitigationOptions` added; CFG can be forced at create | |
| Win 10 1703 | Child-process restriction policy | Edge, Office use heavily |
| Win 10 1809 | `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE`, `PROC_THREAD_ATTRIBUTE_BNO_ISOLATION` | ConPTY |
| Win 10 21H2 | CET shadow stacks | Hardware-backed |
| Win 11 22H2 | `PROC_THREAD_ATTRIBUTE_MACHINE_TYPE`, `PROC_THREAD_ATTRIBUTE_COMPONENT_FILTER` | ARM64EC scenarios |
| Win 11 23H2 | `PROC_THREAD_ATTRIBUTE_TRUSTED_APP` | Trusted-app marker |
| Win 11 24H2 | `MODULE_TAMPERING_PROTECTION_ALWAYS_ON` enforced for some inbox apps | Anti-injection |

### Historical Bugs Worth Remembering

1. **Pre-Win 7 unquoted service path**: services with paths like `C:\Program Files\Foo\bar.exe` (no quotes) cause `CreateProcess` to try `C:\Program.exe`, then `C:\Program Files\Foo.exe`, then `C:\Program Files\Foo\bar.exe`. Anyone who can write to `C:\` or `C:\Program Files\` (rare due to ACLs) gets code execution. Still occasionally exploitable on misconfigured third-party services.

2. **Win 7-only CREATE_NO_WINDOW quirk**: on Win 7, `CREATE_NO_WINDOW` would silently force `DETACHED_PROCESS` semantics, breaking apps that expected an attached console. Fixed in 8.

---

## Detection / EDR / Red-Team Angles

1. **Parent spoofing via `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`**: Sysmon v11+ records `OriginalParentImage` from the kernel's `PS_CREATE_NOTIFY_INFO.ParentProcessId` (set from the creating thread's process), while the spoof only affects what `EPROCESS.InheritedFromUniqueProcessId` records. The mismatch is the detection signal.

2. **Image-load callbacks vs LoadLibrary hooking**: shim-engine DLL injection bypasses user-mode `LoadLibraryW` hooks. Kernel `PsSetLoadImageNotifyRoutine` is the canonical detection.

3. **Mitigation downgrade**: a parent that explicitly unsets `CONTROL_FLOW_GUARD_ALWAYS_OFF` for a child it spawns is a strong indicator the child wants to execute non-CFG-instrumented code. Sysmon Event 1 captures the mitigation policy bits as `MitigationPolicy`.

4. **Token swap in `CreateProcessAsUserW`**: when used legitimately, the token comes from `LogonUserW` or a service. When used by attackers, the token is duplicated from another high-privilege process (`lsass.exe`, `winlogon.exe`). Sysmon Event 1's `LogonGuid` differs from the parent's — the discrepancy is searchable.

5. **`STARTF_UNTRUSTEDSOURCE` propagation**: when this is set, Office's Protected View kicks in. A defender hunting macro-based delivery can join "process created with `STARTF_UNTRUSTEDSOURCE`" with "process accessed sensitive file" to find post-exploitation activity.

---

## Pitfalls

1. **`lpCommandLine` mutability**: passing a string literal (`L"notepad.exe"`) causes `CreateProcess` to attempt to write to read-only memory on some paths — instant access violation. Always pass a writable buffer.

2. **`bInheritHandles=TRUE` leaks**: every inheritable handle goes to the child, including file handles, pipes, and registry keys. Use `PROC_THREAD_ATTRIBUTE_HANDLE_LIST`.

3. **Attribute list size**: `InitializeProcThreadAttributeList` requires the exact count. Over-sized lists return `ERROR_INVALID_PARAMETER`; under-sized cause heap corruption on `UpdateProcThreadAttribute`.

4. **Forgetting `EXTENDED_STARTUPINFO_PRESENT`**: a `STARTUPINFOEXW` with the flag missing causes the kernel to ignore `lpAttributeList` silently — your mitigation policy never takes effect, but `CreateProcess` returns success.

5. **`PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` token semantics**: the new process inherits the parent's token by default. If you spoof `lsass.exe` as parent and you're not SYSTEM, the call fails with access denied because LSASS's token can't be inherited by you. The trick of "use lsass as parent" requires `SeDebugPrivilege` and only some access bits.

6. **Job assignment race without `PROC_THREAD_ATTRIBUTE_JOB_LIST`**: the textbook pattern is `CreateProcess(CREATE_SUSPENDED)` → `AssignProcessToJobObject` → `ResumeThread`. There is a brief window between create and assign where the child exists and could be enumerated. `PROC_THREAD_ATTRIBUTE_JOB_LIST` closes this gap.

7. **CFG inheritance**: covered above — there is none. Every process re-evaluates.

8. **`CREATE_PROTECTED_PROCESS` without signing**: returns `STATUS_INVALID_IMAGE_HASH` immediately. The protection level must be supported by the EXE's signature.

---

## Examining in WinDbg

```
// Break on CreateProcessW in parent
bp kernel32!CreateProcessW

// Break on NtCreateUserProcess (the syscall boundary)
bp ntdll!NtCreateUserProcess

// Kernel-side: break when a new process is being built
bp nt!PspAllocateProcess

// Watch the CreateProcessInternalW flow
bp kernelbase!CreateProcessInternalW ".printf \"CreateProcessInternal: img=%mu cmd=%mu\\n\", poi(@rcx), poi(@rdx); g"

// After process is created, inspect EPROCESS
!process 0 0 notepad.exe
dt nt!_EPROCESS <addr> ImageFileName InheritedFromUniqueProcessId UniqueProcessId

// Check mitigation flags on child
dt nt!_EPROCESS <addr> MitigationFlags MitigationFlags2

// Trace the attribute list translation
bp kernelbase!BasepConvertWin32AttributeList

// Watch CSRSS notification
bp ntdll!CsrClientCallServer

// Watch process-create callbacks fire
bp nt!PspCallProcessNotifyRoutines
```

---

## Quick Revision Summary

| Concept | Key Takeaway |
|---------|-------------|
| `CreateProcessW` | 10-param Win32 wrapper; `lpCommandLine` must be writable |
| Internal flow | `kernel32` → `kernelbase!CreateProcessInternalW` → `NtCreateUserProcess` (Vista+ syscall) |
| `STARTUPINFOEXW` | Extends `STARTUPINFOW` with `LPPROC_THREAD_ATTRIBUTE_LIST`; requires `EXTENDED_STARTUPINFO_PRESENT` flag |
| Attribute list | 22+ attributes from Vista to Win 11 — parent spoof, handle list, mitigation policy, ConPTY, BNO isolation |
| Parent spoofing | `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`; detected by Sysmon v11+ `OriginalParentImage` mismatch |
| Mitigation policy | Two `DWORD64` values covering 40+ hardening features (DEP, ASLR, CFG, CET, XFG, non-MS binary block) |
| CFG inheritance | None — each child re-evaluates from its own `IMAGE_LOAD_CONFIG_DIRECTORY` + explicit parent policy |
| Handle inheritance | `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` = allow-list; prevents accidental leaks (CVE pattern) |
| AppCompat shim | `BasepCheckBadapp` → private `.sdb` → DLL mapped by `LdrpLoadShimEngine`; bypasses user-mode hooks |
| CSRSS | `CsrClientCallServer(BaseSrvCreateProcess)` → console host association; `conhost.exe` parented by `csrss.exe` |
| ConPTY | `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE` (Win 10 1809+); VT sequences via pipes |
| `dwCreationFlags` | 32 flags; `CREATE_SUSPENDED` for hollowing, `CREATE_SECURE_PROCESS` for VBS, `CREATE_BREAKAWAY_FROM_JOB` |
| Detection | Kernel callbacks (`PsSetCreateProcessNotifyRoutineEx`), ETW, Sysmon Event 1, image-load callbacks |
| Top pitfall | Forgetting `EXTENDED_STARTUPINFO_PRESENT` → attribute list silently ignored |
