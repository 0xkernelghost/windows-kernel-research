# Lesson 08 — Filter Drivers & Minifilters

![Filter Manager altitudes and call order](assets/Lesson-08-minifilter-altitudes.svg)

---

## 1. Filter Manager (fltmgr.sys) Overview

**Quick:** Filter Manager replaces legacy filter drivers (pre-Vista) with a managed model. Each minifilter registers an altitude (ordering number) and callbacks for specific I/O operations. FltMgr dispatches IRPs to registered filters in altitude order.

**Deep Dive:**

Filter Manager (`fltmgr.sys`) sits in the I/O stack just above the file system driver (NTFS, ReFS). It attaches via `IoAttachDeviceToDeviceStack`, creating a **frame device object** above the FS device object. All minifilters within the same altitude range share that frame device.

When the I/O Manager calls `IoCallDriver` on the frame, FltMgr enters `FltpDispatch`, which:

1. Builds a `_FLT_CALLBACK_DATA` from the IRP (translation layer — the original IRP keeps moving down the stack)
2. Walks the per-volume instance list in **altitude-descending** order
3. For each instance, looks up the registered pre-op callback for the major function and invokes it
4. Pre-op return value drives the next step (pass through, short-circuit, or defer)
5. After all instances have run pre-ops, FltMgr passes the call down to the next device in the stack
6. On completion (`IoCompleteRequest`), FltMgr's completion routine runs each instance's **post-op in altitude-ascending** order

A **frame** is the unit of attachment. If two minifilters' altitudes are very different, FltMgr can sit two frames in the stack with a legacy filter sandwiched between them — this is the only way pre-Vista filters interoperate with modern minifilters.

---

## 2. Altitudes

**Quick:** Altitudes are numeric strings assigned by Microsoft. They determine who sees the IRP first. Pre-ops run highest-first (descending); post-ops run lowest-first (ascending).

**Deep Dive:**

Standard altitude ranges:

| Range | Class | Examples |
|---|---|---|
| 420000–429999 | FSFilter Top | (reserved) |
| 360000–389999 | FSFilter Activity Monitor | Sysmon, ProcMon, EDR telemetry |
| 320000–329999 | FSFilter Anti-Virus | Defender (328010), CrowdStrike, SentinelOne |
| 280000–289999 | FSFilter Content Screener | DLP (Symantec 280600) |
| 260000–269999 | FSFilter Replication | DFSR, OneDrive (180850) |
| 220000–229999 | FSFilter Continuous Backup | |
| 200000–209999 | FSFilter Open File | |
| 180000–189999 | FSFilter Security Enhancer | |
| 170000–179999 | FSFilter System Recovery | volsnap (180400) |
| 160000–169999 | FSFilter Activity Monitor | |
| 140000–149999 | FSFilter Encryption | EFS (145000), BitLocker FileCrypt (141100) |
| 130000–139999 | FSFilter HSM | cloud tiering, wcifs (130900), bindflt (130800) |
| 120000–129999 | FSFilter Compression | wof (124900) |
| 100000–109999 | FSFilter Copy Protection | |

The altitude string is registered in the registry:

```
HKLM\SYSTEM\CurrentControlSet\Services\<FilterName>\Instances\<InstanceName>\Altitude
```

Validated at filter load (`FltLoadFilter` / boot) against the vendor allocation Microsoft maintains. Used by `fltmgr.sys` to insert the filter into the `FLT_FILTER` list maintained per-frame.

**Why ordering matters:** The "AV gets first crack at `IRP_MJ_CREATE`" rule works because anti-virus altitudes (320000) are higher than encryption altitudes (140000) higher than the file system itself (0). Pre-op runs in altitude-descending order → AV inspects the original path before BitLocker/EFS transforms it. Post-op runs in altitude-ascending order → AV inspects the decrypted result on the way back up. Load a poorly-altituded filter at 100000 and your "AV" actually inspects ciphertext.

Two filters at the same altitude **cannot** co-exist on a single volume — the second instance fails with `STATUS_FLT_INSTANCE_ALTITUDE_COLLISION`. The vendor must request a new altitude from Microsoft rather than picking one arbitrarily.

---

## 3. Enterprise Altitude Stack

**Quick:** A typical enterprise endpoint runs 8–15 default minifilters, plus 3–5 EDR additions.

**Deep Dive:**

| Altitude | Owner | Class |
|---|---|---|
| 328010 | WdFilter (Microsoft Defender) | Anti-Virus |
| 321410 | CrowdStrike CSAgent | Anti-Virus |
| 321410 | SentinelOne SentinelAgent | Anti-Virus (collision possible) |
| 321100 | McAfee mfehidk | Anti-Virus |
| 320500 | Trend Micro tmcomm | Anti-Virus |
| 280600 | Symantec DLP | Content Screener |
| 268000 | Veeam VeeamFCT | Replication |
| 180451 | OneDrive cldflt | Replication |
| 180400 | volsnap | System Recovery |
| 145000 | EFS (EFSrTL) | Encryption |
| 141100 | BitLocker FileCrypt | Encryption |
| 135000 | luafv (UAC virtualization) | Encryption |
| 130900 | wcifs (Windows Container Isolation) | HSM |
| 130800 | bindflt (Windows bind mounts) | HSM |
| 124900 | wof (Windows Overlay Filter) | Compression |

The full allocation list ships at the Microsoft docs "Allocated Altitudes" page.

---

## 4. Minifilter Skeleton

**Quick:** A minifilter uses `FltRegisterFilter` + `FltStartFiltering`. It declares which I/O operations it cares about via `FLT_OPERATION_REGISTRATION`.

**Deep Dive:**

```cpp
// Minifilter DriverEntry — registers callbacks and starts filtering
NTSTATUS DriverEntry(PDRIVER_OBJECT DrvObj, PUNICODE_STRING) {
    // Declare which IRP major functions we care about
    FLT_OPERATION_REGISTRATION ops[] = {
        { IRP_MJ_CREATE,  0, MyPreCreate,  MyPostCreate },  // intercept file opens
        { IRP_MJ_WRITE,   0, MyPreWrite,   NULL },          // intercept writes (no post needed)
        { IRP_MJ_OPERATION_END }                             // sentinel — terminates the array
    };

    FLT_REGISTRATION reg = {};
    reg.Size = sizeof(reg);
    reg.Version = FLT_REGISTRATION_VERSION;
    reg.OperationRegistration = ops;                     // our callback table
    reg.FilterUnloadCallback = MyUnload;                 // called on fltmc unload
    reg.InstanceSetupCallback = MyInstanceSetup;         // called when attaching to a volume
    reg.InstanceQueryTeardownCallback = MyInstanceQueryTeardown;
    reg.InstanceTeardownStartCallback = MyInstanceTeardownStart;
    reg.InstanceTeardownCompleteCallback = MyInstanceTeardownComplete;

    PFLT_FILTER filter;
    NTSTATUS s = FltRegisterFilter(DrvObj, &reg, &filter);  // register with FltMgr
    if (!NT_SUCCESS(s)) return s;

    s = FltStartFiltering(filter);                       // activate — start receiving callbacks
    if (!NT_SUCCESS(s)) { FltUnregisterFilter(filter); return s; }

    return STATUS_SUCCESS;
}
```

---

## 5. Pre-Operation Callback

**Quick:** Pre-op callbacks receive `FLT_CALLBACK_DATA` and return a status that tells FltMgr whether to pass the IRP through, short-circuit it, or defer it.

**Deep Dive:**

```cpp
// Pre-create callback — inspects the file being opened
FLT_PREOP_CALLBACK_STATUS MyPreCreate(
    PFLT_CALLBACK_DATA Data,           // FltMgr's wrapper around the IRP
    PCFLT_RELATED_OBJECTS RelObjs,     // Filter, Volume, Instance, FileObject
    PVOID* CompletionContext)           // handoff slot: pre-op → post-op
{
    // Get the normalized file name from FltMgr's name cache
    PFLT_FILE_NAME_INFORMATION fi;
    FltGetFileNameInformation(Data,
        FLT_FILE_NAME_NORMALIZED | FLT_FILE_NAME_QUERY_DEFAULT, &fi);
    FltParseFileNameInformation(fi);
    // fi->Name       = full path
    // fi->Volume     = \Device\HarddiskVolume3
    // fi->ParentDir  = \Users\j\
    // fi->FinalComponent = notepad.exe

    if (IsBadFile(&fi->FinalComponent)) {
        // Block the open — set the IRP status and short-circuit
        Data->IoStatus.Status = STATUS_ACCESS_DENIED;
        Data->IoStatus.Information = 0;
        FltReleaseFileNameInformation(fi);      // must release — ref-counted!
        return FLT_PREOP_COMPLETE;              // don't pass to next filter or FS
    }
    FltReleaseFileNameInformation(fi);
    return FLT_PREOP_SUCCESS_NO_CALLBACK;       // pass through, no post-op needed
}
```

---

## 6. Pre-op Return Values

**Quick:** Six possible return values control the IRP's fate.

**Deep Dive:**

| Pre-op Return | Effect |
|---|---|
| `FLT_PREOP_SUCCESS_NO_CALLBACK` | Let it through; no post callback for this filter |
| `FLT_PREOP_SUCCESS_WITH_CALLBACK` | Let through, fire post-op on return |
| `FLT_PREOP_COMPLETE` | Short-circuit; FltMgr completes the IRP with `Data->IoStatus` |
| `FLT_PREOP_PENDING` | Filter has parked the request; must later call `FltCompletePendedPreOperation` |
| `FLT_PREOP_DISALLOW_FASTIO` | Only on fast-I/O path; forces the call to go through IRP path |
| `FLT_PREOP_SYNCHRONIZE` | Request must be processed synchronously even if normally async; rare |

---

## 7. Post-Operation Callback

**Quick:** Post-op runs in ascending altitude order after the FS completes the IRP.

**Deep Dive:**

```cpp
// Post-create callback — examine the result of the file open
FLT_POSTOP_CALLBACK_STATUS MyPostCreate(
    PFLT_CALLBACK_DATA Data,           // same Data as pre-op, now with IoStatus filled
    PCFLT_RELATED_OBJECTS RelObjs,
    PVOID CompletionContext,           // whatever pre-op stashed via the PVOID* slot
    FLT_POST_OPERATION_FLAGS flags)    // FLTFL_POST_OPERATION_DRAINING if volume teardown
{
    // Check if the create succeeded
    if (!NT_SUCCESS(Data->IoStatus.Status)) {
        return FLT_POSTOP_FINISHED_PROCESSING;    // open failed, nothing to do
    }
    // Examine, log, or modify the result here
    return FLT_POSTOP_FINISHED_PROCESSING;         // continue unwinding post-ops
}
```

Post-op return values:

| Post-op Return | Effect |
|---|---|
| `FLT_POSTOP_FINISHED_PROCESSING` | Normal: continue up the altitude stack |
| `FLT_POSTOP_MORE_PROCESSING_REQUIRED` | Pause; resume later via `FltCompletePendedPostOperation` |
| `FLT_POSTOP_DISALLOW_FSFILTER_IO` | Reject fast-I/O so request retries on IRP path |

---

## 8. Key Kernel Structures

![FltMgr dispatch and structures](assets/Lesson-08-fltmgr-dispatch.svg)

**Quick:** `FLT_CALLBACK_DATA` replaces the raw IRP in callbacks. `FLT_IO_PARAMETER_BLOCK` carries operation specifics. `FLT_RELATED_OBJECTS` gives context about filter, volume, instance, and file.

**Deep Dive:**

```cpp
// FLT_CALLBACK_DATA — the minifilter's view of an I/O operation
typedef struct _FLT_CALLBACK_DATA {
    FLT_CALLBACK_DATA_FLAGS Flags;       // FLTFL_CALLBACK_DATA_IRP_OPERATION,
                                         // FAST_IO_OPERATION, FS_FILTER_OPERATION
    PETHREAD                Thread;       // requesting thread
    PFLT_IO_PARAMETER_BLOCK Iopb;         // operation-specific parameters
    IO_STATUS_BLOCK         IoStatus;     // .Status, .Information — set this to complete
    struct _FLT_TAG_DATA_BUFFER* TagData; // reparse data for STATUS_REPARSE
    union {
        struct {
            LIST_ENTRY QueueLinks;
            PVOID      QueueContext[2];
        };
        PVOID FilterContext[4];           // arbitrary slot for filter-private state
    };
    KPROCESSOR_MODE         RequestorMode; // UserMode or KernelMode
} FLT_CALLBACK_DATA, *PFLT_CALLBACK_DATA;
```

```cpp
// FLT_IO_PARAMETER_BLOCK — mirrors IRP stack location
typedef struct _FLT_IO_PARAMETER_BLOCK {
    ULONG          IrpFlags;
    UCHAR          MajorFunction;       // IRP_MJ_CREATE, IRP_MJ_WRITE, etc.
    UCHAR          MinorFunction;
    UCHAR          OperationFlags;
    UCHAR          Reserved;
    PFILE_OBJECT   TargetFileObject;    // the file being operated on
    PFLT_INSTANCE  TargetInstance;      // the instance handling this op
    FLT_PARAMETERS Parameters;          // union: Create, Read, Write, etc. (mirrors IRP)
} FLT_IO_PARAMETER_BLOCK, *PFLT_IO_PARAMETER_BLOCK;
```

```cpp
// FLT_RELATED_OBJECTS — passed to every pre/post callback
typedef struct _FLT_RELATED_OBJECTS {
    USHORT          Size;
    USHORT          TransactionContext;
    PFLT_FILTER     Filter;        // your registration handle
    PFLT_VOLUME     Volume;        // which volume this instance is on
    PFLT_INSTANCE   Instance;      // your attachment to this volume
    PFILE_OBJECT    FileObject;    // the target file
    PKTRANSACTION   Transaction;   // TxF/ReFS, if any
} FLT_RELATED_OBJECTS, *PFLT_RELATED_OBJECTS, *PCFLT_RELATED_OBJECTS;
```

The `CompletionContext` slot (`PVOID*` third parameter in pre-op) is the handoff mechanism: anything allocated in pre-op and needed in post-op goes here. FltMgr passes the same pointer back.

---

## 9. Worked Example — IRP_MJ_CREATE End-to-End

**Quick:** A full walkthrough from `CreateFileW` through FltMgr pre-ops → NTFS → post-ops → return.

**Deep Dive:**

```
User-mode: CreateFile(L"\\??\\C:\\Users\\j\\notepad.exe", ...)
  → kernel32!CreateFileW
  → ntdll!NtCreateFile (syscall)
     → nt!ObOpenObjectByName
        → nt!IopParseDevice on \??\C:\Users\j\notepad.exe
           → resolves \??\C: → \Device\HarddiskVolume3 via symlink
           → allocates FILE_OBJECT
           → nt!IopCreateFile builds IRP_MJ_CREATE
              → nt!IoCallDriver(\Device\HarddiskVolume3 stack top)
                 → fltmgr!FltpCreate
                    → FltpPerformPreCallbacks (altitude DESCENDING)
                       [328010] WdFilter!WdReadPreCreate
                          - check process, path, prevalence
                          - return FLT_PREOP_SUCCESS_WITH_CALLBACK
                       [321410] CrowdStrike CSAgent
                          - similar checks
                       [135000] luafv!LuafvPreCreate
                          - UAC virtualization: maybe redirect to VirtualStore
                    → nt!IoCallDriver(NTFS devobj)
                       → Ntfs!NtfsFsdCreate
                          → Ntfs!NtfsCommonCreate
                             → walk MFT, build FCB/SCB
                             → if reparse point: STATUS_REPARSE
                             → normal: open succeeds
                    ← post-callbacks BOTTOM-UP (altitude ASCENDING)
                       [135000] luafv post: maybe swap names
                       [321410] CrowdStrike post: telemetry
                       [328010] WdFilter post: scan, allow/deny
                    → IRP returned to I/O Manager
  → NtCreateFile returns NTSTATUS, fills HANDLE
  ← CreateFileW returns BOOL
```

On `STATUS_REPARSE`, FltMgr completes the call back to `IopParseDevice`, which rewrites the name and reissues — the whole stack is re-entered from the top. AV filters see every attempt, not just the first.

---

## 10. Communication with User-Mode

![Comm port and EDR architecture](assets/Lesson-08-commport-edr.svg)

**Quick:** Filter Manager provides a kernel↔user comm port. Kernel side: `FltCreateCommunicationPort` + `FltSendMessage`. User side: `FilterConnectCommunicationPort` + `FilterGetMessage` + `FilterReplyMessage`.

**Deep Dive:**

Kernel side creates the port:

```cpp
FltCreateCommunicationPort(filter, &commPort, ...);
```

User-mode connects and drains events:

```cpp
FilterConnectCommunicationPort(L"\\MyMinifilter", 0, NULL, 0, NULL, &h);
FilterSendMessage(h, in, inSize, out, outSize, &returned);
```

Key behaviors:

- `FILTER_MESSAGE_HEADER` and `FILTER_REPLY_HEADER` are mandatory prefixes; FltMgr correlates request and reply via `MessageId`
- Kernel `FltSendMessage` **blocks synchronously** until user-mode replies or timeout expires
- If the user side dies → `STATUS_PORT_DISCONNECTED`; the filter must have a fallback policy (allow vs deny)
- User-mode service does **not** need `SeLoadDriverPrivilege` to open the port — the driver's port creation specified the security descriptor
- Only `FilterLoad` / `FilterUnload` need `SeLoadDriverPrivilege`

---

## 11. Filter Manager APIs

**Quick:** Kernel-mode uses `Flt*` functions. User-mode uses `fltlib.dll` wrappers over IOCTLs to the Filter Manager device.

**Deep Dive:**

### Kernel-Mode (Flt*)

| Category | API |
|---|---|
| Registration | `FltRegisterFilter`, `FltStartFiltering`, `FltUnregisterFilter` |
| Volume / instance | `FltAttachVolume`, `FltDetachVolume`, `FltEnumerateVolumes`, `FltGetVolumeInstanceFromName` |
| File I/O (from inside a callback) | `FltCreateFile`, `FltReadFile`, `FltWriteFile`, `FltClose`, `FltFlushBuffers` |
| Name parsing | `FltGetFileNameInformation`, `FltParseFileNameInformation`, `FltReleaseFileNameInformation` |
| Context (per-FCB/per-volume/per-instance state) | `FltAllocateContext`, `FltSetXxxContext`, `FltGetXxxContext`, `FltDeleteContext` |
| Comms | `FltCreateCommunicationPort`, `FltSendMessage` (kernel→user), `FilterReplyMessage` (user→kernel) |
| Async helpers | `FltQueueDeferredIoWorkItem`, `FltAllocateDeferredIoWorkItem` |
| Transaction (TxF, ReFS commit/abort) | `FltEnlistInTransaction`, `FltGetTransactionContext` |

### User-Mode (fltlib.dll)

| Win32 Wrapper | Underlying IOCTL |
|---|---|
| `FilterLoad` / `FilterUnload` | `IOCTL_MGR_FLT_LOAD` / `_UNLOAD` (needs `SeLoadDriverPrivilege`) |
| `FilterFindFirst` / `FilterFindNext` | `IOCTL_MGR_FLT_ENUM_FILTERS` |
| `FilterInstanceFindFirst` / `FilterInstanceFindNext` | `IOCTL_MGR_FLT_ENUM_INSTANCES` |
| `FilterAttach` / `FilterDetach` | per-volume attach |
| `FilterConnectCommunicationPort` | open private port to filter |
| `FilterSendMessage` | user→kernel message |

---

## 12. Code — list-minifilters.cpp (Enumerate All Minifilters)

**Quick:** Uses `fltlib.dll` to enumerate all registered minifilters and display their name, frame, instances, and altitude.

**Deep Dive:**

```cpp
// cl /EHsc /W4 list-minifilters.cpp /link fltlib.lib
// Enumerate every minifilter currently registered with fltmgr.sys
// Reports name, frame ID, instance count, altitude — same as fltmc filters
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <fltuser.h>      // fltlib user-mode header
#include <cstdio>

int main(void) {
    DWORD needed = 0;
    BYTE  buf[2048];

    HANDLE find = NULL;
    // FilterFindFirst — start enumeration of registered minifilters
    HRESULT hr = FilterFindFirst(FilterAggregateStandardInformation,
        buf, sizeof(buf), &needed, &find);
    if (FAILED(hr)) {
        fprintf(stderr, "FilterFindFirst: 0x%08lX\n", hr);
        return 1;
    }

    printf("%-32s %-6s %-9s %-10s\n",
        "Name", "Frame", "Instances", "Altitude");
    printf("%-32s %-6s %-9s %-10s\n",
        "----", "-----", "---------", "--------");

    do {
        auto* info = (PINSTANCE_AGGREGATE_STANDARD_INFORMATION)buf;
        auto& mf = info->Type.MiniFilter;  // union member for minifilter info
        wchar_t name[128] = {};
        wchar_t altitude[64] = {};

        // Extract name and altitude from variable-length buffer
        if (mf.FilterNameLength)
            memcpy(name, (BYTE*)info + mf.FilterNameBufferOffset,
                min(mf.FilterNameLength, sizeof(name) - 2));
        if (mf.FilterAltitudeLength)
            memcpy(altitude, (BYTE*)info + mf.FilterAltitudeBufferOffset,
                min(mf.FilterAltitudeLength, sizeof(altitude) - 2));

        wprintf(L"%-32s %-6u %-9u %s\n",
            name, mf.FrameID, mf.NumberOfInstances, altitude);

        // FilterFindNext — continue enumeration
        hr = FilterFindNext(find, FilterAggregateStandardInformation,
            buf, sizeof(buf), &needed);
    } while (SUCCEEDED(hr));

    FilterFindClose(find);   // close enumeration handle
    return 0;
}
```

No privileges required — only `FilterLoad` / `FilterUnload` need `SeLoadDriverPrivilege`. A clean Win11 system shows 8–15 minifilters; an EDR-managed endpoint adds 3–5 more.

---

## 13. Code — edr-port-listener.cpp (Comm Port Consumer)

**Quick:** User-mode EDR agent pattern: connect to minifilter comm port, drain events, reply with allow/deny.

**Deep Dive:**

```cpp
// cl /EHsc /W4 edr-port-listener.cpp /link fltlib.lib
// Standard EDR pattern: open comm port, drain messages, reply allow/deny
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <fltuser.h>
#include <cstdio>

#pragma pack(push, 8)
struct EventMessage {
    FILTER_MESSAGE_HEADER hdr;    // mandatory prefix — FltMgr fills MessageId
    ULONG  EventId;               // filter-defined: CREATE, WRITE, etc.
    ULONG  ProcessId;             // originating PID
    ULONG  ThreadId;              // originating TID
    ULONG  PathLen;               // byte length of Path
    WCHAR  Path[260];             // file path that triggered the event
};

struct EventReply {
    FILTER_REPLY_HEADER hdr;      // mandatory prefix — must echo MessageId
    BOOL  Allow;                  // TRUE = permit, FALSE = block
};
#pragma pack(pop)

int main() {
    HANDLE port = NULL;
    // Open the communication port published by the kernel minifilter
    HRESULT hr = FilterConnectCommunicationPort(L"\\MyEdrMiniPort",
        0, NULL, 0, NULL, &port);
    if (FAILED(hr)) {
        fprintf(stderr, "FilterConnectCommunicationPort: 0x%08lX\n", hr);
        return 1;
    }
    printf("Connected to minifilter port.\n");

    for (;;) {
        EventMessage msg{};
        // FilterGetMessage — blocks until kernel sends an event
        hr = FilterGetMessage(port, &msg.hdr, sizeof(msg), NULL);
        if (FAILED(hr)) {
            fprintf(stderr, "FilterGetMessage: 0x%08lX\n", hr);
            break;   // port disconnected or error
        }
        wprintf(L"event=%lu pid=%lu tid=%lu path=%.*s\n",
            msg.EventId, msg.ProcessId, msg.ThreadId,
            msg.PathLen / 2, msg.Path);

        // Simple policy: deny writes to System32 from non-system PIDs
        EventReply rep{};
        rep.hdr.Status    = 0;
        rep.hdr.MessageId = msg.hdr.MessageId;   // correlate reply to request
        rep.Allow = !(wcsstr(msg.Path, L"\\System32\\")
                      && msg.ProcessId > 4);      // PID 4 = System
        // FilterReplyMessage — unblocks the kernel's FltSendMessage
        FilterReplyMessage(port, &rep.hdr, sizeof(rep));
    }

    CloseHandle(port);
    return 0;
}
```

---

## 14. INF and Registration

**Quick:** Minifilters are installed via INF. The INF declares the altitude, instance type, service entry, and load order group.

**Deep Dive:**

```ini
[ServiceInstall]
DisplayName    = "My Minifilter"
ServiceType    = 2                   ; SERVICE_FILE_SYSTEM_DRIVER
StartType      = 3                   ; SERVICE_DEMAND_START (or 0 for boot)
ErrorControl   = 1
ServiceBinary  = %12%\myminifilter.sys
LoadOrderGroup = "FSFilter Activity Monitor"

[Instances]
DefaultInstance = "MyMinifilter"
[MyMinifilter.Instances]
Altitude        = "360100"
Flags           = 0x0
```

Management commands:

```
fltmc load <Name>          ; load the driver
fltmc attach <Name> <Vol>  ; attach instance to a specific volume
fltmc detach <Name> <Vol>  ; detach from volume
fltmc unload <Name>        ; unload the driver
fltmc instances            ; list all active filter instances
fltmc instances -v C:      ; per-volume instance chain
fltmc filters              ; list all registered filters
```

---

## 15. FltMgr Internals — Frames, Instances, Dispatch

**Quick:** FltMgr creates frame device objects above the FS. `FltpDispatch` translates IRPs to `FLT_CALLBACK_DATA` and walks the instance list.

**Deep Dive:**

1. FltMgr attaches once per file-system volume via `IoAttachDeviceToDeviceStack`, creating a frame device object above the FS device object
2. All minifilters within the same altitude range share that frame
3. When `IoCallDriver` hits the frame, FltMgr enters `FltpDispatch`:
   - Builds `_FLT_CALLBACK_DATA` from the IRP
   - Walks per-volume instance list in altitude-descending order
   - Invokes each instance's pre-op callback for the major function
   - Pre-op return drives next step
4. After all pre-ops: `IoCallDriver` to next device (FS)
5. On completion: post-ops in altitude-ascending order

If two minifilters' altitudes are very different, FltMgr creates **separate frames** with a legacy filter sandwiched between them — the only interop path for pre-Vista filters.

WinDbg inspection:

```
0: kd> !fltkd.frames         ; filter frames per altitude
0: kd> !fltkd.filters        ; registered filters
0: kd> !fltkd.instances      ; per-volume instances
0: kd> !fltkd.volumes        ; volumes with attached instances
```

---

## 16. Common EDR Usage

**Quick:** EDRs register at altitude 320000–329999, monitor creates/writes, block threats, and report telemetry via comm port.

**Deep Dive:**

EDRs (CrowdStrike, SentinelOne, Defender) register at altitude in the 320000 range. They:

1. **Monitor `IRP_MJ_CREATE`** for suspicious paths — shadow copy access, LSASS dump attempts, registry hive reads
2. **Inspect `IRP_MJ_WRITE`** for ransomware encryption patterns (entropy analysis, known ransomware headers)
3. **Block** by returning `FLT_PREOP_COMPLETE` with `STATUS_ACCESS_DENIED`
4. **Report telemetry** to user-mode service via comm port

**Sysmon FS Driver** — registers in the activity monitor range (360000+):
- Event 11 (`FileCreate`) — new file created
- Event 23 (`FileDelete`) — file deleted

**WdFilter** (Defender Real-Time Protection) at altitude 328010:
- Pre-create: check process reputation, file path, prevalence
- Post-create: trigger scan on first access
- Pre-write: ransomware behavior detection

---

## 17. Version Differences

| Version | Change |
|---|---|
| Pre-Vista | Legacy filter drivers, hand-written attach via `IoAttachDevice`. Brittle ordering, no class concept |
| Vista | Filter Manager + altitude system introduced. WDK templates for minifilters |
| Win 7 | Minifilter transactional callbacks for TxF |
| Win 8 | Minifilter callbacks for ReFS (no MFT but same FltMgr interface) |
| Win 10 | `FLT_REGISTRATION_VERSION_0204` adds new operation callbacks for cloud reparse points (`FltGetReparsePointData`) |
| Win 11 | `FLT_REGISTRATION_VERSION_0205` adds OpLock / lease support for SMB-direct |

---

## 18. Detection / EDR Angle

**Quick:** Every commercial EDR ships a minifilter at altitude 320000–329999. Absence on a managed endpoint is a red flag. Attackers target minifilter detach, higher-altitude shims, and comm port hijacking.

**Deep Dive:**

| Technique | Detail |
|---|---|
| `fltmc detach` | Admin can detach AV from a volume. ETW `Microsoft-Windows-FilterManager` Event ID 4 logs attach/detach |
| Higher-altitude shim | Load a 360100-altitude filter that returns `FLT_PREOP_COMPLETE` on AV's telemetry paths → blinds WdFilter at 328010 |
| Comm port hijack | Duplicate handle to EDR's comm port, send fake Allow replies |
| `FilterUnload` | Needs `SeLoadDriverPrivilege`. Tamper Protection blocks it for Defender |
| Filter unload events | `Microsoft-Windows-FilterManager/Operational`, Event ID 4 — first-class tamper detection signal |

**Defenses:**
- ETW tamper events for detach/unload
- PPL for AV drivers (Protected Process Light)
- Port security descriptor + caller PID verification
- Absence of AV minifilter in `fltmc` on managed endpoint = critical alert

---

## 19. Pitfalls

1. **`FltGetFileNameInformation` in pre-create** — the name isn't finalized until post-create. Use `FLT_FILE_NAME_OPENED` in post-op, or `FLT_FILE_NAME_QUERY_DEFAULT` with `FLT_FILE_NAME_NORMALIZED` and accept that pre-op names may differ from final
2. **Long pre-op work** — pre-op runs in arbitrary thread context, often at `APC_LEVEL`. Don't do disk I/O synchronously — use `FltQueueDeferredIoWorkItem`
3. **Stack-allocated `FLT_CALLBACK_DATA` fields** — context stashed in `Data->FilterContext[]` must outlive completion. Use heap or `FltAllocateContext`
4. **Forgetting `FltReleaseFileNameInformation`** — each `FltGetFileNameInformation` is reference-counted. Leak = pool leak
5. **Synchronous `FltSendMessage` from arbitrary thread** — blocks until user-mode replies. If your user agent dies, the kernel filter call hangs and the whole FS may hang. Always specify a timeout
6. **Touching the IRP itself** — from inside an FltMgr callback, operate on `FLT_CALLBACK_DATA`, not the underlying IRP. `Data->IoStatus` is what you set; FltMgr propagates to the IRP
7. **Filtering ALL operations** — each registered callback is overhead. Register only what you need

---

## 20. Inspection Commands

```
fltmc filters                           ; list all registered minifilters with altitude
fltmc instances                         ; list all active instances
fltmc instances -v C:                   ; per-volume instance chain on C:
fltmc load <Name>                       ; load a minifilter (needs SeLoadDriverPrivilege)
fltmc unload <Name>                     ; unload a minifilter
fltmc attach <Name> <Volume>            ; attach to a specific volume
fltmc detach <Name> <Volume>            ; detach from a volume

0: kd> !fltkd.frames                    ; filter frames per altitude
0: kd> !fltkd.filters                   ; all registered filters
0: kd> !fltkd.instances                 ; per-volume instances
0: kd> !fltkd.volumes                   ; volumes with attached instances
0: kd> !fltkd.filter <addr>             ; details on a specific filter
0: kd> dt fltmgr!_FLT_FILTER <addr>     ; dump FLT_FILTER structure
0: kd> dt fltmgr!_FLT_INSTANCE <addr>   ; dump FLT_INSTANCE structure
0: kd> dt fltmgr!_FLT_CALLBACK_DATA <addr> ; dump callback data
```

---

## 21. Extra Tool — minifilter-monitor.cpp (Real-Time Attach/Detach Watcher)

```cpp
// cl /EHsc /W4 minifilter-monitor.cpp /link fltlib.lib
// Snapshot minifilter state, then poll for changes (attach/detach/load/unload)
// Useful for tamper detection: alert on any AV filter disappearing
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <fltuser.h>
#include <cstdio>
#include <map>
#include <string>

struct FilterState {
    std::wstring altitude;
    ULONG instances;
};

static std::map<std::wstring, FilterState> snapshot() {
    std::map<std::wstring, FilterState> m;
    BYTE buf[4096];
    DWORD needed;
    HANDLE find = NULL;
    HRESULT hr = FilterFindFirst(FilterAggregateStandardInformation,
        buf, sizeof(buf), &needed, &find);
    if (FAILED(hr)) return m;
    do {
        auto* info = (PINSTANCE_AGGREGATE_STANDARD_INFORMATION)buf;
        auto& mf = info->Type.MiniFilter;
        wchar_t name[128] = {}, alt[64] = {};
        if (mf.FilterNameLength)
            memcpy(name, (BYTE*)info + mf.FilterNameBufferOffset,
                min(mf.FilterNameLength, sizeof(name)-2));
        if (mf.FilterAltitudeLength)
            memcpy(alt, (BYTE*)info + mf.FilterAltitudeBufferOffset,
                min(mf.FilterAltitudeLength, sizeof(alt)-2));
        m[name] = { alt, mf.NumberOfInstances };
        hr = FilterFindNext(find, FilterAggregateStandardInformation,
            buf, sizeof(buf), &needed);
    } while (SUCCEEDED(hr));
    FilterFindClose(find);
    return m;
}

int main() {
    printf("[*] Taking initial minifilter snapshot...\n");
    auto prev = snapshot();
    for (auto& [n,s] : prev)
        wprintf(L"  %-30s alt=%-8s inst=%u\n", n.c_str(), s.altitude.c_str(), s.instances);
    printf("[*] Monitoring for changes (Ctrl+C to stop)...\n");

    for (;;) {
        Sleep(2000);  // poll every 2 seconds
        auto curr = snapshot();
        // Detect removals (filter unloaded or detached)
        for (auto& [n,s] : prev) {
            if (curr.find(n) == curr.end())
                wprintf(L"[!] REMOVED: %s (was alt=%s)\n", n.c_str(), s.altitude.c_str());
            else if (curr[n].instances < s.instances)
                wprintf(L"[!] DETACHED: %s inst %u -> %u\n", n.c_str(), s.instances, curr[n].instances);
        }
        // Detect additions
        for (auto& [n,s] : curr) {
            if (prev.find(n) == prev.end())
                wprintf(L"[+] ADDED: %s alt=%s inst=%u\n", n.c_str(), s.altitude.c_str(), s.instances);
            else if (s.instances > prev[n].instances)
                wprintf(L"[+] ATTACHED: %s inst %u -> %u\n", n.c_str(), prev[n].instances, s.instances);
        }
        prev = curr;
    }
    return 0;
}
```

This tool snapshots the minifilter state and polls every 2 seconds for changes. Alerts on filter load/unload and instance attach/detach — useful for tamper detection on endpoints where AV filters should always be present.
