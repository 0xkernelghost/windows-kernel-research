# Lesson 09 — Reparse Points, Junctions, Symlinks

![Reparse Point Mechanism — IopParseDevice Flow](assets/Lesson-09-reparse-mechanism.svg)

![Link Types Comparison & Symlink Attack Surface](assets/Lesson-09-links-security.svg)

---

## 1. Reparse Point Mechanism

**Quick Revision:** A reparse point is an NTFS attribute (`$REPARSE_POINT`) attached to a file or directory that tells the I/O Manager to re-evaluate the path. When the filesystem returns `STATUS_REPARSE`, `IopParseDevice` examines the 32-bit reparse tag to decide whether to transparently rewrite the path (surrogate tags) or dispatch to a registered filter driver handler (non-surrogate tags). A 63-hop limit prevents infinite loops.

**Deep Dive:**

When `NtCreateFile` or `NtOpenFile` reaches NTFS via `IopCreateFile → IopParseDevice`, the filesystem opens each component of the path. If a directory or file along the path has the `FILE_ATTRIBUTE_REPARSE_POINT` attribute set, NTFS reads the `$REPARSE_POINT` attribute from the MFT record and completes the IRP with `STATUS_REPARSE`, placing the reparse tag and data buffer into the `IO_STATUS_BLOCK.Information` field.

`IopParseDevice` then enters a retry loop:

```
ReparseCount = 0;
retry:
    status = IoCallDriver(DeviceObject, Irp);
    if (status == STATUS_REPARSE) {
        if (++ReparseCount > MAXIMUM_REPARSE_HOPS)  // 63
            return STATUS_REPARSE_POINT_NOT_RESOLVED;

        tag = Irp->IoStatus.Information;  // 32-bit reparse tag

        if (tag & IO_REPARSE_TAG_NAME_SURROGATE) {
            // Bit 30 set → path rewrite
            // Extract SubstituteName from REPARSE_DATA_BUFFER
            // Replace current path prefix with substitute
            goto retry;  // reissue IRP with new path
        } else {
            // Non-surrogate → dispatch to registered handler
            // e.g., cldflt.sys for CLOUD tags, dedup.sys for DEDUP
            // Handler processes the file, may complete or re-reparse
            goto retry;
        }
    }
```

Each hop generates a fresh IRP, so the entire Filter Manager minifilter stack re-executes on every reparse. This is why the 63-hop limit (`MAXIMUM_REPARSE_HOPS`) exists — without it, a circular symlink chain would hang the system in an infinite IRP loop.

**Key constant:**
- `MAXIMUM_REPARSE_HOPS` = 63 (defined in `ntifs.h`)
- Exceeding the limit returns `STATUS_REPARSE_POINT_NOT_RESOLVED` (0xC0000280)

---

## 2. Reparse Tag Bitfield Encoding

**Quick Revision:** The 32-bit reparse tag encodes ownership (Microsoft vs third-party), behavior (name surrogate vs handler dispatch), and a unique identifier. Bit 31 = Microsoft-owned, Bit 30 = name surrogate (transparent path rewrite), Bits 15..0 = tag identifier.

**Deep Dive:**

```
Bit 31 (M) : IO_REPARSE_TAG_MICROSOFT    = 0x80000000
             1 = Microsoft-defined tag
             0 = Third-party (must register via FSCTL_SET_REPARSE_POINT with unique GUID)

Bit 30 (N) : IO_REPARSE_TAG_NAME_SURROGATE = 0x20000000
             1 = Name surrogate — IopParseDevice rewrites the path and reissues
             0 = Non-surrogate — dispatch to registered filter driver handler

Bit 29 (R) : Reserved (must be 0 for new tags)

Bits 28..16: Reserved (must be 0)

Bits 15..0 : Tag identifier (unique per tag type)
```

**Surrogate tags** (bit 30 set) cause transparent path rewriting:
- `IO_REPARSE_TAG_MOUNT_POINT` (0xA0000003) — junctions and volume mount points
- `IO_REPARSE_TAG_SYMLINK` (0xA000000C) — NTFS symbolic links
- `IO_REPARSE_TAG_WCI_LINK_1` — Windows Container Isolation links
- `IO_REPARSE_TAG_NFS_SYMLINK` — NFS client symlinks

**Non-surrogate tags** (bit 30 clear) dispatch to a filter driver:
- `IO_REPARSE_TAG_DEDUP` (0x80000013) — Data Deduplication
- `IO_REPARSE_TAG_WOF` (0x80000017) — Windows Overlay Filter (compact OS)
- `IO_REPARSE_TAG_CLOUD` variants (0x9000001A+) — Cloud Files (OneDrive)
- `IO_REPARSE_TAG_APPEXECLINK` (0x8000001B) — UWP app execution aliases
- `IO_REPARSE_TAG_PROJFS` (0x9000001C) — Projected File System (Git VFS)

---

## 3. Full Tag Catalog

**Quick Revision:** Windows defines 20+ reparse tags across filesystem features. Each tag has a registered owner (Microsoft or third-party) and a specific handler.

**Deep Dive:**

| Tag Value | Name | Handler | Purpose |
|-----------|------|---------|---------|
| 0xA0000003 | `MOUNT_POINT` | IopParseDevice | Junctions, volume mount points |
| 0xA000000C | `SYMLINK` | IopParseDevice | NTFS symbolic links |
| 0x80000007 | `SIS` | sis.sys | Single Instance Storage |
| 0x80000008 | `WIM` | wimmount.sys | WIM image mount |
| 0x80000012 | `CSV` | csvfs.sys | Cluster Shared Volume |
| 0x80000013 | `DEDUP` | dedup.sys | Data Deduplication chunks |
| 0x80000014 | `NFS` | nfssvr.sys | NFS server data |
| 0x80000017 | `WOF` | wof.sys | WofCompressedData (CompactOS) |
| 0x80000018 | `WCI` | wcifs.sys | Windows Container Isolation |
| 0x80000019 | `WCI_LINK_1` | wcifs.sys | WCI link (surrogate) |
| 0x9000001A | `CLOUD` | cldflt.sys | Cloud Files placeholder |
| 0x9000101A | `CLOUD_1` | cldflt.sys | Cloud Files variant 1 |
| 0x9000201A | `CLOUD_2` | cldflt.sys | Cloud Files variant 2 |
| 0x9000301A | `CLOUD_3`..`F` | cldflt.sys | Additional cloud states |
| 0x8000001B | `APPEXECLINK` | (inline) | UWP app execution alias |
| 0x9000001C | `PROJFS` | prjflt.sys | Projected File System |
| 0xA000001D | `LX_SYMLINK` | lxss | WSL symbolic link |
| 0x80000023 | `AF_UNIX` | lxss | WSL Unix domain socket |
| 0x80000024 | `LX_FIFO` | lxss | WSL named pipe (FIFO) |
| 0x80000025 | `LX_CHR` | lxss | WSL character device |
| 0x80000026 | `LX_BLK` | lxss | WSL block device |
| 0x80000027 | `WCI_TOMBSTONE` | wcifs.sys | Deleted file marker in container |
| 0x80000028 | `UNHANDLED` | (none) | Placeholder for unknown tags |
| 0x80000029 | `ONEDRIVE` | cldflt.sys | OneDrive-specific |
| 0x8000002A | `GVFS_TOMBSTONE` | prjflt.sys | GVFS deleted marker |

**Third-party tags** must include a GUID in the `GenericReparseBuffer` to avoid collisions. Microsoft does not police third-party tag identifiers — collision is possible if two vendors pick the same ID without GUID discrimination.

---

## 4. Junction (mklink /J)

**Quick Revision:** A junction is a directory-only reparse point with tag `IO_REPARSE_TAG_MOUNT_POINT` (0xA0000003). It stores an absolute target path and requires no special privilege to create — any user who can write to a directory can create a junction there. This makes junctions the primary vector for symlink LPE attacks.

**Deep Dive:**

- **Creation:** `mklink /J <link> <target>` or `CreateDirectoryW` + `FSCTL_SET_REPARSE_POINT`
- **Target type:** Directories only (creating a junction to a file fails)
- **Path type:** Always absolute (stored as `\??\C:\target\path` in SubstituteName)
- **Cross-volume:** Yes — the SubstituteName can point to any volume (`\??\Volume{GUID}\path`)
- **Privilege:** None — `FSCTL_SET_REPARSE_POINT` with `IO_REPARSE_TAG_MOUNT_POINT` does not require `SeCreateSymbolicLinkPrivilege`
- **Resolution:** Transparent — `IopParseDevice` rewrites the path and reissues the IRP
- **On-disk:** `$REPARSE_POINT` attribute in MFT, `MountPointReparseBuffer` format (SubstituteName + PrintName, no Flags field)
- **Dangling:** If the target directory is deleted, the junction becomes dangling — opens fail with `STATUS_OBJECT_PATH_NOT_FOUND`

**WinDbg inspection:**
```
kd> !mft <MFT record number>
    ... look for $REPARSE_POINT attribute ...
    ReparseTag: 0xa0000003 (MOUNT_POINT)
    SubstituteName: \??\C:\Windows\System32
    PrintName: C:\Windows\System32
```

---

## 5. NTFS Symbolic Link (mklink)

**Quick Revision:** NTFS symlinks use tag `IO_REPARSE_TAG_SYMLINK` (0xA000000C) and support both files and directories, relative and absolute paths. Creating one requires `SeCreateSymbolicLinkPrivilege` unless Developer Mode is enabled (Windows 10+), which allows unprivileged creation with flag `SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE` (0x2).

**Deep Dive:**

- **Creation:** `mklink <link> <target>` (file) or `mklink /D <link> <target>` (directory). API: `CreateSymbolicLinkW(lpSymlinkFileName, lpTargetFileName, dwFlags)`
- **Target type:** Files or directories (flag `SYMBOLIC_LINK_FLAG_DIRECTORY` = 0x1 for directory symlinks)
- **Path type:** Absolute or relative (`SYMLINK_FLAG_RELATIVE` = 0x1 in `SymbolicLinkReparseBuffer.Flags`)
- **Cross-volume:** Yes
- **Privilege:** `SeCreateSymbolicLinkPrivilege` (SE_CREATE_SYMBOLIC_LINK_NAME) — by default only Administrators
  - **Developer Mode exception (Win10+):** If Developer Mode is enabled, `CreateSymbolicLinkW` internally ORs `SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE` (0x2) into the flags, and the kernel allows the operation without the privilege. The kernel checks `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock\AllowDevelopmentWithoutDevLicense`.
- **Resolution:** Transparent — `IopParseDevice` extracts SubstituteName and rewrites path
- **On-disk:** `$REPARSE_POINT` attribute, `SymbolicLinkReparseBuffer` format (SubstituteName + PrintName + Flags + PathBuffer)

```
// dwFlags for CreateSymbolicLinkW:
#define SYMBOLIC_LINK_FLAG_DIRECTORY                  0x1
#define SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE  0x2
```

---

## 6. Hard Link (mklink /H)

**Quick Revision:** A hard link is NOT a reparse point. It is an additional `$FILE_NAME` attribute entry in the same MFT record, meaning two directory entries point to the same file data. Hard links are file-only, same-volume-only, and do not involve `$REPARSE_POINT` or `STATUS_REPARSE` at all.

**Deep Dive:**

- **Creation:** `mklink /H <link> <target>` or `CreateHardLinkW(lpFileName, lpExistingFileName, lpSecurityAttributes)`
- **Native API:** `NtSetInformationFile` with `FileLinkInformation`
- **Target type:** Files only (directories cannot have hard links — NTFS enforces this to prevent directory cycles)
- **Cross-volume:** No — both names must be on the same NTFS volume (same MFT)
- **Privilege:** None
- **MFT behavior:** The target's MFT record gains an additional `$FILE_NAME` attribute. `$STANDARD_INFORMATION.NumberOfLinks` increments. All hard links share the same `$DATA` stream, security descriptor, and timestamps.
- **Deletion:** Deleting one hard link decrements `NumberOfLinks`. The MFT record and data are freed only when `NumberOfLinks` reaches 0 and all handles are closed.
- **Maximum:** NTFS supports up to 1024 hard links per file (increased from 32 in older versions).

**Key difference from junctions/symlinks:** Hard links are resolved entirely within NTFS at the MFT level — `IopParseDevice` never sees `STATUS_REPARSE` for a hard link because there is no `$REPARSE_POINT` attribute. The I/O Manager is not involved in resolution.

```
kd> !mft <record>
    $FILE_NAME: original.txt   (parent ref: 0x5)
    $FILE_NAME: hardlink.txt   (parent ref: 0x8)  ← second name
    $STANDARD_INFORMATION: NumberOfLinks = 2
    $DATA: <shared data stream>
```

---

## 7. Mount Points (Volume Mount Points)

**Quick Revision:** A mount point is a junction whose target is a volume root (`\\?\Volume{GUID}\`). It is the mechanism behind `mountvol` and Disk Management's "Assign drive path" feature. The reparse tag is the same as a regular junction: `IO_REPARSE_TAG_MOUNT_POINT` (0xA0000003).

**Deep Dive:**

- **Creation:** `mountvol <path> <VolumeName>` or `SetVolumeMountPointW(lpszVolumeMountPoint, lpszVolumeName)`
- **Storage:** Empty directory with `$REPARSE_POINT` attribute containing SubstituteName = `\??\Volume{GUID}\`
- **Resolution:** Same as junction — `IopParseDevice` rewrites path to the volume root
- **Enumeration:** `FindFirstVolumeMountPoint` / `FindNextVolumeMountPoint`
- **Registry:** Mount Manager (`mountmgr.sys`) stores persistent mount points in `HKLM\SYSTEM\MountedDevices`

Mount points allow mounting a volume at an arbitrary directory path instead of (or in addition to) a drive letter. The target volume does not need a drive letter assigned.

---

## 8. REPARSE_DATA_BUFFER Typedef

**Quick Revision:** `REPARSE_DATA_BUFFER` is the on-disk and IOCTL-exchanged structure for reparse point data. It contains the tag, data length, and a union of type-specific buffers. Maximum size is 16,384 bytes (`MAXIMUM_REPARSE_DATA_BUFFER_SIZE`).

**Deep Dive:**

```c
typedef struct _REPARSE_DATA_BUFFER {
    ULONG  ReparseTag;           // IO_REPARSE_TAG_* value
    USHORT ReparseDataLength;    // Size of the reparse data (excluding header)
    USHORT Reserved;             // Padding, must be 0

    union {
        // For IO_REPARSE_TAG_SYMLINK (0xA000000C)
        struct {
            USHORT SubstituteNameOffset;  // Byte offset in PathBuffer
            USHORT SubstituteNameLength;  // Byte length (not including NULL)
            USHORT PrintNameOffset;       // Byte offset in PathBuffer
            USHORT PrintNameLength;       // Byte length
            ULONG  Flags;                 // SYMLINK_FLAG_RELATIVE = 0x1
            WCHAR  PathBuffer[1];         // Variable-length, contains both names
        } SymbolicLinkReparseBuffer;

        // For IO_REPARSE_TAG_MOUNT_POINT (0xA0000003)
        struct {
            USHORT SubstituteNameOffset;
            USHORT SubstituteNameLength;
            USHORT PrintNameOffset;
            USHORT PrintNameLength;
            WCHAR  PathBuffer[1];         // No Flags field!
        } MountPointReparseBuffer;

        // For all other tags
        struct {
            UCHAR DataBuffer[1];          // Opaque bytes, tag-specific
        } GenericReparseBuffer;
    } DUMMYUNIONNAME;
} REPARSE_DATA_BUFFER, *PREPARSE_DATA_BUFFER;

#define MAXIMUM_REPARSE_DATA_BUFFER_SIZE  16384  // 16 KB max
```

**SubstituteName vs PrintName:**
- `SubstituteName` = NT object namespace path (`\??\C:\target` or `\??\Volume{GUID}\path`)
- `PrintName` = User-friendly display path (`C:\target`)
- Both are stored consecutively in `PathBuffer`, addressed by offset/length pairs

**SymbolicLinkReparseBuffer.Flags:**
- `SYMLINK_FLAG_RELATIVE` (0x1) — SubstituteName is a relative path (no `\??\` prefix)
- Junctions (`MountPointReparseBuffer`) have no Flags field and are always absolute

---

## 9. IopParseDevice Pseudocode

**Quick Revision:** `IopParseDevice` is the kernel routine in the object manager's parse procedure that handles `STATUS_REPARSE` returns from filesystem drivers. It implements the retry loop with hop counting and tag-based dispatch.

**Deep Dive:**

```c
NTSTATUS IopParseDevice(
    IN PVOID ParseObject,
    IN POBJECT_TYPE ObjectType,
    IN OUT PUNICODE_STRING CompleteName,
    IN OUT PUNICODE_STRING RemainingName,
    ...)
{
    ULONG ReparseCount = 0;

retry:
    // Build IRP for IRP_MJ_CREATE
    Irp = IopAllocateIrp(DeviceObject->StackSize);
    // ... fill in IRP fields from caller's parameters ...

    status = IoCallDriver(DeviceObject, Irp);

    if (status == STATUS_REPARSE) {
        ULONG ReparseTag = (ULONG)Irp->IoStatus.Information;

        if (++ReparseCount > IO_REPARSE_TAG_MAXIMUM_HOPS) {  // 63
            return STATUS_REPARSE_POINT_NOT_RESOLVED;
        }

        if (ReparseTag & IO_REPARSE_TAG_NAME_SURROGATE) {
            // --- Surrogate tag: transparent path rewrite ---
            // 1. Extract SubstituteName from REPARSE_DATA_BUFFER
            //    attached to Irp->Tail.Overlay.AuxiliaryBuffer
            // 2. Replace the consumed prefix of CompleteName
            //    with the SubstituteName
            // 3. Reset RemainingName to the unprocessed tail
            // 4. Look up the new device object for the target volume
            // 5. goto retry — reissue with rewritten path
            IopDoNameTransmogrify(Irp, CompleteName, RemainingName, ...);
            goto retry;
        } else {
            // --- Non-surrogate tag: handler dispatch ---
            // FltMgr or a legacy filter registered for this tag
            // processes the file (e.g., hydration, decompression)
            // Handler may complete or return STATUS_REPARSE again
            IopCallReparseHandler(ReparseTag, Irp, ...);
            goto retry;
        }
    }

    return status;
}
```

Each hop is a full IRP cycle — the entire minifilter stack (FltMgr pre-op/post-op chain) runs again on every retry. This means a 10-hop symlink chain causes 10 full minifilter traversals, which is observable in performance traces.

---

## 10. API Surface

**Quick Revision:** Windows provides both Win32 and Native APIs for creating, querying, and managing reparse points and links.

**Deep Dive:**

### Win32 API → Native API Mapping

| Win32 API | Native API | Purpose |
|-----------|-----------|---------|
| `CreateSymbolicLinkW` | `NtCreateFile` + `FSCTL_SET_REPARSE_POINT` | Create NTFS symlink |
| `CreateHardLinkW` | `NtSetInformationFile(FileLinkInformation)` | Create hard link |
| (none — use `CreateDirectoryW` + FSCTL) | `NtFsControlFile(FSCTL_SET_REPARSE_POINT)` | Create junction |
| `DeleteFileW` / `RemoveDirectoryW` | `NtSetInformationFile(FileDispositionInformation)` | Delete link/junction |
| `DeviceIoControl(FSCTL_GET_REPARSE_POINT)` | `NtFsControlFile(FSCTL_GET_REPARSE_POINT)` | Read reparse data |
| `DeviceIoControl(FSCTL_SET_REPARSE_POINT)` | `NtFsControlFile(FSCTL_SET_REPARSE_POINT)` | Write reparse data |
| `DeviceIoControl(FSCTL_DELETE_REPARSE_POINT)` | `NtFsControlFile(FSCTL_DELETE_REPARSE_POINT)` | Remove reparse point |
| `GetFinalPathNameByHandleW` | `NtQueryInformationFile(FileNameInformation)` | Resolve to canonical path |
| `GetFileAttributesW` | `NtQueryAttributesFile` | Check `FILE_ATTRIBUTE_REPARSE_POINT` |
| `FindFirstFileW` | `NtQueryDirectoryFile` | `dwReserved0` = reparse tag if `FILE_ATTRIBUTE_REPARSE_POINT` set |
| `SetVolumeMountPointW` | `FSCTL_SET_REPARSE_POINT` on empty dir | Create volume mount point |

### Key Flags

| Flag | Value | Purpose |
|------|-------|---------|
| `FILE_FLAG_OPEN_REPARSE_POINT` | 0x00200000 | Open the reparse point itself, bypass transparent reparse |
| `FILE_ATTRIBUTE_REPARSE_POINT` | 0x00000400 | File/directory has `$REPARSE_POINT` attribute |
| `SYMBOLIC_LINK_FLAG_DIRECTORY` | 0x1 | Target is a directory (for `CreateSymbolicLinkW`) |
| `SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE` | 0x2 | Developer Mode unprivileged creation |
| `SYMLINK_FLAG_RELATIVE` | 0x1 | Relative symlink (in `SymbolicLinkReparseBuffer.Flags`) |

---

## 11. Link Types Comparison

**Quick Revision:** Junctions, symlinks, and hard links differ in mechanism, privilege requirements, cross-volume support, and security implications.

**Deep Dive:**

| Feature | Junction (`mklink /J`) | Symlink (`mklink` / `mklink /D`) | Hard Link (`mklink /H`) |
|---------|----------------------|--------------------------------|----------------------|
| Mechanism | `$REPARSE_POINT` attr | `$REPARSE_POINT` attr | Extra `$FILE_NAME` in MFT |
| Tag | `IO_REPARSE_TAG_MOUNT_POINT` | `IO_REPARSE_TAG_SYMLINK` | (no reparse tag) |
| Target type | Directory only | File or directory | File only |
| Cross-volume | Yes (via Volume GUID) | Yes | No (same volume only) |
| Relative target | No (always absolute) | Yes (`SYMLINK_FLAG_RELATIVE`) | N/A |
| Privilege | None (in writable dir) | `SeCreateSymbolicLinkPrivilege` | None |
| Resolved by | `IopParseDevice` (kernel) | `IopParseDevice` (kernel) | NTFS MFT (no reparse) |
| Max hops | 63 (shared counter) | 63 (shared counter) | N/A |
| Dangling behavior | `STATUS_OBJECT_PATH_NOT_FOUND` | `STATUS_OBJECT_NAME_NOT_FOUND` | Cannot dangle (shared MFT) |
| Delete behavior | Remove reparse point | Remove reparse point | Decrement `NumberOfLinks` |

---

## 12. Security — Symlink Attack Class (Forshaw Pattern)

**Quick Revision:** The symlink LPE attack class exploits privileged services that write to attacker-controllable paths. An attacker replaces a directory with a junction pointing to a sensitive location, causing the SYSTEM service to write to an arbitrary path. This is the most common Windows LPE primitive and was systematically documented by James Forshaw (Project Zero).

**Deep Dive:**

### Classic Attack Flow

1. **Identify a privileged write:** Find a SYSTEM service that writes to a path under `C:\ProgramData\AppName\` or another directory where low-privileged users have write access.

2. **Race condition setup:** Delete the target directory (or wait for the service to delete and recreate it).

3. **Junction redirect:** Create a junction from the expected path to the attack target:
   ```
   mklink /J C:\ProgramData\AppName C:\Windows\System32
   ```
   No privilege needed — junctions can be created by any user in any writable directory.

4. **Service writes through the junction:** The SYSTEM service opens `C:\ProgramData\AppName\debug.tmp`, which the junction redirects to `C:\Windows\System32\debug.tmp`. The service writes as SYSTEM, creating or overwriting a file in a protected directory.

5. **Chain with NTFS symlink (optional):** For precise file targeting, create an object directory symlink in `\RPC Control\` (accessible to all users in the NT object namespace):
   ```
   \RPC Control\debug.tmp → \??\C:\Windows\System32\drivers\target.sys
   ```
   Then junction to `\RPC Control\` instead of directly to `System32`.

### The `\RPC Control\` Variant

The `\RPC Control\` object directory is writable by all authenticated users. Attackers can create object-namespace symlinks there (via `NtCreateSymbolicLinkObject`) that redirect individual file names. Combined with a junction to `\RPC Control\`, this gives per-file targeting without needing `SeCreateSymbolicLinkPrivilege` (which controls NTFS symlinks, not object-namespace symlinks).

### Real-World CVEs Using This Pattern

- **CVE-2020-0668** — Service Tracing arbitrary file move (junction + hardlink)
- **CVE-2020-0787** — BITS arbitrary file write (junction redirect)
- **CVE-2021-1732** — Win32k elevation via reparse point abuse
- **CVE-2023-36874** — Windows Error Reporting service symlink LPE

### Why Junctions Are Dangerous

The fundamental issue is that `FSCTL_SET_REPARSE_POINT` with `IO_REPARSE_TAG_MOUNT_POINT` requires no privilege. Any user who can create a directory (or delete and recreate one) in a given path can install a junction. This is by design — junctions were introduced in Windows 2000 as a general-purpose directory redirection mechanism, before the security implications were fully understood.

---

## 13. Defenses Against Symlink Attacks

**Quick Revision:** Multiple mitigations exist at different layers: `FILE_FLAG_OPEN_REPARSE_POINT` for handle-level checks, `OBJ_DONT_REPARSE` for kernel-level refusal, and `PROCESS_MITIGATION_REDIRECTION_TRUST_POLICY` for process-level protection.

**Deep Dive:**

### 1. `FILE_FLAG_OPEN_REPARSE_POINT` (0x00200000)

Open the reparse point itself (the junction/symlink directory entry) instead of following it. Then call `GetFinalPathNameByHandleW` to resolve the canonical path and verify it matches the expected location before proceeding.

```c
// Safe open pattern
HANDLE h = CreateFileW(
    L"C:\\ProgramData\\AppName",
    GENERIC_READ,
    FILE_SHARE_READ,
    NULL,
    OPEN_EXISTING,
    FILE_FLAG_BACKUP_SEMANTICS | FILE_FLAG_OPEN_REPARSE_POINT,  // don't follow!
    NULL
);
// Check if it's a reparse point
BY_HANDLE_FILE_INFORMATION info;
GetFileInformationByHandle(h, &info);
if (info.dwFileAttributes & FILE_ATTRIBUTE_REPARSE_POINT) {
    // DANGER: path contains a reparse point — abort or verify target
}
```

### 2. `OBJ_DONT_REPARSE` (Windows 10+)

Added to `OBJECT_ATTRIBUTES.Attributes`. When set, the kernel refuses to follow any reparse points on the path — `IopParseDevice` returns an error instead of retrying. Available only via the native API (`NtCreateFile`).

```c
OBJECT_ATTRIBUTES oa;
InitializeObjectAttributes(&oa, &path, OBJ_DONT_REPARSE, NULL, NULL);
NtCreateFile(&handle, ..., &oa, ...);
// Will fail if any component of path is a reparse point
```

### 3. `PROCESS_MITIGATION_REDIRECTION_TRUST_POLICY`

A process mitigation policy (set via `SetProcessMitigationPolicy`) that prevents the process from opening files through reparse points created by less-trusted processes (lower integrity level). This blocks the scenario where a low-IL attacker creates a junction that a medium-IL or system-IL service follows.

### 4. `GetFinalPathNameByHandleW`

Resolves any open handle to its canonical (fully resolved) path. After opening a file, call this to verify the resolved path matches expectations:

```c
WCHAR resolved[MAX_PATH];
GetFinalPathNameByHandleW(handle, resolved, MAX_PATH, FILE_NAME_NORMALIZED);
// Compare resolved against expected path
```

### 5. `NumberOfLinks` Check

Query `FileStandardInformation` and verify `NumberOfLinks == 1` to detect hard link attacks. Caveat: alternate data streams (ADS) on a file also increment the link count in some edge cases.

---

## 14. Cloud Files, ProjFS, and WSL Tags

**Quick Revision:** Modern Windows uses non-surrogate reparse tags for cloud file hydration (OneDrive), projected filesystems (Git VFS), and WSL filesystem objects. These tags dispatch to registered filter drivers rather than rewriting paths.

**Deep Dive:**

### Cloud Files (cldflt.sys)

OneDrive and other cloud sync providers use the Cloud Files API (`cfapi.h`). Files in a synced folder have `IO_REPARSE_TAG_CLOUD*` tags:
- **Placeholder:** File metadata exists on disk, data is in the cloud. Opening the file triggers `cldflt.sys` to hydrate (download) the data on demand.
- **States:** Full (all data local), Partial (some data local), Placeholder (metadata only), Dehydrated (was full, data evicted)
- **Tag variants:** `CLOUD`, `CLOUD_1` through `CLOUD_F` — different bits encode the hydration state

The `cldflt.sys` minifilter (altitude 180451) intercepts `IRP_MJ_READ` and `IRP_MJ_WRITE` on placeholder files and triggers hydration from the sync engine's user-mode service.

### Projected File System (ProjFS / prjflt.sys)

`IO_REPARSE_TAG_PROJFS` (0x9000001C) enables a virtual filesystem projected from a user-mode provider. Git VFS (formerly GVFS) uses this to virtualize enormous Git repositories — only accessed files are materialized on disk.

`prjflt.sys` intercepts opens on placeholder entries and calls back to the user-mode provider (`PrjStartVirtualizing` callback) to materialize the file content.

### WSL Tags

Windows Subsystem for Linux creates special reparse points for Unix filesystem objects that have no NTFS equivalent:

| Tag | Purpose |
|-----|---------|
| `LX_SYMLINK` (0xA000001D) | Unix symbolic link (surrogate — IopParseDevice resolves) |
| `AF_UNIX` (0x80000023) | Unix domain socket |
| `LX_FIFO` (0x80000024) | Named pipe (FIFO) |
| `LX_CHR` (0x80000025) | Character device |
| `LX_BLK` (0x80000026) | Block device |

These tags are handled by the `lxss` (WSL) subsystem. From Win32, these files appear as reparse points with the respective tags. From within WSL, they behave as their Unix counterparts.

---

## 15. Code — reparse-inspect.cpp

Creates a symbolic link and reads back its `REPARSE_DATA_BUFFER` to inspect the internal structure.

```cpp
#include <windows.h>
#include <winioctl.h>  // FSCTL_GET_REPARSE_POINT
#include <stdio.h>

// REPARSE_DATA_BUFFER is defined in ntifs.h (WDK) but not in user-mode headers
// We define it here for user-mode use
typedef struct _REPARSE_DATA_BUFFER {
    ULONG  ReparseTag;
    USHORT ReparseDataLength;
    USHORT Reserved;
    union {
        struct {
            USHORT SubstituteNameOffset;
            USHORT SubstituteNameLength;
            USHORT PrintNameOffset;
            USHORT PrintNameLength;
            ULONG  Flags;               // SYMLINK_FLAG_RELATIVE = 0x1
            WCHAR  PathBuffer[1];
        } SymbolicLinkReparseBuffer;
        struct {
            USHORT SubstituteNameOffset;
            USHORT SubstituteNameLength;
            USHORT PrintNameOffset;
            USHORT PrintNameLength;
            WCHAR  PathBuffer[1];
        } MountPointReparseBuffer;
        struct {
            UCHAR DataBuffer[1];
        } GenericReparseBuffer;
    } DUMMYUNIONNAME;
} REPARSE_DATA_BUFFER, *PREPARSE_DATA_BUFFER;

#define SYMLINK_FLAG_RELATIVE  0x00000001

int wmain(int argc, wchar_t* argv[])
{
    // Step 1: Create a symbolic link (requires SeCreateSymbolicLinkPrivilege or DevMode)
    const wchar_t* linkPath   = L"C:\\Temp\\testlink";
    const wchar_t* targetPath = L"C:\\Windows\\System32\\notepad.exe";

    // Create symlink — SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE for DevMode
    if (!CreateSymbolicLinkW(linkPath, targetPath,
            SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE)) {
        wprintf(L"[-] CreateSymbolicLink failed: %lu\n", GetLastError());
        // Error 1314 = SeCreateSymbolicLinkPrivilege not held and DevMode not enabled
        return 1;
    }
    wprintf(L"[+] Symlink created: %s -> %s\n", linkPath, targetPath);

    // Step 2: Open the symlink itself (not the target) using FILE_FLAG_OPEN_REPARSE_POINT
    HANDLE hLink = CreateFileW(
        linkPath,
        GENERIC_READ,
        FILE_SHARE_READ | FILE_SHARE_WRITE | FILE_SHARE_DELETE,
        NULL,
        OPEN_EXISTING,
        FILE_FLAG_OPEN_REPARSE_POINT | FILE_FLAG_BACKUP_SEMANTICS,
        NULL
    );
    if (hLink == INVALID_HANDLE_VALUE) {
        wprintf(L"[-] Open reparse point failed: %lu\n", GetLastError());
        return 1;
    }

    // Step 3: Read the REPARSE_DATA_BUFFER via FSCTL_GET_REPARSE_POINT
    BYTE buffer[MAXIMUM_REPARSE_DATA_BUFFER_SIZE];  // 16384 bytes
    DWORD bytesReturned = 0;

    if (!DeviceIoControl(
            hLink,
            FSCTL_GET_REPARSE_POINT,   // control code to read reparse data
            NULL, 0,                    // no input buffer
            buffer, sizeof(buffer),     // output buffer
            &bytesReturned,
            NULL)) {
        wprintf(L"[-] FSCTL_GET_REPARSE_POINT failed: %lu\n", GetLastError());
        CloseHandle(hLink);
        return 1;
    }

    // Step 4: Parse and display the buffer contents
    PREPARSE_DATA_BUFFER rdb = (PREPARSE_DATA_BUFFER)buffer;

    wprintf(L"\n=== REPARSE_DATA_BUFFER ===\n");
    wprintf(L"ReparseTag:       0x%08X\n", rdb->ReparseTag);
    wprintf(L"ReparseDataLength: %u bytes\n", rdb->ReparseDataLength);

    if (rdb->ReparseTag == IO_REPARSE_TAG_SYMLINK) {
        // Parse SymbolicLinkReparseBuffer
        auto& sym = rdb->SymbolicLinkReparseBuffer;

        // Extract SubstituteName from PathBuffer using offset/length
        wchar_t* subName = &sym.PathBuffer[sym.SubstituteNameOffset / sizeof(WCHAR)];
        USHORT   subLen  = sym.SubstituteNameLength / sizeof(WCHAR);

        // Extract PrintName
        wchar_t* printName = &sym.PathBuffer[sym.PrintNameOffset / sizeof(WCHAR)];
        USHORT   printLen  = sym.PrintNameLength / sizeof(WCHAR);

        wprintf(L"Type:             SYMLINK (0xA000000C)\n");
        wprintf(L"Flags:            0x%08X %s\n", sym.Flags,
                (sym.Flags & SYMLINK_FLAG_RELATIVE) ? L"(RELATIVE)" : L"(ABSOLUTE)");
        wprintf(L"SubstituteName:   %.*s\n", subLen, subName);
        wprintf(L"PrintName:        %.*s\n", printLen, printName);
    }
    else if (rdb->ReparseTag == IO_REPARSE_TAG_MOUNT_POINT) {
        // Parse MountPointReparseBuffer (junction)
        auto& mp = rdb->MountPointReparseBuffer;
        wchar_t* subName = &mp.PathBuffer[mp.SubstituteNameOffset / sizeof(WCHAR)];
        USHORT   subLen  = mp.SubstituteNameLength / sizeof(WCHAR);
        wchar_t* printName = &mp.PathBuffer[mp.PrintNameOffset / sizeof(WCHAR)];
        USHORT   printLen  = mp.PrintNameLength / sizeof(WCHAR);

        wprintf(L"Type:             MOUNT_POINT (0xA0000003)\n");
        wprintf(L"SubstituteName:   %.*s\n", subLen, subName);
        wprintf(L"PrintName:        %.*s\n", printLen, printName);
    }
    else {
        wprintf(L"Type:             OTHER (tag 0x%08X)\n", rdb->ReparseTag);
        wprintf(L"Data:             %u bytes of opaque data\n",
                rdb->ReparseDataLength);
    }

    CloseHandle(hLink);

    // Cleanup: delete the symlink
    DeleteFileW(linkPath);
    wprintf(L"\n[+] Symlink removed.\n");

    return 0;
}
```

---

## 16. Code — enum-reparse.cpp

Recursively scans a directory tree and reports every reparse point found with its tag and target information.

```cpp
#include <windows.h>
#include <winioctl.h>
#include <stdio.h>
#include <string>

// Same REPARSE_DATA_BUFFER definition as above (omitted for brevity — include from reparse-inspect.cpp)
typedef struct _REPARSE_DATA_BUFFER {
    ULONG  ReparseTag;
    USHORT ReparseDataLength;
    USHORT Reserved;
    union {
        struct {
            USHORT SubstituteNameOffset;
            USHORT SubstituteNameLength;
            USHORT PrintNameOffset;
            USHORT PrintNameLength;
            ULONG  Flags;
            WCHAR  PathBuffer[1];
        } SymbolicLinkReparseBuffer;
        struct {
            USHORT SubstituteNameOffset;
            USHORT SubstituteNameLength;
            USHORT PrintNameOffset;
            USHORT PrintNameLength;
            WCHAR  PathBuffer[1];
        } MountPointReparseBuffer;
        struct {
            UCHAR DataBuffer[1];
        } GenericReparseBuffer;
    } DUMMYUNIONNAME;
} REPARSE_DATA_BUFFER, *PREPARSE_DATA_BUFFER;

// Map known reparse tags to human-readable names
const wchar_t* TagName(ULONG tag) {
    switch (tag) {
        case 0xA0000003: return L"MOUNT_POINT (Junction)";
        case 0xA000000C: return L"SYMLINK";
        case 0x80000013: return L"DEDUP";
        case 0x80000017: return L"WOF";
        case 0x80000018: return L"WCI";
        case 0x9000001A: return L"CLOUD";
        case 0x8000001B: return L"APPEXECLINK";
        case 0x9000001C: return L"PROJFS";
        case 0xA000001D: return L"LX_SYMLINK";
        case 0x80000023: return L"AF_UNIX";
        case 0x80000024: return L"LX_FIFO";
        case 0x80000025: return L"LX_CHR";
        case 0x80000026: return L"LX_BLK";
        default:         return L"UNKNOWN";
    }
}

// Read and display reparse target for a given path
void InspectReparsePoint(const wchar_t* path, ULONG tag) {
    // Open reparse point itself (bypass transparent resolution)
    HANDLE h = CreateFileW(
        path,
        GENERIC_READ,
        FILE_SHARE_READ | FILE_SHARE_WRITE | FILE_SHARE_DELETE,
        NULL,
        OPEN_EXISTING,
        FILE_FLAG_OPEN_REPARSE_POINT | FILE_FLAG_BACKUP_SEMANTICS,
        NULL
    );
    if (h == INVALID_HANDLE_VALUE) {
        wprintf(L"    [!] Cannot open: error %lu\n", GetLastError());
        return;
    }

    BYTE buf[MAXIMUM_REPARSE_DATA_BUFFER_SIZE];
    DWORD returned = 0;
    if (DeviceIoControl(h, FSCTL_GET_REPARSE_POINT, NULL, 0,
                        buf, sizeof(buf), &returned, NULL)) {
        PREPARSE_DATA_BUFFER rdb = (PREPARSE_DATA_BUFFER)buf;

        if (tag == IO_REPARSE_TAG_SYMLINK) {
            auto& sym = rdb->SymbolicLinkReparseBuffer;
            wchar_t* target = &sym.PathBuffer[sym.PrintNameOffset / sizeof(WCHAR)];
            USHORT len = sym.PrintNameLength / sizeof(WCHAR);
            wprintf(L"    Target: %.*s %s\n", len, target,
                    (sym.Flags & 0x1) ? L"(relative)" : L"(absolute)");
        }
        else if (tag == IO_REPARSE_TAG_MOUNT_POINT) {
            auto& mp = rdb->MountPointReparseBuffer;
            wchar_t* target = &mp.PathBuffer[mp.PrintNameOffset / sizeof(WCHAR)];
            USHORT len = mp.PrintNameLength / sizeof(WCHAR);
            wprintf(L"    Target: %.*s\n", len, target);
        }
    }
    CloseHandle(h);
}

// Recursive directory scan
void ScanDirectory(const std::wstring& root, int depth = 0) {
    std::wstring searchPath = root + L"\\*";

    WIN32_FIND_DATAW fd;
    HANDLE hFind = FindFirstFileW(searchPath.c_str(), &fd);
    if (hFind == INVALID_HANDLE_VALUE) return;

    do {
        // Skip . and ..
        if (wcscmp(fd.cFileName, L".") == 0 || wcscmp(fd.cFileName, L"..") == 0)
            continue;

        std::wstring fullPath = root + L"\\" + fd.cFileName;

        // Check for reparse point attribute
        if (fd.dwFileAttributes & FILE_ATTRIBUTE_REPARSE_POINT) {
            // dwReserved0 contains the reparse tag when FILE_ATTRIBUTE_REPARSE_POINT is set
            ULONG tag = fd.dwReserved0;

            wprintf(L"[REPARSE] %s\n", fullPath.c_str());
            wprintf(L"    Tag: 0x%08X (%s)\n", tag, TagName(tag));
            wprintf(L"    Type: %s\n",
                    (fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) ? L"Directory" : L"File");

            // Decode tag bits
            wprintf(L"    Microsoft: %s | Surrogate: %s\n",
                    (tag & 0x80000000) ? L"Yes" : L"No",
                    (tag & 0x20000000) ? L"Yes (path rewrite)" : L"No (handler)");

            InspectReparsePoint(fullPath.c_str(), tag);
            wprintf(L"\n");
        }

        // Recurse into directories (but NOT into reparse point directories — avoid infinite loops)
        if ((fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) &&
            !(fd.dwFileAttributes & FILE_ATTRIBUTE_REPARSE_POINT)) {
            ScanDirectory(fullPath, depth + 1);
        }

    } while (FindNextFileW(hFind, &fd));

    FindClose(hFind);
}

int wmain(int argc, wchar_t* argv[])
{
    const wchar_t* root = (argc > 1) ? argv[1] : L"C:\\";
    wprintf(L"=== Reparse Point Scanner ===\n");
    wprintf(L"Scanning: %s\n\n", root);

    ScanDirectory(root);

    wprintf(L"\n=== Scan complete ===\n");
    return 0;
}
```

---

## 17. Inspection Commands

**Quick Revision:** Windows provides built-in tools for enumerating and inspecting reparse points from the command line and PowerShell.

**Deep Dive:**

### fsutil reparsepoint

```cmd
:: Read reparse data from a specific path
fsutil reparsepoint query C:\Users\link

:: Output shows: Reparse Tag Value, Reparse Data Length, Reparse Data (hex dump)

:: Delete a reparse point (requires admin for system paths)
fsutil reparsepoint delete C:\ProgramData\junction
```

### dir /AL

```cmd
:: List all reparse points (junctions, symlinks) in a directory
dir /AL /S C:\Users

:: Output format:
:: <JUNCTION>     AppData [C:\Users\Default\AppData]
:: <SYMLINK>      link.txt [target.txt]
:: <SYMLINKD>     linkdir [C:\target\dir]
```

### PowerShell

```powershell
# Find all reparse points under a path
Get-ChildItem -Path C:\ -Recurse -Force -ErrorAction SilentlyContinue |
    Where-Object { $_.Attributes -band [IO.FileAttributes]::ReparsePoint } |
    Select-Object FullName, Attributes, @{N='Target';E={$_.Target}},
                  @{N='LinkType';E={$_.LinkType}}

# Check if a specific path is a reparse point
(Get-Item 'C:\Users\Default\AppData' -Force).Attributes -band
    [IO.FileAttributes]::ReparsePoint

# Get reparse point target
(Get-Item 'C:\Users\Default\AppData' -Force).Target
```

### WinDbg / kd

```
kd> !mft <record_number>
    ; Shows $REPARSE_POINT attribute with tag and data

kd> dt nt!_REPARSE_DATA_BUFFER <address>
    +0x000 ReparseTag       : 0xa000000c
    +0x004 ReparseDataLength : 0x30
    +0x006 Reserved         : 0
    +0x008 SymbolicLinkReparseBuffer : ...

kd> !object \??\C:
    ; Shows object directory entries including symlinks

kd> !object \RPC Control
    ; Lists all objects in the \RPC Control directory
    ; Attackers create symlinks here for LPE chains
```

---

## 18. Version Differences

**Quick Revision:** Reparse point support has evolved significantly from Windows 2000 through Windows 11, with each version adding new tags, capabilities, and security mitigations.

**Deep Dive:**

| Version | Changes |
|---------|---------|
| **Windows 2000** | Reparse points introduced. `IO_REPARSE_TAG_MOUNT_POINT` for junctions and volume mount points. `IO_REPARSE_TAG_SIS` for Single Instance Storage. |
| **Windows Vista** | `IO_REPARSE_TAG_SYMLINK` added. `SeCreateSymbolicLinkPrivilege` required for symlink creation. Transactional NTFS (TxF) adds reparse interaction complexity. |
| **Windows 7** | `IO_REPARSE_TAG_DEDUP` for Data Deduplication (Server only). Hard link limit increased. |
| **Windows 8** | `IO_REPARSE_TAG_WOF` for Windows Overlay Filter (CompactOS). ReFS introduced (limited reparse support initially). |
| **Windows 8.1** | `IO_REPARSE_TAG_WCI` and `WCI_TOMBSTONE` for Windows Container Isolation (Hyper-V containers). |
| **Windows 10 1607** | Cloud Files API (`cfapi.h`) and `IO_REPARSE_TAG_CLOUD*` tags for OneDrive placeholder files. `cldflt.sys` minifilter. |
| **Windows 10 1703** | Developer Mode symlink exception: `SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE` (0x2). Removes admin requirement for symlinks when DevMode is enabled. |
| **Windows 10 1709** | `IO_REPARSE_TAG_PROJFS` for Projected File System (ProjFS). Git VFS support. |
| **Windows 10 1803** | WSL reparse tags: `LX_SYMLINK`, `AF_UNIX`, `LX_FIFO`, `LX_CHR`, `LX_BLK`. `IO_REPARSE_TAG_APPEXECLINK` for UWP app execution aliases. |
| **Windows 10 1903** | `OBJ_DONT_REPARSE` attribute for `OBJECT_ATTRIBUTES` — kernel-level refusal to follow reparse points. |
| **Windows 10 2004** | `PROCESS_MITIGATION_REDIRECTION_TRUST_POLICY` — process mitigation blocking less-trusted reparse points. |
| **Windows 11** | ReFS gains broader reparse tag support. `IO_REPARSE_TAG_ONEDRIVE` specific tag. Dev Drive uses ReFS with reparse tag awareness for package cache acceleration. |

---

## 19. Detection / EDR Angle

**Quick Revision:** Reparse point creation and manipulation are high-value signals for EDR/SIEM systems. Junctions in writable system paths are particularly suspicious as they indicate symlink LPE staging.

**Deep Dive:**

### Detection Signals

1. **Junction creation in `C:\ProgramData\*` or `C:\Users\Public\*`:** A junction in a writable system path that points outside that tree is a high-fidelity staging signal for symlink LPE. Baseline the expected junctions (AppData, Recent, etc.) and alert on new ones.

2. **`CreateSymbolicLinkW` from non-elevated, non-DevMode process:** This call will fail (`ERROR_PRIVILEGE_NOT_HELD`, 1314), but the attempt itself is suspicious — someone is probing for symlink creation capability.

3. **Reparse tag set/unset on files under `C:\Windows` outside installer transactions:** Legitimate reparse point modifications under `C:\Windows` come from Windows Update, servicing stacks, or package installers. Ad-hoc `FSCTL_SET_REPARSE_POINT` in protected paths = tampering.

4. **Mass `CLOUD_*` tag conversion outside OneDrive's PID:** An attacker setting cloud file placeholder tags on non-cloud files can create a "fake cloud" denial-of-access condition — files appear as cloud placeholders but have no sync provider to hydrate them.

5. **WSL `LX_SYMLINK` pointing outside the WSL distribution prefix (`%LOCALAPPDATA%\Packages\...`):** A WSL symlink targeting Win32 system paths outside the WSL sandbox is a WSL escape pattern.

6. **Object directory symlink creation in `\RPC Control\`:** Monitor `NtCreateSymbolicLinkObject` in the `\RPC Control\` directory — this is the standard LPE chain step for per-file targeting.

### Sysmon Coverage

- **Event ID 11 (FileCreate):** Reports file creation including reparse point creation.
- **Event ID 26 (FileDeleteDetected):** Reports reparse point deletion.
- Both events carry reparse data when the `FILE_ATTRIBUTE_REPARSE_POINT` flag is set.

### ETW Providers

- `Microsoft-Windows-Kernel-File` — FileCreate, FileDelete, FileSetReparsePoint events
- `Microsoft-Windows-NTFS` — Low-level NTFS attribute operations including `$REPARSE_POINT` changes

---

## 20. Pitfalls

**Quick Revision:** Seven common pitfalls when working with reparse points, junctions, and symlinks.

**Deep Dive:**

### 1. Forgetting `FILE_FLAG_OPEN_REPARSE_POINT`

Opening a junction or symlink without this flag follows the link transparently. If you want to inspect, delete, or modify the link itself (not the target), you must pass `FILE_FLAG_OPEN_REPARSE_POINT`. Without it, `DeleteFileW` on a symlink deletes the target, not the link.

### 2. Recursive Directory Enumeration Follows Junctions

`FindFirstFile` / `FindNextFile` with recursion will follow junctions into target directories, potentially causing infinite loops (junction A → dir B which contains junction back to A) or scanning unintended areas. Always check `FILE_ATTRIBUTE_REPARSE_POINT` before recursing into a directory:

```c
if ((fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) &&
    !(fd.dwFileAttributes & FILE_ATTRIBUTE_REPARSE_POINT)) {
    // Safe to recurse
}
```

### 3. Confusing Hard Links with Symlinks

Hard links are not reparse points. Calling `FSCTL_GET_REPARSE_POINT` on a hard link returns `ERROR_NOT_A_REPARSE_POINT`. Use `GetFileInformationByHandle` and check `nNumberOfLinks > 1` to detect hard links. `FindFirstFileNameW` enumerates all hard link names for a file.

### 4. Junction Privilege Assumptions

Developers often assume that creating filesystem links requires elevation. Junctions (`mklink /J`) require NO privilege — only write access to the parent directory. This is the root cause of most symlink LPE vulnerabilities. Never trust that a path is "safe" because it requires admin to write to — an attacker may have replaced a writable parent directory with a junction.

### 5. `MAXIMUM_REPARSE_DATA_BUFFER_SIZE` Overrun

The reparse data buffer has a maximum size of 16,384 bytes. Allocating a smaller buffer for `FSCTL_GET_REPARSE_POINT` results in `ERROR_MORE_DATA`. Always allocate at least `MAXIMUM_REPARSE_DATA_BUFFER_SIZE`.

### 6. `dwReserved0` Only Valid with Reparse Attribute

In `WIN32_FIND_DATAW`, the `dwReserved0` field contains the reparse tag ONLY when `FILE_ATTRIBUTE_REPARSE_POINT` is set in `dwFileAttributes`. Reading `dwReserved0` without checking the attribute gives garbage values.

### 7. Cross-Volume Symlinks Break on Volume Offline

Symlinks and junctions that target another volume (`\\?\Volume{GUID}\path`) break if that volume goes offline, is unmounted, or its GUID changes (e.g., after certain disk operations). The link becomes dangling with `STATUS_OBJECT_PATH_NOT_FOUND`. Mount points registered via `mountmgr.sys` are more resilient as the Mount Manager reassigns them on volume re-appearance.

---

## 21. Extra Tool — reparse-watcher.cpp

Real-time monitoring of reparse point creation/deletion events using the USN Journal. Useful for detecting symlink LPE staging in progress.

```cpp
#include <windows.h>
#include <winioctl.h>
#include <stdio.h>

int wmain()
{
    // Open volume handle for USN journal access
    HANDLE hVol = CreateFileW(
        L"\\\\.\\C:",              // volume handle
        GENERIC_READ,
        FILE_SHARE_READ | FILE_SHARE_WRITE,
        NULL,
        OPEN_EXISTING,
        0,
        NULL
    );
    if (hVol == INVALID_HANDLE_VALUE) {
        wprintf(L"[-] Open volume failed (need admin): %lu\n", GetLastError());
        return 1;
    }

    // Query current USN journal state
    USN_JOURNAL_DATA_V0 journalData = {};
    DWORD bytesReturned = 0;
    DeviceIoControl(hVol, FSCTL_QUERY_USN_JOURNAL, NULL, 0,
                    &journalData, sizeof(journalData), &bytesReturned, NULL);

    wprintf(L"[+] USN Journal ID: 0x%llX\n", journalData.UsnJournalID);
    wprintf(L"[+] Watching for reparse point events on C:\\\n\n");

    // Start reading from the current USN position
    READ_USN_JOURNAL_DATA_V0 readData = {};
    readData.StartUsn = journalData.NextUsn;          // start from now
    readData.ReasonMask = USN_REASON_REPARSE_POINT_CHANGE;  // only reparse events
    readData.ReturnOnlyOnClose = FALSE;
    readData.Timeout = 0;
    readData.BytesToWaitFor = 0;
    readData.UsnJournalID = journalData.UsnJournalID;

    BYTE buffer[65536];

    while (TRUE) {
        if (!DeviceIoControl(hVol, FSCTL_READ_USN_JOURNAL,
                &readData, sizeof(readData),
                buffer, sizeof(buffer),
                &bytesReturned, NULL)) {
            Sleep(500);  // journal caught up — wait and retry
            continue;
        }

        // First 8 bytes = next USN to read from
        USN nextUsn = *(USN*)buffer;

        // Walk USN records in the buffer
        PUSN_RECORD_V2 record = (PUSN_RECORD_V2)(buffer + sizeof(USN));
        while ((PBYTE)record < buffer + bytesReturned) {
            if (record->Reason & USN_REASON_REPARSE_POINT_CHANGE) {
                // Extract filename from the USN record
                wchar_t* fileName = (wchar_t*)((PBYTE)record + record->FileNameOffset);
                int nameLen = record->FileNameLength / sizeof(WCHAR);

                wprintf(L"[REPARSE EVENT] %.*s\n", nameLen, fileName);
                wprintf(L"    FileRef:   0x%llX\n", record->FileReferenceNumber);
                wprintf(L"    ParentRef: 0x%llX\n", record->ParentFileReferenceNumber);
                wprintf(L"    Reason:    0x%08X\n", record->Reason);
                wprintf(L"    USN:       0x%llX\n", record->Usn);

                // Decode reason flags relevant to reparse
                if (record->Reason & USN_REASON_REPARSE_POINT_CHANGE)
                    wprintf(L"    -> REPARSE_POINT_CHANGE\n");
                if (record->Reason & USN_REASON_FILE_CREATE)
                    wprintf(L"    -> FILE_CREATE (new reparse point)\n");
                if (record->Reason & USN_REASON_FILE_DELETE)
                    wprintf(L"    -> FILE_DELETE (reparse point removed)\n");

                wprintf(L"\n");
            }

            // Advance to next record (RecordLength includes padding)
            record = (PUSN_RECORD_V2)((PBYTE)record + record->RecordLength);
        }

        readData.StartUsn = nextUsn;
    }

    CloseHandle(hVol);
    return 0;
}
```

---
