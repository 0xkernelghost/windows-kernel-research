# Lesson 01 — _EPROCESS Anatomy

**Goal**: master the `_EPROCESS` structure — the kernel's representation of a process — field by field, with offsets, and learn how to traverse all processes via `ActiveProcessLinks`.

---

## What is _EPROCESS?

`_EPROCESS` (Executive Process) is the kernel structure that represents a single Windows process. Every running process has one. It lives in non-paged kernel memory. A `HANDLE` returned by `OpenProcess` ultimately resolves (in the kernel) to a pointer to one of these.

It is a gigantic struct — over 3000 bytes in modern Windows — with embedded sub-structures (`_KPROCESS` at offset 0), pointers to many other kernel objects, and many flag fields.

Its layout is public via symbols, partially documented in *Windows Internals*, and the field offsets can change between builds. Always verify with `dt nt!_EPROCESS` on your target.

---

## Structure Diagram

![EPROCESS Structure](assets/Lesson-01-eprocess-structure.svg)

---

## Top-Level Layout (Win 11 23H2 x64)

```
+0x000  Pcb : _KPROCESS                         ← embedded KPROCESS (microkernel view)
+0x440  ProcessLock : EX_PUSH_LOCK
+0x448  UniqueProcessId : PVOID                 ← PID (cast from HANDLE)
+0x450  ActiveProcessLinks : LIST_ENTRY         ← global circular list
+0x460  RundownProtect : EX_RUNDOWN_REF
+0x468  Flags2 : ULONG
+0x46C  Flags : ULONG
+0x470  CreateTime : LARGE_INTEGER
+0x478  ProcessQuotaUsage[2]
+0x4A0  PeakVirtualSize / VirtualSize
+0x4D0  ObjectTable : _HANDLE_TABLE *
+0x4D8  Token : EX_FAST_REF                     → _TOKEN
+0x540  ImageFilePointer : _FILE_OBJECT *
+0x5A8  ImageFileName[15] : UCHAR               ("notepad.exe", truncated)
+0x5C0  PriorityClass : UCHAR
+0x648  Job : _EJOB *
+0x650  InheritedFromUniqueProcessId : PVOID    ← parent PID
+0x6F8  Win32Process : PVOID                    (W32THREAD info)
+0x710  Vm : _MMSUPPORT_FULL
+0x800  VadRoot : _RTL_AVL_TREE
+0x880  Peb : _PEB *                            ← user-space PEB
+0x888  Wow64Process : _EWOW64PROCESS *
+0x950  Protection : _PS_PROTECTION             (PPL)
+0xA10  MitigationFlags : ULONG
+0xC00  PicoCorrelationId / PicoContext         (Pico processes — WSL1)
+0xC60  EnergyValues
```

---

## Pcb : _KPROCESS (offset +0x000)

Embedded `_KPROCESS` — the microkernel's view of the process:

| Field | Purpose |
|---|---|
| `Header` | `_DISPATCHER_HEADER` so the process can be waited on (signaled when it exits) |
| `DirectoryTableBase` | Physical address of the process's PML4 (CR3 value when this process is current) |
| `ThreadListHead` | List of threads, linked via `KTHREAD.Pcb.ThreadListEntry` |
| `BasePriority` | Base scheduler priority |
| `KernelTime / UserTime` | Accumulated CPU time |
| `InstrumentationCallback` (+0x0E8) | User-mode instrumentation hook (used by some AV/EDR) |

---

## Key Fields Deep Dive

### ActiveProcessLinks (offset +0x450)

![ActiveProcessLinks & DKOM](assets/Lesson-01-activeprocesslinks-dkom.svg)

Doubly-linked circular list of all processes in the system. Anchor is in `nt!PsActiveProcessHead`. The list is protected by `PspActiveProcessMutex` — a push lock acquired exclusively during `PspInsertProcess` and `PspProcessDelete`, and shared by enumeration routines like `NtQuerySystemInformation`. Build-to-build offset drift is real here: between Win10 1809 (0x2E8) and Win11 23H2 (0x450) the field has moved more than once because Microsoft re-orders fields whenever they add new sub-structures to `_KPROCESS`. Hard-coding the offset is a guaranteed way to break a driver across builds — always resolve symbols dynamically with `RtlGetVersion` + a per-build offset table, or parse the PDB.

A subtle EDR detection angle: when a rootkit unlinks an entry from `ActiveProcessLinks`, the process disappears from user-mode tools, but `PspCidTable` (the PID→EPROCESS map indexed by PID) still has it. EDR drivers periodically cross-validate the two views and flag the delta. Pool-tag scans for the `Proc` tag (or `Proc` followed by 4 zero bytes in the pool header) catch unlinked processes too — DKOM only hides the linkage, not the allocation.

To walk:

```c
// in kernel-mode driver:
PEPROCESS p = PsInitialSystemProcess;          // System process (PID 4)
PLIST_ENTRY head = &p->ActiveProcessLinks;

for (PLIST_ENTRY e = head->Flink; e != head; e = e->Flink) {
    PEPROCESS cur = CONTAINING_RECORD(e, EPROCESS, ActiveProcessLinks);
    DbgPrint("PID %p Name %s\n",
             cur->UniqueProcessId,
             cur->ImageFileName);
}
```

This is the standard way to enumerate processes from a driver. Userland alternative: `NtQuerySystemInformation(SystemProcessInformation)`.

### UniqueProcessId (offset +0x448)

The PID, cast as a `HANDLE`. Match this against `EPROCESS->UniqueProcessId` to find a specific process. There is also a kernel-internal table — `PspCidTable` — mapping PID/TID to EPROCESS/ETHREAD pointers. Used by `PsLookupProcessByProcessId`.

### ObjectTable (offset +0x4D0)

Pointer to `_HANDLE_TABLE` — the per-process handle table. Three-level structure (see Module 05 Lesson 03).

### Token (offset +0x4D8) — EX_FAST_REF

![EX_FAST_REF Mechanics](assets/Lesson-01-ex-fast-ref.svg)

A `EX_FAST_REF` packs a pointer with low-order bits used for cached reference counts (3 bits, allowing up to 7 cached refs without atomic ops). To dereference:

```c
PTOKEN tok = (PTOKEN)(token_field.Value & ~0xF);  // mask low 4 bits
```

The 3-bit cache exists so that `ObfReferenceObject` on a hot path (e.g. each access-check inside `SeAccessCheck`) can avoid the `LOCK XADD` on the object header's reference count. Instead it does a `LOCK CMPXCHG16B`-style operation on the `EX_FAST_REF` word itself to "borrow" one of the cached references. When the cache runs out, `ExfReferenceFastReferenceCached` falls back to a real `ObReferenceObject`. The low 4 bits aren't all reference bits on every architecture — on ARM64 the top byte of the pointer is also used for pointer authentication, so the canonical mask is `~0xFULL` and a PAC-stripping intrinsic. This is the classic case where lifting a snippet from a 2018 blog post breaks silently on a 2024 ARM64 kernel.

Tokens are detailed in Module 08 Lesson 02.

### Peb (offset +0x880)

Pointer to the user-mode `_PEB` (Process Environment Block) inside the process's address space. The kernel sees the user-mode PEB through this pointer — not its own copy.

When you access `EPROCESS.Peb` from a driver, you must be in the context of that process (i.e. the current CR3 is the target's) for the dereference to hit valid VAs. Use `KeStackAttachProcess`/`KeUnstackDetachProcess` to switch contexts.

### Protection (offset +0x950) — _PS_PROTECTION

A 1-byte structure encoding PPL (Protected Process Light). See Lesson 07 of this module.

### ImageFileName[15] (offset +0x5A8)

Only 15 bytes — names longer than 15 chars are silently truncated. `WindowsApplicationDriverServer.exe` becomes `WindowsApplica`. For the full path, use `SeLocateProcessImageName` (kernel) or `QueryFullProcessImageNameW` (user-mode).

### VadRoot (offset +0x800)

Root of the AVL tree of `_MMVAD` nodes — the Virtual Address Descriptors for this process. See Module 04 Lesson 02.

---

## Examining in WinDbg

```
0: kd> !process 0 0
**** NT ACTIVE PROCESS DUMP ****
PROCESS ffffe50105d31080
    SessionId: none  Cid: 0004    Peb: 00000000  ParentCid: 0000
    DirBase: 1ad000  ObjectTable: ffffaa0e80003940  HandleCount: 4127.
    Image: System

PROCESS ffffe50106e2f080
    SessionId: 0  Cid: 0150    Peb: 0eb1456000  ParentCid: 0004
    DirBase: 1ee21002  ObjectTable: ffffaa0e80a09c40  HandleCount:   53.
    Image: smss.exe
...

0: kd> dt nt!_EPROCESS ffffe50105d31080
   +0x000 Pcb              : _KPROCESS
   +0x440 ProcessLock      : _EX_PUSH_LOCK
   +0x448 UniqueProcessId  : 0x00000000`00000004 Void
   +0x450 ActiveProcessLinks : _LIST_ENTRY [ 0xffffe501`06e2f4d0 - 0xfffff803`73c4f070 ]
   +0x4A8 ProcessQuotaUsage : [2] 0
   +0x4D0 ObjectTable      : 0xffffaa0e`80003940 _HANDLE_TABLE
   +0x4D8 Token            : _EX_FAST_REF
   ...

0: kd> .process /i ffffe50106e2f080
0: kd> g
0: kd> .reload /user
0: kd> dt _PEB 0eb1456000
```

Additional useful commands:

```
0: kd> !process 0 0                            ; brief list all processes
0: kd> !process ffffe50105d31080 7              ; full detail for one
0: kd> dt nt!_KPROCESS ffffe50105d31080         ; just the embedded Pcb
0: kd> dx Debugger.Sessions[0].Processes        ; LINQ-style enumeration
0: kd> !poolfind Proc                           ; scan pool for EPROCESS allocs
0: kd> !chkimg nt                               ; check for inline hooks
```

---

## APIs Related to _EPROCESS

| API | Layer | Purpose |
|---|---|---|
| `OpenProcess` | Win32 | Get handle by PID |
| `NtOpenProcess` | Native | Same |
| `PsLookupProcessByProcessId` | Kernel | Get PEPROCESS from PID |
| `PsLookupProcessByProcessIdEx` | Kernel | Same with extra ref |
| `PsGetProcessId` | Kernel | Get PID from PEPROCESS |
| `PsGetProcessImageFileName` | Kernel | Get ImageFileName (max 15 char) |
| `PsGetProcessPeb` | Kernel | Get PEB pointer (must be in context) |
| `PsGetProcessSessionId` | Kernel | Get session ID |
| `PsGetCurrentProcess` | Kernel | `KeGetCurrentThread()->Pcb.Process` (cast) |
| `PsGetCurrentProcessId` | Kernel | PID of current |
| `IoGetCurrentProcess` | Kernel | Alias |
| `KeStackAttachProcess / KeUnstackDetachProcess` | Kernel | Switch CR3 to target process |
| `ZwQueryInformationProcess` | Kernel | Various info classes (`PROCESS_BASIC_INFORMATION` etc.) |
| `ZwSetInformationProcess` | Kernel | Set various |

---

## Security Relevance

| Attack | Technique | Detection |
|---|---|---|
| **DKOM unlink** | Remove EPROCESS from `ActiveProcessLinks` — process invisible to `EnumProcesses`, Process Explorer (Toolhelp/PSAPI) | `PspCidTable` cross-validation (PID-based), pool-tag scan for `Proc`, VAD/handles cross-validation |
| **EPROCESS scanning** | Pool tag scan for `Proc` tag finds all processes regardless of unlinking | N/A — this IS the detection |
| **Token swap** | Overwrite `EPROCESS->Token` with SYSTEM token — instant LPE | Periodic `(EPROCESS, TokenId)` snapshots; alert on changes not from `NtAdjustPrivilegesToken`/`NtAssignPrimaryToken` |
| **PPL demotion** | Zero the `Protection` byte — demotes PPL process | PatchGuard (BUGCHECK 0x109); HVCI prevents write |
| **ImageFileName spoof** | Rewrite 15-byte field to mimic benign process | Cross-validate with `SeLocateProcessImageName` or `SECTION_OBJECT_POINTERS` |
| **VAD hiding** | Unlink `VadRoot` AVL entries for malicious image | `!vad` cross-ref with `!process`; Volatility `ldrmodules` |

---

## Deep Dive — Full Offset Map (Win 11 23H2 build 26100, x64)

A representative dump from `dt nt!_EPROCESS` on a current Win 11. Verify on your build — fields and offsets shift across versions.

```
+0x000 Pcb                       : _KPROCESS
+0x440 ProcessLock               : _EX_PUSH_LOCK
+0x448 UniqueProcessId           : Ptr64 Void
+0x450 ActiveProcessLinks        : _LIST_ENTRY
+0x460 RundownProtect            : _EX_RUNDOWN_REF
+0x468 Flags2                    : Uint4B
+0x46C Flags                     : Uint4B
+0x470 CreateTime                : _LARGE_INTEGER
+0x478 ProcessQuotaUsage         : [2] Uint8B
+0x488 ProcessQuotaPeak          : [2] Uint8B
+0x498 PeakVirtualSize           : Uint8B
+0x4A0 VirtualSize               : Uint8B
+0x4A8 SessionProcessLinks       : _LIST_ENTRY
+0x4B8 ExceptionPortData         : Ptr64 Void
+0x4C8 Token                     : _EX_FAST_REF
+0x4D0 MmReserved                : Uint8B
+0x4D8 AddressCreationLock       : _EX_PUSH_LOCK
+0x4E0 PageTableCommitmentLock   : _EX_PUSH_LOCK
+0x4E8 RotateInProgress          : Ptr64 _ETHREAD
+0x4F0 ForkInProgress            : Ptr64 _ETHREAD
+0x4F8 CommitChargeJob            : Ptr64 _EJOB
+0x500 CloneRoot                 : _RTL_AVL_TREE
+0x508 NumberOfPrivatePages      : Uint8B
+0x510 NumberOfLockedPages       : Uint8B
+0x518 Win32Process              : Ptr64 Void
+0x520 Job                       : Ptr64 _EJOB
+0x528 SectionObject             : Ptr64 Void
+0x530 SectionBaseAddress        : Ptr64 Void
+0x538 Cookie                    : Uint4B
+0x540 WorkingSetWatch           : Ptr64 _PAGEFAULT_HISTORY
+0x548 Win32WindowStation        : Ptr64 Void
+0x550 InheritedFromUniqueProcessId : Ptr64 Void
+0x558 OwnerProcessId            : Uint8B
+0x560 Peb                       : Ptr64 _PEB
+0x568 Session                   : Ptr64 _MM_SESSION_SPACE
+0x570 Spare1                    : Ptr64 Void
+0x578 QuotaBlock                : Ptr64 _EPROCESS_QUOTA_BLOCK
+0x580 ObjectTable               : Ptr64 _HANDLE_TABLE
+0x588 DebugPort                 : Ptr64 Void
+0x590 WoW64Process              : Ptr64 _EWOW64PROCESS
+0x598 DeviceMap                 : Ptr64 Void
+0x5A0 EtwDataSource             : Ptr64 Void
+0x5A8 PageDirectoryPte          : Uint8B
+0x5B0 ImageFilePointer          : Ptr64 _FILE_OBJECT
+0x5B8 ImageFileName             : [15] UChar
+0x5C7 PriorityClass             : UChar
+0x5C8 SecurityPort              : Ptr64 Void
+0x5D0 SeAuditProcessCreationInfo : _SE_AUDIT_PROCESS_CREATION_INFO
+0x5D8 JobLinks                  : _LIST_ENTRY
+0x5E8 HighestUserAddress        : Ptr64 Void
+0x5F0 ThreadListHead            : _LIST_ENTRY
+0x600 ActiveThreads             : Uint4B
+0x604 ImagePathHash             : Uint4B
+0x608 DefaultHardErrorProcessing : Uint4B
+0x60C LastThreadExitStatus      : Int4B
+0x610 PrefetchTrace             : _EX_FAST_REF
+0x618 LockedPagesList           : Ptr64 Void
+0x620 ReadOperationCount        : _LARGE_INTEGER
+0x628 WriteOperationCount       : _LARGE_INTEGER
+0x630 OtherOperationCount       : _LARGE_INTEGER
+0x638 ReadTransferCount         : _LARGE_INTEGER
+0x640 WriteTransferCount        : _LARGE_INTEGER
+0x648 OtherTransferCount        : _LARGE_INTEGER
+0x650 CommitChargeLimit         : Uint8B
+0x658 CommitCharge              : Uint8B
+0x660 CommitChargePeak          : Uint8B
+0x668 Vm                        : _MMSUPPORT_FULL
+0x780 MmProcessLinks            : _LIST_ENTRY
+0x790 ModifiedPageCount         : Uint4B
+0x794 ExitStatus                : Int4B
+0x798 VadRoot                   : _RTL_AVL_TREE
+0x7A0 VadHint                   : Ptr64 Void
+0x7A8 VadCount                  : Uint8B
+0x7B0 VadPhysicalPages          : Uint8B
+0x7B8 VadPhysicalPagesLimit     : Uint8B
+0x7C0 AlpcContext               : _ALPC_PROCESS_CONTEXT
+0x7E0 TimerResolutionLink       : _LIST_ENTRY
+0x7F0 KernelStackResidentTime   : Uint8B
+0x7F8 TimerResolutionStackRecord : Ptr64 _PO_DIAG_STACK_RECORD
+0x800 RequestedFixedTimerResolution : Uint4B
+0x808 ProtectedKnownAccesses    : Uint4B
+0x80C HighestSchedulingClass    : Uint1B
+0x810 LastFreezeInterruptTime   : Uint8B
+0x818 DiskCounters              : Ptr64 _PROCESS_DISK_COUNTERS
+0x820 PicoContext               : Ptr64 Void
+0x828 EnclaveTable              : Ptr64 Void
+0x830 EnclaveNumber             : Uint8B
+0x838 EnclaveLock               : _EX_PUSH_LOCK
+0x840 HighPriorityFaultsAllowed : Uint4B
+0x848 EnergyContext             : Ptr64 _PO_PROCESS_ENERGY_CONTEXT
+0x850 VmContext                 : Ptr64 Void
+0x858 SequenceNumber            : Uint8B
+0x860 CreateInterruptTime       : Uint8B
+0x868 CreateUnbiasedInterruptTime : Uint8B
+0x870 TotalUnbiasedFrozenTime   : Uint8B
+0x878 LastAppStateUpdateTime    : Uint8B
+0x880 LastAppStateUptime        : Uint8B
+0x890 SharedCommitCharge        : Uint8B
+0x898 SharedCommitLock          : _EX_PUSH_LOCK
+0x8A0 SharedCommitLinks         : _LIST_ENTRY
+0x8B0 AllowedCpuSets            : Uint8B
+0x8B8 DefaultCpuSets            : Uint8B
+0x8C0 IoListHead                : _LIST_ENTRY
+0x8D0 SvmData                   : Ptr64 Void
+0x8D8 SvmProcessLock            : _EX_PUSH_LOCK
+0x8E0 SvmLock                   : Uint8B
+0x8E8 SvmProcessDeviceListHead  : _LIST_ENTRY
+0x8F8 LastFreezeInterruptTime   : Uint8B
+0x900 ProcessNamedPipeCount     : Uint8B
+0x908 ServerSilo                : Ptr64 _ESERVERSILO_GLOBALS
+0x910 SignatureLevel            : UChar          ; CI signing level of the EXE
+0x911 SectionSignatureLevel     : UChar
+0x912 Protection                : _PS_PROTECTION ; ← PPL byte!
+0x913 HangCount                 : Pos 0, 3 Bits
+0x916 Flags3                    : Uint4B
+0x91A AppMemoryNotifyEvent      : Ptr64 _KEVENT
+0x920 SharedUserData            : Ptr64 _KUSER_SHARED_DATA
+0x928 LeapSecondData            : Ptr64 _LEAP_SECOND_DATA
+0x930 Flags4                    : Uint4B
+0x938 SubsystemInformationType  : Uint4B
+0x93C SubsystemPolicyType       : UChar
+0x93D SubsystemPolicyData       : UChar
+0x93E SidHashes                 : _SE_PROCESS_AUDIT_INFO
+0x946 MitigationFlags           : Uint4B         ; per-process mitigation bits
+0x94A MitigationFlagsValues
+0x950 MitigationFlags2          : Uint4B
+0x958 PartitionObject           : Ptr64 Void
+0x960 ...
```

---

## Pop Quiz: How to Find a Field's Offset Without WinDbg?

You can extract from `ntoskrnl.exe` PDB:

1. Download symbol via `symchk` / `SymGetSymFromName64`
2. Use PDB tools (e.g., `cvdump`, `dia2dump`) to enumerate types
3. Or use `windbg -z ntoskrnl.exe.dmp` with the PDB loaded; `dt nt!_EPROCESS` works offline

---

## Common Gotchas

1. **Pointer authentication (ARM64)**: in ARM64 Windows, some kernel pointers (Token, etc.) carry PAC bits — naive `& ~0xF` mask doesn't work; use `XPACI` instruction or proper helpers.
2. **Hyper-V partition**: in HCS containers and some Hyper-V scenarios, `EPROCESS.Pcb.AffinityProcessGroupMask` is filtered.
3. **Pico processes**: `EPROCESS.PicoContext` is non-NULL; many normal fields (`Peb`, `Wow64Process`) are NULL.
4. **System process (PID 4)**: `Peb = NULL`, `Wow64Process = NULL`, `ImageFileName = "System"`.

---

## Code in Practice — eproc_walk.cpp

From user-mode you cannot read `_EPROCESS` directly, but `NtQuerySystemInformation(SystemProcessInformation)` is the canonical surrogate: it returns a snapshot built by the kernel from the same `ActiveProcessLinks` walk a driver would do, exposing PID, parent PID, image name, thread count, working set, and per-thread state. The snippet below walks every process, dumps the same fields you would otherwise pull from EPROCESS, and aggregates total handles per session.

```cpp
// cl /EHsc eproc_walk.cpp /link ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

typedef LONG (NTAPI* pNtQSI)(ULONG, PVOID, ULONG, PULONG);

int wmain(void) {
    HMODULE nt = GetModuleHandleW(L"ntdll.dll");
    pNtQSI NtQuerySystemInformation =
        (pNtQSI)GetProcAddress(nt, "NtQuerySystemInformation");
    if (!NtQuerySystemInformation) return 1;

    ULONG sz = 0x10000;
    PVOID buf = NULL;
    LONG status;
    do {
        free(buf);
        buf = malloc(sz);
        if (!buf) return 2;
        status = NtQuerySystemInformation(
            5 /* SystemProcessInformation */, buf, sz, &sz);
    } while (status == (LONG)0xC0000004 /* STATUS_INFO_LENGTH_MISMATCH */);

    if (status < 0) { free(buf); return 3; }

    PSYSTEM_PROCESS_INFORMATION spi = (PSYSTEM_PROCESS_INFORMATION)buf;
    ULONG total = 0;
    for (;;) {
        wprintf(L"PID %5llu  PPID %5llu  Thr %3lu  Hnd %5lu  %.*s\n",
            (ULONGLONG)(ULONG_PTR)spi->UniqueProcessId,
            (ULONGLONG)(ULONG_PTR)spi->InheritedFromUniqueProcessId,
            spi->NumberOfThreads,
            spi->HandleCount,
            spi->ImageName.Length / (USHORT)sizeof(WCHAR),
            spi->ImageName.Buffer ? spi->ImageName.Buffer : L"<System Idle>");
        total += spi->HandleCount;
        if (!spi->NextEntryOffset) break;
        spi = (PSYSTEM_PROCESS_INFORMATION)((PUCHAR)spi + spi->NextEntryOffset);
    }
    wprintf(L"Total handles across all processes: %lu\n", total);
    free(buf);
    return 0;
}
```

**What to look for**: the parent PID echoes `EPROCESS.InheritedFromUniqueProcessId` exactly — including the well-known orphan case where the parent has already exited (the PID is then either reused or stale, which is a Sysmon Event 1 noise pattern). Notice that the System process (PID 4) reports a high handle count but `<System Idle>` (PID 0) has no image name and no threads-in-user-mode — that mirrors the `Peb = NULL`, `Wow64Process = NULL` invariants of the kernel-only process objects.

---

## Build-to-Build Offset Drift

![Offset Drift Table](assets/Lesson-01-offset-drift.svg)

The single most painful reality of `_EPROCESS` work is that Microsoft re-orders the fields on almost every feature update. The table below collects the deltas of the most-referenced fields across the builds you are most likely to encounter in 2024–2026 incident response, malware analysis, and driver porting. Always re-verify with `dt nt!_EPROCESS` against the live kernel — Microsoft has been known to ship out-of-band servicing-stack updates (SSUs) that quietly shift fields by 8 bytes.

| Field | RS5 (17763) | 19H1 (18362) | 21H2 (19044) | 22H2 (22621) | 23H2 (26100) | Server 2025 |
|---|---|---|---|---|---|---|
| UniqueProcessId | 0x2E8 | 0x2E8 | 0x440 | 0x440 | 0x448 | 0x448 |
| ActiveProcessLinks | 0x2F0 | 0x2F0 | 0x448 | 0x448 | 0x450 | 0x450 |
| Token (EX_FAST_REF) | 0x358 | 0x360 | 0x4B8 | 0x4B8 | 0x4C8 | 0x4C8 |
| ObjectTable | 0x418 | 0x418 | 0x570 | 0x578 | 0x580 | 0x580 |
| ImageFileName[15] | 0x450 | 0x450 | 0x5A8 | 0x5A8 | 0x5B8 | 0x5B8 |
| Job | 0x4C0 | 0x4C8 | 0x520 | 0x520 | 0x520 | 0x520 |
| Peb | 0x550 | 0x550 | 0x550 | 0x558 | 0x560 | 0x560 |
| VadRoot | 0x628 | 0x628 | 0x7D8 | 0x7D8 | 0x798 | 0x798 |
| Protection | 0x6FA | 0x87A | 0x87A | 0x882 | 0x912 | 0x912 |
| MitigationFlags | 0x820 | 0x828 | 0x920 | 0x934 | 0x946 | 0x946 |
| sizeof(_EPROCESS) | ~0xC80 | ~0xC90 | ~0xE80 | ~0xEC0 | ~0xF00 | ~0xF40 |

Two observations: (1) the giant jump between 19H1 and 21H2 came from Microsoft folding the `_MMSUPPORT_FULL` substructure inline, and (2) ARM64 `_EPROCESS` offsets differ from x64 because pointer-authentication state lives inline in `_KPROCESS`. Never hard-code offsets — drivers that need them use `RtlGetVersion`, look up the build number against a baked-in table, and fall back to PDB symbol resolution at runtime.

**Safe resolution pattern**:
1. `RtlGetVersion()` → build number
2. Switch on build → per-build offset table
3. Fallback: parse PDB at runtime

---

## Nt* → Ps* → Psp* → Ke* API Layering

![API Layering](assets/Lesson-01-api-layering.svg)

Every public kernel routine that touches an `_EPROCESS` is layered into four conceptual tiers. Understanding the layering tells you (a) which routine is safe from a driver context, (b) which routine raises IRQL, and (c) which routine acquires `PspActiveProcessMutex`. Walk the typical paths:

| Tier | Prefix | Exported? | Scope | Notes |
|---|---|---|---|---|
| Syscall surface | `Nt*` | Via SSDT | User-mode facing | Parameter validation, access checks |
| Public driver API | `Ps*` | Yes | Driver-safe | Stable across builds, documented |
| Internal support | `Psp*` | No | Kernel-internal | Owns lifetime, CID table, active list |
| Microkernel | `Ke*` | Partially | `_KPROCESS`/`_KTHREAD` only | Scheduler primitives, never touches executive fields |

### NtOpenProcess chain

```
NtOpenProcess(DesiredAccess, ObjectAttribs, ClientId, &Handle)
  → PsOpenProcess(...)                    ; SeAccessCheck against PROCESS_OBJECT
       → PspProcessOpen(...)              ; runs as the object type's open routine
       → ObOpenObjectByPointer(...)       ; finally inserts into handle table
```

### NtQueryInformationProcess chain

```
NtQueryInformationProcess(ProcessBasicInformation)
  → PsQueryInformationProcess(...)
       → internal switch on class
            case ProcessBasicInformation:
              → read EPROCESS fields under PspActiveProcessMutex (shared)
            case ProcessProtectionInformation:
              → read PsProtection byte directly (no lock; single byte atomic)
```

### NtTerminateProcess chain

```
NtTerminateProcess(hProc, code)
  → PsTerminateProcess(...)
       → PspTerminateProcess(...)         ; iterates ThreadListHead
            → PsTerminateThreadByPointer(...)
                 → KeTerminateThread(...) ; KE = scheduler primitive (KTHREAD only)
```

The `Ke*` tier is the microkernel — it speaks `_KPROCESS`/`_KTHREAD` only and never reaches into the executive fields beyond offset +0x440. The `Psp*` tier (internal process support) owns the lifetime, the active list, and `PspCidTable`. The `Ps*` tier is the public driver-facing API. The `Nt*` tier is the syscall surface. A common driver mistake is reaching into `Psp*` symbols via reverse-engineered offsets — those are not exported and not stable across builds. If `Ps*` doesn't expose what you need, use `ObReferenceObjectByHandle` to get the EPROCESS pointer, then read fields under `RtlGetVersion`-guarded offset tables.

---

## EX_FAST_REF Mechanics in Detail

The `EX_FAST_REF` type is one of the kernel's hottest-path optimizations. Conceptually it's a tagged pointer where the low bits cache up to 7 cheap references. The full state machine:

```c
struct _EX_FAST_REF {
    union {
        PVOID  Object;          // the canonical pointer (low bits are part of the count)
        ULONG_PTR RefCnt : 3;   // cached reference count, 0..7
        ULONG_PTR Value;        // raw 64-bit value for lock-free CMPXCHG
    };
};
```

### Fast-acquire path — `ExfReferenceFastReferenceCached`

1. Load `Value` atomically.
2. If `(Value & 7) == 0`, fall back: `ExAcquireRundownProtection` + `ObReferenceObject`.
3. Else: try `LOCK CMPXCHG` to decrement `(Value & 7)` by 1.
   - On success, return `(Object & ~0xF)` with one borrowed ref.
   - On failure (race), retry up to N times then fall back.

### Fast-release path — `ExfDereferenceFastReferenceCached`

It does the reverse: increment the cached count up to 7, and if at 7 it pushes the surplus reference to the real object header via `ObDereferenceObject`.

### Why it matters for EPROCESS.Token

`SeAccessCheck` is invoked thousands of times per second on a busy server — every file open, every handle duplicate, every named-pipe connection. Without the `EX_FAST_REF` cache, every check would do a `LOCK XADD` on the token's reference count, serializing all cores. With the cache, most checks hit the lock-free path. The trade-off: when you decode the pointer in a driver or debugger, you must mask the low 4 bits. On ARM64, you must additionally PAC-strip the upper bits.

```c
// Correct cross-arch EX_FAST_REF dereference helper:
PVOID ExFastRefGetObject(EX_FAST_REF ref) {
#if defined(_ARM64_)
    // strip PAC bits in the top byte
    ULONG_PTR raw = (ULONG_PTR)ref.Object;
    raw &= ~0xFULL;                                  // count bits
    raw &= 0x00FFFFFFFFFFFFFFULL;                    // PAC bits (top 8)
    return (PVOID)raw;
#else
    return (PVOID)((ULONG_PTR)ref.Object & ~0xFULL);
#endif
}
```

---

## _EPROCESS.Flags and Flags2/3/4 Bitfields

Three (sometimes four, depending on build) 32-bit flag words encode dozens of per-process booleans. Knowing them is what separates `!process` regulars from real driver authors. Selected bits, Win 11 23H2:

### EPROCESS.Flags (offset +0x46C)

```
bit 0   CreateReported
bit 1   NoDebugInherit
bit 2   ProcessExiting
bit 3   ProcessDelete
bit 4   ManageExecutableMemoryWrites
bit 5   VmDeleted
bit 6   OutswapEnabled
bit 7   Outswapped
bit 8   FailFastOnCommitFail
bit 9   Wow64VaSpace4Gb
bit 10  AddressSpaceInitialized       ; user-mode setup complete
bit 11  SetTimerResolution
bit 12  BreakOnTermination            ; critical process bit — kill = BUGCHECK 0xEF
bit 13  DeprioritizeViews
bit 14  WriteWatch
bit 15  ProcessInSession
bit 16  OverrideAddressSpace
bit 17  HasAddressSpace
bit 18  LaunchPrefetched
bit 19  Background
bit 20  VmTopDown
bit 21  ImageNotifyDone
bit 22  PdeUpdateNeeded
bit 23  VdmAllowed
bit 24  ProcessRundown
bit 25  ProcessInserted
bit 26  DefaultIoPriority
bit 27  ProcessSelfDelete             ; FileDispositionInformationEx delete-on-close
bit 28  SetTimerResolutionLink
```

### EPROCESS.Flags2 (offset +0x468)

```
bit 0   JobNotReallyActive
bit 1   AccountingFolded
bit 2   NewProcessReported
bit 3   ExitProcessReported
bit 4   ReportCommitChanges
bit 5   LastReportMemory
bit 6   ForceWakeCharge
bit 7   CrossSessionCreate
bit 8   NeedsHandleRundown
bit 9   RefTraceEnabled
bit 10  PicoCreated
bit 11  EmptyJobEvaluated
bit 12  DefaultPagePriority
bit 13  PrimaryTokenFrozen
bit 14  ProcessVerifierTarget
bit 15  RestrictSetThreadContext
bit 16  AffinityPermanent
bit 17  AffinityUpdateEnable
```

### EPROCESS.Flags3 (Win10+)

```
bit 0   Minimal                       ; minimal process (LXSS or memory compression)
bit 1   ReplacingPageRoot
bit 2   Crashed
bit 3   JobVadsAreTracked
bit 4   VadTrackingDisabled
bit 5   AuxiliaryProcess
bit 6   SubsystemProcess
bit 7   IndirectCpuSets
bit 8   RelinquishedCommit
bit 9   HighGraphicsPriority
bit 10  CommitFailLogged
bit 11  ReserveFailLogged
bit 12  SystemProcess                 ; PID 4
bit 13  HideImageBaseAddresses
bit 14  AddressPolicyFrozen
bit 15  ProcessFirstResume
bit 16  ForegroundExternal
bit 17  ForegroundSystem
bit 18  HighMemoryPriority
bit 19  EnableProcessSuspendResumeLogging
bit 20  EnableThreadSuspendResumeLogging
bit 21  SecurityDomainChanged
bit 22  SecurityFreezeComplete
bit 23  VmProcessorHost
bit 24  VmProcessorHostTransition
bit 25  AltSyscall
bit 26  TimerResolutionIgnore
bit 27  DisallowUserTerminate
```

Two operationally important bits: **BreakOnTermination** (Flags bit 12) is the "critical process" flag — kill the process and get `BUGCHECK_CRITICAL_PROCESS_DIED` (0xEF). **Minimal** (Flags3 bit 0) is set on processes created with `PROCESS_CREATE_FLAGS_MINIMAL` — they have no PEB, no NTDLL mapping, and no first-thread. WSL1's LXSS subsystem and the memory-compression worker use them.

---

## Worked Example: Kernel-Side PID Resolution

To make the abstraction concrete, here is the exact chain a driver follows to convert "PID 1234" into a usable PEPROCESS and ImageFileName, with the actual locks involved.

```
1. PsLookupProcessByProcessId(1234, &peProcess)
     → ExEnterCriticalRegionAndAcquireResourceShared(PspCidTableLock)
     → ExpLookupHandleTableEntry on PspCidTable  ; PID → EPROCESS slot
     → ObReferenceObject(peProcess)              ; bumps Object Header RefCnt
     → ExReleaseResourceLite + ExLeaveCriticalRegion
     → NTSTATUS = STATUS_SUCCESS

2. PsGetProcessImageFileName(peProcess)
     → returns &EPROCESS.ImageFileName[0] without copying
     ; CAUTION: pointer is valid only while RefCnt > 0 on peProcess

3. ObDereferenceObject(peProcess)
     → drops the reference taken in step 1
     → if RefCnt hits 0 and process is already torn down,
        ObpRemoveObjectRoutine eventually runs PspProcessDelete
```

The 15-byte `ImageFileName` is truncated — `notepad.exe` fits, `MsMpEng.exe` fits, `WindowsApplicationDriverServer.exe` is silently cut to `WindowsApplica`. For the full path, use `SeLocateProcessImageName` (kernel) or `QueryFullProcessImageNameW` from user-mode.

---

## Code in Practice — Variant B (Parent/Child Tree)

The first sample dumped a flat snapshot. This variant tracks parent-child relationships by joining `InheritedFromUniqueProcessId` against `UniqueProcessId` across the snapshot, then prints a tree. Useful for incident response: spotting `winword.exe` parented to something other than `explorer.exe` is a classic phishing signal.

```cpp
// cl /EHsc /std:c++17 ptree.cpp /link ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <map>
#include <vector>
#include <string>

#pragma comment(lib, "ntdll.lib")

typedef LONG (NTAPI* pNtQSI)(ULONG, PVOID, ULONG, PULONG);

struct ProcRow {
    DWORD pid;
    DWORD ppid;
    std::wstring image;
    LARGE_INTEGER ctime;
};

static void dump(const std::map<DWORD, std::vector<DWORD>>& kids,
                 const std::map<DWORD, ProcRow>& rows,
                 DWORD root, int depth) {
    auto it = rows.find(root);
    if (it == rows.end()) return;
    for (int i = 0; i < depth; ++i) wprintf(L"  ");
    wprintf(L"%lu  %s\n", it->second.pid,
            it->second.image.empty() ? L"<idle>" : it->second.image.c_str());
    auto kit = kids.find(root);
    if (kit == kids.end()) return;
    for (DWORD c : kit->second) dump(kids, rows, c, depth + 1);
}

int wmain(void) {
    auto fn = (pNtQSI)GetProcAddress(GetModuleHandleW(L"ntdll.dll"),
                                     "NtQuerySystemInformation");
    ULONG sz = 0x10000;
    PVOID buf = NULL;
    LONG s;
    do { free(buf); buf = malloc(sz); s = fn(5, buf, sz, &sz); }
    while (s == (LONG)0xC0000004);
    if (s < 0) return 1;

    std::map<DWORD, ProcRow> rows;
    std::map<DWORD, std::vector<DWORD>> kids;
    auto* spi = (PSYSTEM_PROCESS_INFORMATION)buf;
    for (;;) {
        ProcRow r;
        r.pid  = (DWORD)(ULONG_PTR)spi->UniqueProcessId;
        r.ppid = (DWORD)(ULONG_PTR)spi->InheritedFromUniqueProcessId;
        if (spi->ImageName.Buffer)
            r.image.assign(spi->ImageName.Buffer,
                           spi->ImageName.Length / sizeof(WCHAR));
        rows[r.pid] = r;
        kids[r.ppid].push_back(r.pid);
        if (!spi->NextEntryOffset) break;
        spi = (PSYSTEM_PROCESS_INFORMATION)((PUCHAR)spi + spi->NextEntryOffset);
    }
    free(buf);

    // Roots are PIDs whose PPID is missing from rows.
    for (auto& [pid, row] : rows)
        if (!rows.count(row.ppid))
            dump(kids, rows, pid, 0);

    return 0;
}
```

**What to look for**: (a) `winlogon.exe` should parent `userinit.exe` which parents `explorer.exe`; (b) every browser child (chrome, edge) appears under the browser launcher; (c) anything parented to `svchost.exe` with an unusual image name (PowerShell, mshta, regsvr32) is worth a closer look. The same join logic is what Sysmon, Velociraptor, KAPE, and Volatility's `pstree` plugin all do — they just consume different telemetry sources.

---

## Detection / EDR / Red-Team Angles

| Attack | Technique | Detection |
|---|---|---|
| **DKOM unlink** | Remove EPROCESS from `ActiveProcessLinks` | Cross-reference `PspCidTable` (brute-force PID space 0–65535 by step 4); pool-tag scan for `Proc` (0x636F7250 LE) |
| **Pool-tag scan** | Kernel pool blocks carry tag in header; scanning non-paged pool for `Proc` finds every EPROCESS regardless of list-linkage | Tooling: Volatility `psscan`, Rekall `pslist`, custom drivers using `MmGetPhysicalMemoryRangesEx` |
| **Token swap** | Overwrite `EPROCESS.Token` with System token — instant SYSTEM | Periodic `(EPROCESS, TokenId)` snapshots; alert on changes without `NtAdjustPrivilegesToken`/`NtAssignPrimaryToken` |
| **PPL demotion** | Write 0 to `Protection` byte | PatchGuard (BUGCHECK 0x109 `CRITICAL_STRUCTURE_CORRUPTION`); HVCI prevents write if page is RO by secure kernel |
| **ImageFileName spoof** | Rewrite 15-byte field to mimic benign process | Cross-validate with `SeLocateProcessImageName` or `SECTION_OBJECT_POINTERS` of primary image |
| **VAD hiding** | Unlink `VadRoot` AVL entries for malicious image | `!vad` cross-ref with `!process`; Volatility `ldrmodules` surfaces the contradiction |

---

## Pitfalls

1. **Hard-coded offsets**: the `Protection` byte at 0x6FA on RS5 is at 0x912 on 23H2. A driver shipping cached offsets bug-checks half its install base.
2. **PsGetProcessImageFileName truncation**: only 15 bytes. Anything longer is silently chopped — false negatives in name-based blocklists.
3. **Peb dereference without context**: `EPROCESS.Peb` is a user-mode VA. Reading it from a driver while the current CR3 belongs to another process gives garbage or `KMODE_EXCEPTION_NOT_HANDLED`. Use `KeStackAttachProcess`.
4. **ObjectTable race**: during `PspProcessDelete`, the handle table is being torn down. Iterating it without `ExAcquireRundownProtection` can read freed memory.
5. **Pico processes**: `Peb == NULL`, `Wow64Process == NULL`, `ImageFileName` set to `Pico`. Standard introspection helpers return surprising values.
6. **EX_FAST_REF and ARM64 PAC**: stripping only the low 4 bits is wrong on ARM64 — the upper 8 bits carry pointer-authentication. Use `XPACI` or the kernel's `KiStripPAC` helper.
7. **Cookie field at +0x538**: per-process random 32-bit value used by ProcessHeap-cookie protections. Reading it without the process attached can return 0 (uninitialized).

---

## Quick Revision Summary

- **_EPROCESS** = kernel's per-process structure, ~3000+ bytes, non-paged pool
- **_KPROCESS** = embedded at offset 0, microkernel view (CR3, thread list, scheduler)
- **ActiveProcessLinks** = circular doubly-linked list, anchor at `PsActiveProcessHead`
- **EX_FAST_REF** = lock-free cached refcount on Token pointer (mask low 4 bits; ARM64: also strip PAC)
- **Offsets drift** between builds — always resolve dynamically, never hard-code
- **API tiers**: Nt* (syscall) → Ps* (driver-safe, exported) → Psp* (internal) → Ke* (microkernel)
- **DKOM** = unlink from ActiveProcessLinks to hide; detect via PspCidTable, pool scan, VAD cross-ref
- **Token swap** = overwrite Token with SYSTEM's for instant LPE; detect via periodic snapshot
