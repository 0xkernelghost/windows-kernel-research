# Lesson 04 — PFN Database & Working Sets

> **Module 4 — Memory Management**
> Know `_MMPFN`, the page state lists (Active, Standby, Modified, Free, Zeroed, Bad), the per-process working set, and the BalanceSetManager.

---

## 1. PFN Database

`nt!MmPfnDatabase` is a kernel-mode array — one `_MMPFN` entry per physical page in the system. With 64 GB RAM and 4 KB pages: 16M entries × ~30 bytes = ~480 MB just for the PFN database.

---

## 2. `_MMPFN` (Selected)

```
u1 (links via Flink/Blink)
u2 ShareCount, ReferenceCount
PteAddress : _MMPTE *  (PTE pointing to this page)
OriginalPte : _MMPTE  (saved copy for restore)
u3 PageLocation     ; 1=Zeroed, 2=Free, 3=StandbyZeroed, 4=Standby,
                   ; 5=Modified, 6=ModifiedNoWrite, 7=Bad, 8=Active
u4 PrototypePte / Modified bit / WriteInProgress
WorkingSetIndex
```

---

## 3. Page State Lists

Every physical page is on one list:

| State | Meaning |
|-------|---------|
| Active | in a working set, PTE.Valid=1 |
| Standby | "soft-free", contents preserved (second-chance cache) |
| Modified | dirty page; pending write-out |
| ModifiedNoWrite | modified but not pageable (AWE) |
| Free | free, contents NOT zeroed |
| Zeroed | free + already zeroed (for demand-zero) |
| Bad | hardware error, never reused |
| Transition | being moved between lists |

---

## 4. List Anchors

Lists are anchored in:

```
nt!MmZeroedPageListHead
nt!MmFreePageListHead
nt!MmStandbyPageListHead
nt!MmModifiedPageListHead
nt!MmBadPageListHead
```

---

## 5. Working Set

A working set is the set of physical pages currently mapped (PTE.Valid=1) for a process. Tracked in:

```
EPROCESS.Vm.WorkingSetSize
EPROCESS.Vm.MinimumWorkingSetSize / MaximumWorkingSetSize
```

The Working Set Manager (`KeBalanceSetManager`) periodically:

- Trims working sets that exceed quota.
- Ages pages (sweeps `PTE.Accessed` bit, like a clock algorithm).
- Pushes trimmed pages to Standby list (still recoverable cheaply).

Internally the per-process working set lives in `MMSUPPORT_FULL` (embedded in `EPROCESS.Vm`), which holds a hashed list (`Vm.WorkingSetList`) of `_MMWSLE` entries — one per resident page. Each WSLE is 8 bytes: a VPN in the high bits and a small set of flags (`Direct`, `LockedInWs`, `Hashed`, `Age`). The list is divided into a non-paged region (entries for pages that must stay resident — kernel stacks, lock pages, AWE) and an aging region scanned by `MiTrimAllSystemPagableMemory` / `MiAgeWorkingSet`. Aging is the classic clock algorithm: the manager walks WSLEs, reads each PTE's `Accessed` bit, and if 0 it bumps `Age`; if `Age` reaches `MmWorkingSetMaximumAge` (default 7) the page becomes a trim candidate.

The balance set manager (`KeBalanceSetManagerThread`, priority 16) runs every second by default, but its workload is actually performed by per-NUMA `MmWorkingSetManager` threads which wake on memory pressure signals (`MmLowMemoryThreshold`, `MmAvailablePages` falling under the watermarks). When a process is trimmed, `MiTrimWorkingSet` walks the WSL, picks victims by age, and for each victim sets `PTE.Valid=0` while writing the PFN onto the standby list (or modified list if `PTE.Dirty=1`). The page contents stay in physical RAM — so if the process touches the VA again before another consumer claims the PFN, `MmAccessFault` performs a soft fault: re-link the PFN out of standby, restore `Valid=1`, no I/O. This is what makes "minimum working set" different from "this much RAM is required": even after trim, soft-fault latency is measured in microseconds.

---

## 6. Modified Page Writer

A system thread asynchronously writes Modified pages out to:

- The page file (`pagefile.sys`) for private pages.
- The mapped file for file-backed pages.

Once written, page moves Modified → Standby.

---

## 7. In-Page Faults

When a page is needed:

- PFN sequence: prefer **Zeroed** for demand-zero (no work).
- Else **Free** (zero on demand).
- Else **Standby** (just re-validate PTE; cheap "soft" fault).
- Else **Modified** (only if must — usually we wait for it to drain).

---

## 8. APIs

| API | Use |
|-----|-----|
| `SetProcessWorkingSetSize(Ex)` | Constrain WS |
| `GetProcessWorkingSetSize(Ex)` | Read |
| `EmptyWorkingSet` | Trim everything |
| `QueryWorkingSet(Ex)` | List of resident pages (psapi) |
| `K32GetProcessMemoryInfo` | Counters |
| `NtQueryVirtualMemory(MemoryWorkingSetInformation)` | Native |
| `NtSetInformationProcess(ProcessWorkingSetWatch)` | Watch faults |

---

## 9. Inspecting

```
0: kd> !memusage
0: kd> !vm 1
0: kd> !pfn <PFN>
0: kd> dt nt!_MMSUPPORT_FULL <addr>
0: kd> !filecache
PS> Get-Process notepad | Select-Object WorkingSet, PrivateMemorySize
```

Sysinternals RAMMap is the GUI tool for the entire system: see Active/Standby/Modified per-process, per-file.

---

## 10. Practical Points

- **Cold-start thrashing:** on boot, every page is a fault → I/O bound. SuperFetch (Win 7+) prefetches likely pages.
- **Working set trim during memory pressure** can hurt latency-sensitive apps. Pin them with `MEM_LARGE_PAGES` or `SetProcessWorkingSetSizeEx`.
- **Forensics:** Standby list contains "free" pages that may still hold data. RAM dump tools recover content.

---

## 11. Code in Practice — `ws_trim.cpp`

`GetProcessWorkingSetSizeEx` and `SetProcessWorkingSetSizeEx` expose the min/max quotas that the balance set manager honors when trimming. Setting both to `(SIZE_T)-1` is a special idiom — it asks Mm to trim the current working set as aggressively as possible without changing the quota. The program below reads the current quota, allocates and touches a 32 MB private region to grow the WS, then calls the `-1, -1` form and re-reads, so you can watch the trim happen.

```cpp
// cl /W4 /EHsc ws_trim.cpp
#include <windows.h>
#include <psapi.h>
#include <stdio.h>
#pragma comment(lib, "psapi.lib")

static void show(const char* tag) {
    PROCESS_MEMORY_COUNTERS_EX pmc = { sizeof(pmc) };
    GetProcessMemoryInfo(GetCurrentProcess(),
                        (PROCESS_MEMORY_COUNTERS*)&pmc, sizeof(pmc));
    SIZE_T minWs = 0, maxWs = 0;
    DWORD flags = 0;
    GetProcessWorkingSetSizeEx(GetCurrentProcess(), &minWs, &maxWs, &flags);
    printf("[%s] WS=%zu KB  Private=%zu KB  min=%zu max=%zu flags=0x%lX\n",
           tag, pmc.WorkingSetSize / 1024,
           pmc.PrivateUsage / 1024, minWs, maxWs, flags);
}

int main(void) {
    show("start");

    const SIZE_T sz = 32 * 1024 * 1024;
    BYTE* p = (BYTE*)VirtualAlloc(NULL, sz, MEM_RESERVE | MEM_COMMIT,
                                  PAGE_READWRITE);
    for (SIZE_T i = 0; i < sz; i += 0x1000) p[i] = 1;   // fault each page
    show("after touch");

    SetProcessWorkingSetSizeEx(GetCurrentProcess(),
        (SIZE_T)-1, (SIZE_T)-1, QUOTA_LIMITS_HARDWS_MIN_DISABLE |
                                QUOTA_LIMITS_HARDWS_MAX_DISABLE);
    show("after -1,-1 trim");

    VirtualFree(p, 0, MEM_RELEASE);
    return 0;
}
```

Observe that `WorkingSetSize` jumps by ~32 MB after the loop (every 4 KB touch is a demand-zero soft fault adding a WSLE), then drops back near the start value after the trim — `PrivateUsage` does not drop, because commit accounting is independent of residency. Touching the region again after the trim re-pages it from the standby list (soft fault, no I/O); a second `GetProcessMemoryInfo` would show the WS climbing again.

---

## 12. `_MMPFN` — Full Layout

```
_MMPFN                            // ~30 bytes per physical page
+0x00 u1            : union {
                       LIST_ENTRY ListEntry;   // when on a page list
                       struct {
                           ULONG_PTR Flink;
                           ULONG_PTR Blink;
                       };
                       MMPTE Pte;              // when Active, original PTE
                     }
+0x10 PteAddress    : PMMPTE       // self-map address of owning PTE
+0x18 OriginalPte   : MMPTE        // saved PTE for restore on in-page
+0x20 u2            : union {
                       struct {
                           ULONG_PTR ShareCount : 16;  // # PTEs mapping this
                           ULONG_PTR PageLocation : 3; // see enum below
                           ULONG_PTR WriteInProgress: 1;
                           ULONG_PTR Modified     : 1;
                           ULONG_PTR ReadInProgress: 1;
                           ULONG_PTR CacheAttribute: 2;
                           ULONG_PTR Priority     : 3;
                           ULONG_PTR Rom          : 1;
                           ULONG_PTR InPageError  : 1;
                           ULONG_PTR KernelStack  : 1;
                           ULONG_PTR PrototypePte : 1;
                           ULONG_PTR PageColor    : 1;
                       } e1;
                     }
+0x24 ReferenceCount: USHORT       // bumped by MmProbeAndLockPages
+0x26 u3            : union { ... flags ... }
+0x28 WorkingSetIndex: USHORT       // index into owning WSL
+0x2A ... padding / OEM bits
```

**PageLocation enum values:**

| Value | Name | Meaning |
|-------|------|---------|
| 0 | ZeroedPageList | free + already zeroed |
| 1 | FreePageList | free, uninitialized |
| 2 | StandbyPageList | trim'd but still cached |
| 3 | ModifiedPageList | dirty, awaiting write-out |
| 4 | ModifiedNoWritePageList | dirty, not writeable (AWE) |
| 5 | BadPageList | hardware error; never reuse |
| 6 | ActiveAndValid | in working set, PTE.Valid=1 |
| 7 | TransitionPage | being moved between lists |

`MmPfnDatabase[PFN]` gives O(1) access to the metadata; the lock for state transitions is the global `MmPfnLock` (`KSPIN_LOCK` at `DPC_LEVEL`). Hot paths optimize by using lock-free per-NUMA-color sub-lists (the `MmFreePageListByColor` arrays).

---

## 13. Mm Call Graph — PFN Allocation

```
MiResolveDemandZeroFault
  └─ MiRemoveZeroPage(Color)            // fast: zero-list pop
      └─ if empty:
          MiRemoveAnyPage(Color)         // fall through to free list
            └─ MiZeroPhysicalPage(PFN)   // sync zero
              └─ KeZeroPages(VA, 4096)   // SSE2/AVX2 fast clear

MiResolveMappedFileFault
  └─ MiRemoveAnyPage(Color)
  └─ IoPageRead(FileObject, PFN, Offset) // paging I/O
      └─ FsRtl... → NtfsCommonRead

MiTrimWorkingSet
  └─ MiAgeWorkingSet                     // walk WSL, clear Accessed
  └─ for each victim:
      MiPutPageOnList(PFN, StandbyList)  // if PTE.Dirty=0
      MiPutPageOnList(PFN, ModifiedList) // if PTE.Dirty=1

MiModifiedPageWriter (system thread, priority 17)
  └─ MiGatherMappedPages → IoAsynchronousPageWrite → write to file
  └─ MiGatherPagefilePages → write to pagefile.sys
  └─ Once written: PFN → StandbyList
```

---

## 14. NUMA Coloring

Each PFN has a `PageColor` (low bits of physical address mod cache-line × num-banks). The free / zero lists are split per color so that allocations land in spread-out cache banks, avoiding pathological cache aliasing. With NUMA, lists are also split per node: `MmFreePageListByColor[NodeId][Color]`. `MiRemoveAnyPage(Color)` walks the node-local color first, then steals from neighbors only if local is empty.

This matters for high-throughput workloads — pinning a thread to a NUMA node ensures its private memory is allocated from that node's PFN sub-pool, keeping memory-controller traffic local. `VirtualAllocExNuma` and the `MEM_EXTENDED_PARAMETER` flavor `MemExtendedParameterNumaNode` are the API surface for biasing.

---

## 15. Working Set List (`_MMWSL`)

The per-process WSL is a hashed flat array of `_MMWSLE` entries embedded after the `_MMSUPPORT_FULL` block.

```
_MMWSL                            // header
+0x00 FirstFree           : ULONG
+0x04 FirstDynamic        : ULONG
+0x08 LastEntry           : ULONG
+0x0C NextSlot            : ULONG  // for round-robin aging
+0x10 Wsle                : PMMWSLE
+0x18 LowestPagableAddressSoFar : PVOID
+0x20 LastInitializedWsle : ULONG
+0x24 NextAgingSlot       : ULONG
+0x28 NumberOfCommittedPageTables : ULONG
+0x2C Quota              : ULONG
+0x30 NumberOfImageWaiters : ULONG
+0x34 VadBitmapHint       : ULONG
+0x38 HashTable           : PMMWSLE_HASH
```

```
_MMWSLE                           // 8 bytes
  ULONG_PTR VirtualPageNumber : 52   // VPN
  ULONG_PTR LockedInWs        : 1
  ULONG_PTR LockedInMemory    : 1
  ULONG_PTR Protection        : 5
  ULONG_PTR Hashed            : 1
  ULONG_PTR Direct            : 1
  ULONG_PTR Age               : 3
```

`Age` is the clock-algorithm counter: every aging pass that finds `PTE.Accessed=0` bumps `Age` by 1; if `Accessed=1`, `Age` resets to 0 and `Accessed` is cleared (the next sweep will see whether the page is touched again). When `Age == MmWorkingSetMaximumAge` (default 7), the WSLE becomes a trim victim.

`Direct` indexes a fast lookup from VPN to WSLE without hashing — only used for kernel-mapped pages. `Hashed=1` means the WSLE is also chained into the `HashTable` for O(1) lookup-by-VPN; large WSLs use the hash to avoid linear scans during page faults.

---

## 16. Balance Set Manager — Scheduler

`KeBalanceSetManager` (priority 16, system thread) wakes every second or on memory pressure events:

1. Read `MmAvailablePages`. If below `MmMinimumFreePages` (low memory threshold), enter aggressive trim mode.
2. Walk `nt!MmProcessList` (the system-wide list of `_MMSUPPORT_FULL` blocks).
3. For each process:
   - If `WorkingSetSize > MaximumWorkingSetSize` → schedule full trim.
   - Else age the working set (`MiAgeWorkingSet`).
4. On low memory:
   - Trim the modified page list (issue async writes to drain it to standby).
   - Trim system cache (`MmTrimSystemCache`).
   - Wake `MiZeroPageThread` if zero list is short.
   - Issue `KeSetEvent(&MmAvailablePagesEvent)` if pages crossed a threshold.

Modern Windows splits this work across per-NUMA `MmWorkingSetManager` threads to scale. Each one owns its local PFN sub-database and its share of `MmProcessList` ordered by NUMA affinity.

---

## 17. Standby List Cache Hierarchy

The standby list is itself subdivided by page priority (`u2.e1.Priority` 0-7). Sysinternals RAMMap shows this as the eight columns under "Standby":

| Priority | Name | Typical content |
|----------|------|----------------|
| 0 | Lowest | speculative SuperFetch pages, freely evictable |
| 1 | VeryLow | unused since Win 10 |
| 2 | Low | mapped file pages from finished I/O |
| 3 | BelowNormal | SuperFetch prefetch |
| 4 | Normal | most user pages |
| 5 | AboveNormal | (rare) |
| 6 | High | system-critical caches |
| 7 | SuperHigh | locked pages waiting drain |

When the kernel needs a free page, it first asks the lowest priority sub-list and only escalates if empty. `SetMemoryResourceNotification` lets user-mode subscribe to threshold-crossing events so apps can drop caches before the kernel forces a trim.

---

## 18. Modified Page Writer — Detailed

A dedicated system thread (`MiModifiedPageWriter`, priority 17) drains the modified list:

```
MiModifiedPageWriter
  loop:
    KeWaitForSingleObject(&MmModifiedPageWriterEvent)
    while (MmModifiedPageListHead.Total > MmModifiedPageMinimum):
        PFN = MmModifiedPageListHead.head
        if PFN.OriginalPte is file-backed:
            cluster = collect adjacent dirty pages from same file
            IoAsynchronousPageWrite(cluster, file, offset)
        else:
            slot = MiReserveSwapSlot(pagefile)
            IoAsynchronousPageWrite(PFN, pagefile, slot)
        on I/O completion:
            PFN.PageLocation = StandbyPageList
            relink onto standby tail
```

The writer batches I/O — clustered writes of up to 16 adjacent dirty pages reduce I/O count dramatically. Pagefile writes use the `MiPagingIoComplete` callback to relink the PFN.

---

## 19. Mm Call Graph — `MmProbeAndLockPages`

Drivers that need stable physical pages (DMA, hardware queues) call `MmProbeAndLockPages(Mdl, AccessMode, Operation)`:

```
MmProbeAndLockPages(Mdl, KernelMode, IoReadAccess)
  └─ for each VA in Mdl:
      probe via MmProbeForRead/Write           // raise on unmapped
      page fault if not resident               // calls MmAccessFault
      acquire PFN lock
      MmPfnDatabase[PFN].ReferenceCount++      // pins page
      MmPfnDatabase[PFN].LockedInWs = 1        // makes WSLE non-trimmable
      release PFN lock
  Mdl.MdlFlags |= MDL_PAGES_LOCKED
```

Once locked, `MmGetMdlVirtualAddress` / `MmGetMdlPfnArray` are valid for the lifetime of the lock; `MmUnlockPages` reverses it. Trying to `VirtualFree` a locked region returns `STATUS_PAGE_LOCKED`.

---

## 20. Version Differences

| Feature | Win 7 | Win 8 | Win 10 1607+ | Win 11 |
|---------|-------|-------|-------------|--------|
| SuperFetch / ReadyBoost | yes | yes | yes (renamed SysMain) | same |
| Compressed memory store | no | no | yes (MemCompression process) | yes |
| Standby cache splitting | 2 priorities | 4 | 8 | 8 |
| Per-NUMA WSM thread | no | yes | yes | yes + per-partition |
| EmptyWorkingSet retains zero list | yes | yes | yes | yes |
| Memory compression by default | N/A | N/A | enabled | enabled |

The MemCompression process (Win 10+) is a special user-mode container for compressed pages. Instead of writing modified anonymous pages to pagefile, the kernel hands them to MemCompression which xpress-compresses them in user-mode and keeps the result in its own working set. On reclaim, the compressed page is decompressed back. This trades CPU for I/O — beneficial on SSD-less or slow-storage systems.

---

## 21. Detection — RWX Scanning via WSL

A defender can enumerate every Active page in a target process via `NtQueryVirtualMemory(MemoryWorkingSetInformation)` and pair each PFN with its protection. Pages whose protection is `PAGE_EXECUTE_READWRITE` and whose VAD is `MEM_PRIVATE` are exactly the "shellcode in heap" pattern. The check is much faster than walking VADs because the WSL is a flat array and `MemoryWorkingSetExInformation` returns 8 bytes per resident page.

A stronger check uses `MmProbeAndLockPages` from a driver to lock the suspicious page, then reads its PFN's `OriginalPte` to confirm the page is private (not a shared section faking RWX). Sysmon's "Process Access" + "Image Load" events combined with periodic WS scans catch most manual-mapping techniques.

---

## 22. Code in Practice — `ws_watch.cpp`

`NtSetInformationProcess(ProcessWorkingSetWatch)` lets you receive a buffer of page-fault VA samples — one entry per fault — without instrumenting the target. Useful for measuring the working-set thrash on a given workload.

```cpp
// cl /W4 /EHsc ws_watch.cpp
#include <windows.h>
#include <winternl.h>
#include <psapi.h>
#include <stdio.h>
#pragma comment(lib, "ntdll.lib")
#pragma comment(lib, "psapi.lib")

typedef struct _PSAPI_WS_WATCH_INFORMATION_EX {
    PSAPI_WS_WATCH_INFORMATION BasicInfo;
    ULONG_PTR FaultingThreadId;
    ULONG_PTR Flags;
} PSAPI_WS_WATCH_INFORMATION_EX;

int main(void) {
    BOOL ok = InitializeProcessForWsWatch(GetCurrentProcess());
    if (!ok) { printf("init: %lu\n", GetLastError()); return 1; }

    // Generate some faults
    SIZE_T sz = 8 * 1024 * 1024;
    BYTE* p = (BYTE*)VirtualAlloc(NULL, sz, MEM_RESERVE | MEM_COMMIT,
                                  PAGE_READWRITE);
    for (SIZE_T i = 0; i < sz; i += 0x1000) p[i] = 0x55;

    PSAPI_WS_WATCH_INFORMATION_EX wsw[256];
    DWORD count = sizeof(wsw) / sizeof(wsw[0]);
    if (!GetWsChangesEx(GetCurrentProcess(),
                        (PSAPI_WS_WATCH_INFORMATION_EX*)wsw,
                        (PDWORD)&count)) {
        printf("GetWsChangesEx: %lu\n", GetLastError()); return 1;
    }
    for (DWORD i = 0; i < 8 && wsw[i].BasicInfo.FaultingPc; i++) {
        printf("fault PC=%p VA=%p thr=%llu\n",
               wsw[i].BasicInfo.FaultingPc,
               wsw[i].BasicInfo.FaultingVa,
               (ULONG64)wsw[i].FaultingThreadId);
    }
    VirtualFree(p, 0, MEM_RELEASE);
    return 0;
}
```

The watch buffer is per-process and bounded — Windows starts dropping samples once it fills up. Useful for "is my program faulting on my hot loop" diagnostics without ETW.

---

## 23. Pitfalls

1. **`EmptyWorkingSet` doesn't free physical RAM.** It just demotes Active pages to Standby. RAM stays consumed unless another consumer claims it.

2. **Standby contains old data.** A forensics tool that reads physical RAM finds chunks of previous processes' memory on the standby list. Sensitive data should be `RtlSecureZeroMemory`'d before free.

3. **`SetProcessWorkingSetSizeEx` MIN is a hint.** The kernel will not respect MIN under severe memory pressure unless `QUOTA_LIMITS_HARDWS_MIN_ENABLE` is set.

4. **`VirtualLock` doesn't pin against trim.** It guarantees the page is resident for the moment but not against `MiUnlockUserPages` during trim. `MmProbeAndLockPages` from a driver is the real pin.

5. **Pageable kernel code can't be called at `DPC_LEVEL`.** Touching a paged-out kernel VA from DPC raises `IRQL_NOT_LESS_OR_EQUAL` (bug check 0xA).

6. **Modified page writer can stall.** If the pagefile is on a slow disk, the modified list grows; balance set manager throttles new private allocations with `STATUS_COMMITMENT_LIMIT`.

7. **Compressed memory leaks if the worker process crashes.** Rare, but MemCompression death corrupts WS reclaim until restart.

---

## 24. FAQ

**Q: How does Working Set Manager know which pages to age first?**

A: It maintains `_MMSUPPORT_FULL.NextAgingSlot` — a round-robin cursor through the WSL. Each invocation processes a fixed slice (default 64 pages) so the work is bounded. The cursor wraps; over many invocations every WSLE gets sampled.

**Q: What's the difference between Standby and Modified?**

A: Standby pages are clean — either never written since reading from file, or the dirty version has already been written out. They can be reclaimed instantly. Modified pages still need a write to backing store before they're safe to reuse.

**Q: Can I force a specific page into the standby list?**

A: Indirectly — `VirtualUnlock` decrements the lock count and lets the trim path reach it; `EmptyWorkingSet` on the whole process is the blunt hammer. There's no public API to demote one VA.

**Q: Why is `WorkingSetSize` sometimes smaller than `PrivateWorkingSetSize`?**

A: `WorkingSetSize` counts resident pages including shared (DLLs); `PrivateWorkingSetSize` counts only pages this process owns alone. Two equally-sized processes sharing a DLL have a single physical copy that's "private to neither", so the shared portion gets accounted differently in performance counters.

**Q: How does `SetProcessWorkingSetSizeEx(-1, -1)` differ from `EmptyWorkingSet`?**

A: `EmptyWorkingSet` (in PSAPI) sets both min and max to -1 then resets — it's a one-shot trim. `SetProcessWorkingSetSizeEx(-1, -1)` is the underlying call; passing `(SIZE_T)-1` is the documented sentinel for "trim now, don't change the quota".

**Q: Does memory compression interfere with `MmProbeAndLockPages`?**

A: Yes, indirectly. A compressed page lives in MemCompression's working set, not in the calling process's. `MmProbeAndLockPages` page-faults the original VA, which triggers decompression back to a regular PFN before the lock — adding latency but otherwise transparent.

**Q: Why does `MmGetPhysicalAddress` return zero for some valid VAs?**

A: The VA may be valid (VAD says committed) but the PTE may be software (page never touched). Without `MmProbeAndLockPages` first, `MmGetPhysicalAddress` returns 0 because there is no PFN yet. Always probe-and-lock before treating a VA as DMA-able.

**Q: What happens to the working set during fast user switching?**

A: The departing session's processes get an aggressive `MiTrimAllSystemPagableMemory` pass, demoting most Active pages to Standby. The incoming session expects fresh free memory; its first touches are soft faults that re-promote pages from standby. RAM contention shows as high disk I/O for a few seconds.

---

## 25. Detection — Page Priority Manipulation

The `_MMPFN.u2.e1.Priority` field controls standby-list placement. Setting a private allocation's priority to 0 forces eviction first, useful for caches that want to be "free RAM" rather than persistent. The API is `SetProcessInformation(ProcessPagePriority, ...)` (process-wide) or `SetThreadInformation(ThreadPagePriority, ...)` (per-thread).

Conversely, malware sometimes sets priority to 7 (SuperHigh) to keep its in-memory payload from being evicted under pressure — a defender can detect this anomaly by reading `MemoryWorkingSetExInformation` and flagging any private RWX page with `Priority >= 6`.

---

## 26. Memory Compression Details

MemCompression is a special process (PID typically 3-4 on a booted system) acting as the storage backend for compressed anonymous pages. Its working set holds compressed buffers indexed by a 64-bit handle (`_MI_COMPRESSION_TRACK`). When the kernel decides a modified anonymous page should be compressed instead of paged out:

1. `MiCompressPage(PFN)` is called.
2. The page contents are queued onto `MiCompressionWorkQueue`.
3. A MemCompression worker thread dequeues, calls `RtlCompressBuffer(COMPRESSION_FORMAT_XPRESS_HUFF, ...)`.
4. The compressed bytes (typically 1-2 KB for a 4 KB page) are stored in the worker's heap.
5. The original PFN is released back to the free list.
6. The originating per-process PTE is rewritten as a "compressed" software PTE encoding the compression handle.

On reclaim, the reverse: the PTE is decoded, MemCompression is asked to decompress the handle into a fresh PFN, then the PTE is rewritten valid. This trades ~10 µs of CPU per page for 0 disk I/O.

Compression is enabled by default; disable with `Disable-MMAgent -MemoryCompression` (PowerShell). Observable via Task Manager → Performance → Memory → "In use (Compressed)".

---

## 27. Version Differences (Continued)

| Behavior | Win 7 | Win 10 1607 | Win 11 |
|----------|-------|------------|--------|
| Default WS quota | 50/345 MB | unlimited by default | unlimited |
| Modified writer threads | 1 | per-NUMA | per-NUMA + per-partition |
| Page priority levels | 0-7 | 0-7 | 0-7 |
| Compressed memory store | no | yes | yes |
| EmptyWorkingSet returns synchronous | yes | yes | yes |

---

## 28. Bonus — WinDbg Commands for PFN & Working Sets

```
0: kd> !pfn <PFN>                          ; full PFN database entry
0: kd> !memusage                           ; system-wide page counts by state
0: kd> !vm 1                               ; virtual memory summary
0: kd> !filecache                          ; standby cache stats
0: kd> dt nt!_MMPFN                        ; PFN structure layout
0: kd> dt nt!_MMPFN <addr>                 ; specific PFN entry
0: kd> dq nt!MmPfnDatabase L1             ; PFN database base address
0: kd> dq nt!MmZeroedPageListHead L4       ; zero list head
0: kd> dq nt!MmFreePageListHead L4         ; free list head
0: kd> dq nt!MmStandbyPageListHead L4      ; standby list head
0: kd> dq nt!MmModifiedPageListHead L4     ; modified list head
0: kd> dt nt!_MMSUPPORT_FULL @$proc+<Vm_offset> ; per-process WS info
0: kd> dt nt!_MMWSL                        ; working set list header
0: kd> dt nt!_MMWSLE                       ; working set list entry
0: kd> !wsle <EPROCESS>                    ; dump WSLEs for a process
0: kd> bp nt!MiTrimWorkingSet              ; break on trim
0: kd> bp nt!MiAgeWorkingSet               ; break on aging
0: kd> bp nt!MiModifiedPageWriter          ; break on modified writer
0: kd> bp nt!MmProbeAndLockPages           ; break on page locking
0: kd> !process 0 0                        ; all processes with WS sizes
```

---

## 29. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | PFN Database | `nt!MmPfnDatabase` — one `_MMPFN` per physical page; 64 GB = ~480 MB DB |
| 2 | _MMPFN selected | u1 links, u2 ShareCount/PageLocation, PteAddress, OriginalPte, WorkingSetIndex |
| 3 | Page state lists | Active, Standby, Modified, ModifiedNoWrite, Free, Zeroed, Bad, Transition |
| 4 | List anchors | MmZeroedPageListHead, MmFreePageListHead, MmStandbyPageListHead, MmModifiedPageListHead |
| 5 | Working set | PTE.Valid=1 pages for a process; EPROCESS.Vm.WorkingSetSize; clock-aging algorithm |
| 6 | Modified page writer | Async writes Modified → pagefile/file → Standby; MiModifiedPageWriter priority 17 |
| 7 | In-page preference | Zeroed → Free → Standby (soft fault) → Modified (last resort) |
| 8 | APIs | SetProcessWorkingSetSizeEx, EmptyWorkingSet, QueryWorkingSetEx, K32GetProcessMemoryInfo |
| 9 | Inspecting | !memusage, !vm 1, !pfn, dt _MMSUPPORT_FULL, RAMMap |
| 10 | Practical | SuperFetch prefetch; pin with MEM_LARGE_PAGES; forensics: standby = old data |
| 11 | ws_trim.cpp | Alloc 32 MB → touch → trim via (-1,-1) → WS drops, commit stays |
| 12 | _MMPFN full layout | +0x00 u1 links, +0x10 PteAddress, +0x18 OriginalPte, +0x20 u2 flags, +0x24 RefCount |
| 13 | Mm call graph (alloc) | MiRemoveZeroPage → MiRemoveAnyPage → MiZeroPhysicalPage → KeZeroPages |
| 14 | NUMA coloring | Per-node/per-color free lists; VirtualAllocExNuma; local allocation preferred |
| 15 | _MMWSL + _MMWSLE | WSL header + 8-byte entries: VPN(52), Age(3), LockedInWs, Hashed, Direct |
| 16 | Balance set manager | Priority 16; per-NUMA threads; MmAvailablePages watermarks; aggressive trim on low mem |
| 17 | Standby priorities | 0-7 sub-lists; lowest evicted first; RAMMap shows 8 columns |
| 18 | Modified writer detail | Batched 16-page cluster writes; MiPagingIoComplete → Standby relink |
| 19 | MmProbeAndLockPages | ReferenceCount++; LockedInWs=1; MDL_PAGES_LOCKED; VirtualFree → STATUS_PAGE_LOCKED |
| 20 | Version differences | Win10: MemCompression, 8 standby priorities, per-NUMA WSM, SysMain rename |
| 21 | RWX via WSL | MemoryWorkingSetExInformation scan; private RWX = shellcode; driver PFN confirm |
| 22 | ws_watch.cpp | InitializeProcessForWsWatch → GetWsChangesEx → fault PC/VA/thread samples |
| 23 | Pitfalls | 7: EmptyWS ≠ free RAM, standby = old data, VirtualLock ≠ pin, DPC + paged = 0xA |
| 24 | FAQ | 8: aging cursor, Standby vs Modified, compression + ProbeAndLock, fast user switch |
| 25 | Priority manipulation | SetProcessInformation(ProcessPagePriority); malware Priority=7 detection |
| 26 | Memory compression | MemCompression process; XPRESS_HUFF; ~10 µs CPU vs 0 I/O; compressed PTE encoding |
| 27 | Version continued | WS quota unlimited (Win10+); per-NUMA+partition writers; compression default on |

![Working Set & Page Frames](assets/Lesson-04-working-set-page-frames.svg)

![PFN State Machine](assets/Lesson-04-pfn-state-machine.svg)

![Working Set Detection](assets/Lesson-04-working-set-detection.svg)
