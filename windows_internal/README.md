# 🧠 Windows Internals — For Kernel Researchers

![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Focus](https://img.shields.io/badge/focus-Kernel_Internals-8A2BE2)
![Diagrams](https://img.shields.io/badge/diagrams-Mermaid-orange)
![Format](https://img.shields.io/badge/format-14_dedicated_files-success)

> A deep-dive reference on Windows internals for kernel research — split into **dedicated, self-contained files** per topic. Every concept is paired with a **visual diagram** and **practical code** demonstrating the mechanism behind it.

> **Conventions:** structures are **simplified for clarity**. Field offsets and sizes change between Windows builds — always derive offsets for the exact build you research. Kernel snippets use WDM-style pseudocode; user snippets use plain Win32. WinDbg transcripts are abridged and illustrative.

---

## 🗺️ The Map — How Everything Connects

```mermaid
flowchart LR
    ARCH["🏛️ 01 Architecture<br/>Foundations"]:::a
    UK["⚔️ 02 User Mode<br/>vs Kernel Mode"]:::a
    PROC["🧬 03 Process<br/>Internals"]:::b
    THR["🧵 04 Threads<br/>and Scheduling"]:::b
    MEM["🧮 05 Memory<br/>Management"]:::c
    POOL["🛢️ 06 Kernel<br/>Pool"]:::c
    OBJ["📦 07 Object Manager<br/>and Sync"]:::d
    IO["🔌 08 I/O and<br/>File System"]:::d
    REG["🗃️ 09 Registry<br/>Internals"]:::d
    SEC["🛡️ 10 Security<br/>Subsystem"]:::e
    PE["📜 11 PE Loader<br/>and Services"]:::f
    SYSC["🚪 12 Syscall<br/>and Native API"]:::f
    INST["📡 13 Instrumentation<br/>Hooks · ETW · Callbacks"]:::g
    DBG["🧰 14 WinDbg<br/>Cheat Sheet"]:::h

    ARCH --> UK --> PROC --> THR
    THR --> MEM --> POOL
    PROC --> OBJ --> IO --> REG
    SEC --> PE --> SYSC --> INST --> DBG
    OBJ --> SEC
    MEM --> DBG

    classDef a fill:#1a5276,stroke:#5dade2,color:#ffffff
    classDef b fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef c fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef d fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef e fill:#935116,stroke:#f5b041,color:#ffffff
    classDef f fill:#6c3483,stroke:#d2b4de,color:#ffffff
    classDef g fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef h fill:#212f3d,stroke:#85929e,color:#ffffff
```

## 📚 The Files

| # | File | What You Will Master |
|:-:|------|----------------------|
| 01 | [Architecture Foundations](01-architecture-foundations.md) | History · API layers · CSRSS · HAL · Boot · VBS · WoW64 |
| 02 | [User Mode vs Kernel Mode](02-user-mode-vs-kernel-mode.md) | The two worlds · transitions · communication channels · drivers intro |
| 03 | [Process Internals](03-process-internals.md) | `EPROCESS` · `KPROCESS` · `PEB` · creation · termination · jobs/silos · callbacks |
| 04 | [Threads & Scheduling](04-threads-scheduling.md) | `ETHREAD` · `KTHREAD` · `TEB` · states · priorities · context switch · APCs · IRQL |
| 05 | [Memory Management](05-memory-management.md) | VA space · paging · VADs · PFN · heap · sections · mitigations |
| 06 | [The Kernel Pool](06-kernel-pool.md) | Pool headers · allocation engines · hardening · corruption classes |
| 07 | [Object Manager & Sync](07-object-manager-sync.md) | `OBJECT_HEADER` · handles · namespace · dispatcher objects · ALPC |
| 08 | [I/O & File System](08-io-filesystem.md) | IRPs · driver stacks · IOCP · NTFS · minifilters · reparse points |
| 09 | [Registry Internals](09-registry-internals.md) | Hives · cells/bins · CM · callbacks · forensics |
| 10 | [Security Subsystem](10-security-subsystem.md) | SIDs · tokens · `SeAccessCheck` · LSASS · AppContainer · Code Integrity |
| 11 | [PE, Loader & Services](11-pe-loader-services.md) | PE deep dive · IAT/EAT · TLS · `LdrInitializeThunk` · SCM |
| 12 | [Syscall & Native API](12-syscall-native-api.md) | `syscall` end-to-end · service tables · direct syscalls · undocumented corners |
| 13 | [Instrumentation](13-instrumentation.md) | Hooking · ETW · kernel callbacks · EDR patterns · anti-analysis |
| 14 | [WinDbg Cheat Sheet](14-windbg-cheatsheet.md) | Kernel-debugging commands — the complete researcher reference |

## 🧭 Suggested Reading Path

1. **Foundations first:** 01 → 02 (what the two worlds are and how they talk)
2. **The runtime:** 03 → 04 → 05 → 06 (processes, threads, memory, pool)
3. **The machinery:** 07 → 08 → 09 (objects, I/O, registry)
4. **The gates:** 10 → 11 → 12 (security, PE/loader, syscalls)
5. **The practice:** 13 → 14 (observability and hands-on debugging)
