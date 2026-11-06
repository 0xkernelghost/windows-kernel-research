# Lesson 09 — Process Enumeration

> **Goal**: know all the ways to enumerate processes — Toolhelp, PSAPI, NtQuerySystemInformation, WMI, ETW — their tradeoffs, and which is "stealthier".

---

## Methods

### 1. ToolHelp32 (tlhelp32.h) — easy, well-known

```c
HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
PROCESSENTRY32W pe = { sizeof(pe) };
if (Process32FirstW(snap, &pe)) {
    do {
        wprintf(L"PID %5lu  %s\n", pe.th32ProcessID, pe.szExeFile);
    } while (Process32NextW(snap, &pe));
}
CloseHandle(snap);
```

**Pros**: trivial, kernel32-only.
**Cons**: snapshots — may be stale; commonly hooked by EDR.

### 2. PSAPI — EnumProcesses

```c
DWORD pids[1024], cb;
EnumProcesses(pids, sizeof(pids), &cb);
DWORD n = cb / sizeof(DWORD);
for (DWORD i = 0; i < n; ++i) {
    HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pids[i]);
    if (h) {
        WCHAR name[MAX_PATH];
        GetModuleBaseNameW(h, NULL, name, MAX_PATH);
        wprintf(L"PID %5lu  %s\n", pids[i], name);
        CloseHandle(h);
    }
}
```

**Pros**: simple; gives PIDs only (need OpenProcess to get name).
**Cons**: requires psapi.dll.

Toolhelp's snapshot is built by `CreateToolhelp32Snapshot` → `NtCreateSnapshot` → kernel walks `PsActiveProcessHead` and copies into a memory section. So under the hood it's the same kernel mechanic as `NtQuerySystemInformation`, but with an extra copy and a different syscall fingerprint. EDR hooks on `kernel32!CreateToolhelp32Snapshot` are common precisely because malware authors keep using it — it's the most-documented API on MSDN. Calls to `NtCreateSnapshot` directly are rare in legit software and therefore high-signal when an EDR sees them.

### 3. NtQuerySystemInformation — preferred for stealth

```c
NTSTATUS s;
ULONG sz = 0x10000;
PVOID buf = nullptr;
do {
    free(buf);
    buf = malloc(sz);
    s = NtQuerySystemInformation(SystemProcessInformation, buf, sz, &sz);
} while (s == STATUS_INFO_LENGTH_MISMATCH);

auto* spi = (PSYSTEM_PROCESS_INFORMATION)buf;
while (true) {
    wprintf(L"PID %5lu  T %3lu  %.*s\n",
        (ULONG)(ULONG_PTR)spi->UniqueProcessId,
        spi->NumberOfThreads,
        spi->ImageName.Length / 2,
        spi->ImageName.Buffer ? spi->ImageName.Buffer : L"");
    if (!spi->NextEntryOffset) break;
    spi = (PSYSTEM_PROCESS_INFORMATION)((PUCHAR)spi + spi->NextEntryOffset);
}
free(buf);
```

**Pros**: only ntdll; rich info (threads, handles, IO counts, even per-thread).
**Cons**: uses Native API.

### 4. WMI — Win32_Process

```powershell
# COM-based; verbose. PowerShell:
Get-CimInstance Win32_Process | ft ProcessId, Name, CommandLine
```

**Pros**: high-level, includes CommandLine, ParentPid, CreationDate.
**Cons**: slow; depends on winmgmt service.

### 5. WTSAPI

```c
WTS_PROCESS_INFOW* info;  DWORD count;
WTSEnumerateProcessesW(WTS_CURRENT_SERVER_HANDLE, 0, 1, &info, &count);
for (DWORD i = 0; i < count; ++i) {
    wprintf(L"S%lu  PID %lu  %s\n",
        info[i].SessionId, info[i].ProcessId, info[i].pProcessName);
}
WTSFreeMemory(info);
```

**Pros**: reports session ID directly.
**Cons**: requires wtsapi32.dll.

### 6. Kernel-mode (driver)

```c
// walk PsActiveProcessHead via ActiveProcessLinks — see Lesson 01
PEPROCESS p = PsInitialSystemProcess;
PLIST_ENTRY head = &p->ActiveProcessLinks;
for (PLIST_ENTRY e = head->Flink; e != head; e = e->Flink) {
    PEPROCESS cur = CONTAINING_RECORD(e, EPROCESS, ActiveProcessLinks);
    DbgPrint("PID %p Name %s\n",
             cur->UniqueProcessId,
             PsGetProcessImageFileName(cur));
}
```

Or `PsLookupProcessByProcessId` for known PIDs.

### 7. ETW Process providers

`Microsoft-Windows-Kernel-Process` (GUID `{22fb2cd6-0e7b-422b-a0c7-2fad1fd0e716}`) emits Event 1 (process create) and Event 2 (process exit). Subscribe via `EnableTraceEx2` + IOCP-style consumer.

---

## NtQuerySystemInformation Internals

A non-obvious detail of `SystemProcessInformation`: the kernel-side handler `ExpQuerySystemInformation` holds `PspActiveProcessMutex` shared for the entire walk and copies each `_EPROCESS` snapshot into your user buffer one entry at a time. For a system with ~300 processes the call costs ~5-10 ms and ~200 KB. A common tuning trick is to call `SystemExtendedProcessInformation` (class 57) instead — same layout but with per-thread extended info and slightly different access checks. Some EDRs hook the user-mode side of `NtQuerySystemInformation` by patching the ntdll stub; the workaround is direct syscall (Hell's Gate / Halo's Gate / indirect syscall via `Nt*` SSN extraction from a fresh ntdll mapping). That arms-race is why pure user-mode EDR hooks are widely considered obsolete in 2024+ — kernel callbacks remain the source of truth.

---

## Tradeoffs

| Method | Stealth (vs EDR hooks) | Detail | Speed | Complexity |
|---|---|---|---|---|
| ToolHelp | low (commonly hooked) | basic | fast | low |
| PSAPI | low | basic | fast | low |
| NtQuerySystemInformation | medium-high | rich | fast | medium |
| WMI | medium | rich | slow | high |
| Driver (kernel) | high (only EDR drivers see it) | full | very fast | high |
| ETW | high (passive) | events only | continuous | high |

---

## Process Info Classes (`SYSTEM_PROCESS_INFORMATION`)

Beyond basic, you can get per-thread info, performance counters, working set sizes, IO counts, page fault counts, etc. Layout in phnt:

```c
typedef struct _SYSTEM_PROCESS_INFORMATION {
    ULONG NextEntryOffset;
    ULONG NumberOfThreads;
    LARGE_INTEGER WorkingSetPrivateSize;
    ULONG HardFaultCount;
    ULONG NumberOfThreadsHighWatermark;
    ULONGLONG CycleTime;
    LARGE_INTEGER CreateTime;
    LARGE_INTEGER UserTime;
    LARGE_INTEGER KernelTime;
    UNICODE_STRING ImageName;
    KPRIORITY BasePriority;
    HANDLE UniqueProcessId;
    HANDLE InheritedFromUniqueProcessId;
    ULONG HandleCount;
    ULONG SessionId;
    ULONG_PTR UniqueProcessKey;
    SIZE_T PeakVirtualSize;
    SIZE_T VirtualSize;
    ULONG PageFaultCount;
    SIZE_T PeakWorkingSetSize;
    SIZE_T WorkingSetSize;
    SIZE_T QuotaPeakPagedPoolUsage;
    SIZE_T QuotaPagedPoolUsage;
    SIZE_T QuotaPeakNonPagedPoolUsage;
    SIZE_T QuotaNonPagedPoolUsage;
    SIZE_T PagefileUsage;
    SIZE_T PeakPagefileUsage;
    SIZE_T PrivatePageCount;
    LARGE_INTEGER ReadOperationCount;
    LARGE_INTEGER WriteOperationCount;
    LARGE_INTEGER OtherOperationCount;
    LARGE_INTEGER ReadTransferCount;
    LARGE_INTEGER WriteTransferCount;
    LARGE_INTEGER OtherTransferCount;
    SYSTEM_THREAD_INFORMATION Threads[1];   // variable
} SYSTEM_PROCESS_INFORMATION, *PSYSTEM_PROCESS_INFORMATION;
```

---

## Code in Practice — enum_diff.cpp

The most instructive exercise is to enumerate the same machine three different ways and diff the lists — any process visible to one method but missing from another is either a transient race (the process exited mid-enumeration) or, more interestingly, an actively-hidden process. The snippet below queries Toolhelp, PSAPI, and NtQuerySystemInformation back-to-back and prints the symmetric difference.

```cpp
// cl /EHsc /std:c++17 enum_diff.cpp /link ntdll.lib psapi.lib
#include <windows.h>
#include <tlhelp32.h>
#include <psapi.h>
#include <winternl.h>
#include <stdio.h>
#include <set>
#include <vector>

#pragma comment(lib, "ntdll.lib")
#pragma comment(lib, "psapi.lib")

static std::set<DWORD> via_toolhelp() {
    std::set<DWORD> r;
    HANDLE s = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (s == INVALID_HANDLE_VALUE) return r;
    PROCESSENTRY32W pe = { sizeof(pe) };
    if (Process32FirstW(s, &pe)) do { r.insert(pe.th32ProcessID); }
        while (Process32NextW(s, &pe));
    CloseHandle(s);
    return r;
}

static std::set<DWORD> via_psapi() {
    std::set<DWORD> r;
    DWORD pids[4096], cb = 0;
    if (EnumProcesses(pids, sizeof(pids), &cb))
        for (DWORD i = 0; i < cb / sizeof(DWORD); ++i) r.insert(pids[i]);
    return r;
}

static std::set<DWORD> via_nt() {
    std::set<DWORD> r;
    ULONG sz = 0x10000;
    PVOID buf = NULL;
    NTSTATUS s;
    do {
        free(buf); buf = malloc(sz);
        s = NtQuerySystemInformation((SYSTEM_INFORMATION_CLASS)5, buf, sz, &sz);
    } while (s == (NTSTATUS)0xC0000004);
    if (s < 0) { free(buf); return r; }
    auto* spi = (PSYSTEM_PROCESS_INFORMATION)buf;
    for (;;) {
        r.insert((DWORD)(ULONG_PTR)spi->UniqueProcessId);
        if (!spi->NextEntryOffset) break;
        spi = (PSYSTEM_PROCESS_INFORMATION)((PUCHAR)spi + spi->NextEntryOffset);
    }
    free(buf);
    return r;
}

int wmain(void) {
    auto a = via_toolhelp(), b = via_psapi(), c = via_nt();
    wprintf(L"toolhelp=%zu  psapi=%zu  nt=%zu\n", a.size(), b.size(), c.size());

    auto diff = [](const wchar_t* tag, const std::set<DWORD>& x, const std::set<DWORD>& y) {
        for (DWORD p : x) if (!y.count(p)) wprintf(L"  in %s, not other: %lu\n", tag, p);
    };
    diff(L"toolhelp", a, c);
    diff(L"nt", c, a);
    diff(L"psapi", b, c);
    return 0;
}
```

**What to look for**: on a quiescent system the three sets should be identical or differ by 1-2 ephemeral PIDs (short-lived helpers like `conhost.exe` that exited between calls). If you ever see a process only in `nt` and not in `toolhelp`/`psapi`, it's a strong indicator that something hooked `kernel32!CreateToolhelp32Snapshot` to filter results — a classic rootkit behavior. The converse — a PID in toolhelp but not in nt — is essentially impossible without kernel-level tampering and warrants memory forensics.

---

## Kernel Call Graph — NtQuerySystemInformation(SystemProcessInformation)

![Enumeration Methods](assets/Lesson-09-enum-call-graph.svg)

```
NtQuerySystemInformation(SystemProcessInformation, buf, len, &ret)
 │  ProbeForWrite(buf, len)
 │
 └─ ExpQuerySystemInformation(class=5)
     │ class dispatch → ExpGetProcessInformation
     │
     └─ ExpGetProcessInformation
         │ ExAcquirePushLockShared(&PspActiveProcessMutex)
         │ for each EPROCESS in PsActiveProcessHead:
         │     │ ExAcquireRundownProtection(&EPROCESS->RundownProtect) — skip on fail
         │     │ accumulate SYSTEM_PROCESS_INFORMATION + per-thread blocks
         │     │ copy ImageName.Buffer (truncated 15-char from EPROCESS.ImageFileName)
         │     │ for each thread in EPROCESS.ThreadListHead:
         │     │     copy SYSTEM_THREAD_INFORMATION (StartAddress, State, WaitReason, …)
         │     │ ExReleaseRundownProtection
         │ ExReleasePushLockShared
         │ MmProbeAndLockPages on user buffer
         │ copy assembled records into user buffer
         └─ return STATUS_INFO_LENGTH_MISMATCH if buffer too small (with required size)
```

### Locks Involved

| Lock | Type | Held |
|---|---|---|
| `PspActiveProcessMutex` | `EX_PUSH_LOCK` | Shared, for the entire walk |
| `Process->RundownProtect` | `EX_RUNDOWN_REF` | Per process during snapshot |
| `Process->Pcb.ProcessLock` | `KSPIN_LOCK` | When reading scheduling stats |
| `MmAddressSpaceMutex` | `KGUARDED_MUTEX` | If touching VAD-derived data |

Because `PspActiveProcessMutex` is held shared, multiple enumerations don't block each other, but process create/exit (exclusive) does serialize against in-progress enumerators. On busy systems with very fast process churn (build servers, CI agents) this can cause stuttering.

---

## SystemProcessInformation vs Alternatives

| Class | Value | Adds vs base |
|---|---|---|
| `SystemProcessInformation` | 5 | Base set |
| `SystemExtendedProcessInformation` | 57 | Extended thread fields (Win10 RS1+) |
| `SystemFullProcessInformation` | 148 | + ContextSwitches/ProcessFlags (Win10 RS3+) |
| `SystemProcessInformationWithSecondaryThreadInfo` | 161 | + WoW64 thread info (Win10 19H1+) |
| `SystemProcessInformationWithIoCounters` | (varies) | + IO_COUNTERS per process |

For most red-team / EDR-evasion goals, class 5 and 57 are interchangeable. The newer classes carry extra fields used by Task Manager and Resource Monitor.

---

## Per-Thread `SYSTEM_THREAD_INFORMATION`

```c
typedef struct _SYSTEM_THREAD_INFORMATION {
    LARGE_INTEGER KernelTime;
    LARGE_INTEGER UserTime;
    LARGE_INTEGER CreateTime;
    ULONG         WaitTime;
    PVOID         StartAddress;   // KTHREAD.StartAddress — caller-supplied
    CLIENT_ID     ClientId;
    KPRIORITY     Priority;
    LONG          BasePriority;
    ULONG         ContextSwitches;
    KTHREAD_STATE State;          // Running, Ready, Standby, Terminated, Waiting, Transition, DeferredReady
    KWAIT_REASON  WaitReason;     // Executive, FreePage, PageIn, PoolAllocation, …
} SYSTEM_THREAD_INFORMATION;
```

`StartAddress` is gold for injection detection — for a normal thread, it points inside a loaded DLL (e.g. `kernel32!BaseThreadInitThunk`). For an injected thread, it often points to a `VirtualAllocEx`'d page (no associated module). Scanning for `StartAddress` not within any loaded module's range is a fast first-pass.

---

## `KTHREAD_STATE` and `KWAIT_REASON` Values

```c
typedef enum _KTHREAD_STATE {
    Initialized = 0, Ready, Running, Standby, Terminated, Waiting,
    Transition, DeferredReady, GateWaitObsolete, WaitingForProcessInSwap
} KTHREAD_STATE;

typedef enum _KWAIT_REASON {
    Executive = 0, FreePage, PageIn, PoolAllocation, DelayExecution,
    Suspended, UserRequest, WrExecutive, WrFreePage, WrPageIn,
    WrPoolAllocation, WrDelayExecution, WrSuspended, WrUserRequest,
    WrEventPair, WrQueue, WrLpcReceive, WrLpcReply, WrVirtualMemory,
    WrPageOut, WrRendezvous, WrKeyedEvent, WrTerminated, WrProcessInSwap,
    WrCpuRateControl, WrCalloutStack, WrKernel, WrResource, WrPushLock,
    WrMutex, WrQuantumEnd, WrDispatchInt, WrPreempted, WrYieldExecution,
    WrFastMutex, WrGuardedMutex, WrRundown, WrAlertByThreadId, WrDeferredPreempt,
    WrPhysicalFault, MaximumWaitReason
} KWAIT_REASON;
```

A thread stuck in `Waiting`/`WrPushLock` for seconds is a classic lock-contention bug. `Waiting`/`UserRequest` is normal (waiting on an event from user-mode). `Waiting`/`WrLpcReceive` indicates the thread is an LPC server waiting on its port — typical for csrss, lsass, ALPC services.

---

## Variant B — Thread Audit (thread_audit.cpp)

This builds on the toolhelp/PSAPI/NT comparison and adds module-validation of each thread's start address: any `StartAddress` not falling inside a known image module range is flagged as potentially-injected.

```cpp
// cl /EHsc /std:c++17 thread_audit.cpp /link ntdll.lib psapi.lib
#include <windows.h>
#include <winternl.h>
#include <psapi.h>
#include <stdio.h>
#include <vector>
#include <string>

#pragma comment(lib, "ntdll.lib")
#pragma comment(lib, "psapi.lib")

typedef LONG NTSTATUS;
#define STATUS_INFO_LENGTH_MISMATCH ((NTSTATUS)0xC0000004L)

struct ModRange { ULONG_PTR base, end; std::wstring name; };

static std::vector<ModRange> modules_of(DWORD pid) {
    std::vector<ModRange> r;
    HANDLE h = OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ,
        FALSE, pid);
    if (!h) return r;
    HMODULE mods[1024]; DWORD cbN = 0;
    if (EnumProcessModulesEx(h, mods, sizeof(mods), &cbN, LIST_MODULES_ALL)) {
        DWORD n = cbN / sizeof(HMODULE);
        for (DWORD i = 0; i < n; ++i) {
            MODULEINFO mi = {};
            GetModuleInformation(h, mods[i], &mi, sizeof(mi));
            WCHAR name[MAX_PATH] = L"?";
            GetModuleBaseNameW(h, mods[i], name, MAX_PATH);
            r.push_back({ (ULONG_PTR)mi.lpBaseOfDll,
                          (ULONG_PTR)mi.lpBaseOfDll + mi.SizeOfImage, name });
        }
    }
    CloseHandle(h);
    return r;
}

int wmain(void) {
    ULONG sz = 0x10000;
    PVOID buf = NULL;
    NTSTATUS s;
    do {
        free(buf); buf = malloc(sz);
        s = NtQuerySystemInformation((SYSTEM_INFORMATION_CLASS)5, buf, sz, &sz);
    } while (s == STATUS_INFO_LENGTH_MISMATCH);
    if (s < 0) { free(buf); return 1; }

    auto* spi = (PSYSTEM_PROCESS_INFORMATION)buf;
    while (true) {
        DWORD pid = (DWORD)(ULONG_PTR)spi->UniqueProcessId;
        if (pid && spi->NumberOfThreads > 0) {
            auto mods = modules_of(pid);
            for (ULONG i = 0; i < spi->NumberOfThreads; ++i) {
                auto* ti = (PSYSTEM_THREAD_INFORMATION)
                    ((PUCHAR)spi + sizeof(SYSTEM_PROCESS_INFORMATION) +
                     i * sizeof(SYSTEM_THREAD_INFORMATION));
                ULONG_PTR addr = (ULONG_PTR)ti->StartAddress;
                if (!addr) continue;

                bool inMod = false;
                for (auto& m : mods) {
                    if (addr >= m.base && addr < m.end) { inMod = true; break; }
                }
                if (!inMod) {
                    wprintf(L"[!] PID %5lu  TID %5lu  Start=0x%016llX  "
                            L"(NOT in any module)\n",
                        pid,
                        (DWORD)(ULONG_PTR)ti->ClientId.UniqueThread,
                        (ULONGLONG)addr);
                }
            }
        }
        if (!spi->NextEntryOffset) break;
        spi = (PSYSTEM_PROCESS_INFORMATION)((PUCHAR)spi + spi->NextEntryOffset);
    }
    free(buf);
    return 0;
}
```

**What to look for**: on a clean system you'll see very few hits — mostly false positives from system threads in System (PID 4) whose `StartAddress` points into kernel space (we can't enumerate kernel modules from user-mode). Filter PID 4. If you see hits in `notepad.exe`, `cmd.exe`, or any user-mode process, that's a strong injection indicator. Try injecting a thread via `CreateRemoteThread(targetPid, NULL, 0, (LPTHREAD_START_ROUTINE)allocedBuffer, ...)` and re-run — the new TID lights up.

---

## ETW Process Enumeration — Passive Observation

`Microsoft-Windows-Kernel-Process` provider GUID `{22fb2cd6-0e7b-422b-a0c7-2fad1fd0e716}`. Event IDs:

| EID | Name | Fields |
|---|---|---|
| 1 | ProcessStart | PID, PPID, ImageName, CommandLine, IntegrityLevel, Token, SessionID |
| 2 | ProcessStop | PID, ExitCode, ImageName |
| 3 | ThreadStart | PID, TID, StartAddress, StackBase, StackLimit, UserStackBase, UserStackLimit |
| 4 | ThreadStop | PID, TID, ExitCode |
| 5 | ImageLoad | ProcessID, ImageBase, ImageSize, ImageName, ImageChecksum |
| 6 | ImageUnload | ProcessID, ImageBase, ImageName |
| 11 | ProcessFreezeStart | PID |
| 12 | ProcessFreezeStop | PID |
| 13 | ProcessThawStart | PID |
| 14 | ProcessThawStop | PID |
| 15 | JobStart | JobAddress |
| 16 | JobTerminate | JobAddress |

Capture with logman or xperf:

```cmd
logman start kernel_proc -p Microsoft-Windows-Kernel-Process -ets
logman stop kernel_proc -ets
```

The ETW path is passive — you don't get to deny anything, only observe. EDRs run a real-time consumer that correlates these events with their behavioral engine. The advantage over `NtQuerySystemInformation` polling: instant notification (microsecond latency) and no expensive per-poll snapshot.

---

## WMI Internals for Process Enum

`Win32_Process` is implemented in `CIMWin32.dll` (the CIM provider). Behind the scenes:

1. WMI client opens `\\.\ROOT\CIMV2` namespace.
2. Query parsed by `wmiprvse.exe` (WMI provider host).
3. Provider DLL `CIMWin32.dll` loaded into wmiprvse.
4. Provider calls `NtQuerySystemInformation(SystemProcessInformation)` internally.
5. Augments with `Win32_Process`-specific fields: command line (from PEB read via `NtQueryInformationProcess(ProcessBasicInformation)` + `ReadProcessMemory`), creation date, parent name (from PPID lookup).
6. Returns COM objects to client.

So WMI is fundamentally `NtQuerySystemInformation` + some PEB reads, wrapped in COM. The latency overhead is mostly the COM marshalling and wmiprvse round-trip. Polling cost is significant — WMI subscriptions are vastly preferred to polling.

---

## Worked Trace — Finding Hidden Process via Direct Kernel Walk

Scenario: you suspect a rootkit unlinked a process from `PsActiveProcessHead`. Standard enum methods miss it. What can a defender do?

1. **PspCidTable walk** — even unlinked processes typically have a PID, and the PID table is harder to corrupt because the kernel uses it for `OpenProcess` lookups. Walk PIDs 4..0xFFFFFFFF in increments of 4, try `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid)` — successful opens reveal "hidden" processes whose entries don't appear via `NtQuerySystemInformation`.
2. **Handle enumeration** — `NtQuerySystemInformation(SystemHandleInformation)` lists every handle system-wide. If a hidden process holds handles, the entries appear with `UniqueProcessId` matching the hidden PID.
3. **Object directory walk** — `\BaseNamedObjects\<random>` may contain named objects owned by the hidden process; resolving owners via `NtQueryObject(ObjectBasicInformation)` reveals the PID.
4. **PG/HVCI cross-check** — on Win10+ HVCI machines, PatchGuard periodically validates `PsActiveProcessHead` integrity. Direct unlink causes a bug check.
5. **Memory forensics** — Volatility's `psxview` plugin compares multiple enumeration vectors (`pslist`, `psscan` via pool tag scan for `Proc`, `thrdscan`, csrss handle table) and flags discrepancies.

---

## Version Differences

| Version | Enumeration feature |
|---|---|
| NT 4 | `NtQuerySystemInformation(5)` only; ToolHelp added later |
| Win2000 | `EnumProcesses` (PSAPI); ToolHelp32 ported |
| XP | WMI matures; `Win32_Process` reliable |
| Vista | ETW Kernel-Process provider; per-thread cycle counts |
| Win7 | Process Reflection; `NtQuerySystemInformation` extended classes |
| Win8 | `WTSEnumerateProcessesEx` adds per-session enumeration |
| Win10 1507 | `SystemExtendedProcessInformation` (class 57) |
| Win10 1607 | `SystemFullProcessInformation` (class 148) |
| Win10 1709 | Kernel-Process ETW adds ProcessFreeze events |
| Win10 19H1 | Secondary thread info class 161 |
| Win11 21H2 | EtwTi provider exposes ProcessCreate with creating-thread provenance |
| Win11 22H2 | Smart App Control logs every enumeration of a sensitive process |
| Win11 24H2 / Server 2025 | Pluton-attested process identity in EtwTi |

---

## Detection / Red-Team / Forensic Angles

1. **EDR direct-syscall detection** — modern EDRs hook `KiSystemCall64` via kernel callbacks (`KeRegisterAltSystemCallProvider` on Win10+) or compare user-mode return addresses against expected `ntdll.dll` ranges. Direct syscalls (Hell's Gate) bypass user-mode hooks but not kernel callbacks.
2. **Process-create vs enum mismatch** — if a process shows up in `NtQuerySystemInformation` but never fired a ProcessStart ETW event, that's tampering with ETW.
3. **Process hiding via SeFilterToken on the kernel walk callback** — some rootkits hook `nt!ExpGetProcessInformation` directly. PatchGuard catches modifications to that function.
4. **OpenProcess returning success for PIDs not in any enumeration** — strong rootkit signal.
5. **Sysmon EID 1 not matching NtQuerySystemInformation** — possible Sysmon driver tampering. Check SysmonDrv status.
6. **Tasklist /v for window titles** — uses CSRSS bookkeeping; processes spawned via `RtlCreateUserProcess` skip CSRSS notification and show no window title (a known evasion technique for older OS versions).

---

## Pitfalls

1. **Stale snapshot in ToolHelp** — the snapshot is taken at `CreateToolhelp32Snapshot`. Processes spawned afterward are missed even before you call `Process32FirstW`.
2. **EnumProcesses buffer too small** — the function silently truncates if the buffer fills. Always check `cb == sizeof(buffer)` and retry with a bigger allocation.
3. **OpenProcess failing silently** — some PIDs (idle process, secure system) cannot be opened. Skip those without logging spam.
4. **PID reuse race** — between enumeration and `OpenProcess`, a PID may have been reused. Always verify by reading start time or image name after open.
5. **ImageName.Buffer lifetime** — the string buffer is part of the `SYSTEM_PROCESS_INFORMATION` allocation. Don't keep a pointer past `free(buf)`.
6. **WTSEnumerateProcessesEx requires wtsapi32.dll** which isn't always present on Server Core. Check `LoadLibrary` returns.
7. **WMI subscriptions leak WmiPrvSE.exe** — kill those between runs or WmiPrvSE instances pile up.
8. **NtQuerySystemInformation class number drift** — Microsoft renumbers occasionally. Always validate via header file matching your target OS.

---

## WinDbg Commands

```
dt nt!_SYSTEM_PROCESS_INFORMATION              ; structure layout
dt nt!_SYSTEM_THREAD_INFORMATION               ; per-thread layout
bp nt!ExpGetProcessInformation                 ; catch enumeration kernel-side
bp nt!NtQuerySystemInformation                 ; catch any class query
!process 0 0                                   ; list all processes (kernel)
!process <addr> 7                              ; detailed: threads, stacks, tokens
!object \BaseNamedObjects                      ; walk object directory
!handle 0 0 0 <pid>                            ; all handles for a PID
dt nt!_EPROCESS <addr> ActiveProcessLinks      ; walk the linked list manually
bp nt!PspInsertProcess                         ; catch new process creation
bp nt!PspExitProcess                           ; catch process exit
```

---

## Quick Revision Summary

| Concept | Key Point |
|---|---|
| ToolHelp32 | `CreateToolhelp32Snapshot` — snapshot, commonly hooked |
| PSAPI | `EnumProcesses` — PIDs only, need `OpenProcess` for names |
| NtQuerySystemInformation(5) | Rich info, ntdll-only, medium-high stealth |
| WMI | `Win32_Process` — high-level, slow, COM overhead |
| WTSAPI | Session-aware enumeration |
| Kernel driver | Walk `PsActiveProcessHead` directly — highest stealth |
| ETW | Passive events, microsecond latency, no snapshot cost |
| `PspActiveProcessMutex` | Shared lock held during entire process walk |
| `SYSTEM_THREAD_INFORMATION.StartAddress` | Gold for injection detection — check if inside a module |
| Class 5 vs 57 vs 148 vs 161 | Progressively more thread/process detail |
| `KTHREAD_STATE` / `KWAIT_REASON` | Thread scheduling state + wait classification |
| `PspCidTable` walk | Hidden-process detection — PID table survives unlink |
| Volatility `psxview` | Multi-vector comparison for rootkit detection |
| Hell's Gate / Halo's Gate | Direct syscall to bypass user-mode hooks |
| `WrLpcReceive` | Thread waiting on ALPC port — normal for csrss/lsass |

![Thread Injection Detection](assets/Lesson-09-thread-injection-detect.svg)
