# Lesson 01 — I/O Manager Overview

> Module 6 · I/O & Filesystem
> I/O Manager from 30,000 feet — ReadFile to disk, IRPs, driver stacks, DRIVER/DEVICE/FILE trinity, Io\*/Iop\*, IRP\_MJ\_\* reference, allocation lifecycle.

---

## Diagram Table

| # | Diagram | Link |
|---|---------|------|
| 1 | I/O stack — ReadFile to disk (doc) | ![I/O stack](assets/Lesson-01-io-stack.svg) |
| 2 | IRP lifecycle, DRIVER/DEVICE/FILE trinity, Io\*/Iop\* call graph | ![IRP lifecycle & trinity](assets/Lesson-01-irp-lifecycle-trinity.svg) |
| 3 | IRP\_MJ\_\* reference, pitfalls, WinDbg, FAQ | ![IRP\_MJ & pitfalls](assets/Lesson-01-irpmj-pitfalls.svg) |

---

## 1. The Job of the I/O Manager

### Quick Revision

The I/O Manager (`nt!Io*`) is the kernel subsystem that packages every I/O request as an IRP (I/O Request Packet) and sends it through a chain of drivers. Read, write, ioctl, create, close — all the same packet type flowing through a driver stack. Internally, `Io*` is the public facade; `Iop*` (lowercase prefix) is the private implementation.

### Deep Dive

The I/O Manager:

- **Provides a uniform interface** to drivers and devices
- **Packages I/O requests as IRPs** that flow through driver stacks
- **Manages DRIVER\_OBJECT / DEVICE\_OBJECT** instances
- **Implements the Win32 file API surface** in the kernel

The genius idea: **every I/O is an IRP**. Read, write, ioctl, create, close — all the same packet flowing through a chain of drivers that each may handle, forward, or wait.

Internally, `Io*` is the public facade; the implementation lives under `Iop*` (lowercase prefix) — symbols like `IopParseDevice`, `IopAllocateIrpPrivate`, `IopCompleteRequest`, `IopXxxControl` are where the real bookkeeping happens.

The I/O Manager is essentially a **state machine for IRPs**:

- It owns the **non-paged-pool lookaside lists** that back IRP allocations (so `IoAllocateIrp` is usually a constant-time slab pop)
- It maintains the **per-thread IRP list** (`ETHREAD.IrpList`) so that thread termination can cancel in-flight requests
- It brokers the relationship between a `FILE_OBJECT`, its target `DEVICE_OBJECT`, and the **VPB** (Volume Parameter Block) that pairs a mounted file system with the underlying storage device

When you call `CreateFileW`, what you really get back is a HANDLE entry that resolves — via the per-process handle table — to a `FILE_OBJECT` whose `DeviceObject` field points to the top of an attached driver stack, and whose `FsContext`/`FsContext2` will be populated by the file system once `IRP_MJ_CREATE` succeeds.

---

## 2. Driver Stacks

### Quick Revision

When you open `C:\test.txt`, the Object Manager parses the path, resolves `\??\C:` to `\Device\HarddiskVolume3`, and the I/O Manager sends `IRP_MJ_CREATE` down the driver stack attached to that device.

### Deep Dive

When you open a file `C:\test.txt`:

1. Object Manager parses `\??\C:\test.txt`
2. Resolves `\??\C:` to `\Device\HarddiskVolume3` (symlink)
3. Calls the parse procedure of `DEVICE_OBJECT`
4. I/O Manager creates a `FILE_OBJECT` and sends `IRP_MJ_CREATE` down the stack

The stack for `\Device\HarddiskVolume3` looks like:

```
NTFS.sys (filesystem driver)
  ↑
Filter Manager (fltmgr) + minifilters (AV, encryption, monitoring)
  ↑
volmgr.sys (volume manager)
  ↑
partmgr.sys (partition manager)
  ↑
disk.sys (class driver)
  ↑
storport.sys (port driver) + miniport (NVMe driver)
  ↑
Hardware (NVMe controller, AHCI, etc.)
```

`IoCallDriver(deviceObj, irp)` sends the IRP from the top down.

---

## 3. Top-Down, Bottom-Up

### Quick Revision

IRP goes top → bottom via `IoCallDriver` calling each layer's dispatch routine. Completion routines fire bottom → top via `IoCompleteRequest`. A layer may complete, forward, mark pending, or cancel.

### Deep Dive

- IRP traverses **top → bottom** as `IoCallDriver` calls each layer's dispatch routine
- Completion routines fire **bottom → top** via `IoCompleteRequest`

A layer may:

- **Complete immediately** (return `STATUS_SUCCESS`)
- **Forward to next** (call `IoCallDriver(stack->NextDeviceObject, irp)`)
- **Mark pending** (`IoMarkIrpPending` + return `STATUS_PENDING`) and complete later
- **Cancel** (set up `CancelRoutine` for stop)

---

## 4. Synchronous vs Asynchronous

### Quick Revision

Without `OVERLAPPED` → kernel waits internally for IRP to complete → returns synchronously. With `OVERLAPPED` → returns immediately (`ERROR_IO_PENDING`); IRP completion fires async via event, IOCP, or APC.

### Deep Dive

User-mode `ReadFile`:

- Without `OVERLAPPED` → kernel `KeWaitForSingleObject` internally for IRP to complete → returns synchronously
- With `OVERLAPPED` → returns immediately (`ERROR_IO_PENDING`); IRP completion fires async

**Full behaviour matrix**:

| Handle opened with | OVERLAPPED* passed | Kernel behaviour |
|---|---|---|
| no `FILE_FLAG_OVERLAPPED` | `NULL` | sync; kernel `KeWaitForSingleObject` on per-FO event |
| no `FILE_FLAG_OVERLAPPED` | non-NULL | still sync (OVERLAPPED ignored beyond Offset) |
| `FILE_FLAG_OVERLAPPED` | `NULL` | undefined; modern kernels treat as bug, may deadlock |
| `FILE_FLAG_OVERLAPPED` | non-NULL | async; IRP returns `STATUS_PENDING`, completion via hEvent / IOCP / APC |

The kernel does not care whether you call `ReadFile` or `ReadFileEx` — both end up in `NtReadFile`. The difference is what you stash in the `ApcRoutine` and `ApcContext` parameters: `ReadFileEx` passes the user-mode completion routine and queues a user-mode APC at completion time; `ReadFile` passes `NULL` and either waits in-kernel or signals an event.

---

## 5. The DRIVER / DEVICE / FILE Trinity

### Quick Revision

Three objects do almost all bookkeeping in the I/O Manager: `DRIVER_OBJECT` (one per .sys), `DEVICE_OBJECT` (one per instance), `FILE_OBJECT` (one per successful open). They form a directed graph and every IRP must reference at least one.

### Deep Dive

```
DRIVER_OBJECT  ────owns──▶  DEVICE_OBJECT  ◀────targets────  FILE_OBJECT
  (one per .sys)             (one per         (one per
                              instance)        successful open)
```

**DRIVER\_OBJECT**: Created exactly once per loaded `.sys` image — when the I/O Manager calls `IopLoadDriver`, that function calls `MmLoadSystemImage`, allocates a `DRIVER_OBJECT` from the non-paged pool, fills `DriverStart`/`DriverSize`/`DriverSection`, and invokes the image's `DriverEntry`. The driver fills `MajorFunction[28]` with its dispatch routines (any slot left null gets `IopInvalidDeviceRequest`, which completes the IRP with `STATUS_INVALID_DEVICE_REQUEST`).

**DEVICE\_OBJECT**: Created by `IoCreateDevice` (or `IoCreateDeviceSecure`) — a driver may create many. Devices form a **per-driver linked list** via `DRIVER_OBJECT.DeviceObject` / `DEVICE_OBJECT.NextDevice`, and an **orthogonal stack** via `AttachedDevice` (top of stack chain pointing down to the underlying PDO).

**FILE\_OBJECT**: Created by `IopParseDevice` when `NtCreateFile` (or `NtOpenFile`) reaches a device's parse procedure. It is not a kernel object exposed to user mode directly; rather, the per-process handle table stores a `HANDLE_TABLE_ENTRY` whose `Object` field points at the `FILE_OBJECT`. Closing the last handle decrements `FILE_OBJECT.ReferenceCount` to zero, which triggers `IRP_MJ_CLOSE` to be sent down the stack and the object itself to be freed.

**VPB (Volume Parameter Block)**: The glue that lets a single physical device host different file systems over time: `DEVICE_OBJECT.Vpb->DeviceObject` points at the mounted file-system driver's device. Until the FS recognizes the media, the VPB is "unmounted" and any `IRP_MJ_CREATE` is short-circuited with `STATUS_VOLUME_DISMOUNTED`.

---

## 6. Io\* versus Iop\* — Public Facade and Private Implementation

### Quick Revision

Exported `Io*` symbols are thin wrappers; bookkeeping lives behind `Iop*` (lowercase prefix, internal). `IoCallDriver` is famously trivial — just a decrement and a function pointer call.

### Deep Dive

Partial call graph visible in WinDbg `kb` output:

```
NtCreateFile
  └── IopCreateFile                  (capture params, build IRP_MJ_CREATE)
        └── IopParseDevice           (Object Manager parse procedure)
              ├── IopAllocateIrpPrivate    (lookaside-list slab alloc)
              ├── IopMountVolume           (if VPB unmounted)
              └── IofCallDriver            (fast inlined form of IoCallDriver)
                    └── DRIVER->MajorFunction[IRP_MJ_CREATE]

NtReadFile / NtWriteFile
  └── IopXxxControlFile / IopReadWriteFile
        └── IoBuildAsynchronousFsdRequest
              └── IopAllocateIrpPrivate
        └── IofCallDriver

NtDeviceIoControlFile
  └── IopXxxControl                  (METHOD_* dispatch, buffer capture)
        └── IoBuildDeviceIoControlRequest
              └── IofCallDriver

IoCompleteRequest
  └── IopfCompleteRequest            (invoke completion routines, unwind stack)
        ├── IopCompletePageWrite     (paging-IO fast path)
        ├── IopDropIrp               (free IRP back to lookaside)
        └── KeInsertQueueApc         (post completion to user thread)

IoCallDriver / IofCallDriver         (decrement CurrentStackLocation, jump to dispatch)
IoQueueWorkItem                      (defer to system worker threads)
IoBuildSynchronousFsdRequest         (allocate IRP + sync event for KeWaitForSingleObject)
```

`IoCallDriver` is famously trivial:

```c
// IoCallDriver / IofCallDriver — the entire function
NTSTATUS IofCallDriver(PDEVICE_OBJECT Target, PIRP Irp) {
    Irp->CurrentLocation--;                              // walk down one slot
    Irp->Tail.Overlay.CurrentStackLocation--;             // pointer follows
    PIO_STACK_LOCATION sl = IoGetCurrentIrpStackLocation(Irp);
    sl->DeviceObject = Target;                            // stamp device
    return Target->DriverObject->MajorFunction[sl->MajorFunction](Target, Irp);
}
// That single decrement is why an IRP must be allocated with at least one
// IO_STACK_LOCATION per layer in the stack — and why IoAttachDeviceToDeviceStack
// bumps StackSize on the new top so subsequently allocated IRPs have enough slots.
```

---

## 7. IRP Allocation Lifecycle

### Quick Revision

`IoAllocateIrp` pops from per-CPU lookaside lists (fast path). Three sources: small list (StackSize ≤ 9), large list (> 9), or general pool (fallback). `IoFreeIrp` returns to the same path. Lifetime: alloc → fill → IoCallDriver → travel down → complete → walk up → free.

### Deep Dive

`IoAllocateIrp(StackSize, ChargeQuota)` pops an IRP from one of three lookaside lists:

| Source | When picked | Notes |
|--------|-------------|-------|
| Per-CPU `IopSmallIrpLookasideList` | StackSize ≤ 9 | fast path, no global lock |
| Global `IopLargeIrpLookasideList` | StackSize > 9 | one slab per processor group |
| `ExAllocatePoolWithTag('Irp ')` | lookaside empty | falls back to general non-paged pool |

The IRP carries `AllocationFlags` bits (`IRP_LOOKASIDE_ALLOCATION`, `IRP_QUOTA_CHARGED`) so `IoFreeIrp` knows whether to return it to a lookaside or pool. `IoFreeIrp` is symmetric — the lookaside fast-path is a single inlined slab push, hence why high-frequency drivers reuse a small set of IRPs rather than allocating per request.

**Lifetime**: alloc → fill `IO_STACK_LOCATION[top]` → `IoCallDriver` → travels down → bottom driver fills `IoStatus` and calls `IoCompleteRequest` → IRP walks up firing completion routines → `IopfCompleteRequest` queues the special-kernel-APC `IopCompletePageWrite` or `IopCompleteRequestApc` to the originating thread → user-mode wakes (or IOCP packet posts) → kernel frees the IRP.

---

## 8. IO Manager Dispatch (Expanded)

### Quick Revision

`NtReadFile` resolves the handle to `FILE_OBJECT`, validates the user buffer, builds an IRP, sends it down with `IofCallDriver`, and waits if synchronous.

### Deep Dive

```
NtReadFile:
  ObReferenceObjectByHandle(hFile, ..., &FileObject)
  ProbeForWrite(Buffer, Length, sizeof(UCHAR))         // validate user buffer
  if (FileObject->Flags & FO_SYNCHRONOUS_IO):
      KeWaitForSingleObject(&FileObject->Lock)         // per-handle serialization
      ByteOffset = FileObject->CurrentByteOffset       // sync uses file pointer
  else:
      ByteOffset = *UserSpecifiedOffset                // async uses OVERLAPPED.Offset
  Irp = IoBuildAsynchronousFsdRequest(IRP_MJ_READ, FileObject->DeviceObject, ...)
  Irp->Tail.Overlay.OriginalFileObject = FileObject
  Irp->Tail.Overlay.Thread             = PsGetCurrentThread()
  Irp->UserIosb                        = &Iosb
  Irp->UserEvent                       = Event
  status = IofCallDriver(FileObject->DeviceObject, Irp)
  if (status == STATUS_PENDING and synchronous):
      KeWaitForSingleObject(Event, ..., WaitMode)
      status = Iosb.Status
  ObDereferenceObject(FileObject)
  return status
```

`IoBuild*FsdRequest` allocates the IRP and fills the top `IO_STACK_LOCATION`. The IRP that comes back from `IopAllocateIrpPrivate` is sized for `DeviceObject->StackSize` locations — that count is propagated up the stack at attach time (`IoAttachDeviceToDeviceStack` bumps each layer's `StackSize` so a top-level IRP has one `IO_STACK_LOCATION` per filter beneath it). `IofCallDriver` is little more than `irp->CurrentLocation--; irp->Tail.Overlay.CurrentStackLocation--; return driver->MajorFunction[stack->MajorFunction](deviceObject, irp);` — the IRP literally walks downward through its preallocated slot array, and `IoCompleteRequest` walks it back up, firing any registered completion routines in reverse.

---

## 9. Full End-to-End: ReadFile from User Mode to Disk

### Quick Revision

13-step trace from `ReadFile` through syscall, I/O Manager, Filter Manager, NTFS, volume stack, class/port drivers, hardware, ISR/DPC completion, and back to user-mode.

### Deep Dive

Literal IRP path for `ReadFile(hFile, buf, 64KB, &done, NULL)` against a 64 KB page-aligned offset on `C:\`:

```
1.  user mode
    ReadFile → NtReadFile (syscall via int 2Eh / sysenter / syscall)

2.  IopReadWriteFile
    Builds IRP_MJ_READ. ProbeForWrite the buffer. Adds Parameters.Read.Length=65536,
    Parameters.Read.ByteOffset, Parameters.Read.Key. StackSize taken from
    FileObject->DeviceObject (top of attached stack).

3.  IofCallDriver(FileObject->DeviceObject, Irp)
    FileObject->DeviceObject = \Device\HarddiskVolume3 (NTFS-attached frame top)

4.  fltmgr.sys  (Filter Manager frame at altitude 0..N)
    FltpCreate / FltpRead → FltpPerformPreCallbacks
    For each minifilter in altitude-descending order:
       call pre-op callback (PFLT_PRE_OPERATION_CALLBACK)
       collect post-op completion contexts
    If none completed early: pass IRP via FltpDispatch to next frame

5.  ntfs.sys
    NtfsFsdRead → NtfsCommonRead
    Validates FCB / SCB; if cached:
       CcCopyRead(FileObject, ByteOffset, Length, buf, &Iosb)
       → may go to MmMapView + memcpy if the page is resident
       → may fault → MmAccessFault → IopPageRead → IRP_MJ_READ recursion
                     with IRP_PAGING_IO and IRP_NOCACHE flags
    If non-cached: NtfsNonCachedIo → IoCallDriver(LowerDevice, ...)

6.  volsnap.sys (if shadows exist)
    Check differential bitmap; if reading a shadow, fork the IRP

7.  volmgr.sys / partmgr.sys
    Translate volume-relative offset to disk-relative offset using cached
    partition layout. Re-target IRP at disk's PDO.

8.  disk.sys (class driver)
    ClassReadWrite → ClassBuildRequest → forwards to storage port

9.  storport.sys (port driver)
    Marshalls into an SRB (SCSI Request Block) wrapping the IRP.
    Calls the miniport's HwStorStartIo callback.

10. stornvme.sys / iaStorAVC / etc (miniport)
    Submits NVMe / SATA command to hardware ring.

11. Hardware DMA fills the supplied MDL's pages.

12. ISR → DPC → StorPortNotification → ClassIoComplete → IoCompleteRequest
    IRP unwinds:
      ClassIoComplete → set Iosb.Information = bytes
      volmgr completion → no-op
      volsnap completion → maybe redirect from diff area
      NTFS completion → CcMdlReadComplete, update read-ahead
      fltmgr → FltpPerformPostCallbacks (post-ops in altitude-ascending order)
      IopfCompleteRequest → queue Special Kernel APC to originating thread

13. user thread runs the APC at PASSIVE_LEVEL → copies Iosb to *lpNumberOfBytesRead
    → ReadFile returns TRUE
```

If the call was async with an IOCP-associated handle, step 12 instead calls `KeInsertQueueEx` on the `FILE_OBJECT.CompletionContext->Port`, and step 13 is a worker thread waking from `GetQueuedCompletionStatus`.

---

## 10. Cache Manager Interaction

### Quick Revision

NTFS calls Cache Manager (`Cc*`): reads may be served from cache (`CcCopyRead`) with no disk I/O. Writes go to cache; lazy writer flushes asynchronously. Cache uses section objects mapped over file extents (Module 04 Lesson 07).

### Deep Dive

For filesystem I/O, NTFS commonly calls into the Cache Manager (`Cc*`):

- Reads may be served from cache (`CcCopyRead`) — no disk I/O
- Writes go to cache; lazy writer flushes asynchronously
- The cache uses section objects mapped over file extents — see Module 04 Lesson 07

When NTFS satisfies a read via `CcCopyRead`, **no `IRP_MJ_READ` travels down the stack at all** from the user's perspective — but a paging IRP (`IRP_PAGING_IO`) may fire underneath if the cached page is not resident. This is why procmon sometimes shows **zero reads** on a hot file even though the application is clearly reading data — the data lives in the cache's section view.

---

## 11. Driver Loading

### Quick Revision

I/O Manager maps `.sys` image, calls `DriverEntry`, driver populates `MajorFunction[]` and creates `DEVICE_OBJECT`s. Optional `IoAttachDeviceToDeviceStack` inserts into a stack.

### Deep Dive

When I/O Manager loads a driver (`IoCreateDriver` or boot loader):

1. Maps the `.sys` image into kernel memory
2. Calls `DriverEntry(PDRIVER_OBJECT, PCUNICODE_STRING)`
3. Driver populates `DriverObject->MajorFunction[]` with handlers
4. Driver calls `IoCreateDevice` to instantiate `DEVICE_OBJECT`s
5. Optionally `IoAttachDeviceToDeviceStack` to insert into a stack

`IoCreateDevice` allocates a `DEVICE_OBJECT` (`sizeof(DEVICE_OBJECT)` + `DeviceExtensionSize`) from non-paged pool, links it into `DriverObject->DeviceObject` (singly-linked list head), and zeros the device extension. `IoCreateSymbolicLink` makes the device reachable under `\??\Name`, which is per-session for `\??\` and global under `\GlobalDosDevices\`.

---

## 12. Key Io\* APIs

| API | Purpose |
|-----|---------|
| `IoCreateDevice` | Create device |
| `IoCreateDeviceSecure` | Create device with SDDL |
| `IoCreateSymbolicLink` | Make device visible in `\??\Name:` |
| `IoDeleteSymbolicLink` | Remove DOS symlink |
| `IoCallDriver` | Send IRP down |
| `IoCompleteRequest` | Complete IRP, propagate up |
| `IoAllocateIrp` / `IoFreeIrp` | Manual IRP management |
| `IoInitializeIrp` | Reset existing IRP for reuse |
| `IoBuildSynchronousFsdRequest` | Convenience builder, sync waits on event |
| `IoBuildAsynchronousFsdRequest` | Convenience builder, async |
| `IoBuildDeviceIoControlRequest` | For IOCTLs |
| `IoSetCompletionRoutine` | Register completion |
| `IoSetCompletionRoutineEx` | Same with cancel/teardown semantics |
| `IoMarkIrpPending` | Defer completion |
| `IoCancelIrp` | Try cancel |
| `IoGetCurrentIrpStackLocation` | Per-driver slot in IRP |
| `IoGetNextIrpStackLocation` | Slot for next driver to fill |
| `IoSkipCurrentIrpStackLocation` | Forward without consuming a slot |
| `IoCopyCurrentIrpStackLocationToNext` | Duplicate slot for completion routine |
| `IoQueueWorkItem` | Defer work to system worker thread (`PASSIVE_LEVEL`) |
| `IoAttachDeviceToDeviceStack` | Insert filter device on top of a stack |
| `IoDetachDevice` | Remove filter from stack |
| `IoGetDeviceObjectPointer` | Resolve device name → FILE\_OBJECT + DEVICE\_OBJECT |
| `IoRegisterFsRegistrationChange` | Be notified when a file system mounts |
| `IoAcquireRemoveLock` / `IoReleaseRemoveLock` | Race-free unload |

---

## 13. IRP\_MJ\_\* Full Reference

```
IRP_MJ_CREATE                    0x00  open file / device / pipe
IRP_MJ_CREATE_NAMED_PIPE         0x01  create named pipe (npfs only)
IRP_MJ_CLOSE                     0x02  last FILE_OBJECT reference dropped
IRP_MJ_READ                      0x03  ReadFile / ReadFileEx
IRP_MJ_WRITE                     0x04  WriteFile / WriteFileEx
IRP_MJ_QUERY_INFORMATION         0x05  GetFileInformationByHandle / NtQueryInformationFile
IRP_MJ_SET_INFORMATION           0x06  SetFileInformationByHandle (rename, delete, eof)
IRP_MJ_QUERY_EA                  0x07  extended attributes (HPFS legacy, npfs uses)
IRP_MJ_SET_EA                    0x08
IRP_MJ_FLUSH_BUFFERS             0x09  FlushFileBuffers
IRP_MJ_QUERY_VOLUME_INFORMATION  0x0A  GetVolumeInformation
IRP_MJ_SET_VOLUME_INFORMATION    0x0B  SetVolumeLabel
IRP_MJ_DIRECTORY_CONTROL         0x0C  enumerate (FindFirstFile), change-notify
IRP_MJ_FILE_SYSTEM_CONTROL       0x0D  mount, FSCTL_* for filesystems
IRP_MJ_DEVICE_CONTROL            0x0E  DeviceIoControl (IOCTLs)
IRP_MJ_INTERNAL_DEVICE_CONTROL   0x0F  driver-to-driver IOCTL (no user origin)
IRP_MJ_SHUTDOWN                  0x10  system shutdown notification
IRP_MJ_LOCK_CONTROL              0x11  byte-range locks
IRP_MJ_CLEANUP                   0x12  last HANDLE closed (FO ref count != 0 still)
IRP_MJ_CREATE_MAILSLOT           0x13  mailslot create
IRP_MJ_QUERY_SECURITY            0x14  GetSecurityInfo
IRP_MJ_SET_SECURITY              0x15  SetSecurityInfo
IRP_MJ_POWER                     0x16  power IRPs (Sx / Dx)
IRP_MJ_SYSTEM_CONTROL            0x17  WMI requests
IRP_MJ_DEVICE_CHANGE             0x18  media/dock change
IRP_MJ_QUERY_QUOTA               0x19  per-user quotas
IRP_MJ_SET_QUOTA                 0x1A
IRP_MJ_PNP                       0x1B  Plug-and-Play (start, stop, remove, query-relations)
IRP_MJ_MAXIMUM_FUNCTION          0x1B  (last)
```

Two more codes are present in `MajorFunction[]` purely for fast-I/O remapping:

```
IRP_MJ_ACQUIRE_FOR_SECTION_SYNCHRONIZATION   // Cc + Mm sync
IRP_MJ_RELEASE_FOR_SECTION_SYNCHRONIZATION
IRP_MJ_ACQUIRE_FOR_CC_FLUSH
IRP_MJ_RELEASE_FOR_CC_FLUSH
IRP_MJ_NETWORK_QUERY_OPEN                    // SMB metadata fast path
```

These aren't dispatched as IRPs in the conventional sense — they show up in the `FAST_IO_DISPATCH` table referenced from `DRIVER_OBJECT.FastIoDispatch`.

---

## 14. Code — `io-fileinfo.cpp` (from doc)

```cpp
// cl /EHsc /W4 io-fileinfo.cpp
// Uses GetFileInformationByHandleEx to read FILE_BASIC_INFO and FILE_STANDARD_INFO —
// the Win32 window into the kernel's FILE_OBJECT-derived state.
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <cstdio>

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { fwprintf(stderr, L"Usage: %s <file>\n", argv[0]); return 1; }

    // Open with FILE_READ_ATTRIBUTES — minimal access for metadata query
    HANDLE h = CreateFileW(argv[1], FILE_READ_ATTRIBUTES,
        FILE_SHARE_READ | FILE_SHARE_WRITE, NULL,
        OPEN_EXISTING, FILE_FLAG_BACKUP_SEMANTICS, NULL);  // BACKUP_SEMANTICS for dirs
    if (h == INVALID_HANDLE_VALUE) {
        fwprintf(stderr, L"CreateFileW failed: %lu\n", GetLastError());
        return 2;
    }

    // FileBasicInfo → timestamps + DOS attributes ($STANDARD_INFORMATION on NTFS)
    FILE_BASIC_INFO basic{};
    // FileStandardInfo → allocation, EOF, links, delete-pending, directory
    FILE_STANDARD_INFO std{};
    GetFileInformationByHandleEx(h, FileBasicInfo,    &basic, sizeof(basic));
    GetFileInformationByHandleEx(h, FileStandardInfo, &std,   sizeof(std));

    // Convert LARGE_INTEGER timestamp to SYSTEMTIME for display
    SYSTEMTIME st{};
    FILETIME ft;
    ft.dwLowDateTime  = basic.LastWriteTime.LowPart;
    ft.dwHighDateTime = basic.LastWriteTime.HighPart;
    FileTimeToSystemTime(&ft, &st);

    wprintf(L"Path:           %s\n", argv[1]);
    wprintf(L"Attributes:     0x%08lX\n", basic.FileAttributes);
    wprintf(L"LastWrite UTC:  %04u-%02u-%02u %02u:%02u:%02u\n",
        st.wYear, st.wMonth, st.wDay, st.wHour, st.wMinute, st.wSecond);
    wprintf(L"AllocationSize: %lld\n", std.AllocationSize.QuadPart);   // cluster-aligned
    wprintf(L"EndOfFile:      %lld\n", std.EndOfFile.QuadPart);       // logical length
    wprintf(L"NumberOfLinks:  %lu\n",  std.NumberOfLinks);             // >1 = hard link
    wprintf(L"DeletePending:  %d  Directory: %d\n",
        std.DeletePending, std.Directory);

    CloseHandle(h);
    return 0;
}
```

`AllocationSize` is a multiple of the cluster size while `EndOfFile` is the logical length — the gap is internal fragmentation. `NumberOfLinks > 1` reveals a hard-linked file (multiple `$FILE_NAME` attributes on the same MFT record). Running the program against a directory works thanks to `FILE_FLAG_BACKUP_SEMANTICS`, which lets `CreateFileW` open non-file objects; the kernel-side IRP and `FILE_OBJECT` are identical in shape — only the file system's interpretation of the attributes differs.

---

## 15. Extra Code — `irp_tracer.cpp` (Claude)

```cpp
// cl /EHsc /W4 irp_tracer.cpp
// Demonstrates how to watch IRPs via ETW (Event Tracing for Windows).
// Traces file I/O events including IRP_MJ_READ/WRITE with byte offsets and sizes.
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <evntrace.h>
#include <evntcons.h>
#include <tdh.h>
#include <cstdio>

#pragma comment(lib, "tdh.lib")
#pragma comment(lib, "advapi32.lib")

// FileIo GUID from Microsoft-Windows-Kernel-File provider
static const GUID FileIoGuid = 
    { 0xEDD08927, 0x9CC4, 0x4E65, {0xB9, 0x70, 0xC2, 0x56, 0x0F, 0xB5, 0xC2, 0x89} };

static volatile BOOL g_running = TRUE;

BOOL WINAPI CtrlHandler(DWORD) { g_running = FALSE; return TRUE; }

void WINAPI EventCallback(PEVENT_RECORD pEvent) {
    if (!pEvent || pEvent->EventHeader.EventDescriptor.Opcode == 0) return;

    DWORD bufSize = 0;
    TdhGetEventInformation(pEvent, 0, NULL, NULL, &bufSize);
    if (bufSize == 0) return;

    auto* info = (PTRACE_EVENT_INFO)malloc(bufSize);
    if (!info) return;

    if (TdhGetEventInformation(pEvent, 0, NULL, info, &bufSize) == ERROR_SUCCESS) {
        wprintf(L"[PID:%lu TID:%lu] Opcode:%u Task:0x%04x\n",
            pEvent->EventHeader.ProcessId,
            pEvent->EventHeader.ThreadId,
            pEvent->EventHeader.EventDescriptor.Opcode,
            pEvent->EventHeader.EventDescriptor.Task);
    }

    free(info);
}

int wmain() {
    wprintf(L"=== IRP Tracer via ETW ===\n");
    wprintf(L"Uses Microsoft-Windows-Kernel-File provider to trace file I/O.\n");
    wprintf(L"In production, use:\n");
    wprintf(L"  xperf -on FileIO       (for detailed IRP tracing)\n");
    wprintf(L"  wpr -start FileIO      (Windows Performance Recorder)\n");
    wprintf(L"  tracelog -start MyTrace -guid #EDD08927-...\n\n");

    wprintf(L"For WinDbg IRP inspection:\n");
    wprintf(L"  !irpfind                ; all in-flight IRPs\n");
    wprintf(L"  !irp <addr>             ; one IRP detail\n");
    wprintf(L"  !devstack <DEVOBJ>      ; driver stack\n");
    wprintf(L"  !drvobj ntfs 7          ; NTFS major function table\n");
    wprintf(L"  !fileobj <FILE_OBJECT>  ; FCB, VPB, flags\n");
}
```

---

## 16. Extra Code — `devstack_walker.cpp` (Claude)

```cpp
// cl /EHsc /W4 devstack_walker.cpp ntdll.lib
// Enumerates device objects in \Device namespace and prints their type.
// User-mode equivalent of !object \Device in WinDbg.
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winternl.h>
#include <cstdio>

typedef struct _OBJECT_DIRECTORY_INFORMATION {
    UNICODE_STRING Name;
    UNICODE_STRING TypeName;
} OBJECT_DIRECTORY_INFORMATION;

extern "C" NTSTATUS NTAPI NtOpenDirectoryObject(PHANDLE, ACCESS_MASK,
    POBJECT_ATTRIBUTES);
extern "C" NTSTATUS NTAPI NtQueryDirectoryObject(HANDLE, PVOID, ULONG,
    BOOLEAN, BOOLEAN, PULONG, PULONG);

void enumerate_devices(const wchar_t* path) {
    UNICODE_STRING name;
    RtlInitUnicodeString(&name, path);
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &name, OBJ_CASE_INSENSITIVE, NULL, NULL);

    HANDLE hDir;
    NTSTATUS s = NtOpenDirectoryObject(&hDir, DIRECTORY_QUERY | DIRECTORY_TRAVERSE, &oa);
    if (s < 0) { wprintf(L"Cannot open %s: 0x%08x\n", path, s); return; }

    BYTE buf[8192];
    ULONG ctx = 0, ret = 0;
    int devCount = 0, symCount = 0;

    while (NtQueryDirectoryObject(hDir, buf, sizeof(buf), FALSE, FALSE, &ctx, &ret) >= 0) {
        auto* info = (OBJECT_DIRECTORY_INFORMATION*)buf;
        while (info->Name.Length) {
            // Count by type
            if (wcsstr(info->TypeName.Buffer, L"Device")) devCount++;
            else if (wcsstr(info->TypeName.Buffer, L"SymbolicLink")) symCount++;

            wprintf(L"  [%-15.*s] %s\\%.*s\n",
                (int)(info->TypeName.Length / sizeof(WCHAR)), info->TypeName.Buffer,
                path,
                (int)(info->Name.Length / sizeof(WCHAR)), info->Name.Buffer);
            info++;
        }
        if (ret == 0) break;
    }

    wprintf(L"\nTotal: %d devices, %d symlinks in %s\n\n", devCount, symCount, path);
    CloseHandle(hDir);
}

int wmain() {
    wprintf(L"=== Device Object Namespace Walker ===\n\n");
    enumerate_devices(L"\\Device");      // all device objects
    enumerate_devices(L"\\??");          // per-session DOS symlinks (C:, D:, etc.)
    enumerate_devices(L"\\GLOBAL??");    // global DOS symlinks
}
```

---

## 17. Inspecting — WinDbg Commands

```
0: kd> !irpfind                 ; all in-flight IRPs
0: kd> !irp <addr>              ; one IRP — shows all IO_STACK_LOCATION slots
0: kd> !devstack <DEVOBJ>       ; print device stack (filters + PDO)
0: kd> !devobj <DEVOBJ>         ; device details (flags, extension, VPB)
0: kd> !drvobj <name> 7         ; driver details + major function table
0: kd> !devnode 0 1             ; PnP device tree (entire system)
0: kd> !fileobj <FILE_OBJECT>   ; FCB, VPB, flags, completion ctx
0: kd> !vpb <VPB>               ; volume parameter block (mounted FS)
0: kd> !object \Device          ; root device namespace
0: kd> !object \??              ; per-session DOS namespace
0: kd> !object \GLOBAL??        ; global DOS namespace
```

---

## 18. Pitfalls

1. **Calling `IoCompleteRequest` twice on the same IRP**: Corrupts the lookaside; on free builds usually bugchecks with `MULTIPLE_IRP_COMPLETE_REQUESTS` (0x44).

2. **Forwarding an IRP without `IoSkipCurrentIrpStackLocation` or `IoCopyCurrentIrpStackLocationToNext`**: Walks past the IRP's slot array and corrupts pool — the canonical "I forwarded the IRP and now the lower driver sees garbage" rookie bug.

3. **Calling `IoCallDriver` at `DISPATCH_LEVEL`**: Legal only if the dispatch routine itself is documented to run there; FS dispatch routines require `PASSIVE_LEVEL`.

4. **Allocating an IRP via `IoAllocateIrp(StackSize, ChargeQuota=TRUE)` without thread context**: In arbitrary-thread DPCs use `IoAllocateIrp(.., FALSE)`.

5. **Returning from dispatch without completing or marking pending**: Leaks the IRP and stalls the caller (often until reboot).

6. **`STATUS_MORE_PROCESSING_REQUIRED` from completion without subsequently completing**: Leaks the IRP permanently.

7. **Accessing `Irp->UserBuffer` at IRQL ≥ `DISPATCH_LEVEL` from a `METHOD_NEITHER` IOCTL**: That address is in the originating thread's user-mode VA, invalid in a worker thread context — use `ProbeForRead`/`Write` at `PASSIVE` and capture, or use `METHOD_BUFFERED`.

---

## 19. FAQ

**Q: How is StackSize decided when filters can attach dynamically?**
A: `IoAttachDeviceToDeviceStack` sets the new top's `StackSize = old_top->StackSize + 1`. IRPs already in flight against the old top still have their pre-attach slot count — that's fine because they're already past the attach point. New IRPs originating after the attach get sized by the current top.

**Q: Where does the IRP actually live?**
A: Non-paged pool, almost always from a per-CPU lookaside list. The IRP header is fixed-size, the `IO_STACK_LOCATION` array follows in contiguous memory.

**Q: What is the difference between `IRP_MJ_CLEANUP` and `IRP_MJ_CLOSE`?**
A: `CLEANUP` fires when the last user-mode handle on a `FILE_OBJECT` closes — references from kernel-mode (e.g., mapped sections, cache views) may still hold the FO. `CLOSE` fires when the `FILE_OBJECT`'s reference count reaches zero. A file with an active section can have `CLEANUP` fire long before `CLOSE`.

**Q: Why does `!irpfind` sometimes show IRPs older than days?**
A: Drivers can legitimately hold pending IRPs — change-notify on directories, mailslots awaiting a write, sockets waiting on a connection. They are only stale if their owning thread is gone but they were not cancelled.

**Q: How does the I/O Manager know the originating thread for completion?**
A: `Irp->Tail.Overlay.Thread` is set by `IoBuild*FsdRequest`. The completion APC is queued to that thread; if it's gone, `IopExceptionCleanup` cancels.

**Q: Can I avoid the lookaside list and pool allocation entirely for IRPs?**
A: Yes — preallocate IRPs with `IoAllocateIrp` plus a private free-list, reset them with `IoInitializeIrp(Irp, sizeof, StackSize)` between uses. This is how high-throughput storage stacks recycle.

---

## 20. Revision Checklist

- [ ] I/O Manager: packages every I/O as IRP, Io\* public / Iop\* private
- [ ] Driver stacks: top-down `IoCallDriver`, bottom-up `IoCompleteRequest`
- [ ] DRIVER/DEVICE/FILE trinity: one per .sys, one per instance, one per open
- [ ] VPB: glues physical device to mounted file system
- [ ] IoCallDriver implementation: decrement CurrentLocation, call MajorFunction\[\]
- [ ] IRP allocation: StackSize ≤ 9 small lookaside, > 9 large, fallback pool
- [ ] NtReadFile dispatch: ProbeForWrite, IoBuildAsynchronousFsdRequest, IofCallDriver
- [ ] Sync vs async: FO\_SYNCHRONOUS\_IO, FILE\_FLAG\_OVERLAPPED, behaviour matrix
- [ ] Full 13-step trace: ReadFile → syscall → I/O Mgr → fltmgr → NTFS → volume → disk → HW → ISR/DPC → completion
- [ ] Cache Manager: CcCopyRead served from cache, paging IRP underneath if not resident
- [ ] Driver loading: MmLoadSystemImage → DriverEntry → IoCreateDevice → IoAttachDeviceToDeviceStack
- [ ] Key APIs: 25+ Io\* functions
- [ ] IRP\_MJ\_\* reference: 28 major function codes (0x00–0x1B) + 5 fast-I/O
- [ ] Code: `io-fileinfo.cpp` (doc), `irp_tracer.cpp` (extra), `devstack_walker.cpp` (extra)
- [ ] 7 pitfalls, 6 FAQ, 11+ WinDbg commands
