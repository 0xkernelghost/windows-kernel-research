# 🛢️ 06 — The Kernel Pool

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | Pool types · pool headers · allocation engines · hardening timeline · corruption classes |
| 🔗 Prev | [05 — Memory Management](05-memory-management.md) · **Next:** [07 — Object Manager & Sync](07-object-manager-sync.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 6.1 | [Two Pools, Two Rules](#61-two-pools-two-rules) |
| 6.2 | [Anatomy of Pool Pages](#62-anatomy-of-pool-pages) |
| 6.3 | [The Hardening Timeline](#63-the-hardening-timeline) |
| 6.4 | [Corruption Classes & the Verifier](#64-corruption-classes--the-verifier) |

---

## 6.1 Two Pools, Two Rules

The pool is the kernel's heap — and the single most important memory structure for kernel vulnerability research, because **pool corruption, overflows, and use-after-free are the archetypal kernel bugs**.

| | **Non-paged pool** | **Paged pool** |
|---|---|---|
| Can be paged out? | **Never** | Yes (when IRQL < DISPATCH, not locked) |
| Valid at | Any IRQL, including DPC/interrupt contexts | Only `IRQL <= APC_LEVEL` (below DISPATCH — see [04 — Threads](04-threads-scheduling.md)) |
| Typical contents | Objects, IRPs, driver control structures, DPCs | Strings, registry data, session/gui structures |

Since **Windows 8**, most non-paged allocations are **non-executable** (drivers opt in via `POOL_NX_OPTIN`), and since Windows 10 2004 the modern API zeroes memory by default:

```c
// Modern allocation (Win10 2004+): zeroed + NX by default, fail-fast on illegal flags
PVOID buf = ExAllocatePool2(
    POOL_FLAG_NON_PAGED,          // flags: POOL_FLAG_PAGED, POOL_FLAG_UNINITIALIZED, ...
    size,
    'Tag' );                      // 4-byte tag — your fingerprint in the pool

if (!buf) { /* allocation failed — check */ }
ExFreePoolWithTag(buf, 'Tag');
```

## 6.2 Anatomy of Pool Pages

Allocations are carved from pages in 16-byte granularity (x64). Each allocation is preceded by a small **pool header**, and pages are threaded into page lists by tag/type:

```mermaid
flowchart TB
    subgraph PAGE ["One pool page — 4 KB"]
        direction LR
        H1["📋 POOL_HEADER<br/>block size · type · tag"]:::hdr
        A1["🧱 Allocation A<br/>(padded to 16B granularity)"]:::a
        H2["📋 POOL_HEADER"]:::hdr
        A2["🧱 Allocation B"]:::a
        H3["📋 POOL_HEADER"]:::hdr
        A3["🧱 Allocation C"]:::a
        U["⬜ unused tail"]:::u
    end

    H1 --- A1 --- H2 --- A2 --- H3 --- A3 --- U

    classDef hdr fill:#7d3c98,stroke:#d7bde2,color:#ffffff
    classDef a   fill:#21618c,stroke:#aed6f1,color:#ffffff
    classDef u   fill:#5d6d7e,stroke:#d5d8dc,color:#ffffff
```

Facts that matter for research:

- The header records the **previous block size**, so the allocator can walk a page *backwards* — and so corrupting a header corrupts the *neighbour's* accounting (the mechanism of pool-overflow bugchecks).
- **Small allocations** (≤ one page minus header) come from the pool allocator; **big allocations** (over ~4 KB minus header) are carved from *system PTE space* instead and tracked in `PoolBigPageTable`.
- **Lookaside lists** (`_GENERAL_LOOKASIDE_POOL`) are per-CPU/per-type caches of same-size free blocks, drained and refilled periodically — a fast path that also shapes allocation *patterns* (grooming).
- Pool tags let anyone attribute allocations to components; tag-based accounting is what pool-profiling tools display.

## 6.3 The Hardening Timeline

```mermaid
flowchart LR
    W7["Windows 7<br/>executable non-paged pool<br/>plain headers"]:::w7 --> W8
    W8["Windows 8<br/>NX non-paged pool by default<br/>tags/headers encoded"]:::w8 --> W10
    W10["Windows 10<br/>POOL_NX_OPTIN, zeroing APIs<br/>pool zero on free options"]:::w10 --> W11
    W11["Windows 11<br/>pool header reworked & obfuscated,<br/>stricter fail-fast checks"]:::w11

    classDef w7  fill:#616a6b,stroke:#d5d8dc,color:#ffffff
    classDef w8  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef w10 fill:#2471a3,stroke:#aed6f1,color:#ffffff
    classDef w11 fill:#7b241c,stroke:#f1948a,color:#ffffff
```

## 6.4 Corruption Classes & the Verifier

| Bug class | Mechanism | Typical first symptom |
|-----------|-----------|-----------------------|
| **Pool overflow** | Write past block end into next header/body | Corrupted neighbour; bugcheck with pool-corruption codes |
| **Use-after-free** | Dangling pointer after `ExFreePoolWithTag`; block reused for another object | Type confusion — "my EVENT is now a FILE" |
| **Double free** | Free accounting corrupted; list nodes reused twice | Allocator integrity failure |
| **Wrong IRQL pool use** | Paged pool touched at `DISPATCH_LEVEL` | Page fault at high IRQL → immediate bugcheck |

**Driver Verifier** attacks all four: **special pool** isolates chosen tags' allocations on their own pages with guard regions, so an overflow faults *immediately* instead of corrupting a neighbour (see [14 — WinDbg Cheat Sheet](14-windbg-cheatsheet.md)).

> 🔥 **Researcher's lens:** a pool overflow writes into the *next* allocation's header and body; a UAF keeps a dangling pointer into freed memory that got reallocated ("cross-cache"/type-confusion style grooming). Both classes live and die by: *block size, tag, allocation source (lookaside vs slow path), and quota/process billing in the header*.

---

> 🔗 **Next:** [07 — Object Manager & Sync](07-object-manager-sync.md) — every kernel object you will ever corrupt lives here.
