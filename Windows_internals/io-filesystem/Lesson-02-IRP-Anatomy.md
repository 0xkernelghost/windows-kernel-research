# Lesson 02 — IRP Anatomy

> **Goal:** Dissect `_IRP`, `_IO_STACK_LOCATION`, the buffering modes (Buffered / Direct / Neither), major function codes, and completion routines.

![IRP — I/O Request Packet structure and IO_STACK_LOCATION layout](assets/Lesson-02-irp-flow.svg)

---

## 1. `_IRP` — I/O Request Packet

### Quick Reference

The **IRP** is the single currency of kernel I/O. Every `ReadFile`, `WriteFile`, `DeviceIoControl`, `NtCreateFile`, etc. eventually becomes an IRP dispatched through the device stack. The I/O Manager allocates the IRP from non-paged pool (or a lookaside list), fills the top `IO_STACK_LOCATION`, and calls `IoCallDriver` on the topmost device object.

Key fields at a glance:

| Offset | Field | Purpose |
|--------|-------|---------|
| `+0x00` | `Type / Size` | `IO_TYPE_IRP` (6); size = header + StackCount × sizeof(`IO_STACK_LOCATION`) |
| `+0x04` | `MdlAddress` | MDL for Direct I/O — locked user pages |
| `+0x08` | `Flags` | Bitmask (IRP_BUFFERED_IO, IRP_PAGING_IO, etc.) |
| `+0x10` | `AssociatedIrp.SystemBuffer` | Kernel buffer for Buffered I/O |
| `+0x18` | `ThreadListEntry` | Links into `ETHREAD.IrpList` |
| `+0x28` | `IoStatus` | `IO_STATUS_BLOCK` — {Status, Information} |
| `+0x38` | `RequestorMode` | `UserMode` (1) or `KernelMode` (0) |
| `+0x40` | `PendingReturned / StackCount / CurrentLocation` | Stack navigation state |
| `+0x44` | `Cancel` | `BOOLEAN` — set by `IoCancelIrp` |
| `+0x48` | `CancelRoutine` | `PDRIVER_CANCEL` — called on cancel |
| `+0x50` | `UserBuffer` | Raw user-mode pointer (Neither I/O) |
| `+0x58` | `Tail.Overlay` | Union: DeviceQueueEntry, Thread, FileObject |
| `+0x90` | `Apc / CompletionKey` | Completion APC / IOCP key |

After the header: an array of `_IO_STACK_LOCATION` — one per driver in the stack (`StackCount` slots).

### Deep Dive — Full `_IRP` Layout (Win11 x64)

The exported header gives only the public fields; with PDBs `dt nt!_IRP` reveals the actual layout in non-paged pool:

```
+0x000 Type                : Int2B            (IO_TYPE_IRP = 6)
+0x002 Size                : Uint2B           (header + StackCount * sizeof(IO_STACK_LOCATION))
+0x008 MdlAddress          : Ptr64 _MDL       (Direct I/O)
+0x010 Flags               : Uint4B           (IRP_NOCACHE, IRP_PAGING_IO, IRP_SYNCHRONOUS_API,
                                               IRP_ASSOCIATED_IRP, IRP_BUFFERED_IO, IRP_DEALLOCATE_BUFFER,
                                               IRP_INPUT_OPERATION, IRP_SYNCHRONOUS_PAGING_IO,
                                               IRP_CREATE_OPERATION, IRP_READ_OPERATION,
                                               IRP_WRITE_OPERATION, IRP_CLOSE_OPERATION,
                                               IRP_DEFER_IO_COMPLETION, IRP_OB_QUERY_NAME,
                                               IRP_HOLD_DEVICE_QUEUE)
+0x018 AssociatedIrp.MasterIrp : Ptr64 _IRP    (union — only set for associated IRPs)
+0x018 AssociatedIrp.IrpCount  : Int4B
+0x018 AssociatedIrp.SystemBuffer : Ptr64 Void (Buffered I/O target)
+0x020 ThreadListEntry     : _LIST_ENTRY      (links into ETHREAD.IrpList)
+0x030 IoStatus            : _IO_STATUS_BLOCK ( {NTSTATUS Status; ULONG_PTR Information;} )
+0x040 RequestorMode       : Char             (UserMode = 1, KernelMode = 0)
+0x041 PendingReturned     : UChar
+0x042 StackCount          : Char             (IO_STACK_LOCATION count)
+0x043 CurrentLocation     : Char             (decrements as IoCallDriver chains down)
+0x044 Cancel              : UChar
+0x045 CancelIrql          : UChar            (IRQL at which CancelRoutine was acquired)
+0x046 ApcEnvironment      : Char
+0x047 AllocationFlags     : UChar            (IRP_QUOTA_CHARGED, IRP_ALLOCATED_MUST_SUCCEED,
                                               IRP_ALLOCATED_FIXED_SIZE, IRP_LOOKASIDE_ALLOCATION)
+0x048 UserIosb            : Ptr64 _IO_STATUS_BLOCK  (kernel copies final IoStatus here)
+0x050 UserEvent           : Ptr64 _KEVENT    (signaled on completion)
+0x058 Overlay             : _OVERLAY_UNION   (queue/timer/devicequeue context)
+0x068 CancelRoutine       : Ptr64 (PDRIVER_CANCEL)
+0x070 UserBuffer          : Ptr64 Void       (METHOD_NEITHER raw user pointer)
+0x078 Tail.Overlay.DriverContext[4]     : 4 ptrs scratch
+0x078 Tail.Overlay.Thread               : Ptr64 _ETHREAD  (originator)
+0x080 Tail.Overlay.AuxiliaryBuffer      : Ptr64 Char      (extra capture)
+0x088 Tail.Overlay.ListEntry            : _LIST_ENTRY     (driver-private queue)
+0x098 Tail.Overlay.CurrentStackLocation : Ptr64 _IO_STACK_LOCATION
+0x0A0 Tail.Overlay.OriginalFileObject   : Ptr64 _FILE_OBJECT
+0x0B0 Tail.Apc                          : Ptr64 _KAPC     (completion APC structure)
+0x0B8 Tail.CompletionKey                : Ptr64 Void

After header: IO_STACK_LOCATION[StackCount]  (each 0x48 bytes on x64)
```

The `Tail.Overlay` union is the source of much WinDbg confusion: while an IRP sits in a driver-private queue, the same bytes carry the `ListEntry` field; once dequeued, the driver overwrites those bytes for its own context tracking. `!irp` knows the convention; raw `dt` doesn't.

---

## 2. IRP Flags Reference

| Flag | Meaning |
|------|---------|
| `IRP_NOCACHE` | Bypass Cache Manager (paging I/O, direct I/O on file) |
| `IRP_PAGING_IO` | IRP services a page fault (`MmAccessFault`) |
| `IRP_MOUNT_COMPLETION` | Mount IRP; volume not yet mounted |
| `IRP_SYNCHRONOUS_API` | Caller is a sync syscall, completion may `KeSetEvent` |
| `IRP_ASSOCIATED_IRP` | Child IRP of a master IRP |
| `IRP_BUFFERED_IO` | I/O Manager allocated `SystemBuffer` |
| `IRP_DEALLOCATE_BUFFER` | I/O Manager owns and must free `SystemBuffer` |
| `IRP_INPUT_OPERATION` | IOCTL is reading output back to user buffer |
| `IRP_SYNCHRONOUS_PAGING_IO` | Paging I/O whose caller is waiting |
| `IRP_CREATE_OPERATION` | This is a CREATE — used by FS for special handling |
| `IRP_READ_OPERATION` | Hint, used by some filters |
| `IRP_WRITE_OPERATION` | Hint, used by some filters |
| `IRP_DEFER_IO_COMPLETION` | Completion APC deferred until safe IRQL |
| `IRP_HOLD_DEVICE_QUEUE` | `StartIo` queue paused |
| `IRP_RETRY_IO_COMPLETION` | Retried after temporary failure |

---

## 3. `_IO_STACK_LOCATION`

### Quick Reference

Each driver in the stack gets its own slot. The `Parameters` field is a tagged union whose layout depends on `MajorFunction`.

| Offset | Field | Purpose |
|--------|-------|---------|
| `+0x00` | `MajorFunction` | `UCHAR` — IRP_MJ_* code |
| `+0x01` | `MinorFunction` | Sub-operation code |
| `+0x02` | `Flags` | Per-operation flags |
| `+0x03` | `Control` | `SL_PENDING_RETURNED` (0x01), `SL_INVOKE_ON_CANCEL` (0x20), `SL_INVOKE_ON_SUCCESS` (0x40), `SL_INVOKE_ON_ERROR` (0x80) |
| `+0x08` | `Parameters` | Union — Read/Write/DeviceIoControl/Create/PnP/Power/... |
| `+0x28` | `DeviceObject` | `PDEVICE_OBJECT` — target device |
| `+0x30` | `FileObject` | `PFILE_OBJECT` — file context |
| `+0x38` | `CompletionRoutine` | `PIO_COMPLETION_ROUTINE` — called on unwind |
| `+0x40` | `Context` | `PVOID` — passed to completion routine |

Each `IO_STACK_LOCATION` is **0x48 bytes** on x64.

### Deep Dive — Parameters Union (Per-Major Variants)

```c
union {
    // IRP_MJ_CREATE
    struct {
        PIO_SECURITY_CONTEXT SecurityContext;
        ULONG Options;                         // CreateOptions | CreateDisposition << 24
        USHORT FileAttributes;
        USHORT ShareAccess;
        ULONG EaLength;
    } Create;

    // IRP_MJ_CREATE_NAMED_PIPE
    struct {
        PIO_SECURITY_CONTEXT SecurityContext;
        ULONG Options;
        USHORT Reserved;
        USHORT ShareAccess;
        PNAMED_PIPE_CREATE_PARAMETERS Parameters;
    } CreatePipe;

    // IRP_MJ_READ
    struct {
        ULONG Length;                          // bytes requested
        ULONG Key;                            // file lock key
        LARGE_INTEGER ByteOffset;             // file position
    } Read;

    // IRP_MJ_WRITE
    struct {
        ULONG Length;
        ULONG Key;
        LARGE_INTEGER ByteOffset;
    } Write;

    // IRP_MJ_QUERY_INFORMATION
    struct {
        ULONG Length;                          // output buffer size
        FILE_INFORMATION_CLASS FileInformationClass;
    } QueryFile;

    // IRP_MJ_SET_INFORMATION
    struct {
        ULONG Length;
        FILE_INFORMATION_CLASS FileInformationClass;
        PFILE_OBJECT FileObject;               // target for rename/link
        union {
            struct { BOOLEAN ReplaceIfExists; BOOLEAN AdvanceOnly; };
            ULONG ClusterCount;
            HANDLE DeleteHandle;
        };
    } SetFile;

    // IRP_MJ_QUERY_EA / SET_EA
    struct {
        ULONG Length;
        PVOID EaList;
        ULONG EaListLength;
        ULONG EaIndex;
    } QueryEa;

    // IRP_MJ_QUERY_VOLUME_INFORMATION / SET_VOLUME_INFORMATION
    struct {
        ULONG Length;
        FS_INFORMATION_CLASS FsInformationClass;
    } QueryVolume;

    // IRP_MJ_DIRECTORY_CONTROL — IRP_MN_QUERY_DIRECTORY
    struct {
        ULONG Length;
        PUNICODE_STRING FileName;              // wildcard filter
        FILE_INFORMATION_CLASS FileInformationClass;
        ULONG FileIndex;
    } QueryDirectory;

    // IRP_MJ_DIRECTORY_CONTROL — IRP_MN_NOTIFY_CHANGE_DIRECTORY
    struct {
        ULONG Length;
        ULONG CompletionFilter;                // FILE_NOTIFY_CHANGE_*
    } NotifyDirectory;

    // IRP_MJ_FILE_SYSTEM_CONTROL
    struct {
        ULONG OutputBufferLength;
        ULONG InputBufferLength;
        ULONG FsControlCode;                   // FSCTL_*
        PVOID Type3InputBuffer;
    } FileSystemControl;

    // IRP_MJ_DEVICE_CONTROL
    struct {
        ULONG OutputBufferLength;
        ULONG InputBufferLength;
        ULONG IoControlCode;                   // IOCTL via CTL_CODE
        PVOID Type3InputBuffer;                // METHOD_NEITHER input
    } DeviceIoControl;

    // IRP_MJ_LOCK_CONTROL
    struct {
        PLARGE_INTEGER Length;
        ULONG Key;
        LARGE_INTEGER ByteOffset;
    } LockControl;

    // IRP_MJ_QUERY_SECURITY
    struct {
        SECURITY_INFORMATION SecurityInformation;
        ULONG Length;
    } QuerySecurity;

    // IRP_MJ_SET_SECURITY
    struct {
        SECURITY_INFORMATION SecurityInformation;
        PSECURITY_DESCRIPTOR SecurityDescriptor;
    } SetSecurity;

    // IRP_MJ_QUERY_QUOTA / SET_QUOTA
    struct {
        ULONG Length;
        PSID StartSid;
        PFILE_GET_QUOTA_INFORMATION SidList;
        ULONG SidListLength;
    } QueryQuota;

    // IRP_MJ_POWER
    struct {
        ULONG SystemContext;
        POWER_STATE_TYPE Type;
        POWER_STATE State;
        POWER_ACTION ShutdownType;
    } Power;

    // IRP_MJ_SYSTEM_CONTROL (WMI)
    struct {
        ULONG ProviderId;
        PVOID DataPath;
        ULONG BufferSize;
        PVOID Buffer;
    } WMI;

    // IRP_MJ_PNP — IRP_MN_QUERY_DEVICE_RELATIONS
    struct {
        DEVICE_RELATION_TYPE Type;
    } QueryDeviceRelations;

    // IRP_MJ_PNP — IRP_MN_QUERY_INTERFACE
    struct {
        const GUID* InterfaceType;
        USHORT Size;
        USHORT Version;
        PINTERFACE Interface;
        PVOID InterfaceSpecificData;
    } QueryInterface;

    // IRP_MJ_PNP — IRP_MN_START_DEVICE
    struct {
        PCM_RESOURCE_LIST AllocatedResources;
        PCM_RESOURCE_LIST AllocatedResourcesTranslated;
    } StartDevice;

    // IRP_MJ_PNP — IRP_MN_DEVICE_USAGE_NOTIFICATION
    struct {
        ULONG_PTR ProviderId;
        PVOID DataPath;
        ULONG BufferSize;
        PVOID Buffer;
    } UsageNotification;

    // IRP_MJ_CLEANUP / CLOSE / FLUSH_BUFFERS / SHUTDOWN — Parameters unused

    PVOID Others;  // generic fallback (4 ULONG_PTR scratch)
} Parameters;
```

---

## 4. MinorFunction Subdivisions

The `MinorFunction` byte further subdivides several major codes:

### IRP_MJ_DIRECTORY_CONTROL

| Minor | Value | Purpose |
|-------|-------|---------|
| `IRP_MN_QUERY_DIRECTORY` | 0x01 | Directory enumeration |
| `IRP_MN_NOTIFY_CHANGE_DIRECTORY` | 0x02 | Change notification |
| `IRP_MN_NOTIFY_CHANGE_DIRECTORY_EX` | 0x03 | Extended change notification |

### IRP_MJ_FILE_SYSTEM_CONTROL

| Minor | Value | Purpose |
|-------|-------|---------|
| `IRP_MN_USER_FS_REQUEST` | 0x00 | FSCTLs from user mode |
| `IRP_MN_MOUNT_VOLUME` | 0x01 | I/O Manager → FS |
| `IRP_MN_VERIFY_VOLUME` | 0x02 | Media changed |
| `IRP_MN_LOAD_FILE_SYSTEM` | 0x03 | `IoRegisterFileSystem` |
| `IRP_MN_KERNEL_CALL` | 0x04 | Driver-to-driver FSCTL |

### IRP_MJ_LOCK_CONTROL

| Minor | Value | Purpose |
|-------|-------|---------|
| `IRP_MN_LOCK` | 0x01 | Lock byte range |
| `IRP_MN_UNLOCK_SINGLE` | 0x02 | Unlock one range |
| `IRP_MN_UNLOCK_ALL` | 0x03 | Unlock all for file |
| `IRP_MN_UNLOCK_ALL_BY_KEY` | 0x04 | Unlock all matching key |

### IRP_MJ_PNP

| Minor | Value | Purpose |
|-------|-------|---------|
| `IRP_MN_START_DEVICE` | 0x00 | Assign resources, start |
| `IRP_MN_QUERY_REMOVE_DEVICE` | 0x01 | Can we remove? |
| `IRP_MN_REMOVE_DEVICE` | 0x02 | Device removal |
| `IRP_MN_CANCEL_REMOVE_DEVICE` | 0x03 | Abort removal |
| `IRP_MN_STOP_DEVICE` | 0x04 | Stop device |
| `IRP_MN_QUERY_STOP_DEVICE` | 0x05 | Can we stop? |
| `IRP_MN_CANCEL_STOP_DEVICE` | 0x06 | Abort stop |
| `IRP_MN_QUERY_DEVICE_RELATIONS` | 0x07 | Bus/ejection/removal relations |
| `IRP_MN_QUERY_INTERFACE` | 0x08 | Direct-call interface |
| `IRP_MN_QUERY_CAPABILITIES` | 0x09 | Device capabilities |
| `IRP_MN_QUERY_RESOURCES` | 0x0A | Boot config resources |
| `IRP_MN_QUERY_RESOURCE_REQUIREMENTS` | 0x0B | Resource requirements |
| `IRP_MN_QUERY_DEVICE_TEXT` | 0x0C | Description/location text |
| `IRP_MN_FILTER_RESOURCE_REQUIREMENTS` | 0x0D | Filter resource list |
| `IRP_MN_READ_CONFIG` | 0x0F | Read config space |
| `IRP_MN_WRITE_CONFIG` | 0x10 | Write config space |
| `IRP_MN_EJECT` | 0x11 | Eject device |
| `IRP_MN_SET_LOCK` | 0x12 | Lock/unlock device |
| `IRP_MN_QUERY_ID` | 0x13 | Device/instance/hardware IDs |
| `IRP_MN_QUERY_PNP_DEVICE_STATE` | 0x14 | PnP state flags |
| `IRP_MN_QUERY_BUS_INFORMATION` | 0x15 | Bus type GUID |
| `IRP_MN_DEVICE_USAGE_NOTIFICATION` | 0x16 | Paging/hibernation/dump |
| `IRP_MN_SURPRISE_REMOVAL` | 0x17 | Device yanked without warning |

### IRP_MJ_POWER

| Minor | Value | Purpose |
|-------|-------|---------|
| `IRP_MN_WAIT_WAKE` | 0x00 | Arm wake signal |
| `IRP_MN_POWER_SEQUENCE` | 0x01 | Power sequence values |
| `IRP_MN_SET_POWER` | 0x02 | Transition power state |
| `IRP_MN_QUERY_POWER` | 0x03 | Can we transition? |

### IRP_MJ_SYSTEM_CONTROL (WMI)

| Minor | Value | Purpose |
|-------|-------|---------|
| `IRP_MN_QUERY_ALL_DATA` | 0x00 | All instances of a GUID |
| `IRP_MN_QUERY_SINGLE_INSTANCE` | 0x01 | One instance |
| `IRP_MN_CHANGE_SINGLE_INSTANCE` | 0x02 | Write one instance |
| `IRP_MN_CHANGE_SINGLE_ITEM` | 0x03 | Write one item |
| `IRP_MN_ENABLE_EVENTS` | 0x04 | Enable event GUID |
| `IRP_MN_DISABLE_EVENTS` | 0x05 | Disable event GUID |
| `IRP_MN_ENABLE_COLLECTION` | 0x06 | Enable data collection |
| `IRP_MN_DISABLE_COLLECTION` | 0x07 | Disable data collection |
| `IRP_MN_REGINFO` | 0x08 | Registration info |
| `IRP_MN_EXECUTE_METHOD` | 0x09 | Execute WMI method |
| `IRP_MN_REGINFO_EX` | 0x0B | Extended registration info |

---

## 5. Stack Location Helpers

Four macros navigate the IO_STACK_LOCATION array:

```c
// Get the current driver's own stack location
IoGetCurrentIrpStackLocation(Irp)

// Get the next (lower) driver's stack location — fill before forwarding
IoGetNextIrpStackLocation(Irp)

// Skip: pass IRP down without modifying — NO completion routine possible
IoSkipCurrentIrpStackLocation(Irp)

// Copy: duplicate current slot into next — REQUIRED before setting completion routine
IoCopyCurrentIrpStackLocationToNext(Irp)
```

### Semantics (Critical)

**`IoSkipCurrentIrpStackLocation`** increments `CurrentLocation` by one so that when `IoCallDriver` then decrements it, the lower driver sees the **same slot** the current driver received. The IRP is forwarded without a slot of its own — **no completion routine can fire** because there is no per-driver scratch to write it into.

**`IoCopyCurrentIrpStackLocationToNext`** does a `memcpy` of the slot into the location below and leaves `CurrentLocation` alone. The lower driver gets a clone, the current driver keeps its slot, and `IoSetCompletionRoutine` writes into that retained slot.

### The Classic Minifilter Rookie Bug

- **Copy-and-set-completion when you meant to skip:** Leaves you holding a duplicate `Parameters.DeviceIoControl.IoControlCode` and risking double-free if you complete the IRP.
- **Skip-and-set-completion:** Silently fails to register the callback because there is no slot to write it into.

The `Control` byte's `SL_INVOKE_ON_SUCCESS` / `_ERROR` / `_CANCEL` bits — set by `IoSetCompletionRoutine` — are what `IoCompleteRequest` reads during its unwind to decide which routines to call.

---

## 6. Major Function Codes (`IRP_MJ_*`)

```
IRP_MJ_CREATE                    (0x00) — open file/handle
IRP_MJ_CREATE_NAMED_PIPE         (0x01)
IRP_MJ_CLOSE                     (0x02) — last close
IRP_MJ_READ                      (0x03)
IRP_MJ_WRITE                     (0x04)
IRP_MJ_QUERY_INFORMATION         (0x05)
IRP_MJ_SET_INFORMATION           (0x06)
IRP_MJ_QUERY_EA                  (0x07)
IRP_MJ_SET_EA                    (0x08)
IRP_MJ_FLUSH_BUFFERS             (0x09)
IRP_MJ_QUERY_VOLUME_INFORMATION  (0x0A)
IRP_MJ_SET_VOLUME_INFORMATION    (0x0B)
IRP_MJ_DIRECTORY_CONTROL         (0x0C)
IRP_MJ_FILE_SYSTEM_CONTROL       (0x0D)
IRP_MJ_DEVICE_CONTROL            (0x0E) — IOCTL
IRP_MJ_INTERNAL_DEVICE_CONTROL   (0x0F)
IRP_MJ_SHUTDOWN                  (0x10)
IRP_MJ_LOCK_CONTROL              (0x11)
IRP_MJ_CLEANUP                   (0x12) — last handle close
IRP_MJ_CREATE_MAILSLOT           (0x13)
IRP_MJ_QUERY_SECURITY            (0x14)
IRP_MJ_SET_SECURITY              (0x15)
IRP_MJ_POWER                     (0x16)
IRP_MJ_SYSTEM_CONTROL            (0x17)
IRP_MJ_DEVICE_CHANGE             (0x18)
IRP_MJ_QUERY_QUOTA               (0x19)
IRP_MJ_SET_QUOTA                 (0x1A)
IRP_MJ_PNP                       (0x1B)
```

---

## 7. Buffering Modes

![IRP Buffering Modes and IOCTL METHOD_*](assets/Lesson-02-buffering-modes.svg)

Set in `DEVICE_OBJECT.Flags`:

### DO_BUFFERED_IO

I/O Manager allocates `Irp->AssociatedIrp.SystemBuffer` from non-paged pool, copies user buffer in. On completion, copies back to user buffer. **Safe** — kernel never touches user VA directly.

### DO_DIRECT_IO

I/O Manager locks user pages into physical memory and builds an **MDL** (`Irp->MdlAddress`). Driver maps MDL into system VA via `MmGetSystemAddressForMdlSafe`. **Fast** for large transfers — zero-copy.

### Neither (DO_NEITHER)

Driver gets `Irp->UserBuffer` — a raw user-mode pointer. Driver **must** validate with `ProbeForRead`/`ProbeForWrite`. **Dangerous** — only valid at `PASSIVE_LEVEL` in the originating thread's context.

### IOCTL `METHOD_*` Override

For `IRP_MJ_DEVICE_CONTROL`, the IOCTL's `METHOD_*` code (low 2 bits of the control code) **overrides** the device's default flags for that one request:

| Method | Value | Input Buffer | Output Buffer |
|--------|-------|-------------|---------------|
| `METHOD_BUFFERED` | 0 | `SystemBuffer` (NPP copy, size = max(in, out)) | `SystemBuffer` (copied back on completion) |
| `METHOD_IN_DIRECT` | 1 | `SystemBuffer` (buffered) | MDL (locked user pages — driver writes) |
| `METHOD_OUT_DIRECT` | 2 | `SystemBuffer` (buffered) | MDL (locked user pages — driver reads) |
| `METHOD_NEITHER` | 3 | `Type3InputBuffer` (raw user ptr) | `UserBuffer` (raw user ptr) |

`METHOD_BUFFERED` makes `IopXxxControl` allocate a single NPP buffer of `max(InputBufferLength, OutputBufferLength)`, copy input in, point `SystemBuffer` at it, and copy output back on completion via `IopCompleteRequest`'s `Irp->Flags & IRP_INPUT_OPERATION` logic.

`METHOD_IN_DIRECT` / `METHOD_OUT_DIRECT` build an MDL for the output buffer (the direction names refer to which side is "direct" from the driver's perspective) while still buffering the input.

`METHOD_NEITHER` hands the driver raw `Type3InputBuffer` and `UserBuffer` pointers from the issuing thread's address space — usable **only** at `PASSIVE_LEVEL` in that thread's context (because IRPs marked pending and later completed from a different thread will dereference a foreign address space and bug-check).

---

## 8. IOCTL — Device I/O Control

A driver-defined operation. Encoded by `CTL_CODE`:

```c
// CTL_CODE macro — encodes device type, function, method, and access
#define IOCTL_FOO  CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)

// Bit layout:
// Bits 0-1:   Method (METHOD_BUFFERED/IN_DIRECT/OUT_DIRECT/NEITHER)
// Bits 2-13:  Function code (0x000-0x7FF reserved by Microsoft, 0x800+ for vendors)
// Bits 14-15: Required access (FILE_ANY_ACCESS, FILE_READ_ACCESS, FILE_WRITE_ACCESS)
// Bits 16-31: Device type (FILE_DEVICE_UNKNOWN, FILE_DEVICE_DISK, etc.)
```

User-mode caller:

```c
// User-mode IOCTL call
DWORD ret;
DeviceIoControl(
    hDev,        // handle from CreateFile("\\\\.\\DeviceName")
    IOCTL_FOO,   // control code
    inBuf,       // input buffer
    inSize,      // input size
    outBuf,      // output buffer
    outSize,     // output size
    &ret,        // bytes returned
    NULL         // OVERLAPPED (NULL = synchronous)
);
```

Driver dispatches `IRP_MJ_DEVICE_CONTROL`; `IoGetCurrentIrpStackLocation()->Parameters.DeviceIoControl.IoControlCode` = `IOCTL_FOO`.

---

## 9. `IO_STATUS_BLOCK`

```c
typedef struct _IO_STATUS_BLOCK {
    union {
        NTSTATUS Status;            // set by lowest driver that handles the IRP
        PVOID    Pointer;           // alternate union member (rarely used)
    };
    ULONG_PTR Information;          // bytes transferred / FILE_ACTION_* / etc.
} IO_STATUS_BLOCK;
```

The `Information` field's meaning is per-operation:

| Operation | Information |
|-----------|-------------|
| `READ` / `WRITE` | Bytes actually transferred |
| `CREATE` | `FILE_CREATED` / `FILE_OPENED` / `FILE_OVERWRITTEN` / `FILE_SUPERSEDED` / `FILE_EXISTS` / `FILE_DOES_NOT_EXIST` |
| `DEVICE_IO_CONTROL` | Bytes written to output buffer |
| `QUERY_INFORMATION` | Bytes written to info buffer |
| `DIRECTORY_CONTROL` | Bytes filled with directory entries |
| `LOCK_CONTROL` | Zero |
| `FLUSH_BUFFERS` | Zero |

For asynchronous IRPs, the status block is overlapped into the user-mode `OVERLAPPED.Internal` (Status) / `OVERLAPPED.InternalHigh` (Information) fields once `IopCompleteRequest` runs.

`Information` is `ULONG_PTR` — 64-bit on x64. User-mode `lpNumberOfBytesRead` is `LPDWORD` (32-bit), so the I/O Manager truncates if the value doesn't fit (paging code asserts this never happens).

---

## 10. Completion Routines

![IRP Lifecycle — dispatch down, completion unwind up](assets/Lesson-02-irp-lifecycle.svg)

### Setting a Completion Routine

`IoSetCompletionRoutine` writes the routine pointer and the three invocation bits into the **current** driver's stack location (which is why you must use `IoCopyCurrentIrpStackLocationToNext` first — the routine ends up in the next-down location after `IoCallDriver` decrements).

```c
// Pattern: copy slot → set completion → forward
IoCopyCurrentIrpStackLocationToNext(Irp);           // memcpy to next slot
IoSetCompletionRoutine(Irp,
    MyCompletion,    // completion routine pointer
    ctx,             // context passed to routine
    TRUE,            // invoke on success  (SL_INVOKE_ON_SUCCESS  = 0x40)
    TRUE,            // invoke on error    (SL_INVOKE_ON_ERROR    = 0x80)
    TRUE);           // invoke on cancel   (SL_INVOKE_ON_CANCEL   = 0x20)
IoCallDriver(LowerDevice, Irp);                     // send IRP down
```

### Completion Routine Implementation

```c
NTSTATUS MyCompletion(
    PDEVICE_OBJECT DeviceObject,    // our device object
    PIRP Irp,                       // the completing IRP
    PVOID Context)                  // our context pointer
{
    UNREFERENCED_PARAMETER(DeviceObject);

    // CRITICAL: if the lower driver returned pending and sync wait
    // was elsewhere, we must propagate that bit up the stack
    if (Irp->PendingReturned) {
        IoMarkIrpPending(Irp);
    }

    // Process the result
    if (NT_SUCCESS(Irp->IoStatus.Status)) {
        ULONG_PTR bytes = Irp->IoStatus.Information;
        // log, transform buffer, decrypt, etc.
    }

    // Two possible returns:
    // STATUS_SUCCESS              → I/O Manager continues unwinding up the stack
    // STATUS_MORE_PROCESSING_REQUIRED → I/O Manager STOPS unwinding;
    //     driver is responsible for completing or resending the IRP later
    return STATUS_SUCCESS;
}
```

### Control Bits

The `OnSuccess`/`Error`/`Cancel` bits are:
- `SL_INVOKE_ON_SUCCESS` (0x40)
- `SL_INVOKE_ON_ERROR` (0x80)
- `SL_INVOKE_ON_CANCEL` (0x20)

These are stored in `IO_STACK_LOCATION.Control`. `IoCompleteRequest` reads them and skips routines whose bit doesn't match the IRP's terminal status.

`SL_PENDING_RETURNED` (0x01) is set by `IoMarkIrpPending` and is what `Irp->PendingReturned` reflects in a completion routine.

---

## 11. Pending IRPs

When a driver cannot complete an IRP immediately:

```c
// In the dispatch routine — mark pending and queue
IoMarkIrpPending(Irp);                  // sets SL_PENDING_RETURNED in current slot
// store IRP in driver-private queue (cancel-safe recommended)
InsertTailList(&DevExt->IrpQueue, &Irp->Tail.Overlay.ListEntry);
return STATUS_PENDING;                  // I/O Manager does NOT complete the IRP

// Later, when hardware/DPC/work-item finishes:
Irp->IoStatus.Status = STATUS_SUCCESS;
Irp->IoStatus.Information = bytesTransferred;  // bytes actually moved
IoCompleteRequest(Irp, IO_NO_INCREMENT);       // or IO_DISK_INCREMENT for boost
```

The priority boost parameter of `IoCompleteRequest`:
- `IO_NO_INCREMENT` (0) — fast paths, no boost needed
- `IO_DISK_INCREMENT` (1) — disk I/O, small boost to waiter
- `IO_NETWORK_INCREMENT` (2) — network I/O

---

## 12. Cancel Routines

```c
// Cancel routine — called with cancel spin lock held
VOID MyCancel(
    PDEVICE_OBJECT DeviceObject,    // device object
    PIRP Irp)                       // the IRP being cancelled
{
    // MUST release the cancel spin lock first
    IoReleaseCancelSpinLock(Irp->CancelIrql);

    // Remove IRP from queue, set cancelled status
    Irp->IoStatus.Status = STATUS_CANCELLED;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
}

// Register the cancel routine on an IRP:
IoSetCancelRoutine(Irp, MyCancel);
```

When `IoCancelIrp` is called, it sets `Cancel = TRUE` and invokes the `CancelRoutine` (if set via `IoSetCancelRoutine`). Cancel races are complex — use **cancel-safe IRP queues** (`IoCsqInsertIrp`, `IoCsqRemoveIrp`, etc.) for production code.

---

## 13. WinDbg Inspection

```
0: kd> !irp <addr>                           ; pretty-print IRP + all stack locations
0: kd> !irpfind                              ; find all pending IRPs system-wide
0: kd> !irpfind 0 0 thread <ETHREAD>         ; IRPs belonging to a specific thread
0: kd> !irpfind 0 0 device <DEVOBJ>          ; IRPs queued at a device object
0: kd> !irpfind 0 0 fileobject <FO>          ; IRPs for a file object
0: kd> dt nt!_IRP <addr>                     ; raw structure dump
0: kd> dt nt!_IO_STACK_LOCATION <addr+0xb8>  ; stack location (adjust offset per StackCount)
0: kd> dx -r1 ((nt!_IRP*)0xffff...)->Tail.Overlay
0: kd> !poolused 4 Irp                       ; IRP lookaside pool usage
```

---

## 14. Pitfalls

1. **Forgetting `IoCompleteRequest`** — IRP leaks → resource leak in caller, thread hangs forever waiting for completion.

2. **Wrong buffering mode** — Copy/lock mismatch → memory corruption. If device says `DO_BUFFERED_IO` but you access `MdlAddress`, you'll read NULL or stale data.

3. **Race in cancel** — Complex; use cancel-safe IRP queues (`IoCsqInsertIrp` etc.) instead of manual cancel-spinlock management.

4. **Recursive `IoCompleteRequest`** — Calling `IoCompleteRequest` from inside a completion routine is a recursive-completion bug. Use `STATUS_MORE_PROCESSING_REQUIRED` and complete later.

5. **Overflowing `Information`** — Setting `Irp->IoStatus.Information` to a count larger than the user buffer length corrupts memory on Buffered I/O (I/O Manager `memcpy`s Information bytes back into the user buffer).

6. **Touching `UserBuffer` in wrong context** — `Irp->UserBuffer` in any code that may run outside the originating thread's context will bug-check. Store the captured value in your driver context.

7. **`IoMarkIrpPending` after `IoCallDriver`** — That bit lives in the current driver's slot, which the call already advanced past. Must be done **before** returning `STATUS_PENDING`.

8. **Stale `IoStatus.Status`** — Forgetting to set `Irp->IoStatus.Status` before `IoCompleteRequest` leaves the field at whatever the previous driver wrote — garbage to the next layer.

9. **Pageable code at `DISPATCH_LEVEL`** — Completing an IRP at `DISPATCH_LEVEL` from a non-paging-I/O path is fine, but you **must not** touch any pageable structure in the completion routine.

---

## 15. FAQ

**Q: Why `IoSkipCurrentIrpStackLocation` instead of just leaving the slot alone?**
A: Because `IoCallDriver` unconditionally decrements `CurrentLocation`. If you don't increment first, the lower driver gets your slot (which has your MajorFunction and Parameters) and reads garbage past the array end.

**Q: What's the maximum StackSize an IRP can have?**
A: `MAXIMUM_VOLUME_STACK_SIZE` is 8, the absolute IRP cap is `MAX_DEVICE_OBJECT_DEPTH` = 255 (`Irp.CurrentLocation` is a signed char). Real stacks rarely exceed 10 even with many minifilters.

**Q: Is `Irp->IoStatus.Information` 32-bit or 64-bit?**
A: `ULONG_PTR` — 64-bit on x64. User-mode `lpNumberOfBytesRead` is `LPDWORD`, so the I/O Manager truncates if the value doesn't fit (paging code asserts this never happens).

**Q: Can a driver allocate an IRP for a stack it isn't part of?**
A: Yes — `IoAllocateIrp(targetStack->StackSize, FALSE)` followed by `IoCallDriver(targetStack, irp)`. This is how a kernel-mode component (like the Cache Manager) sends paging I/O without being in the stack.

**Q: How do I associate an IRP with a thread for cancel-on-thread-exit?**
A: `Irp->Tail.Overlay.Thread = PsGetCurrentThread();` plus `IoQueueThreadIrp(Irp)`. `IoBuild*FsdRequest` does this automatically.

**Q: What's the difference between `IoCompleteRequest(Irp, IO_NO_INCREMENT)` and `IoCompleteRequest(Irp, IO_DISK_INCREMENT)`?**
A: The second parameter is the priority boost applied to the waiting thread when it wakes (KeReleaseSemaphore-style boost). `IO_NO_INCREMENT` for fast paths, `IO_DISK_INCREMENT`/`IO_NETWORK_INCREMENT` for typical I/O — gives the waiter a small priority bump so it preempts whoever's running.

---

## 16. Code — Disk Geometry via IOCTL

A `DeviceIoControl` from user mode is the most direct way to watch a user request become an IRP. Opening `\\.\PhysicalDrive0` returns a `FILE_OBJECT` whose `DeviceObject` is the top of `disk.sys`'s stack. Issuing `IOCTL_DISK_GET_DRIVE_GEOMETRY` (`METHOD_BUFFERED`) causes the I/O Manager to build an `IRP_MJ_DEVICE_CONTROL` with `Parameters.DeviceIoControl.IoControlCode = IOCTL_DISK_GET_DRIVE_GEOMETRY` and `OutputBufferLength = sizeof(DISK_GEOMETRY)`, allocate a `SystemBuffer`, send it down to `partmgr → disk → storport`, and copy the filled-in structure back when the IRP completes.

```c
// cl /EHsc /W4 irp-disk-geom.cpp
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winioctl.h>
#include <cstdio>

int main(void) {
    // Open physical drive — needs admin; 0 desired-access is enough for IOCTLs
    HANDLE h = CreateFileW(L"\\\\.\\PhysicalDrive0",
        0,                              // no read/write — IOCTL only (FILE_ANY_ACCESS)
        FILE_SHARE_READ | FILE_SHARE_WRITE,
        NULL, OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        fprintf(stderr, "Open PhysicalDrive0 (admin required): %lu\n",
            GetLastError());
        return 1;
    }

    DISK_GEOMETRY g{};       // output buffer for geometry
    DWORD ret = 0;           // bytes returned
    // Send IOCTL — METHOD_BUFFERED: I/O Manager allocates SystemBuffer,
    // copies DISK_GEOMETRY back on completion
    if (!DeviceIoControl(h, IOCTL_DISK_GET_DRIVE_GEOMETRY,
            NULL, 0,         // no input buffer
            &g, sizeof(g),   // output buffer
            &ret, NULL)) {   // synchronous (no OVERLAPPED)
        fprintf(stderr, "DeviceIoControl: %lu\n", GetLastError());
        CloseHandle(h);
        return 2;
    }

    // Calculate total capacity from CHS geometry
    ULONGLONG bytes = (ULONGLONG)g.Cylinders.QuadPart *
        g.TracksPerCylinder * g.SectorsPerTrack * g.BytesPerSector;
    printf("MediaType         : %d\n", g.MediaType);
    printf("Cylinders         : %lld\n", g.Cylinders.QuadPart);
    printf("TracksPerCylinder : %lu\n", g.TracksPerCylinder);
    printf("SectorsPerTrack   : %lu\n", g.SectorsPerTrack);
    printf("BytesPerSector    : %lu\n", g.BytesPerSector);
    printf("Approx capacity   : %llu bytes\n", bytes);

    CloseHandle(h);
    return 0;
}
```

This must run elevated — opening `\\.\PhysicalDrive0` requires admin because the IRP bypasses the file system entirely. The 0 desired-access mask is enough because `DeviceIoControl` does not need read/write rights, only `FILE_ANY_ACCESS` as encoded in the IOCTL. The returned `DISK_GEOMETRY` is the kernel-side view of the device geometry — on modern hardware (LBA, no real CHS); compare `BytesPerSector` (typically 512 or 4096) with what NTFS reports as cluster size to see how the file system aggregates sectors.

### Extra: Kernel-Mode IRP Allocation Template

```c
// Kernel-mode: allocate and send an IRP to a device stack you are not part of
NTSTATUS SendCustomIrp(PDEVICE_OBJECT TargetDevice) {
    KEVENT event;
    IO_STATUS_BLOCK iosb;

    KeInitializeEvent(&event, NotificationEvent, FALSE);

    // Allocate IRP with correct stack size for target
    PIRP irp = IoBuildDeviceIoControlRequest(
        IOCTL_FOO,              // control code
        TargetDevice,           // target device object
        inBuf, inSize,          // input
        outBuf, outSize,        // output
        FALSE,                  // not internal IOCTL
        &event,                 // completion event
        &iosb);                 // status block

    if (!irp) return STATUS_INSUFFICIENT_RESOURCES;

    NTSTATUS status = IoCallDriver(TargetDevice, irp);
    if (status == STATUS_PENDING) {
        // Wait for completion — IRP is still alive
        KeWaitForSingleObject(&event, Executive, KernelMode, FALSE, NULL);
        status = iosb.Status;
    }

    return status;
}
```

### Extra: IRP Interception in a Filter Driver

```c
// Minifilter-style: intercept IRP_MJ_DEVICE_CONTROL in a layered driver
NTSTATUS FilterDeviceControl(PDEVICE_OBJECT DeviceObject, PIRP Irp) {
    PIO_STACK_LOCATION irpSp = IoGetCurrentIrpStackLocation(Irp);
    ULONG ioctl = irpSp->Parameters.DeviceIoControl.IoControlCode;

    // Log every IOCTL passing through — useful for RE/forensics
    DbgPrint("[Filter] IOCTL 0x%08X Method=%d Func=0x%X\n",
        ioctl,
        ioctl & 3,                        // METHOD_*
        (ioctl >> 2) & 0xFFF);            // function code

    // Forward to lower driver with completion routine
    IoCopyCurrentIrpStackLocationToNext(Irp);
    IoSetCompletionRoutine(Irp, FilterCompletion, NULL, TRUE, TRUE, TRUE);
    return IoCallDriver(DevExt->LowerDevice, Irp);
}
```
