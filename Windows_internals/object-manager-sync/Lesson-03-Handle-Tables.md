# Lesson 03 — Handle Tables

> **Goal**: Understand `_HANDLE_TABLE`, the three-level structure, `_HANDLE_TABLE_ENTRY`, pseudo-handles, and handle inheritance.

![Handle Table Overview](assets/Lesson-03-handle-table.svg)
![Table Structure and Entry Encoding](assets/Lesson-03-table-structure-entry.svg)
![Handle Operations and Security](assets/Lesson-03-handle-operations-security.svg)

---

## 1 — Per-Process Handle Table

**Quick**: Every process has its own handle table accessible via `EPROCESS.ObjectTable → _HANDLE_TABLE`. Handles are per-process — handle 0x244 in process A is completely unrelated to 0x244 in process B.

**Deep Dive**:

The handle table is the process's private directory of kernel object references. When user-mode code calls `CreateFile`, `CreateEvent`, `OpenProcess`, etc., the kernel allocates a slot in the caller's handle table, stores a packed pointer to the object header plus access mask, and returns the numeric slot index as the HANDLE value. All subsequent operations on that object go through this table — the kernel never exposes raw kernel pointers to user-mode.

```
EPROCESS.ObjectTable → _HANDLE_TABLE (per-process)
```

The kernel handle table (PID 4 / System process) is separate and used for handles created with `OBJ_KERNEL_HANDLE` — these survive regardless of which user-mode process is current.

---

## 2 — _HANDLE_TABLE

**Quick**: The main structure describing a process's handle table. Contains `TableCode` (pointer + level encoding in low 2 bits), quota tracking, handle count, free-list head, debug info, and a global list link.

**Deep Dive**:

| Offset | Field | Type | Description |
|--------|-------|------|-------------|
| +0x00 | TableCode | ULONG_PTR | Low 2 bits = level (0/1/2); remaining = pointer to table page |
| +0x08 | QuotaProcess | `_EPROCESS *` | Process charged for this table's pool |
| +0x10 | UniqueProcessId | HANDLE | Owning PID |
| +0x18 | HandleLock | EX_PUSH_LOCK | Table-wide lock (rare; per-entry locking preferred) |
| +0x20 | HandleTableList | LIST_ENTRY | Links to `PsActiveHandleTables` (global list of all tables) |
| +0x30 | HandleContentionEvent | EX_PUSH_LOCK | Contention wait |
| +0x38 | DebugInfo | `_HANDLE_TRACE_DEBUG_INFO *` | Application Verifier trace data |
| +0x40 | ExtraInfoPages | LONG | Additional page count |
| +0x44 | Flags | ULONG | Table flags |
| +0x48 | FirstFreeHandle | ULONG | Head of free-list (numeric handle value) |
| +0x50 | LastFreeHandleEntry | `_HANDLE_TABLE_ENTRY *` | Tail of free-list |
| +0x58 | HandleCount | ULONG | Current open handle count |
| +0x5C | NextHandleNeedingPool | ULONG | Next handle value that requires new page allocation |

---

## 3 — Three Levels (Up to 16M Handles)

**Quick**: The handle table grows dynamically through three levels of indirection. Level 0 = direct page of 256 entries. Level 1 = 1024 pointers to L0 pages (262K handles). Level 2 = 1024 pointers to L1 pages (16M handles). The level is encoded in `TableCode` low 2 bits.

**Deep Dive**:

| TableCode & 3 | Level | Indirection | Max Handles |
|---------------|-------|-------------|-------------|
| 0 | 0 | Direct → page of 256 entries | 256 |
| 1 | 1 | → 1024 ptrs → each → 256 entries | 262,144 |
| 2 | 2 | → 1024 ptrs → 1024 ptrs → 256 entries | 16,777,216 |

The HANDLE value's bits decode the position:
- Bits 0–1: tags (handle has 4-byte alignment)
- Bits 2+: index (varies by level)

The kernel transitions levels dynamically. `ExpAllocateHandleTableEntry` calls `ExpAllocateLowLevelTable` when needed; the level-0 → level-1 transition allocates the new mid-page, copies existing entries, and atomically updates `TableCode`. Existing handles keep working because their numeric values still decode correctly under the new scheme.

Level transitions are **one-way** — even after closing 99% of handles, `TableCode` stays at the current level until process exit, when `ExSweepHandleTable` tears down the entire table.

---

## 4 — _HANDLE_TABLE_ENTRY (Win 11 23H2 x64)

**Quick**: Each entry is 16 bytes. Contains a packed object pointer (shifted right by 4, stored in 44 bits), 3 attribute bits (inherit/protect/audit), a 16-bit lock-free reference count, and a 25-bit GrantedAccess mask. The pointer compression halves table footprint on busy servers.

**Deep Dive**:

```c
// _HANDLE_TABLE_ENTRY — 16 bytes on x64
typedef struct {
    union {
        struct {
            ULONG_PTR ObjectPointerBits : 44;  // _OBJECT_HEADER ptr >> 4
            ULONG     Attributes        :  3;  // OBJ_INHERIT, Protect, Audit
            ULONG     Unused            : 17;  // Win 11 23H2: 1-bit audit suppressed flag here
        };
        ULONG     Value;     // top bits = ProtectFromClose, etc.
    };
    ULONG GrantedAccess;     // bitmap of PROCESS_/THREAD_/FILE_* access rights
} _HANDLE_TABLE_ENTRY;
```

**Object pointer compression**: The pointer is shifted right by 4 (`ptr >> 4`) because all kernel objects are 16-byte aligned (`_OBJECT_HEADER` ensures this). This stores 44 useful bits of `_OBJECT_HEADER` address. Reconstruction: `((LONG_PTR)entry.Value >> 16) << 4` (sign-extended to preserve canonical x64 kernel addresses where bit 47 is sign-extended).

**Why compress?**: A flat 64-bit pointer would consume 8 bytes + 4 for access + alignment padding, doubling the table footprint on a busy server. The 44-bit compressed pointer saves significant memory at scale.

**Attributes flags**:

| Flag | Bit | Effect |
|------|-----|--------|
| OBJ_INHERIT | 0x2 | Handle inherited by child processes |
| OBJ_PROTECT_CLOSE (HANDLE_FLAG_PROTECT_FROM_CLOSE) | 0x1 | CloseHandle raises exception |
| OBJ_AUDIT_OBJECT_CLOSE | 0x4 | Audit event on close |

**Free entries**: On closed slots, the same 64-bit word is repurposed as a singly-linked free-list index — `FirstFreeHandle` chains them. A hex dump of a freshly-CloseHandled slot shows a small integer where the pointer used to be.

---

## 5 — Pseudo-Handles

**Quick**: Special HANDLE values (-1 through -5) that don't occupy a table slot. The kernel intercepts them in syscall dispatch before touching the handle table. Never call `CloseHandle` on them.

**Deep Dive**:

| Value | Constant | Meaning |
|-------|----------|---------|
| -1 (0xFFFFFFFFFFFFFFFF) | `GetCurrentProcess()` | Current process |
| -2 | `GetCurrentThread()` | Current thread |
| -3 | `GetCurrentSession()` | Current session (Win 8+) |
| -4 | `GetCurrentToken()` | Current primary token |
| -5 | `GetCurrentImpersonationToken()` | Current impersonation token |

Pseudo-handles don't occupy table slots. Most syscalls handle them in dispatch — they translate to current process/thread/etc. internally. The handle has all access rights implicit because the kernel skips access checks for the current process/thread.

`GetCurrentProcess()` returns -1 instead of a real handle for **performance** — a real handle would require table allocation, refcount management, and close-on-exit cleanup. The pseudo-handle is free.

`GetCurrentToken()` (-4) and `GetCurrentImpersonationToken()` (-5) bypass `OpenProcessToken` entirely — useful for token queries without the audit cost.

---

## 6 — Handle Inheritance

**Quick**: When `CreateProcess(.., bInheritHandles=TRUE, ..)`, the kernel walks the parent's handle table and copies every entry with `OBJ_INHERIT` set to the child's table. The child gets the same numeric handle value. Use `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` for explicit, scoped inheritance.

**Deep Dive**:

Inheritance process:
1. Kernel walks parent's handle table
2. For each entry with OBJ_INHERIT set, copies it to child's table
3. Child uses same numeric handle value
4. Both parent and child hold independent references (separate HandleCount increments)

Making a handle inheritable:

```c
// Method 1: at creation time
SECURITY_ATTRIBUTES sa = { sizeof(sa), NULL, TRUE };  // bInheritHandle = TRUE
HANDLE h = CreateEvent(&sa, ...);

// Method 2: after creation
SetHandleInformation(h, HANDLE_FLAG_INHERIT, HANDLE_FLAG_INHERIT);
```

`bInheritHandles=TRUE` inherits **all** marked-inheritable handles. Better pattern: use `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` for explicit, scoped inheritance (see Worked Example section).

---

## 7 — DuplicateHandle

**Quick**: Copies a handle from one process to another (or within the same process) with optionally different access rights. Core mechanism for cross-process handle passing without inheritance.

**Deep Dive**:

```c
HANDLE h2;
DuplicateHandle(
    srcProc,      // source process
    srcHandle,    // handle in source
    dstProc,      // target process
    &h2,          // receives new handle in target
    DUPLICATE_SAME_ACCESS,  // or specific DesiredAccess
    FALSE,        // bInheritHandle
    0             // options: DUPLICATE_CLOSE_SOURCE | DUPLICATE_SAME_ACCESS
);
```

**Use cases**:
- Pass handles between processes (without inheritance)
- Convert handle to lesser/different access (downgrade)
- Make non-inheritable handle inheritable
- **Handle stealing**: `DUPLICATE_CLOSE_SOURCE` (0x1) closes the source handle after duplicating — used in token stealing attacks

With `DUPLICATE_SAME_ACCESS`, the target gets the same access mask. Without it, `dwDesiredAccess` is used — which can be less or different but cannot **exceed** what the source handle had.

---

## 8 — Handle Close

**Quick**: `CloseHandle(h)` → `NtClose(h)` → `ObCloseHandle` → lookup entry, decrement HandleCount, call type's CloseProcedure, decrement PointerCount. If both reach zero → DeleteProcedure → free.

**Deep Dive**:

```c
CloseHandle(h);   // Win32 → NtClose(h) syscall
```

Internal chain:
1. `ObCloseHandle` — looks up handle in caller's table
2. `ExpFreeHandleTableEntry` — links entry into `FirstFreeHandle` free-list
3. `ObpDecrementHandleCount` — drops HandleCount on the object
4. If type has `CloseProcedure`: invoke it (file lock cleanup, etc.)
5. `ObDereferenceObject` — drops the reference the handle held
6. If `PointerCount == 0`: `ObpDeleteObject` → `Type.DeleteProcedure` → `ExFreePool`

---

## 9 — NtQuerySystemInformation (System Handle Enumeration)

**Quick**: `SystemExtendedHandleInformation` (class 0x40) returns ALL handles in the system. This is how Process Hacker / Process Explorer enumerate handles system-wide. Always use the Ex version on 64-bit — the legacy class truncates kernel pointers.

**Deep Dive**:

```c
// System-wide handle enumeration — the Process Hacker approach
SYSTEM_HANDLE_INFORMATION_EX info;
ULONG sz = 0x100000;
PVOID buf = malloc(sz);
NTSTATUS s;
// Retry loop — handle population changes between calls
for (;;) {
    s = NtQuerySystemInformation(
        (SYSTEM_INFORMATION_CLASS)SystemExtendedHandleInformation,
        buf, sz, &sz);
    if (s != STATUS_INFO_LENGTH_MISMATCH) break;
    sz *= 2;  // double and retry
    buf = realloc(buf, sz);
}
auto* h = (PSYSTEM_HANDLE_INFORMATION_EX)buf;
for (ULONG_PTR i = 0; i < h->NumberOfHandles; ++i) {
    auto& he = h->Handles[i];
    // he.UniqueProcessId, he.HandleValue, he.Object,
    // he.GrantedAccess, he.ObjectTypeIndex
}
```

The `Object` field is a kernel pointer — useful for cross-correlating two handles pointing at the same underlying object across processes. On hardened builds, this is NULL unless the process holds `SeDebugPrivilege` (defeats KASLR leaks).

---

## 10 — Inspecting with WinDbg

**Quick**: `!handle <pid>` lists all handles for a process. `!handle <h> f <pid>` gives full details for one. `dt nt!_HANDLE_TABLE` and `dt nt!_HANDLE_TABLE_ENTRY` for raw structures. `!htrace` for Application Verifier handle tracing.

**Deep Dive**:

```
0: kd> !handle <pid>                  // all handles for a PID
0: kd> !handle <h> f <pid>            // full details for one handle
0: kd> !object <handle_object_addr>   // object the handle points to
0: kd> dt nt!_HANDLE_TABLE <addr>     // raw table structure
0: kd> dt nt!_HANDLE_TABLE_ENTRY <addr> // raw entry (packed pointer + access)
0: kd> !htrace <handle> -p <pid>      // handle trace (needs AppVerifier enabled)
```

---

## 11 — Three-Level Structure: Detail

**Quick**: Each level adds one indirection. Handle value bits decompose differently per level. Level transitions are dynamic (one-way, upward only). Handle values are always multiples of 4 (low 2 bits are tag/protect).

**Deep Dive**:

```
Level 0 (TableCode & 3 == 0):
  ┌─────────────────────────────────────────────┐
  │ TableCode → page of 256 _HANDLE_TABLE_ENTRY │
  └─────────────────────────────────────────────┘
  max 256 handles (handle values 4, 8, 12, ..., 1020)

Level 1 (TableCode & 3 == 1):
  ┌──────────────────────────────────────────┐
  │ TableCode → page of 1024 PVOID*          │
  │   each → page of 256 _HANDLE_TABLE_ENTRY │
  └──────────────────────────────────────────┘
  max 1024 × 256 = 262,144 handles

Level 2 (TableCode & 3 == 2):
  ┌──────────────────────────────────────────────────┐
  │ TableCode → page of 1024 PVOID*                  │
  │   each → page of 1024 PVOID*                     │
  │     each → page of 256 _HANDLE_TABLE_ENTRY       │
  └──────────────────────────────────────────────────┘
  max 1024 × 1024 × 256 = 16,777,216 handles
```

**Handle value decomposition** (handle is 4-byte aligned, low 2 bits are tags):

```
Level 0:  index = (H >> 2) & 0xFF                       // [0,255]

Level 1:  midIdx = (H >> 10) & 0x3FF                    // [0,1023]
          subIdx = (H >> 2) & 0xFF                       // [0,255]

Level 2:  topIdx = (H >> 20) & 0xFF                     // [0,255]
          midIdx = (H >> 10) & 0x3FF                     // [0,1023]
          subIdx = (H >> 2) & 0xFF                       // [0,255]
```

---

## 12 — Packed Entry Encoding: Win 7 vs Win 8+

**Quick**: Win 7 used the pointer's low 3 bits for attributes (reconstruction: `Object & ~7`). Win 8+ packs the pointer in 44 bits with a separate 16-bit `RefCnt` for lock-free fast path, plus an `Unlocked` spinlock bit. The pointer is reconstructed as `(LowValue >> 16) << 4`.

**Deep Dive**:

**Windows 7 / Server 2008 R2** (16 bytes):

```c
union {
    struct {
        PVOID Object;                   // 8 bytes, low 3 bits = attributes
        ULONG GrantedAccess;            // 4 bytes
        ULONG GrantedAccessIndex : 12;
        ULONG CreatorBackTraceIndex : 20;
    };
    LONGLONG Value;
};
// Pointer reconstruction: (PVOID)(Object & ~7)
// Low 3 bits = OBJ_INHERIT | OBJ_AUDIT_OBJECT_CLOSE | OBJ_PROTECT_CLOSE
```

**Windows 8+ / 10 / 11** (16 bytes):

```c
union {
    LONG_PTR VolatileLowValue;
    LONG_PTR LowValue;
    struct {
        ULONG_PTR Unlocked          :  1;  // per-entry spinlock bit
        ULONG_PTR RefCnt            : 16;  // lock-free reference count
        ULONG_PTR Attributes        :  3;  // OBJ_INHERIT, Protect, Audit
        ULONG_PTR ObjectPointerBits : 44;  // pointer >> 4
    };
};
ULONG GrantedAccessBits : 25;   // access mask
ULONG NoRightsUpgrade    :  1;
ULONG Spare1             :  6;
ULONG Spare2;
// Pointer reconstruction: ((LONG_PTR)entry.LowValue) >> 16 << 4 (sign-extended)
```

**Key changes in Win 8+**:
- **Unlocked bit**: Per-entry spinlock. Threads CAS-clear it to acquire; set it back to release. Per-entry locking is essentially free in the uncontended case — contention is per-handle, not per-process.
- **RefCnt** (16-bit): Lock-free reference count for `ObReferenceObjectByHandle`. The kernel atomically `lock cmpxchg`'s the `LowValue` word, bumping `RefCnt`. If successful, the caller has a guaranteed-valid pointer; the actual `_OBJECT_HEADER.PointerCount` is incremented later as a batch. This shaves syscall cost on hot handles.
- **Attributes separated**: No longer aliasing with pointer low bits — cleaner encoding.

---

## 13 — Audit-on-Close Bit

**Quick**: `OBJ_AUDIT_OBJECT_CLOSE` (bit 2, mask 0x4) triggers a security audit event when the handle is closed. Fires in `ObpCloseHandleProcedure` after the type's `CloseProcedure` returns. Visible in Security Event Log as event ID 4660 (object deleted) or 4658 (handle closed).

**Deep Dive**:

Used by SACLs that audit handle lifetime — typical on sensitive registry keys and files when an audit policy requests "Audit Handle Manipulation".

The audit records:
- Subject (process + token)
- Object name (queries via the type's `QueryNameProcedure`)
- Handle value
- Initial access requested vs granted

Visible in Windows Event Log channel `Security` as event ID **4660** (object deleted) or **4658** (handle closed).

---

## 14 — Handle Protect / Inherit / Audit Flags

**Quick**: `SetHandleInformation(h, mask, flags)` modifies attribute bits on an existing handle entry. Win32 **swaps bit positions** on the way down to the kernel — `HANDLE_FLAG_INHERIT` (0x1) maps to `OBJ_INHERIT` (0x2) and vice versa. The audit bit has no Win32 constant.

**Deep Dive**:

| Flag | Win32 Mask | Native Bit | Effect |
|------|-----------|------------|--------|
| HANDLE_FLAG_INHERIT | 0x1 | OBJ_INHERIT (0x2) | Inherited by `CreateProcess(.., TRUE, ..)` |
| HANDLE_FLAG_PROTECT_FROM_CLOSE | 0x2 | OBJ_PROTECT_CLOSE (0x1) | `CloseHandle` raises `STATUS_HANDLE_NOT_CLOSABLE` |
| — | — | OBJ_AUDIT_OBJECT_CLOSE (0x4) | Native-only; no Win32 mask |

Win32 swaps bit positions on the way down — `kernelbase!SetHandleInformation` calls `NtSetInformationObject(ObjectHandleFlagInformation)` with the inverse mapping. This is why `SetHandleInformation(h, HANDLE_FLAG_INHERIT, HANDLE_FLAG_INHERIT)` works while passing `OBJ_INHERIT` directly doesn't.

`PROTECT_FROM_CLOSE` stops accidental CloseHandle on pseudo-handles and stdio handles:

```c
SetHandleInformation(GetStdHandle(STD_OUTPUT_HANDLE),
    HANDLE_FLAG_PROTECT_FROM_CLOSE, HANDLE_FLAG_PROTECT_FROM_CLOSE);
// Subsequent CloseHandle raises exception but doesn't crash the process
```

---

## 15 — Pseudo-Handle Dispatch

**Quick**: The five pseudo-handles (-1 through -5) are intercepted by `ObReferenceObjectByHandle` before it touches the handle table. Each maps to a specific kernel function that returns the current process/thread/session/token.

**Deep Dive**:

```c
// ObReferenceObjectByHandle internal dispatch (pseudocode)
if (Handle == NtCurrentProcess())
    return PsGetCurrentProcess();              // -1 → current EPROCESS
if (Handle == NtCurrentThread())
    return PsGetCurrentThread();               // -2 → current ETHREAD
if (Handle == NtCurrentSession())
    return PsGetCurrentSession();              // -3 → session object (Win 8+)
if (Handle == NtCurrentToken())
    return PsReferencePrimaryToken(PsGetCurrentProcess()); // -4 → primary token
if (Handle == NtCurrentImpersonationToken())
    return SeImpersonateThread(...);           // -5 → impersonation token
// else: proceed with normal handle table lookup
```

Passing `GetCurrentProcess()` to `DuplicateHandle` grants the target process whatever access mask you specified with no further checking — the pseudo-handle implies all-access. This is a **convenience** but also a security consideration: the target process receives exactly what you asked for.

`NtQueryObject(h, ObjectBasicInformation, ..)` on a pseudo-handle returns the object's PointerCount. The number includes the kernel reference held by your handle, so subtract 1 for "external" references.

---

## 16 — NtQuerySystemInformation Handle Classes

**Quick**: Always use `SystemExtendedHandleInformation` (0x40) on 64-bit Windows. The legacy `SystemHandleInformation` (0x10) truncates kernel pointers to 32 bits.

**Deep Dive**:

| Information Class | Value | Purpose |
|-------------------|-------|---------|
| SystemHandleInformation | 16 (0x10) | Legacy 32-bit handle list — **broken on x64** |
| SystemExtendedHandleInformation | 64 (0x40) | Full 64-bit handle list; what Process Hacker uses |
| SystemProcessIdInformation | 88 (0x58) | Per-PID handle count |
| SystemFullProcessInformation | 148 (0x94) | Includes per-handle table summary |

The legacy class truncates kernel pointers to 32 bits and can confuse handle accounting on busy systems. The Ex version is the **only safe choice** on 64-bit Windows.

---

## 17 — Practical Implications

**Quick**: Handle leaks keep objects alive (pool/quota exhaustion). DuplicateHandle with DUPLICATE_CLOSE_SOURCE enables handle stealing. Unrestricted bInheritHandles=TRUE may leak sensitive handles to children. Handle table address leaks defeat KASLR.

**Deep Dive**:

1. **Handle leak**: Forgetting `CloseHandle` keeps objects alive — pool/quota leak. Use RAII (`std::unique_ptr` with custom deleter, or `wil::unique_handle` from Windows Implementation Libraries).

2. **Handle hijacking**: `DuplicateHandle` with `DUPLICATE_CLOSE_SOURCE` steals + closes the source handle. Used in token-stealing attacks against privileged processes.

3. **Inheritance attacks**: Passing `bInheritHandles=TRUE` to `CreateProcess` may leak sensitive handles (tokens, registry keys, files) to untrusted child processes. Use `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` instead.

4. **Forensics**: `!handle` reveals what a process touches — open files, registry keys, mutexes, tokens. The single most useful forensic command for process analysis.

5. **Telemetry hooking**: `NtDuplicateHandle` is a common EDR sensor point — cross-process handle duplication is the classic surface for token stealing, `OpenProcess` abuse, and lsass dumping.

6. **Handle table address leak**: `_HANDLE_TABLE` address = `EPROCESS.ObjectTable`, a kernel pointer that defeats KASLR if leaked to user-mode.

---

## 18 — Code: handle_census.cpp

**Quick**: System-wide handle enumeration via `NtQuerySystemInformation(SystemExtendedHandleInformation)`. Groups results by PID and prints per-process handle counts — the same approach Process Hacker uses to spot handle-leaking processes.

**Deep Dive**:

```cpp
// cl /std:c++17 handle_census.cpp ntdll.lib
// Enumerates ALL handles system-wide, groups by PID
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <unordered_map>

typedef struct _SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX {
    PVOID  Object;              // kernel pointer to _OBJECT_HEADER (NULL on hardened builds)
    ULONG_PTR UniqueProcessId;  // owning PID
    ULONG_PTR HandleValue;      // handle number in that process
    ULONG  GrantedAccess;       // access mask on this handle
    USHORT CreatorBackTraceIndex;
    USHORT ObjectTypeIndex;     // decoded type index (same as Lesson 02 enumerator)
    ULONG  HandleAttributes;    // OBJ_INHERIT, Protect, Audit bits
    ULONG  Reserved;
} SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX;

typedef struct _SYSTEM_HANDLE_INFORMATION_EX {
    ULONG_PTR NumberOfHandles;     // total handles in snapshot
    ULONG_PTR Reserved;
    SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX Handles[1]; // variable-length array
} SYSTEM_HANDLE_INFORMATION_EX;

#define SystemExtendedHandleInformation 0x40

int main() {
    ULONG sz = 0x100000;  // 1 MB initial
    PVOID buf = nullptr;
    NTSTATUS s;

    // Retry loop — handle population changes between calls
    for (;;) {
        buf = realloc(buf, sz);
        s = NtQuerySystemInformation(
            (SYSTEM_INFORMATION_CLASS)SystemExtendedHandleInformation,
            buf, sz, &sz);
        if (s != STATUS_INFO_LENGTH_MISMATCH) break;
        sz *= 2;  // double and retry — converges in 2-3 iterations
    }
    if (s < 0) { printf("status=%08x\n", s); return 1; }

    auto* info = (SYSTEM_HANDLE_INFORMATION_EX*)buf;

    // Group by PID and count
    std::unordered_map<ULONG_PTR, ULONG> perPid;
    for (ULONG_PTR i = 0; i < info->NumberOfHandles; ++i)
        perPid[info->Handles[i].UniqueProcessId]++;

    // Print per-process handle census
    for (auto& kv : perPid)
        printf("PID %5llu  handles=%lu\n",
               (unsigned long long)kv.first, kv.second);
    free(buf);
}
```

**Key observations**:
- The `realloc` loop is the dominant idiom — between successive calls, thousands of handles open and close. Doubling on each retry converges in 2–3 iterations.
- The `Object` field is a kernel pointer — useful for cross-correlating handles across processes (duplicated handle, both ends of a named-event pair). NULL on hardened builds without `SeDebugPrivilege`.
- `ObjectTypeIndex` is the same decoded index from Lesson 02's enumerator — how Process Hacker labels each row.

---

## 19 — Code: hook_dup.cpp

**Quick**: Detours-style userland hook on `NtDuplicateObject` that logs cross-process handle duplications. Detects token stealing, lsass dumping, and handle hijacking. For production EDR, prefer `ObRegisterCallbacks` with `OB_OPERATION_HANDLE_DUPLICATE`.

**Deep Dive**:

```cpp
// cl /std:c++17 /LD hook_dup.cpp ntdll.lib  (loaded via LoadLibrary)
// Detours hook: log cross-process handle duplication (EDR telemetry)
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <detours.h>

// Forward-declare the native syscall
extern "C" NTSTATUS NTAPI NtDuplicateObject(
    HANDLE SourceProcess, HANDLE SourceHandle, HANDLE TargetProcess,
    PHANDLE TargetHandle, ACCESS_MASK DesiredAccess,
    ULONG HandleAttributes, ULONG Options);

// Trampoline — points to original NtDuplicateObject
static auto g_pfnNtDuplicateObject = NtDuplicateObject;

static NTSTATUS NTAPI Hk_NtDuplicateObject(
    HANDLE SourceProcess, HANDLE SourceHandle, HANDLE TargetProcess,
    PHANDLE TargetHandle, ACCESS_MASK DesiredAccess,
    ULONG HandleAttributes, ULONG Options)
{
    // Resolve PIDs — special-case pseudo-handle -1
    DWORD srcPid = (SourceProcess == NtCurrentProcess())
        ? GetCurrentProcessId()
        : GetProcessId(SourceProcess);
    DWORD dstPid = (TargetProcess == NtCurrentProcess())
        ? GetCurrentProcessId()
        : GetProcessId(TargetProcess);

    if (srcPid != dstPid) {
        // Cross-process duplication detected — log it
        char buf[256];
        wsprintfA(buf, "DUP src=%lu->dst=%lu handle=%p access=%08x opts=%08x\n",
                  srcPid, dstPid, SourceHandle, DesiredAccess, Options);
        OutputDebugStringA(buf);  // visible in DbgView or WinDbg
    }

    // Call original
    return g_pfnNtDuplicateObject(SourceProcess, SourceHandle, TargetProcess,
                                  TargetHandle, DesiredAccess,
                                  HandleAttributes, Options);
}

BOOL APIENTRY DllMain(HMODULE, DWORD reason, LPVOID) {
    if (reason == DLL_PROCESS_ATTACH) {
        DetourRestoreAfterWith();
        DetourTransactionBegin();
        DetourUpdateThread(GetCurrentThread());
        DetourAttach((PVOID*)&g_pfnNtDuplicateObject, Hk_NtDuplicateObject);
        DetourTransactionCommit();
    } else if (reason == DLL_PROCESS_DETACH) {
        DetourTransactionBegin();
        DetourUpdateThread(GetCurrentThread());
        DetourDetach((PVOID*)&g_pfnNtDuplicateObject, Hk_NtDuplicateObject);
        DetourTransactionCommit();
    }
    return TRUE;
}
```

**Key details**:
- `NtCurrentProcess()` returns pseudo-handle -1 — must special-case before `GetProcessId` (which fails on pseudo-handles).
- `Options` carries `DUPLICATE_CLOSE_SOURCE` (0x1 — the handle-stealing flag worth alerting on) and `DUPLICATE_SAME_ACCESS` (0x2).
- The kernel can't distinguish legitimate injection (debugger, profiler) from malicious — the hook only collects evidence; the rule engine decides.
- For production: prefer `ObRegisterCallbacks` with `OB_OPERATION_HANDLE_DUPLICATE` — kernel-mode, no module footprint, survives anti-tampering.

---

## 20 — Worked Example: Handle Inheritance with Explicit List

**Quick**: `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` restricts inheritance to a specific allowlist instead of the coarse "every inheritable handle" behavior. The only safe pattern when launching subprocesses from service-host processes.

**Deep Dive**:

```cpp
// cl /std:c++17 explicit_inherit.cpp
// Demonstrates PROC_THREAD_ATTRIBUTE_HANDLE_LIST for scoped inheritance
#include <windows.h>
#include <stdio.h>

int wmain() {
    SECURITY_ATTRIBUTES sa = { sizeof(sa), nullptr, TRUE };
    HANDLE hPipeR, hPipeW;
    CreatePipe(&hPipeR, &hPipeW, &sa, 0);   // both inheritable by default

    // Mark only hPipeR inheritable; strip inherit from hPipeW
    SetHandleInformation(hPipeR, HANDLE_FLAG_INHERIT, HANDLE_FLAG_INHERIT);
    SetHandleInformation(hPipeW, HANDLE_FLAG_INHERIT, 0);  // NOT inherited

    // Build attribute list with explicit handle list
    SIZE_T attrSize = 0;
    InitializeProcThreadAttributeList(nullptr, 1, 0, &attrSize);  // get size
    auto attrList = (LPPROC_THREAD_ATTRIBUTE_LIST)malloc(attrSize);
    InitializeProcThreadAttributeList(attrList, 1, 0, &attrSize);

    HANDLE inheritList[1] = { hPipeR };   // ONLY this handle gets inherited
    UpdateProcThreadAttribute(attrList, 0,
        PROC_THREAD_ATTRIBUTE_HANDLE_LIST,
        inheritList, sizeof(inheritList), nullptr, nullptr);

    STARTUPINFOEXW si{}; si.StartupInfo.cb = sizeof(si);
    si.lpAttributeList = attrList;
    PROCESS_INFORMATION pi;

    wchar_t cmd[] = L"cmd.exe /c echo child sees only the read pipe";
    CreateProcessW(nullptr, cmd, nullptr, nullptr,
        TRUE,                                // bInheritHandles must still be TRUE
        EXTENDED_STARTUPINFO_PRESENT,        // required for attribute list
        nullptr, nullptr, &si.StartupInfo, &pi);

    WaitForSingleObject(pi.hProcess, INFINITE);
    DeleteProcThreadAttributeList(attrList); free(attrList);
    CloseHandle(pi.hProcess); CloseHandle(pi.hThread);
    CloseHandle(hPipeR); CloseHandle(hPipeW);
}
```

**Key point**: `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` overrides the default "every inheritable handle" with an allowlist. The child gets **only** the handles you named. `bInheritHandles` must still be `TRUE`, but the kernel restricts the scope.

---

## 21 — FAQ

| Question | Answer |
|----------|--------|
| Maximum handle value? | 16,777,216 on level 2. In practice processes rarely cross 100K; lsass.exe on a busy DC hits ~30K. |
| Why does `GetCurrentProcess()` return -1? | Performance — real handle would require table allocation, refcount, close-on-exit. Pseudo-handle is free. |
| Can I see PointerCount from user-mode? | `NtQueryObject(h, ObjectBasicInformation, ..)` returns it. Subtract 1 for "external" references (includes your handle's ref). |
| Does `DuplicateHandle` copy the access mask? | With `DUPLICATE_SAME_ACCESS`, yes. Without it, you get `dwDesiredAccess` — which cannot exceed what the source had. |
| Are inherited handles closed when parent exits? | No — each table holds its own reference. Parent's cleanup decrements only its references. Child's copy lives on independently. |
| Why `OBJ_KERNEL_HANDLE` in drivers? | Without it, handle goes into whichever process is current at allocation time — if that process exits, handle dies. `OBJ_KERNEL_HANDLE` → System (PID 4) handle table where it survives. |
| Can a level-2 table downgrade? | No. Level transitions are one-way. Table stays at level 2 until process exit when `ExSweepHandleTable` tears it down. |

---

## 22 — Ob*/Obp* Call Graph for Handle Operations

**Quick**: The handle table machinery surfaces through five Ob*/Obp* entry points: Create, Open, Use, Close, and Lookup. Creates and Opens share `ObpCreateHandle` — the table slot work is identical.

**Deep Dive**:

```
NtCreateEvent / NtCreateMutant / NtCreateFile (any create)
  → ObCreateObject
      → ObpAllocateObject (pool alloc, header layout, PointerCount=1)
  → ObInsertObject
      → ObpInsertHandleCount (HandleCount=1)
      → ObpCreateHandle
          → ExpAllocateHandleTableEntry (uses FirstFreeHandle free list)
          → writes packed _HANDLE_TABLE_ENTRY
          → returns numeric HANDLE value

NtOpenEvent / NtOpenMutant / NtOpenFile (any open by name)
  → ObOpenObjectByName
      → ObpLookupObjectName (walk \Path\Components, hash, ParseProcedure)
      → ObpCreateHandle (same path as create)
      → SeAccessCheck enforces DesiredAccess vs DACL

ReadFile / SetEvent / WaitForSingleObject / any Nt* using a HANDLE
  → ObReferenceObjectByHandle
      → ExpLookupHandleTableEntry (decode HANDLE into table walk)
      → CAS-bump RefCnt on the entry (lock-free fast path)
      → reconstruct object pointer: (entry.LowValue >> 16) << 4
      → access check: GrantedAccess vs DesiredAccess
      → bump _OBJECT_HEADER.PointerCount
      → returns kernel pointer to driver/syscall code

CloseHandle
  → NtClose
  → ObCloseHandle
      → ExpFreeHandleTableEntry (link into FirstFreeHandle free list)
      → ObpDecrementHandleCount
      → if type has CloseProcedure: invoke it
      → ObDereferenceObject (drops ref the handle held)
      → if PointerCount==0: ObpDeleteObject → Type.DeleteProcedure → ExFreePool
```

**Key design**: Creates and Opens share `ObpCreateHandle` — the table slot work is identical. The difference is upstream: Create builds the object, Open looks it up; both insert into the caller's handle table by the same allocator.

**ObReferenceObjectByHandle checks access every syscall**, not just on open. The `GrantedAccess` mask in the handle entry is the source of truth — the kernel ANDs the syscall's `DesiredAccess` against it and rejects with `STATUS_ACCESS_DENIED` if any required bit is missing. This is why `DuplicateHandle` with a downgraded mask is a real security tool.

---

## 23 — ExpLookupHandleTableEntry Step-by-Step

**Quick**: The inner loop of every syscall that takes a HANDLE. Strips the 2-bit tag, reads the level from `TableCode`, then does 1/2/3 pointer dereferences to reach the entry. The lookup is non-blocking — no lock acquired. The per-entry CAS (Unlocked bit) serializes concurrent access.

**Deep Dive**:

```c
// Pseudocode reflecting real ntoskrnl logic, Win 11 23H2
_HANDLE_TABLE_ENTRY* ExpLookupHandleTableEntry(
    _HANDLE_TABLE* t, HANDLE h)
{
    ULONG_PTR idx  = ((ULONG_PTR)h) >> 2;     // strip 2-bit tag
    ULONG_PTR code = t->TableCode;
    ULONG_PTR lvl  = code & 3;                 // level from low 2 bits
    ULONG_PTR base = code & ~(ULONG_PTR)3;     // aligned pointer

    if (lvl == 0) {
        if (idx >= 256) return NULL;            // out of range
        return &((_HANDLE_TABLE_ENTRY*)base)[idx];
    }
    if (lvl == 1) {
        ULONG_PTR mid = idx >> 8;              // mid-page index [0,1023]
        ULONG_PTR low = idx & 0xFF;            // entry index [0,255]
        if (mid >= 1024) return NULL;
        _HANDLE_TABLE_ENTRY** mid_page = (void*)base;
        if (!mid_page[mid]) return NULL;        // page not allocated
        return &mid_page[mid][low];
    }
    // lvl == 2
    ULONG_PTR top = (idx >> 18) & 0xFF;       // top-page index [0,255]
    ULONG_PTR mid = (idx >>  8) & 0x3FF;      // mid-page index [0,1023]
    ULONG_PTR low =  idx        & 0xFF;        // entry index [0,255]
    if (top >= 256) return NULL;
    _HANDLE_TABLE_ENTRY*** top_page = (void*)base;
    if (!top_page[top])          return NULL;
    if (!top_page[top][mid])     return NULL;
    return &top_page[top][mid][low];
}
```

**Three subtleties**:
1. The `>> 2` at the top makes handle values always multiples of 4 — bits 0/1 reserved for protect-from-close hint (bit 0) and kernel/user tag (bit 1).
2. NULL slots = "no entry here" — closed-and-reclaimed slots have NULL pointers without explicit bookkeeping.
3. The lookup is **non-blocking**: no lock acquired. The CAS on the entry itself (the `Unlocked` bit) serializes concurrent access to a single slot. Lookups are pure reads and can race with any number of other lookups.

---

## 24 — Free List and Slot Reuse

**Quick**: `FirstFreeHandle` and `LastFreeHandleEntry` form a singly-linked free-list. Closed slots are pushed to the head (LIFO). A tight Create/Close loop reuses the same handle value — a useful fingerprinting signal for leak detection.

**Deep Dive**:

When `NtClose` returns an entry:
1. `ExpFreeHandleTableEntry` writes the previous `FirstFreeHandle` value into the freed slot's pointer field
2. Sets `FirstFreeHandle` = numeric handle value of the freed slot

Allocations pop the head:
1. `ExpAllocateHandleTableEntry` reads `FirstFreeHandle`
2. Follows the chain to the freed slot
3. Advances `FirstFreeHandle` to the chained next value

**Handle reuse is LIFO-ish** — each freed slot is pushed to head, head is consumed first. A tight `CreateEvent` / `CloseHandle` loop in one thread reuses the same numeric handle value repeatedly.

**Fingerprinting signal**: If traced `OpenProcess` calls return wildly different handle values on consecutive calls, the caller is **leaking**. If they're all `0x244`, the caller is closing diligently.

**DUPLICATE_CLOSE_SOURCE interaction**: Closes the source handle, then opens a new one in the target. If the source process subsequently allocates a new handle, it may receive the **same numeric value** the duplicated handle had. Code caching handles by integer across processes gets collisions — always cache by `(PID, value)` pair.

---

## 25 — Pitfalls

1. **CloseHandle on pseudo-handle**: Kernel returns `STATUS_INVALID_HANDLE` (0xC0000008) but doesn't crash. Mark them `HANDLE_FLAG_PROTECT_FROM_CLOSE` if you must hold one in a closeable container.

2. **Reading _HANDLE_TABLE_ENTRY without entry lock**: Racing with another thread closing the same handle yields torn reads of the packed pointer.

3. **Handle values across processes**: Handle 0x244 in process A is unrelated to 0x244 in process B. `DuplicateHandle` returns a new value in the target's table.

4. **Closing inherited handles in parent too early**: The child has its own copy, but if you close the parent's copy you may bring the object's HandleCount to zero before the child uses it.

5. **OBJ_KERNEL_HANDLE forgotten in ZwCreate***: The handle lands in whoever's `PsGetCurrentProcess()` was at allocation time. If that process exits, your handle dies.

6. **SystemHandleInformation on 64-bit**: Not safe — truncates kernel pointers to 32 bits. Always use `SystemExtendedHandleInformation`.

7. **NtQueryObject on pipes**: Named-pipe `FILE_OBJECT`s return the pipe path, but unnamed pipes (`CreatePipe`) return empty string. Code branching on non-empty name breaks on stdio.

8. **Caching kernel Object pointers from SystemExtendedHandleInformation**: Invalid the moment the kernel reclaims the object. Use as transient correlation key, never as long-lived identifier.

---

## 26 — Diagrams

| Diagram | File | Description |
|---------|------|-------------|
| Doc SVG — Handle Table Overview | ![Handle Table](assets/Lesson-03-handle-table.svg) | Three-level `_HANDLE_TABLE`, `_HANDLE_TABLE_ENTRY` layout, pseudo-handles, APIs and diagnostics |
| Table Structure & Entry Encoding | ![Structure](assets/Lesson-03-table-structure-entry.svg) | Level 0/1/2 visual, handle value decomposition, Win 7 vs Win 8+ entry encoding, pointer reconstruction, free list |
| Handle Operations & Security | ![Operations](assets/Lesson-03-handle-operations-security.svg) | Ob*/Obp* call graph (Create/Open/Use/Close), inheritance flow, DuplicateHandle, pseudo-handle dispatch, attacks |

---

## 27 — Bonus: WinDbg Handle Table Commands

```
!handle <pid>
    // List all handles for a process

!handle <h> f <pid>
    // Full details for one handle: object, type, access, name

!handle 0 ff <pid> Event
    // All Event-type handles for a process

dt nt!_HANDLE_TABLE poi(<eprocess>+<ObjectTable_offset>)
    // Raw handle table structure

dt nt!_HANDLE_TABLE_ENTRY <addr>
    // Raw entry: packed pointer + GrantedAccess

!object <object_addr>
    // Object the handle points to

!htrace <handle> -p <pid>
    // Handle trace (requires Application Verifier enabled)

!htrace -enable
    // Enable handle tracing for current process (kd)

dx @$cursession.Processes[<pid>].Io.Handles
    // dx-style handle enumeration

!poolused 2
    // Pool usage sorted by non-paged — detect handle table pool bloat

dt nt!_HANDLE_TABLE HandleCount poi(<eprocess>+<ObjectTable_offset>)
    // Quick handle count check

!handle 0 0 <pid>
    // Count-only: just the handle total for a PID
```

---

## 28 — Bonus: Quick Revision Table

| Topic | Key Point |
|-------|-----------|
| Per-process table | `EPROCESS.ObjectTable` → `_HANDLE_TABLE` |
| TableCode low 2 bits | Level encoding: 0/1/2 |
| Level 0 max | 256 handles (direct page) |
| Level 1 max | 262,144 handles (1024 × 256) |
| Level 2 max | 16,777,216 handles (1024 × 1024 × 256) |
| Level downgrade | Never — one-way upward only |
| Handle alignment | 4-byte; low 2 bits are tags |
| Entry size | 16 bytes on x64 |
| ObjectPointerBits | 44 bits = pointer >> 4 (16-byte alignment) |
| Pointer reconstruction (Win 8+) | `(LowValue >> 16) << 4` (sign-extended) |
| Pointer reconstruction (Win 7) | `Object & ~7` |
| RefCnt in entry (Win 8+) | 16-bit lock-free ref count for fast path |
| Unlocked bit | Per-entry CAS spinlock |
| GrantedAccess | Checked on **every** syscall, not just open |
| Pseudo-handles | -1 through -5; no table slot; skip access checks |
| OBJ_INHERIT | Handle inherited by child on CreateProcess(TRUE) |
| PROTECT_FROM_CLOSE | CloseHandle raises exception instead of closing |
| OBJ_AUDIT_OBJECT_CLOSE | Security audit on close (event 4658/4660) |
| Win32 bit swap | HANDLE_FLAG_INHERIT (0x1) ↔ OBJ_INHERIT (0x2) swapped |
| DuplicateHandle | Cross-process handle passing; DUPLICATE_CLOSE_SOURCE = steal |
| PROC_THREAD_ATTRIBUTE_HANDLE_LIST | Scoped inheritance allowlist (Vista+) |
| SystemExtendedHandleInformation | Class 0x40; the only safe choice on x64 |
| SystemHandleInformation | Class 0x10; truncates to 32-bit — never use on x64 |
| Free list | LIFO; FirstFreeHandle → freed slot chain |
| Handle reuse fingerprint | Same value on consecutive creates = diligent closing |
| ObpCreateHandle | Shared by both Create and Open paths |
| ExpLookupHandleTableEntry | Inner loop of every handle-using syscall; non-blocking |
| ExSweepHandleTable | Tears down entire table on process exit |
| `!handle <pid>` | Primary forensic command for handle analysis |
| `!htrace` | Handle tracing with Application Verifier |
