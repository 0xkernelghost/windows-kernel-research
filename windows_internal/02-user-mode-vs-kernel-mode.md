# ⚔️ 02 — User Mode vs Kernel Mode

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | The two worlds · what a ring really is · transitions · communication channels · boundary rules · drivers intro |
| 🔗 Prev | [01 — Architecture Foundations](01-architecture-foundations.md) · **Next:** [03 — Process Internals](03-process-internals.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 2.1 | [The Two Worlds — What Runs Where](#21-the-two-worlds--what-runs-where) |
| 2.2 | [What a Ring Really Is](#22-what-a-ring-really-is) |
| 2.3 | [What Each Side Owns](#23-what-each-side-owns) |
| 2.4 | [The Transition, Step by Step](#24-the-transition-step-by-step) |
| 2.5 | [How They Talk — Communication Channels](#25-how-they-talk--communication-channels) |
| 2.6 | [The Boundary Rules](#26-the-boundary-rules) |
| 2.7 | [Drivers 101 — The Third Inhabitant](#27-drivers-101--the-third-inhabitant) |
| 2.8 | [Side-by-Side Master Table](#28-side-by-side-master-table) |

---

## 2.1 The Two Worlds — What Runs Where

Every thread on the system lives in **both** worlds at different moments. The worlds differ in *privilege*, not in "which software runs there" — the same thread can execute your code at ring 3 and kernel code at ring 0 within a single API call.

```mermaid
flowchart TB
    subgraph USER ["🌍 USER MODE — Ring 3"]
        direction TB
        APPS["🎯 Your processes<br/>EXEs · services · UWP · games"]:::u1
        DLLS["📦 Subsystem + runtime DLLs<br/>kernel32 · user32 · advapi32 · msvcrt"]:::u1
        NTDLL["🔑 ntdll.dll<br/>syscall stubs · loader · heap"]:::u2
        UMDF["🔌 User-mode drivers<br/>UMDF hosts (WUDFHost.exe)"]:::u3
        DATA["🧠 Per-process state<br/>PEB · TEB · heaps · private VA space"]:::u3
    end

    subgraph KERNEL ["🔐 KERNEL MODE — Ring 0"]
        direction TB
        EXEC["🏛️ Executive<br/>IO · MM · PS · OB · SE · CM"]:::k1
        MICRO["⚙️ Microkernel<br/>scheduler · IRQL · APC/DPC · traps"]:::k1
        DRV["🧩 Kernel drivers<br/>WDM · KMDF · minifilters · third-party .sys"]:::k2
        W32K["🖼️ win32k*.sys<br/>GUI/windowing"]:::k3
        DATAK["🧠 Global state<br/>EPROCESS/ETHREAD · pools · kernel VA space"]:::k3
    end

    APPS --> DLLS --> NTDLL
    NTDLL -- "syscall (the gate)" --> MICRO
    NTDLL -- "ALPC / runtime services" --> EXEC
    UMDF -- "ALPC to its kernel reflector" --> EXEC
    EXEC --> MICRO
    MICRO --> DRV
    EXEC --> W32K

    classDef u1 fill:#1a5276,stroke:#5dade2,color:#ffffff
    classDef u2 fill:#7d6608,stroke:#f4d03f,color:#ffffff
    classDef u3 fill:#2874a6,stroke:#aed6f1,color:#ffffff
    classDef k1 fill:#6c3483,stroke:#bb8fce,color:#ffffff
    classDef k2 fill:#935116,stroke:#f5b041,color:#ffffff
    classDef k3 fill:#4a235a,stroke:#c39bd3,color:#ffffff
```

What **only user mode** has: private virtual address space, the PEB/TEB, the Windows loader and heap, the Win32 API layer, and *crash isolation* (your bug kills your process, not the machine).

What **only kernel mode** has: the real hardware view, the object manager, all memory (including everyone's), the scheduler, and *no safety net* (your bug kills the machine — a bugcheck).

## 2.2 What a Ring Really Is

x86/x64 CPUs define four privilege rings (0–3); **Windows uses two** — ring 0 (kernel) and ring 3 (user):

- The CPU's current privilege level (**CPL**) comes from the low 2 bits of the code-segment selector. User code runs with CPL 3; kernel code with CPL 0. Privileged instructions (`lgdt`, `mov cr3`, `hlt`, MSRs...) fault unless CPL 0.
- **Ring 1 and 2 exist but are unused** — NT chose the simple split: everything user-facing at 3, everything trusted at 0.
- The modern transition gate is the **`syscall` instruction**, not an old-style call gate: the kernel registers its entry point (`KiSystemCall64`, or the KPTI shadow variant) in the `IA32_LSTAR` MSR; `syscall` jumps there after switching to ring 0. The return is **`sysret`**, which restores RIP from `RCX` and RFLAGS from `R11`.
- Memory itself is ring-enforced per page: a PTE's **U/S bit** decides whether ring 3 may touch that page at all (see [05 — Memory Management](05-memory-management.md)).

> 💡 This is why "user vs kernel" is also a *memory* statement: kernel space (high addresses) is mapped U/S=0 into every process — present in the address space, forever forbidden to ring 3.

## 2.3 What Each Side Owns

| Resource | User side | Kernel side |
|----------|-----------|-------------|
| **Virtual memory** | Private 128 TB view per process | One shared ~128 TB system space (+ per-process touches) |
| **Stacks** | One user stack per thread (grows) | One small fixed kernel stack per thread (~24 KB on x64, never grows) |
| **CPU state** | General registers, user GDT entries | `KTHREAD`/`KPCR` state, IDT/GDT, per-CPU structures |
| **Objects** | Handles only (indices — see [07 — Object Manager](07-object-manager-sync.md)) | The objects themselves (`EPROCESS`, `_TOKEN`, `_FILE_OBJECT`...) |
| **Bookkeeping** | PEB, TEB, loader lists, heaps | `EPROCESS`/`ETHREAD`, pools, VADs, PFN database |
| **Errors** | Exception → SEH/vectored handlers → process dies | Exception → kernel dispatch → wrong → **bugcheck** (machine dies) |
| **APIs** | Win32 (documented, stable) | WDK kernel APIs + undocumented internals |

The **kernel stack** detail deserves emphasis: every syscall you make executes kernel work on a stack of roughly 24 KB that belongs to *your thread* but is *kernel memory*. Deep recursion in kernel mode is not "slower" — it is fatal.

## 2.4 The Transition, Step by Step

One `CreateFileW` call, with every mode-related event annotated:

```mermaid
sequenceDiagram
    autonumber
    participant U as Ring 3 (your thread)
    participant CPU as CPU
    participant K as Ring 0 (same thread, kernel half)

    U->>U: kernel32 shapes args → ntdll stub
    U->>CPU: mov r10, rcx · mov eax, SSN · syscall
    CPU->>K: CPL 3 → 0 · jump to IA32_LSTAR entry
    K->>K: save user RIP/RSP (KTHREAD/KPCR)<br/>switch to the thread's KERNEL STACK
    K->>K: set KTHREAD.PreviousMode = UserMode<br/>(defines trust for this call — §9 of Security file)
    K->>K: KPTI: swap CR3 to the full kernel table (§5 of Memory file)
    K->>K: dispatch via SSN → KiServiceTable → NtCreateFile
    K->>K: probe/capture user pointers · SeAccessCheck · build IRP
    K-->>CPU: sysret path: restore user CR3, RIP←RCX, RFLAGS←R11
    CPU-->>U: CPL 0 → 3 · same thread, user stack again
```

The five facts that make transitions safe (and whose violation makes exploits):

1. **Same thread, two stacks.** The kernel stack belongs to the thread; nothing of the user stack leaks across except what the kernel explicitly captures.
2. **`PreviousMode` is the trust switch** — kernel entry stamps `UserMode`, and every buffer from the caller must be probed/captured while it holds that value.
3. **KPTI adds a CR3 flip** — user pages tables map almost no kernel memory until entry (Meltdown mitigation).
4. **The return path is exactly symmetric** — `sysret` reconstructs the user context from `RCX`/`R11`; anything the kernel leaves in scratch registers is lost.
5. **Transitions are per-thread, never per-process** — other threads of the same process keep running user code while one thread is inside the kernel.

## 2.5 How They Talk — Communication Channels

```mermaid
flowchart TB
    subgraph U ["🌍 USER MODE"]
        direction TB
        UA["syscall"]:::uc
        UB["DeviceIoControl (IOCTL)"]:::uc
        UC["ALPC / local RPC"]:::uc
        UD["Shared sections<br/>CreateFileMapping + MapViewOfFile"]:::uc
        UE["Registry / file writes"]:::uc
    end

    subgraph K ["🔐 KERNEL MODE"]
        direction TB
        KA["async I/O completion<br/>(events + APCs)"]:::kc
        KB["user APC delivery<br/>(QueueUserAPC · thread start)"]:::kc
        KC["win32k callbacks / messages"]:::kc
        KD["exception dispatch<br/>(KiUserExceptionDispatcher)"]:::kc
        KE["KUSER_SHARED_DATA<br/>read-only broadcast (§5 of Memory file)"]:::kc
    end

    UA -- "sync, the main gate" --> K
    UB -- "sync/async, device control" --> K
    UC -- "message passing" --> K
    UD -- "zero-copy data" --> K
    UE -- "observed by filters/callbacks" --> K

    KA -- "signals the waiter" --> U
    KB -- "runs user code on your thread" --> U
    KC -- "GUI event path" --> U
    KD -- "delivery to user handler" --> U
    KE -- "no syscall needed" --> U

    classDef uc fill:#1a5276,stroke:#5dade2,color:#ffffff
    classDef kc fill:#6c3483,stroke:#d2b4de,color:#ffffff
```

| Channel | Direction | Sync? | What it is really |
|---------|-----------|:-----:|-------------------|
| **System call** | user → kernel | sync | The only general-purpose gate; args captured kernel-side |
| **IOCTL** (`DeviceIoControl`) | user → kernel | both | `IRP_MJ_DEVICE_CONTROL` down a device stack (see [08 — I/O](08-io-filesystem.md)) |
| **ALPC / local RPC** | user ↔ service | both | Port objects + `PORT_MESSAGE`; the transport of "services talking to clients" |
| **Shared memory (sections)** | user ↔ kernel | async | `SEC_COMMIT` sections mapped in both worlds — the data path that skips copying |
| **Registry / file writes** | user → kernel | sync | Plain I/O — but minifilters/CM callbacks turn them into kernel events (see [09](09-registry-internals.md), [13](13-instrumentation.md)) |
| **Async I/O completion** | kernel → user | async | Posted IOSB + optional event; APCs run the completion |
| **User APCs** | kernel → user | async | Kernel queues, user thread delivers *when alertable* (see [04 — Threads](04-threads-scheduling.md)) |
| **win32k callbacks** | kernel → user | async | GUI event path — `win32k` calls back into the thread's user half |
| **Exception dispatch** | kernel → user | sync | Faults delivered as user-mode exceptions (`KiUserExceptionDispatcher`) |
| **`KUSER_SHARED_DATA`** | kernel → user | broadcast | One read-only page of tick/time/system info — no syscall at all |

> 💡 **Researcher's lens:** every channel is also an *attack or telemetry surface*. IOCTLs = driver bugs; ALPC = service impersonation; sections = data smuggling; APCs = injection delivery; shared data = anchors. Enumerate channels, not just APIs.

## 2.6 The Boundary Rules

What changes the instant you cross — the rules every kernel bug and every exploit negotiates:

| Rule | User side | Kernel side |
|------|-----------|-------------|
| **Pointers** | Anything in your own space is fair game | User pointers are **never trusted**: probe (`ProbeForRead/Write`), capture, or copy — TOCTOU lives here |
| **Memory validity** | Page faults resolve silently | Paged memory untouchable at `IRQL ≥ DISPATCH` (see [04 — Threads](04-threads-scheduling.md)) |
| **Waiting** | Block freely | Never at `DISPATCH_LEVEL`+ |
| **Crash radius** | Your process | The machine (bugcheck) |
| **Trust decisions** | Tokens decide, but user data is untrusted | `PreviousMode` + `SeAccessCheck` gate every operation (see [10 — Security](10-security-subsystem.md)) |
| **Handles** | Yours only | Kernel can open globally (`OBJ_KERNEL_HANDLE`) — or attach to any process |
| **Execution time** | Scheduler throttles you | At `DISPATCH` you *are* the scheduler's problem — preemption stops |

## 2.7 Drivers 101 — The Third Inhabitant

A **driver** is kernel-mode code that lives in *both* conversations: it is loaded like a DLL into kernel space, has no process of its own, and exists to **service IRPs** on behalf of user mode and hardware.

```mermaid
flowchart TB
    SCM["🧰 SCM / NtLoadDriver<br/>maps the .sys PE into kernel space"]:::a
    DE["🚀 DriverEntry<br/>(runs in System process context, PASSIVE_LEVEL)<br/>· fill dispatch table · create device · register callbacks"]:::b
    ADD["🔧 AddDevice / device add<br/>attach to the device stack"]:::c
    RUN["⚙️ Operating life<br/>IRPs arrive · IOCTLs · interrupts · DPCs · worker items"]:::d
    UNL["🧹 DriverUnload<br/>delete devices, free pools — or stay resident forever"]:::e

    SCM --> DE --> ADD --> RUN --> UNL

    classDef a fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef b fill:#7d6608,stroke:#f4d03f,color:#ffffff
    classDef c fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef d fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef e fill:#7b241c,stroke:#f1948a,color:#ffffff
```

**The model zoo** — pick by where the work must happen:

| Model | Mode | What it is | When it is used |
|-------|------|------------|-----------------|
| **WDM / legacy NT** | Kernel | Minimal model: raw dispatch routines, power/PnP by hand | Small drivers, research, education (and legacy everything) |
| **KMDF** | Kernel | Framework: WDF objects, queues, automatic cancellation/PnP | The default for new kernel drivers |
| **UMDF** | **User** | Driver logic runs in `WUDFHost.exe`, talks to a kernel reflector via ALPC | Protocol/USB-class devices where a crash must not kill Windows |
| **Minifilter** | Kernel | File-system filter on the Filter Manager (altitudes, pre/post callbacks) | AV/EDR, encryption, monitoring (see [08 — I/O](08-io-filesystem.md)) |
| **Domain frameworks** | Kernel | NDIS (network), storport (storage), AVStream (media) | Specialized stacks with their own miniport contracts |

A minimal kernel driver, whole lifecycle in ~20 lines:

```c
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    UNREFERENCED_PARAMETER(RegistryPath);

    UNICODE_STRING name = RTL_CONSTANT_STRING(L"\\Device\\MyDevice");
    PDEVICE_OBJECT dev = NULL;

    NTSTATUS st = IoCreateDevice(DriverObject, 0, &name,
                                 FILE_DEVICE_UNKNOWN, 0, FALSE, &dev);
    if (!NT_SUCCESS(st)) return st;

    UNICODE_STRING dos = RTL_CONSTANT_STRING(L"\\??\\MyDevice");
    IoCreateSymbolicLink(&dos, &name);              // user mode opens \\.\\MyDevice

    DriverObject->MajorFunction[IRP_MJ_CREATE]         = MyDispatch;
    DriverObject->MajorFunction[IRP_MJ_CLOSE]          = MyDispatch;
    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = MyDispatch;   // IOCTLs land here
    DriverObject->DriverUnload = MyUnload;
    return STATUS_SUCCESS;
}
```

> 🔥 **Researcher's lens:** drivers are *the* kernel attack surface that is not Microsoft's: third-party `.sys` files run at ring 0 with full system trust, often with IOCTL parsers written carelessly (see [08 — I/O](08-io-filesystem.md) for the audit triad). "Bring Your Own Vulnerable Driver" is an entire technique class — which is why driver signing, blocklists and HVCI exist (see [10 — Security](10-security-subsystem.md)), and why Driver Verifier (see [14 — WinDbg](14-windbg-cheatsheet.md)) exists for the developers who write them.

## 2.8 Side-by-Side Master Table

| Question | User mode | Kernel mode |
|----------|-----------|-------------|
| Crash? | Process dies, machine lives | Bugcheck — machine dies (`BSOD`) |
| Memory view | Private per-process user space | Global system space + all user spaces reachable |
| A fault in your code? | Page fault → resolved or exception | Paged-memory fault at high IRQL → **instant bugcheck** |
| Who schedules you? | The scheduler, always | You — above `DISPATCH_LEVEL` nothing preempts you |
| Can you wait? | Yes | Only below `DISPATCH_LEVEL` |
| Debugging | User debugger (x64dbg, cdb) | Kernel debugger (WinDbg/KD — see [14](14-windbg-cheatsheet.md)) |
| API surface | Win32 → native | WDK (`Ex/Mm/Io/Ob/Se/Ps/Ke/Cm`) + internals |
| Trust model | Token + DACL + integrity per object | `PreviousMode` + `SeAccessCheck` on every entry |
| Lifetime of a bug | Crash reports | Kernel dump analysis (`.dump` → `!analyze -v`) |

---

> 🔗 **Next:** [03 — Process Internals](03-process-internals.md) — the `EPROCESS`/`KPROCESS` deep dive: what the kernel-side of "a process" really is, byte by byte.
