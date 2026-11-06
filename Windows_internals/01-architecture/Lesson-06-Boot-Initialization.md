# Lesson 06 — Boot & System Initialization

> **Goal:** Follow the path from power-on until the user has a logged session — UEFI, bootmgr, winload, ntoskrnl Phase 0/1, smss, csrss, wininit, services, logonui — understanding the chain of trust and process sequence.

---

## Boot Flow Overview

![Boot Flow Diagram](assets/Lesson-06-boot-flow.svg)

The full chain from power-on to desktop involves ten distinct steps, spanning firmware, boot loader, kernel initialization, and user-mode session creation.

```
Power on
  │
  ▼
1. Firmware (UEFI or BIOS legacy) — POST, Secure Boot, IOMMU init
  │
  ▼
2. Boot Manager (bootmgr on BIOS / bootmgfw.efi on UEFI)
  │  reads BCD, shows menu if multiple OSes
  ▼
3. Winload (winload.exe or winload.efi)
  │  loads ntoskrnl, hal, ci.dll, boot-start drivers, SYSTEM hive
  │  starts ELAM (Early Launch Anti-Malware)
  ▼
4. NT Kernel — KiSystemStartup → Phase 0 (minimal)
  │  KE init, OB init, MM minimal, no PnP
  ▼
5. NT Kernel — Phase 1 (Phase1Initialization)
  │  full Executive init, PnP, hive load, System process (PID 4),
  │  creates smss.exe (Session Manager)
  ▼
6. smss.exe (variable PID ~88-300)
  │  creates pagefiles, mounts remaining hives,
  │  spawn session 0 → wininit + csrss
  │  spawn each interactive session → winlogon + csrss
  ▼
7. wininit.exe (session 0)
  │  starts services.exe (SCM), lsass.exe, fontdrvhost.exe
  ▼
8. services.exe (SCM)
  │  loads auto-start services (svchost groups), demand/auto drivers
  ▼
9. winlogon.exe (session N)
  │  loads logonui.exe, credential providers
  │  authenticates via lsass
  │  spawn userinit.exe → explorer.exe
  ▼
10. Desktop ready
```

---

## Step 1: Firmware (UEFI / BIOS)

UEFI (Unified Extensible Firmware Interface) replaced legacy BIOS in modern firmware (~2012 onward).

**UEFI Advantages over BIOS:**

- Faster boot (no MBR/BIOS interrupt-based loading).
- Secure Boot: firmware verifies that the bootloader is signed by a known key (Microsoft KEK + db).
- Support for >2 TB disks via GPT (GUID Partition Table).
- Access to UEFI services during boot (Boot Services and Runtime Services).

**Firmware actions at power-on:**

1. **POST** (Power-On Self Test) — tests CPU, RAM, PCI enumeration.
2. Initializes **IOMMU** if "Kernel DMA Protection" is supported.
3. **Measures** components into TPM PCRs (Measured Boot, PCR 0–7).
4. Loads EFI System Partition (ESP) → `\EFI\Microsoft\Boot\bootmgfw.efi`.
5. Verifies signature via **Secure Boot** (Microsoft Production CA in `db`).

```
WinDbg (kernel debug):
kd> !sysinfo boottime          ; exact boot timestamp
kd> !acpicache                 ; ACPI table cache (FADT, MADT, DSDT)
```

---

## Step 2: Boot Manager

`bootmgfw.efi` (UEFI) or `bootmgr` (BIOS):

1. Reads the **BCD store** (`\EFI\Microsoft\Boot\BCD` or `\Boot\BCD`) — Boot Configuration Database, which replaced `boot.ini` since Vista.
2. BCD contains entries for installed OSes and boot options (debug, safe mode, hypervisor, etc.).
3. If multiple OSes present or user pressed F8, shows the boot menu.
4. Loads `winload.efi` for the chosen OS entry, verifies its signature.

**BCD management commands:**

```cmd
bcdedit /enum                                    ; list all BCD entries
bcdedit /set debug on                            ; enable kernel debugging
bcdedit /set hypervisorlaunchtype auto            ; enable Hyper-V
bcdedit /set {bootmgr} timeout 5                 ; set menu timeout
bcdedit /set testsigning on                      ; allow test-signed drivers
bcdedit /set nointegritychecks on                ; DANGEROUS: disable integrity
bcdedit /dbgsettings serial debugport:1 baudrate:115200
```

> **Warning:** `bcdedit /set {bootmgr} path` with an incorrect path produces an unbootable machine. Always verify with `bcdedit /enum` before rebooting.

---

## Step 3: Winload

`winload.efi` is the OS loader. It performs the following:

1. Loads `ntoskrnl.exe` (kernel image).
2. Loads `hal.dll` (Hardware Abstraction Layer).
3. Loads `ci.dll` (Code Integrity).
4. Loads the **SYSTEM hive** (`%SystemRoot%\System32\config\SYSTEM`).
5. Reads the registry to discover boot-start drivers (filesystem, storage).
6. Loads each boot-start driver (ntfs.sys, disk.sys, volmgr.sys, acpi.sys, etc.).
7. Loads the **ELAM driver** if Secure Boot is active.
8. Jumps to `KiSystemStartup` in the kernel.

**Files loaded by winload:**

| File | Role |
|------|------|
| `ntoskrnl.exe` | NT kernel + Executive |
| `hal.dll` | Hardware Abstraction Layer |
| `ci.dll` | Code Integrity enforcement |
| `SYSTEM` hive | Registry hive for services, drivers |
| Boot-start drivers | ntfs.sys, disk.sys, volmgr.sys, etc. |
| ELAM driver | WdBoot.sys (Defender) or vendor ELAM |

---

## Step 4: NT Kernel — Phase 0

`KiSystemStartup` → `KiInitializeKernel` → `KiInitSystem`:

1. Sets up **GDT**, **IDT**, **TSS** (segmentation/interrupt descriptor structures).
2. Initializes HAL (`HalInitSystem(0)`).
3. Initializes the **minimal Executive**:
   - Object Manager basic types.
   - Memory Manager minimal (enough to allocate pool).
4. Creates the **System Process** (PID 4) and the first system thread.
5. Configures basic interrupt handlers.

Everything still runs at simulated PASSIVE_LEVEL. No PnP, no I/O Manager, no user-mode processes.

```
WinDbg:
kd> !process 4 1f                      ; System process detail
kd> dt nt!_EPROCESS @$proc             ; struct dump at current process
kd> !pte <address>                     ; verify page tables after Phase 0 MM init
```

---

## Step 5: NT Kernel — Phase 1 (Phase1Initialization)

![Phase 1 Call Graph](assets/Lesson-06-phase1-callgraph.svg)

The `Phase1Initialization` thread executes in the context of the System process (PID 4) and brings the kernel from "barely alive" to "ready to host user mode."

### Executive Subsystem Initialization Order

The order is not arbitrary — it is dictated by which subsystems depend on which others:

| Order | Function | Purpose | Why this position |
|-------|----------|---------|-------------------|
| 1 | `HalInitSystem(1)` | APIC, timers, DMA | Everything needs hardware timers |
| 2 | `MmInitSystem` | Full paging, PFN database, working sets | Every subsystem needs pool allocator |
| 3 | `ObInitSystem` | Object directories, `\BaseNamedObjects`, `\Device` | Every kernel object needs types registered |
| 4 | `SeInitSystem` | Security Reference Monitor, tokens, SIDs, ACLs | Process creation needs tokens |
| 5 | `PsInitSystem` | Process/thread types, system threads | Drivers run as system threads |
| 6 | `IoInitSystem` | I/O Manager, boot-start + system-start drivers | Needs process manager for driver threads |
| 7 | `PpInitSystem` | Plug and Play root device tree | Needs I/O Manager |
| 8 | `CmInitSystem1` | Full registry, lazy hive loads | PnP populates hardware hive first |
| 9 | `AlpcpInitSystem` | ALPC ports | Needed for smss ↔ csrss communication |
| 10 | `PoInitSystem` | Power Manager | Needs drivers loaded |
| 11 | `CcInitializeCacheManager` | File system cache | Needs file system drivers |
| 12 | `PspCreateSystemProcess` | Spawns smss.exe | All infrastructure ready |

### Phase 1 Full Call Graph

```
nt!Phase1Initialization                  ; system thread, PID 4
  → nt!Phase1InitializationDiscard       ; tail code; freed after use
    → nt!DisplayBootBitmap               ; boot logo via HAL
    → nt!ExInitSystemPhase2              ; lookaside lists, work items
    → nt!HvlInitSystem                   ; hypervisor/VTL plumbing if VBS
    → nt!MmInitSystem (phase 1)          ; full pagefile, working sets
      → nt!MiInitMachineDependent
      → nt!MmCreatePagingFile            ; per BCD options
    → nt!ObInitSystem (phase 1)          ; \BaseNamedObjects, \Device, ...
    → nt!SeInitSystem
      → nt!SepInitSystemDacls
      → nt!SeInitializeTokenManagement
    → nt!PsInitSystem                    ; full process/thread manager
      → nt!PspInitPhase0                 ; type creation
      → nt!PspInitializeSystemDll        ; map ntdll.dll
      → nt!PsLocateSystemDll
    → nt!IoInitSystem
      → nt!IopInitializeBootDrivers      ; load drivers tagged "Boot"
      → nt!IopInitializeSystemDrivers    ; load drivers tagged "System"
    → nt!PpInitSystem                    ; PnP root device tree
    → nt!CmInitSystem1                   ; full registry (lazy hive loads)
    → nt!AlpcpInitSystem                 ; ALPC subsystem
    → nt!PoInitSystem                    ; Power Manager
    → nt!CcInitializeCacheManager
    → nt!RtlInitializeRangeListPackage
    → nt!ExpLicenseWatchInitWorker
    → nt!IoCreateDriver(L"\\FileSystem\\smss", ...)
      → nt!IopMountVolume               ; auto-mount \SystemRoot
    → nt!PspCreateSystemProcess          ; spawn smss.exe (user-mode!)
    ; Phase1Initialization returns
```

The two most consequential calls are `IopInitializeBootDrivers` (loads ntfs.sys, disk.sys, volmgr.sys — anything tagged `SERVICE_BOOT_START`) and `PspCreateSystemProcess` for smss. After `PspCreateSystemProcess` returns, the kernel hands the wheel to user mode for the first time.

### PID 0 vs PID 4

| Attribute | PID 0 (Idle Process) | PID 4 (System Process) |
|-----------|---------------------|----------------------|
| Nature | Kernel-only fiction | Real EPROCESS |
| Threads | One idle thread per logical CPU | Hundreds of system threads |
| Purpose | Runs when no ready thread exists | Hosts all kernel threads |
| PEB | NULL | NULL (no user-mode address space) |
| Token | NULL | System token |
| Example threads | `Idle` (per-CPU) | MmZeroPageThread, KeBalanceSetManager, ExpWorkerThread pool, lazy writer, mapped page writer |
| Visibility | Always shows 0% CPU (by convention) | Shows kernel CPU usage |

When a driver calls `PsCreateSystemThread`, the new thread is parented to PID 4 — this is why Process Explorer's tree view shows hundreds of threads under "System."

```
WinDbg:
kd> !process 0 0                       ; list all EPROCESS structures
kd> !process 4 1f                      ; System process with full thread list
kd> dt nt!_EPROCESS @@(nt!PsIdleProcess) UniqueProcessId
kd> dt nt!_EPROCESS @@(nt!PsInitialSystemProcess) UniqueProcessId
```

---

## Step 6: smss.exe (Session Manager Subsystem)

First user-mode process. Variable PID (usually low, ~88–300). Runs as SYSTEM, with no associated session initially.

**Responsibilities:**

1. Creates **pagefiles** if absent (per `HKLM\SYSTEM\CCS\Control\Session Manager\Memory Management\PagingFiles`).
2. Mounts remaining hives: **SOFTWARE**, **SAM**, **SECURITY**, **DEFAULT**.
3. Runs `HKLM\SYSTEM\CCS\Control\Session Manager\BootExecute` — programs that need to run before the SCM (e.g., `autochk` for CHKDSK).
4. Creates **Session 0** by spawning a child `smss.exe` with `/sessionN` flag (the child exits after creating the session).
5. For each session to create:
   - **Session 0:** `csrss.exe` + `wininit.exe`
   - **Session N (interactive):** `csrss.exe` + `winlogon.exe`
6. Stays in a loop, monitoring whether csrss/wininit/winlogon die (if so → bugcheck `CRITICAL_PROCESS_DIED` 0xF4).

```powershell
PS> Get-Process smss
Handles  NPM(K)  PM(K)   WS(K) ...     Id   ProcessName
-------  ------  -----   ----- ...     --   -----------
     53       4    340    1276  ...    304   smss
```

---

## Step 7: wininit.exe (Session 0)

Parent of critical session 0 services:

1. Starts `services.exe` (Service Control Manager).
2. Starts `lsass.exe` (Local Security Authority Subsystem).
3. Starts `fontdrvhost.exe` (font driver host) and other system processes.
4. Stays as parent process. If it dies → bugcheck.

---

## Step 8: services.exe (Service Control Manager)

Reads `HKLM\SYSTEM\CurrentControlSet\Services` and:

1. Loads auto-start drivers.
2. Starts boot-start services that were missing (rare).
3. Starts auto-start services in dependency order.
4. For **delayed-auto-start** services, waits ~120 seconds post-logon before starting.
5. For **demand-start** or **trigger-start** services, waits.

Each service is a process: `svchost.exe -k <group>` for grouped services, or its own EXE for standalone services.

```cmd
sc query type= driver state= all | findstr "SERVICE_NAME STATE"
sc qc ntfs                             ; query ntfs driver config (BOOT_START)
sc queryex wuauserv                    ; Windows Update service state
```

---

## Step 9: winlogon.exe (Session N)

When a user starts a session (physical login, RDP, or Fast User Switching):

1. `smss.exe` spawns `csrss.exe` + `winlogon.exe` for the new session.
2. `winlogon` starts `LogonUI.exe` (graphical login interface).
3. `LogonUI` loads Credential Providers (`%SystemRoot%\System32\authui.dll` and plugins).
4. User enters credentials (password, PIN, biometric, smart card).
5. `LogonUI` calls `LsaLogonUser` in `lsass.exe` to authenticate.
6. On success, lsass returns a **token** + logon session ID.
7. `winlogon` spawns `userinit.exe` with that token.

---

## Step 10: userinit.exe → explorer.exe

`userinit.exe`:

1. Applies logon scripts.
2. Sets mapped drives (`net use`).
3. Syncs policies (`gpupdate`).
4. Spawns `explorer.exe` (shell) — or the alternative configured at `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Shell`.
5. Exits.

`explorer.exe` loads:

- Items in **Run**, **RunOnce** (HKLM and HKCU).
- **Startup folder** items.
- **Shell extensions** (registered DLLs).

The desktop is now ready.

---

## Chain of Trust (Secure Boot + Measured Boot)

![Chain of Trust](assets/Lesson-06-chain-of-trust.svg)

Each step in the boot chain verifies the next:

| Step | Who Verifies | How |
|------|-------------|-----|
| 1 → 2 | Firmware Secure Boot | UEFI `db` digital signature |
| 2 → 3 | bootmgr | Digital signature |
| 3 → 4 | winload | Digital signature |
| 4 → drivers | ntoskrnl + ci.dll | Code Integrity (KMCS) |
| Runtime | ci.dll + HVCI (if active) | Hash + signing |

### HVCI (Hypervisor-Protected Code Integrity)

Part of VBS (Virtualization-Based Security). In VTL 1, the Secure Kernel verifies executable pages in VTL 0 before marking them RX. This enforces **W^X** (Write XOR Execute) at the hypervisor level — blocks attacks that try to inject code into the kernel even with the kernel compromised.

### TPM 2.0 Measured Boot

TPM 2.0 measures each component into Platform Configuration Registers (PCRs). These values can be used for **Remote Attestation** — verifying remotely that the machine booted with intact components.

| PCR | Measured Component |
|-----|--------------------|
| 0 | CRTM, POST, BIOS firmware |
| 1 | Host platform configuration |
| 2 | Option ROM code |
| 3 | Option ROM configuration + data |
| 4 | IPL code (bootmgr) |
| 5 | IPL configuration (BCD data) |
| 6 | State transitions + wake events |
| 7 | Secure Boot policy (db/dbx) |
| 11–14 | BitLocker + OS-measured boot |

**Remote Attestation flow:**

1. Client boots → PCR values extend with each measurement.
2. TPM signs PCR quote using AIK private key.
3. Remote server verifies quote + TCG event log.
4. Accept or deny network access (NAP/Health Attestation).

### Secure Boot UEFI Variables

| Variable | Purpose |
|----------|---------|
| `PK` (Platform Key) | Top of the chain; only the platform owner (OEM/user) can replace |
| `KEK` (Key Exchange Keys) | Signs updates to db/dbx; usually Microsoft CA |
| `db` (Signature Database) | Allowed signing certificates (Microsoft Production CA, Microsoft UEFI CA) |
| `dbx` (Forbidden Signatures) | Revoked certificates and per-image hashes (BlackLotus, BootHole entries) |
| `MokList` | Machine Owner Keys (Linux shim.efi parallel chain) |
| `SecureBoot` | 1 if Secure Boot enforcement is active |
| `SetupMode` | 1 during initial enrollment; 0 in enforcing mode |

If `PK` is unset (or `SetupMode = 1`), the platform is in "Setup Mode" and any certificate can be enrolled — useful for Linux installation, dangerous if attackers reach the firmware setup UI.

---

## ELAM (Early Launch Anti-Malware)

ELAM drivers:

- Must be signed by Microsoft with an **ELAM-specific certificate** (normal driver signatures are insufficient).
- Loaded by winload **before** other boot-start drivers.
- Receive callbacks via `IoRegisterBootDriverCallback` to classify drivers loaded after them.
- Can return classification: **Good**, **Bad**, or **Unknown** to prevent a malicious driver from loading.

Protection tools (Windows Defender via `WdBoot.sys`, CrowdStrike, SentinelOne, etc.) register as ELAM.

```c
// ELAM callback registration template
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    PCALLBACK_OBJECT CallbackObject;
    PVOID CallbackRegistration;

    // Register boot driver callback
    IoRegisterBootDriverCallback(
        MyBootDriverCallback,  // callback function
        NULL                   // context
    );

    return STATUS_SUCCESS;
}

// Classification callback
VOID MyBootDriverCallback(
    PVOID CallbackContext,
    BDCB_CALLBACK_TYPE Classification,
    PBDCB_IMAGE_INFORMATION ImageInformation)
{
    // Inspect ImageInformation->ImageName, ImageInformation->ImageHash
    // Set ImageInformation->Classification to:
    //   BdCbClassificationKnownGoodImage
    //   BdCbClassificationKnownBadImage
    //   BdCbClassificationUnknownImage
}
```

---

## _EPROCESS Struct Layout (Key Boot Fields)

When `PspCreateSystemProcess` creates the System process and smss, it allocates an `_EPROCESS`. Key fields the boot path touches (Windows 11 23H2):

| Offset | Field | Notes |
|--------|-------|-------|
| `+0x0000` | `Pcb` | Embedded `_KPROCESS` (scheduler view) |
| `+0x02E0` | `ProcessLock` | Push lock for process synchronization |
| `+0x02E8` | `UniqueProcessId` | PID (4 for System) |
| `+0x02F0` | `ActiveProcessLinks` | `LIST_ENTRY` in `nt!PsActiveProcessHead` |
| `+0x0440` | `Token` | `EX_FAST_REF` to `_TOKEN` |
| `+0x0448` | `WorkingSetPage` | Working set metadata |
| `+0x0560` | `PEB` | NULL for System; set for user-mode processes |
| `+0x05A0` | `Session` | Pointer to `MM_SESSION_SPACE` |
| `+0x06C0` | `ImageFilePointer` | Pointer to file object of EXE |
| `+0x0888` | `Protection` | `_PS_PROTECTION` (PPL bits) |
| `+0x09C0` | `Wow64Process` | Non-NULL for WoW64 processes |

**System process specifics:**

- PEB = NULL (no user-mode address space)
- No `ImageFilePointer`
- `Protection.Type` = `PsProtectedTypeProtectedLight` + `PsProtectedSignerWinSystem` (from Win 8.1 onward)
- smss inherits PPL settings as the first user-mode process — trust root

```
WinDbg:
kd> dt nt!_EPROCESS @$proc UniqueProcessId ActiveProcessLinks Token PEB Protection
kd> dt nt!_PS_PROTECTION @@(#FIELDOFFSET(nt!_EPROCESS, Protection) + @$proc)
kd> !token -n @@(@$proc + 0x440)       ; decode System token
kd> dx @$cursession.Processes.Where(p => p.Name == "smss.exe")
```

---

## Boot Driver Classification

The `Start` REG_DWORD value under `HKLM\SYSTEM\CurrentControlSet\Services\<driver>` determines when each driver loads:

| Value | Name | Loaded By | Example Drivers |
|-------|------|-----------|-----------------|
| 0 | `SERVICE_BOOT_START` | winload.efi (before kernel runs) | ntfs.sys, disk.sys, volmgr.sys, acpi.sys |
| 1 | `SERVICE_SYSTEM_START` | IoInitSystem during kernel Phase 1 | NIC drivers, USB host controller |
| 2 | `SERVICE_AUTO_START` | services.exe (SCM) post-Phase 1 | TCP/IP stack, most services |
| 3 | `SERVICE_DEMAND_START` | On first `OpenService` / `StartService` call | Debugging tools, optional drivers |
| 4 | `SERVICE_DISABLED` | Never | Disabled by admin/policy |

ELAM drivers have `Start = 0` plus ELAM tag in `Type`. `Type = 1` (`SERVICE_KERNEL_DRIVER`) plus ELAM-claimed `Service\<name>\Parameters` keys causes winload to load the driver before any other boot-start driver.

```
WinDbg:
kd> !drvobj \Driver\Ntfs 7             ; boot-start driver detail
kd> !drvobj \Driver\Disk 7             ; storage stack
kd> lm k n                             ; list all loaded kernel modules
kd> !reg querykey \Registry\Machine\SYSTEM\CurrentControlSet\Services\ntfs
```

---

## Boot Timeline (Stock Windows 11 on SSD)

| Wall-Clock | Phase | Notes |
|-----------|-------|-------|
| +0 ms | Power on | CPU executes reset vector at 0xFFFFFFF0 |
| +200 ms | UEFI POST done | DRAM, PCIe enumeration complete |
| +300 ms | TPM PCR 0–7 measured | Firmware code, option ROMs |
| +320 ms | bootmgfw.efi loaded | Signature checked against `db` |
| +350 ms | BCD parsed | OS entry selected (or menu shown) |
| +380 ms | winload.efi loaded | Signature checked |
| +400 ms | ntoskrnl, hal, ci.dll loaded | All signature-checked |
| +450 ms | Boot-start drivers loaded | ntfs, volmgr, disk, acpi, etc. |
| +500 ms | ELAM driver loaded | If installed |
| +520 ms | KiSystemStartup enters | Kernel begins Phase 0 |
| +600 ms | Phase 0 done | Minimal Executive up |
| +620 ms | Phase 1 starts | Phase1Initialization thread |
| +900 ms | System-start drivers loaded | NIC, USB host controller, etc. |
| +1100 ms | smss.exe launched | First user-mode process |
| +1150 ms | Session 0 created | wininit + csrss spawned |
| +1300 ms | services.exe up | SCM begins auto-start phase |
| +1800 ms | LSASS up | Authentication subsystem available |
| +2500 ms | Auto-start services done | (highly variable) |
| +3000 ms | Session 1 created | winlogon + csrss for interactive |
| +3500 ms | LogonUI ready | Credential prompt visible |
| +5000 ms | User signs in | Shell process launches |
| +7000 ms | Explorer shell ready | Desktop usable |
| +15000 ms | Delayed-auto services done | Last auto-start completes |

**Performance impact of security features:**

| Feature | Added Latency |
|---------|--------------|
| BitLocker | +500–1500 ms (TPM unsealing) |
| HVCI | +1000–3000 ms (initial measurement) |
| Slow HDD (vs SSD) | 5–10x stretch across entire timeline |

---

## Code in Practice

### Example A: Reading BootExecute Entries (06_boot_execute.cpp)

The `BootExecute` registry value under Session Manager is the list of Nt*-format command lines that smss.exe executes sequentially before the Service Control Manager starts. Historically this is `autochk *` (CHKDSK on dirty volumes), plus any entries inserted by integrity or anti-malware tools. This is a known boot-time persistence mechanism.

```cpp
// cl /EHsc /W4 06_boot_execute.cpp advapi32.lib
#include <windows.h>
#include <cstdio>
#include <cstdlib>

int wmain(void) {
    HKEY key;
    LONG s = RegOpenKeyExW(HKEY_LOCAL_MACHINE,
        L"SYSTEM\\CurrentControlSet\\Control\\Session Manager",
        0, KEY_QUERY_VALUE | KEY_WOW64_64KEY, &key);
    if (s != ERROR_SUCCESS) {
        wprintf(L"RegOpenKeyExW failed: %ld\n", s);
        return 1;
    }

    DWORD type = 0, size = 0;
    s = RegQueryValueExW(key, L"BootExecute", NULL, &type, NULL, &size);
    if (s != ERROR_SUCCESS || type != REG_MULTI_SZ || size == 0) {
        wprintf(L"BootExecute missing or wrong type (type=%lu)\n", type);
        RegCloseKey(key); return 1;
    }

    auto buf = static_cast<wchar_t*>(malloc(size));
    if (!buf) { RegCloseKey(key); return 1; }
    s = RegQueryValueExW(key, L"BootExecute", NULL, &type,
                        reinterpret_cast<LPBYTE>(buf), &size);
    if (s != ERROR_SUCCESS) { free(buf); RegCloseKey(key); return 1; }

    wprintf(L"smss.exe will execute these commands at next boot:\n");
    int idx = 0;
    for (wchar_t* p = buf; *p; p += wcslen(p) + 1) {
        wprintf(L"  [%d] %ls\n", idx++, p);
    }
    if (idx == 0) wprintf(L"  (empty)\n");

    free(buf); RegCloseKey(key);
    return 0;
}
```

**Expected output** on a default Windows 11 install: `autocheck autochk *` and nothing else. If additional entries appear — especially anything pointing at a path outside `\SystemRoot\System32` — that is a boot-time persistence mechanism running as SYSTEM before any AV agent loads. The `KEY_WOW64_64KEY` flag prevents 32-bit binaries from being silently redirected to the `Wow6432Node` view.

---

### Example B: Enumerating Boot Drivers (06b_enum_boot_drivers.cpp)

The most common forensic question for a suspicious boot: which drivers loaded as `BOOT_START` or `SYSTEM_START`? This program enumerates every driver via the SCM, prints its name, image path, and Start value, and flags any image path outside `\SystemRoot\System32\drivers`.

```cpp
// cl /EHsc /W4 06b_enum_boot_drivers.cpp advapi32.lib
#include <windows.h>
#include <cstdio>
#include <cstdlib>
#include <cstring>

static const wchar_t* StartName(DWORD s) {
    switch (s) {
        case SERVICE_BOOT_START:   return L"Boot";
        case SERVICE_SYSTEM_START: return L"System";
        case SERVICE_AUTO_START:   return L"Auto";
        case SERVICE_DEMAND_START: return L"Demand";
        case SERVICE_DISABLED:     return L"Disabled";
        default:                   return L"?";
    }
}

int wmain(void) {
    SC_HANDLE scm = OpenSCManagerW(NULL, NULL, SC_MANAGER_ENUMERATE_SERVICE);
    if (!scm) { wprintf(L"OpenSCManager failed %lu\n", GetLastError()); return 1; }

    DWORD bytes = 0, count = 0, resume = 0;
    EnumServicesStatusExW(scm, SC_ENUM_PROCESS_INFO, SERVICE_DRIVER,
                          SERVICE_STATE_ALL, NULL, 0, &bytes, &count, &resume, NULL);
    auto buf = static_cast<BYTE*>(malloc(bytes));
    if (!buf) { CloseServiceHandle(scm); return 1; }

    if (!EnumServicesStatusExW(scm, SC_ENUM_PROCESS_INFO, SERVICE_DRIVER,
                               SERVICE_STATE_ALL, buf, bytes, &bytes,
                               &count, &resume, NULL)) {
        free(buf); CloseServiceHandle(scm); return 1;
    }

    auto* svc = reinterpret_cast<ENUM_SERVICE_STATUS_PROCESSW*>(buf);
    wprintf(L"%-32ls %-8ls %ls\n", L"Driver", L"Start", L"ImagePath");
    for (DWORD i = 0; i < count; ++i) {
        SC_HANDLE h = OpenServiceW(scm, svc[i].lpServiceName, SERVICE_QUERY_CONFIG);
        if (!h) continue;
        DWORD cfgBytes = 0;
        QueryServiceConfigW(h, NULL, 0, &cfgBytes);
        auto cfg = static_cast<QUERY_SERVICE_CONFIGW*>(malloc(cfgBytes));
        if (cfg && QueryServiceConfigW(h, cfg, cfgBytes, &cfgBytes)) {
            if (cfg->dwStartType == SERVICE_BOOT_START ||
                cfg->dwStartType == SERVICE_SYSTEM_START) {
                wprintf(L"%-32ls %-8ls %ls", svc[i].lpServiceName,
                        StartName(cfg->dwStartType), cfg->lpBinaryPathName);
                if (cfg->lpBinaryPathName &&
                    _wcsnicmp(cfg->lpBinaryPathName,
                              L"\\SystemRoot\\System32\\drivers",
                              28) != 0 &&
                    _wcsnicmp(cfg->lpBinaryPathName,
                              L"System32\\drivers", 16) != 0) {
                    wprintf(L"   [NON-STANDARD PATH]");
                }
                wprintf(L"\n");
            }
        }
        free(cfg);
        CloseServiceHandle(h);
    }
    free(buf); CloseServiceHandle(scm);
    return 0;
}
```

**Expected result:** On a clean Windows 11 install, every boot/system driver lives under `\SystemRoot\System32\drivers`. On machines with AV/EDR (CrowdStrike, SentinelOne) you will see vendor drivers in `\SystemRoot\System32\drivers\<vendor>` — still under System32 but in a vendor subdirectory. Any driver pointed at a path like `\??\C:\ProgramData\malware.sys` flagged `[NON-STANDARD PATH]` should trigger immediate forensic review.

---

### Code Template: Query Boot Configuration via WMI

```cpp
// Query boot configuration programmatically
// cl /EHsc 06c_query_boot_config.cpp ole32.lib oleaut32.lib wbemuuid.lib
#include <windows.h>
#include <comdef.h>
#include <wbemidl.h>
#include <cstdio>

#pragma comment(lib, "wbemuuid.lib")

int wmain(void) {
    CoInitializeEx(0, COINIT_MULTITHREADED);
    CoInitializeSecurity(NULL, -1, NULL, NULL,
        RPC_C_AUTHN_LEVEL_DEFAULT, RPC_C_IMP_LEVEL_IMPERSONATE,
        NULL, EOAC_NONE, NULL);

    IWbemLocator* pLoc = NULL;
    CoCreateInstance(CLSID_WbemLocator, 0, CLSCTX_INPROC_SERVER,
                     IID_IWbemLocator, (LPVOID*)&pLoc);

    IWbemServices* pSvc = NULL;
    pLoc->ConnectServer(_bstr_t(L"ROOT\\CIMV2"), NULL, NULL,
                        0, NULL, 0, 0, &pSvc);

    IEnumWbemClassObject* pEnum = NULL;
    pSvc->ExecQuery(_bstr_t(L"WQL"),
        _bstr_t(L"SELECT * FROM Win32_BootConfiguration"),
        WBEM_FLAG_FORWARD_ONLY, NULL, &pEnum);

    IWbemClassObject* pObj = NULL;
    ULONG uReturn = 0;
    while (pEnum->Next(WBEM_INFINITE, 1, &pObj, &uReturn) == S_OK) {
        VARIANT vtProp;
        pObj->Get(L"Description", 0, &vtProp, 0, 0);
        wprintf(L"Boot Config: %ls\n", vtProp.bstrVal);
        VariantClear(&vtProp);
        pObj->Release();
    }

    pEnum->Release(); pSvc->Release(); pLoc->Release();
    CoUninitialize();
    return 0;
}
```

---

## Critical Processes and Their Protection

| Process | Session | Protected | Role |
|---------|---------|-----------|------|
| `smss.exe` | None (initially) | CRITICAL_PROCESS | Session manager |
| `csrss.exe` | Per-session | CRITICAL_PROCESS | Win32 subsystem |
| `wininit.exe` | 0 | CRITICAL_PROCESS | Session 0 parent |
| `winlogon.exe` | N | CRITICAL_PROCESS | Logon coordinator |
| `lsass.exe` | 0 | CRITICAL_PROCESS + PPL | Authentication |
| `services.exe` | 0 | CRITICAL_PROCESS | Service Control Manager |

Terminating any of these processes triggers bugcheck **0xF4 CRITICAL_PROCESS_DIED**. PPL (Protected Process Light) prevents user-mode termination, but a sufficiently privileged kernel driver could — the result is always 0xF4.

---

## Session Architecture

```
smss.exe (master, no session)
  ├── Session 0 (services session)
  │   ├── csrss.exe (Session 0)
  │   └── wininit.exe
  │       ├── services.exe (SCM)
  │       ├── lsass.exe
  │       └── fontdrvhost.exe
  │
  └── Session N (interactive, per-user)
      ├── csrss.exe (Session N)
      └── winlogon.exe
          └── LogonUI.exe → userinit.exe → explorer.exe
```

Sessions are persistent until logoff, not until the user leaves the screen. A locked desktop is still session N. Code that branches on "active session" should query `WTSGetActiveConsoleSessionId` rather than assume.

---

## WinDbg Commands — Boot Inspection Reference

```
; Process inspection
kd> !process 0 0                           ; list all processes (EPROCESS)
kd> !process 4 1f                          ; System process full detail
kd> dx Debugger.Sessions[0].Processes      ; DX-style process list

; Driver inspection
kd> lm k n                                 ; all loaded kernel modules
kd> !drvobj \Driver\WdFilter 7             ; ELAM/Defender driver object
kd> !drvobj \Driver\Ntfs 7                 ; NTFS boot driver
kd> !devnode 0 1                           ; PnP device tree

; Registry inspection
kd> !reg hivelist                           ; loaded hives
kd> !reg querykey \Registry\Machine\SYSTEM\CurrentControlSet\Services\ntfs

; Boot and system info
kd> !sysinfo boottime                      ; boot timestamp
kd> !sysinfo cpuinfo                       ; CPU topology
kd> vertarget                              ; OS version, build, debug type

; Security inspection
kd> !token -n @@(@$proc + 0x440)           ; System process token
kd> dt nt!_PS_PROTECTION @@(#FIELDOFFSET(nt!_EPROCESS, Protection) + @$proc)
kd> !ca @@(@$proc + 0x0888)               ; protection attributes
```

---

## Version Differences

| Release | Boot-Related Change |
|---------|-------------------|
| NT 5.0 (Win 2000) | `winload.exe` introduced (replaced ntldr for OS load on x86) |
| NT 6.0 (Vista) | BCD replaces `boot.ini`; new `bootmgr` |
| NT 6.1 (Win 7) | winload enforces driver signatures by default on x64 |
| NT 6.2 (Win 8) | Secure Boot mandatory on OEM systems; ELAM API added |
| Win 10 | Measured Boot integrated with TPM 2.0; HVCI initial release |
| Win 10 1607 | Improved boot-time driver loading; Reliable Multicast Boot for WDS |
| Win 10 1903 | New SCM trigger-start system (replaces older trigger code) |
| Win 11 21H2 | TPM 2.0 mandatory at install; UEFI mandatory; Secure Boot mandatory |
| Win 11 22H2 | HVCI default on for clean installs |
| Win 11 24H2 | winload parallelizes signature checks; ~25% faster boot |
| Server 2025 | Hot-patching general availability (kernel patches without reboot) |

---

## Security Considerations

### Boot-Time Attack Vectors

| Threat | Description | Mitigation |
|--------|-------------|------------|
| **Bootkit** | Malware that infects bootmgr/MBR | Secure Boot blocks unsigned bootloaders |
| **Rootkit via ELAM** | Rootkit disguised as ELAM driver | Requires Microsoft ELAM-specific cert (very high barrier) |
| **BootExecute persistence** | Attacker adds entry to run before SCM | Monitor `Session Manager\BootExecute` for non-standard entries |
| **DLL hijack in winlogon** | Drop DLL in searched path → SYSTEM | Mitigated by `KnownDlls` and `SafeDllSearchMode` |
| **Run/RunOnce persistence** | Registry-based autorun | Detectable via Sysinternals Autoruns |
| **Service auto-start persistence** | Malicious service set to auto-start | Requires privilege to create the service |

---

## Pitfalls

1. **BCD paths are unforgiving.** A `bcdedit /set {bootmgr} path \EFI\Microsoft\Boot\bootmgfw.efi` with a wrong path produces an unbootable machine. Always verify with `bcdedit /enum` before rebooting.

2. **ELAM signing is special.** A normal driver signature is not enough for ELAM. Submitting an ELAM driver to Microsoft requires a separate certification process; without it, winload rejects the binary at load time.

3. **SeLoadDriverPrivilege matters.** Required to load even an auto-start driver from a non-default location. A service configured with `lpBinaryPathName = C:\Users\foo\driver.sys` fails without the privilege. Common gotcha for installer authors.

4. **System event log starts late.** Events 1, 12, 13 from the EventLog source land near the end of boot. Anything that fails before LSASS is up has no log entries — the only forensic trace is in the BCD debug log (if enabled) and TPM PCR measurements.

5. **csrss.exe is CRITICAL_PROCESS.** Terminating it bugchecks `0xF4 CRITICAL_PROCESS_DIED` instantly. Per-session csrss processes inherit the flag. Never `OpenProcess + TerminateProcess` against csrss.

6. **wininit, winlogon, lsass, services are also critical.** Same rule. PPL protection prevents user-mode termination, but a sufficiently privileged kernel driver could kill them — the result is always 0xF4.

7. **Sessions persist until logoff.** A locked desktop is still session N. Code that branches on "active session" should query `WTSGetActiveConsoleSessionId` rather than assume.
