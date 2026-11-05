# Lesson 04 — Namespace, Sessions, and Symbolic Links

> **Goal**: Understand `\BaseNamedObjects`, per-session namespaces, `Global\` vs local prefixes, symbolic links and the security implications.

![Namespace Hierarchy and Session Scoping](assets/Lesson-04-namespace-hierarchy.svg)
![Symlink Resolution and Security](assets/Lesson-04-symlink-resolution-security.svg)

---

## 1 — Namespaces Are Session-Scoped

**Quick**: Pre-XP, all named objects lived in `\BaseNamedObjects`. Terminal Services caused cross-session collisions. Post-XP, each session gets `\Sessions\<N>\BaseNamedObjects`. Win32 `CreateMutex(L"MyMutex")` (no prefix) lands in the caller's session BNO.

**Deep Dive**:

Before Windows XP, every named kernel object (mutexes, events, sections, semaphores) lived in a single flat directory: `\BaseNamedObjects`. When Terminal Services arrived, multiple users running the same application would collide on identical object names — session 1's `MyMutex` would conflict with session 2's `MyMutex`.

Post-XP solution: the Object Manager creates a per-session subtree:

```
\Sessions\<N>\BaseNamedObjects
```

When a Win32 app calls `CreateMutex(..., L"MyMutex")` without a prefix, the kernel rewrites the path to `\Sessions\<N>\BaseNamedObjects\MyMutex` where `<N>` is the caller's session ID. Two processes in different sessions never collide.

```
EPROCESS.ObjectTable → per-process handle table
EPROCESS.Session     → session ID (determines BNO subtree)
```

---

## 2 — Prefixes

**Quick**: No prefix = per-session BNO. `Global\` = true global `\BaseNamedObjects`. `Local\` = same as no prefix (per-session). The prefix is consumed by the Win32 layer before the name reaches the kernel.

**Deep Dive**:

| Prefix | Meaning | Resolves To |
|--------|---------|-------------|
| (none) | Per-session BNO of caller | `\Sessions\<N>\BaseNamedObjects\<Name>` |
| `Global\` | True global, system-wide | `\BaseNamedObjects\<Name>` |
| `Local\` | Same as no prefix (per-session) | `\Sessions\<N>\BaseNamedObjects\<Name>` |

```c
// Session 1 process:
CreateEvent(NULL, FALSE, FALSE, L"MyEvent");
// → \Sessions\1\BaseNamedObjects\MyEvent

CreateEvent(NULL, FALSE, FALSE, L"Global\\MyEvent");
// → \BaseNamedObjects\MyEvent (system-wide)

CreateEvent(NULL, FALSE, FALSE, L"Local\\MyEvent");
// → \Sessions\1\BaseNamedObjects\MyEvent (identical to no prefix)
```

The `Global\` and `Local\` prefixes are consumed by the Win32 layer (`kernelbase.dll`) before the path reaches the kernel. The native NT API never sees the prefix — by the time `NtCreateEvent` is called, the full `\BaseNamedObjects\...` or `\Sessions\N\BaseNamedObjects\...` path is already composed.

---

## 3 — Why This Matters

**Quick**: Services run in session 0, user apps in session 1+. Cross-session IPC needs `Global\`. Same-session IPC should NOT use `Global\`. Squatting attacks exploit `Global\` by creating objects before the legitimate app.

**Deep Dive**:

- **Cross-session IPC**: App in user session expects to communicate with a service in session 0 → **must** use `Global\`.
- **Same-session only**: App in session A wants to communicate with another app in same session A only → do **not** use `Global\`.
- **Squatting attacks**: Low-priv process creates `Global\TheTrustedMutex` first → high-priv app calls `OpenMutex` and gets attacker's object. The high-priv process now operates on an object the attacker controls — potential for lock manipulation, signaling confusion, or information leakage.

---

## 4 — Symbolic Links

**Quick**: `OBJECT_SYMBOLIC_LINK` — like Unix symlinks but in the OB namespace. Created by `NtCreateSymbolicLinkObject`. Drive letters (`C:`, `D:`) are symbolic links in `\??\` pointing to `\Device\...`.

**Deep Dive**:

```c
// Creating an OB namespace symbolic link
UNICODE_STRING name;   RtlInitUnicodeString(&name, L"\\??\\Z:");
UNICODE_STRING target; RtlInitUnicodeString(&target,
    L"\\Device\\HarddiskVolume3\\stuff");
OBJECT_ATTRIBUTES oa;
InitializeObjectAttributes(&oa, &name, OBJ_KERNEL_HANDLE, NULL, NULL);
HANDLE h;
NtCreateSymbolicLinkObject(&h, GENERIC_ALL, &oa, &target);
// Now \??\Z: → \Device\HarddiskVolume3\stuff
```

Drive letters are symbolic links:

```
\??\C:  →  \Device\HarddiskVolume3
\??\D:  →  \Device\CdRom0
```

OB symlinks are **not** filesystem symlinks — they exist in the Object Manager namespace and redirect name lookups before they reach any filesystem driver. The `\??\` prefix is the per-session DOS device map that overlays `\GLOBAL??`.

---

## 5 — Symlink Attacks

**Quick**: Classic TOCTOU attack — attacker swaps a symlink target between the security check and the open. `OBJ_DONT_REPARSE` (Win 10 1607+) is the mitigation.

**Deep Dive**:

Classic attack: app reads `C:\victim.txt`. Attacker creates `\??\victim.txt` symlink pointing to `\Device\HarddiskVolume3\Windows\System32\config\SAM` → app inadvertently reads the SAM database.

Mitigations:
- Apps should use full `\??` paths and avoid relative paths
- Object Manager checks symlink expansion against `OBJ_DONT_REPARSE` flag
- `FILE_OPEN_REPARSE_POINT` flag in `NtCreateFile` for filesystem opens

The core vulnerability is **TOCTOU** (time-of-check/time-of-use): the tested target is valid at open-time, but a malicious actor swaps the link's target between the security check and the actual open. `OBJ_DONT_REPARSE` rejects **any** link encountered during traversal, exactly to defeat that race.

---

## 6 — DOS Device Map

**Quick**: `\??` (per-session) overlays `\GLOBAL??`. `CreateFile("C:\\test.txt")` → Win32 prepends `\??\` → Object Manager parses, hits `\??\C:` (symlink) → `\Device\HarddiskVolume3` → continues with remaining path.

**Deep Dive**:

When you call `CreateFile("C:\\test.txt")`:

1. Win32 prepends `\??\` → `\??\C:\test.txt`
2. Object Manager parses, hits `\??\C:` — a symbolic link
3. Link target: `\Device\HarddiskVolume3`
4. Remaining path: `\test.txt`
5. Walk continues → `\Device\HarddiskVolume3\test.txt`
6. Filesystem driver (NTFS) resolves the file

The `\??` directory is per-session — it maps to `\Sessions\<N>\DosDevices\<LUID>`, where LUID is the logon session identifier. The per-LUID directory overlays `\GLOBAL??`, so user-specific drive mappings take precedence over system-wide ones.

---

## 7 — Sandbox / AppContainer Separate Namespaces

**Quick**: UWP and Edge sandbox processes get `\Sessions\<N>\AppContainerNamedObjects\<PackageSID>\` — further isolated. Two different UWP apps cannot see each other's named objects.

**Deep Dive**:

Sandboxed processes (UWP, Edge) have an additional namespace tier:

```
\Sessions\<N>\AppContainerNamedObjects\<PackageSID>\
```

When the AppContainer process calls `CreateMutex(L"Foo")`, the Win32 layer rewrites to `\Sessions\1\AppContainerNamedObjects\<PackageSID>\Foo`. The package SID is derived from the package family name. No special kernel object type exists for "AppContainer mutex" — it's just a directory tree whose ACL gates access.

Cross-process IPC between a UWP app and a desktop helper requires the desktop helper to know the package SID and explicitly open in the AppContainer subtree, or the UWP app's manifest must declare a `capabilities.objectAccess` permission that elevates named objects out of the package-specific subtree.

---

## 8 — Private Namespaces and Boundary Descriptors

**Quick**: `CreatePrivateNamespace` creates a directory gated by a boundary descriptor (SIDs + integrity level). Processes without the matching token can't even see the directory exists. Immune to squatting attacks.

**Deep Dive**:

`CreatePrivateNamespace` (or native `NtCreateDirectoryObjectEx` with a boundary descriptor) creates a directory that looks like a normal `\Sessions\N\BaseNamedObjects\Local` subdirectory but is gated by a boundary descriptor.

A boundary descriptor lists:
- One or more SIDs (caller must be a member of **all**)
- An integrity level (caller's IL must be at least this)
- An optional name (for identification)

```c
// Create a private namespace only Administrators can access
HANDLE bd = CreateBoundaryDescriptorW(L"MyBoundary", 0);
BYTE adminSid[SECURITY_MAX_SID_SIZE];
DWORD sz = sizeof(adminSid);
CreateWellKnownSid(WinBuiltinAdministratorsSid, NULL, adminSid, &sz);
AddSIDToBoundaryDescriptor(&bd, adminSid);  // require Admin membership

SECURITY_ATTRIBUTES sa{};
HANDLE ns = CreatePrivateNamespaceW(&sa, L"D=A;;FA;;;BA", L"MyNS");
// Inside MyNS: only Administrators can OpenPrivateNamespace
```

Kernel enforcement: `ObpLookupObjectName`'s parse loop encounters the boundary-descriptor directory → invokes its special `ParseProcedure` → runs SID/IL check against `PsGetCurrentProcessToken()`. Failure terminates the lookup with `STATUS_ACCESS_DENIED` — no information leaks about whether the object exists.

The boundary descriptor is a small allocation in `\KernelObjects\` scratch that the OB code keeps alive for the namespace's lifetime. An attacker without the right token cannot enumerate, open, or squat names in the namespace.

---

## 9 — APIs

**Quick**: Reference table of all namespace-related APIs.

**Deep Dive**:

| API | Use |
|-----|-----|
| `CreateMutex(W)` / `CreateEvent` / `CreateSemaphore` | Create named object, per-session or global |
| `OpenMutex` / `OpenEvent` etc. | Open existing named object |
| `NtCreateDirectoryObject` | Create OB directory |
| `NtOpenDirectoryObject` | Open OB directory |
| `NtQueryDirectoryObject` | Enumerate directory entries |
| `NtCreateSymbolicLinkObject` | Create OB symlink |
| `NtOpenSymbolicLinkObject` | Open OB symlink |
| `NtQuerySymbolicLinkObject` | Read symlink target string |
| `NtCreateLowBoxToken` | AppContainer token (uses BNO subtree) |
| `CreatePrivateNamespaceW` | Create boundary-descriptor-gated namespace |
| `OpenPrivateNamespaceW` | Open existing private namespace |
| `CreateBoundaryDescriptorW` | Create boundary descriptor for private namespace |
| `AddSIDToBoundaryDescriptor` | Add SID requirement to boundary descriptor |
| `DefineDosDevice` | Create/modify per-LUID device map entries |

---

## 10 — Inspecting

**Quick**: WinObj GUI for visual exploration. WinDbg `!object` for raw namespace walking.

**Deep Dive**:

WinObj GUI: drill down through `\`, `\BaseNamedObjects`, `\Sessions\1\BaseNamedObjects`, `\??`.

```
0: kd> !object \BaseNamedObjects
    // global named objects — services, system-wide IPC

0: kd> !object \Sessions\1\BaseNamedObjects
    // session 1 per-user named objects

0: kd> !object \??\C:
    // C: drive symlink — shows target \Device\HarddiskVolume3

0: kd> !object \Sessions\0\DosDevices
    // session 0 device map

0: kd> !object \GLOBAL??
    // system-wide device map overlay
```

---

## 11 — Practical Example: Single-Instance App

**Quick**: Create a `Global\` mutex with a GUID-based name. If `ERROR_ALREADY_EXISTS`, another instance is running. GUID-based names prevent squatting.

**Deep Dive**:

```c
// Single-instance check using a Global mutex
HANDLE m = CreateMutex(NULL, TRUE, L"Global\\MyApp_SingletonV1");
if (GetLastError() == ERROR_ALREADY_EXISTS) {
    // another instance already running — exit
    ExitProcess(0);
}
// Use a GUID-based name to avoid squatting:
// L"Global\\{8A7D9B2F-1234-5678-9ABC-DEF012345678}"
```

**Security critical**: Use a GUID-based name! A human-readable name like `Global\MyApp` is trivially squatable — attacker creates it first, then your app gets the attacker's object on `OpenMutex`.

---

## 12 — Security Best Practice

**Quick**: Always use `Global\` + GUID for cross-session IPC. Set a restrictive DACL. Check `GetLastError() == ERROR_ALREADY_EXISTS` from `CreateMutex`, not just `OpenMutex` success.

**Deep Dive**:

1. Always use `Global\` with a GUID-based name for IPC across sessions
2. Use a DACL restricting the named object to expected principals: `SECURITY_ATTRIBUTES` with proper `lpSecurityDescriptor`
3. Beware: `OpenMutex` on a non-existent name returns `ERROR_FILE_NOT_FOUND`, but on a squatted name returns the squatter's object → check creation result, not just open
4. Pass `OBJ_DONT_REPARSE` for security-sensitive opens
5. Use `CreatePrivateNamespace` for highest-assurance IPC isolation

---

## 13 — Code: ob_symlink.cpp

**Quick**: Creates an OB symlink inside `\Sessions\1\BaseNamedObjects\Local` pointing at a target event, then opens the event through the symlink. Demonstrates namespace traversal — a miniature of how `\??\C:` resolves to `\Device\HarddiskVolumeN`.

**Deep Dive**:

```cpp
// cl /std:c++17 ob_symlink.cpp ntdll.lib
// Creates a symbolic link in OB namespace and opens an object through it
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

extern "C" NTSTATUS NTAPI NtCreateSymbolicLinkObject(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES, PUNICODE_STRING);

#define SYMBOLIC_LINK_ALL_ACCESS 0xF0001

int wmain() {
    // 1. Create the real target event with a unique name
    HANDLE hReal = CreateEventW(nullptr, TRUE, FALSE,
        L"Local\\real_target_{8A7D-DEMO}");       // lands in session BNO
    if (!hReal) { wprintf(L"event err=%lu\n", GetLastError()); return 1; }

    // 2. Build the symlink pointing at the target event's full OB path
    UNICODE_STRING linkName, target;
    RtlInitUnicodeString(&linkName,
        L"\\Sessions\\1\\BaseNamedObjects\\Local\\alias_demo");
    RtlInitUnicodeString(&target,
        L"\\Sessions\\1\\BaseNamedObjects\\real_target_{8A7D-DEMO}");

    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &linkName,
        OBJ_CASE_INSENSITIVE, nullptr, nullptr);   // case-insensitive lookup

    HANDLE hLink;
    NTSTATUS s = NtCreateSymbolicLinkObject(
        &hLink, SYMBOLIC_LINK_ALL_ACCESS, &oa, &target);
    if (s < 0) { wprintf(L"symlink=%08x\n", s); return 1; }

    // 3. Open the event THROUGH the alias — OB walks the symlink
    HANDLE hAlias = OpenEventW(SYNCHRONIZE | EVENT_MODIFY_STATE, FALSE,
                               L"Local\\alias_demo");    // follows the link
    wprintf(L"opened via symlink: %p (err=%lu)\n", hAlias, GetLastError());

    CloseHandle(hAlias); CloseHandle(hLink); CloseHandle(hReal);
}
```

**Key observations**:
- The symlink target is resolved **lazily** on every `Open*` call — if you delete the underlying event before opening the alias, the open fails with `STATUS_OBJECT_NAME_NOT_FOUND`
- This late-binding is the root of the **symlink TOCTOU**: tested target at open-time, but a malicious actor swaps the link's target between your security check and the open
- `OBJ_DONT_REPARSE` rejects any link encountered during traversal, defeating the race
- Symlinks in OB require **fully-rooted absolute paths** — the kernel restarts parse from the absolute target, not relative to the symlink's directory

---

## 14 — Ob*/Obp* Call Graph for Name Resolution

**Quick**: Every named-object open runs through `ObpLookupObjectName`, which walks the path component by component, hashing each into one of the 37 buckets per `_OBJECT_DIRECTORY`. Symlinks cause restart; parse procedures hand off to device drivers.

**Deep Dive**:

```
OpenEventW(L"Global\\Foo")                    (kernelbase.dll)
  → NtOpenEvent                                (ntdll syscall stub)
  → NtOpenEvent (kernel side)
      → ObOpenObjectByName
          → ObpCaptureObjectName               (probe UNICODE_STRING from user-mode)
          → ObpLookupObjectName                (the namespace walker)
              loop over '\' components:
                ObpLookupDirectoryEntry         (hash bucket scan)
                  → if directory: recurse, next component
                  → if symlink:   ObpParseSymbolicLink, restart
                  → if leaf:      Type.ParseProcedure or return
              SeAccessCheck on terminal object's SD
          → ObpCreateHandle                    (insert into caller's table)
      → return numeric HANDLE to user
```

`ObpLookupObjectName` is the heart of the system. It walks the path one component at a time:
- Maintains a `RootDirectory` pointer starting at `\` (or the `RootDirectory` in `OBJECT_ATTRIBUTES`)
- At each `\`, hashes the next component into one of **37 hash buckets** of the current `_OBJECT_DIRECTORY` (bucket count is hard-coded; verify with `dt nt!_OBJECT_DIRECTORY`)
- Walks the singly-linked bucket chain
- **Directory match** → follow down, next component
- **Symlink match** → `ObpParseSymbolicLink`, restart from root with new path
- **Parse-procedure match** → hand off to type-specific code (e.g., `IopParseDevice` for filesystem)
- The walk happens under a per-directory **shared push-lock** — concurrent opens hit different buckets without contention

**DeviceMap substitution**: When the path starts with `\??`, the kernel substitutes the calling process's `EPROCESS.DeviceMap` directory in place of the literal `\??\` prefix. This is the per-session redirection mechanism. The DOS device map is resolved **before** the lookup starts — not lazily during the walk.

---

## 15 — Full Struct: _OBJECT_SYMBOLIC_LINK

**Quick**: Contains `LinkTarget` (the target string), `DosDeviceDriveIndex` (1–26 for drive letters), `AccessMask` (applied through the link), and flags including `IsCallback` for dynamic symlinks used by silos/containers.

**Deep Dive**:

```c
typedef struct _OBJECT_SYMBOLIC_LINK {
    LARGE_INTEGER CreationTime;           // +0x00  timestamp
    union {
        UNICODE_STRING LinkTarget;        // +0x08  16 bytes — the target path
        struct {
            USHORT Reserved0;
            USHORT Reserved1;
            ULONG  Reserved2;
            PVOID  RemoteLinkTarget;      // not used in current builds
        };
    };
    ULONG  DosDeviceDriveIndex;           // 1..26 for C:..Z:, else 0
    ULONG  AccessMask;                    // mask applied through the link
    union {
        ULONG Flags;
        struct {
            ULONG IsCallback        : 1;  // dynamic resolution callback
            ULONG IsAdminAccessOnly : 1;  // only admin can follow
            ULONG IsLUIDMapped      : 1;  // per-LUID drive letter
            ULONG Spare             : 29;
        };
    };
    // callback-mode links: PCALLBACK_FUNCTION ResolveRoutine; PVOID Context;
} OBJECT_SYMBOLIC_LINK;
```

**Key fields**:
- **LinkTarget**: Literal target string captured at create time. Immutable after creation (unless callback mode).
- **DosDeviceDriveIndex**: Set when the link's parent directory is a DOS device map and the name is a drive letter. The kernel maintains a quick-lookup array keyed by drive letter so `\??\C:` resolves **without** a hash bucket walk.
- **IsCallback**: The most interesting flag. Marks a **dynamic symlink** whose target is computed by a kernel callback every time the link is traversed. This is how silos, container redirection, and per-LUID drive mappings work — when a sandbox process resolves `\??\C:`, the callback inspects the process's silo/job context and rewrites the target on the fly.

---

## 16 — Object Name Resolution: Worked Example

**Quick**: Full 14-step trace of `CreateFileW(L"C:\\foo.txt")` from Win32 through the kernel — device map substitution, symlink resolution, filesystem handoff, IRP_MJ_CREATE, and handle insertion.

**Deep Dive**:

Trace what happens when a user-mode process in session 1 calls `CreateFileW(L"C:\\foo.txt", ...)`:

```
 1. Win32 layer prepends \??\ → "\\??\\C:\\foo.txt"
 2. NtCreateFile dispatched into the kernel
 3. ObOpenObjectByName receives full path
 4. ObpLookupObjectName starts at root \
 5. First component "??": kernel detects special prefix, substitutes
    EPROCESS.DeviceMap (→ \Sessions\1\DosDevices\<LUID>)
 6. Next component "C:": hashed in device map's bucket array;
    matches SymbolicLink → LinkTarget = "\Device\HarddiskVolume3"
 7. ObpParseSymbolicLink: replaces "\??\C:" with target string
    Remaining path → "\Device\HarddiskVolume3\foo.txt"
    Lookup RESTARTS from \ with new path
 8. Walk \Device → hits HarddiskVolume3 — a DEVICE_OBJECT
 9. Device type's ParseProcedure = IopParseDevice
10. IopParseDevice STOPS the OB walk; builds IRP_MJ_CREATE
    with residual "\foo.txt" as the FileName field
11. IRP handed down the filesystem stack (NTFS)
12. NTFS resolves \foo.txt on volume 3, builds FILE_OBJECT
13. Back in ObOpenObjectByName: SeAccessCheck against FILE_OBJECT's SD
14. ObpCreateHandle inserts FILE_OBJECT into caller's handle table
    NtCreateFile returns the numeric HANDLE
```

**Steps 5–6 are the per-session magic**: Two processes in different sessions calling `CreateFileW(L"C:\\foo.txt")` may land on different `\Device\HarddiskVolume*` objects if a per-session drive substitution was active (RDP redirected drives, `subst` commands, AppContainer redirects). The kernel never compares the two final paths — by the time they reach NTFS they look identical.

---

## 17 — Per-LUID Drive Letters

**Quick**: Each interactive logon gets its own LUID. Per-LUID device maps live at `\Sessions\0\DosDevices\<LUID>`. `EPROCESS.DeviceMap` points here, not at `\??\`. User A's `Z:` drive is invisible to user B.

**Deep Dive**:

Each interactive logon gets its own LUID (Locally Unique Identifier). The kernel stores per-LUID device maps under:

```
\Sessions\0\DosDevices\<LUID>
```

`EPROCESS.DeviceMap` points at this directory, not the global `\??\`. When user A maps `Z:` to a network share, the symlink lives under user A's LUID directory and is **invisible** to user B's processes even within the same session.

`subst` and `New-PSDrive` (PowerShell) work the same way — they call `DefineDosDevice` which creates a symlink in the calling process's device map.

`DDD_NO_BROADCAST_SYSTEM` controls whether the mapping is:
- **Per-LUID** (default) — only the calling user's processes see it
- **System-wide** — visible to all processes

---

## 18 — AppContainer / Package Namespaces

**Quick**: UWP and Edge get `\Sessions\<N>\AppContainerNamedObjects\<PackageSID>\`. Package SID derived from package family name. No special kernel object type — just directory ACLs gating access.

**Deep Dive**:

```
\Sessions\<N>\AppContainerNamedObjects\<PackageSID>\
```

When the AppContainer process calls `CreateMutex(L"Foo")`, the Win32 layer rewrites to `\Sessions\1\AppContainerNamedObjects\<PackageSID>\Foo`. The package SID is derived from the package family name; two different UWP apps cannot see each other's named objects.

The chain still ends at a leaf object in the OB namespace — there is no special kernel object type. It's just a directory tree whose ACL gates access.

Cross-process IPC implications:
- Desktop helper must know the package SID to open objects in the AppContainer subtree
- OR the UWP app's manifest must declare `capabilities.objectAccess` to elevate out of the subtree

---

## 19 — Boundary Descriptors (Private Namespaces)

**Quick**: `CreatePrivateNamespace` builds a directory gated by a boundary descriptor listing required SIDs and integrity level. Immune to squatting — attackers without the right token can't even see the directory.

**Deep Dive**:

```c
// Create a boundary descriptor requiring Administrator SID
HANDLE bd = CreateBoundaryDescriptorW(L"MyBoundary", 0);
BYTE adminSid[SECURITY_MAX_SID_SIZE];
DWORD sz = sizeof(adminSid);
CreateWellKnownSid(WinBuiltinAdministratorsSid, NULL, adminSid, &sz);
AddSIDToBoundaryDescriptor(&bd, adminSid);   // must be an Admin

SECURITY_ATTRIBUTES sa{};
HANDLE ns = CreatePrivateNamespaceW(&sa, L"D=A;;FA;;;BA", L"MyNS");
// Only Administrators can OpenPrivateNamespace("MyNS")
```

`OpenPrivateNamespace` verifies the calling process's token against every SID in the boundary descriptor **before** the OB layer consults the namespace directory.

Kernel enforcement:
1. `ObpLookupObjectName`'s parse loop encounters the boundary-descriptor directory
2. Invokes the directory's special `ParseProcedure`
3. Runs SID/IL check against `PsGetCurrentProcessToken()`
4. Failure → `STATUS_ACCESS_DENIED` — no information leak about object existence

---

## 20 — OBJ_* Attribute Reference

**Quick**: `OBJECT_ATTRIBUTES.Attributes` flags control the entire name lookup. Key flags: `OBJ_DONT_REPARSE` (symlink TOCTOU mitigation), `OBJ_OPENLINK` (open the symlink itself), `OBJ_KERNEL_HANDLE`, `OBJ_PERMANENT`.

**Deep Dive**:

| Constant | Value | Meaning |
|----------|-------|---------|
| `OBJ_INHERIT` | 0x0002 | Handle marked inheritable |
| `OBJ_PERMANENT` | 0x0010 | Object survives last CloseHandle (requires `SeCreatePermanentPrivilege`) |
| `OBJ_EXCLUSIVE` | 0x0020 | Object cannot be opened a second time |
| `OBJ_CASE_INSENSITIVE` | 0x0040 | Name comparison case-insensitive |
| `OBJ_OPENIF` | 0x0080 | Create-if-not-exist; opens existing if present |
| `OBJ_OPENLINK` | 0x0100 | Open the symlink itself, not its target |
| `OBJ_KERNEL_HANDLE` | 0x0200 | Handle in System (PID 4) table; usable from any context |
| `OBJ_FORCE_ACCESS_CHECK` | 0x0400 | Apply user-mode access check even when caller is KernelMode |
| `OBJ_IGNORE_IMPERSONATED_DEVICEMAP` | 0x0800 | Use process device map, not thread's impersonation device map |
| `OBJ_DONT_REPARSE` | 0x1000 | Fail if any symlink encountered during walk |

**`OBJ_DONT_REPARSE`** (Win 10 1607+): The modern mitigation for symlink TOCTOU. An app that needs to open exactly the path it specified — no follow-the-link semantics — passes this flag. The kernel returns `STATUS_REPARSE_POINT_ENCOUNTERED` (0xC000050B) on any link in the walk. Most filesystem-hardening libraries use this for opens that cross attacker-controllable directories.

**`OBJ_OPENLINK`**: The opposite — tells the walker to stop at the symlink object instead of following it. Required when you want to inspect or delete the link itself.

---

## 21 — Detection / EDR Angles

**Quick**: Drive-letter symlink swaps, suspicious OB directory creation, `OBJ_PERMANENT` use by non-SYSTEM, and AppContainer namespace breakout are all detectable attack patterns.

**Deep Dive**:

1. **Drive-letter symlink swaps**: Malicious process calls `DefineDosDevice` to redirect `\??\C:` to attacker-controlled volume, waits for privileged process to open `C:\Windows\System32\...`. EDRs watch `NtCreateSymbolicLinkObject` on `\??\` children and alert on non-installer processes creating drive-letter links.

2. **OB directory creation by non-system**: `\BaseNamedObjects\` should rarely see new subdirectories at runtime. A process calling `NtCreateDirectoryObject` inside `\BaseNamedObjects\` is suspicious — common DLL-hijacking-via-named-object setup.

3. **`OBJ_PERMANENT` use**: Permanent objects survive their creator's exit. Creation requires `SeCreatePermanentPrivilege` which only SYSTEM has by default. Permanent objects in `\BaseNamedObjects` created by non-SYSTEM tokens indicate token theft.

4. **AppContainer namespace breakout**: A UWP process opening objects outside `\Sessions\<N>\AppContainerNamedObjects\<PackageSID>\` (e.g., directly at `\BaseNamedObjects\Foo`) likely has an undocumented capability or is exercising a kernel vulnerability.

Microsoft Defender for Endpoint surfaces #2 and #3 as part of "Object Manager namespace anomalies" detection. Sysmon Event ID 17/18 (named pipe create/connect) covers one specific object type.

---

## 22 — BNO Redirection (Silos and Containers)

**Quick**: Server Silos redirect `\BaseNamedObjects` to `\Silos\<N>\BaseNamedObjects`. Two containers can't collide on named objects even with identical names. `EPROCESS.Silo` holds the silo context.

**Deep Dive**:

Server Silos and Argon/Helium containers redirect `\BaseNamedObjects`:

```
\Silos\<N>\BaseNamedObjects
```

When a process is associated with a server silo (via `NtSetInformationJobObject(JobObjectSiloRootDirectory, ...)`), the kernel transparently rewrites every `\BaseNamedObjects\Foo` lookup to `\Silos\<N>\BaseNamedObjects\Foo`. Two containers on the same host cannot collide on named objects even with identical code paths.

The mechanism is the same boundary-descriptor-style `ParseProcedure` substitution. `EPROCESS.Silo` (Win 10 1607+) holds the silo context; the OB layer reads it once per lookup and rewrites the path accordingly.

---

## 23 — Code: verify_drive.cpp

**Quick**: Detects whether `\??\C:` has been silently redirected by reading the symlink target and comparing against expected `\Device\HarddiskVolume*`. Pre-flight security check to defeat drive-symlink-swap attacks.

**Deep Dive**:

```cpp
// cl /std:c++17 verify_drive.cpp ntdll.lib
// Detect drive-letter symlink swaps — security pre-flight check
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#define SYMBOLIC_LINK_QUERY 0x0001

extern "C" NTSTATUS NTAPI NtOpenSymbolicLinkObject(
    PHANDLE LinkHandle, ACCESS_MASK DesiredAccess, POBJECT_ATTRIBUTES Oa);

extern "C" NTSTATUS NTAPI NtQuerySymbolicLinkObject(
    HANDLE LinkHandle, PUNICODE_STRING LinkTarget, PULONG ReturnedLength);

static bool ResolveDrive(const wchar_t* drive, wchar_t* out, ULONG outChars) {
    wchar_t path[64];
    swprintf_s(path, L"\\??\\%s", drive);           // build \??\C: path

    UNICODE_STRING name;
    RtlInitUnicodeString(&name, path);
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &name,
        OBJ_CASE_INSENSITIVE, nullptr, nullptr);    // case-insensitive

    HANDLE h;
    NTSTATUS s = NtOpenSymbolicLinkObject(
        &h, SYMBOLIC_LINK_QUERY, &oa);              // open the symlink object itself
    if (s < 0) { wprintf(L"open %s: 0x%08x\n", path, s); return false; }

    wchar_t buf[260] = {};
    UNICODE_STRING target = { 0, sizeof(buf) - sizeof(wchar_t), buf };
    ULONG ret = 0;
    s = NtQuerySymbolicLinkObject(h, &target, &ret); // read target string
    CloseHandle(h);
    if (s < 0) { wprintf(L"query: 0x%08x\n", s); return false; }

    if (target.Length / sizeof(wchar_t) >= outChars) return false;
    wcsncpy_s(out, outChars, target.Buffer,
              target.Length / sizeof(wchar_t));       // copy to output
    out[target.Length / sizeof(wchar_t)] = L'\0';
    return true;
}

int wmain(int argc, wchar_t** argv) {
    const wchar_t* drive = (argc >= 2) ? argv[1] : L"C:";
    wchar_t target[260];
    if (!ResolveDrive(drive, target, _countof(target))) return 1;

    wprintf(L"%s -> %s\n", drive, target);

    // Heuristic: anything not under known device prefixes is suspicious
    const wchar_t* allowed[] = {
        L"\\Device\\HarddiskVolume",       // local NTFS/ReFS volumes
        L"\\Device\\Mup\\",                // network UNC paths
        L"\\Device\\LanmanRedirector\\",   // SMB redirector
    };
    bool ok = false;
    for (const auto* p : allowed) {
        if (wcsncmp(target, p, wcslen(p)) == 0) { ok = true; break; }
    }
    wprintf(L"verdict: %s\n",
            ok ? L"benign" : L"SUSPICIOUS - drive redirected");
    return ok ? 0 : 2;
}
```

**Practical notes**:
- `UNICODE_STRING.MaximumLength` is critical — `NtQuerySymbolicLinkObject` writes into the buffer and returns `STATUS_BUFFER_TOO_SMALL` if too small. 260 wchars covers MAX_PATH; volume GUIDs may need 64+ chars.
- Real-world detection compares against a **baseline** captured at service startup, then alerts if the target drifts. Static allowlist suffices for first-time checks; baseline comparison catches the actual attack.
- Volume Shadow Copy, dynamic disks, and BitLocker pre-boot scenarios rewrite `\Device\HarddiskVolume*` on the fly.

---

## 24 — Version Differences

| Version | Change |
|---------|--------|
| Win 2000 | Single global `\BaseNamedObjects`, no per-session split |
| Win XP / 2003 | Per-session BNO introduced; `Local\` / `Global\` prefixes added |
| Vista | `CreatePrivateNamespace` + boundary descriptors |
| Win 7 | `OBJ_IGNORE_IMPERSONATED_DEVICEMAP` flag |
| Win 8 / 2012 | AppContainer namespace `\Sessions\N\AppContainerNamedObjects\<PackageSID>\` |
| Win 10 1607 | `OBJ_DONT_REPARSE` flag, Server Silo BNO redirection |
| Win 10 1809 | Helium/Argon container namespaces (`\Silos\<N>\BaseNamedObjects`) |
| Win 11 | Win32App-compat namespace shims for sandboxed Win32 apps |

---

## 25 — Pitfalls

1. **Hard-coded `\Sessions\1\` paths**: Session number is dynamic. Use `ProcessIdToSessionId(GetCurrentProcessId(), &sid)` to find your own.

2. **Forgetting `Global\` for cross-session IPC**: Services run in session 0; user apps in session 1+. Without `Global\`, names live in different sub-namespaces.

3. **Trusting `OpenMutex` success**: A squatted name yields the attacker's object, not yours. Always pair with `GetLastError() == ERROR_ALREADY_EXISTS` from a prior `CreateMutex`.

4. **Following symlinks in security-sensitive opens**: Pass `OBJ_DONT_REPARSE` or use `FILE_OPEN_REPARSE_POINT` in `NtCreateFile`.

5. **Mixing `OBJ_KERNEL_HANDLE` and `OBJ_INHERIT`**: Kernel handles aren't inheritable; the combination silently drops `OBJ_INHERIT`.

6. **`Local\` is NOT a separate namespace**: `Local\Foo` and `Foo` both end up in `\Sessions\<N>\BaseNamedObjects\Foo`. It's a Win32 alias, not isolation.

7. **`DefineDosDevice` without `DDD_RAW_TARGET_PATH`**: The API path-canonicalises the target by default, which can mangle volume-GUID paths.

---

## 26 — Code: dump_dir.cpp (Enumerating a Directory Object)

**Quick**: `NtQueryDirectoryObject` walks a directory's hash buckets and returns name + type-name pairs. Pattern: one-cookie-at-a-time with `ReturnSingleEntry = TRUE`.

**Deep Dive**:

```cpp
// cl /std:c++17 dump_dir.cpp ntdll.lib
// Enumerate contents of an Object Manager directory
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef struct _OBJECT_DIRECTORY_INFORMATION {
    UNICODE_STRING Name;       // object name within this directory
    UNICODE_STRING TypeName;   // type name: "Mutant", "Event", "SymbolicLink", etc.
} OBJECT_DIRECTORY_INFORMATION;

extern "C" NTSTATUS NTAPI NtOpenDirectoryObject(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES);
extern "C" NTSTATUS NTAPI NtQueryDirectoryObject(
    HANDLE, PVOID, ULONG, BOOLEAN, BOOLEAN, PULONG, PULONG);

#define DIRECTORY_QUERY 0x0001

int wmain(int argc, wchar_t** argv) {
    UNICODE_STRING path;
    RtlInitUnicodeString(&path,
        argc >= 2 ? argv[1] : L"\\BaseNamedObjects");  // default: global BNO
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &path,
        OBJ_CASE_INSENSITIVE, nullptr, nullptr);

    HANDLE h;
    NTSTATUS s = NtOpenDirectoryObject(&h, DIRECTORY_QUERY, &oa);
    if (s < 0) { wprintf(L"open: 0x%08x\n", s); return 1; }

    BYTE buf[16384];                                    // 16 KB buffer
    ULONG ctx = 0, ret = 0;
    while ((s = NtQueryDirectoryObject(h, buf, sizeof(buf),
               TRUE,          // ReturnSingleEntry = TRUE (one per call)
               FALSE,         // RestartScan = FALSE (continue from ctx)
               &ctx, &ret)) >= 0) {
        auto* di = (OBJECT_DIRECTORY_INFORMATION*)buf;
        wprintf(L"  %-32.*s  %.*s\n",
                di->Name.Length / 2, di->Name.Buffer,
                di->TypeName.Length / 2, di->TypeName.Buffer);
        if (s == STATUS_NO_MORE_ENTRIES) break;
    }
    CloseHandle(h);
}
```

**Key details**:
- `ReturnSingleEntry = TRUE` returns one object per call — simpler bookkeeping at the cost of more syscalls
- Pass `FALSE` to get as many entries as fit in `buf`; entries returned as contiguous array terminated by NULL `UNICODE_STRING`
- Each `Name.Buffer` / `TypeName.Buffer` points into the same buffer — copy strings out before the next call
- The `ctx` cookie maintains position across calls — always pass the value from the previous call

---

## 27 — Diagrams

| Diagram | File | Description |
|---------|------|-------------|
| Namespace Hierarchy | ![Hierarchy](assets/Lesson-04-namespace-hierarchy.svg) | Per-session BNO, Global vs Local, AppContainer subtree, Silo redirection, private namespaces, per-LUID device maps |
| Symlink Resolution & Security | ![Resolution](assets/Lesson-04-symlink-resolution-security.svg) | CreateFileW resolution trace, ObpLookupObjectName flow, _OBJECT_SYMBOLIC_LINK struct, OBJ_* flags, attacks, EDR detection |

---

## 28 — Bonus: WinDbg Namespace Commands

```
!object \
    // root of OB namespace — all top-level directories

!object \BaseNamedObjects
    // global named objects — mutexes, events, sections

!object \Sessions\1\BaseNamedObjects
    // session 1 per-user objects

!object \??\C:
    // C: drive symlink — shows LinkTarget

!object \GLOBAL??
    // system-wide device map

!object \Sessions\0\DosDevices
    // per-session device map root

!object \Device
    // all device objects

dt nt!_OBJECT_SYMBOLIC_LINK <addr>
    // raw symlink structure: LinkTarget, Flags, DosDeviceDriveIndex

dt nt!_OBJECT_DIRECTORY <addr>
    // directory with 37 hash buckets

dx @$cursession.Processes[<pid>].KernelObject.DeviceMap
    // process's device map pointer

!devobj \Device\HarddiskVolume3
    // device object details for a volume
```

---

## 29 — Bonus: Quick Revision Table

| Topic | Key Point |
|-------|-----------|
| Pre-XP BNO | Single global `\BaseNamedObjects` — collision-prone |
| Post-XP BNO | Per-session: `\Sessions\<N>\BaseNamedObjects` |
| No prefix | Per-session BNO of caller |
| `Global\` prefix | True global `\BaseNamedObjects` |
| `Local\` prefix | Same as no prefix (Win32 alias) |
| Drive letters | Symbolic links: `\??\C:` → `\Device\HarddiskVolume3` |
| `\??` | Per-session DOS device map overlaying `\GLOBAL??` |
| Per-LUID maps | `\Sessions\0\DosDevices\<LUID>` — per-user drive letters |
| AppContainer | `\Sessions\N\AppContainerNamedObjects\<PackageSID>\` |
| Private namespace | `CreatePrivateNamespace` + boundary descriptor (SIDs + IL) |
| Silo BNO | `\Silos\<N>\BaseNamedObjects` — container isolation |
| 37 hash buckets | Hard-coded per `_OBJECT_DIRECTORY` |
| `ObpLookupObjectName` | Heart of namespace: walk, hash, follow/restart/handoff |
| DeviceMap substitution | `EPROCESS.DeviceMap` replaces `\??\` before lookup |
| `ParseProcedure` | Type-specific handoff (IopParseDevice for filesystem) |
| `_OBJECT_SYMBOLIC_LINK` | LinkTarget + DosDeviceDriveIndex + IsCallback flag |
| IsCallback links | Dynamic resolution via kernel callback (silos, per-LUID) |
| `OBJ_DONT_REPARSE` | Symlink TOCTOU mitigation (Win 10 1607+) |
| `OBJ_OPENLINK` | Open the symlink itself, not its target |
| `OBJ_PERMANENT` | Survives last close; requires `SeCreatePermanentPrivilege` |
| `OBJ_KERNEL_HANDLE` | System (PID 4) table; survives any process exit |
| Squatting defense | GUID-based names + DACL + `CreateMutex` error check |
| `DefineDosDevice` | Creates per-LUID symlinks; `DDD_RAW_TARGET_PATH` for volume GUIDs |
| Sysmon 17/18 | Named pipe create/connect detection |
| `!object` | Primary WinDbg command for namespace exploration |
