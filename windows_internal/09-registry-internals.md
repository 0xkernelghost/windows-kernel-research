# 🗃️ 09 — Registry Internals

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | Logical tree · hives · bins/cells · CM architecture · APIs · TxR · callbacks · persistence · forensics |
| 🔗 Prev | [08 — I/O & File System](08-io-filesystem.md) · **Next:** [10 — Security Subsystem](10-security-subsystem.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 9.1 | [Purpose & the Logical Tree](#91-purpose--the-logical-tree) |
| 9.2 | [Hives, Bins & Cells — On-Disk Format](#92-hives-bins--cells--on-disk-format) |
| 9.3 | [Configuration Manager (CM) Architecture](#93-configuration-manager-cm-architecture) |
| 9.4 | [Registry APIs](#94-registry-apis) |
| 9.5 | [Transactional Registry (TxR)](#95-transactional-registry-txr) |
| 9.6 | [Registry Callbacks (`CmRegisterCallbackEx`)](#96-registry-callbacks-cmregistercallbackex) |
| 9.7 | [Persistence Locations (Forensic View)](#97-persistence-locations-forensic-view) |
| 9.8 | [Registry Virtualization & WoW64 Redirection](#98-registry-virtualization--wow64-redirection) |
| 9.9 | [Hive Parsing & Forensics](#99-hive-parsing--forensics) |

---

## 9.1 Purpose & the Logical Tree

The registry is the system's configuration database — keys (directories), values (typed data), and symbolic links, exposed through virtual roots:

| Root | Real backing |
|------|--------------|
| `HKLM\SYSTEM` | `%SystemRoot%\System32\config\SYSTEM` |
| `HKLM\SOFTWARE`, `SAM`, `SECURITY` | files of the same names in `config\` |
| `HKU\<SID>` | per-user `NTUSER.DAT` |
| `HKU\<SID>_Classes` | per-user `UsrClass.dat` |
| `HKCR` | merged view: HKLM\Software\Classes + HKCU classes |
| `HKCU` | alias of the logon session's user key |

Value types: `REG_SZ`/`EXPAND_SZ`/`MULTI_SZ`, `REG_DWORD`/`QWORD`, `REG_BINARY`, and special behaviors (`REG_LINK`, `REG_NONE`).

## 9.2 Hives, Bins & Cells — On-Disk Format

```text
Hive file (%SystemRoot%\System32\config\SYSTEM)
├── Base block (0x1000 bytes) — signature "regf", timestamps, root-cell index
└── Hive BINS (4096-byte units), each containing CELLS
      cell = { size field (negative ⇒ free), data }
      signatures inside cells:
        "nk"  key node (name, parent, timestamps, values/subkey list refs)
        "vk"  value (name, type, data or data-cell ref)
        "lh"/"lf"/"li"  subkey index lists (hash lists / fast index)
        "sk"  security descriptor cell (shared across keys)
        "db"  big-data proxy (values larger than a threshold)
```

- An `HCELL_INDEX` is a 32-bit hive-relative locator (which bin + offset inside it) — that is how the CM addresses anything without holding pointers.
- **Dirty regions** of the hive are flushed by the lazy writer; `SYSTEM` hive backups live as `.LOG1/.LOG2`.

## 9.3 Configuration Manager (CM) Architecture

```mermaid
flowchart LR
    API["🔧 Reg* / Nt* registry APIs"]:::api
    CM["🏛️ Configuration Manager<br/>(ntoskrnl)"]:::cm
    KCB["🗂️ Key control blocks (KCB)<br/>fast key-path cache"]:::kcb
    KO["🎯 Key OBJECT (\\REGISTRY tree)<br/>via Object Manager"]:::ko
    CACHE["💾 Hive storage cached<br/>in paged pool"]:::c
    HIVE["📀 Hive files on disk<br/>(bins/cells)"]:::h

    API --> CM
    CM --> KCB
    CM --> KO
    CM --> CACHE
    CACHE --> HIVE

    classDef api fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef cm  fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef kcb fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef ko  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef c   fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef h   fill:#935116,stroke:#f5b041,color:#ffffff
```

- Key objects are regular objects in a `\REGISTRY` namespace (see [07 — Object Manager](07-object-manager-sync.md) — handles, access masks like `KEY_SET_VALUE`, auditing).
- **KCBs** cache the canonical path + index hints; path parsing is the CM's hot path, which is why key-name casing/symlink oddities show up in callbacks.

## 9.4 Registry APIs

| Task | Win32 | Native |
|------|-------|--------|
| Open/create | `RegOpenKeyExW`, `RegCreateKeyExW` | `NtOpenKey`, `NtCreateKey` |
| Read/write values | `RegQueryValueExW`, `RegSetValueExW` | `NtQueryValueKey`, `NtSetValueKey` |
| Enumerate | `RegEnumKeyExW`, `RegEnumValueW` | `NtEnumerateKey`, `NtEnumerateValueKey` |
| Delete | `RegDeleteKeyW`, `RegDeleteTreeW` | `NtDeleteKey` |
| Watch | `RegNotifyChangeKeyValue` | `NtNotifyChangeKey` |

```c
// Native read — note the double-call pattern for variable-size data
KEY_VALUE_PARTIAL_INFORMATION* info = NULL; ULONG sz = 0;
NtQueryValueKey(hKey, &name, KeyValuePartialInformation, NULL, 0, &sz);   // size probe
info = malloc(sz);
NtQueryValueKey(hKey, &name, KeyValuePartialInformation, info, sz, &sz);
```

## 9.5 Transactional Registry (TxR)

TxR wraps registry changes in **KTM transactions** (Kernel Transaction Manager): open a transacted key, make changes, commit/rollback atomically. Largely dormant in modern Windows (and its file-system sibling TxF is deprecated) — know it for forensics: transaction metadata can linger.

## 9.6 Registry Callbacks (`CmRegisterCallbackEx`)

```c
NTSTATUS CallbackCb(PVOID Context, PVOID Arg1, PVOID Arg2)
{
    REG_NOTIFY_CLASS notify = (REG_NOTIFY_CLASS)(ULONG_PTR)Arg1;

    switch (notify) {
    case RegNtPreCreateKeyEx: {
        PREG_CREATE_KEY_INFORMATION info = (PREG_CREATE_KEY_INFORMATION)Arg2;
        // inspect info->CompleteObject, info->CompleteName
        // return STATUS_ACCESS_DENIED to veto
        break;
    }
    case RegNtPreSetValueKey: {
        PREG_SET_VALUE_KEY_INFORMATION info = (PREG_SET_VALUE_KEY_INFORMATION)Arg2;
        // info->ValueName, info->Type, info->Data, info->DataSize
        break;
    }
    }
    return STATUS_SUCCESS;
}

CmRegisterCallbackEx(CallbackCb, &altitude, DriverObject, ctx, &cookie, NULL);
```

- Events span pre/post create/open/set/delete/query/rename — the registry-watching backbone of EDRs.
- The callback runs at `PASSIVE_LEVEL`; heavy work should be queued, not done inline.
- The driver provides its own **altitude** string; ordering across AV/EDR products follows it.

## 9.7 Persistence Locations (Forensic View)

Classic autostart registry locations to know *cold* (audit/forensics staples):

| Location | Meaning |
|----------|---------|
| `HKCU\...\Explorer\User Shell Folders` | startup-folder redirection (logon launch via redirected shell folders) |
| `HKLM/HKCU\...\CurrentVersion\Run`, `RunOnce` | per-machine/per-user launch |
| `HKLM\SYSTEM\CurrentControlSet\Services` | drivers & services (Start=2 auto) |
| `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\<exe>` `Debugger` value | silent-process-launch hijack |
| `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon` — `Shell`, `Userinit` | logon shell chain |
| `HKLM\SOFTWARE\Microsoft\Active Setup\Installed Components` | per-user one-time run |
| `HKLM\...\Lsa` / SecurityProviders / `AppInit_DLLs` | library-based persistence (hardened on modern builds) |

## 9.8 Registry Virtualization & WoW64 Redirection

- **UAC file/registry virtualization** (legacy 32-bit apps writing HKLM without rights): writes are redirected to a per-user *virtual store* — transparent until you diff two views.
- **WoW64 registry redirection:** 32-bit processes see `HKLM\Software\Classes` and `HKLM\Software` sub-trees remapped through **`Wow6432Node`**; `RegDisableReflectionKey`/shared keys exist for exceptions. A 64-bit tool auditing "what did the 32-bit app change?" must check both views.

## 9.9 Hive Parsing & Forensics

Offline hive analysis (from an acquired image or `config\` copies):

1. Parse base block (`regf`) → root cell index → walk bins/cells.
2. Walk `nk` records → `vk` values; recover deleted keys via unallocated-cell carving.
3. High-value artifacts: `SYSTEM\CurrentControlSet\Services` (drivers), `SOFTWARE\Microsoft\Windows\CurrentVersion\Run`, `NTUSER\...\Explorer\ComDlg32` (file dialogs), `AppCompatFlags\Layers` (shims), ShimCache/AmCache (execution evidence, file-based but registry-derived).

> 💡 Timestamps inside `nk` records are FILETIMEs in UTC — and keys *update* their last-write time on child creation, a free timeline source.

---

> 🔗 **Next:** [10 — Security Subsystem](10-security-subsystem.md) — SIDs, tokens, the access-check algorithm and the modern kernel trust stack.
