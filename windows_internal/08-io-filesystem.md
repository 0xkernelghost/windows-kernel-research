# 🔌 08 — I/O & File System

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | IRP anatomy · driver stacks · sync/async · IOCP · IOCTL demo · NTFS · minifilters · reparse points · VSS |
| 🔗 Prev | [07 — Object Manager & Sync](07-object-manager-sync.md) · **Next:** [09 — Registry Internals](09-registry-internals.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 8.1 | [I/O Manager Overview](#81-io-manager-overview) |
| 8.2 | [IRP Anatomy](#82-irp-anatomy) |
| 8.3 | [Driver Stack: `DRIVER_OBJECT`, `DEVICE_OBJECT`, `FILE_OBJECT`](#83-driver-stack-driver_object-device_object-file_object) |
| 8.4 | [Synchronous vs Asynchronous I/O](#84-synchronous-vs-asynchronous-io) |
| 8.5 | [I/O Completion Ports (IOCP)](#85-io-completion-ports-iocp) |
| 8.6 | [IOCTLs — The Practical User↔Kernel Demo](#86-ioctls--the-practical-userkernel-demo) |
| 8.7 | [NTFS Architecture](#87-ntfs-architecture) |
| 8.8 | [Other File Systems](#88-other-file-systems) |
| 8.9 | [Filter Drivers & Minifilters](#89-filter-drivers--minifilters) |
| 8.10 | [Reparse Points, Junctions & Symlinks](#810-reparse-points-junctions--symlinks) |
| 8.11 | [Volumes & Volume Shadow Copy (VSS)](#811-volumes--volume-shadow-copy-vss) |

---

## 8.1 I/O Manager Overview

Drivers do not call each other — they sit in **device stacks** and exchange **I/O Request Packets (IRPs)**. This is the machinery behind *every* `CreateFile` on a device, every `DeviceIoControl`, every read/write on disk.

## 8.2 IRP Anatomy

```text
┌──────────────────────────── IRP ─────────────────────────────┐
│  Irp->MdlAddress        (MDL for METHOD_*_DIRECT)            │
│  Irp->AssociatedIrp.SystemBuffer   (METHOD_BUFFERED copy)    │
│  Irp->UserBuffer         (raw user pointer — METHOD_NEITHER) │
│  Irp->IoStatus { Status, Information }                       │
│  ┌── IO_STACK_LOCATION [n]  ← top of stack ───────────────┐  │
│  │  MajorFunction = IRP_MJ_DEVICE_CONTROL                 │  │
│  │  Parameters.DeviceIoControl:                           │  │
│  │     IoControlCode · InputBufferLength ·                │  │
│  │     OutputBufferLength · Type3InputBuffer              │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌── IO_STACK_LOCATION [n-1]  ← one per lower driver ─────┐  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

Every driver in the stack owns **one `IO_STACK_LOCATION`** — that is why `IoGetCurrentIrpStackLocation` and `IoSkipCurrentIrpStackLocation` are the two most fundamental driver idioms.

## 8.3 Driver Stack: `DRIVER_OBJECT`, `DEVICE_OBJECT`, `FILE_OBJECT`

```mermaid
flowchart TB
    DRV["🚚 _DRIVER_OBJECT<br/>(one per loaded driver image)<br/>· MajorFunction table (dispatch entry points)<br/>· DriverUnload · DriverSection<br/>· DeviceObject → list head"]:::drv
    subgraph STACK ["Device stack for one PDO/device"]
        DO1["🎯 _DEVICE_OBJECT (filter)"]:::d
        DO2["🎯 _DEVICE_OBJECT (function driver)"]:::d
        DO3["🎯 _DEVICE_OBJECT (bus/PDO)"]:::d
    end
    FO["📄 _FILE_OBJECT<br/>(one per CreateFile — user's session with a device)<br/>· FsContext / FsContext2 (driver-private state)<br/>· FileName · CurrentByteOffset · RelatedFileObject"]:::f

    DRV -- "DeviceObject list" --> STACK
    FO -- "Vpb/DeviceObject → top of stack" --> DO1
    DO1 -- "AttachedDevice / LowerDeviceObject" --> DO2 --> DO3

    classDef drv fill:#935116,stroke:#f5b041,color:#ffffff
    classDef d   fill:#21618c,stroke:#aed6f1,color:#ffffff
    classDef f   fill:#1e8449,stroke:#a9dfbf,color:#ffffff
```

- `DriverEntry` fills the `MajorFunction` dispatch table; `AddDevice` (WDM) attaches filter/function device objects to the stack.
- The **FILE_OBJECT** is the kernel-side meaning of a user `HANDLE` to a file/device: `CreateFileW` → `IRP_MJ_CREATE` → FILE_OBJECT created; `CloseHandle` → `IRP_MJ_CLEANUP` + `IRP_MJ_CLOSE`.
- Drivers keep per-open state in `FsContext`/`FsContext2` — a classic place to check for races (two opens, one context).

## 8.4 Synchronous vs Asynchronous I/O

```c
// Synchronous: thread blocks until IRP completes
HANDLE h = CreateFileW(L"C:\\data.bin", GENERIC_READ, FILE_SHARE_READ,
                       NULL, OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);

// Asynchronous: IRP runs in parallel; OVERLAPPED carries event + offsets
OVERLAPPED ov = { 0 };
ov.hEvent = CreateEventW(NULL, TRUE, FALSE, NULL);
ReadFile(h, buf, len, NULL, &ov);                 // returns immediately
// ... other work ...
GetOverlappedResult(h, &ov, &transferred, TRUE);  // wait for IOSB (or wait ov.hEvent)
```

- The `OVERLAPPED` struct maps to the kernel's posted IOSB + optional event; cancellation is `CancelIoEx` — the cancel request flows down the device stack like any other IRP.
- A file opened without `FILE_FLAG_OVERLAPPED` *synchronizes* at the file-object level — serialized byte-offset I/O — even if issued from multiple threads.

## 8.5 I/O Completion Ports (IOCP)

IOCP is the scalable async-I/O engine — kernel-side it is a **KQUEUE dispatcher object**; completions are packets pulled by a pool of threads:

```mermaid
flowchart LR
    IRPS["📨 completed IRPs<br/>(files attached to the port)"]:::i
    KQ["🧩 KQUEUE / completion port<br/>(concurrent-activity counter)"]:::k
    T1["🧵 pool thread"]:::t
    T2["🧵 pool thread"]:::t
    T3["🧵 pool thread (blocked: over-concurrency)"]:::tb

    IRPS -- "completion packets" --> KQ
    KQ -- "GetQueuedCompletionStatus" --> T1
    KQ --> T2
    KQ -- "held back until active count drops" --> T3

    classDef i  fill:#935116,stroke:#f5b041,color:#ffffff
    classDef k  fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef t  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef tb fill:#566573,stroke:#d5d8dc,color:#ffffff
```

```c
HANDLE port = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, 2); // 2 = concurrency hint
CreateIoCompletionPort(hFile, port, (ULONG_PTR)ctxPerFile, 0);          // attach file → port

ULONG_PTR key; OVERLAPPED* pov; DWORD n;
while (GetQueuedCompletionStatus(port, &n, &key, &pov, INFINITE)) {
    ProcessCompletion(key, pov, n);   // packet = finished I/O or PostQueuedCompletionStatus
}
```

- The **concurrency value** is not a thread count — it is how many threads the kernel *unblocks at once*; extra threads block to prevent thrashing.
- `PostQueuedCompletionStatus` injects custom packets — the standard shutdown mechanism.

## 8.6 IOCTLs — The Practical User↔Kernel Demo

An `IOCTL_*` is a packed 32-bit value — and each field is security-relevant:

```text
CTL_CODE(DeviceType, Function, Method, Access)
 31          16 15    14 13        2 1  0
┌───────────────┬────────┬────────────┬─────┐
│  DeviceType   │ Access │  Function  │Mode │
└───────────────┴────────┴────────────┴─────┘
Method: 0=BUFFERED  1=IN_DIRECT  2=OUT_DIRECT  3=NEITHER
```

| Method | Input buffer arrives as | Output buffer | Risk profile |
|--------|------------------------|---------------|--------------|
| `METHOD_BUFFERED` | `SystemBuffer` (kernel **copy**) | same buffer copied back | safest — user memory never touched directly |
| `METHOD_IN_DIRECT` | `SystemBuffer` (copy) | **MDL** pinning user pages | MDL must be checked (read-only?) |
| `METHOD_OUT_DIRECT` | `SystemBuffer` (copy) | **MDL** (write) | validate MDL length/protection |
| `METHOD_NEITHER` | **raw user pointer** (`Type3InputBuffer`) | **raw** `Irp->UserBuffer` | ⚠️ most dangerous — every pointer must be `ProbeForRead/Write` + captured, or it is a bug |

Kernel driver — the *entire* user→kernel data path:

```c
// The device exposes: IOCTL_RING_GET — ring3 asks, ring0 answers.
#define RING_DEVICE_TYPE 0x8000
#define IOCTL_RING_GET \
    CTL_CODE(RING_DEVICE_TYPE, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)

typedef struct _RING_REQUEST {
    ULONG  ProcessId;
    CHAR   ImageName[16];
} RING_REQUEST, *PRING_REQUEST;

NTSTATUS RingDispatchDeviceControl(PDEVICE_OBJECT DevObj, PIRP Irp)
{
    UNREFERENCED_PARAMETER(DevObj);
    PIO_STACK_LOCATION io = IoGetCurrentIrpStackLocation(Irp);
    NTSTATUS status = STATUS_INVALID_DEVICE_REQUEST;
    ULONG_PTR info = 0;

    if (io->MajorFunction == IRP_MJ_DEVICE_CONTROL &&
        io->Parameters.DeviceIoControl.IoControlCode == IOCTL_RING_GET)
    {
        // METHOD_BUFFERED: SystemBuffer is a kernel copy sized
        // max(InputBufferLength, OutputBufferLength) — never a user pointer.
        ULONG outLen = io->Parameters.DeviceIoControl.OutputBufferLength;

        if (outLen >= sizeof(RING_REQUEST)) {
            PRING_REQUEST req = (PRING_REQUEST)Irp->AssociatedIrp.SystemBuffer;

            PEPROCESS target;
            // LookupByProcessId takes a safe reference — the process cannot die mid-use
            if (NT_SUCCESS(PsLookupProcessByProcessId(
                    (HANDLE)(ULONG_PTR)req->ProcessId, &target)))
            {
                __try {
                    RtlCopyMemory(req->ImageName,
                                  PsGetProcessImageFileName(target), 15);
                    info = sizeof(RING_REQUEST);
                    status = STATUS_SUCCESS;
                } __finally {
                    ObDereferenceObject(target);   // release the safe reference
                }
            } else {
                status = STATUS_NOT_FOUND;
            }
        } else {
            status = STATUS_BUFFER_TOO_SMALL;      // never trust ring3 sizes
        }
    }

    Irp->IoStatus.Status    = status;
    Irp->IoStatus.Information = info;              // bytes written to output
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return status;
}
```

User mode — the caller side:

```c
HANDLE h = CreateFileW(L"\\\\.\\RingDevice",
                       GENERIC_READ | GENERIC_WRITE, 0, NULL,
                       OPEN_EXISTING, 0, NULL);
        // → IRP_MJ_CREATE down the device stack (and a FILE_OBJECT is born)

RING_REQUEST req = { .ProcessId = 1234 };
DWORD returned = 0;

DeviceIoControl(h, IOCTL_RING_GET, &req, sizeof(req),
                &req, sizeof(req), &returned, NULL);
        // → IRP_MJ_DEVICE_CONTROL, METHOD_BUFFERED:
        //   kernel copies 'in' → SystemBuffer, runs handler,
        //   copies SystemBuffer → 'out' using Irp->IoStatus.Information

CloseHandle(h);   // → IRP_MJ_CLOSE → FILE_OBJECT dereferenced
```

Every line above is a lesson:

- **`METHOD_BUFFERED`** means the kernel *copies* — the driver never holds a user pointer.
- **`PsLookupProcessByProcessId`** returns a *referenced* `PEPROCESS` — the reference/dereference pair (see [07 — Objects](07-object-manager-sync.md)) is what makes the code race-free.
- **Size checks before writes** — `outLen >= sizeof(...)` is the difference between a driver and a CVE.

> 🔥 **Researcher's lens:** third-party driver IOCTLs are the classic kernel attack surface. Audit triad: (1) *which method?* (`NEITHER` = immediate suspicion), (2) *whose sizes?* (user-supplied lengths checked?), (3) *whose pointers?* (any user pointer used after `ProbeForRead`, i.e. TOCTOU-prone?).

## 8.7 NTFS Architecture

```text
Volume
├── Boot sector → locates $MFT
├── $MFT (Master File Table) — one ~1 KB record per file/dir
│     record #0 $MFT   #1 $MFTMirr   #2 $LogFile    #3 $Volume
│     record #4 $AttrDef  #5 "." (root)  #6 $Bitmap  #7 $Boot
│     record #8 $BadClus  #9 $Secure    #10 $UpCase  #11 $Extend
├── Each record: sequence of ATTRIBUTES
│     · $STANDARD_INFORMATION (timestamps, FILE_ATTRIBUTE_* flags)
│     · $FILE_NAME (parent ref + name + times)
│     · $DATA (content — RESIDENT if small enough to live inside the record!)
│     · $INDEX_ROOT / $INDEX_ALLOCATION (directories = B-tree indexes)
└── Journals: $LogFile (write-ahead metadata journal) · $Extend\$UsnJrnl (change log)
```

Key facts:

- A file's data is a **$DATA attribute**; small content can be **resident** *inside* the MFT record itself (forensics: tiny files may have no clusters).
- Clusters map VCN→LCN via **run lists**; sparse/compressed files use sparse runs.
- **`$LogFile`** is the write-ahead journal (metadata crash consistency); the **USN journal** is the append-only change log that sync engines and EDRs tail.
- Security attributes (SIDs/SDs) are centralized per volume in `$Secure` (`$SDS` stream) and shared by all files — same-SD files don't duplicate descriptors.
- Alternate Data Streams (`file.txt:ads`) are just extra `$DATA` attributes — hiding spots and detection staples.

## 8.8 Other File Systems

| FS | Niche | Notes |
|----|-------|-------|
| **ReFS** | Data resilience (server, Dev Drive) | Integrity streams with checksums; no legacy FAT semantics |
| **exFAT** | Flash/large removable media | Simple FAT-derived layout, big files/volumes |
| **FAT/FAT32** | Legacy/UEFI ESP | Cluster-chain allocation; ESP is FAT32 |
| **CDFS / UDF** | Optical media | CDFS read-only ISO9660; UDF rewritable |

## 8.9 Filter Drivers & Minifilters

Legacy filters hooked file-system volumes directly; the modern model is the **Filter Manager** (`fltMgr.sys`) with **minifilters** attaching at a managed **altitude**:

```mermaid
flowchart TB
    APP["🧑‍💻 app: ReadFile"]:::app
    subgraph FRAME ["Filter Manager frame"]
        MF1["Minifilter A — altitude 320xxx (AV)"]:::m
        MF2["Minifilter B — altitude 385xxx (activity monitor)"]:::m
    end
    FS["🗄️ NTFS (base file system)"]:::fs
    VOL["🧱 Volume device stack"]:::v

    APP --> VOL
    VOL --> FRAME
    FRAME --> FS

    classDef app fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef m   fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef fs  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef v   fill:#21618c,stroke:#aed6f1,color:#ffffff
```

- A minifilter registers **pre-/post- operation callbacks** per IRP class (`FltRegisterFilter` + `FLT_OPERATION_REGISTRATION`); altitude (a number) decides who sees I/O first.
- Pre-callbacks can **deny, rewrite, or pend** I/O; post-callbacks observe/modify results — this is *the* AV/EDR file-introspection mechanism.
- User↔filter communication uses dedicated **communication ports** (`FltCreateCommunicationPort` + `FilterConnectCommunicationPort` from user mode) — where EDRs ship events to their service.
- `FltGetFileNameInformation` + name caching is where minifilter bugs hide (name normalization races).

## 8.10 Reparse Points, Junctions & Symlinks

A **reparse point** is an attribute that makes the file system *redirect* a path through a driver:

| Kind | Tag | Behavior |
|------|-----|----------|
| Volume mount point / junction | `MOUNT_POINT` | Directory alias across volumes (`mklink /J`) |
| Symbolic link | `SYMLINK*` | Arbitrary target, relative or absolute (`mklink`) |
| OneDrive placeholders | cloud tags | Hydrate-on-open via filter |
| Dedup / compression | system tags | Transparent data relocation |

- The I/O manager sees the tag and calls the owning filter's reparse handler — the same mechanism EDRs abuse-check (`mklink` against protected files).
- Reparse data is bounded (16 KB); tags are how `dir /AL` and forensics distinguish junctions from symlinks.

## 8.11 Volumes & Volume Shadow Copy (VSS)

- A **volume** is a storage-device object above the partition manager; file systems mount on top; mount-manager builds the `\??\C:` symlinks (see [07 — Objects](07-object-manager-sync.md)).
- **VSS** creates volume snapshots via a *diff-area* (copy-on-write by the software provider), coordinated with **writers** (SQL, registry, etc.) for application-consistent copies.
- Research relevance: backup tooling reads VSS for consistent copies; destructive malware wipes shadow copies first (`vssadmin delete shadows`) — a high-signal forensic indicator.

---

> 🔗 **Next:** [09 — Registry Internals](09-registry-internals.md) — the hive format, cells, callbacks and forensic artifacts.
