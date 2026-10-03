# 🧮 05 — Memory Management

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | VA space · kernel regions · paging/PTEs · VADs · PFN · VA APIs · heap · sections · mitigations |
| 🔗 Prev | [04 — Threads & Scheduling](04-threads-scheduling.md) · **Next:** [06 — Kernel Pool](06-kernel-pool.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 5.1 | [The x64 Virtual Address Space](#51-the-x64-virtual-address-space) |
| 5.2 | [Inside Kernel Space — The Region Map](#52-inside-kernel-space--the-region-map) |
| 5.3 | [`KUSER_SHARED_DATA` — One Page, Two Worlds](#53-kuser_shared_data--one-page-two-worlds) |
| 5.4 | [Paging & Address Translation](#54-paging--address-translation) |
| 5.5 | [VAD Trees — How the Kernel Describes User Memory](#55-vad-trees--how-the-kernel-describes-user-memory) |
| 5.6 | [PFN Database & Working Sets](#56-pfn-database--working-sets) |
| 5.7 | [`VirtualAlloc` and the VA APIs](#57-virtualalloc-and-the-va-apis) |
| 5.8 | [The Heap Manager (NT Heap, LFH, Segment Heap)](#58-the-heap-manager-nt-heap-lfh-segment-heap) |
| 5.9 | [Sections & Memory Mapping](#59-sections--memory-mapping) |
| 5.10 | [Memory Mitigations](#510-memory-mitigations-dep-aslr-cfg-cet-acg-cig-xfg) |

---

## 5.1 The x64 Virtual Address Space

x64 canonical addressing splits the 64-bit space at bit 47. Windows maps the **lower half for user processes** and the **upper half for the kernel**. Every process gets its own *user* view; the *kernel* view is essentially shared by all of them (with per-process touches like session space and KPTI's split table sets, §5.4).

| Virtual address range | Size | Purpose |
|-----------------------|------|---------|
| `0x00000000'00000000` – `0x00007FFF'FFFEFFFF` | ~128 TB | **User space** (per process, private) |
| `0x00007FFF'FFFF0000` – `0x00007FFF'FFFFFFFF` | 64 KB | Top of user space — never mapped (guard against pointer overflow) |
| `0x00008000'00000000` – `0xFFFF7FFF'FFFFFFFF` | ≈16 EB | **Non-canonical hole** — can never be mapped |
| `0xFFFF8000'00000000` – `0xFFFF'FFFF'FFFF'FFFF` | ~128 TB | **Kernel (system) space** — shared, privileged-only |

Three properties every kernel researcher internalizes:

1. **MSB-set pointers are kernel pointers.** If a structure hands you a pointer with bit 63 set, that is a kernel address — dereferencing it from user mode is a bug.
2. **The kernel owns one address space, many views.** Kernel pages are mapped into *every* process's page tables; what differs per process is the user half.
3. **User addresses are zero-extended; kernel addresses sign-extended** from bit 47 (what canonical means in practice).

## 5.2 Inside Kernel Space — The Region Map

```mermaid
flowchart TB
    K["🧭 KERNEL SPACE — 0xFFFF8000'00000000 → 0xFFFFFFFF'FFFFFFFF"]:::root

    subgraph TOP ["Dynamic / randomized regions (Windows 10+ shuffles top-level bases)"]
        direction TB
        PTE["🧮 System PTE space<br/>maps MDLs, big pool, kernel stacks"]:::pte
        NP["🛢️ Non-paged pool<br/>never pageable"]:::np
        PP["📜 Paged pool<br/>pageable, session-aware parts"]:::pp
        SS["🖥️ Session space<br/>per session — win32k lives here"]:::ss
        PFNDB["📇 PFN database<br/>one entry per physical page"]:::pfn
    end

    IMG["🖼️ System images — ntoskrnl · hal · boot drivers<br/>(classic base 0xFFFFF800'00000000, now randomized)"]:::img
    PTESELF["🪞 Page-table self-map<br/>(classic 0xFFFFF680'00000000, index randomized since Win10 1607)"]:::self

    K --> TOP
    K --> IMG
    K --> PTESELF

    classDef root fill:#154360,stroke:#aed6f1,color:#ffffff
    classDef pte   fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef np    fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef pp    fill:#935116,stroke:#f8c471,color:#ffffff
    classDef ss    fill:#0e6252,stroke:#a3e4d7,color:#ffffff
    classDef pfn   fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef img   fill:#17202a,stroke:#d5dbdb,color:#ffffff
    classDef self  fill:#616a6b,stroke:#e5e8e8,color:#ffffff
```

> ⚠️ The *classic* bases (images at `0xFFFFF800'00000000`, self-map at `0xFFFFF680'00000000`) are fixed only on legacy builds. Windows 10+ **randomizes** the top-level indexes that position these regions — derive them at runtime, never hard-code.

## 5.3 `KUSER_SHARED_DATA` — One Page, Two Worlds

A single page mapped **twice** — writable for the kernel, read-only for user mode — at fixed addresses:

| View | Address | Access |
|------|---------|--------|
| User view | `0x00000000'7FFE0000` | Read-only |
| Kernel view | `0xFFFFF780'00000000` | Read/write |

The kernel updates tick count, uptime, and system information here; user mode reads it **without any syscall**. It is one of the very few *fixed* addresses left in modern Windows — which is why research tooling and exploits have historically anchored on it.

```c
// The same page, seen from both sides — no syscall involved.
// (KUSER_SHARED_DATA is declared in <winnt.h>)
KUSER_SHARED_DATA* us = (KUSER_SHARED_DATA*)0x7FFE0000ULL;   // user view — read-only mirror
// kernel view — 0xFFFFF78000000000 — read/write, updated by the kernel
```

## 5.4 Paging & Address Translation

Every virtual address is translated by the MMU walking **four tables of 512 entries** each, rooted at the per-process `CR3` (`KPROCESS.DirectoryTableBase`, see [03 — Processes](03-process-internals.md)):

```mermaid
flowchart LR
    VA["🧷 Virtual address bits<br/>[47:39]=PML4 · [38:30]=PDPT<br/>[29:21]=PD · [20:12]=PT · [11:0]=offset"]:::va

    VA --> L1
    L1["📘 PML4E<br/>root: CR3"]:::l1 --> L2
    L2["📗 PDPTE"]:::l2 --> L3
    L3["📙 PDE<br/>(can be a 2MB large page!)"]:::l3 --> L4
    L4["📒 PTE<br/>holds physical frame bits [51:12]"]:::l4 --> PA
    PA["🎯 Physical Address = frame << 12 + offset"]:::pa

    classDef va fill:#1f618d,stroke:#aed6f1,color:#ffffff
    classDef l1 fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef l2 fill:#0e6655,stroke:#a3e4d7,color:#ffffff
    classDef l3 fill:#b9770e,stroke:#fad7a0,color:#ffffff
    classDef l4 fill:#7d3c98,stroke:#d2b4de,color:#ffffff
    classDef pa fill:#943126,stroke:#f5b7b1,color:#ffffff
```

A PTE is the atom of memory protection — its control bits decide **everything** a researcher cares about:

| Bit | Name | Meaning |
|:---:|------|---------|
| 0 | Present (P) | Page is resident; 0 → access faults (or page is in transition) |
| 1 | Read/Write (R/W) | 0 = read-only |
| 2 | User/Supervisor (U/S) | **0 = kernel-only** — the ring-3/ring-0 memory wall |
| 5 | Accessed (A) | Set by CPU on any access (aging) |
| 6 | Dirty (D) | Set on write |
| 7 | PAT | Memory type (cache policy) selection |
| 8 | Global (G) | Survives CR3 flush (kernel pages) |
| 12–51 | PFN | Physical frame number |
| 63 | Execute-Disable (NX) | 1 = no execution — **DEP at the hardware level** |

```c
#include <stdint.h>

typedef union _VADDR {
    uint64_t  u;
    struct {
        uint64_t offset : 12;   // [11:0]  byte in page
        uint64_t pt     : 9;    // [20:12] page-table index
        uint64_t pd     : 9;    // [29:21] page-directory index
        uint64_t pdpt   : 9;    // [38:30] page-dir-pointer-table index
        uint64_t pml4   : 9;    // [47:39] PML4 index
        uint64_t upper  : 16;   // [63:48] sign-extension (0x0000 or 0xFFFF)
    };
} VADDR;

void decompose(uint64_t va)
{
    VADDR v = { va };
    // example: 0xFFFFF6FB7DBED000 (the classic PML4 self-map page)
    // decomposes to pml4=0x1ED pdpt=0x1ED pd=0x1ED pt=0x1ED —
    // the self-map is a PML4 entry pointing back at the PML4 itself.
    // (0xFFFFF6FB40000000 is the classic PDE-area base: 0x1ED, 0x1ED, 0, 0.)
    printf("PML4[%llu] PDPT[%llu] PD[%llu] PT[%llu] + 0x%llx\n",
           v.pml4, v.pdpt, v.pd, v.pt, (unsigned long long)v.offset);
}
```

> 🔥 **Why this matters:** SMEP = kernel cannot execute user pages (`U/S` enforced on instruction fetch), SMAP = kernel cannot read/write user pages without explicitly enabling access (`stac`/`clac`), NX = bit 63. Every "bypass" in kernel exploitation is a conversation about these bits.

**KPTI** — since Windows 10 (Meltdown mitigations, early 2018 onward), user threads run on a **shadow (user) page-table set** that maps almost no kernel memory; on `syscall`, the kernel flips `CR3` to the full set (PCID bits make the flip cheap). `KPROCESS` holds both `DirectoryTableBase` and `UserDirectoryTableBase`.

## 5.5 VAD Trees — How the Kernel Describes User Memory

The kernel does **not** treat page tables as the source of truth for allocations — it keeps **Virtual Address Descriptors** (`_MMVAD` / `_MMVAD_SHORT`), a balanced tree (`MM_AVL_TABLE` at `_EPROCESS.VadRoot`) describing every *reservation* in user space:

```mermaid
flowchart LR
    PROC["_EPROCESS"] -- "VadRoot" --> TREE
    subgraph TREE ["MM_AVL_TREE (balanced)"]
        V1["VAD: private region<br/>RW · committed"]:::v1
        V2["VAD: 0x00007FF6'xxxx0000<br/>Image section · mapped from the EXE file"]:::v2
        V3["VAD: reserved only<br/>no commit yet"]:::v3
    end
    V2 -- "prototype PTEs (shared image section)" --> P["Section object<br/>+ prototype PTE array"]:::proto

    classDef v1  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef v2  fill:#2874a6,stroke:#aed6f1,color:#ffffff
    classDef v3  fill:#6e2c00,stroke:#f5cba7,color:#ffffff
    classDef proto fill:#4a235a,stroke:#d7bde2,color:#ffffff
```

- **Commit vs reserve:** a VAD records the range, protection, and **commit charge**. Only committed regions may fault in real pages.
- **Shared sections** use **prototype PTEs** owned by the section object: many processes' PTEs *point to* one prototype PTE, so one physical page serves all mappers.
- A first access to a committed-but-not-resident page faults; the fault handler consults the VAD/prototype PTE, then a pagefile or file, and builds a real PTE.

## 5.6 PFN Database & Working Sets

One `_MMPFN` entry per **physical** page, linked into state lists that the balance-set manager and modified-page writer churn continuously:

```mermaid
flowchart LR
    FREE["🆓 Free list"]:::free --> Z
    Z["🧼 Zeroed page list"]:::zero
    Z -- "fault needs page" --> ACT
    ST["💾 Standby list<br/>(evicted clean — still backed)"]:::stb -- "repurposed" --> ACT
    ACT["🟢 Active / valid<br/>mapped in a PTE"]:::act -- "trim/evict dirty" --> MOD
    MOD["🟡 Modified list<br/>(dirty, being written to pagefile)"]:::mod -- "write done" --> ST
    MOD -- "discarded (no backing needed)" --> FREE

    classDef free fill:#566573,stroke:#d5d8dc,color:#ffffff
    classDef zero fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef stb  fill:#2471a3,stroke:#aed6f1,color:#ffffff
    classDef act  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef mod  fill:#b7950b,stroke:#f7dc6f,color:#ffffff
```

- **Working set** = the set of pages currently resident for one process (plus a system working set for kernel-resident pageable code/data). Trimming moves pages to standby/modified.
- The **zero-page thread** (priority 0, see [04 — Threads](04-threads-scheduling.md)) refills the zeroed list when a CPU would otherwise idle.
- Page states explain "why did my pointer still work / stop working": transition pages keep content temporarily; repurposed pages silently change owner.

> 💡 **Researcher's lens:** VADs tell you *what user memory means*; PTEs tell you *what the CPU enforces right now*; the PFN lists tell you *where the data physically is*. Memory-corruption exploits are stories about getting these three to disagree.

## 5.7 `VirtualAlloc` and the VA APIs

User-mode VA lifecycle (kernel: `NtAllocateVirtualMemory` / `NtProtectVirtualMemory` / `NtFreeVirtualMemory`):

```mermaid
flowchart LR
    F["⬛ Free"]:::f -- "VirtualAlloc<br/>MEM_RESERVE" --> R
    R["🟦 Reserved<br/>(no memory, just range)"]:::r -- "VirtualAlloc<br/>MEM_COMMIT" --> C
    C["🟩 Committed<br/>(backed: private pagefile charge or mapped file)"]:::c -- "VirtualProtect" --> P
    P["🟨 Committed, new protection<br/>(PAGE_READWRITE → PAGE_EXECUTE_READ...)"]:::p
    C -- "VirtualFree MEM_DECOMMIT" --> R
    R -- "VirtualFree MEM_RELEASE" --> F
    C -- "VirtualFree MEM_RELEASE<br/>(must be base of reservation)" --> F

    classDef f fill:#566573,stroke:#d5d8dc,color:#ffffff
    classDef r fill:#2471a3,stroke:#aed6f1,color:#ffffff
    classDef c fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef p fill:#b7950b,stroke:#f7dc6f,color:#ffffff
```

- Granularity: **pages** (4 KB) for commit; allocation *granularity* for reserves is 64 KB — that is why `VirtualAlloc(NULL, ...)` returns 64-KB-aligned bases.
- Protections compose with the PTE bits: `PAGE_NOACCESS`/`READONLY`/`READWRITE`/`EXECUTE`+`*` map directly onto R/W and NX.
- `QueryWorkingSet`/`VirtualQuery` read the same state back (`MEMORY_BASIC_INFORMATION` = a VAD's public face).

## 5.8 The Heap Manager (NT Heap, LFH, Segment Heap)

User-mode `malloc`/`new`/`HeapAlloc` land in the **NT heap** (`Rtl*Heap`), whose design matters for both exploit development and forensics:

```mermaid
flowchart TB
    H["🧺 Heap handle (RtlCreateHeap / process default)"]:::h
    subgraph FE ["Front-end"]
        LFH["⚡ LFH — Low Fragmentation Heap<br/>size buckets · activated under contention"]:::lfh
    end
    subgraph BE ["Back-end"]
        FL["Free lists by size class"]:::fl
        VA["Virtual allocation list<br/>(large blocks)"]:::va
    end
    H --> FE
    FE -- "miss / large request" --> BE

    classDef h   fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef lfh fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef fl  fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef va  fill:#6c3483,stroke:#d7bde2,color:#ffffff
```

- **NT heap**: allocations carry small headers linking chunks; the **LFH** front-end serves same-size buckets from pre-allocated sub-segments once a size sees contention (destroys allocation-order determinism — a heap-spray consideration).
- **Segment heap** is the newer backend (rolled out first for UWP/AppContainer and select processes, expanding in Windows 11); it trades some raw speed for accounting and hardening. Which heap a process uses is observable via `ProcessHeap`/frontend flags.
- Heap metadata corruption = user-mode exploitation's classic (chunk header overwrite → controlled allocation overlap); modern Windows adds heap hardening flags and unlink checks.
- Kernel analog: the **pool** — [06 — Kernel Pool](06-kernel-pool.md).

## 5.9 Sections & Memory Mapping

A **section object** is the kernel's unit of shared memory — pagefile-backed (`SEC_COMMIT`) or file-backed (`SEC_IMAGE` for executables). Mapping is how the loader, shared memory, and memory-mapped files all work:

```mermaid
flowchart TB
    S["🧩 Section object (SEC_COMMIT or SEC_IMAGE)"]:::s
    SG["📐 SEGMENT<br/>size · base PTEs"]:::sg
    CA["🗂️ CONTROL_AREA<br/>+ file object (if file-backed)"]:::ca
    PP2["📒 Prototype PTE array<br/>(one per page of the section)"]:::pp

    S --> SG --> CA --> PP2

    V1["👁️ View in process A<br/>(its PTEs point at prototype PTEs)"]:::v
    V2["👁️ View in process B<br/>(same prototype PTEs)"]:::v
    PP2 --> V1
    PP2 --> V2

    classDef s  fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef sg fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef ca fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef pp fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef v  fill:#21618c,stroke:#aed6f1,color:#ffffff
```

```c
// Shared memory between two processes — the full round trip
HANDLE hMap = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL,
                                 PAGE_READWRITE, 0, 0x10000, L"Local\\MyShared");
// → NtCreateSection(SEC_COMMIT) + a named object in \BaseNamedObjects (see 07 — Objects)

PVOID view = MapViewOfFile(hMap, FILE_MAP_ALL_ACCESS, 0, 0, 0x10000);
// → NtMapViewOfSection: builds VAD (type Mapped) + wires PTEs to prototype PTEs
```

| API pair | Kernel reality |
|----------|----------------|
| `CreateFileMapping` / `OpenFileMapping` | `NtCreateSection` / `NtOpenSection` |
| `MapViewOfFile` / `UnmapViewOfFile` | `NtMapViewOfSection` / `NtUnmapViewOfSection` |
| Process image | One `SEC_IMAGE` section mapped as the initial VAD set (see [03 — Processes](03-process-internals.md)) |

## 5.10 Memory Mitigations (DEP, ASLR, CFG, CET, ACG, CIG, XFG)

| Mitigation | Layer | Mechanism | Opt-in |
|------------|-------|-----------|--------|
| **DEP/NX** | CPU PTE bit 63 | Non-executable pages for data | `NX_COMPAT` since Vista (now default) |
| **ASLR** | Loader + kernel | Randomized image/stack/heap bases per boot & process | `DYNAMIC_BASE`; high-entropy variant for 64-bit images (`HIGH_ENTROPY_VA`) |
| **CFG** | Compiler + kernel bitmap | Indirect-call targets validated against a per-process bitmap | `GUARD_CF` |
| **XFG** | Compiler | CFG with per-signature hashes (finer-grained; experimental lineage) | Build flag |
| **CET / Shadow Stacks** | CPU (hardware) | Return-address shadow stack; hardware detects ROP-style ret mismatches | Modern CPUs + OS support |
| **ACG** (Arbitrary Code Guard) | Process policy | Prohibits new executable pages / RWX (dynamic code) | `SetProcessMitigationPolicy` |
| **CIG** (Code Integrity Guard) | Process policy | Only Microsoft-signed images may load | `SetProcessMitigationPolicy` |
| **Child-process policy** | Process policy | Blocks creating child processes | `SetProcessMitigationPolicy` |
| **PatchGuard (KPP)** | Kernel | Periodic validation of core kernel structures; tamper → bugcheck | x64 always-on |
| **kCFG / HVCI** | Kernel + VTL1 | Kernel indirect-call checks / W^X for kernel pages | VBS systems (see [01 — Architecture](01-architecture-foundations.md)) |

```c
// PE header opt-ins (DllCharacteristics) — what a binary *declares*:
// 0x0020 HIGH_ENTROPY_VA · 0x0040 DYNAMIC_BASE · 0x0100 NX_COMPAT · 0x4000 GUARD_CF
// Runtime policies (ACG/CIG) are process policies, queried/enforced via
// Get/SetProcessMitigationPolicy — and visible to researchers in the EPROCESS.
```

> 🔥 **Researcher's lens:** exploit development on modern Windows is a *mitigation negotiation*: ASLR removes fixed addresses, DEP removes RWX shortcuts, CFG/XFG/CET remove control-flow shaping, ACG/CIG remove injection conveniences, VBS/HVCI/PatchGuard guard the kernel itself. Every technique in the field is an answer to one row of this table.

---

> 🔗 **Next:** [06 — The Kernel Pool](06-kernel-pool.md) — the kernel's heap, where most kernel bugs live.
