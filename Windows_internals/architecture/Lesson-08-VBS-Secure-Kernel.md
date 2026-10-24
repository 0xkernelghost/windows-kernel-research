# Lesson 08 — Virtualization-Based Security (VBS) & Secure Kernel

## Overview

Virtualization-Based Security uses Hyper-V to create a hardware-enforced isolation boundary between the "Normal World" (VTL 0) and a "Secure World" (VTL 1). Even if an attacker gains full kernel-mode (ring 0) access in the normal Windows kernel, they cannot read memory, patch code, or extract secrets held in VTL 1. This is the foundation of HVCI, Credential Guard, and Trustlet isolation.

---

## The Problem VBS Solves

Without VBS, kernel-mode compromise is game over. An attacker with ring 0 access (e.g., via a signed vulnerable driver — BYOVD) can:

- Patch kernel structures and code integrity checks
- Modify page tables to make any memory executable
- Read LSASS process memory for credential hashes
- Disable security products by unhooking callbacks

VBS creates a second kernel environment that the compromised normal kernel **cannot touch**, backed by hardware virtualization (Intel VT-x / AMD-V) and Second Level Address Translation (SLAT via EPT/NPT).

---

## Virtual Trust Levels (VTLs)

![VBS Architecture](assets/Lesson-08-vbs-architecture.svg)

### VTL 0 — Normal World

Where regular Windows runs. Contains:
- **Ring 3**: User-mode applications (notepad.exe, lsass.exe, services.exe)
- **Ring 0**: ntoskrnl.exe, drivers, win32k.sys, ci.dll, HAL

### VTL 1 — Secure World

Where the Secure Kernel and Trustlets run. Contains:
- **Ring 3 (IUM)**: Isolated User Mode — trustlets like LsaIso.exe, BioIso.exe
- **Ring 0**: securekernel.exe, skci.dll

### Key Properties

- Both VTLs have their own ring 0/ring 3 separation independently
- VTL 1 has **higher privilege** than VTL 0 — VTL 1 can read VTL 0 memory, but not vice-versa
- The hypervisor enforces this via SLAT (Second Level Address Translation)
- VTL 0 cannot access pages owned by VTL 1
- VTL 0 cannot mark pages as executable without VTL 1 approval (HVCI)

### VTL × Ring Cross-Product

| Combination | Context | Binary |
|---|---|---|
| VTL 0, Ring 3 | Ordinary user mode | notepad.exe, lsass.exe |
| VTL 0, Ring 0 | Ordinary kernel mode | ntoskrnl.exe, drivers |
| VTL 1, Ring 3 | Isolated User Mode (IUM) | LsaIso.exe, BioIso.exe |
| VTL 1, Ring 0 | Secure Kernel | securekernel.exe |

The hypervisor maintains a per-VTL `VTL_ENTRY_POINT` MSR shadow and tags SLAT entries with which VTL owns each page.

---

## VBS Components

| Component | Role |
|---|---|
| `hvix64.exe` / `hvax64.exe` | Hyper-V hypervisor (Type-1), enforces SLAT, manages VTLs |
| `securekernel.exe` | Minimal kernel in VTL 1 |
| `skci.dll` | Code Integrity module in Secure Kernel |
| IUM (Isolated User Mode) | User-mode in VTL 1 where trustlets execute |
| `LsaIso.exe` | Credential Guard trustlet |
| `BioIso.exe` | Windows Hello biometric isolation trustlet |
| `vmsp.exe` | Virtual machine state protection |
| VBS Enclaves | Per-app secure enclaves (Win 10 1709+) |

### The Secure Kernel

securekernel.exe is a **stripped-down NT kernel** — same PE format, same `_KPCR`/`_KPRCB` skeleton, but with most of the Executive missing:

- **No** I/O Manager
- **No** Plug and Play
- **No** full Object Manager
- Only what is required to host trustlets and mediate security-critical operations

The dispatch table is a small set of "secure system calls" prefixed `IumQuery*` and `SkmmAccess*`. Communication with the normal kernel uses an internal VBus-like channel and never touches drivers.

---

## HVCI — Hypervisor-Protected Code Integrity

### Without HVCI

ntoskrnl checks code integrity (KMCS), but the check itself runs in the same context that may be compromised. Attacker patches ci.dll → loads unsigned code.

### With HVCI

Page table updates are mediated by Secure Kernel:

1. VTL 0 wants to make a page executable
2. Request goes through `nt!SkmiCommitPages` → `nt!HvlInvokeHypercall` → `vmcall`
3. Secure Kernel's `sk!SkmiVerifyMapping` checks:
   - The page is signed/measured
   - The page was not modified after the check
4. If approved, `sk!SkSetMemoryAttributes` tags the VTL 0 SLAT entry as RX

Even `SeLoadDriverPrivilege` + signed-but-malicious code is harder — the signature validation happens in VTL 1, which the attacker cannot reach.

---

## Credential Guard

### Without Credential Guard

`lsass.exe` keeps decrypted password hashes (NTLM, Kerberos TGT) in process memory. Attacker with `SeDebugPrivilege` reads via `MiniDumpWriteDump` (Mimikatz: `sekurlsa::logonPasswords`).

### With Credential Guard

Critical credentials live in `LsaIso.exe` (a trustlet in VTL 1). Normal LSASS communicates with LsaIso via VTL crossings (`HvCallVtlCall`). Attacker reading LSASS memory from VTL 0 sees only encrypted blobs — the decryption keys are in VTL 1.

### Historical Bypasses

- Hypercall escalation vulnerabilities (CVE-2018-XXXX)
- Vendor drivers signed with old/revoked certificates
- Microsoft response: certificate revocation + tightened HVCI policy

---

## VTL Call Flow

![VTL Call Flow](assets/Lesson-08-vtl-call-flow.svg)

### Function Call Graph: VTL 0 → VTL 1 → Return

```
[VTL 0, Ring 0, ntoskrnl]
nt!NtAllocateVirtualMemory                ; user syscall entry
  → nt!MiAllocateVirtualMemory
    → nt!MiCommitVadCfgBits              ; CFG bitmap update
      → nt!SkmiCommitPages                ; HVCI: ask Secure Kernel to approve
        → nt!HvlpCallSecureKernel         ; dispatcher
          → nt!HvlInvokeHypercall
            → vmcall                      ; Intel (AMD = vmmcall)
                                          ; HvCallVtlCall (0x0011)

[Hypervisor]
hv!HvVtlCallHandler
  → hv!HvpSwitchVtl                       ; save VTL 0 state, load VTL 1 state

[VTL 1, Ring 0, securekernel.exe]
sk!SkCallNormalMode                       ; VTL crossing entry point
  → sk!SkmiVerifyMapping                  ; check signature/measurement
    → sk!CiVerifyImageHash                ; via skci.dll
  → sk!SkmiCommitPages                    ; apply SLAT change
    → sk!SkSetMemoryAttributes            ; tag VTL 0 SLAT entry RX
  ← return value (HV_STATUS or NTSTATUS)

[Hypervisor]
hv!HvVtlReturnHandler
  → hv!HvpSwitchVtl                       ; reverse direction

[VTL 0, Ring 0]
nt!HvlpVtlReturnContinuation              ; resume original NtAllocateVirtualMemory
  ← propagate result up the call stack
```

The critical function is `sk!SkmiVerifyMapping` — every page-table change in VTL 0 that wants to flip a frame to RX must be approved by code running in VTL 1, and the integrity check itself executes in VTL 1.

---

## Memory Access Matrix

![Memory Access Matrix](assets/Lesson-08-memory-access-matrix.svg)

| Region | VTL 0 R3 | VTL 0 R0 | VTL 1 R3 (IUM) | VTL 1 R0 (SK) |
|---|---|---|---|---|
| Normal user heap | RW (own) | RW (probe) | invisible | RW (probe) |
| ntoskrnl.exe code | invisible (CPL) | RX | invisible | RX |
| securekernel.exe code | invisible (SLAT) | invisible (SLAT) | invisible (CPL) | RX |
| Trustlet code | invisible (SLAT) | invisible (SLAT) | RX (own) | RX |
| Trustlet data | invisible (SLAT) | invisible (SLAT) | RW (own) | RW |
| Hypervisor (hvix64) | invisible | invisible | invisible | invisible |
| HVCI verified pages | invisible | RX (after approval) | invisible | RX |
| VTL 0 page tables | invisible | RW | invisible | RW (audit) |

**Key asymmetry**: VTL 1 can read all VTL 0 memory. VTL 0 cannot see any VTL 1 memory. Enforced by hypervisor SLAT entries.

---

## Trustlets (Isolated User Mode Apps)

A trustlet is a user-mode application running in VTL 1 (IUM):

- Signed with special Microsoft trustlet certificate
- Runs with very limited API surface (subset of Win32)
- Holds secrets no VTL 0 component can read
- Cannot make syscalls — no access to ntdll64.dll
- Communicates with host process via `CallEnclave` / `RaiseEnclaveException` only

### Available Trustlets

| Trustlet | Purpose |
|---|---|
| `LsaIso.exe` | Credential Guard — NTLM/Kerberos key isolation |
| `BioIso.exe` | Windows Hello biometric data isolation |
| `vmsp.exe` | Virtual machine state protection |

### VBS Enclaves (Win 10 1709+)

Third-party applications can request their own VTL 1 enclave:

```cpp
// Create a VBS enclave within the current process
LPVOID enclave = CreateEnclave(
    GetCurrentProcess(),   // host process
    NULL,                  // preferred base (NULL = system chooses)
    size,                  // enclave size
    sizeXfer,              // initial commit size
    ENCLAVE_TYPE_VBS,      // VBS enclave type
    ownerId,               // owner ID buffer
    sizeOwner,             // owner ID size
    &error                 // extended error info
);

// Load enclave image — the DLL's memory becomes invisible to host process
LoadEnclaveImage(enclave, L"my_enclave.dll");

// Initialize the enclave
InitializeEnclave(enclave, ...);

// Call into the enclave — only way to communicate
CallEnclave(enclave, fn, ..., &output);
```

**Important**: The enclave binary's manifest must include `<enclaveConfiguration>` — without it, `CreateEnclave` returns `ERROR_NOT_SUPPORTED` even on VBS-capable hardware.

---

## VTL 0 ↔ VTL 1 Communication

Communication happens via hypercalls through `vmcall` (Intel) / `vmmcall` (AMD):

| Code | Name | Purpose |
|---|---|---|
| `0x0011` | `HvCallVtlCall` | VTL 0 → VTL 1 transition |
| `0x0012` | `HvCallVtlReturn` | VTL 1 → VTL 0 transition |
| `0x0013` | `HvCallEnableVpVtl` | Enable VTL 1 on a logical processor |
| `0x000F` | `HvCallEnablePartitionVtl` | Enable VTL 1 partition-wide |
| `0x0046` | `HvCallModifyVtlProtectionMask` | VTL 1 changes VTL 0 page protections |
| `0x0044` | `HvCallSetVpRegisters` | Update VP register state |
| `0x0058` | `HvCallStartVirtualProcessor` | Bring LP online in another VTL |

The hypercall input page is a 4 KiB-aligned, write-protected physical page set via `MSR_HV_HYPERCALL` at hypervisor init. The kernel locates it through `HvlHypercallCodeVa`.

### Per-VP VTL Control Block (`_HV_VP_VTL_CONTROL`)

```
Offset  Size  Field
+0x00     8   Hypercall page MSR shadow
+0x08     8   VP index (logical)
+0x10     8   Current VTL
+0x18     8   InVtl0Mode flag
+0x20     8   Pending interrupt vector
+0x28     8   VTL entry rip
+0x30     8   VTL entry rsp
+0x38     8   VTL exit reason
+0x40     8   Synthetic interrupt controller pointer
+0x48     8   Secure intercept enable mask
+0x50    16   VTL transition counters (count, last_tsc)
+0x60     8   VTL preferred guest fast-IPI register
+0x68     8   Reserved
+0x70    32   Per-VTL register save area (selected GPRs)
```

The `VTL transition counters` field is a debug aid that lets the kernel detect runaway VTL crossings — a known DoS vector if a buggy driver loops calling into the Secure Kernel.

---

## Detecting VBS State

### PowerShell

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard

# Key fields:
# VirtualizationBasedSecurityStatus: 0=Off, 1=Configured, 2=Running
# SecurityServicesConfigured: {1=CG, 2=HVCI}
# SecurityServicesRunning: {1=CG, 2=HVCI}
# CodeIntegrityPolicyEnforcementStatus: 2=Enforced
```

### C++ — Full Detection Program

```cpp
// cl /EHsc /W4 08_vbs_detect.cpp ole32.lib oleaut32.lib wbemuuid.lib
#define _WIN32_DCOM
#include <windows.h>
#include <comdef.h>
#include <Wbemidl.h>
#include <cstdio>

int wmain(void) {
    // Check CPU prerequisites
    wprintf(L"CPU prerequisites for VBS:\n");
    wprintf(L"  NX bit               : %s\n",
        IsProcessorFeaturePresent(PF_NX_ENABLED) ? L"yes" : L"no");
    wprintf(L"  SLAT (EPT/NPT)       : %s\n",
        IsProcessorFeaturePresent(PF_SECOND_LEVEL_ADDRESS_TRANSLATION) ? L"yes" : L"no");
    wprintf(L"  Virtualization (VMX) : %s\n",
        IsProcessorFeaturePresent(PF_VIRT_FIRMWARE_ENABLED) ? L"yes" : L"no");

    // Initialize COM for WMI query
    HRESULT hr = CoInitializeEx(0, COINIT_MULTITHREADED);
    if (FAILED(hr)) return 1;
    hr = CoInitializeSecurity(NULL, -1, NULL, NULL,
                              RPC_C_AUTHN_LEVEL_DEFAULT,
                              RPC_C_IMP_LEVEL_IMPERSONATE,
                              NULL, EOAC_NONE, NULL);

    // Connect to DeviceGuard WMI namespace
    IWbemLocator* loc = NULL;
    CoCreateInstance(CLSID_WbemLocator, 0, CLSCTX_INPROC_SERVER,
                     IID_IWbemLocator, (LPVOID*)&loc);

    IWbemServices* svc = NULL;
    loc->ConnectServer(
        _bstr_t(L"ROOT\\Microsoft\\Windows\\DeviceGuard"),
        NULL, NULL, 0, 0, 0, 0, &svc);

    CoSetProxyBlanket(svc, RPC_C_AUTHN_WINNT, RPC_C_AUTHZ_NONE, NULL,
                      RPC_C_AUTHN_LEVEL_CALL, RPC_C_IMP_LEVEL_IMPERSONATE,
                      NULL, EOAC_NONE);

    // Query VBS state
    IEnumWbemClassObject* en = NULL;
    svc->ExecQuery(
        bstr_t("WQL"),
        bstr_t("SELECT * FROM Win32_DeviceGuard"),
        WBEM_FLAG_FORWARD_ONLY | WBEM_FLAG_RETURN_IMMEDIATELY,
        NULL, &en);

    IWbemClassObject* obj = NULL;
    ULONG ret = 0;
    if (en && en->Next(WBEM_INFINITE, 1, &obj, &ret) == S_OK && ret) {
        VARIANT v;
        obj->Get(L"VirtualizationBasedSecurityStatus", 0, &v, 0, 0);
        wprintf(L"\nVBS status (0=off,1=cfg,2=running): %d\n", v.intVal);
        VariantClear(&v);

        obj->Get(L"SecurityServicesRunning", 0, &v, 0, 0);
        wprintf(L"SecurityServicesRunning array tag: 0x%04x\n", v.vt);
        VariantClear(&v);
        obj->Release();
    }

    if (en) en->Release();
    if (svc) svc->Release();
    if (loc) loc->Release();
    CoUninitialize();
    return 0;
}
```

### C++ — NtQuerySystemInformation

```cpp
// Requires SeDebugPrivilege to be ENABLED (not just present)
SYSTEM_VBS_INFORMATION info;
NtQuerySystemInformation(SystemVbsInformation, &info, sizeof(info), NULL);
// info.VbsRunning, info.HvciRunning, info.CredentialGuardRunning
```

**Pitfall**: `SeDebugPrivilege` must be enabled via `AdjustTokenPrivileges`, not just present in the token. Many scripts silently fail because they assume admin = enabled.

---

## Enumerating VBS Enclaves

```cpp
// cl /EHsc /W4 08b_enum_enclaves.cpp psapi.lib advapi32.lib
#include <windows.h>
#include <psapi.h>
#include <tlhelp32.h>
#include <cstdio>

#ifndef LIST_MODULES_ENCLAVE
#define LIST_MODULES_ENCLAVE 0x04
#endif

static void Inspect(DWORD pid, const wchar_t* name) {
    HANDLE p = OpenProcess(
        PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, pid);
    if (!p) return;

    HMODULE mods[256];
    DWORD needed = 0;
    if (EnumProcessModulesEx(p, mods, sizeof(mods), &needed,
                             LIST_MODULES_ENCLAVE)) {
        DWORD count = needed / sizeof(HMODULE);
        if (count > 0) {
            wprintf(L"  PID %-6lu  %-32ls  enclaves=%lu\n",
                    pid, name, count);
            for (DWORD i = 0; i < count && i < 16; ++i) {
                wchar_t modName[MAX_PATH] = {};
                GetModuleFileNameExW(p, mods[i], modName, MAX_PATH);
                wprintf(L"     [%lu] %p  %ls\n", i, mods[i], modName);
            }
        }
    }
    CloseHandle(p);
}

int wmain(void) {
    wprintf(L"VBS-enclave hosting processes:\n");
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 1;

    PROCESSENTRY32W pe = { sizeof(pe) };
    if (Process32FirstW(snap, &pe)) {
        do { Inspect(pe.th32ProcessID, pe.szExeFile); }
        while (Process32NextW(snap, &pe));
    }
    CloseHandle(snap);
    return 0;
}
```

On a stock Windows 11 host, output is typically empty — confirming the narrow VBS Enclave surface. Unexpected enclave consumers in unknown processes warrant investigation.

---

## WinDbg Commands for VBS Inspection

```
0: kd> dx -r1 nt!HvlpVsmBootSpecificData     ; VBS boot configuration
0: kd> dq nt!IumpVtlBitmap L1                 ; IUM VTL bitmap
0: kd> dx -r1 nt!HvlpVsmIum                   ; IUM state data
0: kd> !pcr                                    ; some fields differ with VBS
0: kd> bp nt!SkmiCommitPages                   ; break on HVCI approval request
0: kd> bp nt!HvlInvokeHypercall               ; break on any hypercall
0: kd> !process 0 0 vmsp.exe                   ; vmsp visible but memory opaque
0: kd> .readmem <addr> L100                    ; ReadProcessMemory on vmsp returns garbage
```

**Cannot debug Secure Kernel from VTL 0** — requires a separate debug VM exporting "Secure Kernel debugger" (non-trivial setup) or Microsoft internal builds.

---

## Performance Impact

| Factor | Impact |
|---|---|
| HVCI | ~5-15% overhead on JIT workloads (.NET, Java) |
| Hyper-V always loaded | Small but constant overhead |
| IPI shootdowns | More expensive due to extra VTL checks |
| Desktop workloads | Mostly invisible |
| Gaming | Some users disable for performance |

Microsoft ships HVCI on by default for new installs starting Win 11 22H2+.

---

## Security Implications

### For Attackers

- **HVCI kills BYOVD** for kernel rootkits using ROP/code injection — cannot make pages executable without VTL 1 approval
- **CG kills Mimikatz** `sekurlsa::logonPasswords` against fresh credentials
- **Bypass strategies**:
  - Find vulnerability in Secure Kernel itself (rare — CVE-2017-0162)
  - Find hypercall vulnerability that breaks isolation (Saar Amar's Recon talks)
  - Target apps that don't use VBS (custom in-house applications)
  - Use old signed drivers with revoked certificates (pre-HVCI cert checks)

### For Defenders

- Always enable HVCI + Credential Guard on managed endpoints
- Combine with WDAC (Windows Defender Application Control) for app whitelisting
- Require Pluton or TPM 2.0 for attestation
- Audit Event Viewer for HVCI/CI events 3033, 3077 (driver load failures)
- Check BCD for `disable_dynamic_code` which silently disables HVCI enforcement

---

## Version History

| Release | VBS Change |
|---|---|
| Win 10 1507 | First public VBS; HVCI and CG optional |
| Win 10 1607 | Device Guard brought VBS mainstream |
| Win 10 1703 | LsaIso.exe matured; second-factor key isolation |
| Win 10 1709 | CreateEnclave API for third-party VBS enclaves |
| Win 10 1809 | IUM formalized; trustlet cert program opened to select third parties |
| Win 11 21H2 | HVCI enabled by default on supported hardware |
| Win 11 22H2 | HVCI default for all clean installs; Smart App Control relies on VBS |
| Win 11 23H2 | VBS Enclaves API stabilized; Pluton attestation integrates with VTL 1 |
| Win 11 24H2 | New SkVerifyImageHash path with TPM-bound caches; faster cold-boot HVCI |
| Server 2022 | VBS opt-in; CG opt-in |
| Server 2025 | HVCI default on; trustlet support for hyperscale |

**Gotcha**: HVCI "default on" in 22H2+ applies only to **clean installs** on supported hardware. In-place upgrades do not flip the setting.

---

## Common Pitfalls

1. **`SystemVbsInformation` requires `SeDebugPrivilege` to be _enabled_**, not just present. Must call `AdjustTokenPrivileges` first.

2. **HVCI compatibility mode silently degrades** — failing drivers are unloaded without obvious user-facing indication. Check Event Viewer events 3033, 3077.

3. **`CreateEnclave` requires manifest `<enclaveConfiguration>`** — without it, returns `ERROR_NOT_SUPPORTED` (misleading error on VBS-capable hardware).

4. **VBS Enclaves cannot make syscalls** — no ntdll64.dll access. Communication only via `CallEnclave`/`RaiseEnclaveException`. Enclave code calling `printf`/`malloc` will crash.

5. **Disabling Hyper-V also disables VBS** — hvix64.exe/hvax64.exe must remain loaded for VTL 1 to exist.

6. **`MmAllocatePagesForMdlEx` may return HVCI-incompatible memory** — drivers building JIT regions must use `MmAllocateNodePagesForMdlEx` with correct cache flags.

7. **BCD `disable_dynamic_code` silently reverts to legacy `nt!CiValidateImageHeader`** — advertises HVCI but does not enforce it. Always audit BCD.

---

## Quick Revision Summary

- **VBS** = Hyper-V creates isolated VTL 1 that VTL 0 (even ring 0) cannot access
- **SLAT** (EPT/NPT) is the hardware mechanism enforcing VTL memory isolation
- **HVCI** = page-table changes in VTL 0 must be approved by Secure Kernel in VTL 1
- **Credential Guard** = credentials in LsaIso.exe (VTL 1), LSASS sees only encrypted blobs
- **Trustlets** = IUM apps in VTL 1 with minimal API surface, no syscalls
- **VBS Enclaves** = third-party enclave API via CreateEnclave (Win 10 1709+)
- **Communication** = HvCallVtlCall (0x0011) / HvCallVtlReturn (0x0012) via vmcall/vmmcall
- **Critical function**: `sk!SkmiVerifyMapping` — the HVCI enforcement point
- **Offensive impact**: BYOVD and Mimikatz credential dump both defeated by VBS
