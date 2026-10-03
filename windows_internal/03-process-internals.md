# 🧬 03 — Process Internals

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | `EPROCESS` · `KPROCESS` · `PEB` · creation · termination · PP/PPL · jobs/silos · enumeration · callbacks |
| 🔗 Prev | [02 — User Mode vs Kernel Mode](02-user-mode-vs-kernel-mode.md) · **Next:** [04 — Threads & Scheduling](04-threads-scheduling.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 3.1 | [`_EPROCESS` Anatomy](#31-_eprocess-anatomy) |
| 3.2 | [`_PEB` — The User-Mode Half](#32-_peb--the-user-mode-half) |
| 3.3 | [Process Creation — The Win32 Layer](#33-process-creation--the-win32-layer) |
| 3.4 | [Process Creation — The Native Layer](#34-process-creation--the-native-layer-ntcreateuserprocess) |
| 3.5 | [Process Termination](#35-process-termination) |
| 3.6 | [Tokens & Security Context (Introduction)](#36-tokens--security-context-introduction) |
| 3.7 | [Protected Processes (PP / PPL)](#37-protected-processes-pp--ppl) |
| 3.8 | [Jobs, Silos & Containers](#38-jobs-silos--containers) |
| 3.9 | [Process Enumeration](#39-process-enumeration) |
| 3.10 | [Process Callbacks](#310-process-callbacks-pssetcreateprocessnotifyroutineex) |

---

## 3.1 `_EPROCESS` Anatomy

A Windows process is, at kernel level, **one `EPROCESS` structure**: an object (see [07 — Object Manager](07-object-manager-sync.md)) whose body describes everything the kernel needs — identity, address space, token, handle table, and thread list.

```mermaid
flowchart TB
    EP["🧬 _EPROCESS (kernel object — body after OBJECT_HEADER)"]:::ep

    subgraph CORE ["Identity"]
        PID["UniqueProcessId<br/>(the PID)"]:::id
        APL["ActiveProcessLinks<br/>(LIST_ENTRY — kernel process list)"]:::id
        IMG["ImageFileName (15 bytes)<br/>(debug name, truncated)"]:::id
        PARENT["InheritedFromUniqueProcessId"]:::id
    end

    subgraph ADDR ["Address space"]
        PCB["KPROCESS (embedded, first member)<br/>· DirectoryTableBase = CR3<br/>· UserDirectoryTableBase (KPTI)<br/>· ThreadListHead<br/>· Affinity · BasePriority"]:::as
        SEC["SectionObject<br/>(image section backing the EXE)"]:::as
        PEBP["Peb — user-mode pointer<br/>to the PEB (image base, loaders, TLS)"]:::as
    end

    subgraph SEC2 ["Security & resources"]
        TOK["Token — EX_FAST_REF<br/>→ _TOKEN object (see 10 — Security)"]:::sec
        OT["ObjectTable → _HANDLE_TABLE (see 07 — Objects)"]:::sec
        SP["SignatureProtection<br/>(PP / PPL type+signer nibbles)"]:::sec
        JOB["Job — job object, if any"]:::sec
    end

    EP --> CORE
    EP --> ADDR
    EP --> SEC2

    classDef ep  fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef id  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef as  fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef sec fill:#7b241c,stroke:#f1948a,color:#ffffff
```

Three fields carry most of the research weight:

- **`ActiveProcessLinks`** — a doubly-linked `LIST_ENTRY` chaining **every** process on the system. Walking it is the standard way researchers enumerate processes from kernel context (§3.9).
- **`Token`** — an `EX_FAST_REF`: the low 4 bits of the pointer hold a fast reference count (0–15); the upper bits are the real `_TOKEN*`. Token-overwrite techniques must **clear the low nibble**:

```c
// EX_FAST_REF in slow motion — what the compiler sees
uintptr_t raw   = *(uintptr_t*)((char*)ep + TokenOffset); // raw value from EPROCESS
_TOKEN*   token = (_TOKEN*)(raw & ~0xFULL);                // strip fast-ref count bits
ULONG     refs  = (ULONG)(raw & 0xF);                      // 0..15 outstanding fast refs
```

- **`DirectoryTableBase`** — the process's `CR3`; this is what "attaching" to a process actually switches (see [04 — Threads](04-threads-scheduling.md), [05 — Memory](05-memory-management.md)).

> ⚠️ Field **offsets are build-specific**. Resolve them at runtime for the target build — that is what "offset extraction" means in practice.

### Inside `_KPROCESS` — the CR3 Owner (Deep Dive)

`KPROCESS` is embedded as the **first member** of `EPROCESS` and is the part the scheduler and MM actually live in:

```mermaid
flowchart TB
    KP["🧬 _KPROCESS (first member of _EPROCESS)"]:::kp

    subgraph MEM ["Address-space identity"]
        DTB["DirectoryTableBase<br/>= the process CR3"]:::m
        UDTB["UserDirectoryTableBase<br/>KPTI shadow table set (see 05 — Memory)"]:::m
        ST["ServiceTable<br/>default syscall table inherited by threads (see 12 — Syscall)"]:::m
    end

    subgraph THR2 ["Threads & scheduling state"]
        TLH["ThreadListHead<br/>→ every KTHREAD.ThreadListEntry"]:::t
        BP["BasePriority · QuantumReset"]:::t
        AFF["Affinity · ActiveProcessors"]:::t
        FLG["ProcessFlags<br/>AutoAlignment · DisableBoost · DisableQuantum · DeepFrozen"]:::t
        SC["StackCount<br/>threads whose kernel stacks are resident"]:::t
    end

    subgraph MISC2 ["Bookkeeping"]
        DH["DispatcherHeader<br/>waitable — signaled on termination (see 07 — Objects)"]:::x
        PL["ProcessLock"]:::x
        TIME["KernelTime · UserTime · CycleTime"]:::x
    end

    KP --> MEM
    KP --> THR2
    KP --> MISC2

    classDef kp fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef m  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef t  fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef x  fill:#7d6608,stroke:#f7dc6f,color:#ffffff
```

The zero-day-hunter reading of this structure:

- **Process attachment = this structure.** `KeStackAttachProcess` switches `CR3` to the target's `DirectoryTableBase` (with the KPTI table dance) and swaps APC state. "Which process am I executing in?" is literally *whose `KPROCESS.DTB` is in CR3 right now*.
- **`DispatcherHeader`** makes the process a *waitable object* — signaled when the last thread terminates. This is why `WaitForSingleObject(hProcess, ...)` works at all.
- **`ServiceTable`** is the default syscall table handed to new threads; GUI threads later get the `win32k` table swapped in (see [12 — Syscall](12-syscall-native-api.md)). A process whose threads all carry the wrong table is a research question, not a curiosity.
- **`StackCount` + `DeepFrozen`** drive the suspend/freeze machinery (UWP suspension freezes whole processes); the deep-freeze path parks kernel stacks — which is why suspended apps look "different" in stack dumps.

```c
// What attach really is — the two-line story behind KeStackAttachProcess
KAPC_STATE apcState;
KeStackAttachProcess(targetProcess, &apcState);
    // CR3 ← target KPROCESS.DirectoryTableBase (+ UserDirectoryTableBase per KPTI)
    // current APC state saved; target's state becomes current
KeUnstackDetachProcess(&apcState);   // restore everything
```

## 3.2 `_PEB` — The User-Mode Half

The Process Environment Block lives in **user mode** (writable by user code *by design*), one per process, referenced by `EPROCESS.Peb`:

| Field | Meaning |
|-------|---------|
| `ImageBaseAddress` | Where the EXE was mapped |
| `Ldr` (`PEB_LDR_DATA`) | Loader data: module lists (`InLoadOrderModuleList`, `InMemoryOrderModuleList`, `InInitializationOrderModuleList`) — every loaded DLL as `_LDR_DATA_TABLE_ENTRY` |
| `ProcessParameters` (`RTL_USER_PROCESS_PARAMETERS`) | Image path, command line, current directory, stdin/stdout/stderr handles, environment block |
| `ProcessHeap` + `NumberOfHeaps` | Default heap + heap array (see [05 — Memory](05-memory-management.md)) |
| `BeingDebugged` | Byte set when a user-mode debugger attaches — the classic anti-debug check (see [13 — Instrumentation](13-instrumentation.md)) |
| `NtGlobalFlag` | Global debug/heap flags inherited at creation |
| `ApiSetMap` | API Set schema (`api-ms-win-*` virtual DLLs → real hosts) |
| `TlsBitmap` / `TlsExpansionBitmap` | TLS slot allocation state |

```c
// Reading your own PEB — no handles, no syscalls
PPEB peb = NtCurrentTeb()->ProcessEnvironmentBlock;
PVOID imageBase = peb->ImageBaseAddress;
BOOL  debugged  = peb->BeingDebugged;          // classic anti-debug byte
```

> 💡 Because the PEB is user-writable, **never trust it for security decisions** — it is a communication area, not a control plane. (Same rule as "never trust user pointers".)

## 3.3 Process Creation — The Win32 Layer

```mermaid
sequenceDiagram
    autonumber
    participant U as User thread (CreateProcessW)
    participant K32 as kernel32/KernelBase
    participant NT as ntdll
    participant K as Kernel (ntoskrnl)

    U->>K32: CreateProcessW(...)
    K32->>K32: open EXE, parse PE headers
    K32->>NT: NtCreateSection(SEC_IMAGE, exe file)
    NT->>K: NtCreateSection → image section object (prototype PTEs)
    K32->>NT: NtCreateUserProcess(attributes..., section)
    NT->>K: NtCreateUserProcess
    K->>K: PspAllocateProcess:<br/>· allocate EPROCESS + initial address space<br/>· duplicate parent TOKEN (or explicit one)<br/>· map image section as initial VAD set<br/>· init handle table, PEB
    K->>K: PspCreateThread:<br/>· ETHREAD + kernel stack<br/>· initial user stack + context from PE<br/>· queue user-mode APC (loader/init trampoline)
    K-->>NT: handles + client ids
    NT-->>K32: status + HANDLEs
    K32-->>U: success (PID, hProcess, hThread)
    Note over K: scheduled thread runs APC → LdrInitializeThunk (see 11 — PE/Loader) → EXE entry point
```

## 3.4 Process Creation — The Native Layer (`NtCreateUserProcess`)

The modern native path passes a **process-attribute list** (`PS_ATTRIBUTE_LIST`): client-ID output, image-info structure (the section), optional token override, debug port, and more. Legacy tooling uses the two-call pattern `NtCreateProcessEx` + `NtCreateThreadEx` — same kernel primitives (`PspAllocateProcess`, `PspCreateThread`) underneath.

Key internals worth memorizing:

- The **initial address space** is literally *the image section mapped in* — process creation and the section object (see [05 — Memory](05-memory-management.md)) are inseparable.
- The **primary token is a duplicate** of the parent's (unless explicitly supplied — that is what `CreateProcessAsUserW` does, and why `SeAssignPrimaryTokenPrivilege` exists).
- The new process starts with **one thread** (see [04 — Threads](04-threads-scheduling.md)), started via a queued **user-mode APC**.
- A "process" without threads does nothing — `EPROCESS` is bookkeeping; `KTHREAD` does the living.

## 3.5 Process Termination

```mermaid
flowchart TB
    X["🛑 ExitProcess / TerminateProcess<br/>→ NtTerminateProcess"]:::x
    T1["🧵 Terminate every other thread<br/>(kernel-initiated exit path)"]:::t
    T2["🧵 Calling thread runs the process-exit path"]:::t
    CL["🧹 Teardown<br/>· address space destroyed (VADs, PTEs, unmapped sections)<br/>· handle table torn down (see 07 — Objects)<br/>· resources freed, job accounting updated<br/>· waiters on the process object released"]:::c
    OBJ["🧟 Process OBJECT survives<br/>until last handle + references close<br/>(queryable for post-mortem info)"]:::o

    X --> T1
    X --> T2
    T1 --> CL
    T2 --> CL
    CL --> OBJ

    classDef x fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef t fill:#935116,stroke:#f5b041,color:#ffffff
    classDef c fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef o fill:#566573,stroke:#d5d8dc,color:#ffffff
```

- `ExitProcess` = self-termination with clean DLL notifications; `TerminateProcess` on another process kills its threads outright (no in-process cleanup runs).
- **The kernel object outlives the execution:** after all threads are gone, the `EPROCESS` object remains until the last handle and reference are released — why post-mortem tooling can still query an exited process's basic info.
- Critical processes (csrss, smss, protected services) bugcheck the machine when they die (`CRITICAL_PROCESS_DIED`, `CRITICAL_OBJECT_TERMINATION`).

## 3.6 Tokens & Security Context (Introduction)

Every process carries a **primary token** (`EPROCESS.Token`) answering "who am I and what may I do"; threads can temporarily carry a different (impersonation) token. Full treatment — `_TOKEN`, `SeAccessCheck`, privileges, PP/PPL internals — lives in [10 — Security Subsystem](10-security-subsystem.md).

## 3.7 Protected Processes (PP / PPL)

`EPROCESS.SignatureProtection` packs two nibbles — **type** (low) and **signer** (high):

| Type (low nibble) | Meaning |
|:---:|---------|
| 0 | none |
| 1 | Protected **Light** (PPL) |
| 2 | Protected (full PP) |

| Signer (high nibble) | Meaning |
|:---:|---------|
| 3 | Antimalware |
| 4 | Lsa |
| 5 | Windows |
| 6 | WinTcb |
| 7 | WinSystem |
| 8 | App |

(0 = none, 1 = Authenticode, 2 = CodeGen.)

Example: `0x61` = signer `6` (WinTcb) + type `1` (Light) — a high-trust PPL process (csrss, services); `0x31` = Antimalware + Light — how protected AV services run. Protection is **signer-based dominance** (who may open whom), not merely DACLs — even `SeDebugPrivilege` does not cross certain PP boundaries. This is why credential guards (LSA as PPL) and AV (PPL Antimalware) resist handle-opening attacks.

## 3.8 Jobs, Silos & Containers

A **job object** groups processes under shared limits and notifications; a **silo** (server silo) is a job variant that also isolates kernel state — the foundation of Windows containers.

```c
// User mode: cap a group of processes
HANDLE hJob = CreateJobObjectW(NULL, L"research-job");

JOBOBJECT_BASIC_LIMIT_INFORMATION li = { 0 };
li.LimitFlags = JOB_OBJECT_LIMIT_PROCESS_MEMORY | JOB_OBJECT_LIMIT_ACTIVE_PROCESS;
li.ProcessMemoryLimit  = 512ull * 1024 * 1024;
li.ActiveProcessLimit  = 8;

JOBOBJECT_EXTENDED_LIMIT_INFORMATION ext = { 0 };
ext.BasicLimitInformation = li;
SetInformationJobObject(hJob, JobObjectExtendedLimitInformation, &ext, sizeof(ext));

AssignProcessToJobObject(hJob, GetCurrentProcess());   // opt into the limits
```

- Job limits: active process count, per-process/job memory, CPU **rate control**, UI restrictions (clipboard, desktop switching), termination-on-close.
- Notifications arrive through an associated I/O completion port (`JOB_OBJECT_MSG_*`).
- Jobs can be **nested** (Windows 8+); limits resolve hierarchically.
- **Server silos** extend a job with an isolated object-manager namespace and per-silo system structures — Windows containers run inside them. For a researcher, "which silo am I in?" is a real question: object names may not resolve the way you expect.

## 3.9 Process Enumeration

User mode: `EnumProcesses` / Toolhelp snapshots / `NtQuerySystemInformation(SystemProcessInformation)` — all funnel into the kernel walking the same `EPROCESS` list:

```c
// Sketch: native enumeration (field names per winternl.h / phnt)
ULONG len = 0;
NtQuerySystemInformation(SystemProcessInformation, NULL, 0, &len);

auto* buf = (SYSTEM_PROCESS_INFORMATION*)malloc(len);
NtQuerySystemInformation(SystemProcessInformation, buf, len, &len);

for (auto* p = buf; ; p = (SYSTEM_PROCESS_INFORMATION*)((char*)p + p->NextEntryOffset)) {
    // p->UniqueProcessId, p->ImageName, p->NumberOfThreads, p->Threads[]
    if (!p->NextEntryOffset) break;
}
```

Kernel mode: walk `ActiveProcessLinks` (§3.1) — or better, receive the same events the OS generates (§3.10).

> ⚠️ **Both directions exist.** Rootkits unlink `EPROCESS` from `ActiveProcessLinks` to hide; robust tooling cross-checks with creation callbacks or object scanning. Defenders hook the same territory with the callbacks below.

## 3.10 Process Callbacks (`PsSetCreateProcessNotifyRoutineEx`)

```c
VOID ProcessNotifyCb(PEPROCESS Process, HANDLE ProcessId, PPS_CREATE_NOTIFY_INFO Info)
{
    if (Info) {   // creation
        DbgPrint("create: %wZ (pid %llu, parent %llu)\n",
                 &Info->ImageFileName, (ULONG64)ProcessId,
                 (ULONG64)Info->ParentProcessId);
        // Info->CommandLine, Info->FileObject, Info->CreationStatus
        // Setting Info->CreationStatus to an error BLOCKS the creation.
    } else {      // destruction
        DbgPrint("destroy: pid %llu\n", (ULONG64)ProcessId);
    }
}

PsSetCreateProcessNotifyRoutineEx(ProcessNotifyCb, FALSE);  // register
PsSetCreateProcessNotifyRoutineEx(ProcessNotifyCb, TRUE);    // remove
```

- The `Ex` variant receives full `PS_CREATE_NOTIFY_INFO` (image name, command line, file object, parent) **and can veto creation** by setting `CreationStatus`.
- Registration slots are limited (64 per callback type) and the driver image must pass code-integrity validation — the OS does not let anonymous code watch process creation.
- Sibling callbacks: thread (`PsSetCreateThreadNotifyRoutine`) and image-load (`PsSetLoadImageNotifyRoutine`) — full table in [13 — Instrumentation](13-instrumentation.md).

---

> 🔗 **Next:** [04 — Threads & Scheduling](04-threads-scheduling.md) — `KTHREAD` does the living: the full thread anatomy, scheduler, and IRQL regime.
