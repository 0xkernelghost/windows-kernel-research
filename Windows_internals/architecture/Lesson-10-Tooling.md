# Lesson 10 — Tooling: The Windows Internals Inspection Arsenal

## Overview

This lesson maps the tools of the Windows internals ecosystem — debuggers, process inspectors, telemetry collectors, static analysis tools, and forensics suites. The goal is knowing **which tool to reach for** when you need a specific answer, and understanding what each tool is actually doing under the hood.

---

## Toolchain Map

![Toolchain Map](assets/Lesson-10-toolchain-map.svg)

### Quick Decision Guide

| Question | Tool |
|---|---|
| "What struct layout is this?" | WinDbg `dt` |
| "What process is doing this?" | Process Monitor (filter!) |
| "What happened over time?" | Sysmon + Event Log |
| "What persists at boot?" | Autoruns |
| "What does this binary do?" | IDA / Ghidra (static) |
| "Step through this code" | x64dbg (user) / WinDbg (kernel) |
| "Who holds this file handle?" | Handle.exe / Process Explorer |
| "What's in Object Manager?" | WinObj |
| "Performance problem in kernel?" | wpr + WPA (ETW trace) |
| "Offline RAM dump?" | Volatility 3 |
| "Memory layout of process?" | VMMap |
| "BSOD post-mortem?" | WinDbg `!analyze -v` |

---

## WinDbg — The #1 Tool

![WinDbg Modes & Commands](assets/Lesson-10-windbg-modes.svg)

### Two Flavors

| Flavor | Notes |
|---|---|
| **WinDbg Preview** | Modern UI, Microsoft Store, TTD built-in, LINQ `dx` queries. Recommended. |
| **WinDbg Classic** (WDK) | Older UI, sometimes faster on huge dumps. Keep as fallback. |

### Debugging Modes

| Mode | Use Case | Breakpoints? |
|---|---|---|
| User-mode | Attach to process or launch | Yes |
| Kernel-mode | Separate machine/VM over network or serial | Yes |
| Live local kernel | Read kernel state of running OS | No (read-only) |
| Crash dump | Open .dmp file (BSOD post-mortem) | N/A (static) |
| Time Travel Debug (TTD) | Record execution, rewind/replay | Yes (retroactive) |

### Mandatory Setup: Symbol Server

```
setx _NT_SYMBOL_PATH "srv*C:\symbols*https://msdl.microsoft.com/download/symbols"
```

In WinDbg:
```
.symfix
.reload /f
```

Without symbols, all structure commands return garbage. This is the **first thing** to configure.

### Command Reference — Symbols & Modules

```
.symfix                            ; set symbol path to MS server
.reload /f                         ; force reload all symbols
.reload /user                      ; reload user-mode symbols
lm                                 ; list loaded modules
lm m nt                            ; modules matching "nt"
x nt!Nt*                           ; symbols matching pattern
dt nt!_EPROCESS                    ; structure layout
dt nt!_EPROCESS @$proc             ; decode struct at current process
```

### Command Reference — Process & Thread

```
!process 0 0                       ; brief list all processes
!process <addr> 7                  ; full detail for one process
!thread <addr>                     ; thread details
!ready                             ; ready queue threads
!running                           ; currently running threads
.process /i <addr>                 ; switch to process context
.thread <addr>                     ; switch to thread context
```

### Command Reference — Objects & Memory

```
!handle                            ; list all handles
!handle <h> f                      ; detail for one handle
!object <addr>                     ; object header decode
!vad <addr>                        ; VAD tree walk (kernel)
!pte <addr>                        ; page table walk
!pcr / !prcb                       ; per-CPU structures
!irp <addr>                        ; IRP details
!fltkd.frame                       ; filter manager frames
!devstack <addr>                   ; device stack
```

### Command Reference — Advanced & Crash Analysis

```
!analyze -v                        ; crash analysis (automatic!)
.cxr <addr>                        ; switch to context record
!stacks 2                          ; all thread stacks system-wide
!locks                             ; all held ERESOURCE locks
!filecache                         ; Cache Manager state
!memusage                          ; system-wide memory breakdown
!poolused 2                        ; pool by tag, sorted by size
!poolfind <tag>                    ; find allocations by tag
!verifier 3 <driver>               ; Driver Verifier state
!chkimg <module>                   ; check image hash (patched?)
!sysinfo gbinfo                    ; SMBIOS system info
!wmitrace.loggers                  ; active ETW sessions
.dump /ma /u c:\foo.dmp            ; full memory dump (kernel-side)
```

### Command Reference — dx (LINQ-style) Queries

```
dx Debugger.Sessions[0].Processes           ; all processes as objects
dx -r1 @$proc.Threads                       ; threads of current process
dx -g @$proc.Threads                        ; grid/table view
```

### Breakpoints

```
bp nt!NtCreateFile                                       ; simple
bp nt!NtCreateFile "j poi(@rcx) = 0xdeadbeef '';'gc'"   ; conditional
bm nt!Nt*Process*                                        ; wildcard
```

### kdnet (Network Kernel Debugging)

On target VM:
```
bcdedit /debug on
bcdedit /dbgsettings net hostip:HOST_IP port:50000 key:1.2.3.4
```
Reboot. From host WinDbg: File → Attach to Kernel → Net.

---

## Sysinternals Suite

### Process Explorer

![Process Explorer Internals](assets/Lesson-10-procexp-internals.svg)

Every column maps to a documented API:

| Column | API Under the Hood |
|---|---|
| Process tree | `CreateToolhelp32Snapshot` or `NtQuerySystemInformation(SystemProcessInformation)` |
| Parent PID | `SYSTEM_PROCESS_INFORMATION.InheritedFromUniqueProcessId` |
| Integrity level | `GetTokenInformation(TokenIntegrityLevel)` |
| Verified Signer | `WinVerifyTrust()` against image on disk |
| Handles list | `NtQuerySystemInformation(SystemExtendedHandleInformation)` + `NtQueryObject()` |
| PPL status | `NtQueryInformationProcess(ProcessProtectionInformation)` |

Key features:
- Tree view of processes
- Per-process: handles, threads, .NET assemblies, performance, security tab
- Image verification (Verified Signer column)
- Handle search (Ctrl+F)
- Replace Task Manager: Options → "Replace Task Manager"

**Critical defensive detail**: PPL (Protected Process Light) status. A process named `lsass.exe` running without WinTcb signer level is a strong signal of credential theft tooling.

**Pitfall**: "Verified Signer" does NOT check dbx revocation. A revoked certificate still shows "Verified." Use `signtool verify /pa /v <file>` for proper revocation checking.

### Process Monitor

- Captures every file, registry, process/thread, network event in real-time
- **Filtering is essential** — without it, ProcMon is overwhelming
- Filter on: Process Name, Operation, Path, Result
- Save to `.pml` for later analysis
- "Tools → Process Tree" gives historical view
- **Pitfall**: Filtering is in-memory only. Massive captures OOM the GUI. Use `procmon /backingfile foo.pml` for large captures.

### Autoruns

- Lists everything that auto-runs: Run/RunOnce, services, scheduled tasks, drivers, codecs, COM hijacks, AppInit_DLLs, IFEO debuggers, Office addins, Print Monitors
- Verify signatures column
- Submit hashes to VirusTotal (Options → Scan Options)

### Other Sysinternals

| Tool | Purpose |
|---|---|
| `Handle.exe` | Find who has handle to file X |
| `ListDLLs` | Per-process DLL inventory |
| `VMMap` | Per-process virtual address space visualization |
| `RAMMap` | System-wide physical memory consumption |
| `Strings` | Extract strings from any binary |
| `WinObj` | Browse Object Manager namespace (`\Device`, `\Driver`, `\BaseNamedObjects`) |
| `AccessChk` | Audit DACLs on files, registry, services, kernel objects |

### AccessChk Examples

```
accesschk -wuv "C:\Program Files\..."     ; writable by non-admin?
accesschk -k HKLM\Software\Microsoft -s   ; registry DACL audit
accesschk -c spooler                       ; service permissions
accesschk -p notepad                       ; process permissions
```

**Pitfall**: `accesschk -p` on a PPL process returns empty. The tool cannot read a protected process's token.

---

## Sysmon — Endpoint Telemetry

![Sysmon Events](assets/Lesson-10-sysmon-events.svg)

### Installation

```
Sysmon64 -accepteula -i sysmonconfig-export.xml
```

Recommended config: [Olaf Hartong's sysmon-modular](https://github.com/olafhartong/sysmon-modular)

### Event ID Reference

| ID | Event | Detection Use |
|---|---|---|
| 1 | Process Create | Parent/child anomalies, command-line scrutiny |
| 2 | File Creation Time Changed | Anti-forensics (timestomping) |
| 3 | Network Connection | C2 detection, lateral movement |
| 4 | Sysmon Service State | Tamper detection |
| 5 | Process Terminated | Crash analysis |
| 6 | Driver Loaded | Unsigned driver detection (BYOVD) |
| 7 | Image Loaded | DLL injection, unsigned DLLs |
| 8 | CreateRemoteThread | Classic code injection |
| 9 | Raw Access Read | Direct disk access (ransomware) |
| 10 | ProcessAccess | **LSASS handle opens (credential theft!)** |
| 11 | File Create | Temp file drops, payload staging |
| 12-14 | Registry create/set/rename | Persistence detection |
| 15 | File Stream Create | Alternate Data Streams (ADS) |
| 17-18 | Pipe create/connect | Named pipe IPC, C2 comms |
| 19-21 | WMI events | WMI persistence |
| 22 | DNS Query | DNS beaconing, DoH bypass |
| 23 | File Delete Archived | Anti-forensics |
| 24 | Clipboard Change | Data exfiltration |
| 25 | Process Tampering | Hollowing, doppelganging |
| 26 | File Delete Logged | Wiper detection |

### Top 5 High-Value Detections

1. **ID 10** on lsass.exe → credential theft (Mimikatz, comsvcs MiniDump)
2. **ID 1** with suspicious parent→child: winword.exe → cmd.exe → powershell.exe
3. **ID 8** targeting processes you don't own → code injection
4. **ID 6** with unsigned or revoked signer → BYOVD kernel rootkit
5. **ID 25** on critical processes → process hollowing/doppelganging

**Pitfall**: Sysmon config XML schema changes between versions. Always re-run `Sysmon -c config.xml` after upgrades and check the event log for parse errors.

---

## ETW (Event Tracing for Windows)

### Key Provider GUIDs

| Provider | GUID | Logs |
|---|---|---|
| Kernel-Process | `{22FB2CD6-0E7B-422B-A0C7-2FAD1FD0E716}` | Process/thread/image events |
| Kernel-File | `{EDD08927-9CC4-4E65-B970-C2560FB5C289}` | File create/read/write/close |
| Kernel-Registry | `{70EB4F03-C1DE-4F73-A051-33D13D5413BD}` | Registry operations |
| Kernel-Network | `{7DD42A49-5329-4832-8DFD-43D979153A88}` | TCP/UDP connect/send/recv |
| Kernel-Memory | `{D1D93EF7-E1F2-4F45-9943-03D245FE6C00}` | Page in/out, working set |
| Threat-Intelligence | `{F4E1897C-BB5D-5668-F1D8-040F4D8DD344}` | Security ops (**PPL-only**) |
| DotNETRuntime | `{E13C0D23-CCBC-4E12-931B-D9CC2EEE27E4}` | CLR GC, exceptions, JIT |
| DNS-Client | `{1C95126E-7EEA-49A9-A3FE-A378B03DDB4D}` | DNS resolution |
| PowerShell | `{A0C1853B-5C40-4B15-8766-3CF1C58F985A}` | ScriptBlock + Pipeline logging |
| WinHTTP | `{7D44233D-3055-4B9C-BA38-0BE8F4A75DAC}` | WinHTTP requests |
| Win32k | `{8C416C79-D49B-4F01-A467-E56D3AA8234C}` | GUI subsystem events |
| Antimalware | `{751EF305-6B5E-4A4B-B5A6-8B6F9EDF1F0F}` | Defender scans |

### ETW Tools

| Tool | Description |
|---|---|
| **PerfView** | Microsoft GUI, captures ETW + analyzes. Best for perf investigation. |
| **wpr.exe + WPA** | Windows Performance Recorder / Analyzer (in WDK or standalone) |
| **xperf** | Command-line ETW control |
| **logman** | Built-in ETW session management |
| **krabsetw** | C++ library to consume ETW programmatically |

### ETW Capture Example

```
wpr -start GeneralProfile -filemode
... do thing ...
wpr -stop trace.etl
wpa trace.etl
```

### PowerShell ETW

```powershell
New-NetEventSession -Name foo -CaptureMode SaveToFile -LocalFilePath C:\trace.etl
Add-NetEventProvider -Name "Microsoft-Windows-DNS-Client" -SessionName foo
Start-NetEventSession foo
# ... do thing ...
Stop-NetEventSession foo
```

**Pitfall**: `Get-EtwTraceSession` requires admin. Non-admin queries return zero sessions even when sessions exist.

---

## Disassemblers & Dynamic Analysis

### IDA Pro / IDA Free

- The de-facto standard for static binary analysis
- IDA Free: limited but sufficient for basic RE
- Decompiler: Pro only (commercial)

### Ghidra (NSA)

- Free, open-source
- Decompiler included
- Less polished UI but improving rapidly

### Binary Ninja

- Newer, highly scriptable
- Commercial (student discount available)

### x64dbg

- Live user-mode debugger with disassembly
- Key plugins: ScyllaHide (anti-anti-debug), xAnalyzer, ApiAvailability

### API Monitor

- Captures every Win32 / Native API call of a process
- Configure which APIs to monitor (huge list)
- Essential for malware analysis
- Source: rohitab.com/apimonitor

---

## Forensics Tools

### Volatility 3

```
vol -f memory.dmp windows.pslist          ; process list
vol -f memory.dmp windows.cmdline         ; command lines
vol -f memory.dmp windows.handles --pid 1234  ; handles for PID
vol -f memory.dmp windows.malfind         ; suspicious memory regions
```

### Eric Zimmerman Tools

| Tool | Purpose |
|---|---|
| MFTECmd | Parse $MFT |
| RegistryExplorer / RECmd | Offline registry hive parsing |
| Amcache parser | Application execution history |
| PECmd | Prefetch file parsing |
| JLECmd | Jump list parsing |

### PE Inspection

- **Detect It Easy (DIE)** — PE packer/compiler detection
- **PE-bear** — PE inspection and editing
- **dumpbin** — CLI PE header inspection (`dumpbin /headers`, `/imports`, `/exports`)

---

## Driver Development

### Visual Studio + WDK

- File → New Project → Driver → KMDF
- F5 to deploy and debug (auto-configures kernel debugger)
- Templates set up: test signing, INF file, debug configuration

### EWDK

Standalone WDK + MSVC for CI builds without Visual Studio.

### Test Signing

```
bcdedit /set testsigning on
```

---

## Code in Practice

### Mini Process Explorer (~50 lines)

```cpp
// cl /EHsc /W4 10_mini_procexp.cpp advapi32.lib
#include <windows.h>
#include <tlhelp32.h>
#include <sddl.h>
#include <cstdio>

static const wchar_t* IntegrityName(DWORD rid) {
    if (rid < SECURITY_MANDATORY_LOW_RID)         return L"Untrusted";
    if (rid < SECURITY_MANDATORY_MEDIUM_RID)      return L"Low";
    if (rid < SECURITY_MANDATORY_HIGH_RID)        return L"Medium";
    if (rid < SECURITY_MANDATORY_SYSTEM_RID)      return L"High";
    if (rid < SECURITY_MANDATORY_PROTECTED_PROCESS_RID) return L"ProtectedProcess";
    return L"ProtectedProcess";
}

static void PrintIntegrity(DWORD pid) {
    HANDLE p = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
    if (!p) { wprintf(L"%-12s", L"(denied)"); return; }
    HANDLE t = NULL;
    if (!OpenProcessToken(p, TOKEN_QUERY, &t)) {
        wprintf(L"%-12s", L"(no token)"); CloseHandle(p); return;
    }
    DWORD len = 0;
    GetTokenInformation(t, TokenIntegrityLevel, NULL, 0, &len);
    BYTE buf[256] = {};
    if (len <= sizeof(buf) &&
        GetTokenInformation(t, TokenIntegrityLevel, buf, len, &len)) {
        auto* tml = reinterpret_cast<TOKEN_MANDATORY_LABEL*>(buf);
        DWORD rid = *GetSidSubAuthority(tml->Label.Sid,
                       (DWORD)(*GetSidSubAuthorityCount(tml->Label.Sid) - 1));
        wprintf(L"%-12ls", IntegrityName(rid));
    } else {
        wprintf(L"%-12s", L"?");
    }
    CloseHandle(t); CloseHandle(p);
}

int wmain(void) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 1;
    PROCESSENTRY32W pe = { sizeof(pe) };
    wprintf(L"%-6s %-6s %-12s %ls\n", L"PID", L"PPID", L"Integrity", L"Image");
    if (Process32FirstW(snap, &pe)) {
        do {
            wprintf(L"%-6lu %-6lu ", pe.th32ProcessID, pe.th32ParentProcessID);
            PrintIntegrity(pe.th32ProcessID);
            wprintf(L" %ls\n", pe.szExeFile);
        } while (Process32NextW(snap, &pe));
    }
    CloseHandle(snap);
    return 0;
}
```

Run as normal user: most processes show correctly, PPL processes (lsass, csrss) show `(denied)`. Run elevated: PPL processes still show `(denied)` — which proves PPL is working.

### NtQuerySystemInformation Process List

```cpp
// cl /EHsc /W4 10b_proclist_ntquery.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <cstdio>
#include <cstdlib>

#ifndef SystemProcessInformation
#define SystemProcessInformation 5
#endif

typedef struct _SYSTEM_PROCESS_INFORMATION_EX {
    ULONG          NextEntryOffset;
    ULONG          NumberOfThreads;
    LARGE_INTEGER  WorkingSetPrivateSize;
    ULONG          HardFaultCount;
    ULONG          NumberOfThreadsHighWatermark;
    ULONGLONG      CycleTime;
    LARGE_INTEGER  CreateTime;
    LARGE_INTEGER  UserTime;
    LARGE_INTEGER  KernelTime;
    UNICODE_STRING ImageName;
    KPRIORITY      BasePriority;
    HANDLE         UniqueProcessId;
    HANDLE         InheritedFromUniqueProcessId;
    ULONG          HandleCount;
    ULONG          SessionId;
    ULONG_PTR      UniqueProcessKey;
    SIZE_T         PeakVirtualSize;
    SIZE_T         VirtualSize;
    ULONG          PageFaultCount;
    SIZE_T         PeakWorkingSetSize;
    SIZE_T         WorkingSetSize;
} SYSTEM_PROCESS_INFORMATION_EX;

extern "C" NTSTATUS NTAPI NtQuerySystemInformation(
    ULONG, PVOID, ULONG, PULONG);

int wmain(void) {
    ULONG size = 1 << 20;
    PBYTE buf = NULL;
    NTSTATUS s;
    for (;;) {
        buf = static_cast<PBYTE>(malloc(size));
        if (!buf) return 1;
        ULONG ret = 0;
        s = NtQuerySystemInformation(SystemProcessInformation,
                                     buf, size, &ret);
        if (s == 0xC0000004 /*INFO_LENGTH_MISMATCH*/) {
            free(buf); size *= 2; continue;
        }
        break;
    }
    if (s != 0) { wprintf(L"NTSTATUS 0x%lx\n", s); free(buf); return 1; }

    wprintf(L"%-6s %-32s %5s %12s %12s\n",
            L"PID", L"Image", L"Thrd", L"User(ms)", L"Kernel(ms)");

    auto* pi = reinterpret_cast<SYSTEM_PROCESS_INFORMATION_EX*>(buf);
    for (;;) {
        ULONGLONG userMs = (ULONGLONG)pi->UserTime.QuadPart / 10000;
        ULONGLONG kernMs = (ULONGLONG)pi->KernelTime.QuadPart / 10000;
        wprintf(L"%-6Iu %-32.32ls %5lu %12llu %12llu\n",
                (SIZE_T)(uintptr_t)pi->UniqueProcessId,
                pi->ImageName.Buffer ? pi->ImageName.Buffer
                                     : L"(System Idle)",
                pi->NumberOfThreads, userMs, kernMs);
        if (pi->NextEntryOffset == 0) break;
        pi = reinterpret_cast<SYSTEM_PROCESS_INFORMATION_EX*>(
            reinterpret_cast<PBYTE>(pi) + pi->NextEntryOffset);
    }
    free(buf);
    return 0;
}
```

Key diagnostic metrics:
- **NumberOfThreads**: Thousands = pathological (thread-pool leak)
- **KernelTime > UserTime**: Process is I/O-bound or thrashing on kernel resource
- **HandleCount**: High count = handle leak
- **WorkingSetSize**: Memory pressure indicator

---

## Practical Setup Checklist

- [ ] Windows 10/11 dev VM (Hyper-V / VMware / VirtualBox)
- [ ] Symbol server configured (`_NT_SYMBOL_PATH`)
- [ ] WinDbg Preview installed
- [ ] Sysinternals Suite extracted to `C:\Tools\Sysinternals` and on PATH
- [ ] Visual Studio 2022 + Windows SDK + WDK
- [ ] Test signing enabled (`bcdedit /set testsigning on`)
- [ ] Snapshot taken (rollback after kernel experiments)

---

## Version History

| Release | Tooling Change |
|---|---|
| Win 10 1607 | Sysmon 6+; WinDbg Preview ships in Store |
| Win 10 1709 | TTD (Time Travel Debugging) in WinDbg Preview |
| Win 10 1809 | `Get-EtwTraceSession` PowerShell cmdlets |
| Win 10 1903 | Sandbox feature for one-off VMs |
| Win 11 21H2 | WinDbgX as default WinDbg flavor |
| Win 11 22H2 | Sysmon 14 with FileBlockExecutable/Shredding |
| Win 11 24H2 | Native procmon-like ETW filtering in `Get-WinEvent` |
| Server 2022 | DTrace-via-ETW bridge |
| Server 2025 | Hot-patching: kernel debug without reboot |

---

## Common Pitfalls

1. **WinDbg Preview vs Classic dump format disagreement** — some old dumps show "Cannot find module" in Preview. Fix: `.symfix; .reload /f`. Keep both installed.

2. **Process Explorer "Verified Signer" doesn't check revocation** — revoked certs still show "Verified". Use `signtool verify /pa /v` for proper checking.

3. **ProcMon OOMs on massive captures** — use `procmon /backingfile foo.pml` or convert to CSV with `procmon /SaveAs foo.csv /SaveAs1Csv`.

4. **Sysmon config schema changes between versions** — re-run `Sysmon -c config.xml` after upgrades.

5. **`accesschk -p` on PPL returns empty** — cannot read protected process token. Silence = PPL working.

6. **`Get-EtwTraceSession` requires admin** — non-admin sees zero sessions.

7. **TTD recordings are huge** — 30 seconds of a busy process = 10+ GiB. Set MaxRecordSize carefully. No kernel-mode TTD support.

8. **Symbol server leaks metadata** — each `.reload` reveals which binaries you debug. Use local mirror in sensitive environments.

---

## Quick Revision Summary

- **WinDbg** = THE tool: kernel/user debug, crash dumps, TTD, `dx` LINQ queries
- **Symbol server** = mandatory first step (`_NT_SYMBOL_PATH`)
- **Process Explorer** = every column is a documented API (`NtQuerySystemInformation`, `GetTokenInformation`, etc.)
- **PPL detection** = lsass.exe without WinTcb signer = credential theft signal
- **Process Monitor** = real-time file/reg/net tracing with filtering
- **Sysmon** = persistent ETW collector; ID 10 (ProcessAccess on LSASS) = top detection
- **Autoruns** = comprehensive persistence enumeration
- **ETW providers** = kernel-level telemetry; Threat-Intelligence provider is PPL-only
- **Forensics** = Volatility 3 for RAM, Eric Zimmerman tools for filesystem artifacts
- **IDA/Ghidra** = static RE; x64dbg = dynamic user-mode stepping
