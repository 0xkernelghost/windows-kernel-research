# Lesson 07 — Other File Systems (ReFS, FAT/exFAT, CDFS/UDFS)

![ReFS Architecture — Minstore, CoW and Block Clone](assets/Lesson-07-refs-architecture.svg)

---

## 1. ReFS — Resilient File System

**Quick Ref:**
Win Server 2012+ / Win 10+. Designed for high-integrity, large-scale storage. Driver: `refs.sys` (also `refsv1.sys` / `refsv2.sys` variants).

**Key features:**

- **Copy-on-write metadata** — no in-place updates, never partially-updated structures
- **Integrity streams** — optional per-block CRC-64 checksums; auto-heal on mirrored Storage Spaces
- **B+ trees for everything** (Minstore engine) — volume, directories, extent maps, checksums
- **Block clone** — instantaneous file copies via shared extent pointers (`FSCTL_DUPLICATE_EXTENTS_TO_FILE`)

**Not supported:** ADS, EFS, compression, quotas, hardlinks, page file, boot volumes (mostly).

**Use cases:** Hyper-V VHDX storage, backup targets, file servers (data volumes), Dev Drive (Win 11 24H2).

**Deep Dive — Minstore B+ Tree Engine:**

ReFS's "everything is a B+ tree" is implemented by Minstore, a transactional B+ tree engine:

| Property | Description |
|---|---|
| Node size | 16 KB (aligned with NVMe/SSD page geometry) |
| Fanout | 256–1024 children per internal node |
| Depth | ≤ 4 even for petabyte volumes |
| Allocation | `refs!RefspAllocateBlock` from per-band bitmap; freed blocks never reused until checkpoint |
| Atomicity | Updates batched into a transaction; commit writes a single root-pointer update |
| Sharing | Two trees can share unmodified pages — basis for block clone |

The volume root is a single tree called the **Object Table**, mapping internal object IDs to their respective trees (file extent maps, directory contents, security descriptors, integrity-stream metadata).

**CreateFileW on ReFS path:**

1. `refs.sys` walks the directory tree (rooted at parent's object ID) to find `foo.txt`'s object ID
2. Looks up that object ID in the Object Table
3. Walks the resulting tree to materialize file metadata
4. Returns a `FILE_OBJECT` linked to the file's extent map root
5. The entire walk is read-only and shared with concurrent opens — no locking until write

---

## 2. ReFS — Copy-on-Write Metadata

**Quick Ref:**
ReFS never edits a metadata page in place. It writes a new copy, then atomically swaps a single parent pointer. Write-tear impossible by construction.

**Deep Dive — NTFS vs ReFS metadata update:**

| Step | NTFS | ReFS |
|---|---|---|
| 1 | Write redo record to `$LogFile` | Allocate new metadata page |
| 2 | Update metadata page **in place** | Write updated data to new page |
| 3 | (if crash → redo/undo from `$LogFile`) | Atomically swap parent pointer to new page |
| 4 | — | Old page freed at next checkpoint |

- NTFS relies on `$LogFile` journal for crash recovery — metadata can be partially written
- ReFS CoW design means the old page is always valid until the atomic parent-pointer swap completes
- No `$LogFile` equivalent needed — CoW IS the journal
- `chkdsk` does not apply to ReFS — use `refsutil salvage` for catastrophic metadata loss

---

## 3. ReFS — Block Clone

**Quick Ref:**
`FSCTL_DUPLICATE_EXTENTS_TO_FILE` shares underlying extent pointers between source and destination. A 50 GB VHDX "copy" finishes in milliseconds with zero extra disk usage.

**Deep Dive:**

```cpp
// Block clone — instantaneous file copy on ReFS
// Only works on ReFS volumes; returns ERROR_INVALID_FUNCTION on NTFS
DUPLICATE_EXTENTS_DATA d = {0};
d.FileHandle      = srcHandle;                    // source file handle (GENERIC_READ)
d.SourceFileOffset.QuadPart = srcOffset;          // byte offset in source
d.TargetFileOffset.QuadPart = dstOffset;          // byte offset in destination
d.ByteCount.QuadPart        = lengthInBytes;      // range to clone
// DeviceIoControl on DESTINATION handle
DeviceIoControl(dstHandle,                        // destination file (GENERIC_WRITE)
    FSCTL_DUPLICATE_EXTENTS_TO_FILE,              // block clone IOCTL
    &d, sizeof(d),                                // input: source info
    NULL, 0, &bytesRet, NULL);                    // no output
// Result: extent pointers shared, share-count incremented
// First write to either side triggers CoW page-allocation
```

**Backup tool pattern:** Clone a 500 GB VHDX baseline, then write 20 GB of incremental diff = exactly 20 GB extra disk usage, not 520 GB. Hyper-V checkpoints exploit this aggressively.

---

## 4. ReFS — Integrity Streams

**Quick Ref:**
Files marked with `FILE_ATTRIBUTE_INTEGRITY_STREAM` have per-block CRC-64 checksums stored in a separate Minstore tree. Auto-heal on mirrored Storage Spaces.

**Deep Dive:**

- Enable via `FSCTL_SET_INTEGRITY_INFORMATION`
- On read: ReFS verifies CRC-64 **before** returning data to caller
- Checksum miss on mirrored Storage Space → read mirror copy → verify that checksum → if good, rewrite bad side
- The entire flow is invisible to the application — `ReadFile` either succeeds with good data or fails with `STATUS_FILE_CORRUPT_ERROR`

**NTFS comparison:** NTFS does NOT checksum data blocks at all — only some metadata via `$LogFile`. Silent disk corruption returns silently corrupt bytes. This is the fundamental integrity gap ReFS addresses.

---

## 5. FAT32

![Windows File System Ecosystem — Drivers and Dispatch](assets/Lesson-07-fs-ecosystem.svg)

**Quick Ref:**
Legacy filesystem. Still used for EFI System Partition (ESP), USB thumb drives (cross-OS compat), older devices. Driver: `fastfat.sys`.

**Deep Dive — On-Disk Layout:**

| Region | Sectors | Contents |
|---|---|---|
| BPB / Boot sector | 0 | Signature `0xAA55`, BIOS Parameter Block, FAT geometry |
| FSInfo | 1 | Free cluster count + next-free hint (FAT32-only) |
| Reserved | 2 → `BPB.RsvdSecCnt` | Bootloader continuation |
| FAT #1 | start → start + FATSz | 32-bit cluster-chain table |
| FAT #2 | start + FATSz | Identical copy of FAT #1 |
| Root directory | first data cluster | 32-byte directory entries (8.3 + LFN) |
| Data clusters | rest | File contents |

**FAT Entry Values (32-bit, low 28 bits meaningful):**

| Value | Meaning |
|---|---|
| `0x00000000` | Free cluster |
| `0x00000001` | Reserved (never used) |
| `0x00000002–0x0FFFFFEF` | Next cluster in chain |
| `0x0FFFFFF7` | Bad cluster |
| `0x0FFFFFF8–0x0FFFFFFF` | End-of-chain marker |

**Directory Entry (32 bytes):**

| Offset | Size | Field |
|---|---|---|
| 0 | 11 | 8.3 filename |
| 11 | 1 | Attributes (read-only, hidden, system, volume, directory, archive) |
| 12 | 1 | Case bits |
| 13 | 1 | Creation time tenths |
| 14 | 2 | Create time |
| 16 | 2 | Create date |
| 18 | 2 | Access date |
| 20 | 2 | First cluster high (FAT32 only) |
| 22 | 2 | Modify time |
| 24 | 2 | Modify date |
| 26 | 2 | First cluster low |
| 28 | 4 | File size (32-bit unsigned) |

Long filenames are encoded as a chain of fake-attribute (`0x0F`) entries before the real entry, each carrying 13 UTF-16 code units.

**The 4 GB file-size cap is hard** — bytes 28–31 of the directory entry are a 32-bit unsigned. No extension mechanism exists. This single limit is the entire reason exFAT was created.

**FAT32 BPB Structure:**

```c
#pragma pack(push, 1)
typedef struct _FAT32_BPB {
    BYTE  jmp[3];           // Jump instruction
    char  oem[8];           // "MSDOS5.0" / "MSWIN4.1" / "mkfs.fat"
    WORD  bytesPerSec;      // Almost always 512
    BYTE  secPerClus;       // 1, 2, 4, 8, 16, 32, 64, 128
    WORD  reservedSec;      // Sectors before first FAT
    BYTE  numFats;          // Usually 2
    WORD  rootEntCnt;       // 0 on FAT32
    WORD  totSec16;         // 0 on FAT32
    BYTE  media;            // 0xF8 = fixed disk
    WORD  fatSz16;          // 0 on FAT32
    WORD  secPerTrk;        // CHS geometry
    WORD  numHeads;         // CHS geometry
    DWORD hiddSec;          // Hidden sectors before partition
    DWORD totSec32;         // Total sectors on volume
    DWORD fatSz32;          // Sectors per FAT
    WORD  extFlags;         // FAT mirroring flags
    WORD  fsVer;            // FS version (usually 0)
    DWORD rootClus;         // First cluster of root directory (usually 2)
    WORD  fsInfo;           // FSInfo sector number (usually 1)
    WORD  bkBootSec;        // Backup boot sector location
    BYTE  reserved[12];
    BYTE  drvNum;           // BIOS drive number
    BYTE  reserved1;
    BYTE  bootSig;          // 0x29 = extended boot signature
    DWORD volId;            // Volume serial number
    char  volLabel[11];     // Volume label (space-padded)
    char  fsType[8];        // "FAT32   " (informational, not authoritative)
} FAT32_BPB;
#pragma pack(pop)
```

---

## 6. exFAT

**Quick Ref:**
Microsoft 2006. Designed for larger flash media (SD cards, big USB drives). Driver: `exfat.sys`. Royalty-free since 2019.

**Deep Dive — exFAT vs FAT32:**

| Aspect | FAT32 | exFAT |
|---|---|---|
| Max file size | 4 GB - 1 | 16 EB (effectively unlimited) |
| Max volume | 2 TB practical | 128 PB |
| Cluster bitmap | None (scan the FAT) | Explicit allocation bitmap — O(1) free-cluster query |
| Upcase table | Implicit/locale | Explicit on-disk `0x82` system file |
| Timestamp resolution | 2 seconds | 10 ms |
| LFN encoding | UTF-16 chain hack | UTF-16 native in directory entry |
| Hash | None | Per-name 16-bit hash for faster lookup |
| TexFAT | n/a | Optional dual-FAT transactional variant |

exFAT was patent-encumbered until Microsoft open-sourced the spec in 2019 and contributed a Linux driver. macOS shipped support in 2011. De-facto interchange FS for >32 GB removable media.

**FS identification from sector 0:** exFAT writes `"EXFAT   "` at offset 3 and zeroes most BPB fields. NTFS writes `"NTFS    "` at offset 3. FAT32 uses the `fsType` field (informational only).

---

## 7. CDFS / ISO 9660 / UDF

**Quick Ref:**
Optical media filesystems. Read-only or read-mostly.

| FS | Driver | Use Case | Notable |
|---|---|---|---|
| CDFS (ISO 9660) | `cdfs.sys` | CD-ROM data tracks | + Microsoft Joliet long-name extension |
| UDF | `udfs.sys` | DVD, Blu-ray, packet-write | Versions 1.02–2.60; rewritable via packet writing |
| CDFS-XA | `cdfs.sys` | Enhanced CDs | Mixed-mode audio + data |

File APIs work identically — the driver reports its name through `FileFsAttributeInformation` so portable code can detect "this is a read-only optical FS".

---

## 8. SMB / Network Redirector

**Quick Ref:**
Not a local filesystem but exposed like one. The Multiple UNC Provider (`mup.sys`, altitude 380000) routes UNC paths (`\\server\share\...`) to the matching redirector — `mrxsmb20.sys`, `mrxsmb10.sys` (deprecated), or `mrxnfs.sys` (NFS client).

**Deep Dive — SMB dispatch path for `CreateFileW(L"\\\\fs01\\Public\\foo.txt")`:**

1. `ntdll!NtCreateFile` syscall
2. `nt!IoCreateFile` constructs `IRP_MJ_CREATE` → `IoCallDriver` on the device from `IoGetDeviceObjectPointer`
3. Path starts with `\Device\Mup\` (normalized) → IRP lands at `mup.sys`
4. `mup.sys` consults provider list → SMB redirector claims `\\fs01`
5. IRP forwarded to `mrxsmb20.sys`
6. SMB redirector synthesizes SMB2 CREATE request → TDI/WSK → `tcpip.sys`
7. TCP segment → NIC miniport via NDIS → on the wire
8. Response walks back: NDIS → tcpip → mrxsmb → mup → IoCompletion → user-mode return

**Transparent abstraction:** `NET USE Z: \\fs01\Public` maps a drive letter; `fsutil fsinfo volumeinfo Z:` reports `LanmanRedirector` as the FS — a synthetic identity. `GetVolumeInformationW` works even though there's no real local volume.

Minifilters at altitudes between mup and mrxsmb can intercept UNC IRPs — this is how many AV products scan over-the-wire SMB.

---

## 9. ReFS vs NTFS Feature Matrix

| Feature | NTFS | ReFS |
|---|---|---|
| Boot/system volume | yes | partial (Win 11 Dev Drive) |
| Encryption (EFS) | yes | no |
| Compression | yes | no |
| Dedup | (Server) | (Server) |
| Hardlinks | yes | no |
| ADS | yes | no |
| Quotas | yes | (Server) |
| Sparse files | yes | partial |
| Integrity streams | no | yes |
| Block clone | no | yes |
| Mirror auto-heal | no (needs Storage Spaces) | yes |
| Max file size | 256 TB | 35 PB |
| Max volume size | 256 TB | 35 PB |

Typical layout: **NTFS for system, ReFS for data** (Hyper-V, backup, Dev Drive).

---

## 10. API Differences

**Quick Ref:**
Most file APIs (CreateFile, ReadFile, WriteFile) work the same across all filesystems. FS choice is transparent.

**Deep Dive — FS-specific behavior:**

| API/IOCTL | NTFS | ReFS | exFAT/FAT32 |
|---|---|---|---|
| `CreateFile` / `ReadFile` / `WriteFile` | works | works | works |
| `CreateHardLinkW` | works | **fails** | fails |
| `FSCTL_GET_NTFS_FILE_RECORD` | works | **STATUS_INVALID_DEVICE_REQUEST** | fails |
| `FSCTL_GET_NTFS_VOLUME_DATA` | works | **STATUS_INVALID_DEVICE_REQUEST** | fails |
| `FSCTL_DUPLICATE_EXTENTS_TO_FILE` | **ERROR_INVALID_FUNCTION** | works | fails |
| `FindFirstStreamW` (ADS) | works | returns only default stream | returns only default stream |

The driver dispatching I/O is implicit in the volume's mounted filesystem, recorded in the kernel `VPB.DeviceObject` field. `GetVolumeInformationW` wraps `NtQueryVolumeInformationFile(FileFsAttributeInformation)` to report the FS driver's friendly name ("NTFS", "ReFS", "exFAT", "FAT32", "UDF", "CDFS") and the `FileSystemFlags` capability bitmask.

**Capability flags for runtime detection:**

| Flag | NTFS | ReFS | exFAT/FAT32 |
|---|---|---|---|
| `FILE_NAMED_STREAMS` (ADS) | set | clear | clear |
| `FILE_SUPPORTS_REPARSE_POINTS` | set | set | clear |
| `FILE_SUPPORTS_HARD_LINKS` | set | clear | clear |
| `FILE_SUPPORTS_USN_JOURNAL` | set | set | clear |
| `FILE_FILE_COMPRESSION` | set | clear | clear |
| `FILE_SUPPORTS_ENCRYPTION` | set | clear | clear |

---

## 11. Volume Identity

| Identifier | Format | Source | Mutable? |
|---|---|---|---|
| Volume serial (legacy) | 32-bit hex (e.g., `1A2B-3C4D`) | NTFS `$Volume` / FAT BPB / ReFS GUID hash | Yes |
| Volume GUID | `\\?\Volume{xxxxxxxx-...}\` | MountManager assigns at format | No (re-issued on reformat) |
| Volume label | UTF-16 string up to 32 chars | NTFS `$Volume` / FAT root dir | Yes |
| Drive letter | `A:` – `Z:` | MountManager + `\DosDevices` | Yes |
| Mount point | NTFS reparse point → GUID | `mountvol` / `SetVolumeMountPointW` | Yes |
| Disk signature | 32-bit MBR / GUID GPT | MBR/GPT header | Difficult |

**Robust code uses the Volume GUID** (`GetVolumeNameForVolumeMountPointW`) — survives drive-letter changes, relocations, and OS reinstalls (until reformat).

**Mount Manager (`mountmgr.sys`):** Persistent state in `HKLM\SYSTEM\MountedDevices`. When a volume arrives, mountmgr reads its signature, looks up the registry, reassigns the same letter. This is why a USB stick "remembers" its drive letter across replugs.

---

## 12. Code — volume-info-all.cpp (Enumerate All Volumes)

Iterates every mounted drive letter and reports filesystem name, serial number, and capability flags.

```cpp
// cl /EHsc /W4 volume-info-all.cpp
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <cstdio>

static void describe(const wchar_t* root) {
    wchar_t label[MAX_PATH + 1] = {};
    wchar_t fsname[MAX_PATH + 1] = {};
    DWORD   serial = 0, maxComp = 0, flags = 0;

    // GetVolumeInformationW wraps NtQueryVolumeInformationFile(FileFsAttributeInformation)
    // Reports FS name from VPB, serial from $Volume/BPB, and capability flags
    if (!GetVolumeInformationW(root, label, MAX_PATH,
            &serial, &maxComp, &flags, fsname, MAX_PATH)) {
        wprintf(L"%s : (GetVolumeInformation err %lu)\n", root, GetLastError());
        return;  // ERROR_NOT_READY (21) = empty CD bay / unmounted
    }
    wprintf(L"%s  FS=%-6s  Serial=%08lX  Label=\"%s\"\n",
        root, fsname, serial, label);
    // Capability flags distinguish FS at runtime:
    // NTFS: ADS | REPARSE | HARDLINK | USN | COMPRESS
    // ReFS: REPARSE | USN (no ADS, no hardlinks, no compression)
    // exFAT/FAT32: essentially none
    wprintf(L"           Flags=%08lX%s%s%s%s%s\n", flags,
        (flags & FILE_NAMED_STREAMS)          ? L" ADS"     : L"",
        (flags & FILE_SUPPORTS_REPARSE_POINTS)? L" REPARSE" : L"",
        (flags & FILE_SUPPORTS_HARD_LINKS)    ? L" HARDLINK": L"",
        (flags & FILE_SUPPORTS_USN_JOURNAL)   ? L" USN"     : L"",
        (flags & FILE_FILE_COMPRESSION)       ? L" COMPRESS": L"");
}

int main(void) {
    // GetLogicalDrives returns bitmask: bit 0 = A:, bit 1 = B:, bit 2 = C:, etc.
    DWORD mask = GetLogicalDrives();
    for (int i = 0; i < 26; ++i) {
        if (!(mask & (1u << i))) continue;
        wchar_t root[4] = { (wchar_t)(L'A' + i), L':', L'\\', 0 };
        UINT type = GetDriveTypeW(root);
        if (type == DRIVE_NO_ROOT_DIR) continue;  // unmounted slot
        describe(root);
    }
    return 0;
}
```

**Notes:**
- The serial number is the same 32-bit value the legacy `vol` command prints
- For NTFS it comes from `$Volume`; for FAT from the BPB; for ReFS from a GUID hash
- Not the volume GUID from `GetVolumeNameForVolumeMountPointW` — that's different
- Empty CD bays and disconnected network drives return `ERROR_NOT_READY` (21)

---

## 13. Code — fs_caps.cpp (Probe FS-Specific IOCTLs)

Checks filesystem capabilities by probing FS-specific IOCTLs. The canonical pattern: attempt the IOCTL and gracefully handle `ERROR_INVALID_FUNCTION`.

```cpp
// cl /W4 /EHsc fs_caps.cpp
#include <windows.h>
#include <stdio.h>

static const char* fs_name(HANDLE h) {
    static char buf[32];
    wchar_t wbuf[32] = {};
    DWORD ser, comp, flags;
    // GetVolumeInformationByHandleW — takes a file handle, not a root path
    // Useful when you already have a handle and don't know the volume root
    if (GetVolumeInformationByHandleW(h, NULL, 0, &ser, &comp, &flags,
                                      wbuf, ARRAYSIZE(wbuf))) {
        WideCharToMultiByte(CP_UTF8, 0, wbuf, -1, buf, sizeof(buf), NULL, NULL);
        return buf;
    }
    return "?";
}

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { wprintf(L"usage: %s <existing-file>\n", argv[0]); return 1; }
    HANDLE h = CreateFileW(argv[1], GENERIC_READ, FILE_SHARE_READ, NULL,
                           OPEN_EXISTING, FILE_FLAG_BACKUP_SEMANTICS, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        wprintf(L"open: %lu\n", GetLastError()); return 2;
    }
    printf("FS=%s\n", fs_name(h));

    // Test 1: Block clone (ReFS-only)
    DUPLICATE_EXTENTS_DATA d = {0};
    d.FileHandle = h;
    DWORD br;
    BOOL ok = DeviceIoControl(h, FSCTL_DUPLICATE_EXTENTS_TO_FILE,
                              &d, sizeof(d), NULL, 0, &br, NULL);
    DWORD e = GetLastError();
    printf("FSCTL_DUPLICATE_EXTENTS_TO_FILE: %s err=%lu  (%s)\n",
           ok ? "OK" : "fail", e,
           e == ERROR_INVALID_FUNCTION ? "FS lacks block-clone (e.g. NTFS)" :
           e == ERROR_INVALID_PARAMETER ? "parameters wrong but FS supports it" :
           "—");

    // Test 2: NTFS volume data (NTFS-only)
    NTFS_VOLUME_DATA_BUFFER v = {0};
    ok = DeviceIoControl(h, FSCTL_GET_NTFS_VOLUME_DATA,
                         NULL, 0, &v, sizeof(v), &br, NULL);
    e = GetLastError();
    printf("FSCTL_GET_NTFS_VOLUME_DATA:     %s err=%lu  (%s)\n",
           ok ? "OK" : "fail", e,
           e == ERROR_INVALID_FUNCTION ? "FS not NTFS (likely ReFS/exFAT/FAT)" :
           "—");

    CloseHandle(h);
    return 0;
}
```

**Pattern:** On NTFS file: `FSCTL_GET_NTFS_VOLUME_DATA` succeeds, `FSCTL_DUPLICATE_EXTENTS_TO_FILE` fails with `ERROR_INVALID_FUNCTION`. On ReFS: the reverse.

---

## 14. Code — fat32_probe.cpp (Read FAT32 BPB from Raw Partition)

Opens a volume by `\\.\X:` and reads sector 0 to parse the BPB directly. Useful for installers and imaging tools.

```cpp
// cl /W4 /EHsc fat32_probe.cpp
#include <windows.h>
#include <stdio.h>

#pragma pack(push, 1)
typedef struct _FAT32_BPB {
    BYTE  jmp[3];           // Jump instruction (EB xx 90)
    char  oem[8];           // OEM ID ("MSDOS5.0", "MSWIN4.1", etc.)
    WORD  bytesPerSec;      // Bytes per sector (almost always 512)
    BYTE  secPerClus;       // Sectors per cluster (power of 2)
    WORD  reservedSec;      // Reserved sectors before first FAT
    BYTE  numFats;          // Number of FATs (usually 2)
    WORD  rootEntCnt;       // 0 on FAT32 (non-zero = FAT12/16)
    WORD  totSec16;         // 0 on FAT32
    BYTE  media;            // Media descriptor (0xF8 = fixed disk)
    WORD  fatSz16;          // 0 on FAT32
    WORD  secPerTrk;        // CHS sectors per track
    WORD  numHeads;         // CHS number of heads
    DWORD hiddSec;          // Hidden sectors before this partition
    DWORD totSec32;         // Total sectors on volume
    DWORD fatSz32;          // Sectors per FAT (FAT32 field)
    WORD  extFlags;         // Mirroring flags
    WORD  fsVer;            // FS version (usually 0x0000)
    DWORD rootClus;         // First cluster of root directory (usually 2)
    WORD  fsInfo;           // FSInfo sector number (usually 1)
    WORD  bkBootSec;        // Backup boot sector location
    BYTE  reserved[12];
    BYTE  drvNum;           // BIOS drive number (0x80 for HDD)
    BYTE  reserved1;
    BYTE  bootSig;          // 0x29 = extended boot signature present
    DWORD volId;            // Volume serial number (random at format)
    char  volLabel[11];     // Volume label (space-padded 11 chars)
    char  fsType[8];        // "FAT32   " (informational, not authoritative)
} FAT32_BPB;
#pragma pack(pop)

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { wprintf(L"usage: %s <drive-letter>\n", argv[0]); return 1; }
    wchar_t path[8];
    wsprintfW(path, L"\\\\.\\%c:", argv[1][0]);
    // Open raw volume — requires admin or the volume to be unmounted
    HANDLE h = CreateFileW(path, GENERIC_READ, FILE_SHARE_READ|FILE_SHARE_WRITE,
                           NULL, OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        wprintf(L"open: %lu (need admin / unmounted)\n", GetLastError());
        return 2;
    }
    FAT32_BPB bpb = {0};
    DWORD br = 0;
    if (!ReadFile(h, &bpb, sizeof(bpb), &br, NULL) || br != sizeof(bpb)) {
        wprintf(L"read: %lu\n", GetLastError()); CloseHandle(h); return 3;
    }
    CloseHandle(h);

    // Identification: exFAT writes "EXFAT" at offset 3, NTFS writes "NTFS"
    printf("OEM:        %.8s\n", bpb.oem);
    printf("FS type:    %.8s\n", bpb.fsType);
    printf("Bytes/sec:  %u\n", bpb.bytesPerSec);
    printf("Sec/clus:   %u  (cluster size %u)\n",
           bpb.secPerClus, bpb.bytesPerSec * bpb.secPerClus);
    printf("Total sec:  %u\n", bpb.totSec32);
    printf("FAT size:   %u sectors\n", bpb.fatSz32);
    printf("Root clus:  %u\n", bpb.rootClus);
    printf("Volume ID:  %08X\n", bpb.volId);
    printf("Label:      %.11s\n", bpb.volLabel);
    return 0;
}
```

**Notes:**
- `fsType` is informational — the FS driver doesn't trust it on mount
- Non-zero `fatSz32` + `rootClus` positively identifies FAT32
- exFAT writes `"EXFAT   "` at OEM offset and zeroes most BPB fields
- NTFS writes `"NTFS    "` at OEM offset

---

## 15. Version Timeline

| Year | Build | Event |
|---|---|---|
| 1993 | NT 3.1 | NTFS 1.0, CDFS, FAT16 |
| 1996 | NT 4 | NTFS 1.1 (reparse points, sparse files) |
| 2000 | NT 5.0 | NTFS 3.0 (USN journal, `$Repair`), UDF read |
| 2001 | XP | exFAT precursor for cameras (FAT32+) |
| 2006 | Vista | exFAT released, TxF introduced |
| 2009 | Win 7 | NTFS 3.1 stable, BitLocker-To-Go for FAT/exFAT |
| 2012 | Server 2012 | ReFS v1 (Storage Spaces only initially) |
| 2014 | Server 2012 R2 | ReFS v1.2 — improved scrubbing |
| 2015 | Win 10 1507 | ReFS on client (Pro for Workstations) |
| 2016 | Server 2016 | ReFS v3.0 — block clone, mirror auto-heal |
| 2018 | Win 10 1803 | ReFS v3.4 — refsutil enhancements |
| 2019 | Win 10 1903 | TxF deprecated (still works, no new development). exFAT open-sourced |
| 2020 | Server 2022 | ReFS v3.7 — performance polishing |
| 2022 | Win 11 22000 | ReFS Dev Drive preview |
| 2024 | Win 11 24H2 | Dev Drive GA — ReFS volume for source/builds |

---

## 16. Compatibility Matrix — Win 11 24H2

| FS | Boot | Pagefile | Quotas | EFS | ADS | Block Clone | Volume Size Limit |
|---|---|---|---|---|---|---|---|
| **NTFS** | yes | yes | yes (server) | yes | yes | no | 256 TB |
| **ReFS** | no (Dev Drive exception) | no | partial | no | no | yes | 35 PB |
| **exFAT** | no | no | no | no | no | no | 128 PB |
| **FAT32** | UEFI ESP only | no | no | no | no | no | 2 TB (32 GB MS format limit) |
| **CDFS** | no | no | no | no | no | no | read-only |
| **UDF** | no | no | no | no | no | no | read-mostly |
| **SMB** | no | no | server-side | server-side | client-driver dep | no | server-side |

---

## 17. Inspection Commands

```
fsutil fsinfo volumeinfo C:            ; FS name, flags, sector/cluster sizes
fsutil 8dot3name query                 ; 8.3 names enabled?
fsutil resource info \\?\D:            ; KTM resource manager info
fsutil refs info \\?\D:                ; ReFS-specific info (integrity, scrub)
Get-Volume | Format-List               ; PowerShell volume summary
```

```
0: kd> dt nt!_VPB <addr>              ; Volume Parameter Block — DeviceObject points to FS driver
0: kd> !object \Device\HarddiskVolume3 ; volume device object
```

---

## 18. Detection / EDR Angle

| Concern | NTFS | ReFS | exFAT/FAT32 |
|---|---|---|---|
| ADS stealth payloads | yes — `:Zone.Identifier`, custom names | no | no |
| Zone.Identifier MOTW | yes | yes (via attribute) | no |
| EFS-encrypted ransom files | yes | no | no |
| Reparse-point redirection | yes | yes | no |
| USN journal forensics | yes | yes | no |
| `$LogFile` rollback recovery | yes | n/a (CoW) | no |
| FS-level data integrity (CRC) | no | yes (optional) | no |

**Defensive monitoring:**
- Prioritize NTFS volumes (everything important runs there)
- Watch for `:` colon in filenames (ADS markers)
- Treat ReFS Dev Drive specially — Microsoft allows skipping some Defender scanning for build performance; verify the policy is intentional, not abused
- exFAT/FAT32 have no journaling — power loss = corrupt FAT; no ADS/MOTW = no zone tracking on removable media

---

## 19. Pitfalls

| # | Pitfall | Detail |
|---|---|---|
| 1 | **EFS file copied to ReFS** | Silently fails with `STATUS_NOT_SUPPORTED`. Pre-check with `GetVolumeInformationByHandleW` `FILE_SUPPORTS_ENCRYPTION`. |
| 2 | **Hardlinks across filesystems** | `CreateHardLinkW` is always volume-local; cross-FS fails with `ERROR_NOT_SAME_DEVICE`. |
| 3 | **SMB drive letter persistence** | `NET USE Z:` mappings don't survive logoff for non-persistent connections. Use `WNetAddConnection2(CONNECT_UPDATE_PROFILE)`. |
| 4 | **FAT32 4 GB cap** | `WriteFile` past 4 GB returns `ERROR_FILE_TOO_LARGE` (223). Backup tools must split. |
| 5 | **Empty optical bays** | `GetDriveTypeW` returns `DRIVE_CDROM` for empty bays. Always probe with `GetVolumeInformationW` and handle `ERROR_NOT_READY` (21). |
| 6 | **Mixed FS reparse tags** | Symlinks created on NTFS targeting ReFS files resolve through the mount path, not the underlying FS — confuses tools that walk the device chain. |
| 7 | **Sparse files on ReFS** | Partial support — `FSCTL_SET_SPARSE` succeeds but `FSCTL_SET_ZERO_DATA` may not free clusters depending on extent alignment. |

---

## 20. FAQ

| Question | Answer |
|---|---|
| Can ReFS replace NTFS for boot? | Not officially. Win 11 has experimental boot-from-ReFS for Dev Drive partitions, but the system partition must be NTFS. |
| Why no compression on ReFS? | CoW + B+ tree model makes per-file compression awkward — every overwrite re-encodes affected blocks, defeating block-clone cheapness. Microsoft uses deduplication instead. |
| Does chkdsk work on ReFS? | No — ReFS uses `refsutil` with a salvage mode on mounted volumes. CoW design prevents most error accumulation. |
| Is exFAT good for an SSD? | Acceptable for removable media, terrible for internal SSD. No journaling — power loss leaves FAT inconsistent. Use NTFS or ReFS. |
| What if I call `FSCTL_GET_NTFS_VOLUME_DATA` on ReFS? | Returns `STATUS_INVALID_DEVICE_REQUEST` (`ERROR_INVALID_FUNCTION`, error 1). Always check FS first. |

---

## 21. Extra — FS-Aware File Copy Tool

A tool that detects the target filesystem and uses block clone on ReFS volumes, falling back to standard copy on NTFS/others.

```cpp
// fs-smart-copy.cpp — uses block clone on ReFS, standard copy otherwise
// Demonstrates the FS detection + IOCTL branching pattern
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winioctl.h>
#include <cstdio>

bool IsReFS(HANDLE h) {
    wchar_t fsName[32] = {};
    DWORD ser, comp, flags;
    if (!GetVolumeInformationByHandleW(h, NULL, 0, &ser, &comp, &flags,
                                       fsName, ARRAYSIZE(fsName)))
        return false;
    return wcscmp(fsName, L"ReFS") == 0;
}

bool BlockClone(HANDLE src, HANDLE dst, LONGLONG size) {
    DUPLICATE_EXTENTS_DATA d = {};
    d.FileHandle = src;
    d.SourceFileOffset.QuadPart = 0;
    d.TargetFileOffset.QuadPart = 0;
    d.ByteCount.QuadPart = size;
    DWORD br;
    return DeviceIoControl(dst, FSCTL_DUPLICATE_EXTENTS_TO_FILE,
                           &d, sizeof(d), NULL, 0, &br, NULL) != 0;
}

bool StandardCopy(HANDLE src, HANDLE dst) {
    BYTE buf[65536];
    DWORD rd, wr;
    while (ReadFile(src, buf, sizeof(buf), &rd, NULL) && rd > 0) {
        if (!WriteFile(dst, buf, rd, &wr, NULL) || wr != rd)
            return false;
    }
    return true;
}

int wmain(int argc, wchar_t** argv) {
    if (argc < 3) {
        wprintf(L"usage: %s <source> <dest>\n", argv[0]);
        return 1;
    }

    HANDLE hSrc = CreateFileW(argv[1], GENERIC_READ, FILE_SHARE_READ,
                              NULL, OPEN_EXISTING, 0, NULL);
    if (hSrc == INVALID_HANDLE_VALUE) {
        wprintf(L"open src: %lu\n", GetLastError()); return 2;
    }

    LARGE_INTEGER fileSize;
    GetFileSizeEx(hSrc, &fileSize);

    HANDLE hDst = CreateFileW(argv[2], GENERIC_WRITE | GENERIC_READ, 0,
                              NULL, CREATE_ALWAYS, 0, NULL);
    if (hDst == INVALID_HANDLE_VALUE) {
        wprintf(L"open dst: %lu\n", GetLastError());
        CloseHandle(hSrc); return 3;
    }

    // Pre-set destination file size for block clone alignment
    LARGE_INTEGER li = fileSize;
    SetFilePointerEx(hDst, li, NULL, FILE_BEGIN);
    SetEndOfFile(hDst);

    if (IsReFS(hDst)) {
        // ReFS: use block clone (instant, zero extra disk)
        if (BlockClone(hSrc, hDst, fileSize.QuadPart)) {
            printf("Block-cloned %lld bytes (ReFS instant copy)\n",
                   fileSize.QuadPart);
        } else {
            printf("Block clone failed (err %lu), falling back\n", GetLastError());
            SetFilePointerEx(hSrc, {}, NULL, FILE_BEGIN);
            SetFilePointerEx(hDst, {}, NULL, FILE_BEGIN);
            StandardCopy(hSrc, hDst);
        }
    } else {
        // NTFS/exFAT/FAT32: standard buffered copy
        StandardCopy(hSrc, hDst);
        printf("Standard copy %lld bytes\n", fileSize.QuadPart);
    }

    CloseHandle(hDst);
    CloseHandle(hSrc);
    return 0;
}
```
