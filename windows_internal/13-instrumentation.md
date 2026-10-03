# 📡 13 — Instrumentation: Hooking, ETW & Kernel Callbacks

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | ETW · IAT hooking · inline hooking · kernel callbacks · EDR patterns · anti-analysis · telemetry tool |
| 🔗 Prev | [12 — Syscall & Native API](12-syscall-native-api.md) · **Next:** [14 — WinDbg Cheat Sheet](14-windbg-cheatsheet.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 13.1 | [ETW — Event Tracing for Windows](#131-etw--event-tracing-for-windows) |
| 13.2 | [IAT Hooking](#132-iat-hooking) |
| 13.3 | [Inline Hooking (Detours-style)](#133-inline-hooking-detours-style) |
| 13.4 | [Kernel Callbacks — The Master Table](#134-kernel-callbacks--the-master-table) |
| 13.5 | [Practical EDR Patterns](#135-practical-edr-patterns) |
| 13.6 | [Anti-Analysis Techniques (Reference Table)](#136-anti-analysis-techniques-reference-table) |
| 13.7 | [Building a Userland Telemetry Tool (Architecture Sketch)](#137-building-a-userland-telemetry-tool-architecture-sketch) |

---

## 13.1 ETW — Event Tracing for Windows

This chapter is the "observer" layer: how software (and defenders) watch Windows — and how that watching is hooked, evaded, and built.

```mermaid
flowchart LR
    P["📡 Providers<br/>· manifest-based · TraceLogging<br/>· kernel providers (Process, Thread, FileIO, ALPC)"]:::p
    S["🧵 Sessions (kernel buffers)<br/>started by a controller"]:::s
    C["📥 Consumers<br/>real-time or ETL readers"]:::c

    P -- "events (GUID-matched)" --> S
    S -- "flush / real-time" --> C

    classDef p fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef s fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef c fill:#1a5276,stroke:#aed6f1,color:#ffffff
```

- **Controller** starts/stops sessions (`logman`, `wpr`, `StartTrace`); **providers** emit by GUID; **consumers** process (Sysmon, EDRs, WPA).
- Kernel providers (`Microsoft-Windows-Kernel-Process`, `-File`, `-Network`) give system-wide telemetry *without any hooks* — the modern detection backbone.
- User-mode cost is low (buffered); kernel providers are essentially free — which is why "no hooks" telemetry still sees everything.

## 13.2 IAT Hooking

Overwrite an import table entry so calls through the IAT land in your code first (the IAT itself: see [11 — PE, Loader & Services](11-pe-loader-services.md)):

```mermaid
flowchart LR
    C1["call dword ptr [IAT slot]"]:::c
    B["IAT: → target function"]:::b
    H["IAT: → hook function<br/>(patched entry)"]:::h
    T["target function"]:::t
    HK["hook: log · filter · forward"]:::hk

    C1 --> B --> T
    C1 -. "after patch" .-> H --> HK -.-> T

    classDef c  fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef b  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef h  fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef t  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef hk fill:#935116,stroke:#f5b041,color:#ffffff
```

```c
// Patch one IAT entry (educational skeleton — detection tooling does the reverse)
DWORD old;
VirtualProtect(slot, sizeof(PVOID), PAGE_READWRITE, &old);
PVOID original = *slot;
*slot = hookFunction;                 // calls through this import now hit the hook
VirtualProtect(slot, sizeof(PVOID), old, &old);
```

- Per-module, per-import — easy to apply, easy to *detect*: verify each IAT target still lies inside its declared module's bounds (the standard unhook-check).

## 13.3 Inline Hooking (Detours-style)

Patch the function's first instructions to jump to your code, keeping a **trampoline** that replays the stolen prologue for honest callers:

```text
before:                        after:
addr: push rbp                 addr: jmp hook            (rel32 or mov rax+jmp rax)
      mov rbp, rsp                   <stolen prologue>      ← trampoline
      ...                            jmp addr+len
```

- x64 needs ≥ 5 bytes for a relative jump, 12+ for an absolute one (`mov rax, imm64; jmp rax`) — instruction-length-aware relocation is the hard part (Detours exists for a reason).
- Integrity checks that re-hash `.text` against the on-disk image catch inline hooks; that same check is itself a detection technique (§13.6).

## 13.4 Kernel Callbacks — The Master Table

| Registration API | Events delivered | Veto? |
|------------------|------------------|:---:|
| `PsSetCreateProcessNotifyRoutineEx` | process create/destroy with full info | **yes** (CreationStatus) |
| `PsSetCreateThreadNotifyRoutine` | thread create/destroy (PID/TID) | no |
| `PsSetLoadImageNotifyRoutine` | every image (EXE/DLL/SYS) mapped, kernel & user | no |
| `ObRegisterCallbacks` | pre/post handle create/duplicate for Process/Thread/Desktop | yes (strip access) |
| `CmRegisterCallbackEx` | registry pre/post operations (see [09 — Registry](09-registry-internals.md)) | yes (status) |
| `FltRegisterFilter` | file I/O pre/post (see [08 — I/O](08-io-filesystem.md)) | yes |
| `KeRegisterBugCheckReasonCallback` | bugcheck-time data capture | n/a |

- Slots per registration type are limited (64 for the `Ps*` family); registration requires a code-integrity-valid driver.
- This table *is* the EDR kernel contract — every product's kernel component is some subset of it.

## 13.5 Practical EDR Patterns

```mermaid
flowchart TB
    subgraph UM ["User-mode sensor"]
        HOOKS["ntdll hooks / IAT watch"]:::u
        ETWC["ETW consumers"]:::u
    end
    subgraph KM ["Kernel sensor"]
        CB["Ps*/Ob*/Cm* callbacks"]:::k
        MF["Minifilter (file I/O)"]:::k
    end
    PIPE["🧵 IPC (ALPC/filter port) → service → SIEM"]:::s

    HOOKS --> PIPE
    ETWC --> PIPE
    CB --> PIPE
    MF --> PIPE

    classDef u fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef k fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef s fill:#1e8449,stroke:#a9dfbf,color:#ffffff
```

- Layered sensing: user hooks give *context* (call stacks), kernel callbacks give *truth* (cannot be unhooked from ring 3), ETW gives *scale*.
- Veto points (process create, registry, handle grants) are where tampering protection actually happens.
- For a researcher: your tooling (and your malware analysis assumptions) should account for each layer — and for what each layer *cannot* see.

## 13.6 Anti-Analysis Techniques (Reference Table)

| Check | Mechanism |
|-------|-----------|
| `PEB.BeingDebugged` | byte set on user-debugger attach (see [03 — Processes](03-process-internals.md)) |
| `NtQueryInformationProcess(ProcessDebugPort=7)` | non-zero debug port |
| `ProcessDebugObjectHandle=30` / `ProcessDebugFlags=31` | debug object exists / NoDebugInherit bit inverted |
| `NtGlobalFlag` in PEB | debug heap flags inherited |
| Hook discovery | compare in-memory `ntdll` `.text` against a freshly mapped on-disk copy (catches userland hooks) |
| Timing | `rdtsc`/`QueryPerformanceCounter` deltas under single-stepping |
| VM artifacts | `cpuid` leaf 1 ECX bit 31 (hypervisor present), artifact registry keys, MAC OUI ranges |

- All of these are *dual-use*: the same list is a detection checklist and an evasion checklist — knowing which side of it you stand on is the researcher's job.

## 13.7 Building a Userland Telemetry Tool (Architecture Sketch)

```text
[ ETW real-time consumer (kernel providers) ]  → low-noise system events
[ ntdll/heap introspection in-process ]        → context for own process
[ optional callback driver ]                   → process/image/registry truth
        ↓ normalize → JSON over ALPC/RPC → local store / SIEM
```

Start ETW-only (no driver needed, zero stability risk), add callbacks when you need vetoes or kernel truth. Handle churn rates: process-create storms, image-load floods — batch, and coalesce by image name.

---

> 🔗 **Next:** [14 — WinDbg Cheat Sheet](14-windbg-cheatsheet.md) — the complete kernel-debugging reference.
