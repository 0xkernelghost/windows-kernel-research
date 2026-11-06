# Lesson 10 — Process Callbacks (PsSetCreateProcessNotifyRoutineEx)

> **Goal**: understand kernel callbacks for process create/exit, image load, and how EDRs use them as the foundation of telemetry.

---

## The Callback API

```c
NTSTATUS PsSetCreateProcessNotifyRoutineEx(
    PCREATE_PROCESS_NOTIFY_ROUTINE_EX NotifyRoutine,
    BOOLEAN Remove);

typedef VOID (*PCREATE_PROCESS_NOTIFY_ROUTINE_EX)(
    PEPROCESS Process,
    HANDLE ProcessId,
    PPS_CREATE_NOTIFY_INFO CreateInfo);   // NULL on exit
```

---

## `PS_CREATE_NOTIFY_INFO` (When Creating)

```c
typedef struct _PS_CREATE_NOTIFY_INFO {
    SIZE_T Size;
    union {
        ULONG Flags;
        struct {
            ULONG FileOpenNameAvailable : 1;
            ULONG IsSubsystemProcess    : 1;
            ULONG Reserved              : 30;
        };
    };
    HANDLE ParentProcessId;
    CLIENT_ID CreatingThreadId;
    PFILE_OBJECT FileObject;             // image file
    PCUNICODE_STRING ImageFileName;
    PCUNICODE_STRING CommandLine;
    NTSTATUS CreationStatus;             // driver can set to deny
} PS_CREATE_NOTIFY_INFO;
```

---

## Driver Example

```c
VOID MyProcessNotify(PEPROCESS, HANDLE pid, PPS_CREATE_NOTIFY_INFO info) {
    if (info) {
        // process creation
        DbgPrint("Create PID %p Parent %p Path=%wZ Cmd=%wZ\n",
            pid, info->ParentProcessId,
            info->ImageFileName, info->CommandLine);
        
        // To block:
        // if (matchesBlocklist(info->ImageFileName))
        //     info->CreationStatus = STATUS_ACCESS_DENIED;
    } else {
        // process exit
        DbgPrint("Exit PID %p\n", pid);
    }
}

// in DriverEntry:
PsSetCreateProcessNotifyRoutineEx(MyProcessNotify, FALSE);

// in DriverUnload:
PsSetCreateProcessNotifyRoutineEx(MyProcessNotify, TRUE);
```

---

## Internals — The 64-Callback Array

There's a max of 64 callbacks system-wide. The kernel stores them in `nt!PspCreateProcessNotifyRoutine` — a fixed-size array of `EX_FAST_REF` entries. The high bits encode whether the routine is the legacy (`PsSetCreateProcessNotifyRoutine`) or extended (Ex/Ex2) variant, so the same array serves all three APIs. `PsSetCreateProcessNotifyRoutineEx` walks the array under `PspNotifyRoutinesLock`, inserts the new pointer in the first `NULL` slot, and bumps `nt!PspCreateProcessNotifyRoutineCount`. The 64-entry ceiling is a real ABI constant — registering the 65th driver returns `STATUS_INSUFFICIENT_RESOURCES`. On busy systems with five EDR vendors layered (yes, this happens), engineers occasionally hit this. Microsoft's response was `PsSetCreateProcessNotifyRoutineEx2` and Pico-provider support, not raising the cap.

---

## Callback Firing Context

A second internals nuance: the callback fires from `PspCallProcessNotifyRoutines`, called inline on the **creating thread** (the parent's), not on a worker thread. That means `KeGetCurrentThread()` inside the callback is the parent's thread, and `PsGetCurrentProcess()` is the parent. To inspect the child you must dereference the `Process` parameter or attach with `KeStackAttachProcess`. Many novice driver bugs come from assuming the current process is the new one. Worse, because the callback runs synchronously inline, any slow operation here directly inflates `CreateProcessW` wall-clock time — visible to telemetry as "process creation took 200ms" alerts when an EDR's behavioral engine stalls on a cloud lookup.

---

## Variants

| API | Difference |
|---|---|
| `PsSetCreateProcessNotifyRoutine` | Original (NT 4+); just process create/exit, no info |
| `PsSetCreateProcessNotifyRoutineEx` | Vista+; full info, can deny |
| `PsSetCreateProcessNotifyRoutineEx2` | Win10 RS2+; supports Pico processes (WSL1) |

### Image Load Callbacks

```c
PsSetLoadImageNotifyRoutine(MyImageLoadCallback);
PsSetLoadImageNotifyRoutineEx(MyImageLoadCallback, PS_IMAGE_NOTIFY_CONFLICTING_ARCHITECTURE);
```

### Thread Callbacks

```c
PsSetCreateThreadNotifyRoutine(MyThreadCallback);
PsSetCreateThreadNotifyRoutineEx(MyThreadCallback, PsCreateThreadNotifyNonSystem);
```

### Object Handle Creation

```c
ObRegisterCallbacks(&reg, &cookie);
// allows pre/post operation on PROCESS, THREAD, DESKTOP, etc.
```

### Registry

```c
CmRegisterCallbackEx(MyRegCallback, &altitude, DriverObject, NULL, &cookie, NULL);
```

Covered in Module 07.

---

## EDR Usage Pattern

A typical EDR driver:

1. Registers process, thread, image-load, registry, object-handle, minifilter callbacks.
2. Each callback emits an event via ETW custom provider OR via direct queue to user-mode service.
3. User-mode service correlates events, applies behavioral rules, decides allow/block.

For process injection detection: combination of:

- Thread callback (`CreateRemoteThread` targets another PID).
- Image load callback (DLL injected via `SetWindowsHookEx` → image-loaded event).
- Handle callback (suspicious open of cross-process with `PROCESS_VM_WRITE`).

---

## Limitations

- Process notify is not synchronous for `_EX` — kernel calls callbacks after the process is created (but before the initial thread runs). Setting `CreationStatus` to non-success does kill the process before it executes.
- Image load notify is called after image is mapped, not before — limit on prevention.
- No notification for handle duplication by default — use Ob callbacks.

---

## Sysmon Implementation

Sysmon (Sysinternals) is the reference EDR-lite implementation:

- Process create → Event 1.
- Image load → Event 7.
- Thread create → Event 8 (`CreateRemoteThread`).
- Driver load → Event 6.
- Network → Event 3.
- Registry set → Event 13.

Source not public, but behavior reverse-engineered. SysmonView (Olaf Hartong) helps visualize.

---

## Implementation Gotchas

- Callbacks run at **IRQL = PASSIVE_LEVEL**; can call most APIs (file I/O, registry, etc.).
- Be fast — slow callback delays process creation.
- Avoid recursive callbacks (e.g., calling `ZwCreateFile` from within a callback that creates an image-load notify).
- Beware kernel pool exhaustion — for high-throughput logging, queue events to a worker thread instead of inline.

---

## Detection from User-Mode

You cannot see callbacks themselves from user-mode. But you can:

- Monitor ETW providers EDRs use.
- Look for known EDR drivers in loaded driver list.
- Check `nt!PspCreateProcessNotifyRoutine` array (from kernel side).

The closest user-mode equivalent to a process-create kernel callback is the WMI `__InstanceCreationEvent` subscription against `Win32_ProcessStartTrace` (preferred) or `Win32_Process` (slower, more verbose). Unlike a kernel callback, WMI delivers the event after the process has already started running — so it's purely an observation channel, not a prevention channel. It does, however, give you `ProcessName`, `ProcessID`, `ParentProcessID`, and `SessionID` without requiring any handle or special privilege beyond `ROOT\CIMV2` read access (default for the local Administrators group). On Windows 10 1709+, ETW's `Microsoft-Windows-Kernel-Process` provider can also be consumed from user-mode via EventTracing APIs as `SystemTraceProvider`, but only by elevated callers in the Performance Log Users group.

---

## Code in Practice — wmi_proc_watch.cpp

Since you cannot register a `PsSetCreateProcessNotifyRoutineEx` callback from user-mode without a driver, the practical user-mode demo is a WMI sink subscribed to `Win32_ProcessStartTrace`. The snippet below installs a synchronous event sink, prints every new process system-wide for 30 seconds, and exits. This is the same mechanism Sysmon uses as a fallback when its kernel driver isn't loaded, and it's the same pipe Process Monitor uses for non-driver runs.

```cpp
// cl /EHsc /std:c++17 wmi_proc_watch.cpp /link wbemuuid.lib oleaut32.lib ole32.lib
#define _WIN32_DCOM
#include <windows.h>
#include <comdef.h>
#include <wbemidl.h>
#include <stdio.h>

#pragma comment(lib, "wbemuuid.lib")

class Sink : public IWbemObjectSink {
    LONG m_ref = 1;
public:
    HRESULT STDMETHODCALLTYPE QueryInterface(REFIID riid, void** ppv) override {
        if (riid == IID_IUnknown || riid == IID_IWbemObjectSink) {
            *ppv = this; AddRef(); return S_OK;
        }
        *ppv = NULL; return E_NOINTERFACE;
    }
    ULONG STDMETHODCALLTYPE AddRef() override { return InterlockedIncrement(&m_ref); }
    ULONG STDMETHODCALLTYPE Release() override {
        LONG r = InterlockedDecrement(&m_ref);
        if (!r) delete this;
        return r;
    }
    HRESULT STDMETHODCALLTYPE Indicate(LONG cObj, IWbemClassObject** objs) override {
        for (LONG i = 0; i < cObj; ++i) {
            VARIANT vName, vPid, vPpid;
            VariantInit(&vName); VariantInit(&vPid); VariantInit(&vPpid);
            objs[i]->Get(L"ProcessName", 0, &vName, 0, 0);
            objs[i]->Get(L"ProcessID", 0, &vPid, 0, 0);
            objs[i]->Get(L"ParentProcessID", 0, &vPpid, 0, 0);
            wprintf(L"NEW PID=%lu PPID=%lu Name=%s\n",
                vPid.uintVal, vPpid.uintVal, vName.bstrVal ? vName.bstrVal : L"?");
            VariantClear(&vName); VariantClear(&vPid); VariantClear(&vPpid);
        }
        return S_OK;
    }
    HRESULT STDMETHODCALLTYPE SetStatus(LONG, HRESULT, BSTR, IWbemClassObject*) override
    { return S_OK; }
};

int wmain(void) {
    CoInitializeEx(NULL, COINIT_MULTITHREADED);
    CoInitializeSecurity(NULL, -1, NULL, NULL,
        RPC_C_AUTHN_LEVEL_DEFAULT, RPC_C_IMP_LEVEL_IMPERSONATE,
        NULL, EOAC_NONE, NULL);

    IWbemLocator* loc = NULL;
    CoCreateInstance(CLSID_WbemLocator, 0, CLSCTX_INPROC_SERVER,
        IID_IWbemLocator, (void**)&loc);
    IWbemServices* svc = NULL;
    loc->ConnectServer(_bstr_t(L"ROOT\\CIMV2"), NULL, NULL, 0, 0, 0, 0, &svc);
    CoSetProxyBlanket(svc, RPC_C_AUTHN_WINNT, RPC_C_AUTHZ_NONE, NULL,
        RPC_C_AUTHN_LEVEL_CALL, RPC_C_IMP_LEVEL_IMPERSONATE, NULL, EOAC_NONE);

    Sink* sink = new Sink();
    svc->ExecNotificationQueryAsync(
        _bstr_t(L"WQL"),
        _bstr_t(L"SELECT * FROM Win32_ProcessStartTrace"),
        WBEM_FLAG_SEND_STATUS, NULL, sink);

    wprintf(L"Listening for 30s...\n");
    Sleep(30000);

    svc->CancelAsyncCall(sink);
    sink->Release();
    svc->Release();
    loc->Release();
    CoUninitialize();
    return 0;
}
```

**What to look for**: while the program is running, open a few apps (`notepad.exe`, `calc.exe`). Each one prints a line with its PID and parent PID — and you'll notice the parent is consistently `explorer.exe` for GUI launches and `cmd.exe` for CLI launches. The latency between `CreateProcess` and the WMI notification is typically 10-50ms; that delay is exactly why WMI alone is unsuited for prevention. For comparison, a kernel `PsSetCreateProcessNotifyRoutineEx` fires before the initial thread runs (often under 1ms), giving real prevention capability. Run `tasklist /svc | findstr WmiPrvSE` while the program is active — you'll see `WmiPrvSE.exe` instances spawned to service the subscription; killing them is a common evasion against WMI-based monitoring.

---

## Kernel Call Graph — Process Notify Firing

![Process Callback Architecture](assets/Lesson-10-callback-architecture.svg)

```
NtCreateUserProcess
 │
 ├─ PspAllocateProcess … PspInsertProcess (process is in PsActiveProcessHead)
 │
 └─ PspCallProcessNotifyRoutines(Process, Create=TRUE, NotifyInfo)
     │  ExAcquirePushLockShared(&PspNotifyRoutinesLock)
     │
     │  for slot in PspCreateProcessNotifyRoutine[0..63]:
     │     │ if slot == NULL: continue
     │     │ routine = slot & ~PSP_NOTIFY_FLAGS_MASK     // strip low-bit type tag
     │     │ type    = slot &  PSP_NOTIFY_FLAGS_MASK     // 0=legacy, 1=Ex, 2=Ex2
     │     │
     │     │ switch (type):
     │     │   case PspNotifyRoutineLegacy:
     │     │       routine(ParentPid, Pid, CreateBool)
     │     │   case PspNotifyRoutineEx:
     │     │       routine(EPROCESS, Pid, &NotifyInfo)  ← can set CreationStatus
     │     │   case PspNotifyRoutineEx2:
     │     │       routine(EPROCESS, Pid, &NotifyInfo)  ← Pico-aware
     │     │
     │     │ if (NotifyInfo.CreationStatus < 0):
     │     │     bail out → kernel will fail the create with that status
     │
     └─ ExReleasePushLockShared(&PspNotifyRoutinesLock)
```

### Important Properties

- **Inline, synchronous**. Runs on the creating thread; `PsGetCurrentProcess()` == parent.
- **Sequential, not parallel**. Each registered driver runs to completion before the next fires.
- **PASSIVE_LEVEL**. Most APIs are safe; no IRQL escalation.
- **Veto-capable**. Setting `NotifyInfo.CreationStatus` to a negative `NTSTATUS` (`STATUS_ACCESS_DENIED`, `STATUS_VIRUS_INFECTED`) causes the kernel to unwind and the spawn fails for the caller.
- **No re-entry**. Calling `PsSetCreateProcessNotifyRoutineEx(MyCallback, FALSE)` from inside a callback deadlocks on `PspNotifyRoutinesLock`.

---

## All Callback APIs

### Process

| API | Variant | Pico aware | Vetoable | Win since |
|---|---|---|---|---|
| `PsSetCreateProcessNotifyRoutine` | Legacy | No | No | NT 4 |
| `PsSetCreateProcessNotifyRoutineEx` | Extended | No | Yes | Vista |
| `PsSetCreateProcessNotifyRoutineEx2` | Pico-aware | Yes | Yes | Win10 RS2 |

### Thread

| API | Filter |
|---|---|
| `PsSetCreateThreadNotifyRoutine` | All threads |
| `PsSetCreateThreadNotifyRoutineEx` | `PsCreateThreadNotifyNonSystem` to skip kernel system threads |

### Image Load

| API | Notes |
|---|---|
| `PsSetLoadImageNotifyRoutine` | Fires for every image map (EXE, DLL, kernel module) |
| `PsSetLoadImageNotifyRoutineEx` | Adds flags incl. `PS_IMAGE_NOTIFY_CONFLICTING_ARCHITECTURE` |

---

## Handle Creation — ObRegisterCallbacks

```c
OB_OPERATION_REGISTRATION ops[2] = {
    { PsProcessType, OB_OPERATION_HANDLE_CREATE | OB_OPERATION_HANDLE_DUPLICATE,
      PreOpProcess, PostOpProcess },
    { PsThreadType, OB_OPERATION_HANDLE_CREATE | OB_OPERATION_HANDLE_DUPLICATE,
      PreOpThread, PostOpThread },
};
OB_CALLBACK_REGISTRATION reg = {
    .Version          = OB_FLT_REGISTRATION_VERSION,
    .OperationRegistrationCount = 2,
    .Altitude         = RTL_CONSTANT_STRING(L"320000"),
    .RegistrationContext = NULL,
    .OperationRegistration = ops,
};
ObRegisterCallbacks(&reg, &cookie);
```

The Altitude string is a Microsoft-assigned float (yes, a string-encoded float) that determines call order. Higher altitudes run first. Microsoft hands out altitude ranges to vendors via the Allocated File System Filter Altitudes list (`oem/iso/altitudes.htm`). Squatting on someone else's altitude is a load-order bug that takes minutes to track down and weeks to fix politically.

Inside `PreOpProcess` you receive `OB_PRE_OPERATION_INFORMATION` which lets you strip access bits from the desired access mask via `Parameters->CreateHandleInformation.DesiredAccess &= ~PROCESS_VM_READ` (etc.). This is how AV products prevent malware from opening lsass with `PROCESS_VM_READ` — they hand back a handle with that bit cleared.

---

## Registry — CmRegisterCallbackEx

```c
LARGE_INTEGER cookie;
CmRegisterCallbackEx(MyRegCallback, &altitude, DriverObject, NULL, &cookie, NULL);
```

`MyRegCallback(context, op, opInfo)` — receives `REG_NOTIFY_CLASS` enum identifying the op (`RegNtPreSetValueKey`, `RegNtPostCreateKey`, etc.) with corresponding `*_INFORMATION` struct.

---

## File System Minifilter

Out of scope here (Module 09 covers I/O & filters). The filter framework (`fltmgr.sys`) is the registered way to intercept file operations; raw IRP-hooking is deprecated.

---

## `PS_CREATE_NOTIFY_INFO` Fields in Detail

```c
typedef struct _PS_CREATE_NOTIFY_INFO {
    SIZE_T Size;                       // sizeof
    union {
        ULONG Flags;
        struct {
            ULONG FileOpenNameAvailable : 1;  // ImageFileName.Buffer is set
            ULONG IsSubsystemProcess    : 1;  // Pico (WSL1) — Ex2 only
            ULONG Reserved              : 30;
        };
    };
    HANDLE ParentProcessId;            // PPID
    CLIENT_ID CreatingThreadId;        // actual creator (defeats parent-spoof)
    PFILE_OBJECT FileObject;           // image's FILE_OBJECT
    PCUNICODE_STRING ImageFileName;    // NT path (\Device\HarddiskVolume1\...)
    PCUNICODE_STRING CommandLine;      // raw cmdline, NOT argv-split
    NTSTATUS CreationStatus;           // write here to veto
} PS_CREATE_NOTIFY_INFO;
```

`CreatingThreadId` is the field worth pinning down. It's set from the calling thread's `ETHREAD.ClientId` at the time of `NtCreateUserProcess`. Parent-spoofing attacks set `PsAttributeParentProcess` (which controls `EPROCESS.InheritedFromUniqueProcessId`), but they cannot forge `CreatingThreadId` — EDRs that pivot on the creator's actual thread/PID see through parent-spoof.

---

## ETW Threat Intelligence — The Privileged Sibling

A subset of process-related events are restricted to PPL-Antimalware consumers (`Microsoft-Windows-Threat-Intelligence`, GUID `{f4e1897c-bb5d-5668-f1d8-040f4d8dd344}`). These events:

| EID | Name | Triggered by |
|---|---|---|
| 1 | AllocateVirtualMemory | `NtAllocateVirtualMemory` to another process |
| 2 | ProtectVirtualMemory | `NtProtectVirtualMemory` to another process |
| 3 | MapView | Section mapped into another process |
| 4 | OpenProcess | Successful `NtOpenProcess` |
| 5 | OpenThread | Successful `NtOpenThread` |
| 6 | SetContextThread | Cross-process `NtSetContextThread` |
| 7 | ReadVirtualMemory | Cross-process VM read |
| 8 | WriteVirtualMemory | Cross-process VM write |
| 9 | SuspendResumeThread | Cross-process suspend/resume |
| 10 | QueueUserApc | Cross-process `NtQueueApcThread` |
| 12 | CreateRemoteThread | `RtlCreateUserThread` cross-process |
| 13 | DriverLoad | `NtLoadDriver` |
| 14 | DriverLoad → image-load correlation | |
| 15 | TokenChange | Primary token replacement |
| 17 | ProcessNotForUnload | Process marked critical/protected |

To consume EtwTi, your service must run as PPL-Antimalware and register via `StartTraceW` with the special provider GUID. Defender, CrowdStrike, SentinelOne all do this. Unprivileged tools get `ERROR_ACCESS_DENIED`.

---

## Variant B — ObRegisterCallbacks for Process-Handle Stripping (ProtectPids.sys)

Below is the kernel-side template for a driver that strips dangerous access bits from `PROCESS_VM_READ`/`PROCESS_VM_WRITE`/`PROCESS_VM_OPERATION`/`PROCESS_TERMINATE` when the target is a known-protected PID list. This is the same pattern Defender's `WdFilter.sys` uses to protect LSASS even on systems without RunAsPPL.

```c
// driver: ProtectPids.sys
// cl /kernel /Zi ProtectPids.c /link /SUBSYSTEM:NATIVE /DRIVER /ENTRY:DriverEntry
#include <ntddk.h>

static PVOID  g_ObCallbackHandle = NULL;
static HANDLE g_ProtectedPids[8] = { 0 };
static const ACCESS_MASK STRIP_MASK =
    PROCESS_VM_READ | PROCESS_VM_WRITE | PROCESS_VM_OPERATION |
    PROCESS_TERMINATE | PROCESS_SUSPEND_RESUME | PROCESS_CREATE_THREAD |
    PROCESS_DUP_HANDLE | PROCESS_SET_INFORMATION;

static BOOLEAN IsProtected(HANDLE pid) {
    for (int i = 0; i < 8; ++i)
        if (g_ProtectedPids[i] == pid) return TRUE;
    return FALSE;
}

OB_PREOP_CALLBACK_STATUS PreOpProcess(
    PVOID RegistrationContext,
    POB_PRE_OPERATION_INFORMATION OpInfo)
{
    UNREFERENCED_PARAMETER(RegistrationContext);

    // Allow the kernel itself; only filter user-mode requesters.
    if (OpInfo->KernelHandle) return OB_PREOP_SUCCESS;

    PEPROCESS target = (PEPROCESS)OpInfo->Object;
    HANDLE targetPid = PsGetProcessId(target);

    if (!IsProtected(targetPid)) return OB_PREOP_SUCCESS;

    // Don't filter self-access.
    if (PsGetCurrentProcessId() == targetPid) return OB_PREOP_SUCCESS;

    if (OpInfo->Operation == OB_OPERATION_HANDLE_CREATE) {
        ACCESS_MASK before = OpInfo->Parameters->CreateHandleInformation.DesiredAccess;
        OpInfo->Parameters->CreateHandleInformation.DesiredAccess &= ~STRIP_MASK;
        DbgPrint("[ProtectPids] PID %p tried to open PID %p with 0x%X -> 0x%X\n",
            PsGetCurrentProcessId(), targetPid,
            before, OpInfo->Parameters->CreateHandleInformation.DesiredAccess);
    } else if (OpInfo->Operation == OB_OPERATION_HANDLE_DUPLICATE) {
        OpInfo->Parameters->DuplicateHandleInformation.DesiredAccess &= ~STRIP_MASK;
    }
    return OB_PREOP_SUCCESS;
}

VOID ProcessNotify(PEPROCESS Process, HANDLE ProcessId, PPS_CREATE_NOTIFY_INFO Info) {
    UNREFERENCED_PARAMETER(Process);
    if (!Info) return;   // exit
    if (Info->ImageFileName && Info->ImageFileName->Buffer) {
        // Auto-protect lsass.exe by image name (anti-rename evasion).
        UNICODE_STRING lsa = RTL_CONSTANT_STRING(
            L"\\Device\\HarddiskVolume3\\Windows\\System32\\lsass.exe");
        if (RtlEqualUnicodeString(Info->ImageFileName, &lsa, TRUE)) {
            for (int i = 0; i < 8; ++i)
                if (!g_ProtectedPids[i]) { g_ProtectedPids[i] = ProcessId; break; }
            DbgPrint("[ProtectPids] auto-protecting lsass PID %p\n", ProcessId);
        }
    }
}

VOID DriverUnload(PDRIVER_OBJECT DrvObj) {
    UNREFERENCED_PARAMETER(DrvObj);
    if (g_ObCallbackHandle) ObUnRegisterCallbacks(g_ObCallbackHandle);
    PsSetCreateProcessNotifyRoutineEx(ProcessNotify, TRUE);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DrvObj, PUNICODE_STRING RegPath) {
    UNREFERENCED_PARAMETER(RegPath);
    DrvObj->DriverUnload = DriverUnload;

    OB_OPERATION_REGISTRATION ops[1] = {
        { PsProcessType,
          OB_OPERATION_HANDLE_CREATE | OB_OPERATION_HANDLE_DUPLICATE,
          PreOpProcess, NULL }
    };
    UNICODE_STRING altitude = RTL_CONSTANT_STRING(L"320001");
    OB_CALLBACK_REGISTRATION reg = {
        OB_FLT_REGISTRATION_VERSION, 1, altitude, NULL, ops };

    NTSTATUS s = ObRegisterCallbacks(&reg, &g_ObCallbackHandle);
    if (!NT_SUCCESS(s)) return s;

    s = PsSetCreateProcessNotifyRoutineEx(ProcessNotify, FALSE);
    if (!NT_SUCCESS(s)) {
        ObUnRegisterCallbacks(g_ObCallbackHandle);
        return s;
    }
    DbgPrint("[ProtectPids] loaded\n");
    return STATUS_SUCCESS;
}
```

**What to look for**: after loading (and signing — `ObRegisterCallbacks` requires the driver to be signed with the WHQL or test-mode signature), `lsass.exe` becomes effectively unreadable from user-mode even without RunAsPPL. Mimikatz `sekurlsa::logonpasswords` fails on `OpenProcess`. Defender ships a far more sophisticated version of exactly this driver as part of `WdFilter.sys`.

---

## Worked Trace — What an EDR Sees During Process Injection

Attacker flow: `notepad.exe` injects shellcode into `explorer.exe`.

1. `notepad` calls `OpenProcess(PROCESS_VM_WRITE | PROCESS_VM_OPERATION | PROCESS_CREATE_THREAD, ..., explorerPid)`.
   - EDR's `ObRegisterCallbacks` `PreOpProcess` fires. Caller PID = notepad. Target = explorer. Access mask is suspicious for that caller/target pair. EDR logs event, may strip bits or deny.
2. If not denied: handle returned with all bits.
3. `notepad` calls `VirtualAllocEx(hExplorer, NULL, size, MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE)`.
   - EtwTi `AllocateVirtualMemory` event fires (PPL-Antimalware sees: source=notepad, target=explorer, protection=ERW). Highly suspicious.
4. `notepad` calls `WriteProcessMemory(hExplorer, addr, shellcode, size, NULL)`.
   - EtwTi `WriteVirtualMemory` event. Source=notepad, target=explorer, size=N. Definitely an alert.
5. `notepad` calls `CreateRemoteThread(hExplorer, NULL, 0, (LPTHREAD_START_ROUTINE)addr, ...)`.
   - EDR's thread notify callback fires in explorer's context. `StartAddress` = addr (in the freshly-allocated page, not in any module). Plus EtwTi `CreateRemoteThread` event.

At this point the EDR has **4 independent telemetry signals** tying notepad → explorer. The behavioral engine raises severity to High and may terminate notepad outright.

Detection layers that fired: 1x Ob callback, 4x EtwTi event, 1x thread callback. This is why kernel callbacks remain the EDR foundation — user-mode hooks can be patched out, but the kernel side is in the trusted boundary.

---

## Version Differences

| Version | Callback feature |
|---|---|
| NT 4 | `PsSetCreateProcessNotifyRoutine` (basic) |
| Win2000 | Thread notify, image notify added |
| XP | None major |
| Vista | `PsSetCreateProcessNotifyRoutineEx` — vetoable |
| Win7 | `ObRegisterCallbacks` (process/thread) |
| Win8 | `PsSetLoadImageNotifyRoutineEx`, registry callback v2 |
| Win8.1 | None major |
| Win10 1507 | Ob callbacks for desktop, registry |
| Win10 1607 | EtwTi provider exposed to PPL-AM |
| Win10 RS2 | `PsSetCreateProcessNotifyRoutineEx2` (Pico) |
| Win10 1809 | `PsSetCreateThreadNotifyRoutineEx` |
| Win10 19H1 | Secure ETW (`Microsoft-Windows-Threat-Intelligence` mature) |
| Win11 21H2 | Alt-Syscall provider registration (`KeRegisterAltSystemCallProvider`) |
| Win11 22H2 | Smart App Control hooks into ETW + callbacks |
| Win11 23H2 | App Isolation augments callback set for sandboxed apps |
| Win11 24H2 / Server 2025 | Pluton-attested callbacks (HW root of trust on events) |

---

## Detection / Red-Team / Forensic Angles

1. **`!callbacks` WinDbg extension** — dumps every registered process/thread/image callback with the driver's name. Critical first-step in EDR fingerprinting.
2. **`PsSetCreateProcessNotifyRoutineEx` removal via direct array poke** — historical rootkit technique. PatchGuard catches it within 30 seconds; HVCI prevents it entirely.
3. **Callback bypass via SSDT hook on `NtCreateUserProcess`** — utterly blocked on x64 by PatchGuard.
4. **Slow callbacks cause user-visible lag** — if process spawn takes >100ms, suspect a sync cloud lookup in an EDR callback.
5. **EtwTi event consumer enumeration** — `logman query providers Microsoft-Windows-Threat-Intelligence` shows registered consumers (must be admin to see).
6. **Detecting your own EDR's callback** — load `EnumKernelCallbacks.sys` or use Process Hacker with the KSystemInformer driver to walk `PspCreateProcessNotifyRoutine`.

---

## Pitfalls

1. **Allocating from PagedPool inside an image-load callback that fires at high IRQL during section creation** — historically caused `IRQL_NOT_LESS_OR_EQUAL` bug checks. Modern callbacks all run at PASSIVE_LEVEL so this is less of an issue, but always check IRQL in DDI doc.
2. **Holding a spinlock across `IoFileObjectType` dereferences** — file objects can require paged structures. Use `FltGetFileNameInformation` instead.
3. **Mutex deadlock with `PspNotifyRoutinesLock`** — never register/unregister a notify routine from inside another notify routine. Queue the action to a worker thread.
4. **`info->ImageFileName` is NT path, not Win32** — `\Device\HarddiskVolume3\Windows\System32\notepad.exe`, not `C:\Windows\System32\notepad.exe`. Resolve via `RtlVolumeDeviceToDosName` if you need Win32.
5. **Veto via `CreationStatus = STATUS_ACCESS_DENIED` doesn't terminate the caller** — only blocks the new process. The parent gets the NTSTATUS from `CreateProcess`.
6. **64-callback limit** — past 64 registered drivers, the 65th gets `STATUS_INSUFFICIENT_RESOURCES`. The limit is global, not per-driver-class.
7. **Pico processes silently skip Ex (non-Ex2) callbacks** — if you register only Ex, you miss WSL1 processes.
8. **`ObRegisterCallbacks` altitude collisions** — two drivers at the same altitude fight for load order; the second to load may fail to register. Use a unique altitude assigned by Microsoft.

---

## WinDbg Commands

```
!callbacks                                     ; dump ALL registered callbacks (process, thread, image, ob)
dps nt!PspCreateProcessNotifyRoutine L40       ; raw array dump (64 slots)
dt nt!_PS_CREATE_NOTIFY_INFO                   ; structure layout
bp nt!PspCallProcessNotifyRoutines             ; catch callback dispatch
bp nt!PsSetCreateProcessNotifyRoutineEx        ; catch callback registration
bp nt!ObpCallPreOperationCallbacks             ; catch Ob callback dispatch
!process 0 0                                   ; list all processes
!drvobj <driver_addr> 2                        ; driver dispatch table (find callback driver)
lm m WdFilter                                  ; check if Defender's filter driver is loaded
```

---

## Quick Revision Summary

| Concept | Key Point |
|---|---|
| `PsSetCreateProcessNotifyRoutineEx` | Register callback for process create/exit; can veto via `CreationStatus` |
| `PspCreateProcessNotifyRoutine` | Fixed 64-slot `EX_FAST_REF` array in kernel |
| `PspNotifyRoutinesLock` | Shared push lock during dispatch; exclusive during register/unregister |
| Callback context | Fires on **parent's thread** — `PsGetCurrentProcess()` = parent, not child |
| `PS_CREATE_NOTIFY_INFO.CreatingThreadId` | Actual creator — defeats parent-PID spoofing |
| `PS_CREATE_NOTIFY_INFO.CreationStatus` | Set negative NTSTATUS to veto (e.g. `STATUS_ACCESS_DENIED`) |
| `ObRegisterCallbacks` | Pre/post hooks on handle create/duplicate — strip access bits |
| Altitude | String-encoded float; higher runs first; Microsoft-assigned |
| EtwTi | PPL-Antimalware-only ETW provider for cross-process operations |
| `WdFilter.sys` | Defender's ObRegisterCallbacks driver — protects lsass |
| 64-callback limit | ABI constant; `STATUS_INSUFFICIENT_RESOURCES` on 65th |
| Image load callback | Fires **after** map — observation only, not prevention |
| Thread callback | Catches `CreateRemoteThread` — `StartAddress` for injection detect |
| Sysmon | Reference EDR-lite; Event 1 = process, Event 7 = image, Event 8 = thread |
| `!callbacks` | WinDbg command to dump all registered kernel callbacks |

![ETW-Ti & Ob Callbacks](assets/Lesson-10-etwti-ob-callbacks.svg)
