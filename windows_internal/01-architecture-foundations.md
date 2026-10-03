# 🏛️ 01 — Architecture Foundations

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | NT history · API layers · subsystems · key images · HAL · boot · VBS · WoW64 · tooling |
| 🔗 Next | [02 — User Mode vs Kernel Mode](02-user-mode-vs-kernel-mode.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 1.1 | [Windows NT — History & Design Philosophy](#11-windows-nt--history--design-philosophy) |
| 1.2 | [The Layer Map](#12-the-layer-map) |
| 1.3 | [The API Layers](#13-the-api-layers) |
| 1.4 | [Subsystems & CSRSS](#14-subsystems--csrss) |
| 1.5 | [The Key Images](#15-the-key-images) |
| 1.6 | [HAL & Hardware](#16-hal--hardware) |
| 1.7 | [Boot & System Initialization](#17-boot--system-initialization) |
| 1.8 | [VBS & Secure Kernel](#18-vbs--secure-kernel) |
| 1.9 | [WoW64 & ARM64EC](#19-wow64--arm64ec) |
| 1.10 | [Tooling](#110-tooling) |

---

## 1.1 Windows NT — History & Design Philosophy

Windows NT was designed (late 1980s–1993, team led by Dave Cutler) as a **portable, secure, subsystem-based** operating system — goals that still shape the kernel today:

| Year | Release | What it changed for researchers |
|------|---------|--------------------------------|
| 1993 | **NT 3.1** | First NT: Win32 + OS/2 + POSIX *subsystems* over one native kernel |
| 1996 | **NT 4.0** | Win32 graphics moved **into the kernel** (`win32k.sys`) — a huge attack-surface decision |
| 2001/2003 | **XP / Server 2003** | Consumer line merged onto NT |
| 2005 | **XP x64 / 2003 SP1 x64** | First x64 editions — **PatchGuard** (Kernel Patch Protection) arrives |
| 2006 | **Vista** | UAC + integrity levels, x64 driver-signing enforcement, BitLocker, session separation |
| 2009 | **Windows 7** | UMS arrives; scheduler refinements |
| 2012–2013 | **Windows 8 / 8.1** | Secure Boot era, AppContainer sandboxing mainstream, WDigest hardening begins |
| 2015–2021 | **Windows 10** | Virtualization-Based Security (VBS), KPTI (2018), `ExAllocatePool2` (2004) |
| 2021+ | **Windows 11** | VBS/HVCI default on many new installs, obfuscated pool headers, stricter code integrity |

Design pillars to internalize:

1. **Everything is an object** — processes, threads, files, keys, events (see [07 — Object Manager](07-object-manager-sync.md)).
2. **A narrow gate between rings** — the system call (see [12 — Syscall & Native API](12-syscall-native-api.md)). Everything user mode does to the kernel passes through *documented, captured* entry points.
3. **Subsystem architecture** — Win32 is a *client* of the native kernel API, not the API itself.
4. **Defense in depth** — integrity levels, signing, VBS: layered so a single primitive is rarely enough.

## 1.2 The Layer Map

```mermaid
flowchart TB
    subgraph USER ["USER MODE — Ring 3"]
        direction TB
        APPS["🎯 Applications<br/>EXE / services / UWP"]:::usr
        SUBSYS["📦 Subsystem DLLs<br/>kernel32.dll · KernelBase.dll · advapi32.dll"]:::usr
        NTDLL["🔑 ntdll.dll<br/>syscall stubs + runtime helpers"]:::key
    end

    subgraph KERNEL ["KERNEL MODE — Ring 0"]
        direction TB
        EXEC["🏛️ Executive<br/>IO · MM · PS · OB · SE · CM · Po · PnP"]:::exec
        MICRO["⚙️ Kernel (microkernel)<br/>scheduling · IRQL · DPCs · APCs · exceptions"]:::krn
        HAL["🔌 HAL — hal.dll<br/>bus/board specifics"]:::hal
        W32K["🖼️ win32k*.sys<br/>GUI/windowing (kernel side)"]:::w32k
        DRIVERS["🧩 Kernel-mode drivers<br/>WDM / KMDF / filter drivers"]:::drv
    end

    HW["💻 Hardware (CPU · MMU · devices)"]:::hw

    APPS --> SUBSYS
    SUBSYS --> NTDLL
    NTDLL -- "syscall / sysret" --> MICRO
    NTDLL -- "ALPC / user-kernel services" --> EXEC
    EXEC --> MICRO
    MICRO --> HAL
    EXEC --> W32K
    EXEC --> DRIVERS
    MICRO --> HW

    classDef usr   fill:#1a5276,stroke:#5dade2,color:#ffffff
    classDef key   fill:#7d6608,stroke:#f4d03f,color:#ffffff
    classDef exec  fill:#6c3483,stroke:#bb8fce,color:#ffffff
    classDef krn   fill:#4a235a,stroke:#c39bd3,color:#ffffff
    classDef hal   fill:#7b241c,stroke:#ec7063,color:#ffffff
    classDef w32k  fill:#0e6252,stroke:#76d7c4,color:#ffffff
    classDef drv   fill:#935116,stroke:#f5b041,color:#ffffff
    classDef hw    fill:#212f3d,stroke:#85929e,color:#ffffff
```

## 1.3 The API Layers

| Layer | Where it lives | Example | Notes |
|-------|----------------|---------|-------|
| **Win32 API** | `kernel32.dll`, `KernelBase.dll`, `advapi32.dll`, `user32.dll` | `CreateFileW`, `RegOpenKeyExW` | The documented surface; wraps native calls |
| **Native API** | `ntdll.dll` | `NtCreateFile`, `NtQuerySystemInformation` | The real gateway: syscall stubs + loader/heap runtime; partially documented via WDK/phnt |
| **Executive services** | `ntoskrnl.exe` | `nt!NtCreateFile` | Full implementations (`Nt*`), plus `Zw*` wrappers that set previous mode to `KernelMode` |
| **Microkernel** | `ntoskrnl.exe` | `Ke*` (`KeSetEvent`, `KeWaitForSingleObject`) | Scheduling, IRQL, APCs, DPCs, traps |
| **Driver-facing APIs** | `ntoskrnl.exe` | `Ex*`, `Mm*`, `Io*`, `Ob*`, `Se*`, `Ps*`, `Cm*` | Documented via WDK — the contract every driver uses |

```c
// One operation, three layers — CreateFileW in slow motion:
// 1) Win32:   CreateFileW(...)            → KernelBase.dll (parameter shaping)
// 2) Native:  ntdll!NtCreateFile(...)     → syscall stub
// 3) Kernel:  nt!NtCreateFile(...)        → object manager + I/O manager
```

> 💡 **Researcher's lens:** the Win32 API documents *intent*; the native layer shows the *mechanism*. Malware analysts and EDR authors live one layer down (ntdll); exploit developers two (syscall entry).

## 1.4 Subsystems & CSRSS

NT was built to host multiple OS *personalities*. A **subsystem** is the user-mode part that presents an OS flavor; the kernel itself is subsystem-agnostic (each process carries its subsystem tag in the PEB).

- **CSRSS** (`csrss.exe`) — the Win32 Client/Server Runtime Subsystem: console-host process management, Win32 shutdown, and assorted user-mode services. One instance runs **per session**. Since Windows 7, console I/O is delegated to `conhost.exe`.
- **SMSS** (`smss.exe`) — the native Session Manager: first user-mode process, starts `csrss` and `winlogon`, then spawns per-session instances for every new session.
- Historical subsystems: OS/2 and POSIX (long removed); the idea survives in **WSL** (a Linux personality over NT).

> ⚠️ `csrss` and `smss` are **critical processes**: killing them bugchecks the machine (`CRITICAL_PROCESS_DIED`).

## 1.5 The Key Images

| Image | Mode | Role |
|-------|------|------|
| `ntoskrnl.exe` | Kernel | The **NT kernel**: executive subsystems (IO, MM, PS, OB, SE, CM), the microkernel (scheduling, IRQL, APC/DPC), and the `Ke`/`Ex`/`Mm`/`Ps`/`Ob`/`Se`/`Zw` APIs |
| `hal.dll` | Kernel | Hardware Abstraction Layer — hides motherboard/bus/interrupt-controller differences. On x64 a **single kernel+HAL pair ships** (no per-board HALs) |
| `ci.dll` | Kernel | Code Integrity — driver-signing decisions (see [10 — Security](10-security-subsystem.md)) |
| `ntdll.dll` | User | The **only** gateway to the kernel: every syscall stub (`Nt*`/`Zw*`), loader, heap, and runtime for user mode |
| `kernel32.dll` / `KernelBase.dll` | User | Win32 subsystem API — wraps `ntdll` native APIs |
| `win32k.sys`, `win32kbase.sys`, `win32kfull.sys` | Kernel | Windowing/GDI. Since Windows 10, three images; its syscalls use a **second** service table (see [12 — Syscall](12-syscall-native-api.md)) |
| `securekernel.exe` | Kernel (VTL1) | The Secure Kernel of VBS systems (§1.8) |
| `fltMgr.sys`, `ndis.sys`, `storport.sys` | Kernel | Frameworks: file-system filters, network, storage ports |

## 1.6 HAL & Hardware

The HAL abstracts what varies between machines so one kernel binary runs everywhere:

- **Interrupt controllers** — legacy PIC vs modern APIC/x2APIC: the HAL owns the "how do interrupts actually arrive" layer.
- **DMA** — adapter abstraction so drivers never program DMA engines directly.
- **Buses & clocks** — bus translation and tick/clock-source specifics.
- On **x64 a single kernel+HAL pair ships** — the per-board HAL zoo is history — but the *concept* survives: drivers ask the HAL/frameworks (`IoConnectInterruptEx`, DMA adapters), never program interrupt controllers directly.

## 1.7 Boot & System Initialization

```mermaid
flowchart TB
    FW["📟 UEFI / BIOS firmware<br/>POST · reads boot device"]:::fw
    BM["🥾 Boot Manager<br/>bootmgfw.efi / bootmgr — reads BCD store"]:::bm
    WL["📦 OS Loader<br/>winload.efi — loads ntoskrnl+hal,<br/>boot-start drivers, SYSTEM hive, NLS"]:::wl
    P0["⚙️ Kernel init — Phase 0<br/>MM · Object Manager · Process Manager<br/>create System process (PID 4)"]:::p0
    P1["⚙️ Kernel init — Phase 1<br/>executive subsystems · load system-start drivers<br/>create Session 0"]:::p1
    SMSS["🧬 smss.exe<br/>native session manager"]:::smss
    CSRSS["🖼️ csrss.exe + winlogon.exe<br/>(per session)"]:::csrss
    SCM["🧰 services.exe (SCM) + lsass.exe<br/>services/drivers + authentication"]:::scm

    FW --> BM --> WL --> P0 --> P1 --> SMSS --> CSRSS --> SCM

    classDef fw    fill:#212f3d,stroke:#85929e,color:#ffffff
    classDef bm    fill:#1a5276,stroke:#5dade2,color:#ffffff
    classDef wl    fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef p0    fill:#4a235a,stroke:#c39bd3,color:#ffffff
    classDef p1    fill:#6c3483,stroke:#d7bde2,color:#ffffff
    classDef smss  fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef csrss fill:#935116,stroke:#f5b041,color:#ffffff
    classDef scm   fill:#7b241c,stroke:#f1948a,color:#ffffff
```

Facts worth memorizing:

- **Start types drive load order:** boot-start drivers (`SERVICE_BOOT_START`) load during loader/kernel init; system-start during Phase 1; auto-start services via the SCM after `services.exe` runs (see [11 — PE, Loader & Services](11-pe-loader-services.md)).
- `System` (PID 4) is the kernel's own process — it hosts system threads and anchors process bookkeeping.
- **Every session** (every interactive logon) gets its own `smss`/`csrss` instances; Session 0 hosts services (non-interactive since Vista).

## 1.8 VBS & Secure Kernel

Virtualization-Based Security moves selected security state into a hypervisor-enforced world the normal kernel cannot touch:

```mermaid
flowchart TB
    subgraph VTL1 ["VTL1 — Secure World (hypervisor-protected)"]
        SK["🔒 securekernel.exe<br/>Secure Kernel"]:::sk
        TL["🎫 Trustlets (IUM)<br/>LSAIso.exe (Credential Guard) · code-integrity services"]:::tl
    end
    subgraph VTL0 ["VTL0 — Normal World"]
        NT["ntoskrnl.exe + drivers"]:::nt
        UM["lsass.exe · apps"]:::um
    end
    HV["🧱 Hyper-V Hypervisor<br/>enforces VTL memory separation"]:::hv

    NT -- "VTL calls" --> SK
    SK --> TL
    HV --- VTL1
    HV --- VTL0

    classDef sk fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef tl fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef nt fill:#4a235a,stroke:#c39bd3,color:#ffffff
    classDef um fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef hv fill:#7b241c,stroke:#f1948a,color:#ffffff
```

- **VTL0** = normal Windows (kernel + user). **VTL1** = Secure Kernel + isolated trustlets (IUM).
- **HVCI** (Hypervisor-enforced Code Integrity): VTL1 validates every kernel-mode page before it can become executable — kernel memory becomes effectively **W^X** (write XOR execute).
- **Credential Guard** runs `LSAIso.exe` as a trustlet: LSASS secrets live in VTL1, unreadable from VTL0 even with full kernel read/write.
- Implication for research: on VBS systems, a kernel R/W primitive no longer implies arbitrary kernel *code* execution, nor access to credential state. Mitigation modeling (see [10 — Security](10-security-subsystem.md)) must include VTL boundaries.

## 1.9 WoW64 & ARM64EC

**WoW64** (Windows-on-Windows 64) lets 32-bit processes run on x64:

```mermaid
flowchart LR
    A32["32-bit app"]:::a --> N32["32-bit ntdll.dll<br/>(SysWOW64)"]:::a
    N32 --> W64["wow64.dll<br/>argument translation"]:::w
    W64 --> CPU["wow64cpu.dll<br/>32→64-bit mode switch"]:::w
    CPU --> N64["64-bit ntdll.dll<br/>(System32)"]:::n
    N64 -- "syscall" --> K["x64 kernel"]:::k

    classDef a fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef w fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef n fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef k fill:#4a235a,stroke:#c39bd3,color:#ffffff
```

- 32-bit DLLs live in `%SystemRoot%\SysWOW64`; a WoW64 process hosts **two** loaders/two `ntdll` copies (32-bit and 64-bit).
- File-system redirection (`System32` ↔ `SysWOW64`) and registry redirection (`Wow6432Node`, see [09 — Registry](09-registry-internals.md)) are applied on the way down.
- Older builds switched CPU modes with the famous far-jump ("Heaven's Gate"); modern builds use dedicated `wow64cpu` machinery.
- **ARM64EC** is the modern analog on Windows-on-ARM: an ABI where "x64-compatible" modules can run (emulated) alongside native ARM64 code in one process — per-module interop instead of whole-process emulation.

## 1.10 Tooling

| Tool | Use in research |
|------|-----------------|
| **WinDbg / KD** | Kernel debugging — see [14 — WinDbg Cheat Sheet](14-windbg-cheatsheet.md) |
| **Sysinternals** (Process Explorer, Process Monitor, `AccessChk`, `PoolMon`) | Live behavior inspection; Procmon renders user↔kernel I/O as traces |
| **System Informer** (formerly Process Hacker) | Open-source internals GUI — its source doubles as an unofficial structure reference |
| **Driver Verifier** (`verifier.exe`) | Stress pool/IRQL/locking discipline in drivers (§14 of the WinDbg file) |
| **WPR / WPA / logman** | ETW capture & analysis (see [13 — Instrumentation](13-instrumentation.md)) |

---

> 🔗 **Next:** [02 — User Mode vs Kernel Mode](02-user-mode-vs-kernel-mode.md) — the two worlds in full: what each side owns, how they switch, how they talk, and where drivers live.
