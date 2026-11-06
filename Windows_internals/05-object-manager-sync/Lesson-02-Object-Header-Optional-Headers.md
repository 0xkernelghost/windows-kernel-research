# Lesson 02 — _OBJECT_HEADER and Optional Headers

> **Goal**: Know the layout of every kernel object — header, optional headers, body — and how to navigate between them.

![Object Header Layout](assets/Lesson-02-object-header.svg)
![Header Layout and InfoMask Detail](assets/Lesson-02-header-layout-infomask.svg)
![Refcount Lifecycle and Security](assets/Lesson-02-refcount-security.svg)

---

## 1 — Object Header Layout

**Quick**: Every kernel object in memory is laid out as: optional headers (variable, selected by InfoMask) → `_OBJECT_HEADER` (fixed 0x30 bytes on x64) → Object Body (type-specific). A HANDLE always points to the Body, not the header. Optional headers come *before* the main header in memory (negative offsets from the header).

**Deep Dive**:

Memory layout from lowest to highest address:

```
[ Optional Headers (variable, present per InfoMask) ]
   ↓ in this order, from lowest to highest offset:
   PaddingInfo        (InfoMask bit 7 = 0x80)
   AuditInfo          (InfoMask bit 5 = 0x20)
   HandleInfo         (InfoMask bit 2 = 0x04)
   QuotaInfo          (InfoMask bit 3 = 0x08)
   ProcessInfo        (InfoMask bit 4 = 0x10)
   NameInfo           (InfoMask bit 1 = 0x02)
   CreatorInfo        (InfoMask bit 0 = 0x01)
[ _OBJECT_HEADER      (always 0x30 bytes on x64) ]
[ Object Body          (type-specific)            ]
   ← HANDLE points here
```

The critical insight is that optional headers sit *before* the `_OBJECT_HEADER`, so the distance from body to header is always exactly `0x30` regardless of which optional headers exist. The macro `OBJECT_TO_OBJECT_HEADER(body)` simply subtracts `0x30` from the body pointer. To reach optional headers, you walk backwards from the main header by summing sizes of headers whose InfoMask bits are set.

---

## 2 — _OBJECT_HEADER (Win 11 23H2 x64)

**Quick**: The fixed-size 0x30-byte structure that precedes every object body. Contains reference counts, encoded type index, InfoMask bitmap for optional headers, security descriptor, and creation info pointer. Body always starts at offset +0x30.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | PointerCount | LONG_PTR | Kernel pointer references + handle count |
| +0x08 | HandleCount | LONG_PTR | Open handle count only |
| +0x10 | Lock | EX_PUSH_LOCK | Per-object lock |
| +0x18 | TypeIndex | UCHAR | XOR-encoded type index (cookie-protected since RS1) |
| +0x19 | TraceFlags | UCHAR | Object reference tracing flags |
| +0x1A | InfoMask | UCHAR | Bitmap selecting which optional headers exist |
| +0x1B | Flags | UCHAR | OB_FLAG_* bits (kernel object, new object, etc.) |
| +0x20 | ObjectCreateInfo / Name | Union (PVOID) | Creation parameters or name pointer |
| +0x28 | SecurityDescriptor | PVOID | Self-relative SD (low 4 bits used as flags) |
| +0x30 | Body | — | Object body starts here ← HANDLE points here |

```
OBJECT_TO_OBJECT_HEADER(body) macro:
  (POBJECT_HEADER)((PUCHAR)body - 0x30)
```

The `ObjectCreateInfo` union at +0x20 holds a pointer to `_OBJECT_CREATE_INFORMATION` during creation, then may be repurposed for the name pointer after the object is fully constructed. The `SecurityDescriptor` at +0x28 uses its low bits as flags (pointer alignment guarantees these are zero in the actual address), so you mask off the low 4 bits to get the real SD address.

---

## 3 — TypeIndex Obfuscation

**Quick**: Since Win 10 1607, `TypeIndex` at +0x18 is XOR-encoded with `nt!ObHeaderCookie` (random per-boot byte) and the high byte of the header address. This prevents trivial type-confusion exploits that overwrite TypeIndex with a constant byte.

**Deep Dive**:

```c
// Decoding TypeIndex (Win 10 1607+)
UCHAR realTypeIndex = ObjectHeader.TypeIndex
    ^ ObHeaderCookie
    ^ ((UCHAR)((ULONG_PTR)ObjectHeader >> 8));

// ObTypeIndexTable[realTypeIndex] → _OBJECT_TYPE *
```

The cookie is a single byte generated at boot in `ObInitSystem` — `KeQueryPerformanceCounter` mixed with `KeTickCount`, stored in non-paged read-only memory. Because the second XOR operand mixes in `(headerAddr >> 8)`, two objects of the same true type at different pool addresses carry different encoded TypeIndex bytes. This defeats pool-spray attacks that copy a known-good byte across objects.

The mitigation is defence-in-depth: an attacker with arbitrary-read can leak `ObHeaderCookie` from `.data`, but blind one-byte overwrite primitives become non-trivial. Index 0 is reserved (NULL slot in `ObTypeIndexTable`) — `!object` prints "(invalid TypeIndex)" when it resolves to 0.

---

## 4 — InfoMask Bits

**Quick**: The byte at +0x1A is a bitmap indicating which optional sub-headers are present before the `_OBJECT_HEADER`. Each bit corresponds to a specific optional header structure.

**Deep Dive**:

| Bit | Mask | Optional Header |
|-----|------|-----------------|
| 0 | 0x01 | `_OBJECT_HEADER_CREATOR_INFO` |
| 1 | 0x02 | `_OBJECT_HEADER_NAME_INFO` |
| 2 | 0x04 | `_OBJECT_HEADER_HANDLE_INFO` |
| 3 | 0x08 | `_OBJECT_HEADER_QUOTA_INFO` |
| 4 | 0x10 | `_OBJECT_HEADER_PROCESS_INFO` |
| 5 | 0x20 | `_OBJECT_HEADER_AUDIT_INFO` |
| 6 | 0x40 | `_OBJECT_HEADER_EXTENDED_INFO` |
| 7 | 0x80 | `_OBJECT_HEADER_PADDING_INFO` |

To find an optional header given InfoMask, walk backwards from `_OBJECT_HEADER` summing sizes of headers whose bits are set. The kernel uses a pre-computed 256-entry lookup table `ObpInfoMaskToOffset` to avoid branchy code on every access — the table fits in a single cache line (256 bytes) and is treated as read-only in PG/HVCI builds.

---

## 5 — _OBJECT_HEADER_NAME_INFO

**Quick**: Present when the object has a name (OBJ_PERMANENT or non-anonymous). Contains a pointer to the parent `_OBJECT_DIRECTORY` and the object's `UNICODE_STRING` name.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | Directory | `_OBJECT_DIRECTORY *` | Parent directory containing this object |
| +0x08 | Name | UNICODE_STRING | Object's name within the directory |
| +0x18 | ReferenceCount | LONG | Name-specific reference count |

This header is present whenever the object was inserted into the namespace. The `Directory` pointer lets you walk back up the namespace tree. The `Name` is the leaf name only (e.g., "MyMutex"), not the full path. The `ReferenceCount` tracks references to the name itself, separate from the object's main PointerCount.

---

## 6 — _OBJECT_HEADER_HANDLE_INFO

**Quick**: Tracks which processes hold handles to this object. Used for debugging and handle auditing. Present when `MaintainHandleCount = TRUE` in the type initializer.

**Deep Dive**:

Contains either an inline `_OBJECT_HANDLE_COUNT_ENTRY` (when only one process holds handles) or a pointer to an out-of-line `_OBJECT_HANDLE_COUNT_DATABASE` (when multiple processes share handles). Typical for Process, Thread, and Token types. Size: 0x10 on x64.

---

## 7 — _OBJECT_HEADER_QUOTA_INFO

**Quick**: Charges pool quota to the creating process. Present when the object consumes pool memory on behalf of a user-mode process.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | PagedPoolCharge | ULONG | Paged pool bytes charged |
| +0x04 | NonPagedPoolCharge | ULONG | Non-paged pool bytes charged |
| +0x08 | SecurityDescriptorCharge | ULONG | SD pool charge |
| +0x0C | Reserved | ULONG | — |
| +0x10 | SecurityDescriptorQuotaBlock | `_EPROCESS_QUOTA_BLOCK *` | Process quota block |
| +0x18 | Reserved2 | ULONGLONG | — |

Size: 0x20. When the process is destroyed, its quota block walks all objects with matching `SecurityDescriptorQuotaBlock` and refunds the charges. Cross-process handle inheritance complicates this: the inheriting process inherits the charge, not the originating process.

---

## 8 — _OBJECT_HEADER_CREATOR_INFO

**Quick**: Records which process created the object. Present when `MaintainTypeList = TRUE` in the type's `OBJECT_TYPE_INITIALIZER`. The Process type sets this flag, which is why `!objects 'Proc'` works.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | TypeList | LIST_ENTRY | Links all instances of this type (→ `_OBJECT_TYPE.TypeList`) |
| +0x10 | CreatorUniqueProcess | HANDLE | PID of creating process |
| +0x18 | CreatorBackTraceIndex | USHORT | Debug backtrace index |
| +0x1A | Reserved | USHORT | — |

Size: 0x20. The `TypeList` doubly-linked list threads through all objects of the same type, enabling `!objects <tag>` enumeration. Most types don't set `MaintainTypeList`, so `!objects 'File'` typically returns nothing even though thousands of file objects exist.

---

## 9 — _OBJECT_HEADER_PROCESS_INFO

**Quick**: Marks the object as exclusive to a single process. Present when created with `OBJ_EXCLUSIVE` — only the `ExclusiveProcess` can open new handles.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | ExclusiveProcess | `_EPROCESS *` | Only this process can open handles |
| +0x08 | Reserved | ULONGLONG | — |

Size: 0x10. Used for per-process Section objects in legacy COM scenarios. If any other process attempts to open a handle, the object manager returns `STATUS_ACCESS_DENIED` regardless of DACL permissions.

---

## 10 — _OBJECT_TYPE

**Quick**: The metaclass structure registered via `ObCreateObjectType`. Each type (Process, File, Event, etc.) has exactly one `_OBJECT_TYPE` instance. Contains the type name, function pointers (Open/Close/Delete/Parse procedures), pool tag, and callback list.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | TypeList | LIST_ENTRY | All instances of this type (if MaintainTypeList) |
| +0x10 | Name | UNICODE_STRING | "Process", "File", "Event", etc. |
| +0x20 | DefaultObject | PVOID | Default object for signaling |
| +0x28 | Index | UCHAR | The TypeIndex value |
| +0x2C | TotalNumberOfObjects | ULONG | Live instance count |
| +0x30 | TotalNumberOfHandles | ULONG | Total open handles to all instances |
| +0x40 | TypeInfo | `OBJECT_TYPE_INITIALIZER` | Function pointers and attributes |
| +0xB8 | TypeLock | EX_PUSH_LOCK | Serializes type operations |
| +0xC0 | Key | ULONG | 4-char pool tag ("Proc", "File", etc.) |
| +0xC8 | CallbackList | LIST_ENTRY | ObRegisterCallbacks chain |

**TypeInfo (OBJECT_TYPE_INITIALIZER) function pointers**:

| Procedure | Called When |
|-----------|------------|
| OpenProcedure | New handle to this object is created |
| CloseProcedure | Handle to this object is closed |
| DeleteProcedure | Last reference dropped → cleanup |
| ParseProcedure | Name resolution traverses through this object (e.g., filesystem paths) |
| SecurityProcedure | Security check on the object |
| QueryNameProcedure | Object name is queried |
| OkayToCloseProcedure | Pre-close validation check |
| DumpProcedure | Debug dump |

Other fields in TypeInfo: `InvalidAttributes`, `GenericMapping`, `ValidAccessMask`, `RetainAccess`, `PoolType`, `DefaultPagedPoolCharge`, `DefaultNonPagedPoolCharge`.

---

## 11 — Walking from Handle to Body

**Quick**: `ObReferenceObjectByHandle` resolves a HANDLE to a body pointer. It looks up the handle in the caller's handle table, validates type and access, increments PointerCount, and returns the body address.

**Deep Dive**:

```c
// Kernel driver: resolve handle to object body
HANDLE h = ...;
PVOID body;
NTSTATUS s = ObReferenceObjectByHandle(
    h,                    // handle to resolve
    FILE_READ_DATA,       // desired access
    *IoFileObjectType,    // expected type (NULL = any)
    KernelMode,           // access mode
    &body,                // receives body pointer
    NULL                  // optional handle info
);
// body now points to the object body, PointerCount incremented
// ... use body ...
ObDereferenceObject(body);  // release the reference
```

**ObReferenceObjectByHandle steps**:
1. Look up handle in caller's handle table (or kernel handle table if OBJ_KERNEL_HANDLE)
2. Validate type (if non-NULL TypeObject parameter — NULL disables check, historically a CVE source)
3. Validate GrantedAccess against requested access mask
4. Increment PointerCount atomically
5. Return body pointer

---

## 12 — Inspecting with WinDbg

**Quick**: Use `!object` for formatted output, `dt nt!_OBJECT_HEADER` with `-0x30` from body for raw fields, `!objects <tag>` for all instances of a type.

**Deep Dive**:

```
0: kd> !object 0x<body_addr>
    // Formatted: type, name, refs, handles, SD

0: kd> dt nt!_OBJECT_HEADER (0x<body_addr> - 0x30)
    // Raw header fields with offsets

0: kd> dt nt!_OBJECT_TYPE (nt!ObTypeIndexTable[realTypeIndex])
    // Type metadata: name, procedures, pool tag

0: kd> !objects 'Proc'
    // All process objects (requires MaintainTypeList = TRUE)
```

The `-0x30` offset is the key: body address minus 0x30 always gives the `_OBJECT_HEADER` address. For type lookup, you must decode `TypeIndex` first (XOR with cookie and address byte) to get the real index into `ObTypeIndexTable`.

---

## 13 — Header Offset Retrieval

**Quick**: `OBJECT_TO_OBJECT_HEADER(body)` is defined as `CONTAINING_RECORD(o, OBJECT_HEADER, Body)` which expands to `(POBJECT_HEADER)((PCHAR)(o) - 0x30)`. For optional sub-headers, kernel helpers `OBP_GET_NAME_INFO` and `OBP_GET_CREATOR_INFO` use the pre-computed `ObpInfoMaskToOffset` table.

**Deep Dive**:

The macro in ntifs.h:

```c
#define OBJECT_TO_OBJECT_HEADER(o) \
    CONTAINING_RECORD((o), OBJECT_HEADER, Body)
// On x64 expands to: (POBJECT_HEADER)((PCHAR)(o) - 0x30)
// Always 0x30 — independent of which optional headers are present
```

Kernel helpers for navigating to optional sub-headers:

```c
// Get NameInfo from header (kernel internal — not exported)
PVOID
OBP_GET_NAME_INFO(POBJECT_HEADER Header)
{
    // Check if NameInfo bit (bit 1) is set in InfoMask
    if (!(Header->InfoMask & OB_INFOMASK_NAME_INFO)) return NULL;
    // Walk backwards using pre-computed offset table
    // Mask 0x03 = bits below and including bit 1
    return (PCHAR)Header - ObpInfoMaskToOffset[Header->InfoMask & 0x03];
}

// Get CreatorInfo from header (kernel internal)
PVOID
OBP_GET_CREATOR_INFO(POBJECT_HEADER Header)
{
    // Check if CreatorInfo bit (bit 0) is set
    if (!(Header->InfoMask & OB_INFOMASK_CREATOR_INFO)) return NULL;
    // Mask 0x01 = only bit 0
    return (PCHAR)Header - ObpInfoMaskToOffset[Header->InfoMask & 0x01];
}
```

`ObpInfoMaskToOffset` is a 256-entry lookup table where index `i` gives the cumulative byte offset of all sub-headers preceding the bit selected by mask `i`. Pre-computed once at boot, fits in a single cache line (256 bytes), treated as read-only under PG/HVCI.

In practice, the simplest way to reach NameInfo from WinDbg is:

```
dx -r1 ((nt!_OBJECT_HEADER*)<addr>)->NameInfo
```

This uses the engine extension to perform the table lookup automatically.

---

## 14 — Refcount Split: PointerCount vs HandleCount

**Quick**: `_OBJECT_HEADER` has two reference counts. PointerCount = all references (kernel pointers + handles). HandleCount = open handles only. PointerCount ≥ HandleCount always. HandleCount → 0 triggers CloseProcedure; PointerCount → 0 triggers DeleteProcedure and pool free.

**Deep Dive**:

| Field | Incremented By | Decremented By | Reaches Zero When |
|-------|---------------|----------------|-------------------|
| PointerCount | ObReferenceObject, every handle creation, kernel pointer refs | ObDereferenceObject | No more references — object destroyed |
| HandleCount | ObpCreateHandle only | ObCloseHandle only | No handles open — handle cleanup (CloseProcedure) |

When `ObpCreateHandle` succeeds: **both** PointerCount += 1 and HandleCount += 1.
When `ObCloseHandle` runs: **both** drop by 1.

So `PointerCount - HandleCount` ≈ number of bare kernel references (drivers holding `ObReferenceObject`'d pointers).

**Temporal separation**: When HandleCount reaches zero, the type's `CloseProcedure` runs (e.g., flush file locks, signal state). When PointerCount reaches zero, `DeleteProcedure` runs and the pool block is freed. These can be separated in time: a driver holding an `ObReferenceObject`'d pointer keeps the object alive (PointerCount > 0) even after every user handle has been closed (HandleCount = 0).

**Driver-mediated pinning**: A minifilter pins a `_FILE_OBJECT` across an IRP completion by referencing it, knowing the user-mode caller may close the handle before the filter is done. Without the refcount split, every `CloseHandle` would race with kernel cleanup.

---

## 15 — TypeIndex Obfuscation: The Exact Algorithm

**Quick**: `ObpDecodeTypeIndex` XORs three values: the encoded byte at +0x18, the boot-time `ObHeaderCookie`, and `(headerAddr >> 8) & 0xFF`. `ObpEncodeTypeIndex` does the inverse. This defeats pool-spray and blind-write attacks.

**Deep Dive**:

```c
// Decoding: encoded TypeIndex → real index into ObTypeIndexTable
UCHAR
ObpDecodeTypeIndex(POBJECT_HEADER Header)
{
    UCHAR encoded  = Header->TypeIndex;           // +0x18 raw byte
    UCHAR addrByte = (UCHAR)(((ULONG_PTR)Header) >> 8); // address-dependent
    return encoded ^ ObHeaderCookie ^ addrByte;   // XOR all three
}
```

```c
// Encoding: real TypeIndex → encoded byte for storage
VOID
ObpEncodeTypeIndex(POBJECT_HEADER Header, UCHAR Real)
{
    UCHAR addrByte = (UCHAR)(((ULONG_PTR)Header) >> 8);
    Header->TypeIndex = Real ^ ObHeaderCookie ^ addrByte;
}
```

**ObHeaderCookie initialization**: Generated in `ObInitSystem` by reading `KeQueryPerformanceCounter`, mixing with `KeTickCount`, truncating to one byte. Stored in `.data` of ntoskrnl.exe.

**Two attack patterns defeated**:

1. **Pool spray with constant TypeIndex** (pre-1607): Attacker shapes pool to land controlled buffer adjacent to victim object, overwrites victim's TypeIndex with constant byte (e.g., 0x07 for Process). Kernel treats arbitrary object as process → `PsGetCurrentProcess` from arbitrary handle.

2. **Blind one-byte write**: A constant-by-overwrite gadget (write-what-where downgrade) can't predict the correct encoded byte without knowing target address and cookie.

**Remaining attack surface**: Attacker with arbitrary-read leaks `ObHeaderCookie` from `nt!.data` + target address from pointer disclosure → computes correct XOR. Raises bar from "drop a byte and pwn" to "leak two values and compute". Combined with CFG + Process Mitigation Policies for layered defense.

**ObTypeIndexTable layout**:
- Index 0: NULL (reserved — invalid TypeIndex sentinel)
- Index 1: `_OBJECT_TYPE` itself (metaclass — types are objects of type Type)
- Index 2+: Registered types in `ObCreateObjectType` order

---

## 16 — Object Header Sub-Info Bitmask: Detail

**Quick**: InfoMask at +0x1A encodes presence of optional sub-headers. Bits map to headers with specific sizes. Sub-headers are laid out in bit order from lowest offset (bit 0 = CreatorInfo at front of allocation) to highest. Walking back from the main header, the first encountered (closest) is the highest set bit.

**Deep Dive**:

| Bit | Mask | Header | Size (x64) |
|-----|------|--------|------------|
| 0 | 0x01 | `_OBJECT_HEADER_CREATOR_INFO` | 0x20 |
| 1 | 0x02 | `_OBJECT_HEADER_NAME_INFO` | 0x20 |
| 2 | 0x04 | `_OBJECT_HEADER_HANDLE_INFO` | 0x10 |
| 3 | 0x08 | `_OBJECT_HEADER_QUOTA_INFO` | 0x20 |
| 4 | 0x10 | `_OBJECT_HEADER_PROCESS_INFO` | 0x10 |
| 5 | 0x20 | `_OBJECT_HEADER_AUDIT_INFO` | 0x10 (Win10+) |
| 6 | 0x40 | `_OBJECT_HEADER_EXTENDED_INFO` | varies |
| 7 | 0x80 | `_OBJECT_HEADER_PADDING_INFO` | 0x10 |

**Memory ordering**: CreatorInfo (bit 0) is at the very front of the allocation (furthest from header). Walking back from the main header at H, the first encountered (closest to H) is the highest set bit; the last encountered (furthest from H) is the lowest set bit. This counterintuitive arrangement falls out of how `ObpAllocateObject` computes offsets — it adds sizes in bit-set order to a running total.

**Address calculation example**:

```c
// Want NameInfo (bit 1) when InfoMask = 0x07 (CreatorInfo + NameInfo + HandleInfo)
// "Everything below bit 1" = bit 0 only → mask 0x01
ULONG offset = ObpInfoMaskToOffset[0x07 & ((1 << 1) - 1)]   // = ObpInfoMaskToOffset[0x01]
               + sizeof(_OBJECT_HEADER_NAME_INFO);           // + 0x20
PVOID nameInfo = (PCHAR)Header - offset;
```

In practice the kernel keeps a per-bit table to avoid this arithmetic; the principle is the same. The `ObpInfoMaskToOffset[mask]` returns the total size of all sub-headers selected by `mask`.

---

## 17 — _OBJECT_HEADER_CREATOR_INFO (Deep Dive)

**Quick**: Records creator PID and links into the type's instance list. Size 0x20. Present when `MaintainTypeList = TRUE`.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | TypeList | LIST_ENTRY | Links to `_OBJECT_TYPE.TypeList` (all instances) |
| +0x10 | CreatorUniqueProcess | HANDLE | PID of process that created the object |
| +0x18 | CreatorBackTraceIndex | USHORT | Debug backtrace index |
| +0x1A | Reserved | USHORT | — |

Always present when `MaintainTypeList = TRUE` in the type's `OBJECT_TYPE_INITIALIZER`. The Process type sets this flag, which is why `!objects 'Proc'` works but `!objects 'File'` typically doesn't — File type has `MaintainTypeList = FALSE`. The `TypeList` doubly-linked list is the backbone of `!objects` enumeration.

---

## 18 — _OBJECT_HEADER_QUOTA_INFO (Deep Dive)

**Quick**: Charges pool memory against a process's quota. Size 0x20. Present for kernel objects created on behalf of user-mode processes.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | PagedPoolCharge | ULONG | Paged pool bytes charged to process |
| +0x04 | NonPagedPoolCharge | ULONG | Non-paged pool bytes charged |
| +0x08 | SecurityDescriptorCharge | ULONG | SD pool charge |
| +0x0C | Reserved | ULONG | — |
| +0x10 | SecurityDescriptorQuotaBlock | `_EPROCESS_QUOTA_BLOCK *` | Points to owning process's quota block |
| +0x18 | Reserved2 | ULONGLONG | — |

When the owning process is destroyed, its quota block walks all objects with matching `SecurityDescriptorQuotaBlock` and refunds charges. Cross-process handle inheritance complicates this: the inheriting process takes over the charge.

---

## 19 — _OBJECT_HEADER_HANDLE_INFO (Deep Dive)

**Quick**: Tracks handle holders for debugging. A union: inline single entry or out-of-line database for multi-process. Size 0x10.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | SingleEntry | `_OBJECT_HANDLE_COUNT_ENTRY` | Process + count (inline, one process) |
| — or — | | | |
| +0x00 | HandleCountDataBase | `_OBJECT_HANDLE_COUNT_DATABASE *` | Multi-process array (out-of-line) |

A union: when only one process holds handles, the entry is inlined for efficiency. When multiple processes share the object, the kernel allocates an out-of-line array. Enabled when `MaintainHandleCount = TRUE` in the type initializer — typical for Process, Thread, Token types.

---

## 20 — _OBJECT_HEADER_PROCESS_INFO (Deep Dive)

**Quick**: Marks object as exclusive to one process (OBJ_EXCLUSIVE). Size 0x10.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | ExclusiveProcess | `_EPROCESS *` | Only this process can open handles |
| +0x08 | Reserved | ULONGLONG | — |

Present when the object was created with `OBJ_EXCLUSIVE`. Any other process attempting `NtOpenXxx` on this object gets `STATUS_ACCESS_DENIED` regardless of DACL. Used for per-process Section objects in legacy COM scenarios.

---

## 21 — Practical Implications

**Quick**: TypeIndex XOR stops trivial type confusion. Pool tag scanning finds unlinked objects. Refcount leaks cause kernel pool leaks. CFG bypass possible via forged type initializer function pointers.

**Deep Dive**:

1. **Type confusion exploit**: Pre-Win 10 1607, overwriting TypeIndex tricks the Object Manager into treating an object as a different type. Cookie XOR mitigates but does not eliminate (arbitrary-read + address disclosure still works).

2. **Object scanning**: Even if a process is unlinked from `ActiveProcessLinks` (rootkit technique), its `_OBJECT_HEADER` still exists in pool — pool tag scan (`!poolfind 'Proc'`) finds it. The header and body are a single allocation, so the pool tag survives unlinking.

3. **Reference leaks**: Each `ObReferenceObject` without matching `ObDereferenceObject` keeps the object alive forever → kernel pool leak. Detectable via rising PointerCount with stable HandleCount.

4. **CFG bypass via type confusion**: A successful type spoof redirects indirect calls through forged `OBJECT_TYPE_INITIALIZER` function pointers — CFG checks the call site but not the indirect target's type identity.

5. **PointerCount overflow**: Theoretical — would require ~2^63 references. Not exploited in practice but `__int128` PointerCount has been proposed for hardened kernel builds.

6. **PointerCount == 0 ≠ freed**: Between PointerCount → 0 and `ExFreePool` returning, the object lives in `ObpDeferredObjectDeletionList`. Pool tags persist a bit longer than the object is "alive".

---

## 22 — Code: list_types.cpp

**Quick**: User-mode program that calls `NtQueryObject(NULL, ObjectTypesInformation, ...)` to enumerate every registered object type. Prints TypeIndex, name, live instance count, and handle count. Demonstrates the pointer-alignment dance between successive records.

**Deep Dive**:

```cpp
// cl /std:c++17 list_types.cpp ntdll.lib
// Enumerates all registered object types via NtQueryObject
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef struct _OBJECT_TYPE_INFORMATION_V2 {
    UNICODE_STRING TypeName;           // type name ("Process", "File", ...)
    ULONG TotalNumberOfObjects;        // live instance count
    ULONG TotalNumberOfHandles;        // total open handles across all instances
    ULONG TotalPagedPoolUsage;         // paged pool consumed by all instances
    ULONG TotalNonPagedPoolUsage;      // non-paged pool consumed
    ULONG TotalNamePoolUsage;          // pool used for object names
    ULONG TotalHandleTableUsage;       // pool used for handle tracking
    ULONG HighWaterNumberOfObjects;    // peak instance count since boot
    ULONG HighWaterNumberOfHandles;    // peak handle count
    ULONG HighWaterPagedPoolUsage;     // peak paged pool
    ULONG HighWaterNonPagedPoolUsage;  // peak non-paged pool
    ULONG HighWaterNameTableUsage;     // peak name pool
    ULONG HighWaterHandleTableUsage;   // peak handle table pool
    ULONG InvalidAttributes;           // OBJ_* flags not valid for this type
    GENERIC_MAPPING GenericMapping;    // maps GENERIC_READ/WRITE/EXECUTE/ALL
    ULONG ValidAccessMask;             // all valid access bits for this type
    BOOLEAN SecurityRequired;          // object must have an SD
    BOOLEAN MaintainHandleCount;       // HandleInfo header present
    UCHAR TypeIndex;                   // decoded index (no cookie XOR needed)
    CHAR  ReservedByte;
    ULONG PoolType;                    // paged or non-paged
    ULONG DefaultPagedPoolCharge;      // default paged pool charge
    ULONG DefaultNonPagedPoolCharge;   // default non-paged pool charge
} OBJECT_TYPE_INFORMATION_V2;

typedef struct { ULONG NumberOfTypes; } OBJECT_TYPES_INFORMATION;

#define ObjectTypesInformation 3  // information class for all-types query

int main() {
    ULONG sz = 0x10000;  // initial buffer 64 KB
    auto buf = (PUCHAR)malloc(sz);

    // NULL handle = system-wide query; class 3 = ObjectTypesInformation
    NTSTATUS s = NtQueryObject(nullptr,
        (OBJECT_INFORMATION_CLASS)ObjectTypesInformation, buf, sz, &sz);
    if (s < 0) { printf("status=%08x need=%lu\n", s, sz); return 1; }

    auto* hdr = (OBJECT_TYPES_INFORMATION*)buf;

    // First record starts after the header, pointer-aligned
    auto* t = (OBJECT_TYPE_INFORMATION_V2*)((PUCHAR)hdr +
              ((sizeof(*hdr) + sizeof(PVOID) - 1) & ~(sizeof(PVOID) - 1)));

    for (ULONG i = 0; i < hdr->NumberOfTypes; ++i) {
        // Print: index, name (padded), live objects, open handles
        wprintf(L"%3u  %-24.*s  obj=%lu  hnd=%lu\n",
                t->TypeIndex,
                t->TypeName.Length / 2, t->TypeName.Buffer,
                t->TotalNumberOfObjects, t->TotalNumberOfHandles);

        // Advance to next record: skip struct + string buffer, then align
        PUCHAR p = (PUCHAR)t + sizeof(*t) + t->TypeName.MaximumLength;
        p = (PUCHAR)(((ULONG_PTR)p + sizeof(PVOID) - 1) & ~(sizeof(PVOID) - 1));
        t = (OBJECT_TYPE_INFORMATION_V2*)p;
    }
}
```

**Key observations**:
- The pointer-alignment dance between successive records is mandatory — the kernel packs records with `sizeof(PVOID)` alignment relative to buffer start. Skipping it lands mid-string by the third entry.
- `TypeIndex` here is the decoded index (no cookie XOR needed) because the kernel already resolved it.
- `TotalNumberOfObjects` for File typically exceeds Process by 2–3 orders of magnitude — file objects are short-lived per I/O, processes are long-lived. This asymmetry shaped the per-type pool quota defaults.

---

## 23 — Code: nt_create_mutant.cpp

**Quick**: Bypasses `kernel32!CreateMutexW` to call `NtCreateMutant` directly, demonstrating raw syscall surface with `OBJ_OPENIF`, custom DACL, and `NtQueryObject` for header inspection. Shows the difference between open-or-create semantics.

**Deep Dive**:

```cpp
// cl /std:c++17 nt_create_mutant.cpp ntdll.lib
// Direct NtCreateMutant — exercises raw syscall with custom DACL and OBJ_OPENIF
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

// Forward-declare the native syscall (not in standard headers)
extern "C" NTSTATUS NTAPI NtCreateMutant(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES, BOOLEAN InitialOwner);

#define MUTANT_ALL_ACCESS 0x1F0001

int wmain() {
    // --- Build a custom DACL allowing only the current user MUTANT_ALL_ACCESS ---
    SECURITY_DESCRIPTOR sd;
    InitializeSecurityDescriptor(&sd, SECURITY_DESCRIPTOR_REVISION);

    HANDLE token;
    OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &token);

    DWORD len = 0;
    GetTokenInformation(token, TokenUser, NULL, 0, &len);  // get required size
    auto* tu = (PTOKEN_USER)malloc(len);
    GetTokenInformation(token, TokenUser, tu, len, &len);   // get current user SID

    // Compute ACL size: header + one ACE + SID (minus the SidStart DWORD in ACE)
    ULONG aclSize = sizeof(ACL) + sizeof(ACCESS_ALLOWED_ACE)
                  + GetLengthSid(tu->User.Sid) - sizeof(DWORD);
    auto* dacl = (PACL)calloc(1, aclSize);
    InitializeAcl(dacl, aclSize, ACL_REVISION);
    AddAccessAllowedAce(dacl, ACL_REVISION, MUTANT_ALL_ACCESS, tu->User.Sid);
    SetSecurityDescriptorDacl(&sd, TRUE, dacl, FALSE);

    // --- Set up OBJECT_ATTRIBUTES with native path + flags ---
    UNICODE_STRING name;
    RtlInitUnicodeString(&name, L"\\Sessions\\1\\BaseNamedObjects\\nt_mutant_demo");

    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &name,
        OBJ_OPENIF | OBJ_CASE_INSENSITIVE,   // open-or-create + case insensitive
        nullptr,                               // no root directory
        &sd);                                  // custom security descriptor

    // --- Call the raw syscall ---
    HANDLE h;
    NTSTATUS s = NtCreateMutant(&h, MUTANT_ALL_ACCESS, &oa, FALSE);
    if (s < 0) { wprintf(L"create=%08x\n", s); return 1; }
    // s == STATUS_OBJECT_NAME_EXISTS (0x40000000) if object already existed
    wprintf(L"created: %p (status %08x)\n", h, s);

    // --- Probe header summary via NtQueryObject ---
    OBJECT_BASIC_INFORMATION basic;
    NtQueryObject(h, ObjectBasicInformation, &basic, sizeof(basic), nullptr);
    wprintf(L"  handles=%lu refs=%lu access=%08x\n",
            basic.HandleCount, basic.PointerCount, basic.GrantedAccess);

    CloseHandle(h);
    free(tu); free(dacl);
    return 0;
}
```

**Key points**:
- `OBJ_OPENIF` is the kernel's "open-or-create" semantic; the syscall returns `STATUS_OBJECT_NAME_EXISTS` (0x40000000 — a success code, not an error) when the named object already existed. `kernel32!CreateMutexW` translates this into successful return with `GetLastError() == ERROR_ALREADY_EXISTS`.
- `OBJECT_BASIC_INFORMATION` returned by `NtQueryObject` is the user-mode-visible projection of the header — it carries HandleCount, PointerCount, GrantedAccess, Attributes, CreationTime, and pool charge counters.
- The native path `\Sessions\1\BaseNamedObjects\nt_mutant_demo` bypasses the Win32 `Global\`/`Local\` prefix translation.

---

## 24 — Worked Example: Walking a _KEVENT Header from !object

**Quick**: Full WinDbg walkthrough: `!handle` to find an event object → `dt _OBJECT_HEADER` at body - 0x30 → decode TypeIndex via XOR formula → verify type name → walk to CreatorInfo for creator PID.

**Deep Dive**:

**Step 1**: Find the object from a handle:

```
0: kd> !handle 0x244 f <pid>
PROCESS ffff8800`12345000
  Handle 0244: Object: ffffa700`baadf030  Type: Event
   GrantedAccess: 001f0003 (Audit) Entry: ffff9800`00010220
   Name: <none>
```

**Step 2**: Dump the raw header (body - 0x30):

```
0: kd> dt nt!_OBJECT_HEADER (ffffa700`baadf030 - 0x30)
   +0x000 PointerCount     : 0n3
   +0x008 HandleCount      : 0n2
   +0x010 Lock             : _EX_PUSH_LOCK
   +0x018 TypeIndex        : 0x43 'C'              // encoded byte
   +0x019 TraceFlags       : 0 ''
   +0x01a InfoMask         : 0x21 '!'              // CreatorInfo (0x01) + AuditInfo (0x20)
   +0x01b Flags            : 0 ''
   +0x020 ObjectCreateInfo : 0xffff9800`12340040
   +0x028 SecurityDescriptor : (null)
   +0x030 Body             : _QUAD
```

**Step 3**: Decode TypeIndex:

```
0: kd> .formats (0x43 ^ poi(nt!ObHeaderCookie) ^ ((ffffa700`baadf030 >> 8) & 0xff))
  Hex: 0x2b   -> TypeIndex 0x2b -> ObTypeIndexTable[0x2b]
```

**Step 4**: Verify type name:

```
0: kd> dx (nt!_OBJECT_TYPE*)(poi(nt!ObTypeIndexTable + 0x2b * 8))
   Name : "Event" [Type: _UNICODE_STRING]
```

**Step 5**: Walk to CreatorInfo (InfoMask = 0x21 → bits 5 + 0 set):

```
0: kd> dt nt!_OBJECT_HEADER_CREATOR_INFO (ffffa700`baadf000)
   +0x000 TypeList         : _LIST_ENTRY
   +0x010 CreatorUniqueProcess : 0x00000000`00001abc Void  (PID 0x1abc)
   +0x018 CreatorBackTraceIndex : 0
```

The creator process was PID 0x1abc → `!process 0x1abc 0` to recover the image name. This entire flow is the standard reverse-engineering technique for handle-leak attribution.

---

## 25 — References

- Windows Internals 7th Ed Part 1, Chapter 8
- Geoff Chappell — `_OBJECT_HEADER` and `_OBJECT_TYPE` notes
- Yarden Shafir — talks on object internals

---

## 26 — Version Differences

| Version | Change |
|---------|--------|
| Windows 7 | TypeIndex is plain (no cookie). Three-level handle tables. |
| Windows 8 | AuditInfo bit added (InfoMask bit 5). Per-CPU object cache for hot types (Event, File). |
| Windows 10 1607 | TypeIndex cookie XOR mitigation lands. |
| Windows 10 1703 | `_OBJECT_HEADER.Flags` gains `OB_FLAG_KERNEL_OBJECT` and `OB_FLAG_NEW_OBJECT` for KMCS (Kernel Mode Code Signing) checks. |
| Windows 11 22H2 | Reserved bits in `_OBJECT_HEADER.Flags` repurposed for HVCI page color tagging — irrelevant to drivers but visible in `dt`. |

---

## 27 — Pitfalls

1. **Reading TypeIndex without decoding**: Every kernel internals tool that hardcodes a type table breaks across Windows versions. Use `ObGetObjectType` (Vista+) which does the decode for you.

2. **Mismatching pool tag with the object**: `ExFreePool` works without the tag, but `ExFreePoolWithTag` validates. Mistaken tag from a third-party driver triggers `BAD_POOL_CALLER` (BSOD 0xC2).

3. **Treating OBJECT_BASIC_INFORMATION.GrantedAccess as the maximum**: It's the granted access of the queried handle, which may be less than what the object type permits (ValidAccessMask).

4. **Walking sub-headers without checking InfoMask**: Accessing `OBP_GET_NAME_INFO` when bit 1 is clear returns a pointer into adjacent pool, which can look valid but isn't. Always check the bit first.

5. **Forgetting _OBJECT_HEADER is 0x30**: Body starts at +0x30 — every pool-walker mistake comes from this off-by-one. Use `OBJECT_TO_OBJECT_HEADER(body)`.

6. **Confusing PointerCount zero with object freed**: Between PointerCount → 0 and `ExFreePool` returning, the object lives in `ObpDeferredObjectDeletionList`. Pool tags persist a bit longer than the object is "alive".

---

## 28 — Diagrams

| Diagram | File | Description |
|---------|------|-------------|
| Doc SVG — Object Header Layout | ![Object Header](assets/Lesson-02-object-header.svg) | `_OBJECT_HEADER` + optional headers + body, InfoMask bits, `_OBJECT_TYPE` overview, navigation from handle to body |
| Header Layout & InfoMask Detail | ![Layout Detail](assets/Lesson-02-header-layout-infomask.svg) | Memory ordering of optional headers with sizes, `ObpInfoMaskToOffset` walkback, TypeIndex XOR pipeline, `OBJECT_TO_OBJECT_HEADER` macro |
| Refcount Lifecycle & Security | ![Refcount Security](assets/Lesson-02-refcount-security.svg) | PointerCount vs HandleCount lifecycle, type confusion attack/mitigation, CFG bypass, version timeline, pitfalls |

---

## 29 — Bonus: WinDbg Object Header Commands

```
dt nt!_OBJECT_HEADER <body - 0x30>
    // Dump raw header fields

dt nt!_OBJECT_HEADER_NAME_INFO <addr>
    // Dump name sub-header (check InfoMask bit 1 first)

dt nt!_OBJECT_HEADER_CREATOR_INFO <addr>
    // Creator PID + type list linkage

dt nt!_OBJECT_HEADER_QUOTA_INFO <addr>
    // Pool charge info

dt nt!_OBJECT_TYPE poi(nt!ObTypeIndexTable + <decoded_idx> * 8)
    // Type metadata from decoded TypeIndex

!object <body_addr>
    // Formatted object info: type, name, refs, handles

!object \ObjectTypes
    // List all registered object types

!objects 'Proc'
    // All process objects (needs MaintainTypeList = TRUE)

!handle <handle> f <pid>
    // Handle → object with full info

? poi(nt!ObHeaderCookie)
    // Read the boot-time TypeIndex cookie

.formats (<encoded> ^ poi(nt!ObHeaderCookie) ^ ((<hdr_addr> >> 8) & 0xff))
    // Manual TypeIndex decode

dx -r1 ((nt!_OBJECT_HEADER*)(<body> - 0x30))
    // dx-style header with auto-dereferenced fields

dx Debugger.Utility.Collections.FromIndexableObject(@$cursession.Objects.Types)
    // LINQ-style enumeration of all object types

!pool <body - 0x30>
    // Pool block containing the object header

!obtrace <body_addr>
    // Object reference trace log (if enabled)
```

---

## 30 — Bonus: Quick Revision Table

| Topic | Key Point |
|-------|-----------|
| Header size | Always 0x30 bytes on x64 |
| Body offset | +0x30 from header start; HANDLE points here |
| OBJECT_TO_OBJECT_HEADER | `(POBJECT_HEADER)((PCHAR)body - 0x30)` |
| Optional headers location | Before the main header (negative offsets) |
| InfoMask | Byte at +0x1A; bitmap selects which optional headers exist |
| ObpInfoMaskToOffset | 256-entry pre-computed lookup table for sub-header offsets |
| TypeIndex (raw) | Byte at +0x18; XOR-encoded since Win 10 1607 |
| TypeIndex decode | `encoded ^ ObHeaderCookie ^ (headerAddr >> 8)` |
| ObHeaderCookie | Single random byte, generated at boot in ObInitSystem |
| ObTypeIndexTable[0] | NULL (reserved; invalid TypeIndex sentinel) |
| ObTypeIndexTable[1] | `_OBJECT_TYPE` itself (metaclass) |
| PointerCount | All references (kernel + handles); 0 → DeleteProcedure + free |
| HandleCount | Open handles only; 0 → CloseProcedure |
| PointerCount ≥ HandleCount | Always true; difference = bare kernel references |
| _OBJECT_TYPE.Key | 4-char pool tag ("Proc", "File", etc.) |
| _OBJECT_TYPE.TypeInfo | OBJECT_TYPE_INITIALIZER with function pointers |
| CloseProcedure | Called when HandleCount → 0 |
| DeleteProcedure | Called when PointerCount → 0 |
| ParseProcedure | Called during name resolution traversal |
| CreatorInfo | Bit 0; size 0x20; MaintainTypeList required |
| NameInfo | Bit 1; size 0x20; named objects |
| HandleInfo | Bit 2; size 0x10; MaintainHandleCount required |
| QuotaInfo | Bit 3; size 0x20; pool quota charging |
| ProcessInfo | Bit 4; size 0x10; OBJ_EXCLUSIVE objects |
| AuditInfo | Bit 5; size 0x10; Win 10+ |
| NtQueryObject class 3 | ObjectTypesInformation; enumerates all types from user-mode |
| OBJ_OPENIF | Open-or-create; STATUS_OBJECT_NAME_EXISTS if pre-existing |
| OBJECT_BASIC_INFORMATION | User-mode projection: HandleCount, PointerCount, GrantedAccess |
| Pool tag scan | `!poolfind 'Proc'` finds unlinked process objects (rootkit detection) |
| ObpDeferredObjectDeletionList | Objects between PointerCount→0 and actual free |
| Type confusion (pre-RS1) | Plain TypeIndex overwrite → wrong type procedures called |
| CFG bypass | Forged OBJECT_TYPE_INITIALIZER function pointers bypass CFG |
