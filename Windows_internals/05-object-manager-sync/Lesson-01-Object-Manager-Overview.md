# Lesson 01 — Object Manager Overview

> Module 5 — Object Manager & Synchronization | Windows Internals Deep-Dive
> Understand the Object Manager — types, instances, namespace, Ob* routines, and the kernel's universal resource substrate.

---

## 1. Why Object Manager?

**Quick**: The kernel manages hundreds of resource types (files, processes, threads, mutexes, sections, devices, drivers, registry keys, ALPC ports) uniformly via the Object Manager (`nt!Ob*`). It provides refcounting, permissions (DACL), handles for user-mode access, optional naming, and namespace organization.

**Deep Dive**:

Each kernel object type registers with `ObCreateObjectType` and the Object Manager handles the rest — lifetime, security, naming, handle management. Without it, every subsystem would need its own reference-counting, security-check, and handle-table code. The OM is the **generic substrate** that unifies all kernel resources.

The five services the OM provides per object:

1. **Lifetime management** — reference counting (PointerCount + HandleCount)
2. **Permissions** — DACL-based access control on every handle open
3. **Handles** — user-mode opaque integers that map to kernel pointers
4. **Naming** — optional name for lookup (e.g., `\Device\HarddiskVolume3`)
5. **Namespace** — hierarchical directory tree for organization

---

## 2. Types and Instances

**Quick**: Two-level architecture — `_OBJECT_TYPE` (metadata for a class) and Object Instance (header + body). Types live in `\ObjectTypes\`.

**Deep Dive**:

- **Object Type (`_OBJECT_TYPE`)**: Metadata for a class of objects — name ("Process", "File", etc.), default access mask, and procedure pointers: Open, Close, Delete, Parse, Security.
- **Object Instance**: Actual instance with a header (`_OBJECT_HEADER`) + body. Body content depends on type (e.g., `_EPROCESS` for Process type, `_FILE_OBJECT` for File type).

Type instances are registered in the directory `\ObjectTypes\` (visible via WinObj). Each type gets an index in `nt!ObTypeIndexTable[]`.

---

## 3. Common Types

**Quick**: Core mapping of type names to their body structures.

**Deep Dive**:

| Type | Body |
|------|------|
| Process | `_EPROCESS` |
| Thread | `_ETHREAD` |
| Job | `_EJOB` |
| Token | `_TOKEN` |
| Section | `_SECTION` |
| File | `_FILE_OBJECT` |
| Key | `_CM_KEY_BODY` |
| Event | `_KEVENT` |
| Mutant | `_KMUTANT` |
| Semaphore | `_KSEMAPHORE` |
| Timer | `_KTIMER` |
| Directory | `_OBJECT_DIRECTORY` |
| SymbolicLink | `_OBJECT_SYMBOLIC_LINK` |
| Device | `_DEVICE_OBJECT` |
| Driver | `_DRIVER_OBJECT` |
| AlpcPort | `_ALPC_PORT` |
| WindowStation | (win32k) |
| Desktop | (win32k) |

---

## 4. Namespace

**Quick**: Hierarchical namespace separate from filesystem, root `\`. Key directories: `\??` (DOS device map), `\Device`, `\Driver`, `\BaseNamedObjects`, `\Sessions\<N>\BaseNamedObjects`, `\KernelObjects`.

**Deep Dive**:

| Path | Contents |
|------|----------|
| `\??` | DOS device map (per-session) |
| `\GLOBAL??` | Global DOS device map (session 0) |
| `\Device` | Device objects |
| `\Driver` | Driver objects |
| `\BaseNamedObjects` | Named mutexes, events, etc. (session 0 default) |
| `\Sessions\<N>\BaseNamedObjects` | Per-session named objects |
| `\KernelObjects` | System-wide events (LowMemory, HighMemory, etc.) |
| `\Windows\WindowStations\WinSta0\Default` | Desktop objects |
| `\RPC Control` | RPC ALPC ports |
| `\KnownDlls`, `\KnownDlls32` | Loader-known DLLs |
| `\NLS` | Locale tables |
| `\FileSystem` | FS drivers |

---

## 5. Lookups

**Quick**: `ObReferenceObjectByName` walks the namespace path. User-mode equivalent: `NtCreateFile` / `NtOpenFile` with the path.

**Deep Dive**:

```c
// Kernel-mode lookup by name
UNICODE_STRING name;
RtlInitUnicodeString(&name, L"\\Device\\HarddiskVolume3");  // target object path

PFILE_OBJECT obj;
ObReferenceObjectByName(
    &name,                    // full path in OB namespace
    OBJ_CASE_INSENSITIVE,    // case-insensitive lookup
    NULL,                     // no access state override
    FILE_READ_DATA,           // desired access
    *IoFileObjectType,        // expected type (validates result)
    KernelMode,               // requestor mode
    NULL,                     // parse context
    &obj);                    // receives referenced pointer
```

Under the hood, `ObpLookupObjectName` tokenizes the path on `\` boundaries and at each step calls the parent directory's `ParseProcedure`. For most kernel objects the directory's `ObpParseSymbolicLink` handles re-anchoring after a symlink hit; for files, `IopParseDevice` takes over once the path crosses a `_DEVICE_OBJECT` (it stops walking the OB namespace and hands the residual string to the filesystem's `IRP_MJ_CREATE` handler).

Every successful component traversal performs an `ObpIncrementHandleCount`-style reference on the intermediate object so it cannot disappear mid-walk — this is why a process holding an open handle to `\Device\HarddiskVolumeN` keeps the volume mountable even after a forced dismount attempt.

---

## 6. Object Lifetime

**Quick**: Each object header has `PointerCount` (total references) and `HandleCount` (open handles). When both reach 0, kernel calls `Type.DeleteProcedure` and frees pool memory.

**Deep Dive**:

- `PointerCount` — total references: kernel pointers + handles
- `HandleCount` — open handles only

Lifecycle:
1. `ObReferenceObject` increments `PointerCount`
2. `ObDereferenceObject` decrements `PointerCount`
3. When both counters reach 0 → kernel calls `Type.DeleteProcedure` → frees pool memory

The two-counter design allows kernel code to hold a raw pointer (PointerCount > 0) even after all user-mode handles are closed (HandleCount == 0). The object survives until the last kernel reference is dropped.

---

## 7. Creating an Object (Kernel)

**Quick**: `ObCreateObject` allocates header + body, `ObInsertObject` publishes it to the caller's handle table.

**Deep Dive**:

```c
// Kernel-mode object creation pattern
PFOO_OBJECT obj;
OBJECT_ATTRIBUTES attrs;
InitializeObjectAttributes(&attrs, NULL, OBJ_KERNEL_HANDLE, NULL, NULL);  // kernel handle table

ObCreateObject(
    KernelMode,           // requestor mode
    FooObjectType,        // registered object type
    &attrs,               // attributes (name, root dir, security)
    KernelMode,           // object-attributes mode
    NULL,                 // parse context
    sizeof(FOO_OBJECT),   // body size
    0,                    // paged pool charge
    0,                    // non-paged pool charge
    (PVOID*)&obj);        // receives pointer to body

// fill obj fields here...

HANDLE handle;
ObInsertObject(
    obj,                  // object to publish
    NULL,                 // access state
    FOO_ALL_ACCESS,       // granted access
    0,                    // additional info
    NULL,                 // new object (out, optional)
    &handle);             // receives handle
```

`ObCreateObject` allocates the header + body + optional sub-headers. `ObInsertObject` publishes the object to the caller's handle table with the requested access mask.

---

## 8. Inspecting

**Quick**: `!object` for namespace browsing, `dt nt!_OBJECT_HEADER` for raw structure, `dx` for type table. User-mode: WinObj (Sysinternals).

**Deep Dive**:

```
0: kd> !object \                  // root directory — shows all top-level entries
0: kd> !object \Device            // all device objects
0: kd> !object 0xffff...          // details for a specific object by address
0: kd> dt nt!_OBJECT_HEADER <addr-0x30>   // raw header (body is at addr, header 0x30 before)
0: kd> dx -r1 ((nt!_OBJECT_TYPE*)nt!ObTypeIndexTable[5])  // type at index 5
```

User-mode: **WinObj** (Sysinternals) — GUI browser for the entire OB namespace.

---

## 9. The Ob* / Obp* Call Graph

**Quick**: The OM exposes documented `Ob*` APIs for drivers and private `Obp*` internals. Understanding which fans out into which is essential for reading kernel disassembly.

**Deep Dive**:

| Public Entry Point | Calls (Private) | Purpose |
|-------------------|-----------------|---------|
| `ObCreateObject` | `ObpAllocateObject`, `ObpChargeQuota`, `ObpInitializeObjectAttributes` | Allocate header + body + optional sub-headers |
| `ObInsertObject` | `ObpCreateHandle`, `ObpIncrementHandleCount`, `ObpCallSecurityProcedure` | Publish the object to caller's handle table |
| `ObOpenObjectByName` | `ObpLookupObjectName`, `ObpParseSymbolicLink`, `ObpCallParseProcedure`, `ObpCreateHandle` | Resolve a name to a handle |
| `ObOpenObjectByPointer` | `ObpCreateHandle`, `ObpIncrementHandleCount` | Cheap handle from a known pointer (no name walk) |
| `ObReferenceObjectByHandle` | `ObpReferenceProcessHandleTableEntry`, `ObpValidateAccessMask` | Promote a HANDLE to a referenced kernel pointer |
| `ObReferenceObjectByName` | `ObpLookupObjectName`, `ObpCallParseProcedure` | Reference by name without going through a handle |
| `ObDereferenceObject` | `ObpRemoveObjectRoutine`, `ObpDeferObjectDeletion` | Drop a reference; if last, run delete chain |
| `ObCloseHandle` | `ObpCloseHandleTableEntry`, `ObpDecrementHandleCount`, `ObpCallCloseProcedure` | Reverse of `ObInsertObject` |
| `ObSetHandleAttributes` | `ObpCloseHandleProtectFromClose` (helper) | Toggle inherit/protect/audit bits |

---

## 10. ObpAllocateObject

**Quick**: Workhorse for memory layout — computes total allocation size as `sum(optional headers) + sizeof(_OBJECT_HEADER) + BodySize`, calls `ExAllocatePoolWithTag` with the type's pool tag.

**Deep Dive**:

`ObpAllocateObject` computes the total allocation size as:

```
total = sum(optional headers selected by ObjectCreateInfo.Attributes)
      + sizeof(_OBJECT_HEADER)
      + BodySize
```

It then:
1. Calls `ExAllocatePoolWithTag` with the type's pool tag (e.g., `'corP'` for Process, `'eliF'` for File — read backwards: `Proc`, `File`)
2. Zeroes the buffer
3. Computes the header pointer by adding the optional-header total
4. Stamps `TypeIndex` (already XOR-encoded with `ObHeaderCookie`), `Flags`, `InfoMask`
5. Initializes `PointerCount` to 1 (the creator's implicit reference)
6. Returns the body pointer — what every later API treats as "the object"

---

## 11. ObpLookupObjectName

**Quick**: Recursive in spirit but iterative in code. Tokenizes the path on `\`, hashes each component into one of 37 buckets in `_OBJECT_DIRECTORY.HashBuckets`, and follows directories/symlinks/parse procedures.

**Deep Dive**:

Given a `UNICODE_STRING` starting with `\`, `ObpLookupObjectName`:

1. Snapshots the root directory pointer (`ObpRootDirectoryObject`)
2. Calls `RtlpFindUnicodeSubstring` (effectively `wcschr` on `'\\'`) to slice the leading component
3. Hashes the component name into one of **37 buckets** in `_OBJECT_DIRECTORY.HashBuckets` and walks the per-bucket chain looking for a matching `_OBJECT_HEADER_NAME_INFO.Name`
4. If the matched object is a **directory** → recurses with the suffix
5. If a **symbolic link** → calls `ObpParseSymbolicLink` which rewrites the residual path and restarts from the link's target root
6. If anything else with a `TypeInfo.ParseProcedure` → hands the residual to that procedure. For `_DEVICE_OBJECT` that is `IopParseDevice`; for `_CM_KEY_BODY` it's `CmpParseKey`
7. If no parse routine and there's residual path → `STATUS_OBJECT_PATH_NOT_FOUND`

The whole routine takes the directory's `_EX_PUSH_LOCK` in **shared mode**; only insertions and removals take it **exclusive**. This is why opening a million handles to the same named event scales nearly linearly with cores.

---

## 12. Worked Example: Opening `\Device\HarddiskVolume1\foo.txt`

**Quick**: `NtCreateFile` → path rewrite → OB namespace walk → symlink resolution → `IopParseDevice` → filesystem IRP → handle creation. 8-step walkthrough.

**Deep Dive**:

`NtCreateFile` user-mode side runs `RtlDosPathNameToNtPathName_U_WithStatus`, which prepends `\??\` if the path looks DOS-shaped. So `C:\foo.txt` becomes `\??\C:\foo.txt`. Then:

1. `NtCreateFile` → `IopCreateFile` → `ObOpenObjectByName` with the full path
2. `ObOpenObjectByName` enters `ObpLookupObjectName` with caller's path
3. Step "find `??`" — `\??` is itself a symbolic link in the root pointing to either `\GLOBAL??` (session 0) or the per-session DosDevices directory at `\Sessions\<N>\DosDevices\<LUID>`. `ObpParseSymbolicLink` rewrites and restarts
4. After the rewrite the path is `\GLOBAL??\C:\foo.txt` (or per-session equivalent)
5. Walk into `\GLOBAL??` directory; component `C:` is found — it's a `SymbolicLink` object targeting `\Device\HarddiskVolume1`. Restart with `\Device\HarddiskVolume1\foo.txt`
6. Walk into `\Device`; find `HarddiskVolume1` — it's a `_DEVICE_OBJECT`
7. `_DEVICE_OBJECT` has a `ParseProcedure` of `IopParseDevice`. The Object Manager hands `\foo.txt` to it
8. `IopParseDevice` builds an IRP of `IRP_MJ_CREATE`, dispatches to the filesystem driver (`ntfs.sys` for NTFS), which mounts the volume if needed, walks NTFS MFT, allocates a `_FILE_OBJECT`, and returns a referenced pointer

Control returns to `ObOpenObjectByName`, which calls `ObpCreateHandle` to publish the `_FILE_OBJECT` in the caller's handle table with the requested `DesiredAccess`.

The `_FILE_OBJECT` allocation, filename storage, mount checks, and security descriptors are filesystem concerns. The Object Manager is done after step 7 — it sees a black-box parse and hands back whatever pointer the parse procedure returned.

---

## 13. Per-Session BaseNamedObjects

**Quick**: Pre-XP, all named objects lived in global `\BaseNamedObjects` (BNO). Terminal Services exposed name collisions. XP introduced per-session BNO with `\Sessions\N\BaseNamedObjects`. AppContainer gets further isolation.

**Deep Dive**:

Pre-Windows XP, all named kernel objects (events, mutexes, semaphores) lived in a single global directory `\BaseNamedObjects` (BNO). Terminal Services exposed a flaw: two users running the same app would collide on `CreateMutex("AppSingletonMutex")`.

Windows XP introduced session-aware BNO: each new session N gets a `\Sessions\N\BaseNamedObjects` directory and its own DACL. The kernel routes name lookups to the per-session directory whenever the caller's session ID is non-zero, via symlink aliases:

```
\Sessions\N\BaseNamedObjects\Global   →  symlink to \BaseNamedObjects
\Sessions\N\BaseNamedObjects\Local    →  symlink to \Sessions\N\BaseNamedObjects (loop)
\Sessions\N\BaseNamedObjects\Session  →  symlink to \Sessions\N\BaseNamedObjects
```

The `Local` self-loop is the trick that makes `Local\foo` resolve correctly without any special-case code in `kernelbase.dll` — the Win32 layer prepends `Local\` (or whatever prefix), and the OB symlink machinery handles the rest. The `Session` alias is a Windows 10+ addition for clarity in third-party code.

`\Sessions\N\AppContainerNamedObjects\<PackageSID>` is a further subdirectory created when a UWP/AppContainer process boots. The DACL on the container directory only allows the package SID itself; even other processes in the same session cannot see each other's objects. This is BNO isolation taken to the per-app extreme.

---

## 14. Directory Parse Procedure Walkthrough

**Quick**: `ObpParseObjectDirectory` is the meat of name resolution — carves next component, hashes into bucket, probes chain, recurses or calls parse procedure.

**Deep Dive**:

```c
// Pseudocode of the real logic
NTSTATUS ObpParseObjectDirectory(
    PVOID ParseObject,                    // the directory
    PVOID ObjectType,                     // expected type or NULL
    PACCESS_STATE AccessState,
    KPROCESSOR_MODE AccessMode,
    ULONG Attributes,
    PUNICODE_STRING CompleteName,
    PUNICODE_STRING RemainingName,        // unparsed residual
    PVOID Context,                        // OPTIONAL
    PSECURITY_QUALITY_OF_SERVICE Sqos,
    PVOID *Object)                        // OUT
{
    UNICODE_STRING component;
    PVOID found = NULL;

    // 1. Carve off the next component (up to next backslash).
    ObpSplitComponent(RemainingName, &component);

    // 2. Hash and probe the bucket.
    ULONG bucket = ObpHashName(&component) % OBJECT_DIRECTORY_BUCKETS;  // 37 buckets
    ExAcquireDirectoryLockShared(directory);                             // shared lock
    POBJECT_DIRECTORY_ENTRY entry = directory->HashBuckets[bucket];
    while (entry) {
        POBJECT_HEADER hdr = OBJECT_TO_OBJECT_HEADER(entry->Object);
        POBJECT_HEADER_NAME_INFO ni = OBP_GET_NAME_INFO(hdr);
        if (RtlEqualUnicodeString(&ni->Name, &component,
                !!(Attributes & OBJ_CASE_INSENSITIVE))) {               // case handling
            found = entry->Object;
            ObpIncrementHandleCount(hdr);   // pin while we walk
            break;
        }
        entry = entry->ChainLink;                                       // next in chain
    }
    ExReleaseDirectoryLockShared(directory);
    if (!found) return STATUS_OBJECT_PATH_NOT_FOUND;

    // 3. If residual remains, recurse into the next directory or call parse procedure.
    if (RemainingName->Length > 0) {
        POBJECT_TYPE type = ObGetObjectType(found);
        if (type->TypeInfo.ParseProcedure)
            return type->TypeInfo.ParseProcedure(found, ..., RemainingName, ..., Object);
        return STATUS_OBJECT_PATH_NOT_FOUND;
    }

    // 4. Final component matched.
    *Object = found;
    return STATUS_SUCCESS;
}
```

The hash function `ObpHashName` is a simple Pearson-style XOR-shift over the lowercased characters; on case-insensitive lookups (`OBJ_CASE_INSENSITIVE`), each character is `RtlUpcaseUnicodeChar`'d during hash and compare. Directory entries are stored once with case preserved; the hash is what makes lookups case-insensitive without storing duplicate names.

---

## 15. ObPostShadow and EDR Callbacks

**Quick**: `ObPostShadow` fires after every successful directory parse. EDR vendors register callbacks via `ObRegisterCallbacks` (since Vista). Kernel uses `ObPostShadow` for auditing telemetry visible in ETW `Microsoft-Windows-Kernel-Object` events 1–3.

**Deep Dive**:

`ObPostShadow` is a less-known internal hook that fires after every successful directory parse. It updates auditing telemetry — visible in ETW logs as `Microsoft-Windows-Kernel-Object` events 1–3.

EDR vendors register their own callbacks via `ObRegisterCallbacks` (documented since Vista) to observe Process/Thread/Desktop handle creation. The same hook surface is used by both legitimate AV and rootkits — making it a dual-use mechanism.

---

## 16. Type-Aware Lookup

**Quick**: `ObReferenceObjectByHandle` with a type pointer validates that the handle resolves to the expected type. Passing `NULL` disables the check — a steady source of pool-corruption CVEs.

**Deep Dive**:

Some opens are typed: `ObReferenceObjectByHandle(h, ..., *PsProcessType, ..., &body, ...)` instructs the OM to validate that the handle resolves to an object of type "Process". If the type pointer doesn't match, the call fails with `STATUS_OBJECT_TYPE_MISMATCH`. This is the second-tier safety net after handle-table validation — it catches code paths that accidentally hand a thread handle to a process API.

A subtle wrinkle: passing `NULL` for the expected type disables the check. `ObReferenceObjectByHandle(h, ..., NULL, ..., &body, ...)` returns whatever object the handle points at, leaving type-checking up to the caller. Kernel API contracts often document this as "caller must verify type" — driver bugs that ignore this advice are a steady source of pool-corruption CVEs.

---

## 17. OBJ_* Attribute Flags

**Quick**: Flags passed in `OBJECT_ATTRIBUTES.Attributes` to most `Ob*` and `Nt*` calls. `OBJ_KERNEL_HANDLE` is critical for drivers.

**Deep Dive**:

| Flag | Hex | Meaning |
|------|-----|---------|
| `OBJ_INHERIT` | `0x00000002` | Handle inheritable by child processes |
| `OBJ_PERMANENT` | `0x00000010` | Object survives all references being dropped |
| `OBJ_EXCLUSIVE` | `0x00000020` | Only one handle may exist |
| `OBJ_CASE_INSENSITIVE` | `0x00000040` | Name lookup is case-insensitive |
| `OBJ_OPENIF` | `0x00000080` | Open if exists, create otherwise |
| `OBJ_OPENLINK` | `0x00000100` | Open the symbolic link itself, not its target |
| `OBJ_KERNEL_HANDLE` | `0x00000200` | Place handle in kernel handle table (PID 4) |
| `OBJ_FORCE_ACCESS_CHECK` | `0x00000400` | Bypass KernelMode access-check skip |
| `OBJ_IGNORE_IMPERSONATED_DEVICEMAP` | `0x00000800` | Use real DOS device map, not impersonated |
| `OBJ_DONT_REPARSE` | `0x00001000` | Fail if a symbolic link is encountered |
| `OBJ_VALID_ATTRIBUTES` | `0x00001FF2` | Mask of all valid bits |

`OBJ_KERNEL_HANDLE` is critical for drivers — without it, kernel-created handles end up in whatever process's handle table was current at allocation time, and that table dies with the process, taking your driver's handle with it.

---

## 18. Object Types: The Full List

**Quick**: Every type registered via `ObCreateObjectType` lands in `\ObjectTypes\<Name>` and `nt!ObTypeIndexTable[i]`. Windows 11 23H2 has 70+ types.

**Deep Dive**:

| TypeIndex (typical) | Name | Body |
|--------------------|------|------|
| 2 | Type | `_OBJECT_TYPE` (metaclass) |
| 3 | Directory | `_OBJECT_DIRECTORY` |
| 4 | SymbolicLink | `_OBJECT_SYMBOLIC_LINK` |
| 5 | Token | `_TOKEN` |
| 6 | Job | `_EJOB` |
| 7 | Process | `_EPROCESS` |
| 8 | Thread | `_ETHREAD` |
| 9 | Partition | `_EPARTITION` |
| 10 | UserApcReserve | `_KAPC_RESERVE_OBJECT` |
| 11 | IoCompletionReserve | `_IO_COMPLETION_RESERVE_OBJECT` |
| 12–15 | TpWorkerFactory, Adapter, Controller, Device | various |
| 16 | Driver | `_DRIVER_OBJECT` |
| 17 | IoCompletion | `_KQUEUE` |
| 18 | WaitCompletionPacket | (internal) |
| 19 | File | `_FILE_OBJECT` |
| 20–23 | TmTm, TmTx, TmRm, TmEn | transaction manager objects |
| 24 | Section | `_SECTION` |
| 25 | Session | `_MM_SESSION_SPACE` |
| 26 | Key | `_CM_KEY_BODY` |
| 27 | RegistryTransaction | `_CM_TRANS` |
| 28 | ALPC Port | `_ALPC_PORT` |
| 29 | PowerRequest | (internal) |
| 30 | WmiGuid | `_WMIP_GUID` |
| 31 | EtwRegistration | `_ETW_REG_ENTRY` |
| 32 | EtwSessionDemuxEntry | (internal) |
| 33 | EtwConsumer | (internal) |
| 34 | DmaAdapter | (internal) |
| 35 | DmaDomain | (internal) |
| 36 | PcwObject | `_PCW_REGISTRATION` |
| 37 | FilterConnectionPort | minifilter |
| 38 | FilterCommunicationPort | minifilter |
| 39 | NdisCmState | (network) |
| 40 | Mutant | `_KMUTANT` |
| 41 | Callback | `_CALLBACK_OBJECT` |
| 42 | Semaphore | `_KSEMAPHORE` |
| 43 | Event | `_KEVENT` |
| 44 | KeyedEvent | `_KEYED_EVENT_OBJECT` |
| 45 | Timer | `_KTIMER` |
| 46 | IRTimer | `_KTIMER` (idle resilient) |
| 47 | Profile | `_EPROFILE` |
| 48 | KQueue | `_KQUEUE` |
| 49+ | win32k: WindowStation, Desktop, etc. | varies |

The exact numbering shifts; the cookie XOR makes any constant-table approach fragile. Production code should always resolve names through `NtQueryObject(ObjectTypesInformation, ...)`.

---

## 19. Practical Importance

**Quick**: Squatting, symlink attacks, forensics via `!handle`, pool tag scanning, type confusion (pre-Win10 1607), and EDR telemetry via `ObRegisterCallbacks`.

**Deep Dive**:

- **Squatting**: Malicious process creates a named mutex/event/section in `\BaseNamedObjects` before the legitimate app — DoS or data injection
- **Symlink attacks**: Symlink in `\??` pointing to sensitive object → privilege escalation if a privileged process opens by name
- **Forensics**: `!handle <pid>` lists all objects a process holds — reveals state
- **Pool tag scanning**: `_OBJECT_HEADER` carries a 4-char tag per type (`Proc`, `File`, `Even`), enabling `!poolfind` to recover unlinked objects post-rootkit
- **Type confusion**: Prior to TypeIndex cookie (pre-Win10 1607), overwriting the byte tricked the kernel into invoking another type's procedures
- **EDR telemetry**: `ObRegisterCallbacks` lets drivers observe Process/Thread handle creation; the same hook surface is used by both legitimate AV and rootkits

---

## 20. Code — `list_bno.cpp`

**Quick**: User-mode program that opens any OB directory (default `\BaseNamedObjects`) via `NtOpenDirectoryObject` + `NtQueryDirectoryObject` and prints every entry with its type — exactly what `winobj.exe` does internally.

**Deep Dive**:

```cpp
// cl /std:c++17 list_bno.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef struct _OBJECT_DIRECTORY_INFORMATION {
    UNICODE_STRING Name;        // object name in directory
    UNICODE_STRING TypeName;    // type name ("Mutant", "Event", etc.)
} OBJECT_DIRECTORY_INFORMATION, *POBJECT_DIRECTORY_INFORMATION;

// Native API declarations — not in standard headers
extern "C" NTSTATUS NTAPI NtOpenDirectoryObject(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES);
extern "C" NTSTATUS NTAPI NtQueryDirectoryObject(
    HANDLE, PVOID, ULONG, BOOLEAN, BOOLEAN, PULONG, PULONG);

#define DIRECTORY_QUERY 0x0001   // minimum access for listing

int wmain(int argc, wchar_t** argv) {
    // Default to \BaseNamedObjects if no arg given
    const wchar_t* path = argc > 1 ? argv[1] : L"\\BaseNamedObjects";
    UNICODE_STRING us{ (USHORT)(wcslen(path) * 2),
                       (USHORT)(wcslen(path) * 2), (PWSTR)path };
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &us, OBJ_CASE_INSENSITIVE, nullptr, nullptr);

    HANDLE hDir;
    NTSTATUS s = NtOpenDirectoryObject(&hDir, DIRECTORY_QUERY, &oa);  // open the directory
    if (s < 0) { wprintf(L"open=%08x\n", s); return 1; }

    BYTE buf[4096];
    ULONG ctx = 0, ret = 0;
    // ReturnSingleEntry = TRUE — one entry per call
    while (NtQueryDirectoryObject(hDir, buf, sizeof(buf),
                                   TRUE,    // single entry per iteration
                                   FALSE,   // don't restart scan
                                   &ctx, &ret) >= 0) {
        auto* e = (POBJECT_DIRECTORY_INFORMATION)buf;
        if (!e->Name.Buffer) break;         // sentinel — no more entries
        wprintf(L"%-16.*s  %.*s\n",
                e->TypeName.Length / 2, e->TypeName.Buffer,   // type name
                e->Name.Length / 2, e->Name.Buffer);          // object name
    }
    CloseHandle(hDir);
}
```

Run elevated against `\Sessions\1\BaseNamedObjects`: most entries are `Event` and `Mutant` (every Win32 app's named singleton lock); `Section` entries with names like `windows_shell_global_counters` are shared-memory IPC channels used by shell extensions. `SymbolicLink` entries named `Local` and `Global` are the per-session aliases discussed in section 13.

The single-iteration `BOOLEAN ReturnSingleEntry = TRUE` matters: pass `FALSE` and the kernel will pack as many `OBJECT_DIRECTORY_INFORMATION` records as fit, terminated by a sentinel entry with `Name.Buffer == NULL`. Forgetting that terminator and iterating by `ret` byte count is a classic source of off-by-one crashes in third-party object browsers.

---

## 21. Hooking NtCreateMutant for Telemetry

**Quick**: Kernel driver fragment using `ObRegisterCallbacks` to intercept named-object creation. Pre/post callbacks fire around handle operations.

**Deep Dive**:

```c
// drv_obcallback.c — kernel-mode driver fragment
#include <ntddk.h>

static PVOID g_RegHandle = NULL;   // registration handle for cleanup

OB_PREOP_CALLBACK_STATUS PreCreateMutant(
    PVOID RegContext, POB_PRE_OPERATION_INFORMATION OpInfo)
{
    UNREFERENCED_PARAMETER(RegContext);

    if (OpInfo->Operation != OB_OPERATION_HANDLE_CREATE)   // only creations
        return OB_PREOP_SUCCESS;

    // Two-pass pattern: first call gets required size, second gets data
    POBJECT_NAME_INFORMATION name;
    NTSTATUS s = ObQueryNameString(OpInfo->Object, NULL, 0, NULL);
    ULONG sz = 512;
    name = (POBJECT_NAME_INFORMATION)ExAllocatePool2(
        POOL_FLAG_PAGED, sz, 'ObNM');                      // pool tag 'ObNM'
    if (!name) return OB_PREOP_SUCCESS;

    if (NT_SUCCESS(ObQueryNameString(OpInfo->Object, name, sz, &sz))) {
        DbgPrint("MUTANT create pid=%lu name=%wZ access=%08x\n",
                 (ULONG)(ULONG_PTR)PsGetCurrentProcessId(),
                 &name->Name,
                 OpInfo->Parameters->CreateHandleInformation.DesiredAccess);
    }
    ExFreePoolWithTag(name, 'ObNM');                       // free with matching tag
    return OB_PREOP_SUCCESS;
}

NTSTATUS DriverEntry(PDRIVER_OBJECT drv, PUNICODE_STRING reg)
{
    UNREFERENCED_PARAMETER(reg);
    drv->DriverUnload = [](PDRIVER_OBJECT) {
        if (g_RegHandle) ObUnRegisterCallbacks(g_RegHandle);  // cleanup on unload
    };

    OB_OPERATION_REGISTRATION ops[1] = {0};
    ops[0].ObjectType = ExMutantObjectType;             // exported by nt — Mutant type
    ops[0].Operations = OB_OPERATION_HANDLE_CREATE |
                        OB_OPERATION_HANDLE_DUPLICATE;  // create + dup
    ops[0].PreOperation = PreCreateMutant;              // pre-op callback

    OB_CALLBACK_REGISTRATION reg2 = {0};
    reg2.Version = OB_FLT_REGISTRATION_VERSION;
    reg2.OperationRegistrationCount = 1;
    reg2.Altitude.Buffer = L"385000";                   // filter stack position
    reg2.Altitude.Length = 12;
    reg2.OperationRegistration = ops;
    reg2.RegistrationContext = NULL;

    return ObRegisterCallbacks(&reg2, &g_RegHandle);    // register with OM
}
```

Three production-grade considerations:
1. **Altitude string** places your driver in the EDR filter stack — `385000` is in the unreserved range for hobby drivers; commercial AV uses Microsoft-assigned altitudes. Two callbacks with the same altitude race to load and the second fails with `STATUS_FLT_INSTANCE_ALTITUDE_COLLISION`.
2. **`ObQueryNameString` two-pass pattern** handles unnamed objects (returns `STATUS_OBJECT_PATH_INVALID`, you skip those).
3. Only **Process, Thread, and Desktop** types receive callbacks on stock Windows — Mutant requires KB-driver flag or a patched build; for end-user telemetry, ETW `Microsoft-Windows-Kernel-Object` is the supported channel.

---

## 22. Worked Example: Per-Session BNO Redirection

**Quick**: When an AppContainer process calls `CreateMutex` with `Global\` prefix, the path is redirected to its private `\Sessions\N\AppContainerNamedObjects\<PackageSID>` directory.

**Deep Dive**:

When an AppContainer process running in session 2 calls `CreateMutex(NULL, FALSE, L"\\Global\\Foo")`:

1. Win32 `CreateMutexW` calls `BaseGetNamedObjectDirectory()` to retrieve the base prefix. For an AppContainer the prefix is `\Sessions\2\AppContainerNamedObjects\<PackageSID>`
2. The `Global\` literal is stripped before submission to `NtCreateMutant`, producing the `OBJECT_ATTRIBUTES` name `\Sessions\2\AppContainerNamedObjects\<PackageSID>\Foo`
3. `ObpLookupObjectName` walks: root → Sessions → 2 → AppContainerNamedObjects → `<PackageSID>`. The AppContainer directory's DACL only grants `DIRECTORY_TRAVERSE` to the package SID, which is the caller's current token
4. The final `Foo` component doesn't exist → `ObInsertObject` adds it. The object's `OBJECT_HEADER_NAME_INFO.Directory` points to the AppContainer subdirectory
5. A non-AppContainer process trying `OpenMutex(MUTEX_ALL_ACCESS, FALSE, L"Global\\Foo")` walks to `\BaseNamedObjects\Foo` — a completely different path. Result: `STATUS_OBJECT_NAME_NOT_FOUND`

This is the cryptographic isolation between sandboxed apps and the rest of the system — implemented entirely through namespace redirection at the OB layer.

---

## 23. Version Differences

**Quick**: TypeIndex cookie introduced in Win 10 RS1 (1607). AppContainer namespace appeared in Win 8. Hash buckets grew from 11 to 37 in RS3+. Cached HashValue per entry in Win 11 22H2.

**Deep Dive**:

| Version | Change |
|---------|--------|
| **Windows 7 / Server 2008 R2** | `_OBJECT_HEADER.TypeIndex` is plain — no XOR. Pool-spray type confusion is trivial |
| **Windows 8** | Per-session `\Sessions\<N>\BaseNamedObjects` segmentation becomes strict; AppContainer namespace appears (`\Sessions\<N>\AppContainerNamedObjects\<SID>`) |
| **Windows 10 1607 (RS1)** | **TypeIndex cookie** introduced. Also introduces `ObGetObjectType` inline helper that callers should prefer over reading TypeIndex by hand |
| **Windows 10 1703 (RS2)** | BNO redirection (`BaseNamedObjects/Redirected_<luid>`) for SUA/AppContainer where the package SID is mapped to a redirected subtree at parse time |
| **Windows 10 RS3+** | Directory hash buckets grow from **11 to 37** to reduce chain length on busy directories like `\BaseNamedObjects` in service hosts |
| **Windows 11 22H2** | `_OBJECT_DIRECTORY_ENTRY.HashValue` cached on insert; before this the hash was recomputed on every lookup |
| **Windows 11 23H2** | Silent addition of "audit suppressed" bit in `_HANDLE_TABLE_ENTRY` unused bits |

---

## 24. Pitfalls

1. **Forgetting `OBJ_KERNEL_HANDLE` in drivers** — handle ends up in user's table, dies with the process, dangling pointer in the driver
2. **Closing a handle returned by `ObReferenceObjectByName`** — the API returns a referenced pointer, not a handle. Use `ObDereferenceObject`, not `ZwClose`
3. **Assuming the name persists after `NtCreateXxx`** — once the object is opened, the name string remains, but if you delete the object via `OBJ_PERMANENT` cleanup, the name slot in the directory becomes available for squatting
4. **Case-insensitive vs case-sensitive mismatch** — file system can be case-sensitive (Linux subsystem, registry), but OB namespace is case-insensitive by default. Mixing causes intermittent failures
5. **Iterating `NtQueryDirectoryObject` without a terminator** — the kernel returns a sentinel entry with `Name.Buffer == NULL`. Trusting the byte count alone leads to reading uninitialized memory
6. **Holding references across `KeWaitForSingleObject`** — fine, but reference count can grow unboundedly if the wait is broken by APC; always pair with `ObDereferenceObject`

---

## 25. Directory Storage: Hash Bucket Internals

**Quick**: `_OBJECT_DIRECTORY` has 37 hash buckets (Win 10 RS3+), `_EX_PUSH_LOCK` for concurrency, `ShadowDirectory` for BNO redirection, and `DeviceMap` for DOS device resolution.

**Deep Dive**:

`_OBJECT_DIRECTORY` (on Windows 11) is approximately:

```
+0x000 HashBuckets        : _OBJECT_DIRECTORY_ENTRY*[37]   // 37 hash chains
+0x128 Lock               : _EX_PUSH_LOCK                  // shared for lookup, exclusive for insert
+0x130 DeviceMap           : _DEVICE_MAP*                   // DOS device map pointer
+0x138 ShadowDirectory     : _OBJECT_DIRECTORY*             // BNO redirection backbone
+0x140 SessionId           : ULONG                          // owning session
+0x148 NamespaceEntry      : PVOID                          // namespace link
+0x150 SessionObject       : _MM_SESSION_SPACE*             // session space
+0x158 Flags               : ULONG                          // directory flags
```

Each `_OBJECT_DIRECTORY_ENTRY` is `{ChainLink, Object, HashValue}` — 24 bytes on x64. The hash collision chain is singly-linked. Insertion takes the directory lock exclusive; lookup takes it shared.

On Windows 11 22H2 Microsoft cached `HashValue` per entry so lookup compares an integer before reaching for the string compare — a measurable improvement on `\BaseNamedObjects` in busy service-host processes that have hundreds of entries.

The `ShadowDirectory` field is the BNO redirection backbone. When an AppContainer process probes a name that doesn't exist in its private directory, the parse follows `ShadowDirectory` upward to the parent (typically `\Sessions\N\BaseNamedObjects`) and retries. This is how `\\.\PIPE\foo` can be opened from inside a sandbox without explicit configuration — the named-pipe namespace is shadowed in.

---

## 26. Bonus — WinDbg Object Manager Commands

| Command | Purpose |
|---------|---------|
| `!object \` | Root directory — all top-level entries |
| `!object \Device` | All device objects |
| `!object \BaseNamedObjects` | Named mutexes, events, sections |
| `!object <addr>` | Details for a specific object by address |
| `!object \ObjectTypes` | All registered object types |
| `dt nt!_OBJECT_HEADER <addr-0x30>` | Raw object header |
| `dt nt!_OBJECT_TYPE <addr>` | Type metadata |
| `dx -r1 ((nt!_OBJECT_TYPE*)nt!ObTypeIndexTable[N])` | Type at index N |
| `!handle <pid>` | All handles for a process |
| `!handle <handle> <flags> <pid>` | Specific handle details |
| `!obtrace <addr>` | Object reference trace (if enabled) |
| `!obja <addr>` | OBJECT_ATTRIBUTES at address |
| `dx @$cursession.Processes[N].Io.Handles` | dx handle enumeration |

---

## 27. Bonus — Quick Revision Table

| # | Topic | One-liner |
|---|-------|-----------|
| 1 | Why Object Manager | Universal substrate for refcounting, DACL, handles, naming, namespace |
| 2 | Types & instances | `_OBJECT_TYPE` = class metadata; instance = header + body |
| 3 | Common types | Process=`_EPROCESS`, File=`_FILE_OBJECT`, Event=`_KEVENT`, etc. |
| 4 | Namespace | Root `\`, dirs `\??`, `\Device`, `\Driver`, `\BaseNamedObjects`, `\KernelObjects` |
| 5 | Lookups | `ObReferenceObjectByName` walks path, `ObpLookupObjectName` tokenizes on `\` |
| 6 | Object lifetime | PointerCount + HandleCount → both 0 → DeleteProcedure → free |
| 7 | Creating (kernel) | `ObCreateObject` (alloc) → `ObInsertObject` (publish to handle table) |
| 8 | Inspecting | `!object`, `dt nt!_OBJECT_HEADER`, WinObj (Sysinternals) |
| 9 | Ob*/Obp* call graph | Public surface → private internals (9 major pairs) |
| 10 | ObpAllocateObject | Computes total size, `ExAllocatePoolWithTag`, stamps TypeIndex XOR cookie |
| 11 | ObpLookupObjectName | Tokenize → hash into 37 buckets → chain walk → recurse/parse |
| 12 | Worked: foo.txt | DOS path → `\??` symlink → `\GLOBAL??` → drive symlink → `IopParseDevice` → FS IRP |
| 13 | Per-session BNO | `\Sessions\N\BaseNamedObjects` + AppContainer subdirectory isolation |
| 14 | Directory parse | `ObpParseObjectDirectory` pseudocode — hash + bucket + shared lock |
| 15 | ObPostShadow | Internal hook after directory parse; EDR via `ObRegisterCallbacks` |
| 16 | Type-aware lookup | Type pointer in `ObReferenceObjectByHandle`; NULL = no check (dangerous) |
| 17 | OBJ_* flags | 11 flags; `OBJ_KERNEL_HANDLE` critical for drivers |
| 18 | Full type list | 49+ types; cookie XOR makes constant-table fragile |
| 19 | Practical importance | Squatting, symlink attacks, forensics, type confusion, EDR hooks |
| 20 | list_bno.cpp | `NtOpenDirectoryObject` + `NtQueryDirectoryObject` — user-mode WinObj |
| 21 | ObRegisterCallbacks | Driver telemetry: pre/post callbacks on handle create/dup |
| 22 | AppContainer BNO | Cryptographic isolation via namespace redirection at OB layer |
| 23 | Version differences | TypeIndex cookie RS1, AppContainer Win 8, 37 buckets RS3, cached hash 22H2 |
| 24 | Pitfalls | 6 — OBJ_KERNEL_HANDLE, Deref vs ZwClose, sentinel, case mismatch |
| 25 | Hash bucket internals | `_OBJECT_DIRECTORY` 37 buckets, `ShadowDirectory` for BNO redirection |

---

## Diagrams

![Object Manager Namespace](assets/Lesson-01-object-manager-namespace.svg)

![Object Manager Architecture](assets/Lesson-01-ob-architecture.svg)

![Security & Forensics](assets/Lesson-01-security-forensics.svg)
