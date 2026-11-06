# Lesson 06 — NTFS Architecture

![NTFS Volume Layout and Master File Table](assets/Lesson-06-ntfs-mft.svg)

---

## 1. Volume Layout

**Quick Ref:**
An NTFS volume has four major regions: the VBR (sector 0), the MFT, the MFT mirror, and data clusters. Everything is a file — even metadata structures are stored as MFT records.

```
[ VBR (sector 0)           ]
[ MFT (records 0..N)       ]
[ MFT Mirror (records 0..3)]
[ Data clusters             ]
```

**Deep Dive — Volume Boot Record (VBR):**

| Offset | Size | Field |
|---|---|---|
| 0x00–0x02 | 3 | Jump instruction |
| 0x03–0x0A | 8 | OEM ID `"NTFS    "` |
| 0x0B–0x4C | 66 | BIOS parameter block: sector size, sectors/cluster, MFT cluster #, MFT mirror cluster #, bytes per FILE record, bytes per index record |
| 0x4D–0x1FD | 433 | Bootloader code (legacy BIOS) |
| 0x1FE–0x1FF | 2 | Signature `0x55 0xAA` |

The MFT start cluster and MFT mirror cluster from the BPB are the anchors — from these two values, the entire filesystem can be located on disk.

---

## 2. Master File Table (MFT)

**Quick Ref:**
The MFT is an array of 1024-byte FILE records. Each file/directory on the volume occupies at least one record. The MFT itself is a file ($MFT, record 0).

**Reserved Records (0–15):**

| # | Name | Purpose |
|---|---|---|
| 0 | `$MFT` | The MFT itself — self-referential |
| 1 | `$MFTMirr` | Backup of first 4 records (placed near volume midpoint) |
| 2 | `$LogFile` | Transaction journal (~64 MB) for redo/undo |
| 3 | `$Volume` | Volume label, version, flags (dirty bit) |
| 4 | `$AttrDef` | Attribute type definitions |
| 5 | `.` | Root directory |
| 6 | `$Bitmap` | Cluster allocation bitmap |
| 7 | `$Boot` | VBR mirror |
| 8 | `$BadClus` | Bad cluster list |
| 9 | `$Secure` | Centralized security descriptor catalog |
| 10 | `$UpCase` | Unicode case mapping table |
| 11 | `$Extend` | Directory containing further special files |
| 12–15 | reserved | — |
| 16+ | — | User files and directories |

**$Extend directory contents:**

- `$ObjId` — object IDs (GUID-based tracking)
- `$Quota` — disk quotas
- `$Reparse` — index of reparse points
- `$UsnJrnl` — USN change journal
- `$RmMetadata` — TxF transactional metadata (deprecated)

---

## 3. FILE Record Structure

![FILE Record Layout — Header, Attributes & Data Runs](assets/Lesson-06-file-record.svg)

**Quick Ref:**
Each FILE record is typically 1024 bytes. It has a fixed header followed by a chain of variable-length attributes terminated by `0xFFFFFFFF`.

**Full Header Layout:**

```c
typedef struct _FILE_RECORD_SEGMENT_HEADER {
    UCHAR     MultiSectorHeader[4];      // +0x00  "FILE" (0x46494C45)
    UCHAR     Reserved0[4];              // +0x04  USA offset / count
    ULONGLONG Lsn;                       // +0x08  $LogFile sequence number of last update
    USHORT    SequenceNumber;            // +0x10  increments on record reuse
    USHORT    HardLinkCount;             // +0x12  number of $FILE_NAME attributes
    USHORT    FirstAttributeOffset;      // +0x14  offset to first attribute (usually 0x38)
    USHORT    Flags;                     // +0x16  0x01=in-use, 0x02=directory, 0x04=quota, 0x08=view-index
    ULONG     ActualSize;                // +0x18  bytes used within the record
    ULONG     AllocatedSize;             // +0x1C  typically 1024
    ULONGLONG BaseFileRecordSegment;     // +0x20  0 for base record; ref to base for extension records
    USHORT    NextAttributeId;           // +0x28  next available attribute instance ID
    USHORT    Reserved1;                 // +0x2A
    ULONG     MftRecordIndex;            // +0x2C  self-reference (NTFS 3.1+)
    USHORT    UpdateSequenceArray[1];    // +0x30+ USA (variable length)
} FILE_RECORD_SEGMENT_HEADER, *PFILE_RECORD_SEGMENT_HEADER;
```

**Deep Dive — Key Fields:**

**File Reference (64-bit):**
- Bits 0–47: MFT record index (up to 281 trillion records)
- Bits 48–63: Sequence number (incremented each time the record is freed and reused)
- A stale file reference (sequence mismatch) lets NTFS detect a dangling pointer instead of silently dereferencing a recycled record
- Used in `$INDEX_*` entries, USN journal records, and parent references

**Update Sequence Array (USA):**
- Mechanism to detect torn writes on records larger than a hardware sector
- On write: the last 2 bytes of every 512-byte sector within the record are replaced on disk with a single 2-byte USN value stored once in the header; original bytes saved in the USA
- On read: NTFS verifies all replaced slots match the header USN, then patches the real bytes back
- Mismatch = partially written record → recovery from `$LogFile` (redo/undo)
- **Critical:** raw MFT reads MUST apply USA patching before parsing attributes

**LSN ($LogFile Sequence Number):**
- The LSN of the last `$LogFile` log record that modified this MFT entry
- On mount: ntfs.sys does redo/undo against `$LogFile` for any LSN higher than each record's stored LSN — this is what makes NTFS metadata journaling work

---

## 4. Attribute Types

**Quick Ref:**
Each attribute has a type code, length, flags, and data. Attributes are chained after the FILE record header.

**Full Attribute Type Table:**

| Type | Hex | Resident Default | Description |
|---|---|---|---|
| `$STANDARD_INFORMATION` | 0x10 | yes | Timestamps, DOS attribs, owner, USN |
| `$ATTRIBUTE_LIST` | 0x20 | maybe | Overflow pointers to extension records |
| `$FILE_NAME` | 0x30 | yes | DOS name + Win32 name + parent ref + duplicate timestamps |
| `$OBJECT_ID` | 0x40 | yes | GUID for shell / distributed link tracking |
| `$SECURITY_DESCRIPTOR` | 0x50 | rarely | Legacy; modern NTFS keeps SDs in `$Secure` |
| `$VOLUME_NAME` | 0x60 | yes | Only on `$Volume` |
| `$VOLUME_INFORMATION` | 0x70 | yes | Only on `$Volume`; FS version, dirty bit |
| `$DATA` | 0x80 | varies | Default unnamed = content; named = ADS |
| `$INDEX_ROOT` | 0x90 | yes | B+ tree root + small entries (directories) |
| `$INDEX_ALLOCATION` | 0xA0 | no | Non-resident B+ tree non-root nodes |
| `$BITMAP` | 0xB0 | varies | Allocation bitmap for the index |
| `$REPARSE_POINT` | 0xC0 | yes | Symlinks, junctions, dedup, cloud files |
| `$EA_INFORMATION` | 0xD0 | yes | OS/2 extended attribute summary |
| `$EA` | 0xE0 | varies | Actual EA data |
| `$LOGGED_UTILITY_STREAM` | 0x100 | varies | EFS metadata; logged via `$LogFile` |

**Attribute Record Header:**

```c
typedef struct _ATTRIBUTE_RECORD_HEADER {
    ULONG  TypeCode;            // 0x10, 0x30, 0x80, 0x90, etc.
    ULONG  RecordLength;        // total size of this attribute (header + data)
    UCHAR  FormCode;            // 0=resident, 1=non-resident
    UCHAR  NameLength;          // length in WCHARs (0 for unnamed)
    USHORT NameOffset;          // offset to attribute name (if NameLength > 0)
    USHORT Flags;               // 0x0001=COMPRESSED, 0x4000=ENCRYPTED, 0x8000=SPARSE
    USHORT Instance;            // identifier within record
    union {
        struct {                 // FormCode == 0 (resident)
            ULONG  ValueLength;
            USHORT ValueOffset;
            UCHAR  Reserved[2];
        } Resident;
        struct {                 // FormCode == 1 (non-resident)
            ULONGLONG LowestVcn;
            ULONGLONG HighestVcn;
            USHORT    MappingPairsOffset;
            USHORT    CompressionUnit;       // 0 or 4 (2^4 = 16 clusters)
            UCHAR     Reserved[4];
            ULONGLONG AllocatedLength;
            ULONGLONG FileSize;              // EOF (real)
            ULONGLONG ValidDataLength;       // VDL (initialized portion)
            ULONGLONG TotalAllocated;        // (compressed only)
        } NonResident;
    } Form;
} ATTRIBUTE_RECORD_HEADER, *PATTRIBUTE_RECORD_HEADER;
```

---

## 5. Resident vs Non-Resident

**Quick Ref:**
Small attributes live inline within the FILE record (resident). Large attributes are stored in clusters on disk and described by data runs (non-resident).

**Deep Dive:**

- **Resident:** `$STANDARD_INFORMATION` and `$FILE_NAME` are always resident. Small `$DATA` (a few hundred bytes) fits inline too. The attribute header contains `ValueLength` and `ValueOffset` pointing directly to the data.

- **Non-Resident:** When data exceeds the available space in the 1024-byte record, the attribute goes non-resident. The header contains `LowestVcn`, `HighestVcn`, `FileSize`, `ValidDataLength`, and `MappingPairsOffset` pointing to data runs.

- **Overflow:** A maximally fragmented file's `$DATA` may not fit in one record → spills to additional extension records via `$ATTRIBUTE_LIST`.

**Data Runs Encoding (MappingPairs):**

Data runs are length-prefixed varints at `MappingPairsOffset`:

- Header byte `0xXY`: X = bytes for the signed LCN delta, Y = bytes for the unsigned run length (in clusters)
- Example: `0x31 0x08 0xE8 0x03 0x00` → length=8 clusters, LCN delta=+1000 (`0x3E8`)
- A run with offset bytes all zero = sparse hole (zeroes)
- Header `0x00` terminates the run list
- Sequential decoding builds the file's extent table: list of `[LCN, runLength]` pairs

---

## 6. Alternate Data Streams (ADS)

![ADS, USN Journal & Reparse Points](assets/Lesson-06-ads-usn-reparse.svg)

**Quick Ref:**
A file's content is its unnamed `$DATA` attribute. Additional named `$DATA` attributes on the same FILE record become Alternate Data Streams.

**Deep Dive:**

```cmd
echo Hello > file.txt
echo Secret > file.txt:hidden
type file.txt                       ; "Hello"
more < file.txt:hidden              ; "Secret"
dir /R                              ; shows :hidden
```

**Programmatic access:**

```cpp
// Create/write an ADS
HANDLE h = CreateFileW(L"file.txt:hidden", GENERIC_WRITE, 0, NULL,
    CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
WriteFile(h, "Secret\n", 7, &w, NULL);
CloseHandle(h);
```

**Enumerate all streams:**

```cpp
// FindFirstStreamW / FindNextStreamW enumerate all $DATA attributes
WIN32_FIND_STREAM_DATA fsd;
HANDLE h = FindFirstStreamW(L"file.txt", FindStreamInfoStandard, &fsd, 0);
do {
    wprintf(L"%s  size=%lld\n", fsd.cStreamName, fsd.StreamSize.QuadPart);
} while (FindNextStreamW(h, &fsd));
FindClose(h);
```

**ADS uses:**
- **Zone.Identifier (MOTW)** — browser/email downloaded files
- **Malware persistence/hiding** — payload stored in ADS of legitimate file
- **EFS metadata** — stored in `$LOGGED_UTILITY_STREAM`

---

## 7. Zone.Identifier — Mark of the Web (MOTW)

**Quick Ref:**
When a browser or email client downloads a file, it writes a `Zone.Identifier` ADS containing the file's origin zone.

**Deep Dive:**

```ini
[ZoneTransfer]
ZoneId=3
ReferrerUrl=https://example.com/...
HostUrl=https://example.com/file.exe
```

| ZoneId | Meaning |
|---|---|
| 0 | Local machine |
| 1 | Intranet |
| 2 | Trusted sites |
| 3 | Internet |
| 4 | Untrusted |

**Security enforcement:**
- Office opens documents in Protected View if `ZoneId ≥ 3`
- SmartScreen warns on EXE launch
- WDAC policies can block scripts based on zone
- Office macros blocked by MOTW since 2022

**MOTW bypass techniques (adversary):**
- Save via WSL (`cp foo /mnt/c/...`) — Linux file ops don't write the ADS
- Extract from archive that doesn't propagate MOTW
- Cut+paste rather than copy (in some scenarios)
- Microsoft has been tightening MOTW propagation (archive tools propagate in Win 11)

**ADS abuse (historical):**

```cmd
type evil.exe > legit.txt:evil.exe
wmic process call create "C:\legit.txt:evil.exe"
```

Most AV now scans ADS, but corner cases (FSCTL paths, mounted shares with non-NTFS) can miss.

---

## 8. Directory Indexes (B+ Trees)

**Quick Ref:**
Directories use B+ trees keyed on `$FILE_NAME` entries. Lookup is O(log n) — fast even with millions of entries.

**Deep Dive:**

| Attribute | Role |
|---|---|
| `$INDEX_ROOT` (0x90) | Resident — holds the B+ tree root node + small entries |
| `$INDEX_ALLOCATION` (0xA0) | Non-resident — holds bigger tree nodes (INDX blocks) |
| `$BITMAP` (0xB0) | Tracks which index records are allocated |

Each index entry contains a file reference (48-bit MFT index + 16-bit sequence), the `$FILE_NAME` attribute data (name, timestamps, size), and a pointer to the child node.

INDX blocks (4096 bytes typically) also use the Update Sequence Array for torn-write detection, just like FILE records.

---

## 9. USN Change Journal

**Quick Ref:**
`$UsnJrnl:$J` is an append-only log of every file/directory change on the volume. Critical for incremental sync, AV, backup, and forensics.

**Deep Dive — USN_RECORD_V2:**

```c
typedef struct _USN_RECORD_V2 {
    DWORD         RecordLength;
    WORD          MajorVersion;           // 2
    WORD          MinorVersion;
    LARGE_INTEGER FileReferenceNumber;    // MFT entry (48-bit index + 16-bit seq)
    LARGE_INTEGER ParentFileReferenceNumber;
    USN           Usn;                    // monotonic 64-bit offset in journal
    LARGE_INTEGER TimeStamp;
    DWORD         Reason;                 // USN_REASON_* flags
    DWORD         SourceInfo;
    DWORD         SecurityId;
    DWORD         FileAttributes;
    WORD          FileNameLength;
    WORD          FileNameOffset;
    WCHAR         FileName[1];            // variable length
} USN_RECORD_V2;
```

**Reason flags:**

| Flag | Meaning |
|---|---|
| `USN_REASON_DATA_OVERWRITE` | Content modified |
| `USN_REASON_DATA_EXTEND` | File grew |
| `USN_REASON_DATA_TRUNCATION` | File shrunk |
| `USN_REASON_NAMED_DATA_OVERWRITE` | ADS write (MOTW stripping indicator) |
| `USN_REASON_FILE_CREATE` | New file created |
| `USN_REASON_FILE_DELETE` | File deleted |
| `USN_REASON_RENAME_OLD_NAME` | Old name before rename |
| `USN_REASON_RENAME_NEW_NAME` | New name after rename |
| `USN_REASON_INDEXABLE_CHANGE` | Content indexing triggered |
| `USN_REASON_BASIC_INFO_CHANGE` | Timestamps/attributes changed |
| `USN_REASON_OBJECT_ID_CHANGE` | Object ID changed |
| `USN_REASON_REPARSE_POINT_CHANGE` | Reparse point modified |
| `USN_REASON_STREAM_CHANGE` | Stream added/removed |
| `USN_REASON_CLOSE` | Always set on final entry for a transaction |

**Reading the USN Journal:**

```cpp
// Open the volume (requires admin)
HANDLE hVol = CreateFileW(L"\\\\.\\C:", GENERIC_READ,
    FILE_SHARE_READ | FILE_SHARE_WRITE,
    NULL, OPEN_EXISTING, 0, NULL);

// Query journal metadata
USN_JOURNAL_DATA journalData;
DWORD bytesReturned;
DeviceIoControl(hVol, FSCTL_QUERY_USN_JOURNAL,
    NULL, 0, &journalData, sizeof(journalData), &bytesReturned, NULL);

// Read journal entries
READ_USN_JOURNAL_DATA_V0 readData = {};
readData.StartUsn       = 0;
readData.ReasonMask     = 0xFFFFFFFF;        // all reasons
readData.UsnJournalID   = journalData.UsnJournalID;
readData.BytesToWaitFor  = 0;

BYTE buffer[4096];
DWORD bytes;
DeviceIoControl(hVol, FSCTL_READ_USN_JOURNAL,
    &readData, sizeof(readData),
    buffer, sizeof(buffer), &bytes, NULL);

// First 8 bytes = next USN to read; followed by USN_RECORD_V2 entries
USN nextUsn = *(USN*)buffer;
USN_RECORD_V2* rec = (USN_RECORD_V2*)(buffer + 8);
while ((BYTE*)rec < buffer + bytes) {
    // Process rec: rec->FileName, rec->Reason, rec->TimeStamp, etc.
    rec = (USN_RECORD_V2*)((BYTE*)rec + rec->RecordLength);
}
```

**Used by:** OneDrive (sync), DFSR (replication), AV (incremental scan), backup (incremental snapshots), forensics (timeline of all changes).

---

## 10. Reparse Points

**Quick Ref:**
A file/directory with a `$REPARSE_POINT` attribute. The tag determines which handler processes it.

**Deep Dive:**

| Tag | Purpose |
|---|---|
| `IO_REPARSE_TAG_SYMLINK` | Symbolic link |
| `IO_REPARSE_TAG_MOUNT_POINT` | Junction (NTFS-only volume mount) |
| `IO_REPARSE_TAG_DEDUP` | Deduplicated (chunks stored elsewhere) |
| `IO_REPARSE_TAG_APPEXECLINK` | UWP execution link |
| `IO_REPARSE_TAG_CLOUD_*` | OneDrive / cloud files (Files On-Demand) |

**Behavior:**
- `CreateFile` **without** `FILE_FLAG_OPEN_REPARSE_POINT` → FltMgr dispatches to the appropriate handler (symlink followed, junction resolved, etc.)
- `CreateFile` **with** `FILE_FLAG_OPEN_REPARSE_POINT` → raw reparse data returned, no handler dispatch

**FSCTLs:** `FSCTL_GET_REPARSE_POINT` (read), `FSCTL_SET_REPARSE_POINT` (write), `FSCTL_DELETE_REPARSE_POINT` (remove)

---

## 11. Compression / Sparse / EFS

**Quick Ref:**
`$STANDARD_INFORMATION.Flags` indicates COMPRESSED, SPARSE, or ENCRYPTED.

| Feature | Mechanism |
|---|---|
| **Compression** | LZNT1 algorithm on 16-cluster blocks. Compressed clusters stored inline; freed clusters returned to `$Bitmap`. |
| **Sparse files** | Unwritten regions don't allocate clusters. Data runs encode sparse holes (LCN delta = 0). |
| **EFS** | Per-file encryption using `$LOGGED_UTILITY_STREAM:$EFS`. Key material stored in attribute, actual encryption via FIPS-approved symmetric cipher. |

---

## 12. On-Disk Record Structures

**Quick Ref:**
The exact byte layouts NTFS writes to disk. Field offsets are stable across NTFS versions (3.0, 3.1).

**FILE_RECORD_SEGMENT_HEADER** — see Section 3.

**ATTRIBUTE_RECORD_HEADER** — see Section 4.

**Deep Dive — Key Offsets:**

| Structure | Offset | Field |
|---|---|---|
| FILE record | +0x00 | `"FILE"` magic (0x46494C45) |
| FILE record | +0x08 | LSN (last $LogFile entry that touched this record) |
| FILE record | +0x10 | Sequence number (anti-reuse guard) |
| FILE record | +0x14 | FirstAttributeOffset (usually 0x38 on NTFS 3.1) |
| FILE record | +0x16 | Flags (in-use 0x01, directory 0x02) |
| FILE record | +0x2C | MftRecordIndex (self-reference, 3.1+) |
| Attribute | +0x00 | TypeCode (0x10, 0x30, 0x80...) |
| Attribute | +0x04 | RecordLength |
| Attribute | +0x08 | FormCode (0=resident, 1=non-resident) |
| Attribute | +0x0A | Flags (COMPRESSED 0x0001, ENCRYPTED 0x4000, SPARSE 0x8000) |
| Non-resident | +0x10 | LowestVcn |
| Non-resident | +0x18 | HighestVcn |
| Non-resident | +0x20 | MappingPairsOffset (data runs start here) |
| Non-resident | +0x30 | FileSize (real EOF) |
| Non-resident | +0x38 | ValidDataLength (VDL — initialized portion) |

---

## 13. FSCTL Code Quick-Reference

| FSCTL | Function # | Purpose |
|---|---|---|
| `FSCTL_GET_VOLUME_BITMAP` | 27 | Read `$Bitmap` (cluster allocation) |
| `FSCTL_GET_NTFS_VOLUME_DATA` | 25 | Volume params + MFT location |
| `FSCTL_GET_NTFS_FILE_RECORD` | 26 | Read raw MFT record by index |
| `FSCTL_GET_RETRIEVAL_POINTERS` | 28 | Data runs for a file (extents) |
| `FSCTL_MOVE_FILE` | 29 | Defrag — move clusters |
| `FSCTL_QUERY_USN_JOURNAL` | 61 | Journal metadata |
| `FSCTL_READ_USN_JOURNAL` | 46 | Drain change events |
| `FSCTL_ENUM_USN_DATA` | 44 | Walk all USN records by FRN |
| `FSCTL_CREATE_USN_JOURNAL` | 51 | (Re)create journal |
| `FSCTL_DELETE_USN_JOURNAL` | 62 | Delete journal — often abused for evidence destruction |
| `FSCTL_GET_REPARSE_POINT` | 42 | Read reparse tag + data |
| `FSCTL_SET_REPARSE_POINT` | 41 | Write reparse tag + data |
| `FSCTL_DELETE_REPARSE_POINT` | 43 | Remove reparse attribute |
| `FSCTL_SET_OBJECT_ID` | 114 | Set `$OBJECT_ID` attribute |
| `FSCTL_QUERY_FILE_LAYOUT` | 228 | Combined extents + attribute info (NTFS 3.1+) |
| `FSCTL_SET_SPARSE` | 49 | Mark `$DATA` sparse |
| `FSCTL_SET_ZERO_DATA` | 50 | Punch a hole / zero a region |
| `FSCTL_SET_COMPRESSION` | 16 | Enable/disable LZNT1 |
| `FSCTL_FILESYSTEM_GET_STATISTICS` | 24 | Per-FS perf counters (cache hit ratio etc.) |
| `FSCTL_DUPLICATE_EXTENTS_TO_FILE` | 209 | ReFS/CoW block clone |
| `FSCTL_USN_TRACK_MODIFIED_RANGES` | — | Backup: changed byte ranges, not just changed files |

---

## 14. Code — ntfs-volume-data.cpp (Volume Parameters)

Reads structural parameters NTFS keeps in `$Volume` and the volume's in-memory VCB: bytes per sector, bytes per cluster, total clusters, MFT start LCN, MFT record size, and MFT free/used record counts.

```cpp
// cl /EHsc /W4 ntfs-volume-data.cpp
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winioctl.h>
#include <cstdio>

int wmain(int argc, wchar_t** argv) {
    const wchar_t* vol = (argc >= 2) ? argv[1] : L"\\\\.\\C:";

    // Open the volume — requires admin privileges
    HANDLE h = CreateFileW(vol, GENERIC_READ,
        FILE_SHARE_READ | FILE_SHARE_WRITE,
        NULL, OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        fprintf(stderr, "CreateFile(%S) failed: %lu (admin required)\n",
            vol, GetLastError());
        return 1;
    }

    NTFS_VOLUME_DATA_BUFFER vd{};
    DWORD ret = 0;
    // FSCTL_GET_NTFS_VOLUME_DATA — NTFS-specific, fails on ReFS/FAT
    if (!DeviceIoControl(h, FSCTL_GET_NTFS_VOLUME_DATA,
            NULL, 0, &vd, sizeof(vd), &ret, NULL)) {
        fprintf(stderr, "FSCTL_GET_NTFS_VOLUME_DATA failed: %lu "
            "(volume must be NTFS)\n", GetLastError());
        CloseHandle(h);
        return 2;
    }

    printf("Volume          : %S\n", vol);
    printf("SerialNumber    : 0x%016llX\n", vd.VolumeSerialNumber.QuadPart);
    printf("BytesPerSector  : %lu\n", vd.BytesPerSector);
    printf("BytesPerCluster : %lu\n", vd.BytesPerCluster);
    printf("SectorsPerCluster : %lu\n",
        vd.BytesPerCluster / vd.BytesPerSector);
    printf("TotalClusters   : %lld\n", vd.TotalClusters.QuadPart);
    printf("FreeClusters    : %lld\n", vd.FreeClusters.QuadPart);
    // MFT start LCN → byte offset = LCN * BytesPerCluster
    printf("MFT start LCN   : %lld  (byte offset 0x%llX)\n",
        vd.MftStartLcn.QuadPart,
        vd.MftStartLcn.QuadPart * vd.BytesPerCluster);
    printf("MftValidDataLen : %lld bytes (~%lld records)\n",
        vd.MftValidDataLength.QuadPart,
        vd.MftValidDataLength.QuadPart / vd.BytesPerFileRecordSegment);
    printf("Record size     : %lu bytes\n", vd.BytesPerFileRecordSegment);
    printf("Clusters/Record : %lu\n", vd.ClustersPerFileRecordSegment);
    printf("Mft2 start LCN  : %lld (mirror)\n", vd.Mft2StartLcn.QuadPart);

    CloseHandle(h);
    return 0;
}
```

**Notes:**
- Opening `\\.\C:` requires admin
- `BytesPerFileRecordSegment` is almost always 1024 even when clusters are 4096 — NTFS doesn't waste a whole cluster per MFT entry
- `MftStartLcn * BytesPerCluster` gives the exact byte offset where `$MFT`'s first record lives — you can `SetFilePointerEx` to it and `ReadFile` 1024 bytes to see the literal `"FILE"` magic
- MFT mirror (`Mft2StartLcn`) is usually placed near volume midpoint so a single regional failure can't destroy both copies

---

## 15. Code — query-file-layout.cpp (FSCTL_QUERY_FILE_LAYOUT)

Modern (NTFS 3.1, Win 10) replacement for hand-walking the MFT. Returns extents, streams, names, and attribute flags in a single call.

```cpp
// cl /EHsc /W4 query-file-layout.cpp
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winioctl.h>
#include <cstdio>

#ifndef FSCTL_QUERY_FILE_LAYOUT
#define FSCTL_QUERY_FILE_LAYOUT CTL_CODE(FILE_DEVICE_FILE_SYSTEM, 228, METHOD_NEITHER, FILE_ANY_ACCESS)
#endif

// Input/output structures for FSCTL_QUERY_FILE_LAYOUT
typedef struct _QUERY_FILE_LAYOUT_INPUT {
    ULONG NumberOfPairs;
    ULONG Flags;
    ULONG FilterType;
    ULONG Reserved;
    union { ULARGE_INTEGER StartFileReferenceNumber; struct { ULONGLONG L; }; };
    LARGE_INTEGER Pair[1];
} QUERY_FILE_LAYOUT_INPUT;

typedef struct _QUERY_FILE_LAYOUT_OUTPUT {
    ULONG FileEntryCount;     // number of files in this batch
    ULONG FirstFileOffset;    // offset to first file entry
    ULONG Flags;
    ULONG Reserved;
} QUERY_FILE_LAYOUT_OUTPUT;

#define QUERY_FILE_LAYOUT_RESTART                       0x00000001
#define QUERY_FILE_LAYOUT_INCLUDE_NAMES                 0x00000002
#define QUERY_FILE_LAYOUT_INCLUDE_STREAMS               0x00000004
#define QUERY_FILE_LAYOUT_INCLUDE_EXTENTS               0x00000008
#define QUERY_FILE_LAYOUT_INCLUDE_ATTRIBUTE_INFORMATION 0x00000020

int wmain(int argc, wchar_t** argv) {
    const wchar_t* vol = (argc >= 2) ? argv[1] : L"\\\\.\\C:";
    HANDLE h = CreateFileW(vol, GENERIC_READ,
        FILE_SHARE_READ | FILE_SHARE_WRITE,
        NULL, OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        fprintf(stderr, "CreateFile %S: %lu (admin required)\n", vol, GetLastError());
        return 1;
    }

    BYTE output[65536];
    QUERY_FILE_LAYOUT_INPUT input{};
    input.NumberOfPairs = 0;
    // Request names, streams, extents, and attribute info
    input.Flags = QUERY_FILE_LAYOUT_RESTART
                | QUERY_FILE_LAYOUT_INCLUDE_NAMES
                | QUERY_FILE_LAYOUT_INCLUDE_STREAMS
                | QUERY_FILE_LAYOUT_INCLUDE_EXTENTS
                | QUERY_FILE_LAYOUT_INCLUDE_ATTRIBUTE_INFORMATION;

    DWORD bytes = 0;
    int iter = 0;
    // Iterate batches until ERROR_HANDLE_EOF
    while (DeviceIoControl(h, FSCTL_QUERY_FILE_LAYOUT,
            &input, sizeof(input), output, sizeof(output), &bytes, NULL)) {
        auto* hdr = (QUERY_FILE_LAYOUT_OUTPUT*)output;
        printf("[iter %d] files in batch: %lu (flags=0x%lX)\n",
            iter, hdr->FileEntryCount, hdr->Flags);
        if (++iter > 3) break;   // limit output for demo
        input.Flags &= ~QUERY_FILE_LAYOUT_RESTART;  // clear restart flag for continuation
    }
    DWORD err = GetLastError();
    if (err != ERROR_HANDLE_EOF)
        fprintf(stderr, "QUERY_FILE_LAYOUT terminated: %lu\n", err);

    CloseHandle(h);
    return 0;
}
```

**Notes:**
- `FSCTL_QUERY_FILE_LAYOUT` is faster than per-record `FSCTL_GET_NTFS_FILE_RECORD` — returns extents, streams, names, and attribute flags in one call
- Forensics tools (MFTECmd) prefer this approach
- Refuses non-NTFS volumes and requires admin (raw volume access)

---

## 16. Forensics

**Quick Ref:**
NTFS provides multiple timestamp sources and change logs for forensic analysis.

**Deep Dive — Timestamp Sources:**

| Source | Tamperable? | Notes |
|---|---|---|
| `$STANDARD_INFORMATION` timestamps | **Yes** — `SetFileTime` API freely modifies | Modified/Accessed/Created/EntryModified |
| `$FILE_NAME` timestamps | **Hard** — only changed by FS on rename/move | Duplicate timestamps in directory index entries |
| USN Journal (`$UsnJrnl:$J`) | Append-only | Every change with timestamp; can be deleted wholesale |
| `$LogFile` | Recent only | Last few minutes of transactions; redo/undo data |
| Recycle Bin metadata | — | `$Recycle.Bin\<SID>` contains deletion metadata |

**Tools:** MFTECmd (Eric Zimmerman), analyzeMFT (David Kovar), The Sleuth Kit (TSK), `FSCTL_GET_NTFS_FILE_RECORD` for raw record reads.

**Forensic comparison:** Mismatch between `$STANDARD_INFORMATION` and `$FILE_NAME` timestamps is a strong indicator of timestomping (deliberate timestamp manipulation by malware).

---

## 17. APIs

| API | Use |
|---|---|
| `CreateFile` | Open / create files |
| `DeviceIoControl(FSCTL_*)` | Low-level FS operations |
| `FSCTL_GET_NTFS_FILE_RECORD` | Read raw MFT record |
| `FSCTL_GET_VOLUME_BITMAP` | `$Bitmap` |
| `FSCTL_QUERY_USN_JOURNAL` | USN journal info |
| `FSCTL_READ_USN_JOURNAL` | Read USN entries |
| `FSCTL_GET_REPARSE_POINT` | Read reparse data |
| `FSCTL_SET_REPARSE_POINT` | Write reparse |
| `FindFirstStreamW` / `FindNextStreamW` | Enumerate ADS |
| `FSCTL_QUERY_FILE_LAYOUT` | Modern MFT walk (Win 10+) |

---

## 18. Version Differences

| Version | Changes |
|---|---|
| **NTFS 1.0/1.1** (NT 3.5x) | No compression, single `$DATA`, no reparse points |
| **NTFS 3.0** (Win 2000) | Added EFS, sparse files, reparse points, quotas, `$Secure` |
| **NTFS 3.1** (XP+) | MFT record self-reference field, larger USN journal records |
| **USN_RECORD_V3** (Win 8) | 128-bit file references (ReFS compat) |
| **USN_RECORD_V4** (Win 10) | Range tracking — changed byte ranges, not just changed-file flags |
| **FSCTL_USN_TRACK_MODIFIED_RANGES** | Backup software: identify changed byte ranges |
| **ReFS** | Same I/O Manager / FltMgr interfaces; different on-disk layout (B+ trees, CoW, integrity streams, no ADS) |
| **DirectStorage** (Win 11) | NTFS gained uncached fast paths for game asset streaming |

---

## 19. TxF (Deprecated)

Transactional NTFS (`CreateTransaction`, `CreateFileTransacted`). Available in NTFS 3.x, deprecated starting Win 8. Uses `$RmMetadata` in `$Extend`. ReFS is the future direction for transactional file semantics.

---

## 20. Detection / EDR Angle

| Signal | Detail |
|---|---|
| **ADS write on EXE/DLL** | `USN_REASON_NAMED_DATA_OVERWRITE` — strong indicator of Zone.Identifier manipulation or payload staging |
| **USN journal deletion** | `fsutil usn deletejournal /D` removes forensic evidence; EDRs watch the `FSCTL_DELETE_USN_JOURNAL` IOCTL |
| **$Bitmap queries on every volume** | Recon pattern — some ransomware uses this to find large user data extents |
| **MFT record reuse race** | File deleted and immediately recreated reuses same MFT index; sequence number is the only disambiguator |
| **$LogFile truncation** | `fsutil resource setlog` reduces forensic coverage; rare and worth alerting |
| **Timestomping** | Mismatch between `$STANDARD_INFORMATION` and `$FILE_NAME` timestamps indicates deliberate manipulation |

---

## 21. WinDbg / Inspection Commands

```
0: kd> !ntfs                                   // NTFS-specific extension commands
0: kd> dt ntfs!_FILE_RECORD_SEGMENT_HEADER <addr>  // dump MFT record header
0: kd> dt ntfs!_ATTRIBUTE_RECORD_HEADER <addr>     // dump attribute header

// From user-mode (fsutil):
fsutil fsinfo ntfsinfo C:                      // volume params (MFT zone, cluster size)
fsutil usn queryjournal C:                     // USN journal metadata
fsutil usn readjournal C:                      // dump journal entries
fsutil file layout C:\test.txt                 // file extents + attributes
fsutil reparsepoint query C:\link              // reparse point data

// From admin PowerShell:
Get-Volume C | Format-List                     // volume info
[System.IO.File]::GetAttributes("C:\file")     // check NTFS attributes
cmd /c "dir /R C:\Downloads\file.exe"          // show ADS
```

---

## 22. Pitfalls

| # | Pitfall | Detail |
|---|---|---|
| 1 | **Computing file size from AllocatedSize** | Wrong for sparse/compressed files. Use the non-resident header's `FileSize` field. |
| 2 | **Trusting `$STANDARD_INFORMATION` timestamps** | `SetFileTime` writes these freely. `$FILE_NAME` timestamps are tougher to backdate. |
| 3 | **Iterating MFT linearly** | Sparse records exist. Check the in-use flag (0x01 in Flags) — skip records without it. |
| 4 | **Forgetting USA patching** | Raw MFT reads have last 2 bytes of every 512-byte sector replaced with the USN value. Patch them back from the USA before parsing. |
| 5 | **FSCTL_GET_NTFS_FILE_RECORD rounding** | IOCTL aligns to a 16-record boundary. Returned `FileReferenceNumber` may differ from requested — iterate by parsing returned records. |

---

## 23. Extra — ADS Stream Enumerator (Forensic/Offensive)

Enumerate all Alternate Data Streams on files in a directory. Useful for finding hidden payloads and Zone.Identifier marks.

```cpp
// ads-enum.cpp — find all ADS on files in a directory
// Forensic tool: detect hidden payloads, MOTW, EFS metadata
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <cstdio>

void EnumerateADS(const wchar_t* filePath) {
    WIN32_FIND_STREAM_DATA fsd;
    // FindFirstStreamW returns all $DATA streams (unnamed + named)
    HANDLE h = FindFirstStreamW(filePath, FindStreamInfoStandard, &fsd, 0);
    if (h == INVALID_HANDLE_VALUE) return;

    int streamCount = 0;
    do {
        // Skip the default unnamed stream "::$DATA"
        if (wcscmp(fsd.cStreamName, L"::$DATA") != 0) {
            wprintf(L"  %s  → %s  (%lld bytes)\n",
                filePath, fsd.cStreamName, fsd.StreamSize.QuadPart);
            streamCount++;
        }
    } while (FindNextStreamW(h, &fsd));
    FindClose(h);

    if (streamCount == 0) return;
    // Check specifically for Zone.Identifier (MOTW)
    wchar_t zonePath[MAX_PATH];
    swprintf_s(zonePath, L"%s:Zone.Identifier", filePath);
    HANDLE hz = CreateFileW(zonePath, GENERIC_READ, FILE_SHARE_READ,
        NULL, OPEN_EXISTING, 0, NULL);
    if (hz != INVALID_HANDLE_VALUE) {
        char buf[512] = {};
        DWORD read;
        ReadFile(hz, buf, sizeof(buf) - 1, &read, NULL);
        printf("    [MOTW content]: %s\n", buf);
        CloseHandle(hz);
    }
}

int wmain(int argc, wchar_t** argv) {
    const wchar_t* dir = (argc >= 2) ? argv[1] : L"C:\\Users\\*";
    WIN32_FIND_DATAW fd;
    HANDLE hFind = FindFirstFileW(dir, &fd);
    if (hFind == INVALID_HANDLE_VALUE) { wprintf(L"No files found\n"); return 1; }

    // Extract directory path for constructing full paths
    wchar_t basePath[MAX_PATH];
    wcscpy_s(basePath, dir);
    wchar_t* slash = wcsrchr(basePath, L'\\');
    if (slash) *(slash + 1) = L'\0';

    do {
        if (fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) continue;
        wchar_t fullPath[MAX_PATH];
        swprintf_s(fullPath, L"%s%s", basePath, fd.cFileName);
        EnumerateADS(fullPath);
    } while (FindNextFileW(hFind, &fd));
    FindClose(hFind);
    return 0;
}
```

---

## 24. Extra — USN Journal Monitor (Real-Time Change Watcher)

Monitor the USN journal for real-time file change events. Useful for forensics (live timeline), EDR (detect suspicious file ops), and sync engines.

```cpp
// usn-monitor.cpp — real-time USN journal monitor
// Watch for file creates, deletes, renames, ADS writes
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winioctl.h>
#include <cstdio>

const char* ReasonString(DWORD reason) {
    if (reason & 0x00000001) return "DATA_OVERWRITE";
    if (reason & 0x00000002) return "DATA_EXTEND";
    if (reason & 0x00000004) return "DATA_TRUNCATION";
    if (reason & 0x00000010) return "NAMED_DATA_OVERWRITE";  // ADS write
    if (reason & 0x00000100) return "FILE_CREATE";
    if (reason & 0x00000200) return "FILE_DELETE";
    if (reason & 0x00001000) return "RENAME_OLD";
    if (reason & 0x00002000) return "RENAME_NEW";
    if (reason & 0x00004000) return "INDEXABLE_CHANGE";
    if (reason & 0x00008000) return "BASIC_INFO_CHANGE";
    if (reason & 0x80000000) return "CLOSE";
    return "OTHER";
}

int wmain() {
    HANDLE hVol = CreateFileW(L"\\\\.\\C:", GENERIC_READ,
        FILE_SHARE_READ | FILE_SHARE_WRITE,
        NULL, OPEN_EXISTING, 0, NULL);
    if (hVol == INVALID_HANDLE_VALUE) {
        fprintf(stderr, "Open volume failed: %lu (admin required)\n", GetLastError());
        return 1;
    }

    // Query journal to get current USN (start from "now")
    USN_JOURNAL_DATA jd;
    DWORD br;
    DeviceIoControl(hVol, FSCTL_QUERY_USN_JOURNAL,
        NULL, 0, &jd, sizeof(jd), &br, NULL);

    READ_USN_JOURNAL_DATA_V0 rd = {};
    rd.StartUsn     = jd.NextUsn;         // start from current position
    rd.ReasonMask   = 0xFFFFFFFF;
    rd.UsnJournalID = jd.UsnJournalID;
    rd.BytesToWaitFor = 1;                // block until at least 1 byte available

    BYTE buf[65536];
    printf("Monitoring USN journal on C:\\ (Ctrl+C to stop)...\n");

    while (TRUE) {
        DWORD bytes;
        if (!DeviceIoControl(hVol, FSCTL_READ_USN_JOURNAL,
                &rd, sizeof(rd), buf, sizeof(buf), &bytes, NULL)) {
            fprintf(stderr, "Read failed: %lu\n", GetLastError());
            break;
        }

        USN nextUsn = *(USN*)buf;
        USN_RECORD_V2* rec = (USN_RECORD_V2*)(buf + sizeof(USN));
        while ((BYTE*)rec < buf + bytes) {
            wprintf(L"  USN=%lld  MFT=%lld  %-20s  %.*s\n",
                rec->Usn,
                rec->FileReferenceNumber.QuadPart & 0x0000FFFFFFFFFFFF,
                // Extract primary reason
                L"", 0, L"");
            printf("    reason=0x%08lX (%s)  name=%.*S\n",
                rec->Reason, ReasonString(rec->Reason),
                rec->FileNameLength / 2,
                (WCHAR*)((BYTE*)rec + rec->FileNameOffset));
            rec = (USN_RECORD_V2*)((BYTE*)rec + rec->RecordLength);
        }
        rd.StartUsn = nextUsn;
    }

    CloseHandle(hVol);
    return 0;
}
```

---

## 25. FAQ

| Question | Answer |
|---|---|
| Can a file have multiple unnamed `$DATA` attributes? | No. Only one unnamed `$DATA` per FILE record. Additional named `$DATA` = ADS. |
| What happens if the MFT gets fragmented? | NTFS still works but performance degrades. The MFT zone (reserved space around `$MFT`) helps prevent this. |
| Can I modify `$FILE_NAME` timestamps? | Not via standard APIs. Only the filesystem modifies them on rename/move. This is why forensics compares both timestamp sets. |
| Does ReFS have ADS? | No. ReFS dropped ADS support. Zone.Identifier and other ADS-dependent features don't work on ReFS volumes. |
| Is the USN journal bounded? | Yes. NTFS wraps around, overwriting old entries when the journal reaches its configured maximum size. |
