# 📜 11 — PE Format, Loader & Services

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | PE headers · sections · `LdrInitializeThunk` · IAT/EAT · TLS callbacks · CLR · SCM · svchost · trigger-start |
| 🔗 Prev | [10 — Security Subsystem](10-security-subsystem.md) · **Next:** [12 — Syscall & Native API](12-syscall-native-api.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 11.1 | [PE Format Deep Dive](#111-pe-format-deep-dive) |
| 11.2 | [PE Sections](#112-pe-sections) |
| 11.3 | [The Windows Loader (`LdrInitializeThunk`)](#113-the-windows-loader-ldrinitializethunk) |
| 11.4 | [Imports & IAT](#114-imports--iat) |
| 11.5 | [Exports & EAT](#115-exports--eat) |
| 11.6 | [TLS Callbacks](#116-tls-callbacks) |
| 11.7 | [.NET / CLR Loader Basics](#117-net--clr-loader-basics) |
| 11.8 | [Service Control Manager (SCM)](#118-service-control-manager-scm) |
| 11.9 | [`svchost.exe` & Service Grouping](#119-svchostexe--service-grouping) |
| 11.10 | [Trigger-Start Services](#1110-trigger-start-services) |

---

## 11.1 PE Format Deep Dive

Every EXE/DLL/SYS is a **Portable Executable** image:

```text
┌──────────────────────────────────────────────┐
│ DOS header  "MZ" · e_lfanew → PE offset      │
│ DOS stub  ("This program cannot be run...")  │
├──────────────────────────────────────────────┤
│ PE signature "PE\0\0"                        │
│ COFF header: Machine · NumberOfSections      │
│              TimeDateStamp · Characteristics │
├──────────────────────────────────────────────┤
│ Optional header (PE32: 0x10B / PE32+: 0x20B) │
│   AddressOfEntryPoint · ImageBase            │
│   SectionAlignment (page) / FileAlignment    │
│   SizeOfImage · Subsystem · DllCharacteristics│
│   DataDirectory[16]  ← where the loader hooks │
├──────────────────────────────────────────────┤
│ Section headers (.text .rdata .data .rsrc .reloc .pdata) │
├──────────────────────────────────────────────┤
│ Sections (file-aligned raw data)             │
└──────────────────────────────────────────────┘
```

The **DataDirectory** indices (memorize — every tool conversation uses them):

| # | Directory | # | Directory |
|:-:|-----------|:-:|-----------|
| 0 | Export | 8 | GlobalPtr |
| 1 | Import | 9 | **TLS** |
| 2 | Resource | 10 | LoadConfig (CFG metadata) |
| 3 | Exception (.pdata/unwind) | 11 | BoundImport |
| 4 | Security (signature) | 12 | IAT |
| 5 | BaseRelocation | 13 | DelayImport |
| 6 | Debug (PDB path!) | 14 | CLR (.NET) |
| 7 | Architecture | 15 | Reserved |

## 11.2 PE Sections

| Section | Contents | Typical flags |
|---------|----------|---------------|
| `.text` | Code | RX |
| `.rdata` | Import/export tables, constants, CFG metadata | R |
| `.data` | Initialized globals (writable) | RW |
| `.pdata` | x64 exception unwind info (RUNTIME_FUNCTIONs) | R |
| `.rsrc` | Resources (icons, version) | R |
| `.reloc` | Base relocations (for ASLR rebasing) | R |

- **Section alignment (memory)** vs **file alignment (disk)** differ — the loader maps sections at `SectionAlignment` granularity, which is why file offsets ≠ RVAs.
- An RVA (relative virtual address) + the loaded base = VA; this conversion is the first thing any PE tool does.

## 11.3 The Windows Loader (`LdrInitializeThunk`)

When the process's first (or any new) thread starts, the kernel-queued APC lands in **user-mode loader code**:

```mermaid
sequenceDiagram
    autonumber
    participant K as Kernel (initial user APC)
    participant L as ntdll loader (LdrInitializeThunk)
    participant E as EXE entry point

    K->>L: APC delivers → LdrpInitialize
    L->>L: map main image already done (see 03 — Processes);<br/>process relocations if ImageBase taken
    L->>L: walk Import Directory → resolve every IAT entry
    L->>L: initialize TLS + run TLS callbacks (§11.6)
    L->>L: attach DLLs in dependency order:<br/>DllMain(DLL_PROCESS_ATTACH) under the loader lock
    L->>E: NtContinue → AddressOfEntryPoint
    Note over E: CRT init → main/WinMain
```

- **Loader lock** (`LdrpLoaderLock`) serializes `DllMain` calls — calling the loader (LoadLibrary/FreeLibrary) or waiting on threads *from inside DllMain* is the classic deadlock.
- The PEB module lists (see [03 — Processes](03-process-internals.md)) are the loader's bookkeeping: InLoad/InMemory/InInitialization order lists — every "enumerate modules" API reads them.
- Per-thread DLL notifications (`DLL_THREAD_ATTACH`) are the TLS-callback equivalent for new threads; a DLL can opt out at runtime with `DisableThreadLibraryCalls`.

## 11.4 Imports & IAT

```text
Import Directory (DataDirectory[1]) → array of IMAGE_IMPORT_DESCRIPTOR
├── Name RVA  → "KERNEL32.dll"
├── OriginalFirstThunk → INT (names / ordinals)
└── FirstThunk         → IAT (filled with resolved addresses by the loader)
```

```c
// Walking imports (the building block of IAT-hooking and API discovery)
auto* base   = (BYTE*)hModule;
auto* dos    = (IMAGE_DOS_HEADER*)base;
auto* nt     = (IMAGE_NT_HEADERS*)(base + dos->e_lfanew);
auto& dir    = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
auto* imp    = (IMAGE_IMPORT_DESCRIPTOR*)(base + dir.VirtualAddress);

for (; imp->Name; ++imp) {
    auto* dll = (char*)(base + imp->Name);
    auto* thunks = (IMAGE_THUNK_DATA*)(base + imp->FirstThunk);
    // thunks[i].u1.Function = the address every call goes through (the IAT)
}
```

- **Bound** imports (pre-computed) and **delay-load** imports (`DataDirectory[13]`, resolved on first use) are the two variations.
- The IAT is *writable data used as code targets* — historically the #1 hooking slot (see [13 — Instrumentation](13-instrumentation.md)), which is why CFG now guards indirect calls through it.

## 11.5 Exports & EAT

```text
Export Directory (DataDirectory[0])
├── AddressOfFunctions[]      → RVA of each exported function
├── AddressOfNames[]          → RVA of each name
├── AddressOfNameOrdinals[]   → name index → function index
└── Forwarder chains: value points at another export string ("NTDLL.RtlAllocateHeap")
```

```c
FARPROC ResolveExport(HMODULE h, const char* name)
{
    auto* base = (BYTE*)h;
    auto* dos  = (IMAGE_DOS_HEADER*)base;
    auto* nt   = (IMAGE_NT_HEADERS*)(base + dos->e_lfanew);
    auto& dir  = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT];
    auto* exp  = (IMAGE_EXPORT_DIRECTORY*)(base + dir.VirtualAddress);

    for (DWORD i = 0; i < exp->NumberOfNames; ++i) {
        auto* n = (char*)(base + exp->AddressOfNames[i]);
        if (!strcmp(n, name)) {
            WORD idx = exp->AddressOfNameOrdinals[i];
            return (FARPROC)(base + exp->AddressOfFunctions[idx]);
        }
    }
    return NULL;
}
```

## 11.6 TLS Callbacks

TLS callbacks run **before the entry point** — on process attach *and* thread attach:

```c
// The loader walks DataDirectory[9] (TLS) → IMAGE_TLS_DIRECTORY →
// the NULL-terminated callback array, calling each with DLL_PROCESS_ATTACH first.
#pragma comment(linker, "/INCLUDE:__tls_used")   // x64 decorated name (x86: _tls_used)
#pragma section(".CRT$XLB", long, read)
extern "C" __declspec(allocate(".CRT$XLB"))
PIMAGE_TLS_CALLBACK g_tlsCallback = TlsCallback;

VOID NTAPI TlsCallback(PVOID DllHandle, DWORD Reason, PVOID Reserved) {
    if (Reason == DLL_PROCESS_ATTACH) { /* runs before main() */ }
}
```

- Malware families historically used them for early anti-debug; packers/protectors still do. A researcher's first look at any suspicious binary: entry point **and** TLS directory.

## 11.7 .NET / CLR Loader Basics

A managed image's `DataDirectory[14]` points at the CLR header; loading it pulls in `mscoree`/CLR, which JIT-compiles IL. Native tools still see the PE shell (imports are mostly `mscoree.dll`); behavior analysis must follow IL. Only relevant to kernel researchers via user-mode analysis stages — the kernel never runs IL.

## 11.8 Service Control Manager (SCM)

```mermaid
flowchart LR
    REG["🗃️ HKLM\\SYSTEM\\CurrentControlSet\\Services<br/>(the service database)"]:::r
    SCM["🧰 services.exe (SCM)<br/>· enumerates database at boot<br/>· starts Start=2 services<br/>· RPC: ControlService/OpenSCManager"]:::s
    SVC["⚙️ Service processes<br/>· services call StartServiceCtrlDispatcher<br/>· driver services: SCM loads via NtLoadDriver path"]:::v

    REG --> SCM --> SVC

    classDef r fill:#935116,stroke:#f5b041,color:#ffffff
    classDef s fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef v fill:#117864,stroke:#a3e4d7,color:#ffffff
```

- Registry record per service: `Type`, `Start`, `ErrorControl`, `ImagePath`, `ObjectName` (account), `Dependencies`.
- Start types: **0** boot (loader), **1** system (kernel init), **2** auto (SCM), **3** demand, **4** disabled.
- Types: kernel driver (1), file-system driver (2), own process (0x10), shared process (0x20), +interactive (0x100).
- The SCM enforces **account & privilege** context (LocalSystem / service accounts) and records install events (**7045** — a core detection event, see [10 — Security](10-security-subsystem.md)).

## 11.9 `svchost.exe` & Service Grouping

`svchost` is a generic host: it reads its group's service list from `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Svchost` (matching the `-k <group>` argument), loads each service's **`Parameters\ServiceDll`** and calls the DLL's exported `ServiceMain`. Historically many services shared one svchost process; modern Windows 10 (1703+) **splits them into per-service processes** for isolation — process listings got longer, blast radius got smaller.

## 11.10 Trigger-Start Services

Services may carry **trigger info** (registry `TriggerInfo` subkeys): the SCM starts them *on events* — device-interface arrival, IP availability, ETW events, RPC endpoint requests — instead of at boot. A service that is "stopped" may still be perfectly armed: check triggers before assuming dead.

---

> 🔗 **Next:** [12 — Syscall & Native API](12-syscall-native-api.md) — the gate itself: from `syscall` instruction to executive service and back.
