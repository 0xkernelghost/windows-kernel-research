# Lesson 06 — Heap Manager (NTHeap, LFH, Segment Heap)

> **Module 4 — Memory Management**
> Know the three heap implementations (NTHeap, LFH, Segment Heap), when each is used, the per-process heaps in the PEB, debug heap, and heap-relevant security features.

---

## 1. Heaps in a Windows Process

Every process has a **default heap** (`PEB.ProcessHeap`) plus optional additional heaps (`PEB.ProcessHeaps[]`, `NumberOfHeaps`).

The default heap is created during process initialization by `RtlCreateHeap` called from `LdrpInitializeProcess`. Additional heaps are created explicitly via `HeapCreate`. The `PEB.ProcessHeaps` array holds pointers to every heap handle in the process; `PEB.NumberOfHeaps` is the current count and `PEB.MaximumNumberOfHeaps` defines the cap (1024 on Win 10+, 512 on Win 7).

---

## 2. HeapAlloc etc.

```c
HANDLE h = HeapCreate(0, initialSize, maxSize);
PVOID p = HeapAlloc(h, HEAP_ZERO_MEMORY, 1024);
HeapFree(h, 0, p);
HeapDestroy(h);

PVOID p2 = HeapAlloc(GetProcessHeap(), 0, 1024);   // default
```

Internally, `HeapAlloc` is `kernel32` → `kernelbase` → `ntdll!RtlAllocateHeap`.

---

## 3. Implementations

### 3a. NTHeap (Legacy)

Original NT heap. Uses linked lists of free chunks per "bucket" + lookaside lists for small sizes. Vulnerable to classic exploitation (free-list manipulation, write-where-what primitives).

### 3b. Low-Fragmentation Heap (LFH) — Win XP SP2+

Activated automatically when patterns suggest small allocations. Uses per-bucket subsegments to reduce fragmentation. More secure (encoded headers, integrity checks).

### 3c. Segment Heap (SH) — Win 10 1809+

Modern, default for many processes (UWP, Edge, calculator). Inspired by tcmalloc/jemalloc:

- **Variable-size buckets:** Variable (<= 64KB), LFH (sub-buckets per size class), Backend (large > 64KB).
- **Per-thread caching** → no global lock for many ops.
- **Better fragmentation, better security** (Type Isolation, Guard pages on metadata).

To enable for a specific EXE: front-end heap setting via `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\<exe>\FrontEndHeapDebugOptions`.

The Segment Heap structures every allocation under a `_HEAP_SEG_CONTEXT` that owns a tree of 1 MB segments carved out of `VirtualAlloc`'d 64 MB reserve descriptors. Each segment is split into 16 KB pages (heap pages, not MMU pages) tracked by a `_HEAP_PAGE_RANGE_DESCRIPTOR` array. Allocations route through one of four backends based on size:

- **VS (Variable Size) backend** — blocks ≤ 16 KB that don't fit a fixed LFH bucket
- **LFH front-end** (`_HEAP_LFH_CONTEXT`) — small fixed-size hot classes
- **Large backend** — >128 KB (direct `VirtualAlloc`)
- **Bin (block) backend** — in between

The LFH inside Segment Heap is structurally different from NTHeap's LFH — it uses `_HEAP_LFH_BUCKET` arrays of `_HEAP_LFH_SUBSEGMENT`, where each subsegment is bit-mapped and randomly-indexed to defeat heap-feng-shui.

Security-wise, Segment Heap stores almost no metadata adjacent to user data: VS block headers are 16 bytes with an XOR-encoded `_HEAP_VS_CHUNK_HEADER`, and the LFH subsegment metadata lives in a separate header region with a one-way mapping to the data region. A linear overflow no longer corrupts the next chunk's free-list pointer directly; the attacker must guess the encoding key and survive the integrity check on free. This is why modern heap exploits target type confusion through shared lookaside lists or chase pointers in adjacent C++ vtables, rather than the classical "unsafe unlink".

---

## 4. API Surface

| API | Use |
|-----|-----|
| `HeapCreate` | New heap |
| `HeapAlloc` / `HeapFree` / `HeapReAlloc` | Allocate / free |
| `HeapValidate` | Integrity check |
| `HeapWalk` | Iterate (locks the heap) |
| `HeapSize` | Size of allocation |
| `GetProcessHeap` | Default |
| `GetProcessHeaps` | All heaps |
| `HeapSetInformation` | Tune (LFH, terminate-on-corruption) |
| `RtlAllocateHeap` etc. | Native equivalents (in ntdll) |

---

## 5. Debug Heap

When a debugger attaches, the heap may become the **debug heap** (full guard checks). Controlled by `_NT_HEAP_FLAGS` env var or `gflags.exe`.

`gflags.exe` provides:

- **PageHeap** — every allocation has a guard page after; immediate detect of overflow.
- **FullPageHeap** — even more aggressive.
- **Heap Tagging** — track allocator/caller per allocation.

```
gflags /p /enable myapp.exe /full
```

Use during dev to catch heap corruption early. Slow.

---

## 6. Heap Exploitation Primitives (Historical)

- **Heap overflow** → corrupt next chunk header → arbitrary write.
- **Use-after-free** → reallocate same chunk with different type → type confusion.
- **Heap spray** → fill heap with controlled data, then overflow into it.
- **Free-list manipulation** → corrupt free chunk's links → write-where-what.

LFH and Segment Heap mitigate many of these (encoded metadata, integrity checks).

---

## 7. Security Features

- **Heap Termination on Corruption** (`HeapEnableTerminationOnCorruption`): process terminated immediately on detected heap corruption. Default for new processes since Vista.
- **Encoded forward links** (LFH).
- **Random heap base** (ASLR).
- **Guard pages** at heap segment boundaries.

---

## 8. Per-Thread Allocators

Modern programs often use custom allocators:

- **mimalloc** (Microsoft) — fast, low-fragmentation.
- **tcmalloc** (Google).
- **jemalloc** (FreeBSD/Facebook).

These typically wrap `VirtualAlloc` directly, bypassing the OS heap.

---

## 9. Inspecting

```
0:000> !heap -s
LFH Key                   : 0x12345678abcdef00
Termination on corruption : ENABLED
        Heap     Flags   Reserv  Commit  Virt   Free  List   UCR  Virt  Lock  Fast 
                                  (k)     (k)    (k)   (k) length      blocks cont. heap 
-------------------------------------------------------------------------------------
00000211`12340000 00000002    1024    220    1024    33     5    1    0      0      0  
...

0:000> !heap -h 0x00000211`12340000          ; details for one heap
0:000> !heap -p -a <addr>                    ; tracking pageheap
```

User-mode: HeapAlloc-tracker with rohitab API Monitor or similar.

---

## 10. Practical Implications

- **For dev:** enable PageHeap on suspect process to catch overflows early.
- **For RE:** heap layout analysis with WinDbg `!heap` is standard.
- **For exploitation research:** understand which heap your target uses (NTHeap vs LFH vs Segment) — exploitation differs.

---

## 11. Code in Practice — `heap_walk.cpp`

`HeapCreate` with `HEAP_GENERATE_EXCEPTIONS` makes allocation failures raise `STATUS_NO_MEMORY` instead of returning `NULL` — useful for error-handling code that prefers SEH. The sample creates a dedicated heap, performs a few allocations, then enumerates every block on the heap with `HeapWalk` so you can see committed regions, free chunks and individual user allocations side by side.

```cpp
// cl /W4 /EHa heap_walk.cpp
#include <windows.h>
#include <stdio.h>

int main(void) {
    HANDLE h = HeapCreate(HEAP_GENERATE_EXCEPTIONS, 0x10000, 0);
    if (!h) { printf("HeapCreate: %lu\n", GetLastError()); return 1; }

    void* a = HeapAlloc(h, HEAP_ZERO_MEMORY, 128);
    void* b = HeapAlloc(h, 0,                4096);
    void* c = HeapAlloc(h, HEAP_ZERO_MEMORY, 64 * 1024);
    HeapFree(h, 0, b);                          // create a free hole

    PROCESS_HEAP_ENTRY e = { 0 };
    if (!HeapLock(h)) { printf("HeapLock: %lu\n", GetLastError()); return 1; }
    while (HeapWalk(h, &e)) {
        const char* what =
            (e.wFlags & PROCESS_HEAP_REGION)        ? "REGION " :
            (e.wFlags & PROCESS_HEAP_UNCOMMITTED_RANGE) ? "UNCOMM " :
            (e.wFlags & PROCESS_HEAP_ENTRY_BUSY)    ? "BUSY   " :
            "FREE   ";
        printf("%s %p  size=%08lx  ovh=%u\n",
               what, e.lpData, e.cbData, e.cbOverhead);
    }
    HeapUnlock(h);

    HeapFree(h, 0, a);
    HeapFree(h, 0, c);
    HeapDestroy(h);
    return 0;
}
```

Observe how `HeapWalk` reports each segment as a `PROCESS_HEAP_REGION` header followed by an interleaving of `BUSY` allocations and `FREE` chunks; `cbOverhead` is the per-block header the allocator hides from the caller (typically 16 bytes on Segment Heap, 24 on NTHeap). The 64 KB allocation crosses into the large/backend path and shows up as its own region. Note that `HeapWalk` requires `HeapLock` for a stable snapshot — without it, other threads can mutate the heap mid-walk and `HeapWalk` returns `ERROR_NO_MORE_ITEMS` early.

---

## 12. `_HEAP` (NTHeap Layout)

The legacy NT heap is rooted at `_HEAP` — the handle returned from `HeapCreate` is a pointer to this structure.

```
_HEAP                                  // 0x2C0 bytes on x64
+0x000 Segment           : _HEAP_SEGMENT  // embedded first segment
+0x070 Entry             : _HEAP_ENTRY    // sentinel
+0x080 SegmentSignature  : ULONG       // 'HH02' (=0x48484802)
+0x084 SegmentFlags      : ULONG
+0x088 SegmentListEntry  : LIST_ENTRY
+0x098 Heap              : PHEAP        // back-pointer
+0x0A0 BaseAddress       : PVOID
+0x0A8 NumberOfPages     : ULONG
+0x0B0 FirstEntry        : PHEAP_ENTRY
+0x0B8 LastValidEntry    : PHEAP_ENTRY
+0x0C0 NumberOfUnCommittedPages : ULONG
+0x0C4 NumberOfUnCommittedRanges : ULONG
+0x0C8 SegmentAllocatorBackTraceIndex : USHORT
+0x0D0 UCRSegmentList    : LIST_ENTRY
+0x0E0 Flags             : ULONG       // HEAP_GROWABLE, HEAP_NO_SERIALIZE, ...
+0x0E4 ForceFlags        : ULONG
+0x0E8 CompatibilityFlags : ULONG
+0x0EC EncodeFlagMask    : ULONG       // header-encoding key
+0x0F0 Encoding          : _HEAP_ENTRY // XOR key for chunk headers
+0x100 Interceptor       : ULONG
+0x104 VirtualMemoryThreshold : ULONG  // boundary to backend path
+0x108 Signature         : ULONG       // 0xEEFFEEFF (heap magic)
+0x110 SegmentReserve    : SIZE_T
+0x118 SegmentCommit     : SIZE_T
+0x120 DeCommitFreeBlockThreshold : SIZE_T
+0x128 DeCommitTotalFreeThreshold : SIZE_T
+0x130 TotalFreeSize     : SIZE_T
+0x138 MaximumAllocationSize : SIZE_T
+0x140 ProcessHeapsListIndex : USHORT
+0x142 HeaderValidateLength : USHORT
+0x148 HeaderValidateCopy : PVOID
+0x150 NextAvailableTagIndex : USHORT
+0x158 PseudoTagEntries  : PHEAP_PSEUDO_TAG_ENTRY
+0x160 FreeLists         : LIST_ENTRY  // 128 free-list buckets
+0x170 LockVariable      : PHEAP_LOCK
+0x178 CommitRoutine     : PVOID
+0x180 FrontEndHeap      : PVOID       // LFH context
+0x188 FrontHeapLockCount : USHORT
+0x18A FrontEndHeapType  : UCHAR       // 0=NTHeap, 1=Lookaside, 2=LFH
+0x1B0 BlocksIndex       : _HEAP_LIST_LOOKUP
```

`Encoding` is a per-heap 8-byte XOR key. Every `_HEAP_ENTRY` header is XOR'd with it on read/write, so a memory-corruption write that flips the size field also corrupts the encoding check, raising `STATUS_HEAP_CORRUPTION` on the next free.

### `_HEAP_ENTRY`

```
_HEAP_ENTRY                       // 16 bytes — every chunk header
+0x00 PreviousBlockPrivateData : PVOID
+0x08 Size           : USHORT     // in units of 16 bytes
+0x0A Flags          : UCHAR      // HEAP_ENTRY_BUSY (0x01), HEAP_ENTRY_EXTRA_PRESENT (0x02), ...
+0x0B SmallTagIndex  : UCHAR      // tag for tracking
+0x0C PreviousSize   : USHORT     // for backward coalesce
+0x0E SegmentOffset  : UCHAR      // index of owning segment
+0x0F UnusedBytes    : UCHAR      // padding inside chunk
```

When read, the on-disk bytes are XOR'd with `Heap->Encoding` to produce the logical view. The first 64 bits of `Heap->Encoding` are written when `Heap->EncodeFlagMask = 0x100000` (which is set by default since Vista).

---

## 13. `_HEAP_SEG_CONTEXT` (Segment Heap)

```
_HEAP_SEG_CONTEXT                // 0x80 bytes
+0x00 SegmentMask         : ULONG_PTR   // bitmap of allocated segments
+0x08 UnitShift           : UCHAR       // log2(page size in heap units)
+0x09 PagesPerUnitShift   : UCHAR
+0x0A FirstDescriptorIndex : UCHAR
+0x0B CachedCommitSoftShift: UCHAR
+0x0C CachedCommitHighShift: UCHAR
+0x10 SegmentPool         : _RTL_SRWLOCK
+0x18 SegmentListHead     : LIST_ENTRY
+0x28 SegmentCount        : ULONG
+0x30 FreePageRanges      : _RTL_RB_TREE
+0x38 FreeSegmentRanges   : _RTL_RB_TREE
+0x40 Heap                : PSEGMENT_HEAP  // back-pointer
+0x48 LfhContext          : _HEAP_LFH_CONTEXT  // front-end LFH
+0x58 VsContext            : _HEAP_VS_CONTEXT   // variable-size backend
```

### `_HEAP_LFH_CONTEXT`

```
_HEAP_LFH_CONTEXT
+0x00 Buckets[129]        : _HEAP_LFH_BUCKET *
+0x408 ...
```

### `_HEAP_LFH_SUBSEGMENT`

```
_HEAP_LFH_SUBSEGMENT      // bitmap-controlled slab
+0x00 ListEntry           : LIST_ENTRY
+0x10 Owner               : _HEAP_LFH_OWNER *
+0x18 BlockSize           : USHORT
+0x1A BlockCount          : USHORT
+0x1C FreeCount           : USHORT
+0x20 BlockOffsets        : _HEAP_LFH_SUBSEGMENT_ENCODED_OFFSETS  // encoded
+0x28 BlockBitmap[]       : ULONG  // 1 bit per block: 0=free, 1=allocated
```

Segment Heap's LFH allocates from a subsegment by reading the bitmap and finding a clear bit (chosen with a randomized index via `RtlRandomEx` to scatter allocations and defeat heap-feng-shui). Each block is `BlockSize` bytes including a 16-byte XOR-encoded header.

---

## 14. Allocation Flow — Segment Heap

```
RtlpAllocateHeapInternal(Heap, Flags, Size)
  ├─ size <= 0x4000 (16 KB)
  │   ├─ try LFH bucket — RtlpHpLfhContextAllocate
  │   │   ├─ pick subsegment by size class
  │   │   ├─ randomized bit-search in BlockBitmap
  │   │   ├─ atomic set bit → claim block
  │   │   └─ return block + 16 (skip XOR header)
  │   └─ fall through to VS backend
  │       └─ RtlpHpVsContextAllocate
  │           ├─ split free chunk from VS tree
  │           ├─ write _HEAP_VS_CHUNK_HEADER (XOR'd with VsContext key)
  │           └─ return
  ├─ 0x4000 < size <= 0x20000 (128 KB)
  │   └─ RtlpHpVsContextAllocate (bin backend)
  └─ size > 0x20000
      └─ RtlpHpLargeAlloc — VirtualAlloc straight from kernel
          ├─ track in _HEAP_LARGE_ALLOC_DATA
          └─ MEM_COMMIT a 64 KB-rounded region
```

The split between LFH/VS/Large is decided per-call by `RtlpHpAllocPickPath` reading the size class. Hot small sizes accumulate enough hit-counters to "graduate" to LFH; sizes that miss go to VS. Sizes > 16 KB never use LFH.

---

## 15. Lookaside Lists (NTHeap Front-End, Win Vista+)

```
_HEAP_LOCAL_DATA            // per-CPU front-end on NTHeap
+0x00 DeletedSubSegments  : SLIST_HEADER
+0x10 CrtZone             : PHEAP_LOCAL_SEGMENT_INFO
+0x18 LowFragHeap         : PLFH_HEAP
+0x20 Heap                : PHEAP
+0x28 NumProcessors       : USHORT
+0x2A NextSegmentInfoArrayIndex : USHORT
+0x30 SegmentInfo         : _HEAP_LOCAL_SEGMENT_INFO[128]   // size buckets
```

The LFH on NTHeap is a per-bucket structure that holds active subsegments (slabs of fixed-size blocks). Each bucket is for one size class (e.g. 32, 48, 64, ..., up to 16 KB). The bucket's `ActiveSubsegment` field points to the subsegment used by the current allocation; subsegments are rotated as they fill up.

---

## 16. Worked Example — LFH Activation

When does LFH kick in for NTHeap?

1. Application starts, default heap is NTHeap with no LFH.
2. `RtlAllocateHeap` is called repeatedly for the same size (say 96 bytes).
3. After **17 contiguous allocations** of the same size, `RtlpHeapTrackAllocation` flips a bit in `_HEAP_LIST_LOOKUP.BlocksIndex` for that bucket.
4. Next call sees the bit, calls `RtlpActivateLowFragmentationHeap` which:
   - Allocates a `LFH_HEAP` structure on the heap.
   - Carves out a subsegment from the backend (one `VirtualAlloc`'d region).
   - Initializes a bitmap of free blocks.
5. Subsequent allocations of that size class go through the LFH bucket, which is O(1) lock-free per-CPU.

Segment Heap is different — its LFH is always active for hot sizes; no graduation needed.

---

## 17. Pool Tags (Kernel-Side Parallel)

Segment Heap reuses the pool-tag concept for `HEAP_GENERATE_EXCEPTIONS`-style debugging. With `HeapSetInformation(heap, HeapEnableTerminateOnCorruption, NULL, 0)` set, every block carries a small back-trace index. WinDbg's `!heap -p -a <addr>` decodes this and prints the allocator's call stack at allocation time — the front-end recorded it during `HeapAlloc`.

---

## 18. Code in Practice — `heap_force.cpp` (Segment Heap Forcing + IFEO)

You can force a process to use Segment Heap on systems where it isn't the default by setting `FrontEndHeapDebugOptions` for the EXE in IFEO. Alternatively, on Win 11 the API `HeapSetInformation(NULL, HeapOptimizeResources, ...)` requests Segment Heap activation for the process default heap, but this only works if the EXE opted in via the `<heapType>` manifest entry.

```cpp
// cl /W4 /EHsc heap_force.cpp /link /MANIFESTINPUT:heap.manifest
//
// heap.manifest contents:
//   <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
//   <assembly xmlns="urn:schemas-microsoft-com:asm.v1" manifestVersion="1.0">
//     <application>
//       <windowsSettings xmlns:ws="http://schemas.microsoft.com/SMI/2020/WindowsSettings">
//         <ws:heapType>SegmentHeap</ws:heapType>
//       </windowsSettings>
//     </application>
//   </assembly>

#include <windows.h>
#include <stdio.h>

int main(void) {
    // Detect which heap manager is active
    HANDLE h = GetProcessHeap();
    DWORD type = 0;
    ULONG cb = sizeof(type);
    NTSTATUS s = 0;
    typedef NTSTATUS (NTAPI *PRtlQueryHeapInformation)(
        HANDLE, ULONG, PVOID, SIZE_T, PSIZE_T);
    PRtlQueryHeapInformation RtlQueryHeapInformation =
        (PRtlQueryHeapInformation)GetProcAddress(
            GetModuleHandleW(L"ntdll.dll"), "RtlQueryHeapInformation");

    SIZE_T outsz = 0;
    if (RtlQueryHeapInformation) {
        // class 4 = HeapImplementationClass (0 = NT, 1 = Segment)
        s = RtlQueryHeapInformation(h, 4, &type, sizeof(type), &outsz);
    }
    printf("process default heap = %p  Implementation=%lu (0=NT, 1=Segment)\n",
           h, type);

    // Time a hot small allocation loop on whichever heap is active
    LARGE_INTEGER t0, t1, freq;
    QueryPerformanceFrequency(&freq);
    QueryPerformanceCounter(&t0);
    void* p[1024];
    for (int j = 0; j < 1000; j++) {
        for (int i = 0; i < 1024; i++) p[i] = HeapAlloc(h, 0, 96);
        for (int i = 0; i < 1024; i++) HeapFree(h, 0, p[i]);
    }
    QueryPerformanceCounter(&t1);
    printf("1M alloc/free of 96B took %.2f ms\n",
           1000.0 * (t1.QuadPart - t0.QuadPart) / freq.QuadPart);
    return 0;
}
```

On Win 11 with Segment Heap activated the loop completes in ~30 ms; on legacy NTHeap with LFH it's ~80 ms (lookaside vs LFH bitmap). For workloads with many small same-size allocations Segment Heap consistently wins; for very large random sizes the difference shrinks.

---

## 19. Detection — RWX Pages via Heap

A common attacker trick is to allocate a large buffer through `HeapAlloc`, write shellcode into it, and call `VirtualProtect` on the page covering the buffer to upgrade to `PAGE_EXECUTE_READ`. The page now contains both the shellcode and adjacent heap chunks — the `VirtualProtect` rounds to the page boundary, so any other chunks on the same page become executable too.

**Detection signal:** `_HEAP_ENTRY` headers found inside a `MEM_PRIVATE` `PAGE_EXECUTE_READ` region. Scan for the 64-bit Encoding XOR signature pattern — heap chunks have a recognizable `Size/Flags/PreviousSize` triplet. Sysmon Event ID 8 (`CreateRemoteThread`) plus an EDR memory scan finds this within seconds.

---

## 20. Version Differences

| Version | Default heap | LFH |
|---------|-------------|-----|
| Win XP SP2 | NTHeap | optional, manual activate |
| Win Vista | NTHeap | auto-activate after 17 same-size allocs |
| Win 7 | NTHeap + LFH | same |
| Win 8 | NTHeap + LFH | enhanced encoding |
| Win 10 1607 | NTHeap (most apps) / SH (UWP) | SH integrated for opt-in |
| Win 10 1809 | NTHeap default, SH opt-in via manifest | SH default for Edge/Office |
| Win 11 | NTHeap default, SH if manifest requests | SH default for many MS apps |
| Server 2022 | NTHeap | same |

Microsoft has signaled Segment Heap will eventually become the default but compatibility risk (some apps depend on NTHeap layout for instrumentation) has slowed the transition.

---

## 21. Pitfalls

1. **`HEAP_NO_SERIALIZE` is dangerous.** It removes the heap lock — only safe in single-threaded contexts. Multi-threaded code that uses it corrupts the heap silently.

2. **`HeapReAlloc` may move the block.** Always use the return value; the original pointer is invalid.

3. **`HeapFree(h, 0, NULL)` is undefined.** Unlike `free(NULL)`, the Win32 heap free of `NULL` is documented as undefined behavior.

4. **Page heap reduces performance ~10x.** Only enable during dev; production with `gflags +ust +hpa` will be unusably slow on heap-heavy code.

5. **Multiple heaps don't share fragmentation.** A leaky heap can be `HeapDestroy`'d to reclaim everything at once — useful for short-lived subsystems.

6. **`HeapSetInformation(HeapEnableTerminationOnCorruption)` is sticky.** Cannot be turned off.

7. **Segment Heap's LFH is bitmap-based.** Brute-forcing a heap layout via `HeapAlloc`/`HeapFree` ordering doesn't produce predictable adjacency — the bit pick is randomized.

8. **`HeapWalk` without `HeapLock` is racy.** Always lock before walk in multi-threaded code.

---

## 22. FAQ

**Q: Why does `HeapAlloc(h, HEAP_ZERO_MEMORY, ...)` zero the memory if Windows already gives zero pages?**

A: Because the chunk may be reused from a previous free — only fresh allocations from the OS come pre-zeroed. The heap allocator zeros explicitly to guarantee semantics.

**Q: How do I find the front-end type at runtime?**

A: `RtlQueryHeapInformation(h, HeapCompatibilityInformation, &v, sizeof(v), NULL)` returns 0 for standard, 1 for lookaside, 2 for LFH. Segment Heap uses a different mechanism — `HeapImplementationClass`.

**Q: What's the max heap size?**

A: 2 GB on Win 7 32-bit, theoretically unbounded on x64 (limited only by VAS / commit limit). `HeapCreate(0, init, max)` with `max=0` means "growable to arbitrary size".

**Q: Can I share a heap across processes?**

A: No — heap data structures contain pointers, which are per-process. For cross-process shared allocations use `CreateFileMapping` + a custom allocator on the section view.

**Q: Why does Segment Heap reduce private working set?**

A: Because its slab layout commits pages on demand within each subsegment and decommits idle pages back to the OS (`MiDecommitVad`). NTHeap commits 64 KB at a time and decommits less aggressively. On long-running apps Segment Heap leaves smaller private WS over time.

**Q: What's the maximum supported number of heaps per process?**

A: 1024 on Win 10+ (was 512 on Win 7). `PEB.MaximumNumberOfHeaps` defines the cap; `PEB.NumberOfHeaps` is the current count. Creating a 1025th heap returns `STATUS_INSUFFICIENT_RESOURCES`.

**Q: How does `HeapValidate` differ from `!heap -triage`?**

A: `HeapValidate` is the runtime user-mode walker — it XOR-decodes every header and checks `Size` + `PreviousSize` invariants per block. `!heap -triage` does the same plus cross-list integrity (free-list pointers, LFH subsegment bitmaps). Both are O(N).

**Q: When does `HeapAlloc` call into kernel?**

A: Three cases: (1) the heap has no free chunk in the requested size class and the backend must grow via `VirtualAlloc`; (2) the allocation is "large" (> `Heap->VirtualMemoryThreshold`, default 0x80000) and goes straight to `VirtualAlloc`; (3) heap creation, destruction, or first-touch of a slab. All other allocations are fully user-mode.

---

## 23. Detection — Heap-Spray Fingerprints

Even with Segment Heap, attackers can still spray — allocate many same-sized buffers to control adjacency. Detection signatures look for:

| Signature | What it means |
|-----------|---------------|
| 50k+ `HeapAlloc` of identical size in <1 sec | classic spray |
| Allocations of size `0x10000 - 16` | trying to land at page boundary |
| `HeapAlloc` returning page-aligned (4096-aligned) results | suspicious; usually only `VirtualAlloc` does this |
| RWX page containing recognizable heap headers | RWX upgrade after spray |

EDRs hook `RtlAllocateHeap` (the user-mode entry to `HeapAlloc`) to sample allocation patterns. High-rate single-size allocations from non-CRT code paths trip the heuristic.

---

## 24. References

- Windows Internals 7th Ed Part 1, Chapter 5 (Heap).
- Mark Vincent Yason, "Windows 10 Segment Heap Internals" — Black Hat 2016.
- Chris Valasek, "Windows 8 Heap Internals".
- mimalloc paper / Microsoft research.
- Microsoft Learn — `HeapCreate`, `HeapAlloc`, `HeapSetInformation`.
- Geoff Chappell — `_HEAP` / `_HEAP_ENTRY` / Segment Heap structure notes.
- Yarden Shafir — Segment Heap LFH subsegment bit-pick analysis.

---

## 25. Worked Example — Fragmentation Analysis

Long-running services often suffer from heap fragmentation that's not a leak (`Used + Free` stays flat) but inflates working set because free chunks cannot be returned. The signature: `!heap -s` shows `Reserv >> Commit`, and `!heap -stat` shows many small free buckets summing to a large total.

**Diagnostic flow:**

1. `!heap -s` to find heaps with high `Reserv` vs `Commit`.
2. `!heap -stat -h <handle>` to see size-class distribution.
3. `!heap -flt s <size>` to enumerate blocks of a problem size.
4. Trace each allocation's call stack via `!heap -p -a` (page-heap required).
5. Identify the allocator pattern — typically a long-lived collection growing one slot at a time, interleaved with short-lived allocations that get stuck behind the long-lived ones.

The fix is rarely "use Segment Heap" — Segment Heap helps smaller working sets but doesn't fix algorithmic fragmentation. The right answer is usually to bulk-allocate the long-lived collection up-front or to use a private heap that can be `HeapDestroy`'d when the collection is freed.

---

## 26. Per-Thread Arena Pattern

Modern allocators (mimalloc, snmalloc, tcmalloc) use per-thread arenas to avoid global locks. Windows' Segment Heap LFH implements the same idea via per-CPU `_HEAP_LFH_AFFINITY_SLOT` structures — each CPU gets its own active subsegment for hot size classes. Threads bound to one CPU (via affinity masks or `SetThreadAffinityMask`) see near-zero contention.

The downside is cross-thread frees: a free from thread A of an allocation made by thread B requires either bouncing through a free list shared between CPUs, or remote-freeing into B's per-CPU lookaside. Segment Heap uses a "deferred free" `SLIST` that gets drained when the owning CPU next allocates.

---

## 27. Compatibility Flags via PEB

`PEB.HeapTracingEnabled`, `PEB.CritSecTracingEnabled`, `PEB.LibLoaderTracingEnabled` toggle ETW-class tracing for heap operations. Set via `gflags +ust` (User Stack Tracing) before the process starts.

When `HeapTracingEnabled=1`, every `RtlAllocateHeap` and `RtlFreeHeap` writes an ETW event into the `Microsoft-Windows-Kernel-Memory` provider, including the call stack and tag. This is what Application Verifier's heap-trace consumes. The cost is ~3x slowdown on heap-intensive code, so production use is rare.

`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\<exe>\GlobalFlag` accepts the same bitmap as `gflags`. Common values:

- `0x02000000` — page-heap
- `0x40000000` — user-stack trace
- `0x00000040` — heap-validate-on-call

---

## 28. Memory Accounting — `PROCESS_MEMORY_COUNTERS_EX`

`GetProcessMemoryInfo` returns counters that overlap with heap state:

| Field | Meaning |
|-------|---------|
| `WorkingSetSize` | total resident physical pages |
| `PrivateUsage` | committed bytes (heap + private `VirtualAlloc`) |
| `PagefileUsage` | bytes charged to commit limit (same as `PrivateUsage` in practice) |
| `QuotaPagedPoolUsage` | per-process paged pool charge |
| `QuotaNonPagedPoolUsage` | per-process non-paged pool charge |
| `PageFaultCount` | running total of faults |

A growing `PrivateUsage` while `WorkingSetSize` stays flat is a classic "leak in standby" pattern — allocations committed, written, then aged out without being freed.

---

## 29. Bonus — WinDbg Commands for Heap Analysis

```
0:000> !heap -s                              ; summary of all heaps
0:000> !heap -h <handle>                     ; details for one heap
0:000> !heap -a <handle>                     ; all blocks on one heap
0:000> !heap -flt s <size>                   ; filter by size class
0:000> !heap -flt r <min> <max>              ; filter by size range
0:000> !heap -stat -h <handle>               ; size-class distribution
0:000> !heap -p -a <addr>                    ; pageheap block info + call stack
0:000> !heap -triage                         ; automated corruption check
0:000> !heap -b <alloc|free> <handle> <size> ; breakpoint on alloc/free of specific size
0:000> dt ntdll!_HEAP @$teb+0x30             ; PEB.ProcessHeap structure
0:000> dt ntdll!_HEAP_ENTRY <addr>           ; specific chunk header
0:000> dt ntdll!_HEAP_SEG_CONTEXT <addr>     ; Segment Heap context
0:000> dt ntdll!_HEAP_LFH_SUBSEGMENT <addr>  ; LFH subsegment bitmap
0:000> !gflag                                ; current global flags
0:000> .symfix; .reload; !heap -p -a <addr>  ; full pageheap with symbols
```

---

## 30. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | Heaps in process | PEB.ProcessHeap (default) + PEB.ProcessHeaps[] (additional); max 1024 on Win 10+ |
| 2 | HeapAlloc etc. | HeapCreate → HeapAlloc → HeapFree → HeapDestroy; chain: kernel32 → kernelbase → ntdll!RtlAllocateHeap |
| 3 | Implementations | NTHeap (legacy, free-list), LFH (XP SP2+, per-bucket subsegments), Segment Heap (Win 10 1809+, bitmap LFH + VS + Large) |
| 4 | API surface | HeapCreate, HeapAlloc/Free/ReAlloc, HeapValidate, HeapWalk, HeapSize, HeapSetInformation |
| 5 | Debug heap | gflags /p /enable; PageHeap = guard page per alloc; _NT_HEAP_FLAGS env var |
| 6 | Exploitation | Heap overflow, UAF, heap spray, free-list manipulation; LFH/SH mitigate via encoding |
| 7 | Security | Termination on corruption (Vista+), encoded links, ASLR base, guard pages |
| 8 | Per-thread allocators | mimalloc, tcmalloc, jemalloc; wrap VirtualAlloc, bypass OS heap |
| 9 | Inspecting | !heap -s, !heap -h, !heap -p -a; VMMap, API Monitor |
| 10 | Practical | PageHeap for dev, !heap for RE, know which heap impl for exploit research |
| 11 | heap_walk.cpp | HeapCreate → alloc 3 sizes → free middle → HeapWalk shows REGION/BUSY/FREE; cbOverhead = header |
| 12 | _HEAP layout | 0x2C0 bytes; Encoding @ +0x0F0 (XOR key), FrontEndHeap @ +0x180, FrontEndHeapType @ +0x18A |
| 13 | _HEAP_SEG_CONTEXT | 0x80 bytes; SegmentMask, LfhContext @ +0x48, VsContext @ +0x58; LFH subsegment = bitmap + random index |
| 14 | Allocation flow | ≤16 KB: LFH → VS fallback; 16-128 KB: VS/bin; >128 KB: VirtualAlloc; RtlpHpAllocPickPath |
| 15 | Lookaside lists | _HEAP_LOCAL_DATA: per-CPU SegmentInfo[128] size buckets; ActiveSubsegment rotates on fill |
| 16 | LFH activation | 17 same-size allocs → RtlpActivateLowFragmentationHeap → O(1) lock-free; SH LFH always active |
| 17 | Pool tags | HEAP_GENERATE_EXCEPTIONS + terminate-on-corruption → back-trace index per block |
| 18 | heap_force.cpp | Manifest `<heapType>SegmentHeap</heapType>`; RtlQueryHeapInformation class 4; SH ~30 ms vs NTHeap ~80 ms |
| 19 | Detection RWX | HeapAlloc buffer + VirtualProtect(RX) → heap headers in executable page; Sysmon ID 8 |
| 20 | Versions | Vista: LFH auto-17; Win 10 1809: SH opt-in; Win 11: SH for manifest apps; Server 2022: NTHeap |
| 21 | Pitfalls | 8: HEAP_NO_SERIALIZE dangerous, HeapReAlloc moves, HeapFree(NULL) UB, PageHeap 10x slow |
| 22 | FAQ | 8: HEAP_ZERO_MEMORY re-zeros reused chunks, max 1024 heaps, HeapAlloc kernel call on grow/large/create |
| 23 | Heap-spray | 50k+ identical-size allocs; page-aligned returns; RWX + heap headers; EDR hooks RtlAllocateHeap |
| 24 | References | WI7 Ch5, Yason BH2016, Valasek Win8, mimalloc, Chappell, Shafir |
| 25 | Fragmentation | !heap -s (Reserv>>Commit), !heap -stat, !heap -flt s; fix: bulk-alloc or private HeapDestroy |
| 26 | Per-thread arena | SH LFH: per-CPU _HEAP_LFH_AFFINITY_SLOT; cross-thread free → deferred SLIST |
| 27 | PEB compat flags | HeapTracingEnabled → ETW Microsoft-Windows-Kernel-Memory; IFEO GlobalFlag bitmap; ~3x cost |
| 28 | Memory accounting | PROCESS_MEMORY_COUNTERS_EX: PrivateUsage vs WorkingSetSize; growing private + flat WS = leak |

![Heap Architecture](assets/Lesson-06-heap-architecture.svg)

![Heap Exploitation & Detection](assets/Lesson-06-heap-exploitation-detection.svg)
