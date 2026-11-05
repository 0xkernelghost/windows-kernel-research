# Lesson 10 — WinDbg Memory Diagnostics

> Module 4 — Memory Management | Windows Internals Deep-Dive
> Practical reference of WinDbg commands for memory analysis — !vad, !pte, !address, !pool, !heap, !vm, !memusage, dx, and diagnostic workflows.

---

## 1. VA → Physical Translation

**Quick**: `!pte` decodes page-table entries for any VA. `!pa` shows physical address details. `!ptov` reverse-maps a PFN to VA. `!address` consults the VAD tree instead.

**Deep Dive**:

```
0: kd> !pte 0x12345678
                                           VA 12345678
PXE at FFFFF6FB7DBED000  PPE at FFFFF6FB7DA00048  PDE at FFFFF6FB400000F0  PTE at FFFFF6800001A2B8
contains ...

0: kd> !pa 0x...              // physical address details
0: kd> !ptov <PFN>            // physical to virtual — find a VA mapping a PFN
```

`!pte` is a thin shell over the **page-table self-map** (Lesson 03). For any VA `V`, PTE address = `MmPteBase + (V >> 12) * 8`; PDE = `MmPdeBase + (V >> 21) * 8`; and so on for PPE and PXE. `!pte` decodes each entry's bits (Valid, Write, User, NX, PFN) and identifies software PTE type when `Valid=0` — the same state machine the kernel runs on fault.

For a live process, prefix: `.process /i <EPROC>; g; .reload /user` to switch the per-process page tables before querying.

`!address` is the user-facing counterpart that consults the **VAD tree** instead of page tables: returns Type (Image/Mapped/Private), State, Protect, owning module, allocation base. The two views are complementary:
- `!address` → "what does the process think lives at this VA"
- `!pte` → "what does the MMU see right now"

A discrepancy (e.g. `!address` says `MEM_COMMIT RW` but `!pte` shows `Valid=0`) is normal — committed but never touched, or trimmed to standby list.

---

## 2. VAD Inspection

**Quick**: `!vad` dumps the VAD tree. `!address` categorizes regions. `dt nt!_MMVAD` shows raw structure. User-mode: `!vprot` and `dx` memory model.

**Deep Dive**:

```
0: kd> .process /i <EPROC>; g; .reload /user   // switch to target process context
0: kd> !vad                       // full VAD tree
0: kd> !vad <addr>                // VAD for one specific VA
0: kd> dt nt!_MMVAD <addr>        // raw VAD structure
0: kd> !address                   // all regions grouped by type/state/protection
0: kd> !address 0x12340000        // specific address region info
```

User-mode equivalent:

```
0:000> !vprot 0x12340000                              // VirtualQuery wrapper
0:000> dx Debugger.Sessions[0].Processes[1234].Memory  // dx data model
```

---

## 3. Pool Analysis

**Quick**: `!pool` identifies pool block for an address. `!poolused` shows system-wide tag stats. `!poolfind` enumerates all allocations of a tag. `!verifier` shows Driver Verifier status.

**Deep Dive**:

```
0: kd> !pool <addr>               // what pool block does this address belong to
0: kd> !pool <addr> 2             // verbose — shows adjacent allocations

0: kd> !poolused                  // system-wide usage by tag
   Tag       Allocs        Used         ...
   Proc          ###     ###KB
   Thre          ###     ###KB
   ...

0: kd> !poolused 0x4 'MyTg'       // specific tag only

0: kd> !poolfind 'Proc'           // find ALL allocations of a tag (slow — walks all pool)

0: kd> !verifier                  // Driver Verifier status (Special Pool, etc.)
```

---

## 4. Heap Analysis

**Quick**: `!heap -s` summarizes all heaps. `-h` details one. `-p -a` shows PageHeap info. `-stat` and `-flt` filter by size. `-triage` auto-diagnoses corruption.

**Deep Dive**:

```
0:000> !heap -s                    // all heaps summary (NTHeap + Segment Heap)
0:000> !heap -h <handle>           // one heap detail
0:000> !heap -p -a <addr>          // PageHeap info (requires gflags +ust)
0:000> !heap -stat                 // allocation stats by size class
0:000> !heap -flt s 1024           // filter — only blocks of size 1024
```

---

## 5. Working Set

**Quick**: `!wsle` dumps working set list entries for a process. `!memusage` shows per-process WS usage.

**Deep Dive**:

```
0: kd> !wsle <EPROCESS>           // working set list entries
0: kd> !memusage                  // per-process WS usage
```

---

## 6. File Cache

**Quick**: `!filecache` lists all files held open by Cache Manager with section pointer and size.

**Deep Dive**:

```
0: kd> !filecache                 // what files are cached by Cache Manager
```

---

## 7. PFN

**Quick**: `!pfn` decodes one PFN database entry. `!memusage 1` produces a PFN database histogram.

**Deep Dive**:

```
0: kd> !pfn <PFN>                 // one PFN entry — flink, blink, ref count, location
0: kd> !memusage 1                // PFN database histogram
```

---

## 8. VM Summary

**Quick**: `!vm 1` is the single most useful command for system-wide memory triage — physical memory, page file, pool, commit, available pages.

**Deep Dive**:

```
0: kd> !vm 1
*** Virtual Memory Usage ***
        Physical Memory:     16777216 ( 67108864 Kb)
        Page File: \??\C:\pagefile.sys
          Current:  16777216 Kb  Free Space:   8388608 Kb
        ...
        Available Pages:     8000000 ( 32000000 Kb)
        ResAvail Pages:      8500000 ( 34000000 Kb)
        ...
```

Watch `MmTotalCommittedPages / MmTotalCommitLimit` ratio — once it crosses 90% the OS starts trimming aggressively.

---

## 9. DML / dx (Debugger Markup Language)

**Quick**: WinDbg renders some output with clickable links. `dx` is the modern data model with LINQ-style queries.

**Deep Dive**:

```
0: kd> dx -r1 nt!PsActiveProcessHead              // follow active process list
0: kd> dx -g Debugger.Sessions[0].Processes        // grid view of all processes
```

---

## 10. Useful One-Liners

**Quick**: Scripted loops for page-table walks and module filtering.

**Deep Dive**:

```
0: kd> .for (r $t0 = 0; @$t0 < 0x1000; r $t0 = @$t0 + 1) { dq @cr3 + @$t0 * 8 L1 }
0: kd> !for_each_module ".if (@@masm(${@#ModuleName}.start) < 0x...) { lm m ${@#ModuleName} }"
```

---

## 11. VMMap (Sysinternals)

**Quick**: GUI alternative for live process memory analysis — all VADs grouped by Type, histogram, snapshot comparison.

**Deep Dive**:

- All VADs grouped by Type (Image, Mapped, Heap, Shared, Stack, Free)
- Histogram of usage
- Compare snapshots
- Excellent for finding "where did my 2 GB go" issues

---

## 12. RAMMap (Sysinternals)

**Quick**: System-wide physical memory analysis — use counts, physical pages, standby/modified lists by file.

**Deep Dive**:

- Use Counts by category
- Physical Pages — what's mapped where
- Standby list by file
- Modified list content
- Forensics: see what files are cached

---

## 13. Practical Patterns

**Quick**: Four diagnostic workflows covering the most common memory issues.

**Deep Dive**:

| Pattern | Approach |
|---------|----------|
| Memory leak hunt | Snapshot working set / heap / pool over time, diff |
| Heap corruption | `!heap -p -a <addr>` after enabling PageHeap |
| VA region discovery | `!address 0x12340000` shows what's there |
| Sized allocation forensics | `!poolused 0x2 'TgX'` finds outliers |

---

## 14. Code — `vquery_addr.cpp`

**Quick**: User-mode reproduction of `!vad` / `!address` using `VirtualQueryEx`. Walks a target PID's address space, decodes `MEMORY_BASIC_INFORMATION`, emits `!address`-like output.

**Deep Dive**:

```cpp
// cl /W4 /EHsc vquery_addr.cpp
#include <windows.h>
#include <stdio.h>
#include <stdlib.h>

static const char* prot_str(DWORD p) {
    static char buf[64];
    if (!p) return "----";                               // no protection set
    buf[0] = 0;
    if (p & PAGE_GUARD)            strcat_s(buf, "G");   // guard page flag
    if (p & PAGE_NOCACHE)          strcat_s(buf, "C");   // no-cache flag
    if (p & PAGE_WRITECOMBINE)     strcat_s(buf, "W");   // write-combine flag
    DWORD base = p & 0xFF;                               // mask out modifiers
    switch (base) {
        case PAGE_NOACCESS:           strcat_s(buf, " NOACCESS "); break;
        case PAGE_READONLY:           strcat_s(buf, " R--      "); break;
        case PAGE_READWRITE:          strcat_s(buf, " RW-      "); break;
        case PAGE_WRITECOPY:          strcat_s(buf, " RWC      "); break;
        case PAGE_EXECUTE:            strcat_s(buf, " --X      "); break;
        case PAGE_EXECUTE_READ:       strcat_s(buf, " R-X      "); break;
        case PAGE_EXECUTE_READWRITE:  strcat_s(buf, " RWX (!)  "); break;  // RWX flagged!
        case PAGE_EXECUTE_WRITECOPY:  strcat_s(buf, " RWXc     "); break;
        default:                      strcat_s(buf, " ?        "); break;
    }
    return buf;
}

int main(int argc, char** argv) {
    DWORD pid = argc > 1 ? strtoul(argv[1], NULL, 0) : GetCurrentProcessId();  // target PID
    HANDLE hp = OpenProcess(PROCESS_QUERY_INFORMATION |
                            PROCESS_VM_READ, FALSE, pid);   // open target process
    if (!hp) { printf("OpenProcess: %lu\n", GetLastError()); return 1; }

    MEMORY_BASIC_INFORMATION mbi;
    PBYTE addr = NULL;
    while (VirtualQueryEx(hp, addr, &mbi, sizeof(mbi)) == sizeof(mbi)) {  // walk VA space
        const char* state =
            (mbi.State == MEM_COMMIT)  ? "COMMIT " :       // committed pages
            (mbi.State == MEM_RESERVE) ? "RESERVE" : "FREE   ";  // reserved or free
        const char* type =
            (mbi.Type == MEM_PRIVATE) ? "Private" :         // private allocation
            (mbi.Type == MEM_MAPPED)  ? "Mapped " :         // mapped section
            (mbi.Type == MEM_IMAGE)   ? "Image  " : "-      ";  // image (DLL/EXE)
        if (mbi.State != MEM_FREE) {
            char modname[MAX_PATH] = "";
            if (mbi.Type == MEM_IMAGE)
                GetMappedFileNameA(hp, mbi.AllocationBase,
                                   modname, MAX_PATH);      // resolve backing file
            printf("%p  %012zx  %s  %s  %s  %s\n",
                   mbi.BaseAddress, mbi.RegionSize, state, type,
                   prot_str(mbi.Protect), modname);          // !address-like output
        }
        addr = (PBYTE)mbi.BaseAddress + mbi.RegionSize;     // advance to next region
        if (addr < (PBYTE)mbi.BaseAddress) break;            // overflow guard
    }
    CloseHandle(hp);
    return 0;
}
```

Output mirrors `!address` line-for-line: image regions tagged with backing file, private RWX regions highlighted with `(!)`, free space omitted. Compared to kernel-side `!vad`, the user-mode view loses VadType finer distinction (VadAwePhysical vs VadLargePages) and per-VAD commit charge, but is otherwise the same information consulted by `MmAccessFault`.

---

## 15. Extension Command Reference — `!pte` Detailed

**Quick**: `!pte` decodes PXE/PPE/PDE/PTE for any VA, showing raw 64-bit entry, PFN, and flag string (K/R/W/V/E/D/A/U/X).

**Deep Dive**:

```
0: kd> !pte 0x7ff812340000
                                           VA 7ff812340000
PXE at FFFFF6FB7DBED7F8  PPE at FFFFF6FB7DAFF048  PDE at FFFFF6FB5FE48091  PTE at FFFFF6BFCC9234A0
contains 0A0000000F8AE863  contains 0A00000010135863  contains 0A00000010136863  contains 8A000001010A2025
pfn 10135 ---DA--KREV   pfn 10136 ---DA--KREV   pfn 10135  ---DA--KREV   pfn 10A2 ----A--UR-V
```

Decoding row by row:
- PXE/PPE/PDE/PTE addresses computed via the self-map
- `contains` = raw 64-bit entry
- `pfn` = page frame the entry points to
- Flag string: **K**=Kernel, **R**=Read, **W**=Write, **V**=Valid, **E**=Executable, **D**=Dirty, **A**=Accessed, **U**=User, **X**=NX. Uppercase = set; lowercase = clear; dash = doesn't apply for this level
- If leaf `contains 0` — PTE never built (reserved-but-uncommitted or VA hole)

---

## 16. `!vad` — VAD Tree

**Quick**: `!vad` shows the full AVL tree with Level (depth), Start/End VPN, Commit count, Type, and Protection per VAD.

**Deep Dive**:

```
0: kd> !process 0 0 notepad.exe
PROCESS ffffe50105a8a080
    ...
0: kd> .process /i ffffe50105a8a080; g; .reload /user
0: kd> !vad
VAD            Level     Start              End                Commit
ffffe50105a8a... 0    0x7ff7ffe60       0x7ff7ffe61          0x2  Mapped       READWRITE
ffffe50105a8a... 1    0x10                0x4f                  0x10  Private     EXECUTE_READWRITE
ffffe50105a8a... 2    0x7ff7ffe40       0x7ff7ffe5f          0x10  Mapped       READONLY
...
Total VADs: 156, average level: 7, maximum depth: 11
```

The **Level** column is the AVL tree depth — useful for understanding lookup cost.

---

## 17. `!address` — Categorized Region Map

**Quick**: `!address` maps all VA regions with Type, State, Protect, and Usage (TEB, Stack, Heap, Image, PEB). Summary shows percentage breakdown.

**Deep Dive**:

```
0: kd> !address

Mapping file section regions...
Mapping module regions...
Mapping PEB regions...
Mapping TEB and stack regions...
Mapping heap regions...
Mapping page heap regions...
Mapping other regions...

                                     BaseAddr        EndAddr+1   RegionSize Type    State    Protect    Usage
+    0`00000000          0`00010000   0`00010000          MEM_FREE  PAGE_NOACCESS                       Free
+    0`00010000          0`00020000   0`00010000 MEM_PRIVATE  MEM_COMMIT PAGE_READWRITE                  TEB [~0; ID0x1234]
+    0`00020000          0`0002a000   0`0000a000 MEM_PRIVATE  MEM_COMMIT PAGE_READWRITE                  Stack [~0; ID0x1234]
...

Summary:
              TotalSize       %ofBusy %ofTotal
Free          7fa`8d0a0000   --      99.83 %
<unknown>          0`007e0000  62.79 %  0.10 %
Heap32             0`00170000  13.62 %  0.02 %
Image              0`000fc000   8.46 %  0.01 %
TEB                0`00008000   0.41 %  0.00 %
Stack              0`000c0000   6.10 %  0.01 %
PEB                0`00001000   0.05 %  0.00 %
...
```

`!address -summary` is the quickest "where is my memory" view. `!address -f:Free,RESERVE` filters by state. `!address -RegionUsageHeap` shows just heaps.

---

## 18. `!pool` — Pool Block Info

**Quick**: `!pool` identifies the pool block an address belongs to, showing tag, size, previous size, and allocation state. `*` marks the matching block.

**Deep Dive**:

```
0: kd> !pool ffffe5010ab64000
Pool page ffffe5010ab64000 region is Nonpaged pool
*ffffe5010ab64000 size:   60 previous size:    0  (Allocated) *Proc (Protected)
 ffffe5010ab64060 size:   30 previous size:   60  (Free)       ..
 ffffe5010ab64090 size:   40 previous size:   30  (Allocated)  Mute
 ...
```

The `*` marks the matching block. Useful to find bounds of an allocation given any address inside.

---

## 19. `!poolused` — System-Wide Tag Stats

**Quick**: `!poolused` shows per-tag allocation counts and bytes for both NonPaged and Paged pool. Sort arguments: 2=NP bytes, 4=paged bytes, 5=alloc count.

**Deep Dive**:

```
0: kd> !poolused 2
   Sorting by NonPaged Pool Consumed

  Pool Used:
            NonPaged                  Paged
 Tag    Allocs       Used    Allocs       Used

 File   1023456  126.45 MB  0          0.00 KB
 Ntfx    234567   45.32 MB  12         3.20 KB
 MmCa    100023   38.91 MB  0          0.00 KB
 ...
```

Argument 2 = sort by non-paged bytes. Argument 4 = sort by paged bytes. Argument 5 = sort by allocation count.

---

## 20. `!heap` — NTHeap & Segment Heap

**Quick**: `!heap -s` lists all heaps. `-h` details one. `-p -a` PageHeap stack trace. `-stat` size class stats. `-flt s` filters by size. `-triage` auto-diagnoses corruption.

**Deep Dive**:

```
0:000> !heap -s
LFH Key                   : 0x1f87c8a4c9d3e510

Heap            Address    NumberOfEntries   ...
0000000000d40000 (Segment Heap, Multi-Threaded)
0000000000ed0000 (NT Heap)
...

0:000> !heap -h 0000000000d40000           // Segment Heap detail
0:000> !heap -p -a 0x12345678              // PageHeap stack trace (requires gflags +ust)
0:000> !heap -stat                         // allocation stats by size
0:000> !heap -flt s 1024                   // only blocks of size 1024
0:000> !heap -triage                       // pre-canned heap corruption analysis
```

`!heap -triage` walks every heap, validates headers, reports any block whose XOR'd header doesn't decrypt correctly. Fastest path to heap-corruption diagnosis.

---

## 21. `!vm` — Virtual Memory Summary

**Quick**: The single most useful command for system-wide memory triage — physical memory, page file, pool, commit, available pages all in one view.

**Deep Dive**:

```
0: kd> !vm 1
*** Virtual Memory Usage ***
        Physical Memory:    16777216 (67108864 Kb)
        Page File: \??\C:\pagefile.sys
          Current:        16777216 Kb  Free Space: 14000000 Kb
          Minimum:        16777216 Kb  Maximum:    16777216 Kb
        Available Pages:    8000000 (32000000 Kb)
        ResAvail Pages:     8500000 (34000000 Kb)
        Locked IO Pages:          0 (    0 Kb)
        Free System PTEs: 12345678 (49382712 Kb)
        Modified Pages:        10000 (40000 Kb)
        Modified PF Pages:      5000 (20000 Kb)
        NonPagedPool Usage:     1234 (4936 Kb)
        NonPagedPoolNx Usage:  56789 (227156 Kb)
        NonPagedPool Max:    2097152 (8388608 Kb)
        PagedPool Usage:      123456 (493824 Kb)
        PagedPool Max:       2097152 (8388608 Kb)
        Session Commit:        12345 (49380 Kb)
        Shared Commit:         67890 (271560 Kb)
        Special Pool:          0 (    0 Kb)
        Shared Process:        45678 (182712 Kb)
        PagedPool 0:           10000 (40000 Kb)
        PagedPool 1:            8000 (32000 Kb)
        ...
        MmTotalCommittedPages: 5000000 (20000000 Kb)
        MmTotalCommitLimit:    8000000 (32000000 Kb)
```

Watch `MmTotalCommittedPages / MmTotalCommitLimit` ratio — once it crosses 90% the OS starts trimming aggressively.

---

## 22. `!wsle` — Working Set List Entries

**Quick**: `!wsle` dumps each working set entry — Index, PFN, Address, Flags (Locked/Direct/Hashed). Combined with `!pfn` confirms which physical pages are pinned.

**Deep Dive**:

```
0: kd> .process /i <EPROC>; g; .reload /user
0: kd> !wsle 0xffffe50105a8a080
Working Set @ ffff8500a1234000
   FirstFree   123       FirstDynamic    5
   LastEntry   8765     NextSlot        345
   LastInitialized 8766
   NonDirectCount  12000
Active Pages:
  Index   PFN      Address   Flags
  005   1A2B3   00010000   Locked
  006   1A2B4   00020000   Direct
  ...
```

Each line = one WSLE. Flags distinguishes locked, direct, hashed.

---

## 23. `!pfn` — Single PFN Entry

**Quick**: `!pfn` shows one PFN database entry — flink/blink, PTE address, reference/share counts, PageLocation (Active/Standby/Modified/Free), Color, Priority.

**Deep Dive**:

```
0: kd> !pfn 0x1A2B3
    PFN 0001A2B3 at address FFFFE0000051E2C0
    flink       FFFFE0000051E2D0  blink       FFFFE0000051E2B0
    pte address  FFFFF68000080000
    reference count    1   share count    2
    PageLocation       Active       Color    1
    Priority           5
    Original PTE   8A0000001A2B3025
```

Color, priority, reference + share counts — everything `MiResolveDemandZeroFault` looks at.

---

## 24. `!memusage` — System Pages by Type

**Quick**: `!memusage` walks the entire PFN database, produces a histogram of page types (Zeroed, Free, Standby, Modified, Active, Transition, Bad). Standby column reveals largest cache footprint.

**Deep Dive**:

```
0: kd> !memusage
 loading PFN database
 loading (100% complete)
Compiling memory usage data (99% Complete).

             Zeroed:      12345 (   49380 kb)
               Free:       5678 (   22712 kb)
            Standby:     234567 (  938268 kb)
           Modified:        345 (    1380 kb)
   ModifiedNoWrite:           0 (       0 kb)
              Active:    876543 ( 3506172 kb)
           Transition:       12 (      48 kb)
                  Bad:        0 (       0 kb)
             Unknown:        0 (       0 kb)

  Building kernel map
  Finished building kernel map

Usage Summary (in Kb):
Control      Valid  Standby   Dirty  Shared  Locked  PageTables  name
ffffe000aaa  12345   23456     45    1234    0       4096        ntfs.sys mapping
...
```

The standby column reveals which files have the largest cache footprint — useful for "where did my RAM go" on servers.

---

## 25. `!filecache` — Cache Manager View

**Quick**: Lists every file held open by Cache Manager — SectionPointer, FileObject, FileName, FileSize, ValidDataLen, ActiveViews. High ActiveViews = heavy concurrent access.

**Deep Dive**:

```
0: kd> !filecache
***** Dump file cache******
Reading and sorting Shared Cache Maps ...
SectionPointer  FileObject              FileName
ffffe5010b1234  ffffe5010b5678          \Users\me\large.dat
   FileSize: 1073741824 bytes
   ValidDataLen: 1073741824 bytes
   ActiveViews: 2
   ...
```

Watch ActiveViews — large counts indicate heavy concurrent access.

---

## 26. `dx` — Modern Data Model Queries

**Quick**: Full LINQ-style queries, type-aware, chains results into tables. Far more powerful than legacy `dt`/`dq`.

**Deep Dive**:

```
0: kd> dx -r1 @$cursession.Processes.Where(p => p.Name == "notepad.exe")
0: kd> dx -g Debugger.Sessions[0].Processes.Select(p => new { Name = p.Name, Pid = p.Id, Mem = p.Memory.CommitSize })
0: kd> dx -r1 @$curprocess.Memory.Regions.Where(r => r.Protection == "PAGE_EXECUTE_READWRITE")
```

`dx` is available Win 10 1607+. WinDbg Preview ships with more dx-driven scripts; legacy WinDbg is underpowered.

---

## 27. Worked Example — Diagnosing a Heap Leak

**Quick**: Sequence: identify largest heap → find dominant size class → list every allocation of that size → sample one and unwind its stack. The frame containing the allocation is the leak's origin.

**Deep Dive**:

```
0:000> !heap -s
                                                     NumSeg   ...
 Heap     Flags   Reserv  Commit  Virt   Free  List  count   ...
00000211`12340000 00000002    1024    220    1024    33     5    1    0
0000022a`87654000 00000002  102400  98760  102400    12     8   45    0  <-- huge

0:000> !heap -stat -h 0000022a`87654000
heap @ 0000022a`87654000
group-by: TOTSIZE max-display: 20
    size     #blocks  total      %
    0x80    [00006789] 0x35F480   58%   <-- 26,505 blocks of 128 B
    ...

0:000> !heap -flt s 0x80
    Allocated Size      Stack
    0000022a`87655010   ...
    0000022a`876550a0   ...
    ...

0:000> .frame /r 4
0:000> kn 5
 # Child-SP          RetAddr           Call Site
00 00000091`1234e9c0 00007ff8`81234567 leaky.dll!Foo::Acquire+0x12
01 00000091`1234e9d0 00007ff8`82345678 leaky.dll!Bar::Refresh+0x45
```

Steps:
1. `!heap -s` → identify largest heap by Commit
2. `!heap -stat -h <heap>` → find dominant size class
3. `!heap -flt s <size>` → list every allocation of that size
4. `!heap -p -a <addr>` → unwind allocation stack trace
5. The frame containing the allocation = leak origin

---

## 28. Mm Globals Visible from dx

**Quick**: Key memory manager globals accessible via `dx` — `MmHighestUserAddress`, `MmTotalCommittedPages`, `MmTotalCommitLimit`, `MmAvailablePages`, `MmPteBase`, `MmPagedPoolStart`.

**Deep Dive**:

```
0: kd> dx (void*)@$nt.MmHighestUserAddress         // top of user VAS
0: kd> dx (long)@$nt.MmTotalCommittedPages          // current commit charge
0: kd> dx (long)@$nt.MmTotalCommitLimit             // commit limit
0: kd> dx (long)@$nt.MmAvailablePages               // free physical pages
0: kd> dx (void*)@$nt.MmPteBase                     // self-map base for PTE computation
0: kd> dx (void*)@$nt.MmPagedPoolStart              // paged pool VA range start
0: kd> dx -r2 (nt!_MMSUPPORT_FULL*)@$nt.MmProcessList.Flink  // process Mm support
```

These globals are the bedrock of every memory diagnostic — knowing them by name lets you script analyses without depending on extension commands.

---

## 29. Code — `lab_target.cpp`

**Quick**: Target-side helper that allocates regions with distinct protections (RW, RX, Reserved-NoAccess, Mapped Section) for studying with attached WinDbg. Deterministic VAD set for lab exercises.

**Deep Dive**:

```cpp
// cl /W4 /EHsc lab_target.cpp
#include <windows.h>
#include <stdio.h>

int main(void) {
    printf("PID = %lu  attach now and press Enter\n", GetCurrentProcessId());  // print PID for debugger
    getchar();                                       // pause — attach WinDbg here

    // Allocate 4 distinct regions with different protections
    PVOID r1 = VirtualAlloc(NULL, 0x10000, MEM_RESERVE | MEM_COMMIT,
                            PAGE_READWRITE);          // RW region
    PVOID r2 = VirtualAlloc(NULL, 0x10000, MEM_RESERVE | MEM_COMMIT,
                            PAGE_EXECUTE_READ);       // RX region (code)
    PVOID r3 = VirtualAlloc(NULL, 0x10000, MEM_RESERVE,
                            PAGE_NOACCESS);           // reserved only, no commit
    DWORD oldP;
    VirtualProtect(r1, 0x1000, PAGE_GUARD | PAGE_READWRITE, &oldP);  // add guard page

    // Create a named section and map it
    HANDLE hMap = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL,
                                     PAGE_READWRITE, 0, 0x10000,
                                     L"Global\\LabSec");   // pagefile-backed section
    PVOID r4 = MapViewOfFile(hMap, FILE_MAP_WRITE, 0, 0, 0);  // mapped section view

    printf("RW         : %p\n", r1);                 // !vad → Private READWRITE
    printf("RX         : %p\n", r2);                 // !vad → Private EXECUTE_READ
    printf("RES NoAcc  : %p\n", r3);                 // !vad → Private NOACCESS (reserved)
    printf("Mapped Sec : %p\n", r4);                 // !vad → Mapped READWRITE
    printf("press Enter to exit\n");
    getchar();                                        // keep alive for inspection

    UnmapViewOfFile(r4);                              // unmap section
    CloseHandle(hMap);                                // close section handle
    VirtualFree(r1, 0, MEM_RELEASE);                  // free RW region
    VirtualFree(r2, 0, MEM_RELEASE);                  // free RX region
    VirtualFree(r3, 0, MEM_RELEASE);                  // free reserved region
    return 0;
}
```

Inside attached kd:
- `!vad` → shows four VADs corresponding to four allocations
- `!pte` on r1 → demand-zero PTEs (`Valid=0` because never touched)
- `!pte` on r4 → ProtoTransition with prototype PTE residing in section's `_SEGMENT`
- `dt nt!_CONTROL_AREA` on section's CA (from `dt nt!_MMVAD <vad-addr>`) → `Image=0`, `File=0`, `NumberOfMappedViews=1`

This four-region target is the standard lab pattern for memory teaching.

---

## 30. Version Differences

**Quick**: WinDbg capabilities vary significantly across versions — `dx` requires Win 10 1607+, `!heap -triage` added in Win 10, Segment Heap support added in Win 10.

| Command | Win 7 / Vista WinDbg | Win 10 WinDbg | WinDbg Preview / x |
|---------|---------------------|---------------|-------------------|
| `!address` | basic | full categorization | full + DML colors |
| `!heap -triage` | no | yes | yes |
| `dx` | no | yes (Win 10 1607+) | yes (improved) |
| `!pte` | yes (fixed self-map base) | yes (uses MmPteBase) | yes |
| `!vad <addr>` | yes | yes | yes + tree visualization |
| `!poolused 0x8` (large pool) | no | yes | yes |
| `!heap` (Segment Heap) | n/a | yes | yes |

WinDbg Preview (now "WinDbg" on the Store) ships with vastly more dx-driven scripts; legacy WinDbg is still in WDK but underpowered.

---

## 31. Pitfalls

1. **`!pte` against a stale `.process`**. If you forget `.process /i; g; .reload /user`, you're looking at the wrong CR3 and every PTE address is garbage.
2. **`!pool` returns wrong block on tag conflicts**. Two drivers using the same 4-byte tag confuse `!pool` and `!poolused`. Standardize tags.
3. **`!heap -p` requires page heap**. Without `gflags +ust`, the call-stack is empty.
4. **Live-kd against high-load system stalls**. `!memusage` walks the entire PFN database; on multi-TB RAM machines it takes minutes.
5. **`!vm 1` is heavy**. It serializes Mm structures; never run on a live latency-sensitive production system.
6. **`dt nt!_MMVAD <addr>` shows the union flat**. Use `dt -b nt!_MMVAD` to get bit-field formatting; the default elides the bit-fields.
7. **VA-to-VAD is per-process**. A user VA only resolves through the right process's CR3 / VadRoot.
8. **`!heap -triage` may flag false positives on Segment Heap**. Some legitimate dynamic patches look corrupt to the legacy validator.

---

## 32. Bonus — WinDbg Memory Cheat Sheet

| Category | Command | Purpose |
|----------|---------|---------|
| **VA Translation** | `!pte <VA>` | Decode PTE for any VA |
| | `!pa <phys>` | Physical address details |
| | `!ptov <PFN>` | Reverse-map PFN → VA |
| **VAD** | `!vad` | Full VAD tree |
| | `!vad <addr>` | VAD for one VA |
| | `!address` | Categorized region map |
| | `!address -summary` | Quick "where is my memory" |
| **Pool** | `!pool <addr>` | Pool block identification |
| | `!pool <addr> 2` | Verbose (adjacent blocks) |
| | `!poolused 2` | Tag stats sorted by NP bytes |
| | `!poolfind 'tag'` | Find all allocs with tag |
| **Heap** | `!heap -s` | All heaps summary |
| | `!heap -h <handle>` | One heap detail |
| | `!heap -p -a <addr>` | PageHeap stack trace |
| | `!heap -stat` | Allocation size stats |
| | `!heap -flt s <size>` | Filter by size |
| | `!heap -triage` | Auto heap corruption check |
| **Working Set** | `!wsle <EPROC>` | Working set list entries |
| | `!memusage` | Per-process WS usage |
| **PFN** | `!pfn <PFN>` | Single PFN entry |
| | `!memusage 1` | PFN database histogram |
| **System** | `!vm 1` | System-wide memory summary |
| | `!filecache` | Cache Manager file list |
| | `!verifier` | Driver Verifier status |
| **Data Model** | `dx -r1 @$cursession.Processes` | Process list |
| | `dx @$curprocess.Memory.Regions` | Memory regions |
| | `dx (long)@$nt.MmTotalCommittedPages` | Commit charge |
| **Context** | `.process /i <EPROC>; g` | Switch process context |
| | `.reload /user` | Reload user symbols |

---

## 33. Bonus — Quick Revision Table

| # | Topic | One-liner |
|---|-------|-----------|
| 1 | VA → physical | `!pte` decodes PTE via self-map; `!address` via VAD tree — complementary views |
| 2 | VAD inspection | `!vad` = full tree, `!address` = categorized, `dt nt!_MMVAD` = raw |
| 3 | Pool analysis | `!pool` = block ID, `!poolused` = tag stats, `!poolfind` = enumerate |
| 4 | Heap analysis | `!heap -s/-h/-p/-stat/-flt/-triage` — full user-mode heap toolkit |
| 5 | Working set | `!wsle` = per-entry, `!memusage` = per-process WS |
| 6 | File cache | `!filecache` = Cache Manager file list with ActiveViews |
| 7 | PFN | `!pfn` = one entry, `!memusage 1` = histogram |
| 8 | VM summary | `!vm 1` = system-wide triage; watch commit ratio > 90% |
| 9 | DML/dx | `dx` = LINQ-style queries, type-aware, grid output |
| 10 | One-liners | `.for` loops, `!for_each_module` for scripted analysis |
| 11 | VMMap | GUI VAD viewer, snapshot diff, type histogram |
| 12 | RAMMap | System-wide physical memory — standby/modified by file |
| 13 | Practical patterns | Leak=diff snapshots, corruption=PageHeap, VA=`!address` |
| 14 | vquery_addr.cpp | User-mode `!address` reproduction via `VirtualQueryEx` |
| 15 | !pte detailed | PXE/PPE/PDE/PTE decode — flags K/R/W/V/E/D/A/U/X |
| 16 | !vad detailed | AVL tree with Level, Start/End VPN, Commit, Type, Protect |
| 17 | !address detailed | Full region map with Usage (TEB/Stack/Heap/Image/PEB) |
| 18 | !pool detailed | Tag, size, previous size, Allocated/Free state |
| 19 | !poolused detailed | Sort args: 2=NP bytes, 4=paged, 5=alloc count |
| 20 | !heap detailed | NTHeap + Segment Heap, `-triage` for corruption |
| 21 | !vm detailed | Physical/pagefile/pool/commit/available — full breakdown |
| 22 | !wsle detailed | Index/PFN/Address/Flags per working set entry |
| 23 | !pfn detailed | flink/blink/ref/share/PageLocation/Color/Priority |
| 24 | !memusage detailed | PFN histogram — Zeroed/Free/Standby/Modified/Active |
| 25 | !filecache detailed | SectionPointer/FileObject/FileName/ActiveViews |
| 26 | dx detailed | LINQ: `.Where()`, `.Select()`, grid output with `-g` |
| 27 | Heap leak worked | `!heap -s → -stat → -flt s → -p -a` → stack trace = origin |
| 28 | Mm globals | `MmTotalCommittedPages`, `MmPteBase`, `MmAvailablePages` |
| 29 | lab_target.cpp | 4-region lab target — RW, RX, Reserved, Mapped Section |
| 30 | Version differences | `dx` Win 10 1607+, `-triage` Win 10+, Segment Heap Win 10+ |
| 31 | Pitfalls | 8 — stale `.process`, tag conflicts, no PageHeap, heavy `!memusage` |

---

## Diagrams

![WinDbg Memory Commands Overview](assets/Lesson-10-windbg-memory-commands.svg)

![Diagnostic Workflows](assets/Lesson-10-diagnostic-workflows.svg)
