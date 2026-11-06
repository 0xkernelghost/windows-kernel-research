# Lesson 08 — Pool Memory (Kernel Heap)

> **Module 4 — Memory Management**
> Understand kernel pool memory — NonPagedPool, PagedPool, NonPagedPoolNx, lookasides, `ExAllocatePool2`, pool tags, and special pool.

---

## 1. Pool Types

The kernel provides several pool types, each with different paging and execution properties:

| Pool | Pageable? | Executable? | Use Case |
|------|-----------|-------------|----------|
| `NonPagedPool` | No | (legacy) yes | code in DPC/ISR, IRPs |
| `NonPagedPoolNx` | No | No (NX) | default since Win 8 |
| `PagedPool` | Yes (can be paged out) | No | non-critical |
| `PagedPoolSession` | Yes, per-session | No | win32k, GDI/USER |
| `NonPagedPoolSession` | No, per-session | No | win32k |
| `Special Pool` | No | No | debug — every alloc has guard pages |

Non-paged pool is guaranteed resident at all IRQL levels. Paged pool can be paged out and must not be touched above APC_LEVEL. Session pool is per-logon-session, used by the windowing subsystem (`win32k.sys`).

---

## 2. `ExAllocatePool2` (Modern, Win 10 2004+)

The modern allocation API replaced legacy functions with a single flag-driven interface:

```c
// ExAllocatePool2 — modern pool allocation (Win 10 2004+)
PVOID buf = ExAllocatePool2(
    POOL_FLAG_NON_PAGED | POOL_FLAG_USE_QUOTA,  // flags: pool type + quota charging
    1024,        // bytes requested
    'MyTg');     // 4-byte ASCII tag (used by !poolused for attribution)
if (!buf) return STATUS_INSUFFICIENT_RESOURCES;  // always check — returns NULL on failure
// ... use buffer ...
ExFreePool(buf);    // or ExFreePoolWithTag(buf, 'MyTg') for tag-verified free
```

Flags include:

- `POOL_FLAG_PAGED` — allocate from paged pool.
- `POOL_FLAG_NON_PAGED` — allocate from non-paged pool (NX by default).
- `POOL_FLAG_NON_PAGED_EXECUTE` — rare; for executable kernel memory (restricted by HVCI).
- `POOL_FLAG_USE_QUOTA` — charge to current process's pool quota.
- `POOL_FLAG_RAISE_ON_FAILURE` — raise exception instead of returning NULL.

---

## 3. Legacy: `ExAllocatePoolWithTag` (Pre-Win 10 2004)

```c
// Legacy API — deprecated since Win 10 2004 but still binary-compatible
PVOID buf = ExAllocatePoolWithTag(NonPagedPool, 1024, 'MyTg');
```

Use is discouraged but still works. Modern WDK favors `ExAllocatePool2`. Internally the WDK marks it as deprecated and routes to `ExAllocatePoolWithTag` under the hood.

---

## 4. Pool Tags

The 4-byte ASCII tag helps you:

- **Identify allocations** in WinDbg (`!poolused`, `!pool`).
- **Find leaks** (allocation count by tag).
- **Forensics** (`Proc` tag = `_EPROCESS`, `Toke` = `_TOKEN`, etc.).

Common Microsoft tags:

| Tag | Object |
|-----|--------|
| `Proc` | `_EPROCESS` |
| `Thre` | `_ETHREAD` |
| `Toke` | `_TOKEN` |
| `File` | `_FILE_OBJECT` |
| `Mute` | `KMUTANT` |
| `Even` | `KEVENT` |
| `Vad` | VAD entry |

---

## 5. Lookaside Lists

For frequent fixed-size allocations, the kernel maintains lookaside lists per CPU. Allocating from a lookaside is lock-free (per-CPU SLIST):

```c
// Lookaside list — lock-free per-CPU slab for fixed-size allocations
LOOKASIDE_LIST_EX la;
ExInitializeLookasideListEx(
    &la,            // lookaside struct
    NULL, NULL,     // custom alloc/free (NULL = default pool)
    NonPagedPool,   // pool type for fallback
    0,              // flags
    sizeof(MY_STRUCT),  // fixed size of each entry
    'MyTg',         // pool tag
    0);             // max depth (0 = system default)

PVOID p = ExAllocateFromLookasideListEx(&la);   // O(1), no lock
ExFreeToLookasideListEx(&la, p);                // return to per-CPU slab
ExDeleteLookasideListEx(&la);                   // teardown
```

Internally many kernel objects use lookasides (`KEVENT`, `MDL`, `IRP`). The slab is an SLIST — interlocked push/pop with no spinlock, so allocation is safe at DISPATCH_LEVEL with near-zero contention.

---

## 6. Pool Quotas

Each process has pool quotas tracked in `EPROCESS.QuotaUsage[]` and `QuotaPeak[]`. With `POOL_FLAG_USE_QUOTA`, allocations charge:

- `Quota[0]` = NonPaged
- `Quota[1]` = Paged

Exceeding raises `STATUS_QUOTA_EXCEEDED`. Server-grade drivers always use the quota flag for client-driven allocations to prevent a single user-mode process from exhausting kernel pool for the entire system.

---

## 7. Special Pool

When debugging, you can route a tag's allocations to Special Pool — every allocation lives on its own page with a guard page after. Catches overflows immediately.

```
verifier.exe   ; configure Driver Verifier
```

Or runtime: `gflags.exe /i mydriver.sys +sls`.

---

## 8. Pool Corruption

Common kernel bugs:

- **Buffer overflow in pool** → corrupts adjacent allocation header → `BAD_POOL_HEADER` (BSOD `0x19`).
- **Use after free** → `BAD_POOL_CALLER` (`0xC2`) or harder-to-diagnose later corruption.
- **Double free** → caught by pool integrity → bug check.

Driver Verifier + Special Pool catches these in dev.

---

## 9. Pool Layout / Inspection

```
0: kd> !poolused           ; usage by tag
   Tag    Allocs   Frees   Diff   Bytes
   Proc       N       M      D    XXXKB
   ...

0: kd> !pool <addr>        ; details for an address
0: kd> !poolfind 'Proc'    ; find allocations by tag
0: kd> !pool <addr> 2      ; verbose
```

---

## 10. Pool Exhaustion

Common DoS / stability issue:

- Driver leaks → eventually NPP exhausted → BSOD.
- `nt!ExpAdjustPoolThreshold` adjusts.
- Pool exhaustion is a classic kernel DoS vector — a buggy IOCTL handler that allocates on each call without freeing can bring down the system.

---

## 11. `NonPagedPoolNx` (Win 8+)

Marks non-paged pool non-executable (NX). Forced default since Windows 8. Drivers needing executable kernel memory (e.g., for code patching) must explicitly use the legacy executable pool — increasingly restricted by HVCI.

On HVCI-enabled systems, `POOL_FLAG_NON_PAGED_EXECUTE` may simply fail — the hypervisor enforces W^X at the SLAT level, so kernel-mode code cannot allocate writable+executable memory.

---

## 12. Pool Internal Architecture

Internally pool is managed by `nt!ExpPoolXxx` over a layered architecture:

- **Lowest layer**: a set of pool descriptors (`_POOL_DESCRIPTOR`) — one per type per NUMA node, accessed via `PoolVector[POOL_TYPE]`. Each descriptor owns a list of free chunks bucketed by size, plus per-CPU lookasides.
- **Per-CPU layer**: the dynamic lookaside / per-processor pool (`PP_LOOKASIDE_LIST`). Every CPU has its own slab of frequently-sized allocations. A successful `ExAllocatePool2` first tries the local slab with no lock. Misses fall back to the global descriptor's lock (`KSPIN_LOCK`).
- **Segment Heap (Win 10 2004+)**: the kernel variant (`_HEAP_POOL_NODE`) replaced the legacy descriptors for most pool types — same Segment Heap mechanics (`_HEAP_SEG_CONTEXT`, LFH, VS) running in kernel mode, with pool tags carried as part of the per-block header so `!poolused` still works.

---

## 13. Special Pool — Guard Pages

Special Pool (enabled with Driver Verifier) bypasses every backend: each tagged allocation gets a dedicated 4 KB page from `_SPECIAL_POOL_BLOCKS`, surrounded by guard pages with `PTE.Valid=0`.

A linear overflow immediately faults into `MmAccessFault` → `KiBugCheckEx(DRIVER_PAGE_FAULT_BEYOND_END_OF_ALLOCATION, 0xCD)` rather than corrupting the next block silently.

The cost is that each allocation consumes a full page regardless of requested size, so Special Pool is only practical for one or two tags at a time (set via `verifier /flags 0x1 /driver mydriver.sys`).

---

## 14. Code in Practice — `big_pool.cpp`

User-mode can't allocate pool, but on Windows 10+ with admin rights you can read big pool (>= 4 KB) allocations via `NtQuerySystemInformation(SystemBigPoolInformation, ...)` — same data the `!poolused` extension consumes. The program below queries the big-pool table and prints the largest allocations grouped by 4-byte tag.

```cpp
// cl /W4 /EHsc big_pool.cpp
// Queries kernel big-pool table (>= 4 KB allocations) via NtQuerySystemInformation
// Requires admin / SeDebugPrivilege
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#pragma comment(lib, "ntdll.lib")

#define SystemBigPoolInformation 66       // information class for big-pool entries

typedef struct _SYSTEM_BIGPOOL_ENTRY {
    union {
        PVOID VirtualAddress;
        ULONG_PTR NonPaged : 1;           // low bit reused (pool addrs are 16-byte aligned)
    };
    ULONG_PTR SizeInBytes;                // allocation size
    union { UCHAR Tag[4]; ULONG TagUlong; };  // 4-byte ASCII pool tag
} SYSTEM_BIGPOOL_ENTRY;

typedef struct _SYSTEM_BIGPOOL_INFORMATION {
    ULONG Count;                          // number of entries
    SYSTEM_BIGPOOL_ENTRY AllocatedInfo[1]; // variable-length array
} SYSTEM_BIGPOOL_INFORMATION;

int main(void) {
    ULONG sz = 0x100000;                  // start with 1 MB buffer
    PVOID buf = NULL;
    NTSTATUS s;
    for (int i = 0; i < 4; i++) {         // retry with growing buffer
        buf = HeapAlloc(GetProcessHeap(), 0, sz);
        s = NtQuerySystemInformation(SystemBigPoolInformation, buf, sz, &sz);
        if (s == 0) break;                // success
        HeapFree(GetProcessHeap(), 0, buf);
        sz *= 2;                          // double buffer on STATUS_INFO_LENGTH_MISMATCH
    }
    if (s != 0) { printf("NtQuerySystemInformation: 0x%08lX\n", s); return 1; }

    SYSTEM_BIGPOOL_INFORMATION* info = (SYSTEM_BIGPOOL_INFORMATION*)buf;
    printf("BigPool entries: %lu\n", info->Count);
    for (ULONG i = 0; i < info->Count && i < 32; i++) {  // print first 32
        SYSTEM_BIGPOOL_ENTRY* e = &info->AllocatedInfo[i];
        printf("  tag=%c%c%c%c  size=%08zx  npool=%u\n",
               e->Tag[0] ? e->Tag[0] : '.', e->Tag[1] ? e->Tag[1] : '.',
               e->Tag[2] ? e->Tag[2] : '.', e->Tag[3] ? e->Tag[3] : '.',
               e->SizeInBytes, (unsigned)(e->NonPaged & 1));  // NonPaged flag from low bit
    }
    HeapFree(GetProcessHeap(), 0, buf);
    return 0;
}
```

The call requires the caller to be in the Administrators group (or have `SeDebugPrivilege`) — without it the call returns `STATUS_ACCESS_DENIED`. The low bit of `VirtualAddress` doubles as the `NonPaged` flag (pool addresses are always 16-byte aligned, so the low bit is reusable). For small (< 4 KB) allocations there is no public table, but `SystemPoolTagInformation` (class 22) returns aggregated counters per tag — Allocs, Frees, Used bytes — which is what `poolmon.exe` shows.

---

## 15. `_POOL_DESCRIPTOR` — Legacy Layout

```
_POOL_DESCRIPTOR                 // pre-Win 10 2004 backbone
+0x00  PoolType            : POOL_TYPE
+0x04  PagedLock           : KSPIN_LOCK
+0x10  PendingFrees        : SLIST_HEADER
+0x20  ThreadsProcessingDeferrals : LONG
+0x24  TotalBigPages       : ULONG
+0x28  PoolIndex           : UCHAR
+0x40  RunningAllocs       : SIZE_T
+0x48  RunningDeAllocs     : SIZE_T
+0x50  TotalBytes          : SIZE_T
+0x58  TotalPages          : SIZE_T
+0x60  ListHeads[512]      : LIST_ENTRY    // free chunks by 16-byte unit count
```

`ListHeads[N]` holds free chunks of size `N * 16` bytes. Free returns to `ListHeads[size/16]`; allocate scans the list, then borrows from a larger bucket if empty (splitting on the way out).

---

## 16. `_POOL_HEADER`

```
_POOL_HEADER                     // 16 bytes preceding every pool allocation
+0x00 PreviousSize         : USHORT  // size of previous chunk (in 16-byte units)
+0x02 PoolIndex            : UCHAR
+0x03 BlockSize            : UCHAR   // (high bits) + flags
+0x04 PoolType             : UCHAR
+0x05 (padding)
+0x06 AllocatorBackTraceIndex : USHORT
+0x08 PoolTag              : ULONG   // 4-byte ASCII tag
+0x0C ProcessBilled        : PEPROCESS  // if POOL_FLAG_USE_QUOTA
```

The 4-byte `PoolTag` is what `!poolused` reads to attribute allocations. Microsoft's convention: high bit set = paged pool, clear = non-paged. Reserved tags (uppercase first letter) are Microsoft's; drivers should use lowercase.

---

## 17. Segment Heap Pool (Win 10 2004+)

Beginning with 2004, `ExAllocatePool2` runs on a kernel-mode adaptation of Segment Heap. Each pool type has its own `_HEAP_SEG_CONTEXT`:

```
nt!ExpPoolBigEntriesTable        // big-pool tracking
nt!ExpPoolDescriptor             // legacy descriptor (still used)
nt!ExpSessionPoolDescriptor      // per-session pool
nt!ExpNonPagedPoolNxSegment      // Segment Heap context for NPP-NX
nt!ExpPagedPoolSegment           // Segment Heap context for PP
```

Allocation flow:

```
ExAllocatePool2(Flags, Size, Tag)
  ├─ classify by Size and PoolType
  ├─ if Size <= 0x1000:
  │   └─ RtlpHpLfhContextAllocate (kernel LFH)
  │       ├─ pick subsegment
  │       ├─ atomic bitmap claim
  │       └─ return + write tag header
  ├─ if 0x1000 < Size <= 0x10000:
  │   └─ RtlpHpVsContextAllocate (variable-size)
  │       ├─ AVL-tree free range lookup
  │       └─ split, write VS header
  └─ if Size > 0x10000 (big pool):
      └─ MmAllocatePoolMemory
          ├─ MiAllocatePoolMemoryFromBigPages
          └─ register in ExpPoolBigEntriesTable for !poolused
```

The kernel LFH inherits all the security props from user-mode Segment Heap: XOR-encoded headers, randomized bit-pick within subsegments, isolated metadata region. The `PoolTag` is preserved in a parallel per-block tag table (so the user data buffer itself doesn't contain the tag — overflow can't trivially fake a tag).

---

## 18. Pool Tag Conventions

| Tag Prefix | Owner |
|------------|-------|
| `Mm*` | Memory Manager (`Mmpf`, `MmSt`, `MmCa`) |
| `Ke*` | Kernel (`KeRb`, `KeST`) |
| `Ob*` | Object Manager (`Obtb`, `ObtL`) |
| `Ps*` | Process subsystem (`Proc`, `Thre`, `PsJb`) |
| `Se*` | Security (`Toke`, `SeLs`) |
| `Io*` | I/O Manager (`IoNm`, `Irp ` — note trailing space) |
| `Cc*` | Cache Manager (`CcSc`, `CcVa`) |
| `Tcp*` | TCP/IP (`TcpE`, `TcpC`) |
| `Ntfx` | NTFS (`NtfV`, `Ntff`) |
| `File` | `FILE_OBJECT` |
| `Mute`, `Even`, `Sema`, `Time`, `Toke` | Synchronization / Token primitives |

Drivers should pick a unique 4-char tag (often vendor short code) — `verifier.exe` flags untagged allocations as a quality issue.

---

## 19. Mm Call Graph — Pool Alloc Path

```
ExAllocatePool2(Flags, Size, Tag)
  └─ ExpAllocatePoolWithTagFromNode
      ├─ if POOL_FLAG_USE_QUOTA:
      │   └─ PsChargePoolQuota(Process, PoolType, Size)
      ├─ if Special Pool active for Tag:
      │   └─ MmAllocateSpecialPool
      │       ├─ MiReserveSystemPtes(1)
      │       ├─ MiAllocatePageForBoot(Color)
      │       ├─ map at the reserved VA
      │       └─ guard page after; PTE.Valid=0
      ├─ pick PoolDescriptor by NUMA node + type
      ├─ try per-CPU lookaside (PP_LOOKASIDE_LIST)
      ├─ on miss: acquire PoolDescriptor.PagedLock
      ├─ Segment Heap path or legacy ListHead path
      ├─ write _POOL_HEADER with Tag
      ├─ if POOL_FLAG_RAISE_ON_FAILURE and NULL:
      │   └─ ExRaiseStatus(STATUS_INSUFFICIENT_RESOURCES)
      └─ return buffer (skip header)
```

---

## 20. `MmProbeAndLockPages` from Pool

When a driver needs to do DMA from a pool buffer, it builds an MDL and locks the pages:

```c
// Build MDL for a pool buffer and lock its pages for DMA
PMDL mdl = IoAllocateMdl(buf, length, FALSE, FALSE, NULL);  // create MDL describing buf
if (!mdl) return STATUS_INSUFFICIENT_RESOURCES;

__try {
    MmProbeAndLockPages(mdl, KernelMode, IoWriteAccess);     // fault in + pin PFNs
} __except (EXCEPTION_EXECUTE_HANDLER) {
    IoFreeMdl(mdl);                                           // free MDL on probe failure
    return GetExceptionCode();
}

// mdl now has MDL_PAGES_LOCKED, PFNs are pinned.
// Pass to a bus driver, do DMA, then:
MmUnlockPages(mdl);                                          // unpin PFNs
IoFreeMdl(mdl);                                               // free the MDL
```

Pool allocations are by default not pageable for `NonPagedPool` (so `MmProbeAndLockPages` is redundant but harmless), but `PagedPool` allocations may not be resident — the probe forces faults to bring them in before the lock.

---

## 21. Detection — Pool Spray & Grooming

A common kernel exploit primitive is **pool spray**: allocate many objects of a controlled size to fill predictable pool holes. The Segment Heap kernel pool mitigates this by:

- Randomizing the bit-pick inside subsegments.
- Adding guard pages around large allocations (with Driver Verifier).
- Encoding `_POOL_HEADER.PoolTag` with a per-pool key.

Detection from kernel telemetry: ETW provider `Microsoft-Windows-Kernel-Memory` emits events for pool growth and high-watermark crossings. Sysmon Event ID 22 (DNS) and 25 (process tampering) sometimes correlate with pool exhaustion attacks. The `!poolused` extension run via `livekd` can be polled remotely to track tag growth over time.

---

## 22. Special Pool — Detailed Mechanism

Special Pool isolates each allocation onto its own page surrounded by guard pages. Enabled per-tag via Driver Verifier:

```
verifier /flags 0x1 /driver mydriver.sys
```

Or system-wide for all drivers:

```
verifier /flags 0x1 /all
```

With Special Pool active, every tagged allocation goes through `MmAllocateSpecialPool` which:

1. Reserves a 4 KB page in system VAS via `MiReserveSystemPtes`.
2. Reserves the next 4 KB page as a guard (`PTE.Valid=0`).
3. Allocates a physical page, maps it at the data slot, leaves the guard unmapped.
4. Writes the `_POOL_HEADER` at the data page's start, returns the offset to the caller.

On free, unmaps both pages and adds them to a "recently freed" list to catch use-after-free.

Linear overflows cross into the unmapped guard page, immediately triggering `KiBugCheckEx(DRIVER_PAGE_FAULT_BEYOND_END_OF_ALLOCATION, 0xCD, ...)`. The bugcheck includes the faulting driver, the address, and the tag — letting you pinpoint the corrupting code without further analysis.

---

## 23. Worked Example — Finding a Pool Leak

Symptom: NPP usage climbs continuously. Steps:

1. `poolmon.exe -p` to see tag-by-tag usage. Sort by Bytes.
2. Identify a tag growing without bound (e.g. `MyDr`).
3. `!poolused 0x4 'MyDr'` in WinDbg against a live kd session.
4. Cross-reference `MyDr` to a driver via `!for_each_module` searching the driver's data for the tag byte sequence.
5. Enable PoolTagging globally: `gflags /r +ptg`.
6. Restart suspect driver; run `!poolfind 'MyDr'` to enumerate live allocations.
7. Each allocation's call stack via `!heap -p -a` equivalent: `dt -r1 nt!_POOL_HEADER <addr>` gives `AllocatorBackTraceIndex`, then `!stacks_for_index` to print the stack.

The leaked allocator is the one whose count grew but whose frees didn't match — usually an IOCTL handler that allocates on entry without a matching free on error paths.

This procedure has caught countless production driver leaks; it's the primary tool for stability triage on Server SKUs.

---

## 24. IRQL Constraints

Pool allocation has IRQL restrictions:

| Pool Type | Max IRQL for Alloc | Max IRQL for Free |
|-----------|--------------------|-------------------|
| `NonPagedPool` | `DISPATCH_LEVEL` | `DISPATCH_LEVEL` |
| `NonPagedPoolNx` | `DISPATCH_LEVEL` | `DISPATCH_LEVEL` |
| `PagedPool` | `APC_LEVEL` | `APC_LEVEL` |
| `PagedPoolSession` | `APC_LEVEL` | `APC_LEVEL` |
| Lookaside (any) | `DISPATCH_LEVEL` | `DISPATCH_LEVEL` |

A DPC or ISR cannot touch paged memory — accessing `PagedPool` at `DPC_LEVEL` bug-checks with `IRQL_NOT_LESS_OR_EQUAL` (`0xA`). Drivers that need to defer pool work from DPC use `KeInitializeWorkItem` + `IoQueueWorkItem` to drop to `PASSIVE_LEVEL`.

---

## 25. Code in Practice — `poolmon_lite.cpp`

Combining `SystemPoolTagInformation` (class 22) with `SystemBigPoolInformation` (class 66) reproduces the `poolmon.exe` output — useful for embedded telemetry or as a sanity check that no third-party software hides the same data.

```cpp
// cl /W4 /EHsc poolmon_lite.cpp
// Queries per-tag pool counters via SystemPoolTagInformation (class 22)
// Reproduces poolmon.exe output — requires admin
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#pragma comment(lib, "ntdll.lib")

#define SystemPoolTagInformation 22       // per-tag aggregated counters

typedef struct _SYSTEM_POOLTAG {
    union { UCHAR Tag[4]; ULONG TagUlong; };  // 4-byte ASCII pool tag
    ULONG PagedAllocs;                         // total paged allocations
    ULONG PagedFrees;                          // total paged frees
    SIZE_T PagedUsed;                          // current paged bytes in use
    ULONG NonPagedAllocs;                      // total non-paged allocations
    ULONG NonPagedFrees;                       // total non-paged frees
    SIZE_T NonPagedUsed;                       // current non-paged bytes in use
} SYSTEM_POOLTAG;

typedef struct _SYSTEM_POOLTAG_INFORMATION {
    ULONG Count;                               // number of tag entries
    SYSTEM_POOLTAG TagInfo[1];                 // variable-length array
} SYSTEM_POOLTAG_INFORMATION;

int main(void) {
    ULONG sz = 0x400000;                       // 4 MB initial buffer
    PVOID buf = NULL;
    NTSTATUS s = STATUS_INFO_LENGTH_MISMATCH;
    while (s == STATUS_INFO_LENGTH_MISMATCH) { // retry loop for growing buffer
        if (buf) HeapFree(GetProcessHeap(), 0, buf);
        buf = HeapAlloc(GetProcessHeap(), 0, sz);
        s = NtQuerySystemInformation(SystemPoolTagInformation, buf, sz, &sz);
        sz *= 2;
    }
    if (s != 0) { printf("query: 0x%08lX\n", s); return 1; }

    SYSTEM_POOLTAG_INFORMATION* pti = (SYSTEM_POOLTAG_INFORMATION*)buf;
    printf("Tag    NP-Allocs  NP-Bytes      P-Allocs   P-Bytes\n");
    printf("----   ---------  ------------  ---------  ------------\n");

    // Top 20 by non-paged bytes
    for (ULONG i = 0; i < pti->Count && i < 20; i++) {
        SYSTEM_POOLTAG* t = &pti->TagInfo[i];
        printf("%c%c%c%c   %9lu  %12zu  %9lu  %12zu\n",
               t->Tag[0]?t->Tag[0]:'.', t->Tag[1]?t->Tag[1]:'.',
               t->Tag[2]?t->Tag[2]:'.', t->Tag[3]?t->Tag[3]:'.',
               t->NonPagedAllocs, t->NonPagedUsed,    // non-paged stats
               t->PagedAllocs, t->PagedUsed);          // paged stats
    }
    HeapFree(GetProcessHeap(), 0, buf);
    return 0;
}
```

The class-22 call enumerates all tags including those with zero current allocations (Microsoft sources mention this is intentional for diffing); typical output shows `MmSt` (Mm section tracking), `Toke` (tokens), `File` (file objects) and `Ntfx` (NTFS) at the top of the non-paged column on a busy system.

---

## 26. Version Differences

| Feature | Win 7 | Win 8.1 | Win 10 1607 | Win 10 2004 | Win 11 |
|---------|-------|---------|-------------|-------------|--------|
| `NonPagedPoolNx` | no | yes | yes | yes | yes |
| `ExAllocatePool2` | no | no | no | yes | yes |
| Segment Heap kernel pool | no | no | no | yes | yes |
| Per-session pool | yes | yes | yes | yes | yes |
| HVCI gating on executable pool | no | no | yes | yes | yes |
| Per-partition pool | no | no | no | yes (server) | yes |
| Pool tagging via verifier | yes | yes | yes | yes | yes |

`ExAllocatePool` (legacy, without `2`) is deprecated since 2004 but still supported for binary compatibility; the WDK marks it as deprecated and routes to `ExAllocatePoolWithTag` internally.

---

## 27. Pitfalls

1. **Tag too short.** `'AB'` produces tag `0x4241` then 2 zero bytes — looks like `AB..` in `!poolused`. Always use 4 ASCII chars.

2. **Forgetting `POOL_FLAG_USE_QUOTA`** lets one process exhaust pool for all. Server-grade drivers always use the quota flag for client-driven allocations.

3. **Calling `ExFreePool` on wrong pool type.** Pre-Win 10 2004 you could `ExFreePool` regardless of source; with Segment Heap pool, mismatched type triggers `BAD_POOL_CALLER` (`0xC2`).

4. **Pool over-allocation at DPC.** Allocating a huge buffer at `DPC_LEVEL` is allowed but the allocation can fail without paging in. Always check for NULL.

5. **Lookaside list with stale tags.** Re-using a lookaside list with a different tag than its initialization confuses `!poolused`.

6. **Allocating executable pool.** `POOL_FLAG_NON_PAGED_EXECUTE` is increasingly restricted by HVCI — on signed kernels this may simply fail.

7. **Forgetting to enable Driver Verifier with Special Pool flag.** Without `/flags 0x1` corruption is silent until catastrophic.

---

## 28. Bonus — WinDbg Commands for Pool Memory

```
0: kd> !poolused                          ; usage by tag (all tags)
0: kd> !poolused 0x4 'MyTg'              ; usage for specific tag
0: kd> !pool <addr>                       ; details for address in pool
0: kd> !pool <addr> 2                     ; verbose pool details
0: kd> !poolfind 'Proc'                   ; find all allocations with tag
0: kd> !poolval <addr>                    ; validate pool header
0: kd> dt nt!_POOL_HEADER <addr>          ; dump pool header
0: kd> dt nt!_POOL_DESCRIPTOR <addr>      ; dump pool descriptor
0: kd> !vm                                ; virtual memory summary (includes pool usage)
0: kd> !vm 1                              ; detailed VM including pool limits
0: kd> bp nt!ExAllocatePool2              ; break on any pool allocation
0: kd> bp nt!MmAllocateSpecialPool        ; break on special pool alloc
0: kd> bp nt!PsChargePoolQuota            ; break on quota charging
0: kd> !verifier                          ; Driver Verifier status
```

---

## 29. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | Pool types | NonPagedPool (always resident), PagedPool (can page), NonPagedPoolNx (NX default since Win 8), Session pools (win32k) |
| 2 | ExAllocatePool2 | Modern API (Win 10 2004+); flag-driven: POOL_FLAG_NON_PAGED, USE_QUOTA, RAISE_ON_FAILURE |
| 3 | Legacy API | ExAllocatePoolWithTag — deprecated but binary-compatible; WDK routes to ExAllocatePool2 |
| 4 | Pool tags | 4-byte ASCII tag; !poolused attribution; Proc=EPROCESS, Thre=ETHREAD, Toke=TOKEN, File=FILE_OBJECT |
| 5 | Lookaside lists | Per-CPU SLIST for fixed-size allocs; lock-free O(1); KEVENT/MDL/IRP use lookasides internally |
| 6 | Pool quotas | EPROCESS.QuotaUsage[0]=NPP, [1]=PP; POOL_FLAG_USE_QUOTA charges; exceed → STATUS_QUOTA_EXCEEDED |
| 7 | Special Pool | Guard page per alloc; catches overflow immediately; verifier /flags 0x1 /driver |
| 8 | Pool corruption | Overflow → BAD_POOL_HEADER (0x19); UAF → BAD_POOL_CALLER (0xC2); double-free → bugcheck |
| 9 | Inspection | !poolused, !pool, !poolfind, !pool <addr> 2 (verbose) |
| 10 | Pool exhaustion | NPP exhaustion → BSOD; ExpAdjustPoolThreshold; kernel DoS vector |
| 11 | NonPagedPoolNx | NX by default Win 8+; HVCI restricts executable pool; POOL_FLAG_NON_PAGED_EXECUTE rare |
| 12 | Internal architecture | _POOL_DESCRIPTOR per type per node; PP_LOOKASIDE_LIST per-CPU; Segment Heap kernel (2004+) |
| 13 | Special Pool guard | _SPECIAL_POOL_BLOCKS; PTE.Valid=0 guard; MmAccessFault → 0xCD bugcheck on overflow |
| 14 | big_pool.cpp | NtQuerySystemInformation(66) = big-pool table; admin/SeDebugPrivilege; low bit of VA = NonPaged flag |
| 15 | _POOL_DESCRIPTOR | Legacy backbone; ListHeads[512] by 16-byte units; PendingFrees SLIST; RunningAllocs/DeAllocs |
| 16 | _POOL_HEADER | 16 bytes; +0x08 PoolTag (4-byte ASCII); +0x0C ProcessBilled; high bit = paged convention |
| 17 | Segment Heap pool | Kernel LFH (<=4KB), VS (4-128KB), big (>128KB→VirtualAlloc); XOR headers, random bitmap, isolated metadata |
| 18 | Tag conventions | Mm*=MemMgr, Ke*=Kernel, Ob*=ObjMgr, Ps*=Process, Se*=Security, Io*=IO, Cc*=CacheMgr |
| 19 | Mm call graph | ExAllocatePool2 → ExpAllocatePoolWithTagFromNode → quota check → special pool → per-CPU → descriptor → write header |
| 20 | MmProbeAndLockPages | MDL + lock for DMA; NPP redundant but harmless; PP needs probe to fault-in pages |
| 21 | Detection | Pool spray mitigated by SH randomization + guard pages + encoded tags; ETW Microsoft-Windows-Kernel-Memory |
| 22 | Special Pool detail | MmAllocateSpecialPool: reserve 4KB data + 4KB guard; overflow → 0xCD; freed pages → "recently freed" list for UAF |
| 23 | Pool leak hunting | poolmon -p → !poolused → !poolfind → dt _POOL_HEADER → AllocatorBackTraceIndex → stack; IOCTL error paths |
| 24 | IRQL constraints | NPP: DISPATCH_LEVEL max; PP: APC_LEVEL max; PagedPool at DPC → IRQL_NOT_LESS_OR_EQUAL (0xA) |
| 25 | poolmon_lite.cpp | SystemPoolTagInformation(22) = per-tag counters; class-22 includes zero-alloc tags for diffing |
| 26 | Version differences | NonPagedPoolNx=Win8+; ExAllocatePool2+SegmentHeap=2004+; HVCI=1607+; per-partition=2004+ server |
| 27 | Pitfalls | 7: short tag, no quota flag, wrong pool type free, DPC overalloc, stale lookaside tag, exec pool HVCI, no verifier |

![Pool Architecture](assets/Lesson-08-pool-architecture.svg)

![Pool Exploitation & Detection](assets/Lesson-08-pool-exploitation-detection.svg)
