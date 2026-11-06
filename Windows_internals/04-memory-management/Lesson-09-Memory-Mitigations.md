# Lesson 09 — Memory Mitigations (DEP, ASLR, CFG, CET, ACG, CIG, XFG)

> Module 4 — Memory Management | Windows Internals Deep-Dive
> Covers all major Windows memory mitigations, how they're enabled, EPROCESS flag layout, hardware vs software enforcement, and known bypasses.

---

## 1. DEP — Data Execution Prevention

**Quick**: Marks data pages NX via PTE bit 63. Executing non-executable memory → `STATUS_ACCESS_VIOLATION`. Bypass: ROP chains.

**Deep Dive**:

DEP uses the Intel/AMD **NX (No-Execute) bit** — PTE bit 63. When set, the CPU refuses to execute instructions from that page.

**Hardware**: Intel NX, AMD NX/XD bit — enforced by CPU MMU.

**System policy** (set via `bcdedit`):

| Policy | Description |
|--------|-------------|
| `AlwaysOn` | All processes enforced |
| `OptIn` | Only opted-in processes (default client SKU) |
| `OptOut` | All except opted-out (default server SKU) |
| `AlwaysOff` | No DEP enforcement |

```
bcdedit /set nx AlwaysOn
```

**Per-process**: `SetProcessDEPPolicy(PROCESS_DEP_ENABLE)`.

**Bypass**: **ROP (Return-Oriented Programming)** — chains small sequences of existing executable bytes (gadgets ending in `RET`) to build arbitrary computation from already-executable code. DEP alone doesn't prevent ROP because gadgets live in legitimate `.text` sections.

```
0: kd> !pte <stack_addr>         // check NX bit on stack page
```

---

## 2. ASLR — Address Space Layout Randomization

**Quick**: Randomizes image base, stack base, heap base, kernel base. 14–19 bits user, 24+ bits with HEASLR. Bypass: information disclosure → leak an address.

**Deep Dive**:

ASLR randomizes at process creation:

| Component | Entropy (bits) |
|-----------|----------------|
| Image base (`IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE`) | 14–19 user / lower kernel |
| Stack base | 14+ |
| Heap base | 8–14 |
| Kernel base (kASLR — Win 10+) | ~20 |

**HEASLR (High-Entropy ASLR)** on x64: **24+ bits** of entropy. Enabled via `IMAGE_DLLCHARACTERISTICS_HIGH_ENTROPY_VA` PE flag.

**Bypass class**: Information disclosure — leak a single pointer → derive module base → use known offsets.

```
0: kd> lm m nt               // kernel base address (randomized each boot)
0: kd> ? nt                   // show current kernel base
```

---

## 3. CFG — Control Flow Guard (Win 8.1+)

**Quick**: Compiler-aided mitigation. Indirect call sites check a bitmap of valid call destinations (function entry points). Invalid target → `__fastfail` crash.

**Deep Dive**:

CFG requires **compiler support** (`/guard:cf` in MSVC). The compiler instruments every indirect call with a validation check against a system-wide bitmap.

```c
// Runtime opt-in — bitmap already loaded if /guard:cf compiled
SetProcessMitigationPolicy(ProcessControlFlowGuardPolicy, &p, sizeof(p));
```

**Bypasses**:
- "Forwarder" function pointer that's CFG-valid → call into middle
- ROP that doesn't use indirect calls (pure `RET`-based chains)

```
0: kd> dps poi(ntdll!LdrSystemDllInitBlock+0x88)  // CFG bitmap base
```

---

## 4. CET — Control-flow Enforcement Technology (Win 11, Intel 11th gen+)

**Quick**: Hardware mitigation: Shadow Stack validates return addresses on `RET`; IBT requires `ENDBR64` at indirect targets. Mitigates ROP and JOP. Stronger than CFG (hardware-enforced).

**Deep Dive**:

Two hardware components:

**Shadow Stack (SS)**:
- Separate kernel-allocated memory region per thread, `PTE.SS=1`
- Only `CALL`/`RET`/`INT*` can write via shadow-stack pointer (SSP)
- `CALL` pushes return address to both data stack and shadow stack
- `RET` pops both — mismatch → `#CP` (Control-Protection exception, vector 21)
- ROP gadgets that corrupt data stack return addresses caught immediately

**Indirect Branch Tracking (IBT)**:
- Every indirect target must begin with `ENDBR64` (or `ENDBR32`)
- `CALL [rax]` or `JMP [rax]` to non-`ENDBR` target → `#CP`
- Compiler emits `ENDBR64` at every function entry with `/cetcompat`

**Hardware**: Intel TigerLake+ (11th gen) / AMD Zen 3+. Windows 11 enables shadow stack for user-mode by default for EXEs with `IMAGE_DLLCHARACTERISTICS_EX_CET_COMPAT`. Kernel CET (ring 0) opt-in on HVCI-enabled Win 11 22H2+.

---

## 5. ACG — Arbitrary Code Guard

**Quick**: Process opts in to prohibit dynamic code generation. `VirtualAlloc(PAGE_EXECUTE_*)` and `VirtualProtect` to add execute → fail with `STATUS_DYNAMIC_CODE_BLOCKED`. Only signed image-backed memory can be executable.

**Deep Dive**:

```c
// Enable ACG — one-way, cannot disable
PROCESS_MITIGATION_DYNAMIC_CODE_POLICY p = { 0 };
p.ProhibitDynamicCode = 1;                          // block PAGE_EXECUTE_* except signed images
SetProcessMitigationPolicy(ProcessDynamicCodePolicy, &p, sizeof(p));
```

ACG enforcement lives inside `NtAllocateVirtualMemory` and `NtProtectVirtualMemory`. Both check `EPROCESS.MitigationFlags.ProhibitDynamicCode` (bit 8); if set, any `PAGE_EXECUTE_*` request returns `STATUS_DYNAMIC_CODE_BLOCKED` unless the VAD is already backed by a signed image (`_MMVAD.u.VadFlags.VadType == VadImageMap`). The check is VAD-level — even a process with a writable view of executable memory cannot upgrade to RWX later because the VAD records the original type.

Once ACG is enabled the bit is **sticky** — `SetProcessMitigationPolicy` with `ProhibitDynamicCode=0` returns `STATUS_ACCESS_DENIED`. This one-way property is the same "mitigation lock" used by `ProcessSignaturePolicy`, `ProcessExtensionPolicy` — implemented by `PspApplyMitigationOptions` clamping the bitmap on every set.

Used by Edge sandbox, Office.

---

## 6. CIG — Code Integrity Guard

**Quick**: Only allow loading Microsoft-signed binaries in this process. Any non-MS DLL → `LoadLibrary` fails. Excellent against DLL injection from non-MS code.

**Deep Dive**:

```c
// Enable CIG — Microsoft-signed only
PROCESS_MITIGATION_BINARY_SIGNATURE_POLICY p = { 0 };
p.MicrosoftSignedOnly = 1;                          // only MS binaries
SetProcessMitigationPolicy(ProcessSignaturePolicy, &p, sizeof(p));
```

CIG gates `LoadLibrary` via `LdrpFindOrMapDll` → `LdrpCheckBinaryMicrosoftSigned`. Non-MS DLL → `STATUS_INVALID_IMAGE_HASH` → `ERROR_INVALID_IMAGE_HASH` (`0xC0000428`).

---

## 7. XFG — eXtended Flow Guard (Win 11+)

**Quick**: CFG with type signatures — indirect calls check both target validity AND type hash. Mitigates type confusion. Currently default only for system DLLs; application code opts in via `/guard:xfg`.

**Deep Dive**:

XFG encodes a **type hash** in the high bits of every function pointer. The indirect-call check compares call-site's expected hash against target's hash. XFG bitmap is **16x larger** than CFG (8 bytes per function rather than 1 bit per 16 bytes). Defeats CFG-bitmap-reuse attacks where attacker calls a different valid function with mismatching signature — type hashes don't match.

Currently enabled by default only for system DLLs (`ntdll.dll`, `kernelbase.dll`); application code opts in via `/guard:xfg`.

---

## 8. Other Mitigations

**Quick**: Windows provides a comprehensive set of additional mitigations beyond the Big Seven, all accessible via `SetProcessMitigationPolicy`.

| Mitigation | Function |
|------------|----------|
| `HEAP_TERMINATE_ON_CORRUPTION` | Crash on heap corruption (default since Vista) |
| Bottom-Up ASLR | Randomize EXE+DLL bottom-up |
| High-Entropy ASLR | 24-bit entropy |
| Disable DLL Loading from Remote Image | Block UNC path loads |
| Block Untrusted Fonts | Block via `win32k.sys` |
| Win32k Filter | Block syscalls into `win32k` |
| Disable Extension Points | Block `AppInit_DLLs`, IFEO debugger, etc. |
| No Child Process Creation | `PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY` |
| Pointer Authentication (ARM64) | Hardware sign pointers |
| CET Shadow Stack | Hardware return address validation |

All accessible via `SetProcessMitigationPolicy`.

---

## 9. Per-Process at Create

**Quick**: `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` in `PROC_THREAD_ATTRIBUTE_LIST` sets mitigations at process creation time — before any code runs.

**Deep Dive**:

```c
// Set mitigations at process creation via attribute list
DWORD64 policy = PROCESS_CREATION_MITIGATION_POLICY_DEP_ENABLE                           // DEP on
               | PROCESS_CREATION_MITIGATION_POLICY_ASLR_FORCE_RELOCATE_IMAGES_ALWAYS_ON  // force ASLR relocation
               | PROCESS_CREATION_MITIGATION_POLICY_CONTROL_FLOW_GUARD_ALWAYS_ON;         // CFG mandatory
UpdateProcThreadAttribute(attrs, 0,
    PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY,    // attribute key
    &policy, sizeof(policy),                    // 64-bit policy bitmap
    NULL, NULL);                                // reserved
```

This is the strongest way to set mitigations — active before `main()` runs. Edge, Office, and WDAC-managed processes use this path.

---

## 10. Process-Wide Post-Spawn

**Quick**: `SetProcessMitigationPolicy` enables mitigations after process start. Once enabled, can typically NOT be disabled (mitigation lock).

**Deep Dive**:

```c
// Post-spawn mitigation — also one-way
PROCESS_MITIGATION_BINARY_SIGNATURE_POLICY p = {0};
p.MicrosoftSignedOnly = 1;                          // MS-signed DLLs only
SetProcessMitigationPolicy(ProcessSignaturePolicy, &p, sizeof(p));
```

Once enabled, any `SetProcessMitigationPolicy` that tries to clear an existing bit returns `STATUS_ACCESS_DENIED`. Implemented by `PspApplyMitigationOptions` clamping the bitmap on every set.

---

## 11. Inspecting Mitigations

**Quick**: `Get-ProcessMitigation` PowerShell cmdlet reads per-process state. EMET (Enhanced Mitigation Experience Toolkit) was the legacy tool — replaced by built-in Windows Defender Exploit Guard.

**Deep Dive**:

```powershell
PS> Get-ProcessMitigation -Name notepad
DEP                          : ON
ASLR HE                      : ON
ASLR Bottom-Up               : ON
CFG                          : ON
SignaturePolicy MicrosoftOnly : OFF
DynamicCode ProhibitDynamic  : OFF
...
```

EMET was the legacy admin tool — fully replaced by built-in **Windows Defender Exploit Guard** in Win 10 1709+. Under the hood, `Get-ProcessMitigation` calls `NtQueryInformationProcess` with `ProcessMitigationPolicy` (info class 52).

---

## 12. Summary Table

**Quick**: Quick reference of all major mitigations, Windows version, bypass class, and what they protect against.

| Mitigation | Win Ver | Bypass class | Effective vs |
|------------|---------|--------------|-------------|
| DEP | XP SP2 | ROP | shellcode injection |
| ASLR | Vista | info-leak | known-address exploit |
| CFG | 8.1 | type-confusion / valid forwards | ROP w/ indirect calls |
| CET | 11 | none for ROP (shadow stack) | ROP / JOP |
| ACG | 10 | preexisting executable code | shellcode |
| CIG | 10 | none — must use signed | DLL injection |
| XFG | 11 | very limited | type confusion |

---

## 13. Code — `mitigations.cpp`

**Quick**: Enables ASLR + ACG process-wide, proves ACG blocks `VirtualAlloc(PAGE_EXECUTE_READWRITE)` with `ERROR_DYNAMIC_CODE_BLOCKED` (0x665). ASLR readback confirms the policy took.

**Deep Dive**:

```cpp
// cl /W4 /EHsc mitigations.cpp
#include <windows.h>
#include <stdio.h>

int main(void) {
    // --- ASLR: bottom-up + force-relocate + high-entropy ---
    PROCESS_MITIGATION_ASLR_POLICY aslr = { 0 };
    aslr.EnableBottomUpRandomization = 1;      // randomize bottom-up allocations
    aslr.EnableForceRelocateImages   = 1;      // force relocate even non-DYNAMIC_BASE images
    aslr.EnableHighEntropy           = 1;      // 24+ bits entropy on x64
    if (!SetProcessMitigationPolicy(ProcessASLRPolicy, &aslr, sizeof(aslr))) {
        printf("ASLR policy: %lu\n", GetLastError());  // may fail if already set
    }

    // --- ACG: prohibit dynamic code (one-way, cannot undo) ---
    PROCESS_MITIGATION_DYNAMIC_CODE_POLICY acg = { 0 };
    acg.ProhibitDynamicCode = 1;               // block all PAGE_EXECUTE_* except signed images
    if (!SetProcessMitigationPolicy(ProcessDynamicCodePolicy,
                                    &acg, sizeof(acg))) {
        printf("ACG policy: %lu\n", GetLastError());
        return 1;
    }
    printf("ACG enabled (one-way)\n");

    // --- Read back ASLR to prove it took ---
    PROCESS_MITIGATION_ASLR_POLICY back = { 0 };
    GetProcessMitigationPolicy(GetCurrentProcess(),
                               ProcessASLRPolicy, &back, sizeof(back));
    printf("ASLR readback: bottomUp=%u forceReloc=%u highEntropy=%u\n",
           back.EnableBottomUpRandomization,    // should be 1
           back.EnableForceRelocateImages,      // should be 1
           back.EnableHighEntropy);             // should be 1

    // --- Attempt executable allocation — ACG should block ---
    PVOID p = VirtualAlloc(NULL, 0x1000, MEM_RESERVE | MEM_COMMIT,
                           PAGE_EXECUTE_READWRITE);     // RWX request
    if (!p) {
        printf("VirtualAlloc PAGE_EXECUTE_READWRITE blocked: err=%lu\n",
               GetLastError());                          // 0x665 = ERROR_DYNAMIC_CODE_BLOCKED
    } else {
        printf("UNEXPECTED: got executable region at %p\n", p);  // should not reach here
        VirtualFree(p, 0, MEM_RELEASE);
    }
    return 0;
}
```

**Important**: `VirtualAlloc` before `SetProcessMitigationPolicy` succeeds — ACG is enforced at allocation time, not retroactively. Existing RWX regions are not revoked. This is why hardened processes set ACG as the very first thing after entry-point.

EDRs distinguish ACG denials (`ERROR_DYNAMIC_CODE_BLOCKED` = `0x665`) from generic `STATUS_INVALID_PAGE_PROTECTION` — the error code is the IOC.

---

## 14. EPROCESS.MitigationFlags Bit Layout

**Quick**: 32-bit bitfield on `EPROCESS` (Win 10+) encoding all major mitigations. Set-only via `PspApplyMitigationOptions` — bits can never be cleared.

**Deep Dive**:

```
EPROCESS.MitigationFlags          // 32-bit bit-field on Win 10+
  bit  0  ControlFlowGuardEnabled
  bit  1  ControlFlowGuardExportSuppressionEnabled
  bit  2  ControlFlowGuardStrict
  bit  3  DisallowStrippedImages
  bit  4  ForceRelocateImages
  bit  5  HighEntropyASLREnabled
  bit  6  StackRandomizationDisabled
  bit  7  ExtensionPointDisable
  bit  8  DisableDynamicCode
  bit  9  DisableDynamicCodeAllowOptOut
  bit 10  DisableDynamicCodeAllowRemoteDowngrade
  bit 11  AuditDisableDynamicCode
  bit 12  DisallowWin32kSystemCalls
  bit 13  AuditDisallowWin32kSystemCalls
  bit 14  EnableFilteredWin32kAPIs
  bit 15  AuditFilteredWin32kAPIs
  bit 16  DisableNonSystemFonts
  bit 17  AuditNonSystemFontLoading
  bit 18  PreferSystem32Images
  bit 19  ProhibitRemoteImageMap
  bit 20  AuditProhibitRemoteImageMap
  bit 21  ProhibitLowILImageMap
  bit 22  AuditProhibitLowILImageMap
  bit 23  SignatureMitigationOptIn
  bit 24  AuditBlockNonMicrosoftBinaries
  bit 25  AuditBlockNonMicrosoftBinariesAllowStore
  bit 26  LoaderIntegrityContinuityEnabled
  bit 27  AuditLoaderIntegrityContinuity
  bit 28  EnableModuleTamperingProtection
  bit 29  EnableModuleTamperingProtectionNoInherit
  bit 30  RestrictIndirectBranchPrediction
  bit 31  IsolateSecurityDomain
```

All bits are **set-only** — `PspApplyMitigationOptions` clamps on every `SetProcessMitigationPolicy` call. Any attempt to clear an existing bit is silently ignored or returns `STATUS_ACCESS_DENIED`.

The dispatching code reads these bits via macros like `PSP_MITIGATION_OPTION_GET` and feeds them into:
- `NtAllocateVirtualMemory` (ACG check)
- `NtProtectVirtualMemory` (ACG check)
- `NtCreateThread*` (Win32k filter, indirect branch hardening)
- Loader (CIG, font block, ProhibitLowIL)
- Indirect-call dispatcher in user-mode (CFG bitmap lookup)
- `IRET` path (CET shadow stack mismatch trap)

```
0: kd> dt nt!_EPROCESS <addr> MitigationFlags
```

---

## 15. EPROCESS.MitigationFlags2

**Quick**: Second 32-bit bitfield for newer mitigations — CET, export address filter, ROP auditing, speculation control, redirection trust.

**Deep Dive**:

```
EPROCESS.MitigationFlags2         // second 32-bit word
  bit  0  EnableExportAddressFilter
  bit  1  AuditEnableExportAddressFilter
  bit  2  EnableExportAddressFilterPlus
  bit  3  AuditEnableExportAddressFilterPlus
  bit  4  EnableRopStackPivot
  bit  5  AuditEnableRopStackPivot
  bit  6  EnableRopCallerCheck
  bit  7  AuditEnableRopCallerCheck
  bit  8  EnableRopSimExec
  bit  9  AuditEnableRopSimExec
  bit 10  EnableImportAddressFilter
  bit 11  AuditEnableImportAddressFilter
  bit 12  DisablePageCombine
  bit 13  SpeculativeStoreBypassDisable
  bit 14  CetUserShadowStacks               // shadow stack on
  bit 15  AuditCetUserShadowStacks
  bit 16  AuditCetUserShadowStacksLogged
  bit 17  UserCetSetContextIpValidation
  bit 18  AuditUserCetSetContextIpValidation
  bit 19  CetUserShadowStacksStrictMode
  bit 20  BlockNonCetBinaries
  bit 21  AuditBlockNonCetBinaries
  bit 22  CetDynamicApisOutOfProcOnly
  bit 23  RedirectionTrustPolicy
  bit 24  AuditRedirectionTrust
```

```
0: kd> dt nt!_EPROCESS <addr> MitigationFlags2
```

---

## 16. CET — Shadow Stack Details

**Quick**: Per-thread shadow stack (`PTE.SS=1`). `CALL` pushes to both stacks, `RET` validates. Mismatch → `#CP` (vector 21). IBT requires `ENDBR64` at indirect targets.

**Deep Dive**:

**Shadow Stack (SS)**:
- Kernel-allocated per-thread memory region, `PTE.SS=1`
- Only `CALL`/`RET`/`INT*` can write via shadow-stack pointer (SSP)
- On `CALL`: CPU pushes return address to **both** data stack and shadow stack
- On `RET`: CPU pops both — mismatch → `#CP` (Control-Protection exception, vector 21)
- ROP gadgets that don't preserve the shadow stack get caught immediately

**Indirect Branch Tracking (IBT)**:
- Every indirect target must begin with `ENDBR64`/`ENDBR32`
- `CALL [rax]` or `JMP [rax]` to non-`ENDBR` target → `#CP`
- Compiler emits `ENDBR64` at every function entry when `/cetcompat` is set

Windows 11 enables shadow stack for user-mode by default for EXEs with `IMAGE_DLLCHARACTERISTICS_EX_CET_COMPAT`. Kernel CET (ring 0) is opt-in for HVCI-enabled systems on Win 11 22H2+.

```c
// Enable CET shadow stack + audit + SetContext IP validation
PROCESS_MITIGATION_USER_SHADOW_STACK_POLICY p = { 0 };
p.EnableUserShadowStack = 1;            // enable shadow stack
p.AuditUserShadowStack  = 1;           // log violations without killing
p.SetContextIpValidation= 1;           // SetThreadContext'd RIPs must be in CET-valid regions
SetProcessMitigationPolicy(ProcessUserShadowStackPolicy, &p, sizeof(p));
```

---

## 17. CFG — Bitmap Mechanics

**Quick**: System-wide bitmap at `MmCfgBitmap` — 1 bit per 16 bytes of executable code. `__guard_check_icall_fptr` → `ntdll!LdrpValidateUserCallTarget` validates every indirect call.

**Deep Dive**:

```
_GUARD_CFG_DATA                  // per-process CFG state
+0x00  GuardFlags        : ULONG
+0x04  Bitmap            : PVOID  // pointer into MmCfgBitmap region
+0x08  BitmapSize        : SIZE_T
```

Guard check (inserted by compiler at every indirect call):

```
__guard_check_icall_fptr(target)
  → ntdll!LdrpValidateUserCallTarget
      ├─ bit = MmCfgBitmap[(target - regionBase) / 0x10]   // 1 bit per 16 bytes
      ├─ if bit == 1: return (valid target)                 // function entry point
      └─ else:        __fastfail(FAST_FAIL_GUARD_ICALL_CHECK_FAILURE)  // terminate
```

- Bitmap is **shared system-wide** (read-only mapping from a section)
- One bit per 16 bytes of code (functions must be 16-byte aligned for CFG)
- Loader updates bitmap on `LoadLibrary` via `LdrpUpdateCfgBitmap`
- Indirect calls that bypass the check (JIT'd code, function pointers cast through inline asm) succeed but produce IOC

---

## 18. ACG — VAD-Level Enforcement

**Quick**: Enforced in `MiCreateVad` and `MiProtectVad` — only `VadImageMap` (signed image section) can have execute permission when ACG is on.

**Deep Dive**:

```c
// Pseudo-implementation of ACG enforcement in the memory manager
NTSTATUS MiCreateVad(EPROCESS proc, ULONG_PTR base, SIZE_T size,
                    ULONG protection) {
    if (proc->MitigationFlags.DisableDynamicCode &&             // ACG enabled?
        (protection & MM_PROTECT_EXECUTE_MASK) &&               // requesting execute?
        !is_signed_image_backed(base, size)) {                  // not from signed image?
        return STATUS_DYNAMIC_CODE_BLOCKED;                     // DENY
    }
    // ... create the VAD ...
}

NTSTATUS MiProtectVad(MMVAD* vad, ULONG_PTR start, SIZE_T size,
                      ULONG newProt, ULONG* oldProt) {
    if (proc->MitigationFlags.DisableDynamicCode &&             // ACG enabled?
        (newProt & MM_PROTECT_EXECUTE_MASK) &&                  // upgrading to execute?
        vad->u.VadFlags.VadType != VadImageMap) {               // not image-backed?
        return STATUS_DYNAMIC_CODE_BLOCKED;                     // DENY
    }
    // ... rewrite PTEs ...
}
```

The check is on the **VAD type** — only `VadImageMap` (section loaded via `LdrLoadDll` from a signed file) is permitted to host executable bytes. ACG is the strongest anti-injection mitigation: even with kernel arbitrary write, attacker cannot create a new executable VAD in an ACG'd process without forging an image VAD, which requires bypassing `MiCreateImageFileMap`'s signing check.

---

## 19. CIG — Signing Levels

**Quick**: CIG gates `LoadLibrary` on signing level. 5 levels from unrestricted to custom WDAC policy. Check at `LdrpFindOrMapDll` → `LdrpCheckBinaryMicrosoftSigned`.

**Deep Dive**:

| Level | Allowed signers |
|-------|-----------------|
| 0 | Any (no restriction) |
| 1 | Microsoft + Store |
| 2 | Microsoft only |
| 3 | Microsoft + Store + Windows Driver Catalog |
| 4 | Custom (set via WDAC policy) |

Check flow: `LdrpFindOrMapDll` → `LdrpCheckBinaryMicrosoftSigned` → `NtCreateSection(SEC_IMAGE)` → inspect `_SECTION_IMAGE_INFORMATION.ImageContainsCode` and signing metadata. Non-MS DLL → `STATUS_INVALID_IMAGE_HASH` → `ERROR_INVALID_IMAGE_HASH` (`0xC0000428`).

```c
// CIG with specific signing options
PROCESS_MITIGATION_BINARY_SIGNATURE_POLICY p = { 0 };
p.MicrosoftSignedOnly = 1;                // MS binaries only
p.StoreSignedOnly     = 0;                // exclude store apps
p.MitigationOptIn     = 1;                // explicit opt-in
SetProcessMitigationPolicy(ProcessSignaturePolicy, &p, sizeof(p));
```

Edge's web content process is the canonical CIG user. Office uses a weaker variant — `AllowStoreSigned` — to permit shell-extension load.

---

## 20. XFG — Type-Tagged CFG Details (Win 11)

**Quick**: 16x larger bitmap storing 8 bytes per function (type hash). Indirect-call check validates both target address and type signature hash. Defeats CFG-bitmap-reuse attacks.

**Deep Dive**:

```
// XFG dispatch pseudo-code
Call site:   mov rax, [Target]
             call __guard_xfg_dispatch_icall_fptr    // hash of call signature in rax
                ├─ extract target VA = rax & 0x0000FFFFFFFFFFFF   // low 48 bits = address
                ├─ extract type hash = rax >> 48                  // high 16 bits = type
                ├─ if MmXfgBitmap[target].hash == type hash → continue  // type match
                └─ else → __fastfail(FAST_FAIL_GUARD_ICALL_CHECK_FAILURE)  // crash
```

- Bitmap is **16x larger** than CFG (8 bytes per function rather than 1 bit per 16 bytes)
- Populated by compiler at link time with `/guard:xfg`
- Currently enabled by default only for system DLLs (`ntdll.dll`, `kernelbase.dll`)
- Application code opts in via `/guard:xfg`

---

## 21. Worked Example — Full Hardening Template (`hardened.cpp`)

**Quick**: Maximum-mitigation process startup — ASLR, CFG, ACG, CIG, CET, no-child-process, remote-image-block, extension-point-disable. Roughly what Edge's renderer uses.

**Deep Dive**:

```cpp
// cl /W4 /EHsc /guard:cf /guard:xfg hardened.cpp
#include <windows.h>
#include <processthreadsapi.h>

int main(void) {
    // 1. ASLR — full randomization + high entropy
    PROCESS_MITIGATION_ASLR_POLICY aslr = { 0 };
    aslr.EnableBottomUpRandomization = 1;      // randomize bottom-up
    aslr.EnableForceRelocateImages   = 1;      // force relocate ALL images
    aslr.EnableHighEntropy           = 1;      // 24+ bits on x64
    aslr.DisallowStrippedImages      = 1;      // reject images without relocs
    SetProcessMitigationPolicy(ProcessASLRPolicy, &aslr, sizeof(aslr));

    // 2. CFG — requires /guard:cf at compile time
    PROCESS_MITIGATION_CONTROL_FLOW_GUARD_POLICY cfg = { 0 };
    cfg.EnableControlFlowGuard          = 1;   // enable CFG bitmap checks
    cfg.EnableExportSuppression         = 1;   // suppress exported function targets
    cfg.StrictMode                      = 1;   // strict validation
    SetProcessMitigationPolicy(ProcessControlFlowGuardPolicy, &cfg, sizeof(cfg));

    // 3. ACG — no dynamic code generation (one-way, sticky)
    PROCESS_MITIGATION_DYNAMIC_CODE_POLICY acg = { 0 };
    acg.ProhibitDynamicCode          = 1;      // block PAGE_EXECUTE_*
    acg.AllowThreadOptOut            = 0;      // no per-thread exceptions
    acg.AllowRemoteDowngrade         = 0;      // no remote disable
    SetProcessMitigationPolicy(ProcessDynamicCodePolicy, &acg, sizeof(acg));

    // 4. CIG — Microsoft-signed only
    PROCESS_MITIGATION_BINARY_SIGNATURE_POLICY cig = { 0 };
    cig.MicrosoftSignedOnly = 1;               // only MS DLLs
    cig.MitigationOptIn     = 1;               // explicit opt-in
    SetProcessMitigationPolicy(ProcessSignaturePolicy, &cig, sizeof(cig));

    // 5. CET shadow stack
    PROCESS_MITIGATION_USER_SHADOW_STACK_POLICY cet = { 0 };
    cet.EnableUserShadowStack      = 1;        // hardware shadow stack
    cet.SetContextIpValidation     = 1;        // validate SetThreadContext RIP
    cet.BlockNonCetBinaries        = 1;        // refuse non-CET DLLs
    SetProcessMitigationPolicy(ProcessUserShadowStackPolicy, &cet, sizeof(cet));

    // 6. No child process creation
    PROCESS_MITIGATION_CHILD_PROCESS_POLICY child = { 0 };
    child.NoChildProcessCreation = 1;          // prevent spawning children
    SetProcessMitigationPolicy(ProcessChildProcessPolicy, &child, sizeof(child));

    // 7. Block remote image + prefer System32
    PROCESS_MITIGATION_IMAGE_LOAD_POLICY img = { 0 };
    img.NoRemoteImages        = 1;             // block UNC DLL loads
    img.NoLowMandatoryLabelImages = 1;         // block low-IL images
    img.PreferSystem32Images  = 1;             // System32 search first
    SetProcessMitigationPolicy(ProcessImageLoadPolicy, &img, sizeof(img));

    // 8. Disable extension points (AppInit_DLLs, IFEO, etc.)
    PROCESS_MITIGATION_EXTENSION_POINT_DISABLE_POLICY xp = { 0 };
    xp.DisableExtensionPoints = 1;             // block all extension injection
    SetProcessMitigationPolicy(ProcessExtensionPointDisablePolicy,
                               &xp, sizeof(xp));

    return 0;
}
```

All mitigations are **sticky** — process restart is the only way to disable. This is roughly what Edge's renderer sets up before processing untrusted web content.

---

## 22. Speculation Mitigations

**Quick**: Hardware side-channel mitigations for Meltdown, Spectre, L1TF, MDS. Each adds ~5-20% syscall overhead.

**Deep Dive**:

| Mitigation | Hardware | Software | Default state |
|------------|----------|----------|---------------|
| KPTI (Meltdown) | none | dual CR3, INVPCID on syscall | on |
| IBRS (Spectre v2) | MSR write | on each context switch | on (with hw support) |
| STIBP | MSR | per-thread or always-on | on for SMT |
| IBPB | MSR | on context switch | on if CPU supports |
| Retpoline | none | indirect-branch thunks | on by default |
| L1TF | none | flush L1D on VMENTER | hypervisor-only |
| MDS / TAA | none | MD_CLEAR + L1 flush | on if CPU vulnerable |
| Speculative Store Bypass | none | SSBD | per-process opt-in |

Each adds ~5-20% syscall overhead. Speculation control can be inspected via `Get-SpeculationControlSettings` PowerShell or `wmic cpu get`. `ProcessSpecBypassDisablePolicy` is the Win32 surface.

---

## 23. Detection — Mitigation Enumeration via NtQueryInformationProcess

**Quick**: `NtQueryInformationProcess` with `ProcessMitigationPolicy` (info class 52) returns bitmap mirroring `SetProcessMitigationPolicy` structs. EDRs poll this to detect mitigation tampering.

**Deep Dive**:

EDRs poll mitigation state every second on monitored processes to detect:
- Child processes inheriting weaker mitigations than expected
- Mitigation tampering (unexpected downgrades)
- Missing CFG/ACG/CIG on high-value targets

`Get-ProcessMitigation` in PowerShell wraps this. For monitoring at scale:
- **ETW provider**: `Microsoft-Windows-Threat-Intelligence`
  - Event 21: mitigation change
  - Event 22: mitigation audit
- Emit per-process state transitions for SIEM ingestion

---

## 24. Code — `audit_mode.cpp`

**Quick**: Demonstrates audit-mode mitigations — log violations via ETW without blocking. Audit logs flow to `Microsoft-Windows-Security-Mitigations/KernelMode` ETW channel. Useful for staging rollouts.

**Deep Dive**:

```cpp
// cl /W4 /EHsc audit_mode.cpp
#include <windows.h>
#include <stdio.h>

int main(void) {
    // Enable ACG in AUDIT-ONLY mode (no enforcement, log only)
    PROCESS_MITIGATION_DYNAMIC_CODE_POLICY acg = { 0 };
    acg.ProhibitDynamicCode = 1;           // enable ACG
    acg.AllowThreadOptOut   = 1;           // soft mode — threads can opt out
    // Audit bits for payload restriction — log violations without blocking
    PROCESS_MITIGATION_PAYLOAD_RESTRICTION_POLICY pr = { 0 };
    pr.AuditEnableExportAddressFilter = 1;   // log EAF violations
    pr.AuditEnableImportAddressFilter = 1;   // log IAF violations
    pr.AuditEnableRopStackPivot       = 1;   // log ROP stack pivot
    pr.AuditEnableRopCallerCheck      = 1;   // log ROP caller check
    pr.AuditEnableRopSimExec          = 1;   // log ROP sim-exec
    SetProcessMitigationPolicy(ProcessPayloadRestrictionPolicy,
                               &pr, sizeof(pr));  // apply audit policies

    // Trigger a deliberate violation — jump to non-ENDBR target
    BYTE code[] = { 0xC3 };                  // single RET — no ENDBR64 prefix
    PVOID p = VirtualAlloc(NULL, sizeof(code),
                           MEM_RESERVE | MEM_COMMIT, PAGE_READWRITE);  // allocate RW
    memcpy(p, code, sizeof(code));           // write shellcode byte
    DWORD oldP;
    if (VirtualProtect(p, sizeof(code), PAGE_EXECUTE_READ, &oldP)) {  // upgrade to RX
        ((void(*)())p)();                    // call it — IBT would trap if CET on
    }
    VirtualFree(p, 0, MEM_RELEASE);          // cleanup
    return 0;
}
```

Audit-mode logs flow to `Microsoft-Windows-Security-Mitigations/KernelMode` ETW channel:
- EventID 11: ROP Stack Pivot Audit
- EventID 12: ROP CallerCheck Audit
- Lets SOCs measure attack surface without service interruption

---

## 25. Pitfalls

1. **Setting CFG after entry-point is too late**. The compiler must have been invoked with `/guard:cf` for calls to be CFG-instrumented; runtime opt-in only affects bitmap lookups for already-instrumented code.
2. **ACG breaks JIT compilers**. .NET, Chakra, V8 all need executable code generation. They use ACG opt-out per-thread (`AllowThreadOptOut`) or work around with `MEM_REPLACE_PLACEHOLDER` + `MapViewOfFile3(SEC_IMAGE)` tricks.
3. **CIG blocks legitimate plugins**. Many shell-integration DLLs are vendor-signed, not Microsoft. CIG-strict processes can't load them.
4. **CET requires both hardware and toolchain**. Even on an 11th-gen CPU, the EXE must be linked with `/CETCOMPAT` for shadow stack to be enabled.
5. **Audit mode is not security**. Audit-only mitigations log violations but don't stop them — attackers ignore the logs.
6. **Mitigation inheritance via `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` needs proper sizing**. Wrong size → `ERROR_INVALID_PARAMETER` and the attribute is silently dropped.
7. **Win32k filter breaks GDI heavily**. Only console-style processes can safely set `ProcessSystemCallDisablePolicy.DisallowWin32kSystemCalls` to 1.
8. **Speculation mitigations cause perf regressions**. Database/virtualization workloads can lose 20-30% throughput; for trusted internal nodes some admins set `bcdedit /set disablespeculatestorebypass true` (do not do this on internet-facing systems).

---

## 26. Bonus — WinDbg Mitigation Commands

```
0: kd> dt nt!_EPROCESS <addr> MitigationFlags             // read MitigationFlags (32-bit)
0: kd> dt nt!_EPROCESS <addr> MitigationFlags2            // read MitigationFlags2 (32-bit)
0: kd> dt nt!_EPROCESS <addr> MitigationFlagsValues       // symbolic names (Win 10+)
0: kd> !process <addr> 0                                   // process summary — includes mitigations
0: kd> !pte <stack_addr>                                   // check NX bit on stack page
0: kd> dps poi(ntdll!LdrSystemDllInitBlock+0x88)           // CFG bitmap base
0: kd> !address <bitmap_addr>                               // verify CFG mapping
0: kd> bp nt!PspApplyMitigationOptions                     // break on mitigation set
0: kd> bp nt!NtSetInformationProcess                       // break on mitigation query
0: kd> dt nt!_SECTION_IMAGE_INFORMATION <addr>             // CIG — signing metadata
0: kd> !token -n <addr>                                     // signing level of token
0: kd> r ssp                                                // CET shadow stack pointer (Intel 11th gen+)
0: kd> !dh <module> -f                                      // check DYNAMIC_BASE, CET_COMPAT flags
0: kd> db nt!MmCfgBitmap L10                                // raw CFG bitmap bytes
```

---

## 27. Bonus — Quick Revision Table

| # | Topic | One-liner |
|---|-------|-----------|
| 1 | DEP | NX bit on PTE bit 63 — prevents executing data pages |
| 2 | ASLR | Randomize image/stack/heap/kernel base — 14-24 bits entropy |
| 3 | CFG | Compiler bitmap check on indirect calls — 1 bit per 16 bytes |
| 4 | CET | Hardware shadow stack + IBT — validates RET and indirect branches |
| 5 | ACG | Block `PAGE_EXECUTE_*` except signed images — VAD-level check |
| 6 | CIG | Only MS-signed DLLs — gates `LoadLibrary` |
| 7 | XFG | CFG + type hash — 16x bitmap, prevents type confusion |
| 8 | Other mitigations | Heap terminate, font block, Win32k filter, no-child, etc. |
| 9 | Per-process at create | `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` — before `main()` |
| 10 | Post-spawn | `SetProcessMitigationPolicy` — sticky, one-way |
| 11 | Inspecting | `Get-ProcessMitigation` / `NtQueryInformationProcess(52)` |
| 12 | Summary table | DEP→ROP, ASLR→info-leak, CFG→type-confusion, CET→none(ROP) |
| 13 | mitigations.cpp | ASLR + ACG demo — proves `ERROR_DYNAMIC_CODE_BLOCKED` |
| 14 | MitigationFlags | 32-bit bitfield — CFG/ASLR/ACG/CIG/Win32k/fonts/etc. |
| 15 | MitigationFlags2 | 32-bit — EAF/IAF/ROP-checks/CET/SSBD/redirect |
| 16 | CET shadow stack | `PTE.SS=1`, `#CP` on mismatch, `ENDBR64` for IBT |
| 17 | CFG bitmap | `MmCfgBitmap`, `__guard_check_icall_fptr`, `LdrpValidateUserCallTarget` |
| 18 | ACG VAD enforcement | `MiCreateVad`/`MiProtectVad` check `VadImageMap` type |
| 19 | CIG signing levels | 0=any, 1=MS+Store, 2=MS-only, 3=MS+Store+Catalog, 4=WDAC |
| 20 | XFG type-tagged | `MmXfgBitmap`, type hash in high bits, 8 bytes/function |
| 21 | hardened.cpp | Full hardening — 8 mitigations (Edge-like) |
| 22 | Speculation | KPTI/IBRS/STIBP/Retpoline/L1TF/MDS — 5-20% overhead |
| 23 | Detection | `ProcessMitigationPolicy(52)` + ETW ThreatIntel events 21/22 |
| 24 | audit_mode.cpp | Audit-mode demo — log without blocking, ETW events 11/12 |
| 25 | Pitfalls | 8 — CFG late, ACG+JIT, CIG plugins, CET hw+toolchain, audit!=security |

---

## Diagrams

![Mitigation Architecture Overview](assets/Lesson-09-mitigation-architecture.svg)

![Bypass Classes & Detection](assets/Lesson-09-bypass-detection.svg)
