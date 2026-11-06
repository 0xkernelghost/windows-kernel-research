# Lesson 07 — Sections & Memory Mapping

> **Module 4 — Memory Management**
> Understand `_SECTION` / `_CONTROL_AREA` / `_SUBSECTION` / Prototype PTEs, file mapping APIs (`CreateFileMappingW`, `MapViewOfFileEx`), pagefile-backed sections, and copy-on-write.

---

## 1. Sections

A **section object** is the kernel abstraction for memory that can be mapped into one or more processes. Backing:

- **File-backed:** pages read from a file (e.g., DLLs, mmap files).
- **Pagefile-backed (anonymous):** no file; backed by pagefile when paged.

`CreateFileMappingW` / `OpenFileMappingW` work with sections; `NtCreateSection` is the native version.

---

## 2. Why Sections Matter

- **DLL/EXE loading:** PE images mapped via image sections (`SEC_IMAGE`).
- **Shared memory:** two processes can map the same section → see same physical pages.
- **mmap-style file I/O:** `MapViewOfFile` lets you treat a file as memory.
- **IPC:** shared section + sync object.

---

## 3. APIs

```c
// File-backed:
HANDLE hFile = CreateFileW(L"data.bin", GENERIC_READ | GENERIC_WRITE,
                           0, NULL, OPEN_EXISTING, 0, NULL);
HANDLE hMap = CreateFileMappingW(hFile, NULL, PAGE_READWRITE, 0, 0, NULL);
PVOID view = MapViewOfFile(hMap, FILE_MAP_WRITE, 0, 0, 0);

// Pagefile-backed (anonymous, named for IPC):
HANDLE hMap = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL,
    PAGE_READWRITE, 0, 1024 * 1024,
    L"Global\\MyShared");
PVOID view = MapViewOfFile(hMap, FILE_MAP_WRITE, 0, 0, 0);

// In another process:
HANDLE h = OpenFileMappingW(FILE_MAP_WRITE, FALSE, L"Global\\MyShared");
PVOID v2 = MapViewOfFile(h, FILE_MAP_WRITE, 0, 0, 0);
```

`Global\` prefix → in `\BaseNamedObjects` (system-wide). Without prefix → per-session.

---

## 4. `_SECTION` Structure

```
+0x000 SectionNode : RTL_BALANCED_NODE
+0x028 StartingVpn / EndingVpn
+0x040 Segment : _SEGMENT *
+0x048 ControlArea : _CONTROL_AREA *
+0x050 ImageObject (if SEC_IMAGE)
+0x058 InitialPageProtection : ULONG
```

Created via `NtCreateSection` / `CreateFileMappingW`. Types: `SEC_COMMIT`, `SEC_RESERVE`, `SEC_IMAGE`, `SEC_LARGE_PAGES`, `SEC_PROTECTED_IMAGE`.

---

## 5. `_CONTROL_AREA`

The "soul" of the section. Holds:

- **Segment** (pointer to `_SEGMENT` array of Prototype PTEs).
- **FilePointer** (the backing file, if any).
- **NumberOfMappedViews**, **NumberOfSectionReferences**.
- **ModifiedWriteCount**, **FlushInProgressCount**.
- **Flags:** `Image`, `File`, `PhysicalMemory`, `BeingDeleted`, `ImageActive`.

When the last reference and last view drop, kernel deletes.

---

## 6. `_SUBSECTION`

For file-backed sections, breaks the file into subsections that map to PE sections (`.text`, `.data`, etc.) with potentially different protections.

```
StartingSector / NumberOfFullSectors
SubsectionBase : _MMPTE *  (Prototype PTE array for this region)
PtesInSubsection
NextSubsection
Protection
```

---

## 7. Prototype PTEs

A **Prototype PTE** describes the canonical state of a shared page. Each process's PT entry for a mapped page is a placeholder that points to the Prototype PTE.

**When the page is in physical RAM:**
- Prototype PTE has `Valid=1`.
- Per-process PTEs may also be Valid (sharing the PFN) — different VAs but same PFN.

**When physical page is paged out (Standby/Modified/file):**
- Prototype PTE encodes the location.
- Per-process PTEs trigger fault → kernel walks to Prototype → resolves.

The chain `_CONTROL_AREA` → `_SEGMENT` → `SegmentPteTemplate` / `PrototypePtes[]` is what lets Mm dedupe physical pages across processes without any per-process bookkeeping at fault time. `_SEGMENT.PrototypePtes` is a flat array indexed by `(VPN - SubsectionBase->StartingSector)`.

When `MmAccessFault` resolves a faulting per-process PTE whose state bits encode "ProtoTransition", it computes the prototype address with `MiGetProtoPteAddress`, then reads the prototype:

- If it is **Valid**, the process PTE is rewritten to share the same PFN (the PFN's `ShareCount` is bumped, no I/O).
- If the prototype itself is a **transition PTE**, the page is on standby and gets reclaimed.
- Only if the prototype encodes **file-offset metadata** does Mm issue paging I/O through `MiResolveMappedFileFault`, and once the I/O completes it patches the prototype, not the per-process PTE, so a second faulting process picks up the same PFN for free.

**Copy-on-write** builds on the same machinery. When a section is mapped with `PAGE_WRITECOPY`, every per-process PTE inherits the prototype's protection but with `PTE.CopyOnWrite=1` and `PTE.Write=0`. A write attempt traps to `MiCopyOnWriteEx`, which allocates a fresh zero page, copies the prototype's contents, decrements the prototype's `ShareCount`, and rewrites only the faulting process's PTE as a private page (no prototype reference). The other processes keep sharing the original — they're none the wiser. This is the core mechanism behind DLL `.data` sections being `WRITECOPY`: most processes only read globals, so they share one physical copy of every DLL's initialized data.

---

## 8. Copy-On-Write

When a section is mapped with `PAGE_WRITECOPY`:

- All readers share the same PFN initially.
- On first write by any process, that process gets a private copy (new PFN, `PTE.CopyOnWrite=1` cleared).
- Other processes still share the original.

Used by:

- **DLL data sections** (often `WRITECOPY` — most processes don't write, so they share).
- **fork-like patterns.**

---

## 9. `MapViewOfFileEx`

Specify desired VA:

```c
PVOID view = MapViewOfFileEx(hMap, FILE_MAP_WRITE, 0, 0, 0, desiredAddress);
```

Useful when you need a specific VA (rare).

`MapViewOfFile3` (Win 10+) supports placeholder reservations.

---

## 10. Native Equivalents

| Win32 | Native |
|-------|--------|
| `CreateFileMappingW` | `NtCreateSection` |
| `OpenFileMappingW` | `NtOpenSection` |
| `MapViewOfFile(Ex)` | `NtMapViewOfSection(Ex)` |
| `UnmapViewOfFile` | `NtUnmapViewOfSection` |
| `FlushViewOfFile` | (driver call) |

---

## 11. Inspecting

```
0: kd> !ca <CONTROL_AREA addr>
0: kd> dt nt!_CONTROL_AREA <addr>
0: kd> dt nt!_SECTION <addr>
0: kd> dt nt!_SEGMENT <addr>
```

---

## 12. Practical Patterns

- **IPC with shared memory + Event/Semaphore:** classic producer/consumer.
- **DLL loading:** each DLL is one section with `SEC_IMAGE` mapped at its base.
- **Memory-mapped file processing:** huge files via `MapViewOfFile` instead of `ReadFile`.

---

## 13. Code in Practice — `nt_section.cpp`

The Win32 wrappers are convenient but `NtCreateSection` / `NtMapViewOfSection` expose flags the Win32 layer hides — for example, `SEC_NO_CHANGE` to prevent protection upgrades, and the ability to map at a chosen `ZeroBits` budget for high-entropy ASLR. The snippet below resolves them dynamically from ntdll and uses them to create a pagefile-backed section, then maps it twice in the same process to demonstrate that two distinct VAs end up backed by the same physical page (write through one, read through the other).

```cpp
// cl /W4 /EHsc nt_section.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef NTSTATUS (NTAPI *PNtCreateSection)(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES,
    PLARGE_INTEGER, ULONG, ULONG, HANDLE);
typedef NTSTATUS (NTAPI *PNtMapViewOfSection)(
    HANDLE, HANDLE, PVOID*, ULONG_PTR, SIZE_T,
    PLARGE_INTEGER, PSIZE_T, DWORD, ULONG, ULONG);
typedef NTSTATUS (NTAPI *PNtUnmapViewOfSection)(HANDLE, PVOID);

#define SECTION_ALL_ACCESS  0xF001F

int main(void) {
    HMODULE nt = GetModuleHandleW(L"ntdll.dll");
    PNtCreateSection      NtCreateSection      =
        (PNtCreateSection)     GetProcAddress(nt, "NtCreateSection");
    PNtMapViewOfSection   NtMapViewOfSection   =
        (PNtMapViewOfSection)  GetProcAddress(nt, "NtMapViewOfSection");
    PNtUnmapViewOfSection NtUnmapViewOfSection =
        (PNtUnmapViewOfSection)GetProcAddress(nt, "NtUnmapViewOfSection");

    HANDLE hSec = NULL;
    LARGE_INTEGER maxSize; maxSize.QuadPart = 0x10000;          // 64 KB
    NTSTATUS s = NtCreateSection(&hSec, SECTION_ALL_ACCESS, NULL,
                                 &maxSize, PAGE_READWRITE,
                                 SEC_COMMIT, NULL);
    if (s != 0) { printf("NtCreateSection: 0x%08lX\n", s); return 1; }

    HANDLE hSelf = GetCurrentProcess();
    PVOID v1 = NULL, v2 = NULL; SIZE_T sz1 = 0, sz2 = 0;
    NtMapViewOfSection(hSec, hSelf, &v1, 0, 0, NULL, &sz1, 2, 0, PAGE_READWRITE);
    NtMapViewOfSection(hSec, hSelf, &v2, 0, 0, NULL, &sz2, 2, 0, PAGE_READWRITE);
    printf("view1=%p view2=%p (same section)\n", v1, v2);

    strcpy_s((char*)v1, 64, "written through view1");
    printf("view2 reads: \"%s\"\n", (char*)v2);

    NtUnmapViewOfSection(hSelf, v1);
    NtUnmapViewOfSection(hSelf, v2);
    CloseHandle(hSec);
    return 0;
}
```

Observe that `view1` and `view2` are distinct VAs (different VAD entries) but both per-process PTEs end up pointing at the same prototype PTE in the section's `_SEGMENT`, and at the same PFN once the page is touched. The "written through view1" string read back through `view2` confirms physical-page sharing — no copy happens because both views are `PAGE_READWRITE` rather than `PAGE_WRITECOPY`. For cross-process IPC you would replace `hSelf` with a duplicated handle in another process, or use a named section with `OBJECT_ATTRIBUTES` (against a `\BaseNamedObjects\Global\Name` `UNICODE_STRING`).

---

## 14. `_CONTROL_AREA` — Full Layout

```
_CONTROL_AREA                     // 0x100 bytes
+0x00 Segment              : _SEGMENT *
+0x08 ListHead             : LIST_ENTRY      // chain of all _CONTROL_AREA
+0x18 NumberOfSectionReferences : ULONG
+0x1C NumberOfPfnReferences: ULONG
+0x20 NumberOfMappedViews  : ULONG
+0x24 NumberOfSystemCacheViews : ULONG
+0x28 NumberOfUserReferences : ULONG
+0x2C u                    : union { ULONG LongFlags; MMSECTION_FLAGS Flags; }
+0x30 FilePointer          : _EX_FAST_REF    // backing file (or NULL)
+0x38 ControlAreaLock      : LONG
+0x3C ModifiedWriteCount   : ULONG
+0x40 WaitingForDeletion   : _MI_CONTROL_AREA_WAIT_BLOCK *
+0x48 u2                   : union { ULONG LongFlags2; MMSECTION_FLAGS2 Flags2; }
+0x50 FlushInProgressCount : ULONG
+0x54 FileObjectLock       : _EX_PUSH_LOCK
+0x58 LockedPages          : LONG_PTR
+0x60 ImageRelocationStartBit : ULONG
+0x64 ImageRelocationSizeIn4KB : ULONG
+0x68 SectionObjectPointers: _SECTION_OBJECT_POINTERS *
+0x70 ImageCommitment      : ULONG
+0x74 SystemImageBase      : PVOID
+0x80 BiasedSegment        : _SEGMENT *
+0x88 ImageActiveProperty  : ULONG
```

### `MMSECTION_FLAGS`

```
MMSECTION_FLAGS                   // 32 bits in u.LongFlags
  BeingDeleted        : 1     // 0
  BeingCreated        : 1     // 1
  BeingPurged         : 1     // 2
  NoModifiedWriting   : 1     // 3
  FailAllIo           : 1     // 4
  Image               : 1     // 5 — SEC_IMAGE
  Based               : 1     // 6
  File                : 1     // 7 — file-backed
  AttemptingDelete    : 1     // 8
  PrefetchCreated     : 1     // 9
  PhysicalMemory      : 1     // 10
  CopyOnWrite         : 1     // 11
  Reserve             : 1     // 12
  Commit              : 1     // 13
  NoChange            : 1     // 14
  WasPurged           : 1     // 15
  UserReference       : 1     // 16
  GlobalMemory        : 1     // 17
  DeleteOnClose       : 1     // 18
  FilePointerNull     : 1     // 19
  PhysicalImage       : 1     // 20
  ImageControlAreaOnRemovableMedia : 1
  Networked           : 1
  AweAllocation       : 1
  MultipleViews       : 1     // 24 — shared by 2+ views
  CcFileAllocated     : 1
  ImageMappedInSystemSpace : 1
  ImageActive         : 1     // 27
  SoftwareTryLock     : 1
  WritableUserReference: 1
  StaleMappings       : 1
  Spare               : 1
```

---

## 15. `_SUBSECTION` Chain — Full Layout

```
_SUBSECTION
+0x00 ControlArea          : _CONTROL_AREA *
+0x08 SubsectionBase       : PMMPTE          // base of prototype PTE array
+0x10 NextSubsection       : _SUBSECTION *
+0x18 GlobalPerSessionHead : _RTL_AVL_TREE
+0x20 CreationWaitList     : _MI_CREATION_WAIT_LIST *
+0x28 SessionDriverProtos  : _MI_SUBSECTION_ENTRY *
+0x30 u                    : union {
                              ULONG LongFlags;
                              struct {
                                  ULONG SubsectionAccessed : 1;
                                  ULONG SubsectionConverted : 1;
                                  ULONG GlobalMemory       : 1;
                                  ULONG DirtyPages         : 1;
                                  ULONG Protection         : 5;
                                  ULONG StartingSector4132 : 10;
                                  ULONG SectorEndOffset    : 12;
                              };
                            }
+0x34 StartingSector       : ULONG
+0x38 NumberOfFullSectors  : ULONG
+0x3C PtesInSubsection     : ULONG
```

A PE image section maps to one `_SUBSECTION` per PE section (`.text`, `.data`, `.rdata`, ...), each with potentially different protection (RX, RW, R). The chain is anchored at `_CONTROL_AREA.Segment.Subsection` and walked via `NextSubsection`. `MiResolveImageReferences` (called during section load) builds the subsection chain by reading the PE section table.

---

## 16. `_SEGMENT`

```
_SEGMENT                         // header for the prototype PTE array
+0x00 ControlArea          : _CONTROL_AREA *
+0x08 TotalNumberOfPtes    : ULONG
+0x10 SegmentFlags         : _SEGMENT_FLAGS
+0x18 NumberOfCommittedPages : SIZE_T
+0x20 SizeOfSegment        : ULONGLONG
+0x28 ExtendInfo           : _MMEXTEND_INFO *
+0x30 BasedAddress         : PVOID         // preferred VA from PE header
+0x38 SegmentPteTemplate   : MMPTE         // template for new proto PTEs
+0x40 PrototypePte         : MMPTE[]       // inline array starts here
```

The `PrototypePte` array runs off the end of `_SEGMENT` — `&Segment->PrototypePte[0]` to `&Segment->PrototypePte[TotalNumberOfPtes-1]`. Per-process PTEs reference into this array; `MiGetProtoPteAddress` maps a faulting VA to its prototype PTE via the subsection.

---

## 17. Mm Call Graph — `MmCreateSection`

```
NtCreateSection (ntdll syscall)
  └─ nt!MmCreateSection
      ├─ if SEC_IMAGE:
      │   ├─ MmCheckSectionAccess           // privilege check
      │   ├─ MiCreateImageFileMap           // parse PE, build subsections
      │   │   ├─ MiVerifyImageHeader        // PE header sanity
      │   │   ├─ MiCreateImageSubsections   // one per IMAGE_SECTION_HEADER
      │   │   ├─ MmCheckSystemImage         // signing check (HVCI)
      │   │   └─ build _SEGMENT with proto PTEs
      │   └─ insert _SECTION into PsSectionList
      ├─ else if file-backed:
      │   ├─ ObReferenceObjectByHandle(File, FILE_MAP_READ|WRITE)
      │   ├─ MiCreateDataFileMap
      │   │   ├─ allocate _CONTROL_AREA
      │   │   ├─ allocate _SEGMENT + proto PTE array
      │   │   └─ initialize subsection chain
      │   └─ link via FileObject->SectionObjectPointers
      └─ else (pagefile-backed):
          └─ MiCreatePagingFileMap
              ├─ allocate _CONTROL_AREA, _SEGMENT
              ├─ proto PTEs all initialized as demand-zero
              └─ no FilePointer
```

The `SectionObjectPointers` field of a `_FILE_OBJECT` is a 24-byte struct holding `DataSectionObject` (data view), `SharedCacheMap` (Cache Manager view), and `ImageSectionObject` (image view). Two processes calling `CreateFileMappingW` on the same file end up with the same `DataSectionObject` — one `_CONTROL_AREA` shared across processes, deduped by `FileObject->SectionObjectPointers`.

---

## 18. `SEC_*` Flags

```
SEC_IMAGE        0x01000000      // mark as image — parse as PE
SEC_NO_CHANGE    0x00400000      // pin protection of mapped pages
SEC_FILE         0x00800000      // file-backed (default if hFile != INVALID)
SEC_RESERVE      0x04000000      // reserve commit lazily
SEC_COMMIT       0x08000000      // commit immediately (default)
SEC_NOCACHE      0x10000000      // map non-cacheable
SEC_WRITECOMBINE 0x40000000      // combine writes (framebuffer)
SEC_LARGE_PAGES  0x80000000      // 2 MB pages
SEC_PROTECTED_IMAGE 0x00000040    // protected by PG / VBS
SEC_GLOBAL       0x20000000      // in \BaseNamedObjects\Global namespace
SEC_PARTITION_OWNER_HANDLE 0x00040000  // section in specific partition
```

`SEC_NO_CHANGE` is what `LoadLibrary` uses for image sections — it prevents later `VirtualProtect` from downgrading or upgrading the protection. This is part of how Windows enforces "image pages are immutable".

---

## 19. Image Section vs Data Section

| Aspect | `SEC_IMAGE` | Data section |
|--------|-------------|-------------|
| Parsed as PE | yes | no |
| Subsections per PE section | yes | one big subsection |
| Relocations applied | yes (per-process) | no |
| Imports resolved | by loader, not Mm | n/a |
| Shareable across processes | yes (per-CHPE) | yes |
| Has `_KLDR_DATA_TABLE_ENTRY` | yes | no |
| HVCI signed-check | yes | no |
| Default protection | `PAGE_EXECUTE_WRITECOPY` | `PAGE_READWRITE` |

The relocation step is per-process — even though processes share the prototype PTEs of `ntdll.dll`, each maps it at a randomized base (per-boot, system-wide for system DLLs; per-process for application DLLs that opt into per-process randomization). The relocation table is consulted on first fault, and the relocated bytes are written to the prototype PTE's PFN if the image is loaded at its preferred base, or into private copies (`PAGE_WRITECOPY`) for each process that needs different relocations.

---

## 20. Cache Manager — Sections as Page Cache

The Cache Manager (`Cc*` routines) builds on sections. Every cached file has a `SharedCacheMap` pointing at a section that maps slices of the file. `CcMapData` returns a pointer into that section view — reading from the pointer is equivalent to reading the file, but the data is paged in on demand via the section subsystem.

```c
CcMapData(FileObject, &offset, length, MAP_WAIT, &Bcb, &Buffer)
  └─ find or create VACB (Virtual Address Control Block)
  └─ map a 256 KB chunk of the file into system VAS
  └─ Buffer = VA inside the mapping
  └─ Bcb holds a reference until CcUnpinData
```

Reading via `Buffer[i]` faults into the section's proto PTE, which triggers paging I/O if the page isn't cached. This is why `ReadFile` against an open mapped file is fast — the section may already be paged in by another process.

---

## 21. Worked Example — File Mapping IPC

Two-process producer/consumer over a named section:

```c
// producer
HANDLE hMap = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL,
    PAGE_READWRITE, 0, 4096, L"Global\\ProdCons");
BYTE* data = (BYTE*)MapViewOfFile(hMap, FILE_MAP_WRITE, 0, 0, 0);

HANDLE hEvent = CreateEventW(NULL, FALSE, FALSE, L"Global\\ProdConsEvent");

for (int i = 0; i < 100; i++) {
    data[0] = (BYTE)i;            // write to shared page
    SetEvent(hEvent);              // signal consumer
    Sleep(10);
}

// consumer (separate process)
HANDLE hMap = OpenFileMappingW(FILE_MAP_READ, FALSE, L"Global\\ProdCons");
BYTE* data = (BYTE*)MapViewOfFile(hMap, FILE_MAP_READ, 0, 0, 0);
HANDLE hEvent = OpenEventW(EVENT_ALL_ACCESS, FALSE, L"Global\\ProdConsEvent");

while (1) {
    WaitForSingleObject(hEvent, INFINITE);
    printf("got %u\n", data[0]);
}
```

The `\BaseNamedObjects\Global\` namespace is system-wide; without `Global\\` the section lives in the session's namespace (per-RDP-session, isolated from services).

---

## 22. Detection — Section-Based DLL Hollowing

Process hollowing replaces an image VAD's bytes after load. The detection path:

1. Enumerate `_CONTROL_AREA` for image sections via `NtQuerySystemInformation(SystemModuleInformation)` cross-referenced with `NtQuerySection(SectionInfo)`.
2. For each loaded image, compute its on-disk SHA256.
3. Read the same page range from the running process via `ReadProcessMemory`.
4. Compare — any divergence indicates either legitimate hot-patching or hollowing.

The `SectionObjectPointers->ImageSectionObject` field gives a stable handle to the canonical mapped image. If the in-memory bytes differ from the prototype-PTE-resolved bytes for the same offset, the per-process copy has been modified (which `SEC_NO_CHANGE` should have prevented — its absence is itself a red flag).

EDRs additionally walk `EPROCESS.SectionObject` and verify the backing file matches the expected on-disk PE. Manual-mapped DLLs have no backing file (the `FilePointer` is `NULL`), which is a strong indicator on its own.

---

## 23. `VirtualAlloc2` + `MapViewOfFile3` — Placeholder Mapping

The modern flow lets you reserve VA first, then map a section into the exact slot atomically:

```c
PVOID slot = VirtualAlloc2(NULL, NULL, 0x100000,
    MEM_RESERVE | MEM_RESERVE_PLACEHOLDER, PAGE_NOACCESS, NULL, 0);

HANDLE hMap = CreateFileMappingW(hFile, NULL, PAGE_READONLY, 0, 0, NULL);

PVOID view = MapViewOfFile3(hMap, GetCurrentProcess(),
    slot, 0, 0x100000,
    MEM_REPLACE_PLACEHOLDER, PAGE_READONLY, NULL, 0);
```

The replacement is atomic — no other thread can race in and reserve the slot. This was previously impossible with the `MapViewOfFileEx(desiredBase)` flow because between `VirtualFree(MEM_RELEASE)` and `MapViewOfFileEx` another thread could grab the slot.

---

## 24. Code in Practice — `section_dump.cpp`

`NtOpenSection` + `NtQuerySection` can enumerate every named section in the system, exposing the size and protection of each. Useful for IPC discovery and for hunting unsigned shared memory.

```cpp
// cl /W4 /EHsc section_dump.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#pragma comment(lib, "ntdll.lib")

typedef struct _SECTION_BASIC_INFORMATION {
    PVOID         BaseAddress;
    ULONG         AllocationAttributes;
    LARGE_INTEGER MaximumSize;
} SECTION_BASIC_INFORMATION;

#define SectionBasicInformation 0

EXTERN_C NTSTATUS NTAPI NtOpenSection(PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES);
EXTERN_C NTSTATUS NTAPI NtQuerySection(HANDLE, ULONG, PVOID, SIZE_T, PSIZE_T);

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) {
        wprintf(L"usage: section_dump <\\BaseNamedObjects\\Global\\Name>\n");
        return 1;
    }
    UNICODE_STRING us;
    RtlInitUnicodeString(&us, argv[1]);
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &us, OBJ_CASE_INSENSITIVE, NULL, NULL);

    HANDLE h;
    NTSTATUS s = NtOpenSection(&h, SECTION_QUERY | SECTION_MAP_READ, &oa);
    if (s != 0) { wprintf(L"NtOpenSection: 0x%08lX\n", s); return 1; }

    SECTION_BASIC_INFORMATION sbi;
    s = NtQuerySection(h, SectionBasicInformation, &sbi, sizeof(sbi), NULL);
    if (s != 0) { wprintf(L"NtQuerySection: 0x%08lX\n", s); return 1; }

    wprintf(L"Name           : %s\n", argv[1]);
    wprintf(L"BaseAddress    : %p\n", sbi.BaseAddress);
    wprintf(L"MaxSize        : 0x%llX (%lld bytes)\n",
            sbi.MaximumSize.QuadPart, sbi.MaximumSize.QuadPart);
    wprintf(L"AllocationAttr : 0x%08lX\n", sbi.AllocationAttributes);
    if (sbi.AllocationAttributes & SEC_IMAGE)       wprintf(L"  SEC_IMAGE\n");
    if (sbi.AllocationAttributes & SEC_COMMIT)      wprintf(L"  SEC_COMMIT\n");
    if (sbi.AllocationAttributes & SEC_LARGE_PAGES) wprintf(L"  SEC_LARGE_PAGES\n");
    if (sbi.AllocationAttributes & SEC_RESERVE)     wprintf(L"  SEC_RESERVE\n");

    CloseHandle(h);
    return 0;
}
```

Run as: `section_dump.exe \BaseNamedObjects\Global\Cor_Private_IPCBlock_50` against an active .NET process — you'll see the .NET runtime's diagnostic block. Many subsystems expose IPC sections this way (NTUSER, EventLog, RPC).

---

## 25. Version Differences

| Feature | Win 7 | Win 10 1803 | Win 11 |
|---------|-------|-------------|--------|
| `MapViewOfFile` | yes | yes | yes |
| `MapViewOfFileEx` | yes | yes | yes |
| `MapViewOfFile2` | no | yes (1709+) | yes |
| `MapViewOfFile3` (placeholder) | no | yes | yes |
| `MapViewOfFileNuma2` | no | yes | yes |
| Cross-partition mapping | no | yes (1809+) | yes |
| `MEM_REPLACE_PLACEHOLDER` | no | yes | yes |
| HVCI signing on `SEC_IMAGE` | no | yes | yes |

---

## 26. Pitfalls

1. **`UnmapViewOfFile` doesn't close the section handle.** You must also `CloseHandle(hMap)` to release the kernel object.

2. **Views align to 64 KB.** `MapViewOfFile` of 1 byte at offset `0x10000` maps 64 KB starting at the offset's 64 KB-aligned floor.

3. **Mapped pages survive `UnmapViewOfFile` if another view references the page.** The `_CONTROL_AREA` keeps the PFN alive until `NumberOfMappedViews == 0`.

4. **`SEC_IMAGE` requires `FILE_EXECUTE`.** Without `GENERIC_EXECUTE` on the file handle, `NtCreateSection(SEC_IMAGE)` fails with `STATUS_INVALID_FILE_FOR_SECTION`.

5. **Cross-architecture image sections.** Mapping a 32-bit DLL into a 64-bit process via `SEC_IMAGE` succeeds but the loader will reject it; only the OS WoW64 loader handles the mismatch.

6. **`SEC_NO_CHANGE` is sticky.** Once set on a section, it cannot be removed without re-creating the section.

7. **`FlushViewOfFile` does NOT guarantee disk persistence.** It schedules dirty pages for writeback; only `FlushFileBuffers` on the underlying file handle waits for completion.

8. **Pagefile-backed sections without `Global\\` are per-session.** Service-to-app IPC across session 0 / interactive session requires `Global\\` and `SeCreateGlobalPrivilege`.

---

## 27. FAQ

**Q: How is the prototype PTE address computed from a faulting VA?**

A: `MiGetProtoPteAddress(Vad, VPN)` returns `Vad->FirstPrototypePte + (VPN - Vad->StartingVpn)`. The prototype array is laid out linearly in the `_SEGMENT`, indexed by per-VAD offset.

**Q: Why does `MapViewOfFile` of a huge file not crash?**

A: Because section views are lazy — only pages you touch get paged in. Mapping a 1 TB file creates one big VAD; physical RAM is consumed only as you access pages.

**Q: Can two processes write to the same `PAGE_WRITECOPY` section?**

A: Yes, but each write copies — both processes end up with private copies for any page they write, none of which the other can see.

**Q: How is `\BaseNamedObjects\Global\` different from `\BaseNamedObjects\`?**

A: The former is the system-wide namespace; the latter is the session's namespace. Sections in the session namespace are isolated per logon session, which is what `\Sessions\<n>\BaseNamedObjects` actually maps to.

**Q: What's the largest section size on x64?**

A: Limited by `MaximumSize.QuadPart` (`LONG_LONG`) and by the process's user VAS — practically about 128 TB. The `_SEGMENT.PrototypePte` array would also need that many entries (one per 4 KB), so 32 GB of metadata per TB of section. Most uses cap at terabyte scale.

**Q: How does `LoadLibrary` use sections?**

A: It calls `LdrpFindOrMapDll` which builds an `OBJECT_ATTRIBUTES` for the DLL's `\Device\HarddiskVolumeN\...` path, calls `NtCreateSection(SEC_IMAGE)`, then `NtMapViewOfSection`. The kernel caches the `_CONTROL_AREA` so subsequent `LoadLibrary` of the same DLL in another process reuses the same prototype-PTE array.

---

## 28. Bonus — WinDbg Commands for Sections

```
0: kd> !ca <ControlArea addr>                ; control area details
0: kd> dt nt!_CONTROL_AREA <addr>            ; full layout
0: kd> dt nt!_SECTION <addr>                 ; section object
0: kd> dt nt!_SEGMENT <addr>                 ; segment + proto PTE base
0: kd> dt nt!_SUBSECTION <addr>              ; subsection chain entry
0: kd> !ca <addr> -s                         ; show subsection chain
0: kd> !vad <EPROC.VadRoot>                  ; find mapped VADs (Type=Mapped)
0: kd> dt nt!_FILE_OBJECT <addr> SectionObjectPointers  ; find CA from file
0: kd> !object \BaseNamedObjects\Global      ; enumerate named sections
0: kd> !handle <handle> 7 Section            ; section handle info
0: kd> bp nt!MmCreateSection                 ; break on section creation
0: kd> bp nt!NtMapViewOfSection              ; break on view mapping
0: kd> bp nt!MiCopyOnWriteEx                 ; break on COW fault
0: kd> !pte <VA of mapped view>              ; check per-process PTE → proto
```

---

## 29. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | Sections | Kernel abstraction for mappable memory; file-backed or pagefile-backed (anonymous) |
| 2 | Why sections matter | DLL loading (SEC_IMAGE), shared memory, mmap file I/O, IPC |
| 3 | APIs | CreateFileMappingW + MapViewOfFile; Global\ = system-wide, no prefix = per-session |
| 4 | _SECTION | +0x040 Segment, +0x048 ControlArea, +0x058 InitialPageProtection; SEC_* types |
| 5 | _CONTROL_AREA | "Soul" of section: Segment, FilePointer, NumberOfMappedViews; deleted when refs=0 |
| 6 | _SUBSECTION | Per-PE-section: StartingSector, SubsectionBase (proto PTE array), Protection |
| 7 | Prototype PTEs | Canonical page state; per-process PTEs → proto → PFN sharing; MiGetProtoPteAddress |
| 8 | Copy-On-Write | PAGE_WRITECOPY: share until write → MiCopyOnWriteEx → private copy; DLL .data sections |
| 9 | MapViewOfFileEx | Specify desired VA; MapViewOfFile3 (Win 10+) supports placeholders |
| 10 | Native equivalents | CreateFileMappingW→NtCreateSection, MapViewOfFile→NtMapViewOfSection |
| 11 | Inspecting | !ca, dt _CONTROL_AREA, dt _SECTION, dt _SEGMENT |
| 12 | Practical patterns | IPC shared memory + Event; DLL = SEC_IMAGE; huge file mmap |
| 13 | nt_section.cpp | NtCreateSection(SEC_COMMIT) + 2 NtMapViewOfSection → same PFN, different VAs |
| 14 | _CONTROL_AREA full | 0x100 bytes; FilePointer+0x30, MMSECTION_FLAGS (32 bits: Image, File, NoChange, CopyOnWrite) |
| 15 | _SUBSECTION chain | Per-PE-section, linked via NextSubsection; MiResolveImageReferences builds chain |
| 16 | _SEGMENT | PrototypePte[] inline array from +0x40; TotalNumberOfPtes, BasedAddress, SegmentPteTemplate |
| 17 | MmCreateSection | SEC_IMAGE→MiCreateImageFileMap (PE parse+subsections); file→MiCreateDataFileMap; anon→MiCreatePagingFileMap |
| 18 | SEC_* flags | SEC_IMAGE, SEC_NO_CHANGE (immutable), SEC_COMMIT/RESERVE, SEC_LARGE_PAGES, SEC_PROTECTED_IMAGE |
| 19 | Image vs data | SEC_IMAGE: PE-parsed, per-section subsections, relocated, HVCI checked; data: one big subsection |
| 20 | Cache Manager | Cc* → SharedCacheMap → section view; CcMapData = 256 KB VACB chunks; ReadFile fast via section |
| 21 | IPC example | Named section (Global\) + Event; producer writes, consumer reads; per-session isolation |
| 22 | Detection | DLL hollowing: compare on-disk SHA256 vs in-memory; FilePointer=NULL = manual-mapped DLL |
| 23 | Placeholder mapping | VirtualAlloc2(PLACEHOLDER) + MapViewOfFile3(REPLACE) = atomic VA swap; no race |
| 24 | section_dump.cpp | NtOpenSection + NtQuerySection → section size + SEC_* flags; IPC discovery tool |
| 25 | Version differences | MapViewOfFile3/placeholders = Win 10 1803+; HVCI signing = Win 10+; cross-partition = 1809+ |
| 26 | Pitfalls | 8: UnmapViewOfFile≠CloseHandle, 64 KB alignment, SEC_IMAGE needs FILE_EXECUTE, FlushViewOfFile≠disk sync |
| 27 | FAQ | 6: proto PTE = Vad->FirstPrototypePte + offset; lazy mapping; COW = private copies; Global\ vs session |

![Section Mapping Architecture](assets/Lesson-07-section-mapping.svg)

![Prototype PTE & Copy-on-Write](assets/Lesson-07-prototype-pte-cow.svg)

![MmCreateSection & Detection](assets/Lesson-07-mmcreatesection-detection.svg)
