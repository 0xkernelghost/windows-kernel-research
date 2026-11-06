# Lesson 07 — Protected Processes (PP / PPL)

> **Goal**: understand `_PS_PROTECTION` — the byte that decides who can poke at LSASS, csrss, audiodg, and antivirus engines.

---

## The Structure

![PP / PPL Overview](assets/Lesson-07-protected-process-light.svg)

`EPROCESS.Protection` is 1 byte (`_PS_PROTECTION`):

```c
typedef union {
    UCHAR Level;
    struct {
        UCHAR Type   : 3;     // PsProtectedTypeNone=0, Light=1, Protected=2
        UCHAR Audit  : 1;     // extra audit
        UCHAR Signer : 4;     // signer hierarchy
    };
} PS_PROTECTION;
```

---

## Signer Hierarchy (4 bits, 0..15)

| Value | Name | Description |
|---|---|---|
| 0 | None | not protected |
| 1 | Authenticode | regular signed code |
| 2 | CodeGen | runtime code (PowerShell?) |
| 3 | Antimalware | AV/EDR with ELAM |
| 4 | Lsa | LSASS RunAsPPL |
| 5 | Windows | Windows binary |
| 6 | WinTcb | Trusted Computing Base (csrss, smss) |
| 7 | WinSystem | the System process (PID 4) |
| 8 | App | UWP app |

---

## Hierarchy Rule

A process can open a handle to another protected process only if its signer level is >= the target's. So:

- **WinSystem** can do anything (System process).
- **WinTcb** can open Lsa, Antimalware, Authenticode.
- **Antimalware** can open Authenticode but **not** Lsa (would let AV see LSASS secrets).

The actual access-check happens in `PspCheckForInvalidAccessByProtection` inside `PsOpenProcess` / `NtOpenProcess`. The kernel computes a target-allowed access mask based on the target's `_PS_PROTECTION.Signer` and the caller's signer; access bits not in that mask are silently stripped. That's why `OpenProcess(MAXIMUM_ALLOWED, ...)` against `lsass.exe` under RunAsPPL returns a handle but with only `PROCESS_QUERY_LIMITED_INFORMATION | SYNCHRONIZE` — the call doesn't fail outright, it just hands back a useless handle. Many older offensive tools assume `OpenProcess` success implies full access and blow up later on `ReadProcessMemory`. New tooling checks `NtQueryInformationProcess(ProcessProtectionInformation)` first, then either uses a vulnerable signed driver or pivots to credential-theft alternatives like `MiniDumpWriteDump` via the `SeDebugPrivilege`+Wer path (mostly closed).

Cross-protection comparisons between PP and PPL are also asymmetric: a PP-signed process is always strictly stronger than a PPL-signed process at the same signer level. The dominance lattice the kernel uses is roughly `Type * 16 + Signer`, so a PPL-WinTcb (1*16+6=22) is dominated by a PP-Authenticode (2*16+1=33) even though by signer-name alone WinTcb sounds stronger. This is occasionally exploited by EDR vendors who run their service as PP-Authenticode rather than the obvious PPL-Antimalware to extend their reach.

---

## Why PPL?

Originally introduced in Vista (PP) for DRM (Protected Media Path). `audiodg.exe` was Protected so DRM keys couldn't be dumped from another process.

Win 8.1+ introduced PPL ("Light") for security:

- **LSASS RunAsPPL** (`HKLM\SYSTEM\CCS\Control\Lsa\RunAsPPL=1`) prevents Mimikatz from `ReadProcessMemory` against lsass.
- **AV/EDR** engines run as PPL Antimalware → ransomware/malware cannot kill them.

---

## What Protection Allows

Even with `SeDebugPrivilege` and Administrator:

- **Cannot** get `PROCESS_ALL_ACCESS` to a higher-protection process.
- Maximum allowed: `PROCESS_QUERY_LIMITED_INFORMATION`.

```c
HANDLE h = OpenProcess(PROCESS_VM_READ, FALSE, lsassPid);
// → ERROR_ACCESS_DENIED if RunAsPPL active
```

---

## Detection

```c
PS_PROTECTION prot;
NtQueryInformationProcess(hProc, ProcessProtectionInformation, &prot, sizeof(prot), NULL);
if (prot.Type == PsProtectedTypeProtected) printf("PP\n");
if (prot.Type == PsProtectedTypeProtectedLight) printf("PPL signer=%d\n", prot.Signer);
```

Or `ProcessExtendedBasicInformation` returns more.

---

## Spawning a PPL Process

You cannot just call `CreateProcess` with `CREATE_PROTECTED_PROCESS` and expect to get PPL — you need a valid signing:

- EXE must be signed with cert chained to a Microsoft cert with the right EKU.
- Use `PROC_THREAD_ATTRIBUTE_PROTECTION_LEVEL` with `PROTECTION_LEVEL_*`.
- `EPROCESS.Protection` is set by kernel during `PspAllocateProcess`.

For RunAsPPL on LSASS:

```
reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 1
# Reboot. Optionally use UEFI lock for stronger guarantee:
reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPLBoot /t REG_DWORD /d 1
```

---

## Bypasses (History)

- **Mimikatz mimidrv.sys**: a signed driver (Mimikatz used a Benign-Microsoft-signed driver loaded via cert) that simply zeros `EPROCESS.Protection` of LSASS. Microsoft revoked the signing cert. Class is "BYOVD" (Bring Your Own Vulnerable Driver).
- **CVE-2018-0952** — Diagnostics Hub Standard Collector elevation → bypass.
- **HVCI/CG** mitigates this class — Secure Kernel re-validates page tables.
- Certificate restrictions in modern Windows make BYOVD harder; HVCI blocks unsigned drivers entirely.

---

## Self-Protection Trick

A process with the right signing can elevate itself (or its children) to PPL via attribute. Some EDRs run their user-mode helper as PPL.

---

## APIs

| API | Use |
|---|---|
| `NtQueryInformationProcess(ProcessProtectionInformation)` | Read `PS_PROTECTION` |
| `NtSetInformationProcess` | Set (very restricted; usually not allowed) |
| `RtlSetCriticalProtectedPolicyApi` (?) | Internal Windows |
| `OpenProcess` | Standard, returns handle with reduced access |
| `CreateProcessW` + `PROC_THREAD_ATTRIBUTE_PROTECTION_LEVEL` | Spawn PPL |

---

## Verification

```
0: kd> !process <addr>
PROCESS ffffe50106e2f080
    Protection: ProtectedLight - Lsa     ← LSASS as PPL
    ...
```

```powershell
PS> Get-Process lsass | Format-List Name, Path, ProcessProtection
```

---

## Code in Practice — protection_sweep.cpp

The 04-detect-protected.cpp reference focuses on a single target; this snippet sweeps every accessible process and classifies its protection. Useful for auditing "what's hardened on this box?" — domain controllers, freshly hardened workstations, or post-incident triage to confirm RunAsPPL didn't get disabled.

```cpp
// cl /EHsc protection_sweep.cpp /link ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

typedef struct _PS_PROTECTION {
    UCHAR Type   : 3;
    UCHAR Audit  : 1;
    UCHAR Signer : 4;
} PS_PROTECTION;

static const wchar_t* TypeName(UCHAR t) {
    switch (t) { case 0: return L"None"; case 1: return L"PPL"; case 2: return L"PP"; }
    return L"?";
}
static const wchar_t* SignerName(UCHAR s) {
    static const wchar_t* n[] = {
        L"None", L"Authenticode", L"CodeGen", L"Antimalware", L"Lsa",
        L"Windows", L"WinTcb", L"WinSystem", L"App"
    };
    return s < (sizeof(n)/sizeof(*n)) ? n[s] : L"?";
}

int wmain(void) {
    typedef NTSTATUS (NTAPI* pNtQIP)(HANDLE, ULONG, PVOID, ULONG, PULONG);
    pNtQIP NtQueryInformationProcess =
        (pNtQIP)GetProcAddress(GetModuleHandleW(L"ntdll.dll"),
                               "NtQueryInformationProcess");

    DWORD pids[2048], cb = 0;
    if (!EnumProcesses(pids, sizeof(pids), &cb)) return 1;
    DWORD n = cb / sizeof(DWORD);

    wprintf(L"%-6s %-10s %-12s %s\n", L"PID", L"Type", L"Signer", L"Image");
    for (DWORD i = 0; i < n; ++i) {
        if (!pids[i]) continue;
        HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pids[i]);
        if (!h) continue;

        PS_PROTECTION prot = {};
        ULONG ret = 0;
        NTSTATUS s = NtQueryInformationProcess(h,
            61 /* ProcessProtectionInformation */,
            &prot, sizeof(prot), &ret);

        WCHAR name[MAX_PATH] = L"?";
        DWORD nameSz = MAX_PATH;
        QueryFullProcessImageNameW(h, 0, name, &nameSz);

        if (s == 0 && (prot.Type || prot.Signer)) {
            wprintf(L"%-6lu %-10s %-12s %s\n",
                pids[i], TypeName(prot.Type), SignerName(prot.Signer), name);
        }
        CloseHandle(h);
    }
    return 0;
}
```

**What to look for**: on a default Win11 box you should see `csrss.exe` and `smss.exe` as PPL-WinTcb, `services.exe` and `wininit.exe` as PPL-Windows, and `MsMpEng.exe` (Defender) as PPL-Antimalware. If RunAsPPL is on, `lsass.exe` appears as PPL-Lsa. Notably absent from the output: anything with Type=PP — pure Protected (non-Light) is reserved on modern Windows for `audiodg.exe` running DRM streams and a handful of WSL-Pico contexts; you may not see any. Comparing this list before and after a "disable LSA protection" attack is a fast verification step for blue teams.

---

## PsProtectedSigner Complete Table with Kernel Constants

```c
typedef enum _PS_PROTECTED_SIGNER {
    PsProtectedSignerNone         = 0,   // not protected
    PsProtectedSignerAuthenticode = 1,   // any Authenticode-signed code
    PsProtectedSignerCodeGen      = 2,   // runtime-generated code (JIT scenarios)
    PsProtectedSignerAntimalware  = 3,   // ELAM-signed AV/EDR engines
    PsProtectedSignerLsa          = 4,   // LSASS (RunAsPPL)
    PsProtectedSignerWindows      = 5,   // Microsoft Windows-signed
    PsProtectedSignerWinTcb       = 6,   // Trusted Computing Base (csrss, smss, wininit)
    PsProtectedSignerWinSystem    = 7,   // The System process (PID 4)
    PsProtectedSignerApp          = 8,   // UWP / packaged apps
    PsProtectedSignerMax
} PS_PROTECTED_SIGNER;

typedef enum _PS_PROTECTED_TYPE {
    PsProtectedTypeNone           = 0,
    PsProtectedTypeProtectedLight = 1,   // PPL — partial protection
    PsProtectedTypeProtected      = 2,   // PP — full protection (DRM-grade)
    PsProtectedTypeMax
} PS_PROTECTED_TYPE;
```

---

## Dominance Lattice (Who Can Open Whom)

The kernel's `PspCheckForInvalidAccessByProtection` computes:

```
DominanceScore = Type * 16 + Signer
```

A caller may open a target only when `Caller.DominanceScore >= Target.DominanceScore` for the requested access. Some access masks (like `PROCESS_QUERY_LIMITED_INFORMATION` and `SYNCHRONIZE`) are always granted regardless. Others (`PROCESS_VM_READ`, `PROCESS_VM_WRITE`, `PROCESS_TERMINATE`, `PROCESS_SUSPEND_RESUME`, `PROCESS_CREATE_THREAD`) check dominance.

| Caller | Target | Result |
|---|---|---|
| Unprotected | Anything PPL/PP | Stripped to QUERY_LIMITED + SYNCHRONIZE |
| PPL-Authenticode (17) | PPL-Lsa (20) | Denied (lower score) |
| PPL-Antimalware (19) | PPL-Lsa (20) | Denied (AV cannot read LSASS — by design) |
| PPL-Antimalware (19) | PPL-Authenticode (17) | Granted |
| PPL-WinTcb (22) | PPL-Lsa (20) | Granted |
| PPL-WinTcb (22) | PP-Authenticode (33) | Denied (PP outranks PPL) |
| PP-Authenticode (33) | PPL-WinTcb (22) | Granted (PP dominates) |
| PP-WinTcb (38) | PP-Authenticode (33) | Granted |
| PP-WinSystem (39) | Anything | Granted |

---

## `_EPROCESS.Protection` Related Fields

```
+0x870 Protection            : _PS_PROTECTION   // {Type:3, Audit:1, Signer:4}
+0x871 (alignment)
+0x87c SignatureLevel        : UCHAR            // SE_SIGNING_LEVEL_*
+0x87d SectionSignatureLevel : UCHAR
+0x87e ProtectionFlags       : _PS_PROTECTION   // cached duplicate
```

---

## SE_SIGNING_LEVEL_* Values

| Value | Constant | Meaning |
|---|---|---|
| 0 | `SE_SIGNING_LEVEL_UNCHECKED` | Not yet validated |
| 1 | `SE_SIGNING_LEVEL_UNSIGNED` | Loaded without signature |
| 2 | `SE_SIGNING_LEVEL_ENTERPRISE` | Enterprise root |
| 3 | `SE_SIGNING_LEVEL_DEVELOPER` | Test-signed |
| 4 | `SE_SIGNING_LEVEL_AUTHENTICODE` | Standard Authenticode |
| 5 | `SE_SIGNING_LEVEL_CUSTOM_2` | Reserved |
| 6 | `SE_SIGNING_LEVEL_STORE` | Microsoft Store signed |
| 7 | `SE_SIGNING_LEVEL_CUSTOM_4` | Reserved |
| 8 | `SE_SIGNING_LEVEL_WINDOWS` | Microsoft Windows certificate |
| 9 | `SE_SIGNING_LEVEL_CUSTOM_6` | Reserved |
| 10 | `SE_SIGNING_LEVEL_WINDOWS_TCB` | TCB |
| 11 | `SE_SIGNING_LEVEL_CUSTOM_7` | Antimalware ELAM |
| 12 | `SE_SIGNING_LEVEL_ANTIMALWARE` | Same |
| 13 | `SE_SIGNING_LEVEL_MICROSOFT` | Microsoft |
| 14 | `SE_SIGNING_LEVEL_CUSTOM_5` | Reserved |
| 15 | `SE_SIGNING_LEVEL_DYNAMIC_CODEGEN` | JIT/codegen |

Signing level and Protection together gate which DLLs can load into the process — a PPL-Antimalware process refuses to map any DLL whose `SectionSignatureLevel < SE_SIGNING_LEVEL_ANTIMALWARE`. This is why injecting an unsigned DLL into Defender's `MsMpEng.exe` fails immediately at `LoadLibrary` — the kernel `MiCheckSystemImageSigning` rejects the map.

---

## PPL Spawn Call Graph

![PPL Spawn Flow](assets/Lesson-07-ppl-spawn-call-graph.svg)

```
CreateProcessW(...,EXTENDED_STARTUPINFO_PRESENT,...)
  with PROC_THREAD_ATTRIBUTE_PROTECTION_LEVEL = PROTECTION_LEVEL_ANTIMALWARE_LIGHT
 │
 └─ kernel32!CreateProcessInternalW → NtCreateUserProcess
      │  AttributeList carries PsAttributeProtectionLevel = {Type=PPL, Signer=Antimalware}
      │
      ├─ PspBuildCreateProcessContext
      │     bakes Protection request into Ctx.RequestedProtection
      │
      ├─ IoCreateFileEx for EXE
      │
      ├─ MmCreateSection + SeGetImageRequiredSigningLevel
      │     reads PE's IMAGE_LOAD_CONFIG → MinimumSigningLevel
      │     reads embedded WIN_CERTIFICATE block
      │     CI!ci.dll validates via CiValidateImageHeader → ValidateImageData
      │     returns achieved SigningLevel
      │
      ├─ PspCheckAndAcquireProtectedProcessSigner
      │     │ if (RequestedProtection.Signer > ImageSigningLevel) → STATUS_INVALID_IMAGE_HASH
      │     │ if (RequestedProtection > Caller's Protection) → STATUS_ACCESS_DENIED unless TCB
      │     │ verify ELAM enrollment if Signer == Antimalware
      │     └─ on success, set EPROCESS.Protection = RequestedProtection
      │
      ├─ PspAllocateProcess (Protection is in place before SeAssignPrimaryToken)
      └─ usual continuation
```

`CiValidateImageHeader` (in `ci.dll`, the Code Integrity DLL loaded into the kernel) is the bottleneck. It checks:

- Catalog signatures (`C:\Windows\System32\CatRoot\...`).
- Embedded Authenticode signatures.
- Page hashes (for HVCI/HyperGuard).
- EKU constraints — `1.3.6.1.4.1.311.10.3.6` (Lifetime Signing), `1.3.6.1.4.1.311.61.4.1` (ELAM), `1.3.6.1.4.1.311.10.3.5` (Crypto Signing).

For PPL-Antimalware the EKU `1.3.6.1.4.1.311.61.4.1` must be in the cert chain, AND the binary must be enrolled by an ELAM-loaded driver that calls `ZwSetInformationProcess(ProcessAccessToken, ...)` early. ELAM enrollment is what makes "Run as PPL" exclusive to AV products — Microsoft only co-signs ELAM drivers for vetted partners.

---

## Variant B — Query Protection + Section Signing Level (prot_sigs.cpp)

This sweeps every accessible process and prints Protection, SignatureLevel, and SectionSignatureLevel in one table. The pair tells you not just "is this PPL" but "what level of code can be mapped into it" — the latter is the harder boundary to cross for injection.

```cpp
// cl /EHsc /std:c++17 prot_sigs.cpp /link ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <psapi.h>

#pragma comment(lib, "ntdll.lib")
#pragma comment(lib, "psapi.lib")

typedef struct _PROCESS_PROTECTION_INFORMATION {
    UCHAR SignatureLevel;
    UCHAR SectionSignatureLevel;
    UCHAR ProtectionType;   // 3 bits
    UCHAR ProtectionAudit;  // 1 bit
    UCHAR ProtectionSigner; // 4 bits
} PROCESS_PROTECTION_INFORMATION, *PPROCESS_PROTECTION_INFORMATION;

// ProcessProtectionInformation = 61
// ProcessImageInformation = 25

typedef NTSTATUS (NTAPI* pNtQIP)(HANDLE, ULONG, PVOID, ULONG, PULONG);

static const wchar_t* SigLevel(UCHAR l) {
    switch (l) {
        case 0:  return L"Unchecked";
        case 1:  return L"Unsigned";
        case 4:  return L"Authenticode";
        case 6:  return L"Store";
        case 8:  return L"Windows";
        case 10: return L"WinTcb";
        case 12: return L"Antimalware";
        case 13: return L"Microsoft";
        case 15: return L"DynamicCodeGen";
        default: return L"?";
    }
}

static const wchar_t* SignerName(UCHAR s) {
    static const wchar_t* n[] = {
        L"None", L"Authenticode", L"CodeGen", L"Antimalware", L"Lsa",
        L"Windows", L"WinTcb", L"WinSystem", L"App"
    };
    return s < (sizeof(n)/sizeof(*n)) ? n[s] : L"?";
}

int wmain(void) {
    pNtQIP NtQIP = (pNtQIP)GetProcAddress(
        GetModuleHandleW(L"ntdll.dll"), "NtQueryInformationProcess");

    DWORD pids[4096], cb = 0;
    if (!EnumProcesses(pids, sizeof(pids), &cb)) return 1;
    DWORD n = cb / sizeof(DWORD);

    wprintf(L"%-6s %-6s %-12s %-14s %-14s %s\n",
        L"PID", L"Type", L"Signer", L"FileSig", L"SectionSig", L"Image");
    for (DWORD i = 0; i < n; ++i) {
        if (!pids[i]) continue;
        HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pids[i]);
        if (!h) continue;

        // Read 4 bytes of ProcessProtectionInformation (older define).
        struct { UCHAR Type:3; UCHAR Audit:1; UCHAR Signer:4; } prot = {};
        ULONG ret = 0;
        NTSTATUS s1 = NtQIP(h, 61 /* ProcessProtectionInformation */,
            &prot, sizeof(prot), &ret);

        // ProcessImageInformation = 25 returns SECTION_IMAGE_INFORMATION (24-25 contain levels on Win10+)
        SECTION_IMAGE_INFORMATION sii = {};
        NtQIP(h, 25, &sii, sizeof(sii), &ret);

        // SignatureLevel/SectionSignatureLevel are also in ProcessImageInformation at offset 0x14, 0x15 on recent.
        UCHAR fileSig = 0, sectSig = 0;
        memcpy(&fileSig, (PUCHAR)&sii + 0x14, 1);
        memcpy(&sectSig, (PUCHAR)&sii + 0x15, 1);

        WCHAR name[MAX_PATH] = L"?";
        DWORD nameSz = MAX_PATH;
        QueryFullProcessImageNameW(h, 0, name, &nameSz);

        const wchar_t* typeN = prot.Type == 0 ? L"-" :
                               prot.Type == 1 ? L"PPL" :
                               prot.Type == 2 ? L"PP"  : L"?";
        wprintf(L"%-6lu %-6s %-12s %-14s %-14s %s\n",
            pids[i], typeN, SignerName(prot.Signer),
            SigLevel(fileSig), SigLevel(sectSig), name);
        CloseHandle(h);
    }
    return 0;
}
```

**What to look for**: on a Win11 box with default settings:

- `csrss.exe` → PPL/WinTcb, file=WinTcb, section=WinTcb.
- `services.exe`, `wininit.exe` → PPL/Windows, file=Windows.
- `MsMpEng.exe` → PPL/Antimalware, file=Antimalware, section=Antimalware (this is what enforces "Defender can only load AV-signed plugins").
- `audiodg.exe` → may be PP/Authenticode when DRM is active.
- With RunAsPPL on: `lsass.exe` → PPL/Lsa.

The `SectionSignatureLevel` column is the one that decides DLL injection viability — if a process reports Antimalware, plain DLL injection cannot succeed without bypassing CI.

---

## Worked Trace — Enabling RunAsPPL and What Changes

1. Operator sets `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\RunAsPPL = 1` and reboots.
2. During boot, `winload.efi` reads the registry hive, signals `wininit.exe` via shared boot state.
3. `wininit.exe` spawns `services.exe` and `lsass.exe`. For lsass:
   - `wininit` builds the `STARTUPINFOEXW` with `PROC_THREAD_ATTRIBUTE_PROTECTION_LEVEL = PROTECTION_LEVEL_LSA_LIGHT`.
   - `CreateProcessW` → `NtCreateUserProcess` with `PsAttributeProtectionLevel = {PPL, Lsa}`.
4. Kernel `PspCheckAndAcquireProtectedProcessSigner` validates `lsass.exe` is signed by a chain with the WIN-TCB EKU and has SECURITY policy that supports Lsa-PPL. `EPROCESS.Protection = {Type=1, Signer=4}`.
5. From this point: even `nt authority\system` cannot `OpenProcess(PROCESS_VM_READ, ...)` against lsass. Mimikatz's classic `sekurlsa::logonpasswords` fails immediately on the `OpenProcess` step.

ELAM-enrolled AV drivers can still inspect the process via kernel APIs (`PsLookupProcessByProcessId`, `MmCopyVirtualMemory` with proper attach), but standard user-mode tools are locked out.

To validate: `reg query HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL` and `Get-Process lsass | Format-List Name, ProcessProtection`.

---

## Version Differences

| Version | Protection feature |
|---|---|
| Vista | PP introduced for DRM (audiodg). Hardcoded signer list. |
| Win7 | Same; no new signers. |
| Win8 | PP-WinTcb for csrss/smss; signing requirements documented. |
| Win8.1 | PPL introduced. Signer enum exposed; PPL-Antimalware path. |
| Win10 1507 | RunAsPPL for lsass (registry-gated). |
| Win10 1607 | LSASS additional protection via Credential Guard (separate). |
| Win10 1709 | ELAM signing tightened — must include AntimalwareELAM EKU. |
| Win10 1809 | RunAsPPLBoot for UEFI-locked enforcement. |
| Win10 19H1 | HVCI gates kernel-mode bypass attempts. |
| Win11 21H2 | Smart App Control extends signature requirements upstream. |
| Win11 22H2 | LSA Protection toggleable via Security Center UI; default on for enterprise. |
| Win11 23H2 | Default RunAsPPL on clean installs (under certain SKUs). |
| Win11 24H2 / Server 2025 | RunAsPPL default-on; Pluton-attested PPL on supported HW. |

---

## Detection / Red-Team / Forensic Angles

1. **`!process <addr>`** in WinDbg shows `Protection: <type>-<signer>` plainly.
2. **`Get-Process | Select Name, ProcessProtection`** (PowerShell) — easy audit.
3. **Process Hacker / System Informer** displays a "Protection" column.
4. **Sysmon**: no native field; correlate against image path + known-PPL list.
5. **EtwTi ProtectedProcessRead** — fires when a non-PP/PPL caller tries to read memory of a protected process. Available only to PPL-Antimalware consumers (Defender, CrowdStrike, etc.).
6. **Forensic post-mortem**: a memory dump (`procdump -ma` against a PPL fails for unprotected callers; only LiveKD or kernel debugger can extract).
7. **BYOVD detection**: monitor driver-load events (Sysmon EID 6) for unsigned-or-known-vulnerable kernel drivers (RTCore64, gdrv, kprocesshacker).
8. **Red-team**: PPL bypass typically requires (a) BYOVD, (b) a kernel CVE, or (c) an unprotected helper service that holds the target process's handle. Modern Windows + HVCI makes (a) and (b) materially harder.

---

## Pitfalls

1. **Assuming `OpenProcess` failure means "denied"**. Often it succeeds with reduced access — a handle with `PROCESS_QUERY_LIMITED_INFORMATION | SYNCHRONIZE` only. Subsequent `ReadProcessMemory` fails.
2. **Trying to spawn PPL from a non-PPL parent**. Only TCB or matching/higher-signer protected processes can request a higher protection on a child; everyone else gets `STATUS_ACCESS_DENIED`.
3. **Forgetting ELAM enrollment for PPL-Antimalware**. Just signing the EXE with an Antimalware EKU isn't enough — the boot-loaded ELAM driver must call into `MmCreateProcess` to register the signature; otherwise the spawn fails.
4. **Confusing PP with PPL when reading `_PS_PROTECTION`**. The Type field is 3 bits — value 1 is PPL, value 2 is PP. Many tools display them identically.
5. **Setting protection via `NtSetInformationProcess`**. It exists but rejects nearly all callers — only TCB-protected callers with very narrow conditions can modify another process's protection.
6. **Loading an unsigned DLL into a PPL**. Even via `CreateRemoteThread` + `LoadLibrary`, the kernel `MiCheckSystemImageSigning` rejects the map. The thread runs `LoadLibrary` but the call returns `STATUS_INVALID_IMAGE_HASH`.
7. **Mimicking PPL via debug techniques**. A debugger cannot attach (`DebugActiveProcess` fails) — PPL doesn't accept debug ports.

---

## WinDbg Commands

```
!process <addr>                             ; shows Protection: <type>-<signer>
dt nt!_EPROCESS <addr> Protection           ; raw byte
dt nt!_PS_PROTECTION <addr>                 ; decoded Type/Audit/Signer
dt nt!_EPROCESS <addr> SignatureLevel        ; SE_SIGNING_LEVEL_*
dt nt!_EPROCESS <addr> SectionSignatureLevel ; DLL load gate
bp nt!PspCheckForInvalidAccessByProtection  ; catch handle-access dominance checks
bp nt!PspCheckAndAcquireProtectedProcessSigner ; catch PPL spawn validation
bp ci!CiValidateImageHeader                 ; catch Code Integrity validation
!object \ObjectTypes\Process                ; shows SeTokenObjectType info
```

---

## Quick Revision Summary

| Concept | Key Point |
|---|---|
| `_PS_PROTECTION` | 1-byte union: Type (3 bits) + Audit (1 bit) + Signer (4 bits) |
| PP vs PPL | PP (Type=2) strictly stronger than PPL (Type=1) at same signer |
| Dominance score | `Type * 16 + Signer` — caller must be >= target |
| `SeDebugPrivilege` | Does **not** bypass PP/PPL — handle stripped to QUERY_LIMITED |
| RunAsPPL | `HKLM\...\Lsa\RunAsPPL=1` + reboot → lsass = PPL-Lsa |
| BYOVD | Bring Your Own Vulnerable Driver to zero `EPROCESS.Protection` |
| HVCI | Blocks unsigned kernel drivers → mitigates BYOVD class |
| `SectionSignatureLevel` | Gates which DLLs can load — the real injection barrier |
| ELAM | Boot-loaded AV driver must enroll binary for PPL-Antimalware |
| `PspCheckForInvalidAccessByProtection` | Kernel function that enforces the dominance lattice |
| `CiValidateImageHeader` | Code Integrity bottleneck — catalogs, Authenticode, page hashes, EKU |
| PP origin | Vista DRM (audiodg.exe) → Win8.1 PPL for security |

![Dominance Lattice](assets/Lesson-07-dominance-lattice.svg)
