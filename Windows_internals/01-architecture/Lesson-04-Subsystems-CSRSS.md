# 🧩 Lesson 04 — Subsystems & CSRSS

> 🎯 **Goal:** understand the "environment subsystem" concept in NT, the central role of CSRSS, why `win32k.sys` is in kernel mode, and how modern subsystems (WSL, Pico) revive the original idea.

**Mental model:** CSRSS is the user-mode half of Win32 — a per-session subsystem server that survives because a handful of critical duties never migrated into the kernel. And Pico/WSL prove the subsystem idea never died; it changed shape.

📌 **Contents:** 1 Original Concept · 2 CSRSS · 3 Client–Server Protocol · 4 PPL Protection · 5 Critical Process · 6 win32k.sys · 7 Risks & CVEs · 8 Pico & WSL · 9 Other Kernel Subsystems · 10 Seeing It Live · 11 Security Angles · 12 Modern Comparison · 13 Implications · 14 Code Lab A · 15 Server DLL Inventory · 16 Wire Protocol · 17 Session 0 Isolation · 18 win32k Split · 19 ALPC Port Hierarchy · 20 CreateProcessW Example · 21 PPL Hierarchy · 22 Pitfalls · 23 Code Lab B

---

## 📜 1. The original concept (NT 3.1)

NT was designed to support **multiple environments simultaneously**. Each had its own:

- **subsystem server** in user mode (`csrss.exe`, `psxss.exe`, `os2srv.exe`)
- **client DLLs** specific to it
- **set of Native API syscalls** that subsystem used

You could run a POSIX 1.0 binary and a Win32 EXE side by side, both calling different "syscalls" — because each had its own subsystem mediating.

**The roster:**

| Subsystem | Server | Client DLL | Status |
|---|---|---|---|
| Win32 | csrss.exe | kernel32, user32, gdi32, ... | Active |
| OS/2 1.x | os2srv.exe | doscalls.dll | Removed in NT 5.0 |
| POSIX 1.0 | psxss.exe | psxdll.dll | Removed in XP/2003 |
| SUA (Subsystem for Unix Apps) | psxss.exe (revisited) | sshell, etc. | Removed in Win 10 |
| WSL 1 (Pico) | driver lxss.sys | — | Replaced by WSL 2 |
| WSL 2 | lightweight Hyper-V VM | — | Current |
| Android (WSA) | Android VM | — | Removed in Win 11 24H2 |

> 💡 The original idea decayed — Win32 absorbed everything. But **Pico and WSL2 show it is conceptually still alive.**

---

## 🖥️ 2. CSRSS — Client/Server Runtime SubSystem

`csrss.exe` is the **server of the Win32 subsystem**. It runs **one instance per TS session** — session 0 for services, session N for each interactive user.

![Win32 Subsystem — CSRSS, win32k.sys and ALPC — per-session instances and ALPC ports](assets/Lesson-04-subsystems-csrss.svg)

### Why do we still need CSRSS?

The design intent was that every Win32 call would go to CSRSS via messages (LPC). For performance, most calls migrated to **direct syscalls** via ntdll. But some still depend on CSRSS:

| Remaining duty | Detail |
|---|---|
| Console handles (pre-Win 7) | `CreateFile("CONIN")`, `WriteConsole`, `AllocConsole` talked to CSRSS for console buffers. Win 7+ moved this to `conhost.exe` (one per console), but CSRSS still registers |
| Process termination cleanup | when a process dies, the kernel notifies CSRSS to clean up global handles (DDE, etc.) |
| Window stations & desktops | partially |
| SxS activation contexts | via `sxssrv.dll` |
| Hard error reporting | the "App stopped working" dialog comes from CSRSS |

### Internal architecture — CSRSS loads "servers"

| DLL | Server name | Role |
|---|---|---|
| basesrv.dll | BaseSrv | process control, drive letters, DOS device map |
| winsrv.dll | UserSrv (and ConSrv legacy) | window station, desktop, hard errors |
| sxssrv.dll | SxsSrv | manifest activation contexts |

**ALPC ports it exposes:**
- `\Windows\ApiPort` — clients
- `\Windows\SbApiPort` — smss.exe

---

## 🔌 3. Client–CSRSS communication — the wire protocol

All Win32 processes register with CSRSS via **`CsrClientConnectToServer`** during kernel32 init (`Kernel32BaseDllInitialization`). This establishes an ALPC port handle.

**Message flow:**

```
client process                      CSRSS (per session)
     │  CsrClientCallServer              │
     │  ── CSR_API_MSG ────────────────► │  ApiNumber → (ServerId, ApiId)
     │     PORT_MESSAGE header           │  → two-level table lookup
     │     ApiNumber                     │  → ApiRoutines[ApiId] call
     │  ◀──────── reply ──────────────── │
     │  (handle lives in PEB.SubSystemData)
```

- Each call is an ALPC message containing: **`ApiNumber`** (which operation) + **serialized arguments**.
- CSRSS deserializes, processes, replies via the same port.
- Internally `CsrClientCallServer` is a **very thin wrapper around `NtAlpcSendWaitReceivePort`** against the connection handle stashed in **`PEB.SubSystemData`**.
- The message body is a `CSR_API_MSG` whose **`ApiNumber` is split at bit 16**: high 16 bits index the server DLL (BaseSrv=1, ConSrv=2, UserSrv=3, SxsSrv=4), low 16 bits index the API entry in that server's dispatch table — **the same pattern as a syscall dispatcher, but in user mode**.

```
CSR_API_NUMBER (32 bits)
┌────────────────┬────────────────┐
│  ServerId (16) │   ApiId (16)   │
│  1=BaseSrv     │  index into    │
│  2=ConSrv      │  that server's │
│  3=UserSrv     │  ApiRoutines[] │
│  4=SxsSrv      │                │
└────────────────┴────────────────┘
```

- The first time kernel32 initializes in a process, `Kernel32BaseDllInitialization` opens **`\Sessions\<N>\Windows\ApiPort`** (`<N>` = session ID from `PEB.SessionId`); the kernel hands back a **connection handle** — from then on every CSRSS call rides that port.
- The handle survives child processes only because `PsCreateUserProcess` re-inherits it during `BasepInitProcessHostInfo`. **A manually built process that skips this initialization deadlocks or crashes on its first CSRSS call** — a useful "process from scratch" sentinel for sandbox-escape research.

**The second port — SbApiPort:** `\Sessions\<N>\Windows\SbApiPort` is the **Session Manager's** view into CSRSS. `smss.exe` uses it for new sessions, new processes, and shutdown sequencing. The asymmetry is intentional: clients can only connect to **ApiPort**; **SbApiPort** is reachable only by smss.exe (PPL-protected at WinTcb-light, just like CSRSS).

> 🔥 **Forensics:** a process other than smss.exe holding a handle to SbApiPort is a **strong indicator of compromise** — the only legitimate paths to that port run inside the kernel's `PspCallProcessNotifyRoutines` callback chain.

**WinDbg check:**

```
0:000> dt ntdll!_PEB @$peb
   ...
   +0x028 SubSystemData    : 0x00000211`12345678 Void
0:000> dx -r1 ntdll!_CSR_PROCESS_CLIENT
```

---

## 🛡️ 4. CSRSS is PPL WinTcb-Light

In Win 10+, `csrss.exe` runs as **Protected Process Light (Signer = WinTcb)**. Even a SYSTEM process with `SeDebugPrivilege` **cannot**:

- open a full-access handle to CSRSS
- read/write its memory
- inject threads

> 💡 **Defensive logic:** killing or compromising CSRSS = compromising the entire subsystem = crashing the session. That justifies the protection.

---

## 💥 5. CSRSS crashes — the critical process

CSRSS is marked **critical**: if it dies, NT **bug checks with `CRITICAL_PROCESS_DIED` (0xEF)**. Configured via `EPROCESS.Flags3.Critical` and `RtlSetProcessIsCritical`.

---

## 🪟 6. win32k.sys — the "internal" kernel subsystem

**History:**

```
NT 3.1 (1993)          NT 4 (1996)                    Win 10+
GDI + USER in csrss ──► moved to kernel as win32k ──► split in three:
(user mode, ALPC       (each MessageBox needed        win32k.sys      (dispatcher)
 round-trips per       multiple ALPC round-trips      win32kbase.sys  (core)
 MessageBox = slow)    — latency killed the UI)       win32kfull.sys  (full impl)
```

- NT 4 moved GDI/USER into the kernel as **win32k.sys**, exposing **~1500 syscalls** — the "**Shadow SSDT**" (detail in Lesson 07).
- **Win 10+ split:**

| Module | Role |
|---|---|
| win32k.sys | thin entry / dispatcher — selects which child module gets the call |
| win32kbase.sys | core functionality always present: low-level windowing, message queues, USER object framework |
| win32kfull.sys | full implementation: complete GDI, advanced windowing, IME support |

- **GUI threads:** a thread becomes a "GUI thread" on its **first win32k call** — `KTHREAD.ServiceTable` switches from the Normal SSDT to the Shadow SSDT, and the thread gains access to win32k services.

---

## ⚠️ 7. Risks — win32k's LPE history

win32k is one of the most exploited components in LPE (Local Privilege Escalation) history:

- **Use-after-free** on window class
- **Type confusion** on GDI objects (`HBITMAP`, `HBRUSH`, …)
- **Integer overflow** in syscalls

**Mitigation — Win32kFilter** (via `SetProcessMitigationPolicy`): opting-in processes can **block whole win32k syscalls** — useful for sandboxes and browsers. AppContainer already blocks many.

| CVE | Component | Class | Impact |
|---|---|---|---|
| CVE-2014-4113 | win32k!xxxTrackPopupMenuEx | UAF | LPE |
| CVE-2018-8120 | win32k!SetImeInfoEx | null deref | LPE |
| CVE-2021-1732 | win32k!cwswpf | WindowState UAF | LPE |

---

## 🐧 8. Pico Providers and WSL 1

In Win 10 RS1 (1607), Microsoft re-introduced the subsystem concept through **Pico Providers** — a kernel mechanism letting a driver **intercept all syscalls** of a process marked as Pico:

```
                 normal process                    Pico process
                       │                                 │
                 syscall instruction               syscall instruction
                       │                                 │
                       ▼                                 ▼
               KiSystemCall64 ──► SSDT          Pico Provider callbacks (lxss.sys)
                       │                                 │  receives SSN + args,
                       ▼                                 │  responds however it wants
                 nt!Nt* implementation            (translates Linux syscall → NT)
```

```c
// driver call (lxss.sys does this):
PsRegisterPicoProvider(PROVIDER_ROUTINES, ProviderName);
```

**WSL 1 used this to implement the Linux ABI:**
- `lxss.sys` registered as Pico Provider for "Linux"
- `init` (Linux) ran as a **Pico process — no PEB, no normal TEB**
- Linux syscalls were interpreted in `lxss.sys`, mapping to NT equivalents (or implemented directly)

**Limitations:** 100% of Linux syscalls needed translation; native Linux ELFs ran, but not everything (much of `/proc` unsupported, expensive fork emulation). Microsoft eventually built **WSL 2** — a real Linux kernel in a **Hyper-V utility VM**, communicating via **9P over VMBus**. WSL 2 does not use Pico at all.

---

## 🔱 9. Other in-kernel subsystems

- **Hyper-V Integration** — `vmbusr.sys`, `winhv.sys`, `vid.sys`
- **Hypervisor-specific** — `securekernel.exe` (VTL 1), `skci.dll`

---

## 👀 10. Seeing this in practice

```powershell
PS> Get-Process csrss
Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
    624      24     2456       4344       2.34    600   0 csrss
    742      27     3128       5512       4.67    764   1 csrss
```

Two instances: **SI 0** (services) and **SI 1** (the interactive user) — one CSRSS per session, visible live.

**Process Explorer reveals:**
- PPL Status: **Light (WinTcb)**
- Integrity: **System**
- DLLs: `basesrv.dll`, `winsrv.dll`, `sxssrv.dll`, `sxs.dll`, `csrsrv.dll`, `csrnt.dll`
- Handles: hundreds for Window Stations, Desktops, ALPC ports

**WinDbg in kernel mode:**

```
kd> !process 0 0 csrss.exe
PROCESS ffffe50105d31080
    ...
    Image: csrss.exe
    Protection: ProtectedLight - WinTcb
    ...

kd> !alpc /lpc \Windows\ApiPort
```

---

## 🕳️ 11. Subsystems and security

- **Mahalonbis (Recon 2018 paper):** CSRSS can be used for escalation if you hold `SeImpersonatePrivilege` and convince CSRSS to open a privileged handle on your behalf (via `CsrCaptureMessageBuffer` with non-validated formats).
- **Squatting `\Windows\ApiPort`:** creating the port before legitimate CSRSS would be a DoS — but requires PPL or SYSTEM.
- **CSRSS shellcoded:** exploiting a UAF/heap bug inside CSRSS and injecting shellcode gives SYSTEM/PPL access in the session.

---

## 📊 12. Modern subsystems compared

| Subsystem | Who | Where | How does it host? |
|---|---|---|---|
| Win32 | csrss.exe + win32k.sys + client DLLs | session 0 + 1+ | native Win32 apps |
| WSL 1 | lxss.sys + init.elf | same VM | Pico processes |
| WSL 2 | utilityvm + Linux kernel | Hyper-V VM | Linux ELF binaries |
| Hyper-V Container Argon | silo + namespace overlays | same VM | container processes |
| Hyper-V Container Xenon | dedicated utility VM | VM | full container |
| WSA (Win 11 21H2–24H2) | Android utility VM | VM | Android apps (discontinued) |
| AppContainer | Lowbox token + restrictions | same session | UWP, Edge sandbox |

---

## 🧭 13. Practical implications

- **Win32 devs:** kernel32/user32 are **client DLLs** — someone (CSRSS or win32k) is doing the real work.
- **UI driver devs:** win32k is your client; understanding the **Shadow SSDT** is essential.
- **Reverse engineers:** distinguishing normal ALPC IPC from direct syscalls changes the tracing approach.
- **Malware analysts:** a process that never connects to CSRSS (e.g., direct `sysenter` without kernel32 init) is a sign of **injection or a shellcode loader**.

---

## 🧪 14. Code Lab A — probing the CSRSS port (04_csrss_port_probe.cpp)

You cannot easily call `CsrClientCallServer` from outside kernel32 initialization without breaking things — but you can **observe the ALPC port CSRSS exposes**, which proves the subsystem-server architecture is real. The program opens `\Sessions\<N>\Windows\ApiPort` via `NtOpenFile` and reports what the Object Manager says:

```cpp
// cl /EHsc /W4 04_csrss_port_probe.cpp ntdll.lib
//
// PROVES: CSRSS implements the subsystem-server pattern via a named ALPC port
//         (\Sessions\<N>\Windows\ApiPort) living in the per-session Object
//         Manager namespace.
//
// Expected on Win 10/11: STATUS_OBJECT_TYPE_MISMATCH — the Object Manager
// parses the path, FINDS the named object, and rejects the open only because
// the requested type (File) does not match the actual type (ALPC Port).
//   NAME_NOT_FOUND would mean CSRSS is dead or you are in the wrong session.
#include <windows.h>
#include <winternl.h>
#include <cstdio>

#pragma comment(lib, "ntdll.lib")

// Not in winternl.h — declare the syscall stub ourselves
extern "C" NTSTATUS NTAPI NtOpenFile(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES, PIO_STATUS_BLOCK, ULONG, ULONG);

int wmain(void) {
    // Which session am I in? → \Sessions\<that>\Windows\ApiPort
    DWORD sid = 0;
    ProcessIdToSessionId(GetCurrentProcessId(), &sid);

    wchar_t path[128];
    swprintf_s(path, L"\\Sessions\\%lu\\Windows\\ApiPort", sid);
    wprintf(L"Probing %ls\n", path);

    UNICODE_STRING u;
    RtlInitUnicodeString(&u, path);
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &u, OBJ_CASE_INSENSITIVE, NULL, NULL);

    // We open with NtOpenFile (File semantics) on PURPOSE: an ALPC Port is not
    // a file, so the TYPE MISMATCH status itself is the evidence we want.
    HANDLE h = NULL;
    IO_STATUS_BLOCK iosb = {};
    NTSTATUS s = NtOpenFile(&h, READ_CONTROL, &oa, &iosb, 0, 0);

    switch ((ULONG)s) {
        case 0x00000000:
            wprintf(L"  STATUS_SUCCESS (unexpected - object was a file?)\n");
            CloseHandle(h); break;
        case 0xC0000024:
            wprintf(L"  STATUS_OBJECT_TYPE_MISMATCH -> port exists, NOT a file\n"); break;
        case 0xC0000022:
            wprintf(L"  STATUS_ACCESS_DENIED        -> port exists, PPL/ACL block\n"); break;
        case 0xC0000034:
            wprintf(L"  STATUS_OBJECT_NAME_NOT_FOUND -> CSRSS not serving here!\n"); break;
        default:
            wprintf(L"  NTSTATUS = 0x%08lX\n", s);
    }
    return 0;
}
```

> 💡 `STATUS_OBJECT_TYPE_MISMATCH` is the most concise **empirical proof** that CSRSS implements the subsystem-server pattern via a named ALPC port in the per-session namespace. No special privilege needed for this probe.

---

## 🧩 15. CSRSS subsystem DLLs — the full inventory

CSRSS itself is a **tiny stub**; the real work happens inside loaded server DLLs. Each DLL registers a server table with CSRSS at load time, and each table entry is one ALPC-callable API. (This is what `lm m csr*` shows inside CSRSS in WinDbg.)

| DLL | Server ID | Role | Representative APIs |
|---|---|---|---|
| csrsrv.dll | (server core) | CSRSS framework — message dispatch, thread management, server-table registration | `CsrApiRequestThread`, `CsrConnectToServer`, `CsrUnhandledExceptionFilter` |
| csrnt.dll | (NT helpers) | thin layer over ntdll for CSRSS-internal use | `CsrAllocateCaptureBuffer`, `CsrCaptureMessageBuffer` |
| basesrv.dll | 1 (BaseSrv) | process control, DOS device map, drive letters, hard-error reporting | `BaseSrvCreateProcess`, `BaseSrvNlsCreateSection`, `BaseSrvDefineDosDevice` |
| winsrv.dll | 3 (UserSrv) | window stations, desktops, GUI thread registration, hard-error dialogs | `UserClientShutdown`, `UserRecordShutdownReason`, `UserGetThreadConsoleDesktop` |
| sxssrv.dll | 4 (SxsSrv) | side-by-side assembly activation context probes | `BaseSrvSxsCreateActivationContext`, `BaseSrvSxsCreateProcess` |
| conhost.exe (separate since Win 7) | n/a | console window management | hosted per-console; talks to CSRSS for legacy reasons |

**History note:** the old ConSrv (console server) lived inside CSRSS as part of winsrv.dll. Windows 7 split it out into a per-console `conhost.exe`. Windows 11 22H2 introduced `OpenConsole.exe` as the new default terminal host — but the ALPC channel structure with CSRSS remains for legacy compatibility.

**The plugin pattern** — each server DLL exports a fixed entry point:

```c
NTSTATUS NTAPI ServerDllInitialization(PCSR_SERVER_DLL LoadedServerDll);

typedef struct _CSR_SERVER_DLL {
    ULONG                Length;
    PCSR_API_ROUTINE_T   ApiRoutines;       // ← the dispatch table
    ULONG                ApiNumberBase;
    ULONG                MaxApiNumber;
    PCSR_CONNECT_CALLBACK    ConnectCallback;
    PCSR_DISCONNECT_CALLBACK DisconnectCallback;
    PCSR_HARDERROR_CALLBACK  HardErrorCallback;
    PVOID                SharedSection;
    PCSR_NEWPROCESS_CALLBACK NewProcessCallback;
    ...
} CSR_SERVER_DLL, *PCSR_SERVER_DLL;
```

> 💡 **Same pattern as a kernel driver's `DriverEntry`:** one entry point hands the framework a function table. CSRSS then routes incoming ALPC messages by `(ServerId, ApiId)` to `ApiRoutines[ApiId]` — a two-level table lookup, then a function-pointer call.

---

## 📡 16. CSR_PORT and CsrClientCallServer — the wire protocol

The ALPC message header is a standard `PORT_MESSAGE`; the body is a `CSR_API_MSG`:

```c
typedef struct _CSR_API_MSG {
    PORT_MESSAGE         h;                    // ← ALPC header
    PCSR_CAPTURE_HEADER  CaptureBuffer;        // ← captures OUT params
    CSR_API_NUMBER       ApiNumber;            // ← (ServerId << 16) | ApiId
    NTSTATUS             ReturnValue;
    ULONG                Reserved;
    union {
        BASE_API_MSG     BaseSrvApi;
        USER_API_MSG     UserSrvApi;
        SXS_API_MSG      SxsSrvApi;
        UCHAR            ApiMessageData[0xa0];
    } u;
} CSR_API_MSG;
```

The client-side helper lives in **ntdll.dll**:

```c
NTSTATUS CsrClientCallServer(
    PCSR_API_MSG ApiMessage,
    PCSR_CAPTURE_HEADER CaptureBuffer,
    CSR_API_NUMBER ApiNumber,
    ULONG DataLength);
```

It fills the `PORT_MESSAGE` header + `ApiNumber`, calls **`NtAlpcSendWaitReceivePort`** with `ALPC_MSGFLG_SYNC_REQUEST`, and waits for the reply. The connection handle is read from **`PEB.SubSystemData`**, populated by `Kernel32BaseDllInitialization` during kernel32 startup.

> ⚠️ **Practical implication:** a process built from scratch (manually-mapped PE in a remote process) that skips `Kernel32BaseDllInitialization` has a **null `PEB.SubSystemData`** — the first `CsrClientCallServer` **crashes**. Some shellcode loaders detect this and patch `PEB.SubSystemData` manually with a handle stolen from another process — fragile, but it works.

---

## 🚪 17. Why session 0 isolation matters

NT 6.0 (Vista) introduced **session 0 isolation**: services and the OS live in session 0; interactive users get sessions 1, 2, 3…

- **Before Vista:** services and the console user shared session 0 — services could display UI on the user's desktop, and user processes could send window messages to services. The classic **shatter attack** exploited this: a low-privilege process sent a `WM_TIMER` message to a privileged service's window with a callback pointer aimed at attacker memory.
- **Vista's fix was structural:** session 0 has **no interactive desktop**. Services cannot create windows the user sees; user processes in session N cannot send window messages to session 0 services (different window stations).

**Each session owns:**

```
\Sessions\<N>\
 ├─ Windows\
 │   ├─ WindowStations\WinSta0
 │   │    ├─ Default · Winlogon · Screen-saver (desktops)
 │   └─ ApiPort                      (this session's CSRSS)
 └─ BaseNamedObjects\
```

This is what lets **RDP and Fast User Switching** coexist — each user gets a separate session with its own `csrss.exe`, `winlogon.exe`, `explorer.exe`. The cost: services can no longer pop up visible dialogs (the Interactive Services Detection Service was the workaround; deprecated in Win 10 1803).

> ⚠️ **Malware consequence:** gaining SYSTEM in session 0 does **not** automatically reach the user's desktop. You need `CreateProcessAsUser` with the user's token (a process in the user's session) or session-spanning accessibility APIs (UIPI / UI Access). This boundary is why "hidden VNC" servers as services are far more elaborate than a simple shellcode loader.

---

## ✂️ 18. win32k.sys — split into base/full

Win 10 split win32k to enable **per-process opt-out** of the windowing system:

| Module | Role |
|---|---|
| win32k.sys | thin dispatcher; selects which child module gets the call |
| win32kbase.sys | base functionality always present: low-level windowing, message queues, USER object framework |
| win32kfull.sys | full functionality: complete GDI, advanced windowing, IME support |

A process can opt in to **`ProcessSystemCallDisablePolicy`** via `SetProcessMitigationPolicy`: with `DisallowWin32kSystemCalls = TRUE`, the process can no longer issue **any** win32k syscall. This is what **Chromium uses for renderers** and **Edge for content processes**. Combined with AppContainer it cuts the LPE surface dramatically — a sandboxed renderer cannot reach win32k bugs because the syscall is blocked at the kernel boundary.

> ⚠️ **Gotcha:** opt-out is **one-way**. Once a process disables win32k syscalls it can never re-enable them — so GUI apps cannot use this; only headless renderers, parsers, and sandboxed components.

---

## 🗂️ 19. ALPC port hierarchy — what CSRSS exposes

| Port path | Owner | Purpose |
|---|---|---|
| `\Sessions\<N>\Windows\ApiPort` | csrss.exe | client ↔ CSRSS subsystem calls |
| `\Sessions\<N>\Windows\SbApiPort` | csrss.exe | smss.exe ↔ CSRSS (sessions, process-create notifications) |
| `\SmApiPort` | smss.exe | csrss.exe / wininit.exe ↔ smss.exe (session manager) |
| `\Sessions\<N>\Windows\ThemeApiPort` | UxTheme service | theme requests |
| `\Sessions\<N>\Windows\ConsoleEventPort` | conhost.exe | console event delivery |
| `\Sessions\<N>\Windows\WindowsErrorReportingServicePort` | WER | error reporting |
| `\Sessions\<N>\Windows\PowerMonitorPort` | power service | display power events |

> 💡 **Diagnostic:** in **WinObj**, navigate to `\Sessions\<N>\Windows\` — all of these appear as ALPC Port objects. Their absence (or presence under unexpected owners) is a strong forensic signal.

---

## 🚀 20. Worked example — CreateProcessW still needs CSRSS

`CreateProcessW` is one of the calls that still requires CSRSS participation, because CSRSS maintains a "process list" used for hard-error reporting and shutdown coordination:

```
1. app ──► kernel32!CreateProcessW ──► kernelbase!CreateProcessInternalW
2. CreateProcessInternalW does the user-mode bulk: open image, parse PE,
   build parameters, create section...
3. NtCreateUserProcess (Vista+; replaced NtCreateProcess + NtCreateThread pair)
   atomically creates process + initial thread in the kernel
4. kernel raises process-create notification via PsCallProcessNotifyRoutines
   ← EDRs and AV register here
5. kernel also notifies CSRSS: PspCallProcessNotifyRoutines → CsrCreateProcess
   records the new process
6. CSRSS adds it to its internal list; if requested, sets up the new console
7. CreateProcessInternalW returns PROCESS_INFORMATION to the caller
```

> ⚠️ **Process ghosting foundation:** a process created via `NtCreateUserProcess` **without** `CreateProcessInternalW` (e.g., a driver calling `ZwCreateUserProcess`) **bypasses CSRSS registration** — "invisible" to CSRSS: Process Explorer may not show it correctly, hard-error reporting won't function for it, shutdown coordination may hang waiting for it.

---

## 🏰 21. CSRSS in the protection hierarchy

PPL signer levels, lowest → highest:

| Level | Name | Examples |
|---|---|---|
| 0 | None | most user processes |
| 1 | Authenticode | code-signed with any cert |
| 2 | CodeGen | code generation services |
| 3 | Antimalware | AV/EDR engines (Defender, Crowdstrike, …) |
| 4 | LSA | LSASS components (when LSA PPL is on) |
| 5 | Windows | specific Windows-signed components |
| 6 | **WinTcb** | **CSRSS, smss, services** — the most trusted user-mode processes |
| 7 | WinSystem | reserved, highest |

A process at PPL WinTcb **cannot be opened with destructive access by anything below WinTcb** — even another SYSTEM-elevated process with `SeDebugPrivilege` cannot read CSRSS's memory or terminate it. The only paths in: a vulnerability inside CSRSS itself (rare but published) or a driver that bypasses PPL (Microsoft revokes discovered ones).

---

## ⚠️ 22. Common pitfalls

- **Assuming CSRSS lives only in session 0** — there is **one CSRSS per session**; killing one takes down only that session, but each is critical to its own session.
- **`OpenProcess(PROCESS_VM_READ, ...)` against CSRSS** — even as SYSTEM you get a reduced handle; PPL WinTcb-Light blocks the read.
- **Creating a process bypassing `CreateProcessInternalW`** — unregistered with CSRSS; tools depending on CSRSS's process list (some shutdown coordinators) misbehave.
- **Treating `\Windows\ApiPort` as one global object** — it is per-session: `\Sessions\1\Windows\ApiPort` ≠ `\Sessions\2\Windows\ApiPort`. Mixing them is a classic cross-session tooling bug.
- **Forgetting CSRSS is critical** — killing it deliberately bug-checks the system (`CRITICAL_PROCESS_DIED = 0xEF`); some malware tries this, some test scripts trigger it accidentally.
- **Assuming win32k.sys is always loaded** — on Server Core (especially Win 11+ Server SKU) win32k loads but no GUI desktop is constructed; Nano Server (deprecated) didn't load it at all.

---

## 🧪 23. Code Lab B — enumerating per-session named objects (04b_enum_session_objects.cpp)

A follow-up to the port probe: `NtOpenDirectoryObject` + `NtQueryDirectoryObject` let a user-mode tool **walk an Object Manager directory** and list its members. This dumps `\Sessions\<N>\Windows\` for the current session:

```cpp
// cl /EHsc /W4 04b_enum_session_objects.cpp ntdll.lib
//
// PROVES: the per-session \Sessions\<N>\Windows directory is a real Object
//         Manager directory holding CSRSS's ALPC ports + window stations.
//
// Expected: ApiPort (ALPC Port), SbApiPort (ALPC Port), ThemeApiPort,
//           WindowStations symbolic links, error-reporting ports.
// FORENSIC CHECK: every ALPC Port here should belong to csrss.exe (or a
// well-known Windows service). An unfamiliar ALPC port in this directory is
// one of the cleanest indicators of malware that installed its own
// subsystem-style server.
#include <windows.h>
#include <winternl.h>
#include <cstdio>

#pragma comment(lib, "ntdll.lib")

#define DIRECTORY_QUERY 0x0001

// Not in winternl.h — declare the syscall stubs ourselves
extern "C" NTSTATUS NTAPI NtOpenDirectoryObject(
    PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES);
extern "C" NTSTATUS NTAPI NtQueryDirectoryObject(
    HANDLE, PVOID, ULONG, BOOLEAN, BOOLEAN, PULONG, PULONG);

// One entry per object in the directory (two UNICODE_STRINGs back to back)
typedef struct {
    UNICODE_STRING Name;
    UNICODE_STRING TypeName;
} OBJECT_DIRECTORY_INFORMATION;

int wmain(void) {
    // Same per-session path pattern as the port probe — but a DIRECTORY this time
    DWORD sid = 0;
    ProcessIdToSessionId(GetCurrentProcessId(), &sid);

    wchar_t path[128];
    swprintf_s(path, L"\\Sessions\\%lu\\Windows", sid);
    wprintf(L"Enumerating %ls\n", path);

    UNICODE_STRING u;
    RtlInitUnicodeString(&u, path);
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &u, OBJ_CASE_INSENSITIVE, NULL, NULL);

    HANDLE h = NULL;
    NTSTATUS s = NtOpenDirectoryObject(&h, DIRECTORY_QUERY, &oa);
    if (s != 0) {
        wprintf(L"  open failed: 0x%08lX\n", (ULONG)s);
        return 1;
    }

    // Pagination: each call fills the buffer with as many entries as fit;
    // ctx is the restart key — pass the same buffer back until done.
    BYTE buf[4096];
    ULONG ctx = 0, ret = 0;
    while ((s = NtQueryDirectoryObject(h, buf, sizeof(buf), TRUE, FALSE,
                                       &ctx, &ret)) == 0) {
        auto* info = reinterpret_cast<OBJECT_DIRECTORY_INFORMATION*>(buf);
        if (info->Name.Length == 0) break;          // end-of-directory marker
        wprintf(L"  %-30.*ls  [%.*ls]\n",           // Name  [TypeName]
                info->Name.Length / 2, info->Name.Buffer,
                info->TypeName.Length / 2, info->TypeName.Buffer);
    }

    CloseHandle(h);
    return 0;
}
```

Expected: `ApiPort` (ALPC Port) · `SbApiPort` (ALPC Port) · `ThemeApiPort` · several **WindowStations** symbolic links · one or two error-reporting ports.
