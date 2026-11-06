# Lesson 03 — Paging & PTE

> **Module 4 — Memory Management**
> Understand 4-level paging on x64 (PML4 → PDPT → PD → PT), PTE bits, hardware vs software PTEs, and the page fault handling chain.

---

## 1. 4-Level Translation

A 48-bit VA is split:

```
[ PML4 idx 9 ][ PDPT idx 9 ][ PD idx 9 ][ PT idx 9 ][ offset 12 ]
   bits 47-39   bits 38-30  bits 29-21  bits 20-12   bits 11-0
```

- **CR3** points to a PML4 (Page Map Level 4) page.
- **PML4** has 512 entries; index by bits 47-39 of VA.
- **PML4E** points to a PDPT (Page Directory Pointer Table).
- **PDPT** has 512 entries; index by bits 38-30.
- **PDPTE** points to a PD or directly to a **1 GB page**.
- **PDE** points to PT or directly to a **2 MB page**.
- **PTE** points to a **4 KB page**.
- Each entry is **8 bytes**.

---

## 2. PTE Bits (`_MMPTE_HARDWARE`)

```
bit 0    Valid (Present)         page is in RAM
bit 1    Write
bit 2    Owner                   1=user, 0=supervisor
bits 3-4 PWT, PCD                cache settings
bit 5    Accessed                CPU sets on access
bit 6    Dirty                   CPU sets on write
bit 7    PAT/LargePage
bit 8    Global                  not flushed on CR3 switch (with PCID)
bits 9-11 Software available
bits 12-51 Page Frame Number     physical page number
bit 52   ProtoTransition (sw)
bit 53   Write (alt) (sw)
bit 54   CopyOnWrite (sw)
bit 56-58 ProtectKey (PKU)
bit 63   NoExecute (NX)          enforces DEP
```

---

## 3. Software PTE Variants

When `Valid=0`, the PTE is "software" — kernel uses bits to encode state:

- **Demand-Zero PTE:** zeroed, PFN=0; page fault → allocate, zero, mark valid.
- **Prototype PTE:** PFN points to a Prototype PTE (in a section's `_SEGMENT.PrototypePtes`); shared mappings.
- **Transition PTE:** page is on Standby/Modified list; Transition bit set; kernel can reclaim cheaply.
- **Pagefile PTE:** page in pagefile; bits encode pagefile index + offset.

---

## 4. Page Fault Flow

The interrupt vector 14 (`#PF`) is taken at the CPU's current privilege level. `KiPageFault` (in ntoskrnl) saves the trap frame, reads CR2 into the trap's `FaultAddr` and dispatches the 4-bit error code: bit 0 = P (page present), bit 1 = W (write attempt), bit 2 = U (user-mode), bit 3 = R (reserved-bit violation), bit 4 = I (instruction fetch — used by NX). The decoded reason flows into `MmAccessFault(StoreInstruction, VirtualAddress, AccessMode, TrapInfo)`, which is the central dispatcher. `MmAccessFault` first calls `MiCheckVirtualAddress` to map the VA to its VAD and to the PTE address (the PTE is itself a virtual address through Windows' self-map: PML4 entry 0x1ED — `nt!MmPteBase` — points back at the PML4, so any PTE can be computed as `MmPteBase + (VA >> 12) * 8`). The fault is then re-classified using the on-disk PTE bits combined with the VAD's intent. Mm holds the working set push-lock during the resolution to serialize against the working set manager.

If the resolved page requires I/O (file-backed image, mapped file, pagefile), `MmAccessFault` raises a collided-fault flag in the PFN and issues a paging I/O to the storage stack; the thread is put on a `KEVENT` until the I/O completes, at which point the PTE is rewritten valid and the instruction is retried. While the I/O is in flight, any other thread that takes the same fault is parked on the same event — only one transfer per page.

```
CPU: detects PTE.Valid=0 or permission mismatch
  → raises #PF (vector 14) with CR2=faulting VA, error code (P,W,U,R,I)

Kernel: KiPageFault → MmAccessFault
  decodes faulting PTE state:
  
  case Valid=0, demand-zero:
    allocate physical page (zero list preferred)
    fill PTE: Valid=1, PFN, RW
    return → CPU retries
  
  case Valid=0, prototype:
    look up Prototype PTE in section subsection
    if prototype is on standby → reclaim (transition)
    else → in-page from file (CcPinRead)
  
  case Valid=0, pagefile:
    in-page from pagefile (NtReadFile to pagefile.sys)
  
  case Valid=0, transition:
    reclaim from standby/modified list
  
  case Valid=1, copy-on-write:
    duplicate page, new PTE with Write=1
  
  case Valid=1, no permission:
    STATUS_ACCESS_VIOLATION → SEH

  case anything invalid:
    STATUS_ACCESS_VIOLATION → SEH or crash
```

---

## 5. PFN

When PTE is valid, bits 12-51 = **Page Frame Number** = physical page index. The PFN database (`nt!MmPfnDatabase`) has an entry per PFN with metadata.

---

## 6. TLB

CPUs cache VA → PA translations in TLB (Translation Lookaside Buffer).

- Modifying PTE requires TLB invalidation: `INVLPG <addr>` for one VA, or new CR3 for all (most).
- `INVPCID` (with PCID enabled) does selective invalidation by Process Context ID.
- Cross-CPU TLB shootdown: kernel sends IPI (`KiFlushSingleTlb`/`KiFlushEntireTlb`) to other CPUs.

---

## 7. Large Pages

**2 MB pages** (`PDE.PSE=1`) — saves a level of translation, fewer TLB misses.
**1 GB pages** (`PDPTE.PSE=1`) — even bigger.

Use:

```c
SIZE_T size = 2 * 1024 * 1024;   // 2 MB aligned
PVOID p = VirtualAlloc(NULL, size, MEM_COMMIT | MEM_RESERVE | MEM_LARGE_PAGES, PAGE_READWRITE);
```

Requires `SeLockMemoryPrivilege`. Best for big working sets (databases, in-memory caches).

---

## 8. CR3, PCID, KPTI

- **CR3** holds PML4 address + (with PCID enabled) Process Context ID.
- **PCID** lets the TLB cache multiple processes' translations simultaneously, reducing flushes.
- **KPTI** (Kernel Page Table Isolation, Meltdown mitigation): two CR3 per thread (user + kernel), switched on syscall.

---

## 9. Inspecting

```
0: kd> !pte 0x12345678
                                           VA 12345678
PXE at FFFFF6FB7DBED000  PPE at FFFFF6FB7DA00048  PDE at FFFFF6FB400000F0  PTE at FFFFF6800001A2B8
contains 0000000000000000  contains 0000000000000000  contains 0000000000000000  contains 0000000000000000
0: kd> dq @cr3 L4         ; first 4 PML4 entries
0: kd> !ptov <PFN>        ; PFN to virtual address
0: kd> !pa <addr>         ; physical address
```

---

## 10. Practical Implications

- **Mitigation bypass:** making a page RWX requires `VirtualAlloc` or `VirtualProtect` with `PAGE_EXECUTE_*`. EDRs alarm on this.
- **VirtualProtect** to flip W↔X is signal of shellcode unpacking.
- **Large pages** require manual privilege grant; typically reserved to specific server workloads.

---

## 11. Deep Dive — 1 GB / 2 MB Pages (Huge Pages)

When PSE (Page Size Extension) bit is set in a PDPT or PD entry, that entry directly maps a 1 GB or 2 MB physical page — no PD or PT lookup needed.

Benefits:

- Fewer TLB entries used → better cache.
- Fewer page-walk cycles on miss.
- Windows uses 2 MB pages for kernel/HAL/large drivers automatically; 1 GB pages reserved for some specific scenarios.

User app can request via `VirtualAlloc(..., MEM_LARGE_PAGES, ...)` — requires `SeLockMemoryPrivilege`.

---

## 12. LA57 — 5-Level Paging (Win 10 1809+ on Ice Lake+)

When `CR4.LA57 = 1`, virtual addresses become 57-bit canonical:

```
[ PML5 9 ][ PML4 9 ][ PDPT 9 ][ PD 9 ][ PT 9 ][ offset 12 ]
```

Adds another level of indirection. Detected via `CPUID.07h.ECX[16]`. Windows kernel chooses 4- or 5-level at boot; `ntkrla57.exe` is the 5-level kernel.

---

## 13. PCID and INVPCID

Process Context Identifier (12-bit tag stored in low 12 bits of CR3):

- **Pre-PCID:** any CR3 switch flushes all TLB.
- **With PCID:** each TLB entry is tagged with PCID; switching to a different PCID doesn't flush.
- **INVPCID** instruction does selective invalidation.
- KPTI uses PCID heavily — each thread has 2 PCIDs (user / kernel) and switches between them.

---

## 14. Software PTE State — Quick Decoder

```
Valid=1                       → hardware PTE → read PFN, done
Valid=0, Prototype=1          → PFN is index in section's Prototype array
Valid=0, Transition=1         → page on Standby/Modified list (reclaim)
Valid=0, Protection=Demand-zero → allocate zero page, set Valid=1
Valid=0, all bits zero        → never accessed; demand-zero from VAD
Valid=0, encoded pagefile     → in-page from pagefile.sys
Anything else with PROTECT bits zero → STATUS_ACCESS_VIOLATION
```

---

## 15. Hardware Page Walk Example

VA `0x00007FF6_12345678` (canonical user-mode):

```
PML4 idx = bits 47-39 = 0xFF
PDPT idx = bits 38-30 = 0x1FC
PD idx   = bits 29-21 = 0x089
PT idx   = bits 20-12 = 0x145
offset   = bits 11-0  = 0x678
```

CPU caches each level read in TLB / PWC. Misses are expensive (memory reads to walk page tables).

---

## 16. Self-Map — The Recursive PTE Trick

Windows installs PML4 entry 0x1ED (the entry index Mm picked at boot, then KASLR-randomized) to point back at the PML4 page itself. This single fixup makes every page-table page reachable as an ordinary virtual address — no need for an "iomap" or paged-pool window. The trick is:

- A normal PML4 entry points at a PDPT page (4 KB) holding 512 PDPT entries.
- The self-mapping PML4 entry points at the PML4 itself, so the MMU walks `PML4[0x1ED]` -> PML4 -> `PDPT[index]` -> ... and treats the PML4 as the next level.
- Walking N levels (with N levels of self-redirection along the way) makes the MMU stop at level (4-N) of the original walk.

The deterministic formulas:

```
PXE_for(VA) = MmPxeBase + (VA >> 39) * 8         // PML4 entry
PPE_for(VA) = MmPpeBase + (VA >> 30) * 8         // PDPT entry
PDE_for(VA) = MmPdeBase + (VA >> 21) * 8         // PD entry
PTE_for(VA) = MmPteBase + (VA >> 12) * 8         // PT entry
```

With pre-Win 10, `MmPteBase` was the constant `0xFFFFF68000000000`. Since Win 10 1607, KASLR randomizes the self-map slot at boot, so `MmPteBase` is a global Mm exports and `!pte` reads.

The self-map is per-process because the PML4 is per-process: when CR3 changes (context switch), the recursion lands on the new process's tables. A kernel routine wanting to dereference another process's PTE must `KeStackAttachProcess` first, or compute the PTE address by hand against the target's PML4 page.

---

## 17. Page Fault — Full Classification

Every page fault has a 4-bit error code on x64 that classifies the cause:

| Bit | Name | Meaning when set |
|-----|------|-----------------|
| 0 | P | Page-level protection violation (PTE present but not allowed) |
| 1 | W | Write attempt |
| 2 | U | User-mode access |
| 3 | R | Reserved bits in PTE set incorrectly |
| 4 | I | Instruction fetch |
| 5 | PK | Protection key violation (PKU) |
| 6 | SS | Shadow-stack violation (CET) |
| 15 | SGX | Inside SGX enclave |

The combinations encode the cause:

| (P,W,U,I) | Meaning |
|-----------|---------|
| 0,0,1,0 | User read of not-present page (demand-zero, file-backed, paged out, or AV) |
| 0,1,1,0 | User write to not-present page |
| 0,0,1,1 | User instruction fetch to not-present (typical shellcode fault) |
| 1,0,1,0 | User read to present page lacking R (rare; protection mismatch) |
| 1,1,1,0 | User write to present page lacking W (COW candidate) |
| 1,0,1,1 | User instruction fetch to NX page (DEP enforcement) |
| 0,0,0,0 | Supervisor read of not-present (kernel paging or invalid kernel ptr) |
| 1,1,0,0 | Kernel write to read-only page (driver bug; bug-check 0xBE) |

`MmAccessFault` switches on this classification combined with the PTE's software bits to choose the resolution path. The C interface from `KiPageFault` is:

```c
NTSTATUS MmAccessFault(
    ULONG_PTR FaultStatus,        // CR2 + error code packed
    PVOID VirtualAddress,         // faulting VA
    KPROCESSOR_MODE PreviousMode, // KernelMode or UserMode
    PVOID TrapInformation         // trap frame, for retry
);
```

---

## 18. Software PTE — Full State Encoding

When `PTE.Valid=0`, the upper bits encode the software state. The kernel uses a union of bit-fields:

```
_MMPTE union (one 64-bit word, interpretation depends on flags)

_MMPTE_HARDWARE      (Valid=1, normal mapping)
  bit 0     : Valid (=1)
  bit 1     : Write
  bit 2     : Owner (U/S)
  bit 5     : Accessed
  bit 6     : Dirty
  bit 7     : LargePage
  bit 8     : Global
  bits 12-51: PageFrameNumber
  bit 63    : NoExecute

_MMPTE_TRANSITION    (Valid=0, Prototype=0, Transition=1)
  bits 0-4  : protection (decoded as MM_PROTECT_*)
  bit 10    : Transition (=1)
  bit 11    : Prototype (=0)
  bits 12-51: PageFrameNumber (page is on standby/modified list)

_MMPTE_PROTOTYPE     (Valid=0, Prototype=1)
  bit 10    : Prototype (=1)
  bit 14    : ReadOnly (if proto is read-only)
  bits 15-47: ProtoAddress (offset to the prototype PTE)
  bit 63    : DemandFillProto

_MMPTE_SOFTWARE      (Valid=0, Prototype=0, Transition=0)
  bits 0-4  : protection
  bits 5-9  : PageFileLow
  bit 11    : PageFileReserved
  bits 12-31: PageFileHigh
  bits 32-47: PageFileNumber
                                       ; demand-zero if all bits 12-47 are 0

_MMPTE_SUBSECTION    (Valid=0, Prototype=1, special encoding)
  bits 16-49: SubsectionAddress
  bit 63    : SubsectionAddressOffset
```

The state machine:

```
                        +---------------+
                        | PTE.Valid==1  |
                        | hardware PTE  |   <- MMU walks this directly
                        +-------+-------+
                                | trim
                                v
                        +---------------+
                        | Transition    |  Valid=0, Trans=1
                        | (on standby   |  PFN still valid in DB
                        |  or modified) |  cheap reclaim possible
                        +---+-------+---+
                            |       | demanded
                            |       v
                            |  +-------------+
                            |  | Soft fault  | -> set Valid=1, fix PFN
                            |  +-------------+
                            | discarded
                            v
                        +---------------+
                        | Page-file PTE |  Valid=0, encoded pf slot
                        +-------+-------+
                                | demanded
                                v
                        +---------------+
                        | Hard fault    | -> in-page from pagefile.sys
                        | (paging I/O)  |
                        +---------------+

  +---------------+    +---------------+    +--------------+
  | Prototype PTE | -> | Proto encodes | -> | Hard or soft |
  | (file-backed) |    | the truth     |    | fault as ↑   |
  +---------------+    +---------------+    +--------------+

  +-------------------+  Valid=0, all zero (the VAD says "demand zero")
  | Demand-zero PTE   |  fault -> grab a zero page, set Valid=1
  +-------------------+
```

---

## 19. `MiResolveDemandZeroFault` Walkthrough

Demand-zero is the cheapest fault path. The sequence inside `MmAccessFault`:

1. `MiCheckVirtualAddress(Va, &Vad, &PointerProtoPte)` returns the VAD.
2. VAD says `VadType=VadNone` and the PTE is software with PFN=0 and protection bits != 0 → demand-zero.
3. Call `MiResolveDemandZeroFault(Va, PointerPte, Process, OldIrql)`:
4. Acquire PFN database lock (a spin lock).
5. Pop a page off `MmZeroedPageListHead` (fast: head pointer + linked-list pop). If the list is empty, fall back to `MmFreePageListHead` and zero the page synchronously via `KeZeroPages`.
6. Bump `_MMPFN.ShareCount` to 1, `_MMPFN.PageLocation = Active`.
7. Build a hardware PTE: `PTE.Valid=1`, `.Write=(vad allows)`, `.Owner=1 (user)`, `.PFN=picked`, `.Accessed=1`.
8. Write the PTE atomically with `InterlockedExchange64`.
9. Insert a WSLE entry pointing at this PFN into the process's working set.
10. Release the PFN lock.
11. Return; `KiPageFault` retries the faulting instruction; CPU re-walks PTE; Valid=1 now; load completes.

Total cost: ~1-3 microseconds on contemporary hardware. The actual zero step is amortized — the zero-page thread (`MiZeroPageThread`, priority 0) zeros pages in the background and feeds `MmZeroedPageListHead`. Hot demand-zero paths almost never zero synchronously.

---

## 20. `MiCopyOnWrite` Walkthrough — COW Path

When a process writes to a `PAGE_WRITECOPY` page (or a forked private page), the PTE has `Write=0` and `CopyOnWrite=1`. The write traps with error code (P=1,W=1,U=1):

1. `MmAccessFault` checks PTE bits; sees `CopyOnWrite=1`.
2. Calls `MiCopyOnWriteEx(Va, PointerPte, Process)`.
3. Allocates a fresh page via `MiRemoveAnyPage(Color)` (zero or free list).
4. Maps the source page temporarily via `MiMapPageInHyperSpace` (per-CPU temporary mapping).
5. `RtlCopyMemory` copies 4096 bytes from source to new page.
6. Decrements `_MMPFN.ShareCount` of the source PFN; if it reaches 0 the source goes onto the standby list.
7. Writes a fresh hardware PTE for the process: `Valid=1`, `Write=1`, `CopyOnWrite=0`, `PFN=new`.
8. Charges commit (this is the moment private commit gets recorded — COW is "lazy commit").
9. Returns; instruction retries.

If commit charging fails (`MmTotalCommittedPages` would exceed `MmTotalCommitLimit`), the COW fails with `STATUS_COMMITMENT_LIMIT` — the user-mode write raises `STATUS_ACCESS_VIOLATION` (or `STATUS_IN_PAGE_ERROR` depending on context). This is why memory-tight systems sometimes "lose" writes to mapped files on private writeback.

---

## 21. TLB Management

Every PTE rewrite must be paired with a TLB invalidation, or the CPU will keep using the stale translation. Windows abstracts this through `KeFlushSingleTb` / `KeFlushEntireTb`:

| Routine | Granularity | Cost |
|---------|------------|------|
| `KeFlushSingleTb(Va, AllProcessors, ...)` | one VA | INVLPG locally + IPI to other CPUs |
| `KeFlushEntireTb` | entire TLB | rewrite CR3 locally + IPI broadcast |
| `KeFlushMultipleRangeTb` | multiple VAs | batched INVLPG + IPI |
| `KeInvalidateRangeAllCaches` | flushes I-cache + D-cache + TLB | for self-modifying code |

The IPI broadcast is what makes TLB shootdowns expensive — every other CPU is interrupted, must flush its TLB, and acknowledge. A heavily-mutated address space (e.g. a `VirtualProtect` storm) can become CPU-bound on shootdowns. PCID mitigates this: with PCID, a CR3 swap doesn't flush, but explicit invalidations still must broadcast.

`INVPCID` (with PCID enabled and `CR4.PCIDE=1`) supports selective invalidation by PCID — useful for syscall paths that want to drop their kernel translations without flushing the user-mode entries.

---

## 22. Code in Practice — `pte_walk.cpp`

To watch the page-fault path from user-mode you can manufacture one deterministically: reserve a region as `PAGE_NOACCESS`, touch it under SEH so the AV is caught instead of crashing the process, then flip the page to `PAGE_READWRITE` with `VirtualProtect` and touch it again — the second access is the demand-zero fault that turns the PTE valid.

```cpp
// cl /W4 /EHa pte_walk.cpp
#include <windows.h>
#include <stdio.h>
#include <excpt.h>

int main(void) {
    SIZE_T page = 0x1000;
    PVOID p = VirtualAlloc(NULL, page, MEM_RESERVE | MEM_COMMIT,
                           PAGE_NOACCESS);
    if (!p) { printf("VirtualAlloc: %lu\n", GetLastError()); return 1; }

    volatile BYTE* b = (volatile BYTE*)p;
    DWORD code = 0;

    __try {
        b[0] = 0x41;                // expect AV — PTE Valid=0, VAD=NoAccess
    } __except (code = GetExceptionCode(), EXCEPTION_EXECUTE_HANDLER) {
        printf("first touch: caught 0x%08lX (NoAccess)\n", code);
    }

    DWORD oldProt = 0;
    if (!VirtualProtect(p, page, PAGE_READWRITE, &oldProt)) {
        printf("VirtualProtect: %lu\n", GetLastError()); return 1;
    }
    printf("oldProt was 0x%lX, now PAGE_READWRITE\n", oldProt);

    b[0] = 0x42;                    // soft demand-zero fault; PTE -> Valid=1
    printf("second touch ok, byte=0x%02X\n", b[0]);

    VirtualFree(p, 0, MEM_RELEASE);
    return 0;
}
```

Observe that the first store raises `STATUS_ACCESS_VIOLATION` (`0xC0000005`) because the VAD's Protection field reads NoAccess and the PTE is invalid with no demand-zero intent. After `VirtualProtect` the VAD permits write and the PTE is rewritten as a demand-zero PTE (Valid=0, Protection=ReadWrite, PFN=0); the second store takes a soft fault that `MiResolveDemandZeroFault` services by pulling a zeroed page from `MmZeroedPageListHead`, filling in the PFN, and setting Valid=1 — no I/O, microsecond cost. The `PAGE_GUARD` flag works similarly but auto-clears after the first hit and raises `STATUS_GUARD_PAGE_VIOLATION` (`0x80000001`) instead of an AV — that is how stack guard pages auto-extend.

---

## 23. Code in Practice — `pte_state.cpp`

A driver — or any caller with `SeDebugPrivilege` and read access to `\Device\PhysicalMemory` — can compute the PTE address of any virtual page deterministically using the self-map formulas. The function below is the user-mode equivalent: it requests `MemoryWorkingSetExInformation` for a single VA, which is the closest the public API exposes to the per-PTE state seen by `MiResolveProtoPteFault`. The bit-field returned (`VirtualAttributes`) encodes Valid, Shared, ShareCount, Win32Protection, Node, Locked, LargePage, Bad, Priority — enough to classify each page without WinDbg.

```cpp
// cl /W4 /EHsc pte_state.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#pragma comment(lib, "ntdll.lib")

#define MemoryWorkingSetExInformation 4

typedef union _MEMORY_WORKING_SET_EX_BLOCK {
    ULONG_PTR Flags;
    struct {
        ULONG_PTR Valid          : 1;
        ULONG_PTR ShareCount     : 3;
        ULONG_PTR Win32Protection: 11;
        ULONG_PTR Shared         : 1;
        ULONG_PTR Node           : 6;
        ULONG_PTR Locked         : 1;
        ULONG_PTR LargePage      : 1;
        ULONG_PTR Priority       : 3;
        ULONG_PTR Reserved       : 7;
        ULONG_PTR SharedOriginal : 1;
        ULONG_PTR Bad            : 1;
        ULONG_PTR Win32GraphicsProtection : 4;
        ULONG_PTR ReservedUlong  : 24;
    };
} MEMORY_WORKING_SET_EX_BLOCK;

typedef struct _MEMORY_WORKING_SET_EX_INFORMATION {
    PVOID VirtualAddress;
    MEMORY_WORKING_SET_EX_BLOCK u1;
} MEMORY_WORKING_SET_EX_INFORMATION;

int main(void) {
    SIZE_T sz = 0x1000;
    PVOID p = VirtualAlloc(NULL, sz * 4, MEM_RESERVE | MEM_COMMIT,
                           PAGE_READWRITE);
    if (!p) return 1;

    MEMORY_WORKING_SET_EX_INFORMATION wsx[4];
    for (int i = 0; i < 4; i++) wsx[i].VirtualAddress = (PBYTE)p + i * sz;
    ((volatile BYTE*)p)[0]            = 1;     // page 0 touched
    ((volatile BYTE*)p)[sz * 2]       = 1;     // page 2 touched

    NTSTATUS s = NtQueryVirtualMemory(GetCurrentProcess(), NULL,
        (MEMORY_INFORMATION_CLASS)MemoryWorkingSetExInformation,
        wsx, sizeof(wsx), NULL);
    if (s != 0) { printf("query: 0x%08lX\n", s); return 1; }

    for (int i = 0; i < 4; i++) {
        printf("page %d %p valid=%llu share=%llu prot=0x%llx node=%llu "
               "locked=%llu large=%llu bad=%llu\n",
               i, wsx[i].VirtualAddress,
               (ULONG64)wsx[i].u1.Valid,
               (ULONG64)wsx[i].u1.ShareCount,
               (ULONG64)wsx[i].u1.Win32Protection,
               (ULONG64)wsx[i].u1.Node,
               (ULONG64)wsx[i].u1.Locked,
               (ULONG64)wsx[i].u1.LargePage,
               (ULONG64)wsx[i].u1.Bad);
    }
    VirtualFree(p, 0, MEM_RELEASE);
    return 0;
}
```

Pages 0 and 2 print `valid=1` with a non-zero `Win32Protection`; pages 1 and 3 print `valid=0` because nothing demanded them — their PTEs are still demand-zero software PTEs.

---

## 24. Worked Example — Page Fault from `KiPageFault` to Retry

Take VA `0x000001A4_00001000` inside a freshly committed `PAGE_READWRITE` region. The instruction `mov [rdi], rax` (where `rdi = 0x000001A400001000`) traps because the leaf PTE is software demand-zero. Cycle-by-cycle:

1. CPU walks PML4 → PDPT → PD → PT. PT entry has Valid=0. CPU raises vector 14, writes `CR2 = 0x000001A400001000`, error code `0b00010` (W=1, U=1, P=0), pushes the trap frame.
2. `KiPageFault` (in ntoskrnl) — assembly stub — saves volatile regs, builds `KTRAP_FRAME`, calls `MmAccessFault(0x2 /*store*/, 0x000001A400001000, UserMode, &trap)`.
3. `MmAccessFault` calls `MiCheckVirtualAddress` which `MiLocateAddress`-walks `EPROCESS.VadRoot`. Finds VAD: `VadType=VadNone`, `Protection=ReadWrite`, `MemCommit=1`. Computes PTE address via self-map: `MmPteBase + (0x1A400001 << 3)`.
4. Reads PTE: `0x0000000000000088` — Protection bits encode ReadWrite, all else zero. This is a demand-zero PTE.
5. Calls `MiResolveDemandZeroFault`. Acquires PFN database spin lock at `DPC_LEVEL`.
6. `MiRemoveZeroPage(Color = VA_color(VA))` pops the head of `MmZeroedPageListHead` for the matching NUMA-aware color bucket. Suppose PFN `0x12345` is returned.
7. `_MMPFN[0x12345]` updated: `PageLocation = Active`, `ShareCount = 1`, `PteAddress = computed PTE`, `OriginalPte = old software PTE`.
8. New hardware PTE written: `Valid=1`, `Write=1`, `User=1`, `Accessed=1`, `PFN=0x12345`, `NX=0`. Atomic `mov [rcx], rax`.
9. WSL insertion: `MiAddWorkingSetEntry` adds VPN to `MmWorkingSetList`. Working set size increments. If trim threshold reached, balance set manager flagged.
10. Release PFN lock. Return `STATUS_SUCCESS`.
11. `KiPageFault` IRETs to user-mode. CPU retries the instruction. PT walk now finds Valid=1. Store completes. `Dirty=1` set by hardware.

Total: ~1 µs absent contention. If the zero list had been empty, step 6 would have fallen back to `MmFreePageListHead` and called `MiZeroPhysicalPage` synchronously (~3 µs to zero 4 KB). If the VAD had said `MEM_RESERVE` only (no commit), step 4 would have classified the PTE as "uncommitted" and `MmAccessFault` would have returned `STATUS_ACCESS_VIOLATION` directly.

---

## 25. Version Differences

| Mechanism | Win 7 | Win 10 1809 | Win 11 |
|-----------|-------|-------------|--------|
| KPTI | N/A | enabled by default post-Meltdown | enabled, integrated with retpoline |
| Self-map base | fixed `0xFFFFF68000000000` | KASLR-randomized | KASLR + per-partition |
| LA57 | unsupported | opt-in via `ntkrla57.exe` | same, still server-default |
| MEM_LARGE_PAGES | 2 MB only | 2 MB + 1 GB on supported CPUs | same |
| INVPCID use | none | replaces full flush in syscalls | same |
| Shadow stack PTE bit | N/A | N/A | bit 60 of PTE marks SS pages |
| Speculation barriers | none | IBRS + STIBP | same + retpoline indirect branch thunks |

---

## 26. Pitfalls

1. **Forgetting INVLPG after a PTE rewrite.** A driver that writes a fresh PTE without `KeFlushSingleTb` (or `__invlpg`) keeps the stale TLB entry and the change has no effect on the current CPU.

2. **Mixing large and small pages.** A region carved out of a 2 MB page must be entirely 2 MB-aligned and 2 MB-sized; mixing 4 KB and 2 MB inside one PD wedge requires demoting the large page, which is expensive.

3. **Speculative reads through invalid PTEs.** Meltdown showed that CPU speculation can dereference through PTEs whose `User=0` would normally fault — KPTI mitigates by removing those PTEs from the user CR3 entirely.

4. **Self-map address leaks.** Anyone with `MmPteBase` can compute every PTE's location and craft pointer-walks. Treat it as a KASLR secret.

5. **TLB shootdown storms.** A `VirtualProtect` loop over many regions issues per-call IPIs; coalesce with `VirtualProtectEx` over larger ranges.

6. **Forgetting that Dirty is sticky.** Once the CPU sets `Dirty=1`, only the kernel clears it (on page trim). Code that reads Dirty to detect "changed since last clear" must clear it themselves through a privileged path.

---

## 27. FAQ

**Q: How is `PTE.Accessed` cleared?**

A: The kernel clears it during working-set aging — `MiAgeWorkingSet` walks WSLEs, reads Accessed, then atomically clears it via `InterlockedAnd64` and broadcasts an INVLPG for that VA. The next access by the CPU sets it again; if a full aging cycle finishes with `Accessed=0`, the page is trim-eligible.

**Q: Why does writing to a `PAGE_WRITECOPY` page take a fault even if RAM is available?**

A: Because the PTE has `Write=0`, `CopyOnWrite=1`. The hardware only consults Write; the COW bit is software-only and only the page fault handler inspects it. So every first write to a WRITECOPY page is a guaranteed trap into `MiCopyOnWriteEx`.

**Q: Can user-mode read its own PTEs?**

A: No on stock Windows — the PML4 entry for the self-map is supervisor (`Owner=0`). Even reading `MmPteBase + (VA>>12)*8` from user-mode would `#PF` with U=1. CHERI / capability-style hardware exposes alternatives but x86/x64 user mode is locked out.

**Q: What's the cost of an INVLPG?**

A: Roughly 100 cycles locally, plus ~1000 cycles per remote core for the IPI round-trip. PCID + INVPCID brings local cost down by avoiding global flushes; KPTI's two CR3s mean every syscall is effectively two CR3 writes (cached in the BPU but still ~50 cycles each).

---

## 28. Bonus — WinDbg Commands for Paging

```
0: kd> !pte <VA>                           ; walk all 4 levels for any VA
0: kd> !pte2va <PTE_addr>                  ; reverse: PTE address → VA
0: kd> dq @cr3 L200                        ; dump PML4 entries (512 = 0x200)
0: kd> !pfn <PFN>                          ; PFN database entry
0: kd> !ptov <PFN>                         ; PFN → virtual address
0: kd> !pa <phys_addr>                     ; physical address info
0: kd> dq nt!MmPteBase L1                  ; self-map PTE base (KASLR'd)
0: kd> dq nt!MmPfnDatabase L1             ; PFN database base
0: kd> !vm 1                               ; system-wide paging summary
0: kd> !memusage                           ; page counts by state
0: kd> !wsle <EPROCESS>                    ; working set list entries
0: kd> bp nt!MmAccessFault                 ; break on any page fault
0: kd> bp nt!MiResolveDemandZeroFault      ; break on demand-zero path
0: kd> bp nt!MiCopyOnWrite                 ; break on COW path
0: kd> !analyze -v                         ; crash analysis (bug-check 0xBE etc.)
```

---

## 29. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | 4-level translation | VA split: [PML4 9][PDPT 9][PD 9][PT 9][offset 12]; CR3 → PML4; each entry 8 bytes |
| 2 | PTE bits | Valid(0), Write(1), Owner(2), Accessed(5), Dirty(6), Global(8), PFN(12-51), NX(63) |
| 3 | Software PTE variants | Demand-zero, Prototype, Transition, Pagefile — all Valid=0 with different bit encodings |
| 4 | Page fault flow | #PF vector 14 → KiPageFault → MmAccessFault → classify PTE + VAD → resolve or AV |
| 5 | PFN | Bits 12-51 of valid PTE; MmPfnDatabase has per-PFN metadata |
| 6 | TLB | VA→PA cache; INVLPG per-VA, CR3 reload for all; cross-CPU IPI shootdown |
| 7 | Large pages | 2 MB (PDE.PSE=1) or 1 GB (PDPTE.PSE=1); SeLockMemoryPrivilege; fewer TLB misses |
| 8 | CR3/PCID/KPTI | CR3 = PML4 + PCID; KPTI = dual CR3 per thread; PCID avoids TLB flush |
| 9 | Inspecting | !pte, dq @cr3, !pfn, !ptov, !pa |
| 10 | Practical | RWX = EDR alarm; W↔X flip = shellcode unpacking signal; large pages = server |
| 11 | Huge pages | PSE bit skips level; 2 MB auto for kernel; 1 GB rare; MEM_LARGE_PAGES API |
| 12 | LA57 | 5-level paging; PML5 added; 57-bit canonical; ntkrla57.exe; CPUID.07h.ECX[16] |
| 13 | PCID/INVPCID | 12-bit tag in CR3; TLB entries tagged; INVPCID selective flush; KPTI uses 2 PCIDs |
| 14 | Software PTE decoder | Valid=1 → hardware; Valid=0 + Prototype/Transition/Pagefile/DemandZero |
| 15 | Page walk example | VA 0x7FF612345678: PML4=0xFF, PDPT=0x1FC, PD=0x089, PT=0x145, offset=0x678 |
| 16 | Self-map | PML4[0x1ED] → PML4; PTE_for(VA) = MmPteBase + (VA>>12)*8; KASLR'd since Win 10 |
| 17 | Error code bits | P(0), W(1), U(2), R(3), I(4), PK(5), SS(6), SGX(15); 8 combination patterns |
| 18 | _MMPTE union | 5 variants: Hardware, Transition, Prototype, Software (pagefile), Subsection |
| 19 | MiResolveDemandZeroFault | Pop zero page → fill PFN → write Valid PTE → insert WSLE → ~1 µs |
| 20 | MiCopyOnWrite | Alloc page → HyperSpace map → RtlCopyMemory → new PTE Write=1 → charge commit |
| 21 | TLB management | KeFlushSingleTb + IPI; PCID reduces flushes; INVPCID selective; shootdowns expensive |
| 22 | pte_walk.cpp | PAGE_NOACCESS → SEH AV → VirtualProtect RW → demand-zero soft fault → Valid=1 |
| 23 | pte_state.cpp | MemoryWorkingSetExInformation: per-page Valid, ShareCount, Protection, Node, LargePage |
| 24 | 12-step worked example | Full KiPageFault → MmAccessFault → MiResolveDemandZeroFault → IRET → retry |
| 25 | Version table | KPTI, self-map KASLR, LA57, INVPCID, shadow stack PTE bit, speculation barriers |
| 26 | Pitfalls | 6: forgot INVLPG, large/small mix, Meltdown, self-map leak, TLB storms, Dirty sticky |
| 27 | FAQ | 4: Accessed clearing (aging), COW always faults, user can't read PTEs, INVLPG cost ~100 cycles |

![Paging & PTE Architecture](assets/Lesson-03-paging-pte.svg)

![PTE Software States](assets/Lesson-03-pte-software-states.svg)

![Page Fault & TLB](assets/Lesson-03-page-fault-tlb.svg)
