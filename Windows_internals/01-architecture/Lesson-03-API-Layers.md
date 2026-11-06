# 🧩 Lesson 03 — API Layers (Win32 · Native · NTOS · Kernel)

> 🎯 **Goal:** understand the documented and undocumented API layers, their naming conventions (Nt/Zw/A/W/Ex), the ApiSet schema, forwarders, KnownDlls, direct syscalls — and when to descend to lower levels.

**Mental model:** every API call is a journey down a layered building — the deeper you go, the more **power** you get and the less **stability** you are promised.

📌 **Contents:** 1 Big Picture · 2 Win32 · 3 ApiSet · 4 Forwarders · 5 Native API · 6 Nt vs Zw · 7 KnownDlls · 8 MUI · 9 Direct Syscalls · 10 PEB Walk · 11 Worked Example · 12 EDR Surfaces · 13 Pitfalls · 14 Code Lab

---

## 🗺️ 1. The Big Picture — the API pyramid

```
┌──────────────────────────────────────────────┐
│  Your application (.exe)                     │ ← user mode
├──────────────────────────────────────────────┤
│  Win32 API (kernel32, user32, gdi32, ...)    │ ← user mode, documented
├──────────────────────────────────────────────┤
│  Native API (ntdll.dll → syscall)            │ ← user mode, partially documented
├──────────────────────────────────────────────┤
│  NTOS Executive (ntoskrnl: Nt*, Ob*, Mm*…)   │ ← kernel mode, public symbols
├──────────────────────────────────────────────┤
│  Microkernel + HAL                           │ ← kernel mode
└──────────────────────────────────────────────┘
```

**Who calls whom:**

```
app.exe ──► kernel32 ──► ntdll!Nt* ── syscall ──► nt!Nt* ──► executive subsystems
        └────────────── ring 3 ──────────────┬────────────── ring 0 ──────────────┘
```

> 💡 **Rule of thumb:** the lower you descend, the more power and the less inter-version stability.

| Layer | Documented? | Stable? | Power |
|---|---|---|---|
| Win32 | fully (Microsoft Learn) | guaranteed | low |
| Native (ntdll) | ~50 of ~2000 in `winternl.h` | not guaranteed — SSNs change per build | medium |
| Executive | WDK DDI reference | public symbols, semi-stable | high |
| Microkernel + HAL | internals only | none | total |

---

## 🪟 2. Win32 Layer — the documented facade

| DLL | Role |
|---|---|
| kernel32.dll | processes, threads, memory, file I/O, console, sync, locale |
| kernelbase.dll | actual implementation of many kernel32 APIs (MinWin refactor) |
| user32.dll | windows, messages, mouse/keyboard, clipboard |
| gdi32.dll | drawing primitives |
| advapi32.dll | registry, services, security (tokens, ACLs), CryptoAPI |
| shell32.dll | shell ops, ShellExecute, special paths |
| ole32 / oleaut32 | COM core / OLE Automation, BSTR, VARIANT |
| comctl32.dll | common visual controls |
| ws2_32.dll | WinSock2 |
| winhttp / wininet | HTTP clients |
| bcrypt / ncrypt | CNG (Cryptography Next Generation) |
| secur32.dll | SSPI |
| crypt32.dll | legacy CryptoAPI + certs |
| psapi.dll | process status |
| dbghelp.dll | debug helpers (PDB, stack walk) |

### A vs W — the suffix machine

```c
// winbase.h — the suffix-less name is a compile-time #define, not a function
HANDLE WINAPI CreateFileW(LPCWSTR, DWORD, DWORD, LPSECURITY_ATTRIBUTES, DWORD, DWORD, HANDLE);
HANDLE WINAPI CreateFileA(LPCSTR,  DWORD, DWORD, LPSECURITY_ATTRIBUTES, DWORD, DWORD, HANDLE);
#ifdef UNICODE
#define CreateFile  CreateFileW     // UNICODE defined → W
#else
#define CreateFile  CreateFileA     // otherwise → A
#endif
```

- `A` = `char*` (ANSI / system codepage) · `W` = `wchar_t*` (UTF-16)
- The `A` version **converts and calls the W version internally** — A = W + conversion overhead + character loss

> 💡 **Rule:** always use `W`. The `A` path adds a conversion layer for nothing.

### Ex and 2 suffixes

| Suffix | Meaning | Example |
|---|---|---|
| `Ex` | extended — more parameters / newer feature | `WaitForSingleObjectEx` (alertable), `RegOpenKeyEx`, `CreateFile2` (Win8+) |
| `2` | complete redesign — new signature, sometimes new semantics | `ExAllocatePool2` (Win10 2004+, replaces deprecated `ExAllocatePoolWithTag`) |
| `Async` | async variant | `ReadFileEx`, `WriteFileGather` |

---

## 🎭 3. ApiSet — virtual DLL names

**Problem:** MinWin subsets (IoT, Server Core) need components that reference *logical* names, not physical DLLs.
**Solution:** names like `api-ms-win-core-file-l1-2-1.dll` are **virtual** — they do not exist on disk. The loader resolves them to a real host DLL at runtime.

**Where the map lives:** `%SystemRoot%\System32\apisetschema.dll` — a **resource-only PE** (no code). At process create: `MmCreatePeb → ApiSetCreateSection` maps it and stashes the pointer in **`PEB.ApiSetMap`** (`_API_SET_NAMESPACE`, schema V6 since Win10 1507).

**Resolution flow:**

```
request: "api-ms-win-core-file-l1-2-1.dll"
        │
        ▼
LdrpApplyFileNameRedirection              ← runs FIRST, before KnownDlls/SxS/search
        │  hash the name UP TO the version suffix
        │  (HashedLength excludes "-l1-2-1" → version-skewed schemas still match)
        ▼
hash table ──► API_SET_NAMESPACE_ENTRY ──► API_SET_VALUE_ENTRY[]
        │  (ValueCount > 1 → import-condition keyed: AppContainer / PPL
        │   processes may resolve to a DIFFERENT host binary)
        ▼
host DLL name substituted ──► normal name resolution continues
```

**Schema layout (V6):**

```
API_SET_NAMESPACE (header): Version=6 · Size · Flags · Count ·
    EntryOffset · HashOffset · HashFactor
  → API_SET_NAMESPACE_ENTRY[]: Flags · NameOffset/NameLength (wchar, no NUL) ·
    HashedLength · ValueOffset · ValueCount (usually 1)
    → API_SET_VALUE_ENTRY[]: Flags · NameOffset/NameLength (import-condition) ·
      ValueOffset/ValueLength (host DLL name)
```

> ⚠️ **Security angle:** the same virtual name can resolve to **different host DLLs per process type** (AppContainer/PPL get their own binaries). A hook on the "normal" host misses those calls — a classic sandbox-escape gap.

---

## 📮 4. Forwarders — the signboard exports

`kernel32!CreateFileW`'s export entry has an RVA that points **inside the export directory itself** — that is a **forwarder string**, not code:

```
kernel32!CreateFileW   (forwarder: "KERNELBASE.CreateFileW")
        │  LdrpResolveForwarder — split at the dot
        ▼
api-ms-win-core-file-l1-2-1.dll!CreateFileW    ← ApiSet redirection applies here too
        │  LdrpLoadForwardedDll (recursive LdrLoadDll)
        ▼
kernelbase.dll!CreateFileW   ──► resolved address CACHED in the IAT (paid once per pair)
```

**Loader path, exactly:**
1. `LdrGetProcedureAddress` → `LdrpGetProcedureAddress` walks the export directory
2. RVA falls inside `IMAGE_DATA_DIRECTORY[IMAGE_DIRECTORY_ENTRY_EXPORT]` = forwarder (format `<dll>.<func>` or `<dll>.#<ordinal>`)
3. `LdrpResolveForwarder` → `LdrpLoadForwardedDll` (recursive `LdrLoadDll`) → recurse `LdrpGetProcedureAddress` on the target
4. Target name may itself be an ApiSet → `LdrpApplyFileNameRedirection` runs before loading

> 🔥 **Forensics:** `GetProcAddress(LoadLibraryW(L"kernel32.dll"), "CreateFileW")` returns a pointer into **kernelbase's .text**. An early IAT snapshot can show the literal forwarder string sitting in the slot — a clean signature of **incomplete binding**.

---

## 📞 5. Native API — ntdll.dll

The "real API" of user mode; practically every kernel32 call descends to an `Nt*` call. ~2000+ exports:

| Category | Examples |
|---|---|
| Syscall stubs | NtCreateFile, NtReadFile, NtAllocateVirtualMemory, NtCreateUserProcess, NtQueryInformationProcess, NtClose, NtWaitForSingleObject |
| Loader | LdrInitializeThunk, LdrLoadDll, LdrGetProcedureAddress, LdrEnumerateLoadedModules |
| Runtime Library | RtlInitUnicodeString, RtlImageNtHeader, RtlAllocateHeap, RtlGetVersion, RtlCaptureContext, RtlAddVectoredExceptionHandler |
| Subsystem client | CsrClientCallServer, CsrIdentifyAlertableThread |
| ETW | EtwEventWrite, EtwEventRegister, EtwTraceMessage |
| ALPC | NtAlpcCreatePort, NtAlpcSendWaitReceivePort, NtAlpcConnectPort |

**Characteristics:** partially documented (~50 in `winternl.h`; **phnt** = community de-facto headers) · stubs perform **zero validation** · SSNs change between builds.

**Why descend to Native — 4 concrete reasons:**

1. **Functionality missing in Win32:** `NtSuspendProcess`/`NtResumeProcess` (Win32 only has per-thread `SuspendThread`) · `NtQuerySystemInformation` (system-wide handles/modules/processes) · `NtCreateUserProcess` + `PS_ATTRIBUTE_LIST` (native **parent spoofing**) · `NtSetInformationProcess(ProcessHideFromDebugger)` (anti-debug) · `NtCreateSection(SEC_PROTECTED_IMAGE)` (PPL hosting)
2. **Performance** — skip Win32 arg validation / conversion layers
3. **Stealth** — EDRs that hook only kernel32 miss it; a **direct syscall** (skipping ntdll too) bypasses even ntdll hooks
4. **Hook detection** — compare in-memory `ntdll!Nt*` bytes vs the on-disk PE → mismatch = inline hook

> ⚠️ **Trap:** ntdll does NOT validate pointers. A bad pointer passed to a Native API call produces `STATUS_ACCESS_VIOLATION` from the kernel later — not an instant crash.

---

## 👮 6. Nt\* vs Zw\* — one byte makes the difference

### User mode: they are literally the same

```
dumpbin /exports ntdll.dll | findstr "CreateFile"
NtCreateFile        @ ord 152,  RVA 0x80980
ZwCreateFile        @ ord 1075, RVA 0x80980    ; SAME RVA — same stub
```

**What this proves (3-step logic):**
1. User-mode `Nt*`/`Zw*` are byte-identical → **zero behavioral difference** for user callers
2. `PreviousMode` lives in `KTHREAD` (kernel memory) — **ring 3 cannot set it**
3. Therefore the Nt/Zw distinction can only exist in kernel mode — and Microsoft points both names at one stub because two identical stubs would be dead weight

### Kernel mode: one byte changes everything

```
              ┌──────────────── ntoskrnl.exe ────────────────┐
              │                                              │
 syscall ────►│  nt!NtCreateFile  ◄──────  nt!ZwCreateFile   │
              │   (real impl)        (trampoline:           │
              │        ▲                PreviousMode = 1)    │
              │        │                     │              │
              │   KiServiceTable ────────────┘              │
              │   (SSN → function, shared by both)          │
              └──────────────────────────────────────────────┘
   user mode:  ntdll!Nt* == ntdll!Zw*   (same stub — no way to set PreviousMode)
```

`nt!Zw*` is a small **trampoline**: it forces `KTHREAD.PreviousMode = KernelMode`, then dispatches through `KiServiceTable` into the **same `nt!Nt*` implementation**. Zw does not do the work — it changes the *caller's identity badge* first.

**What `PreviousMode` gates (consumed at every layer):**

| Consumer | Behavior with PreviousMode = UserMode | With KernelMode |
|---|---|---|
| `ProbeForRead` / `ProbeForWrite` | validates user address ranges — **kernel pointers rejected → bugcheck** | skipped |
| `ObReferenceObjectByHandle` | `OBJ_KERNEL_HANDLE` not honored | honored |
| `SeAccessCheck` | full check | short-circuits granted on some objects |
| `MmCopyVirtualMemory` | probes both directions | skips probing kernel↔kernel |

### Driver rules

```c
// driver opening a file
HANDLE h; OBJECT_ATTRIBUTES attrs; IO_STATUS_BLOCK iosb; UNICODE_STRING path;
RtlInitUnicodeString(&path, L"\\??\\C:\\test.txt");   // kernel paths need the \??\ prefix
InitializeObjectAttributes(&attrs, &path,
    OBJ_CASE_INSENSITIVE | OBJ_KERNEL_HANDLE,          // without this the handle leaks into
    NULL, NULL);                                       // the current (user) process's table
NTSTATUS s = ZwCreateFile(&h, GENERIC_READ, &attrs, &iosb, NULL,
                          FILE_ATTRIBUTE_NORMAL, FILE_SHARE_READ,
                          FILE_OPEN, FILE_SYNCHRONOUS_IO_NONALERT, NULL, 0);
// NtCreateFile here + kernel pointers → ProbeForRead bugchecks (thinks they're user pointers)
```

| | `nt!Nt*` | `nt!Zw*` |
|---|---|---|
| `KTHREAD.PreviousMode` | whatever the caller had (syscall → UserMode) | **forced KernelMode** |
| `ProbeForRead/Write` | runs — kernel pointers rejected | **skipped** |
| Access check (DACL) | runs | **runs — NOT bypassed** |
| Use when | deliberately serving user buffers in user context | driver passes its own kernel buffers (default) |

> 💡 **Golden rule:** in a driver, always `Zw*`.
> ⚠️ **Trap:** `Zw*` skips *probing*, **not** access checking — the DACL is still enforced. `ZwOpenFile` on a denied path = `STATUS_ACCESS_DENIED`.
> ❌ **Myth:** mixing `Nt*`/`Zw*` in one driver is safe — it isn't; the rest of the path makes assumptions from that single byte.

---

## 🏦 7. KnownDlls — the pre-mapped vault

```
import: "kernel32.dll"
   │
   ▼
LdrpApplyFileNameRedirection ── api-ms-* name? ──yes──► substitute host (§3)
   │ no
   ▼
LdrpFindOrMapDll
   ├─ \KnownDlls\kernel32.dll exists? ──yes──► bind the PRE-MAPPED section
   │                                          (entire search order bypassed)
   └─ no ──► standard search order (app dir → system32 → ...)  ← hijackable zone
```

**The three locations:**
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\KnownDLLs` (REG_SZ values)
- Namespace: `\KnownDlls\` — named **section objects** like `\KnownDlls\kernel32.dll`
- `\KnownDlls32\` — the 32-bit views for WoW64 processes

> 💡 This is why `kernel32`, `ntdll`, `user32`, `gdi32`, `advapi32` **cannot be search-order hijacked**.
> ⚠️ **Limits:** (1) the list is deliberately **not exhaustive** — auxiliary DLLs (OLE codecs, language packs, 3rd-party libs) stay hijackable in 2025; (2) binding is **session-level** — the section is shared: replace file + reboot works, patching one for a single running process is impossible.

---

## 🌍 8. MUI — error codes are universal, messages are not

`FormatMessageW(FORMAT_MESSAGE_FROM_SYSTEM)` reaches MUI resources. Resolver (kernelbase + mui.dll) search order:

```
<dll>.mui next to the DLL  →  <dll>.<lang>.mui  →  embedded resources  →  en-US fallback
        (per-user languages from HKCU\Control Panel\Desktop\PreferredUILanguages
         and HKLM\...\Nls\Language\PreferredUILanguages; set via GetThreadPreferredUILanguages)
```

> 💡 **Rule:** the error **code** (`ERROR_FILE_NOT_FOUND = 2`) is the durable, language-independent identifier. The **message** is a localized rendering — never pattern-match on its text.

---

## 🥷 9. Direct Syscalls — leaving ntdll behind

**The complete stub, instruction by instruction:**

```asm
my_NtClose proc
    mov r10, rcx           ; syscall CLOBBERS rcx (writes return RIP) and r11 (RFLAGS);
                           ; the kernel dispatcher reads the 1st argument from r10
    mov eax, 0Fh           ; SSN = System Service Number = index into KiServiceTable
                           ; (0Fh is NtClose on ONE build — it differs per build!)
    syscall                ; jump to IA32_LSTAR target (KiSystemCall64)
    ret
my_NtClose endp
```

**Benefits:** bypasses every user-mode hook inside ntdll (EDR inline `jmp` patches).
**Risks:** (1) SSN varies per build → **hardcoding breaks**; (2) the syscall instruction's **RIP is outside ntdll's .text** — itself an EDR flag.

**Runtime SSN resolution — the gate family:**

| Technique | Mechanism |
|---|---|
| HellsGate | walk ntdll's export table, match stub prologue `4C 8B D1 B8 ?? ?? ?? ??`, read the SSN from the `??` bytes |
| HalosGate | target stub hooked (first bytes = `jmp`)? scan the **alphabetical neighbour stubs** (usually clean) and **extrapolate** — the linker emits stubs alphabetically with **sequential SSNs** |
| TartarusGate | same idea, wider scan window |

**Defense-side evolution:**

| EDR countermeasure | How |
|---|---|
| syscall RIP check | kernel callbacks inspect **trap frames**: syscall must originate inside ntdll's .text |
| per-syscall hooking | `KiSystemServiceStartCallback` (Win 11+) |
| 2025 assumption | direct syscalls are **detectable** — unless a signed driver issues them on the attacker's behalf |

---

## 🧭 10. PEB Walk — enumeration with zero imports

```
gs:[0x30] ──► TEB ──► PEB ──► Ldr ──► InMemoryOrderModuleList
                                            │  (LIST_ENTRY walk, Flink→…→head)
                                            ▼
              CONTAINING_RECORD(link, LDR_DATA_TABLE_ENTRY, InMemoryOrderLinks)
              → entry->DllBase · entry->BaseDllName · entry->FullDllName
                                            │
                                            ▼
              walk kernel32's export directory → resolve APIs by name — no loader calls
```

`CONTAINING_RECORD` = recover the full structure's address from a list-node field's address (struct base = node address − field offset). Enumeration order: **ntdll → your EXE → kernel32 → kernelbase** (loader maps ntdll first).

After `NtCurrentTeb()` the bootstrap makes **zero API calls** — pure memory reads of documented structures. A user-mode hook has nothing to intercept; **the defense for this path is kernel-side only.** Classic shellcode bootstrap (Stuxnet → Cobalt Strike).

---

## 🚇 11. Worked Example — CreateFileW through all layers

```
REQUEST LEG — going down
─────────────────────────────────────────────────────────────
app.exe
  │  CreateFileW("C:\foo.txt", ...)
  ▼
kernel32!CreateFileW
  │  forwarder (kernelbase)
  ▼
kernelbase!CreateFileW
  │  path normalization "\??\C:\foo.txt"
  ▼
ntdll!NtCreateFile
  │  NtCreateFile(UNICODE_STRING, OBJECT_ATTRIBUTES, ...)
  │  syscall (SSN, mov r10, rcx)
═══════════════════════ ring 3 │ ring 0 ═════════════════════
  ▼
nt!NtCreateFile
  │  ObOpenObjectByName("\??\C:\foo.txt")
  ▼
Object Manager (Ob)
  │  IopParseDevice (handles \Device\HarddiskVolumeN)
  ▼
Io subsystem
  │  IRP_MJ_CREATE
  ▼
ntfs.sys
  │  lookup MFT, allocate FCB
  │  forward IRP for read
  ▼
storport!StorportDispatchPnp
  │  SCSI command
  ▼
Disk hardware

RETURN LEG — coming back up
─────────────────────────────────────────────────────────────
Disk hardware ──completion──▶ storport
storport ──IRP completion──▶ ntfs.sys
ntfs.sys ──STATUS_SUCCESS, file object──▶ Io subsystem
Io subsystem ──return FILE_OBJECT──▶ Object Manager
Object Manager ──allocate handle──▶ nt!NtCreateFile
nt!NtCreateFile ──sysret with HANDLE──▶ ntdll
═══════════════════════ ring 0 │ ring 3 ═════════════════════
ntdll ──return HANDLE──▶ kernelbase ──▶ kernel32 ──▶ app.exe
```

Eight distinct components for one function call — the price of NT's layered design. **Each layer adds something:**

| Component | Contribution |
|---|---|
| kernelbase | normalizes the path |
| ntdll | syscall transition |
| nt | access check |
| Ob | namespace lookup |
| Io | builds the IRP |
| ntfs | MFT work |
| storport | translates to SCSI |
| hardware | does the actual read |

> 💡 **Bisectability:** the failure type names the component — `STATUS_ACCESS_DENIED` → nt (access check) · "not found" though the file exists → Ob (namespace) · SCSI-level error → storport/hardware.

---

## 🛡️ 12. Security — hook surfaces by layer

| Layer | Hooking | Bypass | Status |
|---|---|---|---|
| Win32 (kernel32/user32/advapi32) | easiest — visible in every IAT | easiest — call ntdll directly | entry-level |
| Native (ntdll) | 2018–2022 standard — inline `jmp` on Nt* prologues | HellsGate family; direct syscalls | fragile now |
| Syscall (kernel) | callbacks: `PsSet*NotifyRoutine*`, `ObRegisterCallbacks`, `CmRegisterCallbackEx` — fire on the calling thread in kernel | needs kernel code exec | **modern primary** |
| HAL/Hardware | only `Microsoft-Windows-Threat-Intelligence` ETW + CPU perf counters | — | rare |

**Malware:** runtime resolution dodges IAT scans · direct syscalls bypass user hooks · Heaven's Gate (x64 ntdll from x86 process) = classic evasion.
**2025 defense combo:** **ETW Threat Intelligence + kernel callbacks + AMSI + minifilter** — hooking ntdll is a 2018 strategy. EDRs also verify that the syscall-issuing thread's RIP lies inside a legitimate signed region.

---

## ⚠️ 13. Pitfalls — the classic mistakes

- `LoadLibraryW(L"kernel32")` is a **reference-counted lookup**, not a fresh load — the DLL is already mapped.
- `GetProcAddress` on a forwarder DLL → the address lives in the **target** DLL (§4).
- **ntdll does not validate pointers** — bad pointer ⇒ `STATUS_ACCESS_VIOLATION` from the kernel later (§5).
- The `Wow64*` family also matters for **ARM64 running x64 emulation** (same wow64.dll/wow64cpu.dll).
- `OpenProcess(PROCESS_ALL_ACCESS)` on a **PPL** process: handle opens but access is reduced to `PROCESS_QUERY_LIMITED_INFORMATION` — `if (h != NULL)` checks are broken.
- `ntdll.lib` (SDK import lib) misses obscure `Nt*` exports — dynamic resolution always works.
- SSN hardcoding breaks across builds — resolve at runtime (§9).

---

## 🧪 14. Code Lab — the two probes

### Probe 1 — one PID, three layers (03_three_layers.cpp)

```cpp
// cl /EHsc /W4 03_three_layers.cpp
//
// PROVES: the same PID is reachable at three depths — and each descent is one
//         fewer kernel transition.
//   Layer 1 (Win32):  kernel32 → kernelbase → ntdll → syscall   (full journey)
//   Layer 2 (Native): ntdll → syscall                            (kernel32 skipped)
//   Layer 3 (Memory): gs:[0x30] → TEB → ClientId                 (no syscall at all)
//
// WinDbg check:  bp ntdll!NtQueryInformationProcess
//   → layers 1 and 2 hit the breakpoint; layer 3 does NOT.
#include <windows.h>
#include <winternl.h>
#include <cstdio>

// Native API prototype — NTAPI = the native calling convention
typedef NTSTATUS (NTAPI *NtQueryInformationProcess_t)(
    HANDLE, PROCESSINFOCLASS, PVOID, ULONG, PULONG);

int wmain(void) {
    // ── Layer 1: documented Win32 facade ─────────────────────────────
    DWORD pid_win32 = GetCurrentProcessId();
    wprintf(L"[Win32]   GetCurrentProcessId()           = %lu\n", pid_win32);

    // ── Layer 2: Native API via ntdll ────────────────────────────────
    // GetModuleHandle (not LoadLibrary): ntdll is already mapped — this is a
    // reference-counted lookup, no new load.
    HMODULE hNtdll = GetModuleHandleW(L"ntdll.dll");
    auto pNtQip = reinterpret_cast<NtQueryInformationProcess_t>(
        GetProcAddress(hNtdll, "NtQueryInformationProcess"));
    if (!pNtQip) return 1;

    PROCESS_BASIC_INFORMATION pbi = {};   // PID, parent PID, PebBaseAddress
    ULONG ret = 0;
    NTSTATUS s = pNtQip(GetCurrentProcess(), ProcessBasicInformation,
                       &pbi, sizeof(pbi), &ret);
    if (s == 0) {                          // 0 = STATUS_SUCCESS
        wprintf(L"[Native]  NtQueryInformationProcess(PBI) = %llu\n",
                (unsigned long long)pbi.UniqueProcessId);
    }

    // ── Layer 3: read memory directly — no syscall ───────────────────
    // NOTE: the official winternl.h PEB struct has no UniqueProcessId field,
    // so the PID is read from TEB.ClientId instead (documented and stable).
    PPEB peb = pbi.PebBaseAddress;
    if (peb) {
        PTEB teb = NtCurrentTeb();         // compiles to mov rax, gs:[0x30]
        wprintf(L"[Memory]  TEB.ClientId.UniqueProcess     = %llu\n",
                (unsigned long long)(ULONG_PTR)teb->ClientId.UniqueProcess);
    }
    return 0;
}
```

Expected: all three lines print the **same PID** — from three different depths.

### Probe 2 — walking PEB.Ldr manually (03b_walk_peb_ldr.cpp)

```cpp
// cl /EHsc /W4 03b_walk_peb_ldr.cpp
//
// PROVES: loaded modules can be enumerated with ZERO API calls after
//         NtCurrentTeb() — the shellcode bootstrap (Stuxnet → Cobalt Strike).
//   TEB → PEB → Ldr → InMemoryOrderModuleList → CONTAINING_RECORD walk
// A user-mode hook cannot stop a thread reading its own PEB — defense is kernel-side.
#include <windows.h>
#include <winternl.h>
#include <cstdio>

int wmain(void) {
    // gs:[0x30] → TEB → ProcessEnvironmentBlock — one register read, no API
    auto* peb = reinterpret_cast<PEB*>(NtCurrentTeb()->ProcessEnvironmentBlock);
    if (!peb || !peb->Ldr) {
        wprintf(L"PEB.Ldr is null - very early in process startup?\n");
        return 1;
    }

    // Classic doubly-linked list walk: stop when we arrive back at the head.
    LIST_ENTRY* head = &peb->Ldr->InMemoryOrderModuleList;
    int idx = 0;
    for (LIST_ENTRY* link = head->Flink; link != head; link = link->Flink) {
        // Recover the full entry from its embedded list node:
        // struct base = node address - offset of InMemoryOrderLinks inside the struct
        auto* entry = CONTAINING_RECORD(link, LDR_DATA_TABLE_ENTRY, InMemoryOrderLinks);
        if (entry->DllBase == NULL || entry->FullDllName.Buffer == NULL) continue;

        // UNICODE_STRING is NOT NUL-terminated → print with explicit length
        // (%.*ls; Length is in bytes, wchar_t is 2 bytes → divide by 2)
        wprintf(L"[%2d] %-40.*ls @ %p  (size=0x%08lx)\n",
                idx++,
                entry->BaseDllName.Length / 2,
                entry->BaseDllName.Buffer,
                entry->DllBase,
                entry->Reserved3[1] ? 0 : 0);  // SizeOfImage in some builds
        if (idx > 20) break;
    }
    wprintf(L"\nThis enumeration uses zero imports (no GetModuleHandle, no GetProcAddress).\n");
    wprintf(L"Shellcode loaders use exactly this path to find kernel32 and resolve LoadLibrary.\n");
    return 0;
}
```

Expected order: **ntdll, your EXE, kernel32, kernelbase, …** (load order). The loader maps ntdll first — that is why it appears before the EXE.

![Kernel Components & API Layers](assets/Lesson-03-kernel-components.svg)
