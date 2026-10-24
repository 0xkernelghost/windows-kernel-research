# Lesson 09 — WoW64 & ARM64EC: Cross-Architecture Execution

## Overview

Windows maintains backwards compatibility across decades by running old binaries unchanged on new architectures. WoW64 (Windows on Windows 64) runs 32-bit x86 binaries on 64-bit Windows. ARM64EC and the xtajit translators run x86/x64 binaries on ARM64 Windows. This lesson covers the architecture, the mode-switching mechanics, the redirections, and the security implications.

---

## The Compatibility Problem

| Era | Mechanism | Purpose |
|---|---|---|
| NT 3.1 (1993) | WoW16 (ntvdm.exe) | Win 3.1 16-bit binaries on 32-bit NT |
| NT 5.2 / Server 2003 | WoW64 | 32-bit x86 on 64-bit x64 |
| Win 10 1709 ARM64 | xtajit.dll | 32-bit x86 on ARM64 |
| Win 11 21H2 ARM64 | xtajit64.dll | 64-bit x64 on ARM64 |
| Win 11 21H2 ARM64 | ARM64EC | Hybrid ARM64 + x64 ABI interop |

The constant theme: let old binaries run unchanged on new architectures, without recompilation.

---

## WoW64 — x86 on x64

![WoW64 Architecture](assets/Lesson-09-wow64-architecture.svg)

### How It Works

When a 32-bit EXE launches on 64-bit Windows:

1. Loader detects `IMAGE_FILE_MACHINE_I386` in PE header
2. Process spawns with WoW64 attribute
3. Three bridge DLLs mapped: `wow64.dll`, `wow64cpu.dll`, `wow64win.dll`
4. **Two ntdlls** mapped: 64-bit (`System32\ntdll.dll`) AND 32-bit (`SysWOW64\ntdll.dll`)
5. Initial thread starts in 32-bit mode (CS = 0x23)

### The Thunk Dispatcher

Inside `wow64.dll`, the function `Wow64SystemServiceEx` maintains a per-syscall thunk table compiled from a definition file at Windows build time. Each thunk entry:

- **Widens** the 32-bit argument frame into 64-bit ABI
- **Zero-extends** pointer fields to 64 bits
- **Mirrors** HANDLE values against a per-process WoW64 handle table
- **Recursively translates** any embedded structures
- Hands the widened frame to the 64-bit `ntdll!Nt*` stub for a real syscall

On return, a symmetric reverse-thunk narrows the output back to 32 bits.

### Dual PEB / Dual TEB

Every WoW64 process has **two PEBs** and **two TEBs** per thread:

| Structure | Access | Source |
|---|---|---|
| PEB64 | `gs:[0x60]` (64-bit side) | The "real" PEB the kernel uses (`EPROCESS->Peb`) |
| PEB32 | `fs:[0x30]` (32-bit side) | Mirror maintained by wow64.dll (`EPROCESS->Wow64Process->Peb`) |
| TEB64 | `gs:[0x30]` (64-bit side) | Holds `WowTebOffset` pointing at TEB32 |
| TEB32 | `fs:[0x18]` (32-bit side) | First 4 KiB carved out of TEB64 |

The `gs:` vs `fs:` distinction is concrete:
- Native x64: `gs:[0x60]` → 64-bit PEB
- WoW64 32-bit side: `fs:[0x30]` → 32-bit PEB (different address from the 64-bit PEB)

This duality is the reason Heaven's Gate exists — once you switch to CS=0x33, you can immediately read `gs:[0x60]` and obtain the kernel's true view of your process.

---

## WoW64 Syscall Flow

![WoW64 Syscall Flow](assets/Lesson-09-wow64-syscall-flow.svg)

### Step-by-Step: 32-bit NtClose

```
[32-bit code, CS=0x23]
  app.exe!main
    → kernel32!CloseHandle                 ; 32-bit kernel32 in SysWOW64
      → kernelbase!CloseHandle              ; 32-bit kernelbase
        → ntdll32!NtClose                   ; 32-bit syscall stub
          ; mov eax, SSN
          ; call dword ptr fs:[0xC0]         ← TEB32->WOW32Reserved
          → wow64cpu!KiFastSystemCall        ; far jmp 0x33:Wow64SystemServiceEx

[64-bit code, CS=0x33]                      ; *** CS TRANSITION 32→64 ***
            → wow64!Wow64SystemServiceEx     ; reads thunk table by SSN
              → Wow64SystemServiceThunk_NtClose
                ; widen HANDLE (zero-extend 32→64)
              → ntdll64!NtClose              ; real 64-bit syscall stub
                ; mov r10,rcx ; mov eax,0xF ; syscall

[Ring 0]
                → nt!KiSystemCall64
                  → nt!NtClose               ; ObpCloseHandle → ExDestroyHandle
                ; sysret

[Back to 64-bit user mode]
              ← reverse-thunk narrows return
            ← jmp far 0x23:KiFastSystemCallRet

[Back to 32-bit code, CS=0x23]              ; *** CS TRANSITION 64→32 ***
          ← retn
```

### Key Observations

1. **Two CS transitions per syscall** — 0x23→0x33 (32→64) and 0x33→0x23 (64→32). Both purge the speculative prefetch buffer.
2. **Kernel sees identical call to native x64** — by the time `KiSystemCall64` runs, the call is indistinguishable. The kernel only knows `EPROCESS->WoW64Process` is non-NULL.
3. **Handle space unified** — wow64 just zero-extends 32-bit handle values. The kernel handle table is always 64-bit.
4. **Cost: ~2-5x overhead** per syscall compared to native.

---

## WoW64 Memory Layout

![WoW64 Memory Layout](assets/Lesson-09-wow64-memory-layout.svg)

| Region | Build Target | Address Mechanism | Notes |
|---|---|---|---|
| PEB64 | both | `gs:[0x60]`, `EPROCESS->Peb` | Real PEB, kernel updates this |
| PEB32 | WoW64 only | `fs:[0x30]`, `EPROCESS->Wow64Process->Peb` | Mirror maintained by wow64.dll |
| TEB64 | both | `gs:[0x30]` | Holds WowTebOffset → TEB32 |
| TEB32 | WoW64 only | `fs:[0x18]` | First 4 KiB of TEB64 |
| 64-bit ntdll | both | `\KnownDlls\ntdll.dll` | Same base for every process |
| 32-bit ntdll | WoW64 only | `\KnownDlls32\ntdll.dll` | Different file; SSNs may differ |
| wow64.dll | WoW64 only | `System32\wow64.dll` | Thunk manager |
| wow64cpu.dll | WoW64 only | `System32\wow64cpu.dll` | CS transitions |
| wow64win.dll | WoW64 only | `System32\wow64win.dll` | win32k thunks |
| SysWOW64 | WoW64 only | `%SystemRoot%\SysWOW64` | 32-bit DLLs; presented as System32 |
| Sysnative | WoW64 only | `%SystemRoot%\Sysnative` | Virtual bypass to real System32 |

### Naming Confusion

**SysWOW64** holds **32-bit** binaries. **System32** holds **64-bit** binaries. The naming is historical — architecture is determined by `IMAGE_FILE_HEADER.Machine`, not the folder name.

---

## Heaven's Gate

The "Heaven's Gate" technique lets 32-bit code directly switch to 64-bit mode without going through wow64.dll:

```asm
; Switch from 32-bit (CS=0x23) to 64-bit (CS=0x33)
push  0x33                 ; CS selector for 64-bit code segment
push  64bit_target_addr    ; address of 64-bit code
retf                       ; far return executes the mode switch

; Now in 64-bit mode — can use syscall directly
; gs:[0x60] gives the real PEB64

; Return to 32-bit:
; retf to selector 0x23
```

### Malware Uses

- Call 64-bit-only APIs not exposed via wow64
- **Bypass user-mode hooks** installed only in 32-bit ntdll
- Directly execute `syscall` instruction, avoiding all WoW64 layer hooks
- Read `gs:[0x60]` to get the kernel's PEB, bypassing PEB32 spoofing

### Detection

Monitor far-call/far-return to selector 0x33 from 32-bit processes. EDRs must hook **both** ntdlls to prevent Heaven's Gate bypass.

---

## Filesystem Redirection

| What 32-bit App Requests | What It Actually Gets |
|---|---|
| `C:\Windows\System32\` | `C:\Windows\SysWOW64\` (32-bit DLLs) |
| `C:\Windows\SysWOW64\` | Unchanged |

### Bypassing Redirection

```cpp
// Method 1: Use the virtual Sysnative path
CreateFileW(L"C:\\Windows\\Sysnative\\cmd.exe", ...);

// Method 2: Temporarily disable redirection (per-thread!)
PVOID oldValue;
Wow64DisableWow64FsRedirection(&oldValue);
// ... access real System32 ...
Wow64RevertWow64FsRedirection(oldValue);
// WARNING: per-thread only! Thread pool workers don't inherit this state
```

---

## Registry Redirection

| 32-bit App Accesses | Redirected To |
|---|---|
| `HKLM\Software\...` | `HKLM\Software\Wow6432Node\...` |
| `HKCR\...` | `HKCR\Wow6432Node\...` |
| `HKCU\Software\Classes\...` | `HKCU\Software\Classes\Wow6432Node\...` |
| `HKCU\Software\...` | **NOT redirected** (common gotcha) |

### Explicit Access

```cpp
// Access 64-bit registry from 32-bit process:
RegOpenKeyExW(HKEY_LOCAL_MACHINE, L"Software\\MyApp",
              0, KEY_READ | KEY_WOW64_64KEY, &hKey);

// Access 32-bit registry from 64-bit process:
RegOpenKeyExW(HKEY_LOCAL_MACHINE, L"Software\\MyApp",
              0, KEY_READ | KEY_WOW64_32KEY, &hKey);
```

---

## Detecting WoW64

### From User Mode

```cpp
// Simple check:
BOOL isWow;
IsWow64Process(GetCurrentProcess(), &isWow);

// Detailed check (Win 10 1709+):
USHORT processMachine, nativeMachine;
IsWow64Process2(GetCurrentProcess(), &processMachine, &nativeMachine);
// processMachine: IMAGE_FILE_MACHINE_I386 if 32-bit, 0 if native
// nativeMachine:  IMAGE_FILE_MACHINE_AMD64 or _ARM64
```

### Architecture Detection Program

```cpp
// cl /EHsc /W4 09_wow64_peb.cpp
#include <windows.h>
#include <cstdio>
#include <intrin.h>

static const wchar_t* MachineName(USHORT m) {
    switch (m) {
        case 0:                          return L"UNKNOWN";
        case IMAGE_FILE_MACHINE_I386:    return L"x86";
        case IMAGE_FILE_MACHINE_AMD64:   return L"x64";
        case IMAGE_FILE_MACHINE_ARM64:   return L"ARM64";
        case IMAGE_FILE_MACHINE_ARMNT:   return L"ARM32";
        default:                         return L"other";
    }
}

int wmain(void) {
    USHORT proc = 0, nat = 0;
    typedef BOOL (WINAPI *IsWow64Process2_t)(HANDLE, USHORT*, USHORT*);
    auto pIsWow64Process2 = reinterpret_cast<IsWow64Process2_t>(
        GetProcAddress(GetModuleHandleW(L"kernel32.dll"), "IsWow64Process2"));

    if (pIsWow64Process2 &&
        pIsWow64Process2(GetCurrentProcess(), &proc, &nat)) {
        wprintf(L"IsWow64Process2:\n");
        wprintf(L"  process machine = 0x%04X (%ls)\n", proc, MachineName(proc));
        wprintf(L"  native  machine = 0x%04X (%ls)\n", nat,  MachineName(nat));
        wprintf(L"  running under WoW64: %s\n", (proc != 0) ? L"YES" : L"no");
    }

    ULONG_PTR peb_raw = 0;
#if defined(_M_X64) || defined(_M_ARM64)
    peb_raw = __readgsqword(0x60);
    wprintf(L"\n[x64 build] gs:[0x60] (PEB) = 0x%llX\n",
            (unsigned long long)peb_raw);
#elif defined(_M_IX86)
    peb_raw = __readfsdword(0x30);
    wprintf(L"\n[x86 build] fs:[0x30] (PEB32) = 0x%lX\n",
            (unsigned long)peb_raw);
#endif

    PVOID peb_api = NtCurrentTeb()->ProcessEnvironmentBlock;
    wprintf(L"NtCurrentTeb()->Peb = %p\n", peb_api);
    return 0;
}
```

Compile as x86 on x64 Windows → WoW64=YES, shows PEB32 at `fs:[0x30]`. Compile as native x64 → WoW64=no, shows PEB64 at `gs:[0x60]`. The two addresses differ — proving the "two PEBs" claim.

### Classifying All Processes via NtQueryInformationProcess

```cpp
// cl /EHsc /W4 09b_wow64_via_ntquery.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <tlhelp32.h>
#include <cstdio>

#ifndef ProcessWow64Information
#define ProcessWow64Information ((PROCESSINFOCLASS)26)
#endif

extern "C" NTSTATUS NTAPI NtQueryInformationProcess(
    HANDLE, PROCESSINFOCLASS, PVOID, ULONG, PULONG);

static void Classify(DWORD pid, const wchar_t* name) {
    HANDLE p = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
    if (!p) return;

    PVOID peb32 = NULL;
    ULONG ret = 0;
    NTSTATUS s = NtQueryInformationProcess(
        p, ProcessWow64Information, &peb32, sizeof(peb32), &ret);

    if (NT_SUCCESS(s)) {
        wprintf(L"  PID %-6lu  %-30ls  PEB32 = %p  %ls\n",
                pid, name, peb32,
                peb32 ? L"WoW64" : L"native");
    }
    CloseHandle(p);
}

int wmain(void) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 1;

    PROCESSENTRY32W pe = { sizeof(pe) };
    wprintf(L"Process classification:\n");
    if (Process32FirstW(snap, &pe)) {
        do { Classify(pe.th32ProcessID, pe.szExeFile); }
        while (Process32NextW(snap, &pe));
    }
    CloseHandle(snap);
    return 0;
}
```

`ProcessWow64Information` (info class 26) returns a pointer to PEB32 inside the target process. Non-zero = WoW64 process. This is how Process Explorer implements the "*32" suffix.

---

## ARM64EC — The New "WoW"

![ARM64EC Interop](assets/Lesson-09-arm64ec-interop.svg)

### Windows 11 on ARM64 — Multiple Modes

| Mode | Mechanism | Performance |
|---|---|---|
| Native ARM64 | Pure ARM64 binary | 100% native |
| x86 emulation | `xtajit.dll` (binary translation) | Variable |
| x64 emulation | `xtajit64.dll` (Win 11 21H2+) | ~70-90% native |
| ARM64EC | Hybrid ARM64 + x64 ABI | ~100% native (own code) |

### Why ARM64EC Exists

A pure ARM64 binary cannot call emulated x64 DLLs efficiently — calling conventions differ. ARM64EC solves this:

- Compiled to **native ARM64 instructions** (fast)
- Uses **x64 calling convention** (RCX/RDX/R8/R9)
- Can call x64 DLLs **directly** without ABI marshaling
- Only the called x64 code is emulated — your code runs natively

### ARM64EC Call Matrix

| Caller → Callee | ARM64EC | x64 (emulated) | Native ARM64 |
|---|---|---|---|
| **ARM64EC** | Native call, x64 args | #EC entry thunk → xtajit64 | #EC exit thunk (repack) |
| **x64 (emulated)** | Detect EC, call native | xtajit64 direct | ABI repack stub |
| **Native ARM64** | Adjustor thunk | **FORBIDDEN** (STATUS_NOT_FOUND) | Native direct |

### PE Header Machine Constants

| Machine | Value | Description |
|---|---|---|
| `IMAGE_FILE_MACHINE_I386` | 0x014C | 32-bit x86 |
| `IMAGE_FILE_MACHINE_AMD64` | 0x8664 | 64-bit x64 |
| `IMAGE_FILE_MACHINE_ARM64` | 0xAA64 | Native ARM64 |
| `IMAGE_FILE_MACHINE_ARM64EC` | 0xA641 | ARM64EC (x64-ABI compatible) |
| `IMAGE_FILE_MACHINE_ARM64X` | 0xA64E | Mixed-mode ARM64X binary |

### Implementation

`xtajit64.dll` caches translated blocks:
- First call to an x64 function: translate to ARM64 instructions, store in cache
- Subsequent calls: jump to cached translation
- Some instructions (AVX-512) lack ARM64 equivalents → NEON or scalar fallback
- Win 11 24H2: `xtarc64.dll` adds AVX/AVX2 support and faster dispatch

### CHPE — The Predecessor

Win 10 ARM had CHPE (Compiled Hybrid PE) — DLLs containing both ARM64 and x86 code. ARM64EC superseded it for the x64 case.

---

## WinDbg Commands

```
0: kd> !peb                                ; shows both PEB32 and PEB64
0: kd> dt nt!_EPROCESS Wow64Process @$proc  ; non-NULL = WoW64 process
0: kd> lm m ntdll*                          ; lists both ntdlls in WoW64 process
0: kd> !teb                                 ; shows both TEBs
0: kd> bp wow64!Wow64SystemServiceEx        ; break on WoW64 thunk dispatch
0: kd> bp ntdll!NtClose                     ; 64-bit ntdll breakpoint
0: kd> .effmach x86                         ; switch disassembly to 32-bit mode
0: kd> .effmach amd64                       ; switch back to 64-bit mode
```

### PowerShell Inspection

```powershell
# Check process architecture
[System.Reflection.AssemblyName]::GetAssemblyName("C:\path\app.exe").ProcessorArchitecture

# Check running process
Get-Process notepad | Format-List Name, Path

# PE header check
dumpbin /headers myapp.exe | findstr machine
```

---

## Security Implications

### WoW64 Attack Surface

- **32-bit ntdll may have different SSNs** than 64-bit ntdll on the same build — hooks on one miss calls from the other
- **EDRs must hook both ntdlls** — hooking only 64-bit ntdll leaves Heaven's Gate wide open
- **Heaven's Gate** — 32-bit shellcode switching to 64-bit bypasses all 32-bit hooks
- **Detection**: monitor far-call/far-return to CS selector 0x33

### Heaven's Gate — Offensive Detail

```asm
; From 32-bit shellcode:
push  0x33                    ; 64-bit code segment selector
push  offset target_64        ; address of 64-bit code
retf                          ; CS transition: 0x23 → 0x33

target_64:
; Now in 64-bit mode
; Can read gs:[0x60] for real PEB
; Can execute syscall directly
; All 32-bit ntdll hooks are bypassed
mov r10, rcx
mov eax, <SSN>                ; system service number
syscall                       ; direct kernel call

; Return to 32-bit:
push  0x23
push  offset target_32
retf
```

### Registry Persistence Blind Spot

Persistence in `HKLM\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Run` is sometimes overlooked by analysis tools that only enumerate the non-Wow node. Always check both.

### ARM64EC Attack Surface

- Cross-arch attacks may exploit translator bugs (differential behavior between native and emulated for FPU edge cases)
- Hooks must be in the right "view" (translated cache vs original code)
- ARM64EC binaries look like ARM64 PE on disk but call x64 DLLs at runtime — static analysis may miss the interop
- x64 emulation is **user-mode only** — cannot load x86/x64 kernel drivers on ARM64

### IsWow64Process API Landmine

`IsWow64Process` (singular, Win 7) returns TRUE for x86-on-x64 AND x86-on-ARM64 but does not distinguish them. Code that assumes "WoW64 = native is x64" breaks on ARM64. Always use `IsWow64Process2` (Win 10 1709+) and fall back gracefully.

---

## Version History

| Release | Change |
|---|---|
| NT 3.1 (x86 only) | WoW16 via ntvdm.exe for 16-bit Win 3.x |
| NT 5.2 / Server 2003 x64 | First WoW64; wow64.dll, wow64cpu.dll, SysWOW64 |
| Vista x64 | Per-process WoW64 PEB, KEY_WOW64_64KEY, IsWow64Process |
| Win 7 x64 | Wow64DisableWow64FsRedirection; per-thread toggle |
| Win 8 ARM (RT) | WoW for ARM32 (wow64arm.dll) — dropped later |
| Win 10 1709 ARM64 | xtajit.dll x86 emulation; CHPE DLLs |
| Win 10 1909 ARM64 | CHPE matured; IsWow64Process2 added |
| Win 11 21H2 ARM64 | xtajit64.dll x64 emulation; ARM64EC model |
| Win 11 22H2 ARM64 | ARM64X PE format generalized; mixed-mode DLLs |
| Win 11 24H2 ARM64 | xtarc64.dll: AVX/AVX2 support, faster x64 dispatch |

---

## Common Pitfalls

1. **SysWOW64 is 32-bit, System32 is 64-bit** — naming is the opposite of intuition.

2. **`Wow64DisableWow64FsRedirection` is per-thread** — thread pool workers don't inherit the state. Always pair Disable/Revert within a single function.

3. **`%ProgramFiles%` resolves differently** — 32-bit process gets `C:\Program Files (x86)`. Use `%ProgramW6432%` for the 64-bit path.

4. **Wow6432Node redirection is selective** — `HKLM\Software` and `HKCR` are redirected; `HKCU\Software` itself is **not**.

5. **Heaven's Gate portability** — CS selectors 0x23/0x33 are stable since NT 5.2, but the `WOW32Reserved` field offset in TEB32 has shifted between Win 7 and Win 10.

6. **ARM64EC is not `IMAGE_FILE_MACHINE_ARM64`** — it's 0xA641 (ARM64EC) or 0xA64E (ARM64X). Tools filtering by exact Machine constant will miss these.

7. **x64 emulation on ARM64 is user-mode only** — kernel drivers cannot be translated. `IoLoadDriver` returns `STATUS_INVALID_IMAGE_FORMAT`.

8. **`IsWow64Process` (singular) doesn't distinguish architectures** — on ARM64, x86-on-ARM64 returns TRUE same as x86-on-x64. Always prefer `IsWow64Process2`.

---

## Quick Revision Summary

- **WoW64** = wow64.dll + wow64cpu.dll + wow64win.dll bridge 32-bit code to 64-bit kernel
- **Dual PEB/TEB** = every WoW64 process has PEB32 (`fs:[0x30]`) and PEB64 (`gs:[0x60]`)
- **CS transitions** = 0x23 (32-bit) ↔ 0x33 (64-bit) via far jump/retf
- **Heaven's Gate** = 32-bit code jumping directly to CS=0x33, bypassing WoW64 hooks
- **SysWOW64 = 32-bit**, System32 = 64-bit (burn this in)
- **Wow6432Node** = 32-bit registry shadow under HKLM\Software
- **ARM64EC** = native ARM64 code with x64 calling convention for seamless interop
- **xtajit64.dll** = x64 → ARM64 binary translator (~70-90% native speed)
- **Security**: EDRs must hook BOTH ntdlls; Heaven's Gate bypasses 32-bit hooks; Wow6432Node persistence often overlooked
