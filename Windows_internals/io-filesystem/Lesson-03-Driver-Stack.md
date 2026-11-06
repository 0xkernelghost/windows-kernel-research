# Lesson 03 — Driver Stack: DRIVER_OBJECT, DEVICE_OBJECT, FILE_OBJECT

![Driver Objects Overview](assets/Lesson-03-driver-objects.svg)

---

## 1. Overview

**Quick Revision:**  
Every loaded driver is represented by a single `_DRIVER_OBJECT`. Each device instance the driver manages gets a `_DEVICE_OBJECT`. When user mode opens a file/device handle, the kernel creates a `_FILE_OBJECT`. These three structures form the triangle that the I/O Manager navigates for every request.

**Deep Dive:**  
`IopLoadDriver` allocates the `DRIVER_OBJECT` from non-paged pool, populates it from the PE image, then calls `DriverEntry`. The driver fills `MajorFunction[28]` — the dispatch table that maps `IRP_MJ_*` codes to handler routines. It then calls `IoCreateDevice` to create one or more `DEVICE_OBJECT` instances. For PnP drivers, the bus driver creates the PDO, and the function driver creates the FDO via `AddDevice`. When user mode calls `CreateFileW`, the Object Manager parses the path through symlinks down to a device, `IopParseDevice` allocates a `FILE_OBJECT`, builds `IRP_MJ_CREATE`, and sends it down the device stack via `IoCallDriver`.

---

## 2. _DRIVER_OBJECT

### Quick Reference

| Field | Offset (x64) | Purpose |
|---|---|---|
| Type / Size | +0x000 | Object type tag (4) and structure size |
| DeviceObject | +0x008 | Head of singly-linked list of all DEVICE_OBJECTs this driver owns |
| Flags | +0x010 | DRVO_LEGACY_DRIVER, DRVO_INITIALIZED, DRVO_BUILTIN_DRIVER, etc. |
| DriverStart | +0x018 | Base address of driver image in kernel VA |
| DriverSize | +0x020 | Size of driver image in bytes |
| DriverSection | +0x028 | PVOID → `_LDR_DATA_TABLE_ENTRY` (module list entry) |
| DriverExtension | +0x030 | PDRIVER_EXTENSION → AddDevice, ServiceKeyName |
| DriverName | +0x038 | UNICODE_STRING — `\Driver\Foo` |
| HardwareDatabase | +0x048 | Registry path to hardware config |
| FastIoDispatch | +0x050 | PFAST_IO_DISPATCH — synchronous shortcut table |
| DriverInit | +0x058 | Pointer to DriverEntry (set by loader) |
| DriverStartIo | +0x060 | StartIo serialization routine (legacy) |
| DriverUnload | +0x068 | Unload callback (NULL = driver cannot unload) |
| MajorFunction[28] | +0x070 | PDRIVER_DISPATCH array — IRP_MJ_CREATE through IRP_MJ_MAX |

### Full Win11 x64 Deep-Dive Layout

```
kd> dt nt!_DRIVER_OBJECT
   +0x000 Type             : Int2B          // == 4 (IO_TYPE_DRIVER)
   +0x002 Size             : Int2B
   +0x008 DeviceObject     : Ptr64 _DEVICE_OBJECT   // head of device list
   +0x010 Flags            : Uint4B
   +0x018 DriverStart      : Ptr64 Void     // image base in kernel VA
   +0x020 DriverSize       : Uint4B         // image size in bytes
   +0x028 DriverSection    : Ptr64 Void     // -> _LDR_DATA_TABLE_ENTRY
   +0x030 DriverExtension  : Ptr64 _DRIVER_EXTENSION
   +0x038 DriverName       : _UNICODE_STRING  // "\Driver\Foo"
   +0x048 HardwareDatabase : Ptr64 _UNICODE_STRING
   +0x050 FastIoDispatch   : Ptr64 _FAST_IO_DISPATCH
   +0x058 DriverInit       : Ptr64  long     // DriverEntry address
   +0x060 DriverStartIo    : Ptr64  void     // StartIo (legacy serial)
   +0x068 DriverUnload     : Ptr64  void     // unload callback
   +0x070 MajorFunction    : [28] Ptr64  long // dispatch table
```

**Key fields explained:**

- **DeviceObject (+0x008):** Head of the singly-linked list connecting all DEVICE_OBJECTs created by this driver. Walk via `DEVICE_OBJECT.NextDevice`.
- **DriverSection (+0x028):** Points to the module's `_LDR_DATA_TABLE_ENTRY`, giving access to the loaded module list. Offensive: unlinking this entry hides the driver from `EnumDeviceDrivers` / `NtQuerySystemInformation(SystemModuleInformation)`.
- **DriverExtension (+0x030):** Contains PnP `AddDevice` callback and `ServiceKeyName`. See Section 4.
- **FastIoDispatch (+0x050):** Table of synchronous fast-path routines that bypass IRP allocation for cached read/write. See Section 5.
- **DriverUnload (+0x068):** If NULL, the driver cannot be unloaded (`sc stop` fails). Rootkits NULL this intentionally.
- **MajorFunction (+0x070):** Array of 28 function pointers indexed by `IRP_MJ_*` code. Unset slots point to `IopInvalidDeviceRequest` which returns `STATUS_INVALID_DEVICE_REQUEST`. The I/O Manager calls `DriverObject->MajorFunction[irpSp->MajorFunction](DeviceObject, Irp)`.

### WinDbg Inspection

```
kd> !drvobj \Driver\NTFS 7
// 7 = show all: object info + device list + MajorFunction table

kd> dt nt!_DRIVER_OBJECT <addr>
kd> dt nt!_DRIVER_OBJECT <addr> MajorFunction
// shows all 28 dispatch pointers — check for hooks

kd> !object \Driver
// list all driver objects in the namespace
```

---

## 3. DriverEntry Skeleton

Every WDM/KMDF driver starts here. The I/O Manager calls `DriverEntry` immediately after loading the image.

```c
#include <ntddk.h>

// Forward declarations
NTSTATUS MyCreate(PDEVICE_OBJECT DevObj, PIRP Irp);
NTSTATUS MyClose(PDEVICE_OBJECT DevObj, PIRP Irp);
NTSTATUS MyIoctl(PDEVICE_OBJECT DevObj, PIRP Irp);
void     MyUnload(PDRIVER_OBJECT Drv);

NTSTATUS DriverEntry(
    _In_ PDRIVER_OBJECT  DriverObject,   // allocated by IopLoadDriver
    _In_ PUNICODE_STRING RegistryPath)   // \Registry\Machine\System\CCS\Services\<driver>
{
    NTSTATUS status;
    PDEVICE_OBJECT deviceObject = NULL;
    UNICODE_STRING devName  = RTL_CONSTANT_STRING(L"\\Device\\MyDriver");
    UNICODE_STRING dosName  = RTL_CONSTANT_STRING(L"\\??\\MyDriver");

    // 1. Set unload routine (NULL = cannot unload)
    DriverObject->DriverUnload = MyUnload;

    // 2. Populate dispatch table — only the IRPs you handle
    DriverObject->MajorFunction[IRP_MJ_CREATE]         = MyCreate;
    DriverObject->MajorFunction[IRP_MJ_CLOSE]          = MyClose;
    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = MyIoctl;

    // 3. Create a named device object
    status = IoCreateDevice(
        DriverObject,           // owning driver
        sizeof(MY_DEVICE_EXT),  // DeviceExtension size (driver-private state)
        &devName,               // \Device\MyDriver
        FILE_DEVICE_UNKNOWN,    // device type
        0,                      // characteristics
        FALSE,                  // not exclusive
        &deviceObject);         // receives DEVICE_OBJECT pointer

    if (!NT_SUCCESS(status)) return status;

    // 4. Create symbolic link so user mode can open \\.\MyDriver
    status = IoCreateSymbolicLink(&dosName, &devName);
    if (!NT_SUCCESS(status)) {
        IoDeleteDevice(deviceObject);
        return status;
    }

    // 5. Set buffering mode on the device
    deviceObject->Flags |= DO_BUFFERED_IO;
    deviceObject->Flags &= ~DO_DEVICE_INITIALIZING;  // must clear after init

    return STATUS_SUCCESS;
}

void MyUnload(PDRIVER_OBJECT Drv)
{
    UNICODE_STRING dosName = RTL_CONSTANT_STRING(L"\\??\\MyDriver");
    IoDeleteSymbolicLink(&dosName);
    IoDeleteDevice(Drv->DeviceObject);
}
```

**Critical notes:**
- `DO_DEVICE_INITIALIZING` must be cleared after setup, or the I/O Manager refuses to send IRPs to the device.
- `IoCreateSymbolicLink` creates the `\??\MyDriver` symlink that maps to `\\.\MyDriver` in user mode.
- `DeviceExtension` is a driver-allocated blob appended after the DEVICE_OBJECT structure — use it for per-device private state.

---

## 4. _DRIVER_EXTENSION

### Quick Reference

The `DRIVER_EXTENSION` holds PnP-related fields that aren't part of the original WDM DRIVER_OBJECT.

```c
typedef struct _DRIVER_EXTENSION {
    PDRIVER_OBJECT         DriverObject;    // back-pointer
    PDRIVER_ADD_DEVICE     AddDevice;       // PnP AddDevice callback
    ULONG                  Count;
    UNICODE_STRING         ServiceKeyName;  // registry service key name
    // ... IO_CLIENT_EXTENSION chain (opaque, used by IoAllocateDriverObjectExtension)
} DRIVER_EXTENSION, *PDRIVER_EXTENSION;
```

### Deep Dive

- **AddDevice:** For PnP drivers, PnP Manager calls `AddDevice(DriverObject, PhysicalDeviceObject)` when a new device instance is found. The function driver creates its FDO and attaches it to the PDO's stack via `IoAttachDeviceToDeviceStack`.
- **ServiceKeyName:** The registry key name under `HKLM\SYSTEM\CurrentControlSet\Services\<name>`. Used by PnP Manager to find driver parameters.
- **IoAllocateDriverObjectExtension:** Drivers can attach private tagged blocks to the DRIVER_EXTENSION's client chain. This is how KMDF stores its per-driver context.

```c
// PnP AddDevice example
NTSTATUS MyAddDevice(
    _In_ PDRIVER_OBJECT DriverObject,
    _In_ PDEVICE_OBJECT PhysicalDeviceObject)  // PDO from bus driver
{
    PDEVICE_OBJECT fdo;
    NTSTATUS status;
    PMY_DEVICE_EXT ext;

    // Create the FDO (Functional Device Object)
    status = IoCreateDevice(DriverObject, sizeof(MY_DEVICE_EXT),
                            NULL,  // no name for PnP devices
                            FILE_DEVICE_UNKNOWN, 0, FALSE, &fdo);
    if (!NT_SUCCESS(status)) return status;

    ext = (PMY_DEVICE_EXT)fdo->DeviceExtension;

    // Attach FDO above PDO — returns previous top of stack
    ext->LowerDevice = IoAttachDeviceToDeviceStack(fdo, PhysicalDeviceObject);
    if (!ext->LowerDevice) {
        IoDeleteDevice(fdo);
        return STATUS_NO_SUCH_DEVICE;
    }

    fdo->Flags |= DO_BUFFERED_IO;
    fdo->Flags &= ~DO_DEVICE_INITIALIZING;
    return STATUS_SUCCESS;
}
```

### IoAllocateDriverObjectExtension Usage

```c
// Allocate custom per-driver extension (tagged storage on DRIVER_EXTENSION chain)
PMY_DRV_DATA drvData;
NTSTATUS st = IoAllocateDriverObjectExtension(
    DriverObject,
    (PVOID)UniqueTag,       // caller-chosen tag (any unique pointer value)
    sizeof(MY_DRV_DATA),    // size of private block
    (PVOID*)&drvData);      // receives pointer to allocated block

// Later retrieve it
drvData = (PMY_DRV_DATA)IoGetDriverObjectExtension(DriverObject, (PVOID)UniqueTag);
```

---

## 5. _FAST_IO_DISPATCH

### Quick Reference

`FAST_IO_DISPATCH` is a table of synchronous shortcut routines. If the file system (or filter) implements a fast-I/O handler and the request can be satisfied from cache, the I/O Manager calls it directly — no IRP allocated, no stack locations, no completion routine. If the fast-I/O returns FALSE, the I/O Manager falls back to the normal IRP path.

### Full Typedef

```c
typedef struct _FAST_IO_DISPATCH {
    ULONG SizeOfFastIoDispatch;
    PFAST_IO_CHECK_IF_POSSIBLE      FastIoCheckIfPossible;
    PFAST_IO_READ                   FastIoRead;        // cached read shortcut
    PFAST_IO_WRITE                  FastIoWrite;       // cached write shortcut
    PFAST_IO_QUERY_BASIC_INFO       FastIoQueryBasicInfo;
    PFAST_IO_QUERY_STANDARD_INFO    FastIoQueryStandardInfo;
    PFAST_IO_LOCK                   FastIoLock;
    PFAST_IO_UNLOCK_SINGLE          FastIoUnlockSingle;
    PFAST_IO_UNLOCK_ALL             FastIoUnlockAll;
    PFAST_IO_UNLOCK_ALL_BY_KEY      FastIoUnlockAllByKey;
    PFAST_IO_DEVICE_CONTROL         FastIoDeviceControl;
    PFAST_IO_ACQUIRE_FILE           AcquireFileForNtCreateSection;
    PFAST_IO_RELEASE_FILE           ReleaseFileForNtCreateSection;
    PFAST_IO_DETACH_DEVICE          FastIoDetachDevice;
    PFAST_IO_QUERY_NETWORK_OPEN_INFO FastIoQueryNetworkOpenInfo;
    PFAST_IO_ACQUIRE_FOR_MOD_WRITE  AcquireForModWrite;
    PFAST_IO_MDL_READ               MdlRead;
    PFAST_IO_MDL_READ_COMPLETE      MdlReadComplete;
    PFAST_IO_PREPARE_MDL_WRITE      PrepareMdlWrite;
    PFAST_IO_MDL_WRITE_COMPLETE     MdlWriteComplete;
    PFAST_IO_READ_COMPRESSED        FastIoReadCompressed;
    PFAST_IO_WRITE_COMPRESSED       FastIoWriteCompressed;
    PFAST_IO_MDL_READ_COMPLETE_COMPRESSED  MdlReadCompleteCompressed;
    PFAST_IO_MDL_WRITE_COMPLETE_COMPRESSED MdlWriteCompleteCompressed;
    PFAST_IO_QUERY_OPEN             FastIoQueryOpen;
    PFAST_IO_RELEASE_FOR_MOD_WRITE  ReleaseForModWrite;
    PFAST_IO_ACQUIRE_FOR_CC_FLUSH   AcquireForCcFlush;
    PFAST_IO_RELEASE_FOR_CC_FLUSH   ReleaseForCcFlush;
} FAST_IO_DISPATCH, *PFAST_IO_DISPATCH;
```

### Deep Dive

- **FastIoRead / FastIoWrite:** The hot path. If Cache Manager has the data mapped, the request completes by copying from/to the cache without building an IRP. NTFS implements these heavily.
- **FastIoCheckIfPossible:** Called first to test if fast I/O can proceed (e.g., no byte-range locks conflict). If it returns FALSE, the I/O Manager falls through to the IRP path.
- **FastIoDeviceControl:** Fast path for IOCTL — if the driver can handle the control code synchronously from cache, it returns TRUE and completes inline.
- **AcquireFileForNtCreateSection / ReleaseFileForNtCreateSection:** Synchronization callbacks for section creation. When Memory Manager creates a section (memory-mapped file), it must acquire the file's main resource exclusively.
- **MdlRead / PrepareMdlWrite:** Advanced MDL-based fast I/O where the Cache Manager returns an MDL pointing directly to the cache pages instead of copying data. This is the fastest path possible — zero copies.
- **FastIoDetachDevice:** Called when a device is being removed from the stack. The filter uses this to clean up.
- **Offensive relevance:** NTFS's `FastIoDispatch` is a popular hooking target. Replacing `FastIoRead` pointer lets you intercept cached reads without touching the IRP path. Detection: compare `FastIoDispatch` entries against the expected module range.

### WinDbg — Dump Fast I/O Table

```
kd> dt nt!_FAST_IO_DISPATCH poi(poi(\Driver\NTFS+0x50))
// or
kd> !drvobj \Driver\NTFS 2
// shows FastIoDispatch table

kd> ? poi(\Driver\NTFS+0x50)
// get FastIoDispatch pointer
```

---

## 6. _DEVICE_OBJECT

![PnP Device Stack](assets/Lesson-03-device-stack.svg)

### Quick Reference

| Field | Offset (x64) | Purpose |
|---|---|---|
| Type | +0x000 | IO_TYPE_DEVICE (3) |
| Size | +0x002 | Structure size |
| ReferenceCount | +0x004 | Outstanding references |
| DriverObject | +0x008 | Back-pointer to owning DRIVER_OBJECT |
| NextDevice | +0x010 | Next DEVICE_OBJECT in this driver's device list |
| AttachedDevice | +0x018 | Next higher device in the stack (upward pointer) |
| CurrentIrp | +0x020 | Used by StartIo serialization (legacy) |
| Timer | +0x028 | IO_TIMER for the device |
| Flags | +0x030 | DO_BUFFERED_IO, DO_DIRECT_IO, DO_DEVICE_INITIALIZING, etc. |
| Characteristics | +0x034 | FILE_REMOVABLE_MEDIA, FILE_READ_ONLY_DEVICE, etc. |
| Vpb | +0x038 | Volume Parameter Block (storage → FS link) |
| DeviceExtension | +0x040 | Driver-private per-device state blob |
| DeviceType | +0x048 | FILE_DEVICE_DISK, FILE_DEVICE_NETWORK, etc. |
| StackSize | +0x04A | Number of stack locations for IRPs targeting this device |
| Queue | +0x050 | Internal IRP queue / LIST_ENTRY |
| AlignmentRequirement | +0x098 | Buffer alignment for direct I/O |
| DeviceQueue | +0x0A0 | KDEVICE_QUEUE for serialized I/O |
| Dpc | +0x0C8 | KDPC for deferred interrupt processing |
| ActiveThreadCount | +0x108 | Threads performing I/O on this device |
| SecurityDescriptor | +0x110 | Device security (who can open it) |
| DeviceLock | +0x118 | KEVENT for synchronization |
| SectorSize | +0x124 | Sector size for storage devices |
| Spare1 | +0x126 | Alignment padding |
| DeviceObjectExtension | +0x128 | Ptr64 _DEVOBJ_EXTENSION (PnP, power, verifier state) |
| Reserved | +0x130 | Reserved |

### Full Win11 x64 Deep-Dive Layout

```
kd> dt nt!_DEVICE_OBJECT
   +0x000 Type             : Int2B          // == 3 (IO_TYPE_DEVICE)
   +0x002 Size             : Uint2B
   +0x004 ReferenceCount   : Int4B
   +0x008 DriverObject     : Ptr64 _DRIVER_OBJECT
   +0x010 NextDevice       : Ptr64 _DEVICE_OBJECT   // driver's own list
   +0x018 AttachedDevice   : Ptr64 _DEVICE_OBJECT   // next HIGHER in stack
   +0x020 CurrentIrp       : Ptr64 _IRP             // StartIo current
   +0x028 Timer            : Ptr64 _IO_TIMER
   +0x030 Flags            : Uint4B
   +0x034 Characteristics  : Uint4B
   +0x038 Vpb              : Ptr64 _VPB
   +0x040 DeviceExtension  : Ptr64 Void     // driver-private blob
   +0x048 DeviceType       : Uint4B
   +0x04a StackSize        : Char           // # of stack locations
   +0x050 Queue            : <unnamed-tag>
   +0x098 AlignmentRequirement : Uint4B
   +0x0a0 DeviceQueue      : _KDEVICE_QUEUE
   +0x0c8 Dpc              : _KDPC
   +0x108 ActiveThreadCount : Uint4B
   +0x110 SecurityDescriptor : Ptr64 Void
   +0x118 DeviceLock       : _KEVENT
   +0x124 SectorSize       : Uint2B
   +0x126 Spare1           : Uint2B
   +0x128 DeviceObjectExtension : Ptr64 _DEVOBJ_EXTENSION
   +0x130 Reserved         : Ptr64 Void
```

**Key fields:**

- **DriverObject (+0x008):** Back-pointer. The I/O Manager does `DeviceObject->DriverObject->MajorFunction[code](DeviceObject, Irp)` for dispatch.
- **NextDevice (+0x010):** Links all devices created by the same driver. Walk: `DriverObject->DeviceObject`, then follow `NextDevice` through the chain.
- **AttachedDevice (+0x018):** Points UP to the next device attached above this one in the stack. `IoCallDriver` uses `IoGetAttachedDevice()` which follows this chain to find the top.
- **Flags (+0x030):** See the Flags table below.
- **Vpb (+0x038):** Volume Parameter Block — links a storage device to its mounted file system volume device. See Section 12.
- **DeviceExtension (+0x040):** Driver-private context. The most important field for reverse engineering — this is where the driver stores its state.
- **StackSize (+0x04A):** Determines how many `IO_STACK_LOCATION` slots are allocated in IRPs targeting this device. Incremented by `IoAttachDeviceToDeviceStack`.
- **DeviceObjectExtension (+0x128):** Points to `_DEVOBJ_EXTENSION` which contains `AttachedTo` (downward pointer), power state, verifier flags, etc.

---

## 7. DEVICE_OBJECT Flags

| Flag | Value | Meaning |
|---|---|---|
| DO_VERIFY_VOLUME | 0x00000002 | Volume needs verification (media changed) |
| DO_BUFFERED_IO | 0x00000004 | Use SystemBuffer (double-buffered copies) |
| DO_EXCLUSIVE | 0x00000008 | Only one handle allowed at a time |
| DO_DIRECT_IO | 0x00000010 | Use MDL (zero-copy DMA-ready) |
| DO_MAP_IO_BUFFER | 0x00000020 | Map I/O buffer to system VA |
| DO_DEVICE_INITIALIZING | 0x00000080 | Set during init — MUST clear before accepting IRPs |
| DO_SHUTDOWN_REGISTERED | 0x00000800 | IoRegisterShutdownNotification called |
| DO_BUS_ENUMERATED_DEVICE | 0x00001000 | PDO created by bus enumeration |
| DO_POWER_PAGABLE | 0x00002000 | Power IRPs at PASSIVE_LEVEL (pageable) |
| DO_POWER_INRUSH | 0x00004000 | Device needs inrush current on power-up |
| DO_DEVICE_TO_BE_RESET | 0x04000000 | Device queued for reset |
| DO_DAX_VOLUME | 0x10000000 | DAX (Direct Access) volume — bypass file cache |

**Critical:**
- `DO_BUFFERED_IO` and `DO_DIRECT_IO` are mutually exclusive for `IRP_MJ_READ/WRITE`. Both clear = Neither I/O (raw user buffer).
- `DO_DEVICE_INITIALIZING` — the I/O Manager sets this when `IoCreateDevice` runs. The driver MUST clear it at the end of `DriverEntry` or `AddDevice`. If not cleared, `IopParseDevice` refuses to open the device.
- Filters must propagate `DO_BUFFERED_IO | DO_DIRECT_IO | DO_POWER_PAGABLE` from the device below them — `IoAttachDeviceToDeviceStack` does this automatically.

---

## 8. DEVICE_OBJECT Characteristics

| Characteristic | Value | Meaning |
|---|---|---|
| FILE_REMOVABLE_MEDIA | 0x00000001 | USB stick, CD-ROM, etc. |
| FILE_READ_ONLY_DEVICE | 0x00000002 | CD-ROM, write-protected media |
| FILE_FLOPPY_DISKETTE | 0x00000004 | Floppy drive |
| FILE_WRITE_ONCE_MEDIA | 0x00000008 | CD-R, DVD-R |
| FILE_REMOTE_DEVICE | 0x00000010 | Network redirector (SMB) |
| FILE_DEVICE_IS_MOUNTED | 0x00000020 | FS has mounted this volume |
| FILE_VIRTUAL_VOLUME | 0x00000040 | Virtual disk (VHD, RAM disk) |
| FILE_AUTOGENERATED_DEVICE_NAME | 0x00000080 | Name auto-generated by IoCreateDevice |
| FILE_DEVICE_SECURE_OPEN | 0x00000100 | Enforce security on every open, not just device open |
| FILE_CHARACTERISTIC_PNP_DEVICE | 0x00000800 | PnP-managed device |
| FILE_CHARACTERISTIC_TS_DEVICE | 0x00001000 | Terminal Services device |
| FILE_CHARACTERISTIC_WEBDAV_DEVICE | 0x00002000 | WebDAV redirector |
| FILE_PORTABLE_DEVICE | 0x00004000 | MTP/WPD device |

**Note:** `FILE_DEVICE_SECURE_OPEN` is important — without it, opening `\Device\Foo\anything` may bypass the device's security descriptor (the sub-path isn't security-checked). Always set this for software-only devices.

---

## 9. DeviceType Values

| Constant | Value | Example |
|---|---|---|
| FILE_DEVICE_BEEP | 0x0001 | \Device\Beep |
| FILE_DEVICE_CD_ROM | 0x0002 | CD/DVD drive |
| FILE_DEVICE_CD_ROM_FILE_SYSTEM | 0x0003 | CDFS |
| FILE_DEVICE_CONTROLLER | 0x0004 | Storage controller |
| FILE_DEVICE_DISK | 0x0007 | Hard disk / SSD |
| FILE_DEVICE_DISK_FILE_SYSTEM | 0x0008 | NTFS, FAT, ReFS |
| FILE_DEVICE_FILE_SYSTEM | 0x0009 | Generic FS |
| FILE_DEVICE_KEYBOARD | 0x000B | Keyboard |
| FILE_DEVICE_MOUSE | 0x000F | Mouse |
| FILE_DEVICE_NAMED_PIPE | 0x0011 | Named pipe FS (NPFS) |
| FILE_DEVICE_NETWORK | 0x0012 | Network adapter |
| FILE_DEVICE_NETWORK_FILE_SYSTEM | 0x0014 | SMB/NFS redirector |
| FILE_DEVICE_NULL | 0x0015 | \Device\Null |
| FILE_DEVICE_SERIAL_PORT | 0x001B | COM port |
| FILE_DEVICE_TRANSPORT | 0x0021 | TDI transport |
| FILE_DEVICE_UNKNOWN | 0x0022 | Generic / software-only device |
| FILE_DEVICE_KS | 0x002F | Kernel Streaming |
| FILE_DEVICE_MASS_STORAGE | 0x002D | USB mass storage |
| FILE_DEVICE_AVIO | 0x0053 | Audio/Video I/O |
| FILE_DEVICE_CONSOLE | 0x0050 | Console (ConDrv) |
| FILE_DEVICE_PERSISTENT_MEMORY | 0x0059 | NVDIMM / PM device |

**Note:** Custom drivers typically use `FILE_DEVICE_UNKNOWN` (0x0022). The IOCTL `CTL_CODE` macro embeds `DeviceType` in bits 16–31, so matching types is important for IOCTL validation.

---

## 10. Stack Attachment — IoAttachDeviceToDeviceStack

### Quick Reference

`IoAttachDeviceToDeviceStack(SourceDevice, TargetDevice)` inserts `SourceDevice` at the top of `TargetDevice`'s device stack.

### Deep-Dive Walk-Through

```
IoAttachDeviceToDeviceStack(SourceDev, TargetDev):
    1. Acquire device stack lock
    2. Walk TargetDev->AttachedDevice chain up to current TOP
       (while top->AttachedDevice != NULL, advance)
    3. top->AttachedDevice = SourceDev       // link new device above
    4. SourceDev->StackSize = top->StackSize + 1
    5. Propagate flags: SourceDev->Flags |= (top->Flags & PROPAGATED_FLAGS)
       PROPAGATED_FLAGS = DO_BUFFERED_IO | DO_DIRECT_IO | DO_POWER_PAGABLE
    6. Propagate Characteristics from top to SourceDev
    7. SourceDev->DEVOBJ_EXTENSION->AttachedTo = top  // downward back-link
    8. Release lock
    9. Return top   // the PREVIOUS top (caller's LowerDevice)
```

**Critical details:**
- The return value (previous top) must be saved in `DeviceExtension->LowerDevice`. This is the target for `IoCallDriver` when forwarding IRPs.
- `StackSize` is incremented so that `IoAllocateIrp` knows how many `IO_STACK_LOCATION` entries to create.
- `AttachedDevice` goes UP (bottom → top). `DEVOBJ_EXTENSION.AttachedTo` goes DOWN (top → bottom).
- **Race condition:** Between `IoCreateDevice` and `IoAttachDeviceToDeviceStack`, another filter could attach. The return value always reflects the actual previous top, so there's no TOCTOU bug.

### Filter driver forwarding pattern

```c
NTSTATUS MyFilterDispatch(PDEVICE_OBJECT DevObj, PIRP Irp)
{
    PMY_DEVICE_EXT ext = (PMY_DEVICE_EXT)DevObj->DeviceExtension;

    // Skip our stack location — next driver gets the same parameters
    IoSkipCurrentIrpStackLocation(Irp);

    // Forward to the device below us (saved from IoAttachDeviceToDeviceStack)
    return IoCallDriver(ext->LowerDevice, Irp);
}
```

---

## 11. FDO / PDO / Filter DO — PnP Device Stack Hierarchy

### Quick Reference

| Type | Created By | Role |
|---|---|---|
| **PDO** (Physical Device Object) | Bus driver (pci, acpi, usb) | Represents the physical device slot. Bottom of stack. |
| **FDO** (Functional Device Object) | Function driver (INF match) | Main driver — handles device-specific logic. |
| **Lower Filter DO** | Lower filter driver | Between PDO and FDO. Inserted by INF `LowerFilters` or registry. |
| **Upper Filter DO** | Upper filter driver | Above FDO. Inserted by INF `UpperFilters` or registry. |

### Deep Dive

The PnP Manager orchestrates the stack build-up:

1. **Bus enumeration:** The bus driver (e.g., `pci.sys`) scans its bus, finds hardware, and creates a PDO for each device. The PDO's `StackSize = 1`.
2. **INF matching:** PnP Manager matches the device's HW IDs against installed INFs, identifies the function driver and any class/device filters.
3. **Lower filters load:** Each lower filter calls `AddDevice`, creates its filter DO, and calls `IoAttachDeviceToDeviceStack(filterDO, PDO)`. `StackSize` increments.
4. **Function driver loads:** The function driver calls `AddDevice`, creates the FDO, attaches above lower filters. `StackSize` increments again.
5. **Upper filters load:** Same pattern, attaching above the FDO.
6. **IRP_MJ_PNP / IRP_MN_START_DEVICE** sent from the top down, then completed bottom up.

**IRP flow:**
- `IoCallDriver` always starts at the TOP of the stack.
- Each layer decrements `CurrentStackLocation` and calls the next driver's dispatch.
- Completion unwinds BOTTOM → TOP via completion routines.

**Registry locations for filters:**
```
HKLM\SYSTEM\CurrentControlSet\Control\Class\{class-GUID}\
    UpperFilters : REG_MULTI_SZ = "UpperFilter1\0UpperFilter2\0"
    LowerFilters : REG_MULTI_SZ = "LowerFilter1\0"
```

### WinDbg — View Device Stack

```
kd> !devstack <DEVICE_OBJECT_addr>
  !DevObj           !DrvObj            !DevObjName
  ffffxx1234560000  \Driver\UpperFlt
> ffffxx1234570000  \Driver\MyFunc     \Device\0000007b
  ffffxx1234580000  \Driver\pci        \Device\NTPNP_PCI0042
// > marks the device you queried
// Top is uppermost, bottom is PDO

kd> !devnode 0 1
// dumps entire PnP device tree from root

kd> !devnode <devnode_addr> 6
// dump specific devnode with full detail
```

---

## 12. _FILE_OBJECT

### Quick Reference

| Field | Offset (x64) | Purpose |
|---|---|---|
| Type | +0x000 | IO_TYPE_FILE (5) |
| Size | +0x002 | Structure size |
| DeviceObject | +0x008 | Target device (top of stack at open time) |
| Vpb | +0x010 | Volume Parameter Block (for volume devices) |
| FsContext | +0x018 | FS-private — typically FCB (File Control Block) |
| FsContext2 | +0x020 | FS-private — typically CCB (Context Control Block) |
| SectionObjectPointer | +0x028 | Shared cache/section state (SECTION_OBJECT_POINTERS) |
| PrivateCacheMap | +0x030 | Per-handle cache map |
| FinalStatus | +0x038 | Final status of operation |
| RelatedFileObject | +0x040 | Parent directory's FILE_OBJECT (for relative opens) |
| LockOperation | +0x048 | TRUE if byte-range lock has been used |
| DeletePending | +0x049 | TRUE if delete-on-close is pending |
| ReadAccess | +0x04A | FILE_READ_DATA granted |
| WriteAccess | +0x04B | FILE_WRITE_DATA granted |
| DeleteAccess | +0x04C | DELETE granted |
| SharedRead | +0x04D | FILE_SHARE_READ in sharing mode |
| SharedWrite | +0x04E | FILE_SHARE_WRITE in sharing mode |
| SharedDelete | +0x04F | FILE_SHARE_DELETE in sharing mode |
| Flags | +0x050 | FO_SYNCHRONOUS_IO, FO_CACHE_SUPPORTED, etc. |
| FileName | +0x058 | UNICODE_STRING — the opened path |
| CurrentByteOffset | +0x068 | Current file pointer (for synchronous I/O) |
| Waiters | +0x070 | Number of threads waiting on this file |
| Busy | +0x074 | Lock count |
| LastLock | +0x078 | Last byte-range lock operation |
| Lock | +0x080 | KEVENT for synchronous I/O serialization |
| Event | +0x098 | KEVENT signaled on I/O completion |
| CompletionContext | +0x0A0 | IoCompletionPort (IOCP) binding |
| SpinLock | +0x0B0 | Protect internal fields |
| IrpListHead | +0x0B8 | List of pending IRPs for this file |
| RelatedFileObjectLinks | +0x0C8 | Links to other FILE_OBJECTs |

### Full Win11 x64 Deep-Dive Layout

```
kd> dt nt!_FILE_OBJECT
   +0x000 Type             : Int2B          // == 5 (IO_TYPE_FILE)
   +0x002 Size             : Int2B
   +0x008 DeviceObject     : Ptr64 _DEVICE_OBJECT  // target device
   +0x010 Vpb              : Ptr64 _VPB
   +0x018 FsContext         : Ptr64 Void     // FS: FCB (inode-equivalent)
   +0x020 FsContext2        : Ptr64 Void     // FS: CCB (per-handle context)
   +0x028 SectionObjectPointer : Ptr64 _SECTION_OBJECT_POINTERS
   +0x030 PrivateCacheMap   : Ptr64 Void
   +0x038 FinalStatus       : Int4B
   +0x040 RelatedFileObject : Ptr64 _FILE_OBJECT
   +0x048 LockOperation     : UChar
   +0x049 DeletePending     : UChar
   +0x04a ReadAccess        : UChar
   +0x04b WriteAccess       : UChar
   +0x04c DeleteAccess      : UChar
   +0x04d SharedRead        : UChar
   +0x04e SharedWrite       : UChar
   +0x04f SharedDelete      : UChar
   +0x050 Flags             : Uint4B
   +0x058 FileName          : _UNICODE_STRING  // "\test.txt" (relative)
   +0x068 CurrentByteOffset : _LARGE_INTEGER
   +0x070 Waiters           : Uint4B
   +0x074 Busy              : Uint4B
   +0x078 LastLock          : Ptr64 Void
   +0x080 Lock              : _KEVENT
   +0x098 Event             : _KEVENT
   +0x0a0 CompletionContext : Ptr64 _IO_COMPLETION_CONTEXT
   +0x0b0 SpinLock          : Uint8B
   +0x0b8 IrpListHead       : _LIST_ENTRY
   +0x0c8 RelatedFileObjectLinks : _LIST_ENTRY
```

**Key fields explained:**

- **DeviceObject (+0x008):** Points to the top of the device stack AT THE TIME THE FILE WAS OPENED. This is what `IoGetRelatedDeviceObject` returns — it walks `FILE_OBJECT->Vpb->DeviceObject` (if Vpb is present) or falls back to `FILE_OBJECT->DeviceObject`.
- **FsContext (+0x018):** For NTFS, this is the `_FCB` (File Control Block) — the in-memory inode-equivalent shared across all opens of the same file. Contains the file's metadata, sizes, locks.
- **FsContext2 (+0x020):** For NTFS, this is the `_CCB` (Context Control Block) — per-open-handle state. Contains the access mask, directory enumeration state, search pattern.
- **SectionObjectPointer (+0x028):** Points to `_SECTION_OBJECT_POINTERS` — three pointers (DataSectionObject, SharedCacheMap, ImageSectionObject) shared by all FILE_OBJECTs for the same file. This structure lives in the FCB and is how the Cache Manager and Memory Manager find each other.
- **FileName (+0x058):** Usually the relative path from the volume root (e.g., `\test.txt`). May be empty for stream file objects created internally by the FS.
- **CurrentByteOffset (+0x068):** The "file pointer" for synchronous I/O handles. Updated on each read/write. Only meaningful if `FO_SYNCHRONOUS_IO` is set.
- **CompletionContext (+0x0A0):** If the handle is bound to an I/O Completion Port (IOCP), this points to the `_IO_COMPLETION_CONTEXT` with the port reference and key.

---

## 13. FILE_OBJECT Flags

| Flag | Value | Meaning |
|---|---|---|
| FO_FILE_OPEN | 0x00000001 | File has been successfully opened |
| FO_SYNCHRONOUS_IO | 0x00000002 | Synchronous I/O — serialized via FILE_OBJECT.Lock |
| FO_ALERTABLE_IO | 0x00000004 | Wait is alertable (can be interrupted by APC) |
| FO_NO_INTERMEDIATE_BUFFERING | 0x00000008 | No system caching — direct disk I/O (FILE_FLAG_NO_BUFFERING) |
| FO_WRITE_THROUGH | 0x00000010 | Writes go to disk immediately (FILE_FLAG_WRITE_THROUGH) |
| FO_SEQUENTIAL_ONLY | 0x00000020 | Sequential access hint (FILE_FLAG_SEQUENTIAL_SCAN) |
| FO_CACHE_SUPPORTED | 0x00000040 | FS supports caching for this file |
| FO_NAMED_PIPE | 0x00000080 | FILE_OBJECT is for a named pipe |
| FO_STREAM_FILE | 0x00000100 | Stream file object (internal FS use — metadata stream) |
| FO_MAILSLOT | 0x00000200 | Mailslot file |
| FO_GENERATE_AUDIT_ON_CLOSE | 0x00000400 | Audit on close |
| FO_QUEUE_IRP_TO_THREAD | 0x00000400 | Queue IRP to requesting thread |
| FO_DIRECT_DEVICE_OPEN | 0x00000800 | Direct device open — no FS parsing |
| FO_FILE_MODIFIED | 0x00001000 | File data has been modified |
| FO_FILE_SIZE_CHANGED | 0x00002000 | File size changed |
| FO_CLEANUP_COMPLETE | 0x00004000 | IRP_MJ_CLEANUP completed |
| FO_TEMPORARY_FILE | 0x00008000 | FILE_ATTRIBUTE_TEMPORARY — favor cache |
| FO_DELETE_ON_CLOSE | 0x00010000 | Delete file when last handle closes |
| FO_OPENED_CASE_SENSITIVE | 0x00020000 | Case-sensitive open (per-directory NTFS flag) |
| FO_HANDLE_CREATED | 0x00040000 | At least one handle created for this FILE_OBJECT |
| FO_FILE_FAST_IO_READ | 0x00080000 | Fast I/O read has been used |
| FO_RANDOM_ACCESS | 0x00100000 | Random access hint (FILE_FLAG_RANDOM_ACCESS) |
| FO_FILE_OPEN_CANCELLED | 0x00200000 | Open was cancelled |
| FO_VOLUME_OPEN | 0x00400000 | Open handle is to the volume itself (DASD) |
| FO_REMOTE_ORIGIN | 0x01000000 | I/O originated from a network client |

**Important combinations:**
- `FO_SYNCHRONOUS_IO` — set when user opens with `FILE_FLAG_OVERLAPPED` NOT set (the default). Causes `CurrentByteOffset` tracking and serialized I/O through the `Lock` event.
- `FO_NO_INTERMEDIATE_BUFFERING` — bypasses Cache Manager entirely. Must align reads/writes to sector boundary. Used by database engines (SQL Server) and backup software.
- `FO_DELETE_ON_CLOSE` — file deleted when the last handle is closed. Useful for temp files. In NTFS, sets a delete disposition on the FCB.

---

## 14. SectionObjectPointer

### Quick Reference

`_SECTION_OBJECT_POINTERS` is embedded in the FCB and shared across all FILE_OBJECTs referencing the same file. It is the meeting point for three managers: Cache Manager, Memory Manager, and the File System.

```c
typedef struct _SECTION_OBJECT_POINTERS {
    PVOID DataSectionObject;   // Memory Manager: data-mapped section
    PVOID SharedCacheMap;      // Cache Manager: shared cache mapping
    PVOID ImageSectionObject;  // Memory Manager: image-mapped section (PE loading)
} SECTION_OBJECT_POINTERS, *PSECTION_OBJECT_POINTERS;
```

### Deep Dive

- **DataSectionObject:** Created when a file is mapped for data access (`SEC_COMMIT`). The Memory Manager uses this to track the control area and page tables for the mapping.
- **SharedCacheMap:** Created by `CcInitializeCacheMap` when the Cache Manager first caches the file. Contains virtual address control block (VACB) array, file sizes, and cache callbacks.
- **ImageSectionObject:** Created when a PE image is loaded (`SEC_IMAGE`). The Memory Manager parses PE headers and sets up section-to-VA mappings. This is why you can't delete a running .exe — the `ImageSectionObject` holds a reference.

**Forensic/offensive relevance:**
- **Ransomware detection:** `MmFlushImageSection` with `MmFlushForDelete` checks if `ImageSectionObject` or `DataSectionObject` prevent file deletion. Monitoring `CcFlushCache` calls can detect bulk file encryption.
- **File overwrite without close:** By flushing and purging the cache sections (`CcPurgeCacheSection`, `MmForceSectionClosed`), you can overwrite a file's data even while it has open handles — this is how some AV deletion tools work.

---

## 15. _VPB (Volume Parameter Block)

### Quick Reference

The VPB links a storage DEVICE_OBJECT (the "real device" — e.g., `\Device\HarddiskVolume3`) to the file system's volume DEVICE_OBJECT (e.g., NTFS's volume device). It is created when the file system mounts the volume.

```c
typedef struct _VPB {
    CSHORT           Type;          // IO_TYPE_VPB
    CSHORT           Size;
    USHORT           Flags;         // VPB_MOUNTED, VPB_LOCKED, VPB_PERSISTENT
    USHORT           VolumeLabelLength;
    PDEVICE_OBJECT   DeviceObject;  // FS volume device (NTFS created this)
    PDEVICE_OBJECT   RealDevice;    // storage device (disk partition)
    ULONG            SerialNumber;  // volume serial number
    ULONG            ReferenceCount;
    WCHAR            VolumeLabel[MAXIMUM_VOLUME_LABEL_LENGTH / sizeof(WCHAR)]; // 32 WCHARs
} VPB, *PVPB;
```

### Deep Dive

- **DeviceObject:** Points to the file system's volume device (the FDO that NTFS or ReFS created to represent the mounted volume).
- **RealDevice:** Points to the storage partition device below.
- **VPB_MOUNTED (0x0001):** Set after a successful mount. Cleared on dismount.
- **VPB_LOCKED (0x0002):** Volume is locked (e.g., `FSCTL_LOCK_VOLUME`). No new opens allowed.
- **VPB_PERSISTENT (0x0004):** VPB survives dismount/remount cycles.

**The VPB chain:**
```
StorageDevice.Vpb -> VPB -> VPB.DeviceObject (FS volume DO)
                         -> VPB.RealDevice (back to StorageDevice)
```

This is how `IoGetRelatedDeviceObject(FileObject)` resolves the correct target: it checks `FileObject->Vpb->DeviceObject` to get the FS volume device, then walks `AttachedDevice` to the top of the FS stack.

### WinDbg

```
kd> dt nt!_VPB poi(<DEVOBJ>+0x38)
kd> !vpb <VPB_addr>
```

---

## 16. Device Naming and `\\.\` Resolution

![File Open Path](assets/Lesson-03-file-open-path.svg)

### Quick Reference

Windows has several overlapping namespace forms for device paths:

| Form | Kernel Namespace | Example |
|---|---|---|
| `\Device\HarddiskVolume3` | Full kernel path | Direct device object name |
| `\GLOBAL??\C:` | System-wide DOS device symlink | Points to `\Device\HarddiskVolume3` |
| `\??\C:` | Per-session DOS device directory | `\Sessions\<id>\DosDevices\<LUID>\C:` with fallback to `\GLOBAL??` |
| `\\?\C:\file.txt` | Win32 — bypass path parsing | No MAX_PATH limit, no `.` / `..` resolution, no trailing space/dot stripping |
| `\\.\PhysicalDrive0` | Win32 — device namespace | Maps to `\??\PhysicalDrive0` → `\Device\Harddisk0\DR0` |

### Deep Dive

**Resolution sequence for `CreateFileW("C:\test.txt")`:**

1. **Win32 layer** (`kernelbase!CreateFileW`):  Prepends `\??\` → path becomes `\??\C:\test.txt`.
2. **Object Manager** (`ObOpenObjectByName`):
   - Parses `\??\C:` — resolves to `\Sessions\0\DosDevices\<LUID>\C:` (per-session, per-logon).
   - If not found there, falls back to `\GLOBAL??\C:`.
   - Both are symbolic links → target is `\Device\HarddiskVolume3`.
3. **`ObpParseSymbolicLink`:** Follows the symlink, repaths to `\Device\HarddiskVolume3\test.txt`.
4. **`IopParseDevice`:** Called because `\Device\HarddiskVolume3` is a DEVICE_OBJECT.
   - Allocates a `FILE_OBJECT`.
   - Sets `FILE_OBJECT->DeviceObject` = top of `HarddiskVolume3`'s stack (FltMgr or upper filter).
   - Sets `FILE_OBJECT->FileName` = `\test.txt` (remainder after device name).
   - Builds `IRP_MJ_CREATE` and calls `IoCallDriver` on the top device.
5. **Driver stack processes IRP:** FltMgr → minifilters → NTFS → volume stack.
6. **NTFS** opens the file, populates `FsContext` (FCB) and `FsContext2` (CCB).
7. **Handle returned** to user mode via `NtCreateFile` return.

**Per-session DosDevices:**
- Each logon session gets its own `\Sessions\<SessionId>\DosDevices\<LogonLUID>\` directory.
- Drive mappings (`net use Z:`) go here — they're visible only to that logon session.
- Services (Session 0, SYSTEM token) see `\GLOBAL??\` directly.

**The `\\?\` prefix:**
- Tells Win32 NOT to normalize the path (no `.` / `..` resolution, no trailing dot/space stripping, no MAX_PATH enforcement).
- Converted to `\??\` before reaching the kernel.
- Essential for long paths (> 260 chars) and for paths containing reserved names (CON, NUL, etc.).

**The `\\.\` prefix:**
- Opens the device itself, not a file on it.
- `\\.\C:` → opens the C: volume for raw access (DASD).
- `\\.\PhysicalDrive0` → raw disk access.
- Converted to `\??\` in the kernel.

---

## 17. Stack Walking from a FILE_OBJECT

Given a `FILE_OBJECT`, here's how to find the full device stack and the responsible driver:

```
FILE_OBJECT
  +0x008 DeviceObject → top-of-stack DEVICE_OBJECT (at open time)
    +0x008 DriverObject → DRIVER_OBJECT of top driver
    +0x128 DeviceObjectExtension → _DEVOBJ_EXTENSION
      .AttachedTo → next DEVICE_OBJECT DOWN the stack
        (repeat .AttachedTo until NULL = PDO at bottom)

Alternatively, walk UP from any DEVICE_OBJECT:
  +0x018 AttachedDevice → next DEVICE_OBJECT UP the stack
    (repeat until AttachedDevice == NULL = top of stack)
```

### WinDbg Commands

```
kd> !fileobj <FILE_OBJECT_addr>
// dumps FILE_OBJECT with FileName, DeviceObject, Flags, FsContext, etc.

kd> dt nt!_FILE_OBJECT <addr> DeviceObject FileName Flags FsContext FsContext2
// selective fields

kd> !devstack poi(<FILE_OBJECT_addr>+0x08)
// device stack from the FILE_OBJECT's target device

kd> !object \??\C:
// show the symbolic link target
```

---

## 18. Sample Stack: Opening `C:\test.txt`

### Complete Parse Chain

```
User mode:   CreateFileW("C:\\test.txt", GENERIC_READ, ...)
  → NtCreateFile("\??\C:\test.txt", ...)

Object Manager parse:
  \??\C:  →  symlink  →  \Device\HarddiskVolume3  (partition device)
  remainder = "\test.txt"

IopParseDevice:
  1. target = IoGetAttachedDevice(\Device\HarddiskVolume3)
     walks AttachedDevice up to top of stack → FltMgr's device
  2. Allocate FILE_OBJECT
     - FO.DeviceObject = top of stack
     - FO.FileName = "\test.txt"
  3. Allocate IRP (StackSize locations)
     - IRP.MajorFunction = IRP_MJ_CREATE
     - irpSp->FileObject = our new FILE_OBJECT
  4. IoCallDriver(topDevice, Irp)

Device stack (top → bottom):
  ┌─────────────────────┐
  │  FltMgr (filter mgr) │  ← IoCallDriver enters here
  ├─────────────────────┤
  │  Minifilter(s)       │  ← altitude-ordered callbacks
  ├─────────────────────┤
  │  NTFS (FDO)          │  ← opens MFT record, creates FCB/CCB
  ├─────────────────────┤
  │  volsnap (filter)    │  ← VSS shadow copy filter
  ├─────────────────────┤
  │  volmgr              │  ← volume manager
  ├─────────────────────┤
  │  partmgr             │  ← partition manager (reads GPT/MBR)
  ├─────────────────────┤
  │  disk.sys            │  ← class driver (SCSI/NVMe abstraction)
  ├─────────────────────┤
  │  storport / stornvme │  ← port/miniport driver (hardware)
  └─────────────────────┘

IoCompleteRequest unwinds bottom → top.

Result:
  - FILE_OBJECT.FsContext = FCB for test.txt
  - FILE_OBJECT.FsContext2 = CCB (per-handle context)
  - FILE_OBJECT.SectionObjectPointer = &FCB->SectionObjectPointers
  - Handle returned to user mode
```

---

## 19. WinDbg Inspection Commands

```
kd> !drvobj \Driver\NTFS 7
// Full DRIVER_OBJECT dump: info + device list + MajorFunction table

kd> !devobj <DEVICE_OBJECT_addr>
// DEVICE_OBJECT dump with flags, driver, attached devices

kd> !devstack <DEVICE_OBJECT_addr>
// Show the full device stack from a device

kd> !devnode 0 1
// Entire PnP device tree from root

kd> !fileobj <FILE_OBJECT_addr>
// FILE_OBJECT dump with FileName, flags, DeviceObject

kd> !object \Device
// List all named devices

kd> !object \Driver
// List all driver objects

kd> !object \??\C:
// Show symlink resolution

kd> dt nt!_DRIVER_OBJECT <addr>
kd> dt nt!_DEVICE_OBJECT <addr>
kd> dt nt!_FILE_OBJECT <addr>
kd> dt nt!_VPB poi(<DEVOBJ>+0x38)
kd> dt nt!_DEVOBJ_EXTENSION poi(<DEVOBJ>+0x128)
kd> dt nt!_FAST_IO_DISPATCH poi(<DRVOBJ>+0x50)
kd> dt nt!_DRIVER_EXTENSION poi(<DRVOBJ>+0x30)

// Check for dispatch table hooks:
kd> dps <DRVOBJ>+0x70 L1C
// dumps 28 MajorFunction pointers — verify all are in the driver's image range

// Verify FastIoDispatch isn't hooked:
kd> dps poi(<DRVOBJ>+0x50)+8 L1C
// dumps FastIo function pointers
```

---

## 20. Pitfalls

1. **Forgetting to clear `DO_DEVICE_INITIALIZING`:** The I/O Manager won't send IRPs to the device. `DriverEntry` and `AddDevice` MUST clear this flag after setup.

2. **Not saving the `IoAttachDeviceToDeviceStack` return value:** The return value is the previous top of stack — your `LowerDevice`. Without it, you can't forward IRPs. Store it in `DeviceExtension`.

3. **Not propagating flags in a filter:** `DO_BUFFERED_IO`, `DO_DIRECT_IO`, and `DO_POWER_PAGABLE` must match the device below. `IoAttachDeviceToDeviceStack` propagates automatically, but if you set them manually afterward, you can break the buffering mode chain.

4. **Opening `\\.\X:` vs `\\.\X:\`:** Without the trailing backslash, you open the volume device for raw access (DASD). With it, you open the root directory on the file system. This is a common source of bugs and security research.

5. **Assuming `FILE_OBJECT.DeviceObject` is the bottom device:** It's the TOP of the stack at the time the file was opened. Filters may have attached/detached since then. Use `IoGetRelatedDeviceObject` for the current target.

6. **Not setting `FILE_DEVICE_SECURE_OPEN`:** Without this characteristic, sub-path opens (e.g., `\Device\MyDriver\anything`) bypass the device's security descriptor. Always set it for software-only devices to prevent unauthorized access.

---

## 21. FAQ

### Q1: How does `IoGetRelatedDeviceObject(FileObject)` resolve the target?

It checks `FileObject->Vpb`. If the VPB is present and `VPB_MOUNTED` is set, it returns `FileObject->Vpb->DeviceObject` (the FS volume device), then the caller walks `AttachedDevice` to the top. If no VPB, it returns `FileObject->DeviceObject` directly (already the top at open time). This is why `IoCallDriver` always targets the top of the stack — the I/O Manager ensures IRP dispatch starts from the uppermost device.

### Q2: Can multiple FILE_OBJECTs share the same FCB?

Yes. Every `CreateFile` call on the same file creates a NEW `FILE_OBJECT` but they all share the same FCB (`FsContext`). The FCB contains the shared state (file size, valid data length, byte-range locks). Each FILE_OBJECT gets its own CCB (`FsContext2`) with per-handle state (current position, access mask, directory search context). This is why sharing semantics (read/write/delete sharing) are checked against all existing FILE_OBJECTs for the same FCB.

### Q3: What is the difference between FDO and PDO responsibilities?

**PDO (bus driver):** Hardware enumeration, resource arbitration (I/O ports, IRQs, DMA), PnP IDs, power state for the bus slot. The PDO is the bottom of the stack and handles `IRP_MN_QUERY_ID`, `IRP_MN_QUERY_CAPABILITIES`, `IRP_MN_QUERY_RESOURCES`.

**FDO (function driver):** Device-specific logic — the actual driver functionality. Handles `IRP_MJ_READ`, `IRP_MJ_WRITE`, `IRP_MJ_DEVICE_CONTROL`, etc. For PnP: handles `IRP_MN_START_DEVICE` (program hardware with assigned resources), `IRP_MN_STOP_DEVICE`, `IRP_MN_REMOVE_DEVICE`.

### Q4: Why does `StackSize` matter?

`IoAllocateIrp(StackSize, FALSE)` allocates an IRP with that many `IO_STACK_LOCATION` entries. If a filter attaches after the IRP was allocated with a smaller StackSize, the IRP doesn't have enough stack locations → `BSOD: 0x35 NO_MORE_IRP_STACK_LOCATIONS`. This is why `IoAttachDeviceToDeviceStack` increments the top device's StackSize, and why drivers must always call `IoGetAttachedDevice` to get the current top's StackSize when allocating their own IRPs.

### Q5: How do filters know their position in the stack?

They don't directly. A filter saves `ext->LowerDevice` from `IoAttachDeviceToDeviceStack`'s return value and uses it to forward IRPs. The filter doesn't know (or care) what's above it. For file system minifilters, the Filter Manager tracks altitude-ordered positions, but legacy filters only know their lower neighbor.

---

## 22. Code — QueryDosDeviceW (Drive Letter Resolution)

```cpp
#include <windows.h>
#include <stdio.h>

// Enumerate a specific drive letter's kernel device path
void QuerySingleDrive(wchar_t letter)
{
    wchar_t target[MAX_PATH];
    wchar_t drive[] = { letter, L':', L'\0' };

    // QueryDosDeviceW reads \??\<drive> symlink target
    DWORD len = QueryDosDeviceW(drive, target, MAX_PATH);
    if (len) {
        wprintf(L"  %s  ->  %s\n", drive, target);
    } else {
        wprintf(L"  %s  ->  (not mapped, error %u)\n", drive, GetLastError());
    }
}

// Enumerate ALL DOS device names (bulk listing)
void EnumerateAllDosDevices()
{
    // First call with NULL device name → returns all device names as multi-string
    DWORD bufSize = 65536;
    wchar_t* buf = (wchar_t*)malloc(bufSize * sizeof(wchar_t));
    if (!buf) return;

    DWORD len = QueryDosDeviceW(NULL, buf, bufSize);
    if (len == 0) {
        wprintf(L"QueryDosDeviceW(NULL) failed: %u\n", GetLastError());
        free(buf);
        return;
    }

    // Walk multi-string: each entry terminated by \0, whole list by \0\0
    wchar_t* p = buf;
    int count = 0;
    while (*p) {
        wchar_t target[MAX_PATH];
        DWORD tlen = QueryDosDeviceW(p, target, MAX_PATH);
        if (tlen) {
            wprintf(L"  %-30s -> %s\n", p, target);
        }
        p += wcslen(p) + 1;
        count++;
    }
    wprintf(L"\nTotal DOS devices: %d\n", count);

    free(buf);
}

int wmain()
{
    wprintf(L"=== Drive Letter Resolution ===\n");
    for (wchar_t c = L'A'; c <= L'Z'; c++) {
        wchar_t target[MAX_PATH];
        wchar_t drive[] = { c, L':', L'\0' };
        if (QueryDosDeviceW(drive, target, MAX_PATH)) {
            wprintf(L"  %s  ->  %s\n", drive, target);
        }
    }

    wprintf(L"\n=== All DOS Devices (first 50) ===\n");
    wchar_t* buf = (wchar_t*)malloc(65536 * sizeof(wchar_t));
    if (buf) {
        DWORD len = QueryDosDeviceW(NULL, buf, 65536);
        if (len) {
            wchar_t* p = buf;
            int count = 0;
            while (*p && count < 50) {
                wchar_t target[MAX_PATH];
                if (QueryDosDeviceW(p, target, MAX_PATH)) {
                    wprintf(L"  %-30s -> %s\n", p, target);
                }
                p += wcslen(p) + 1;
                count++;
            }
        }
        free(buf);
    }
    return 0;
}
```

---

## 23. Extra Code — Kernel MajorFunction Hook Detector

```cpp
#include <ntddk.h>

// Walk all loaded drivers and check if MajorFunction pointers
// fall outside the driver's own image range (potential hook)
void DetectDispatchHooks(PDRIVER_OBJECT SelfDriver)
{
    // Get the module list from DriverSection
    PLDR_DATA_TABLE_ENTRY selfEntry = (PLDR_DATA_TABLE_ENTRY)SelfDriver->DriverSection;
    PLIST_ENTRY head = &selfEntry->InLoadOrderLinks;
    PLIST_ENTRY entry = head->Flink;

    while (entry != head) {
        PLDR_DATA_TABLE_ENTRY mod = CONTAINING_RECORD(entry, LDR_DATA_TABLE_ENTRY, InLoadOrderLinks);
        PDRIVER_OBJECT drvObj = NULL; // would need ObReferenceObjectByName to get this

        // For each driver: check MajorFunction[i] is within DriverStart..DriverStart+DriverSize
        // If outside → potential hook
        // Real implementation uses ObReferenceObjectByName(\Driver\<name>)
        // then walks MajorFunction[0..27]

        entry = entry->Flink;
    }
}

// Simplified per-driver check
BOOLEAN IsDispatchHooked(PDRIVER_OBJECT TargetDriver)
{
    ULONG_PTR start = (ULONG_PTR)TargetDriver->DriverStart;
    ULONG_PTR end   = start + TargetDriver->DriverSize;

    for (int i = 0; i < IRP_MJ_MAXIMUM_FUNCTION + 1; i++) {
        ULONG_PTR fn = (ULONG_PTR)TargetDriver->MajorFunction[i];
        if (fn < start || fn >= end) {
            // Dispatch pointer outside driver image → hooked or forwarded
            // Note: unhandled slots point to nt!IopInvalidDeviceRequest (in ntoskrnl)
            // Filter those out by checking if fn is in ntoskrnl range
            return TRUE;
        }
    }
    return FALSE;
}
```

---

## 24. Extra Code — Enumerate Device Stack from User Mode

```cpp
#include <windows.h>
#include <setupapi.h>
#include <cfgmgr32.h>
#include <stdio.h>
#pragma comment(lib, "setupapi.lib")

// Use CM_Get_DevNode to walk device tree from user mode
void EnumDeviceTree()
{
    DEVINST rootDev;
    CONFIGRET cr = CM_Locate_DevNodeW(&rootDev, NULL, CM_LOCATE_DEVNODE_NORMAL);
    if (cr != CR_SUCCESS) return;

    // Recursive walk would use CM_Get_Child / CM_Get_Sibling
    DEVINST child;
    cr = CM_Get_Child(&child, rootDev, 0);
    while (cr == CR_SUCCESS) {
        wchar_t devId[256];
        CM_Get_Device_IDW(child, devId, 256, 0);
        wprintf(L"Device: %s\n", devId);

        DEVINST sibling;
        cr = CM_Get_Sibling(&sibling, child, 0);
        child = sibling;
    }
}
```
