# 🛡️ 10 — Security Subsystem

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | SIDs · `_TOKEN` deep dive · ACLs/ACEs · `SeAccessCheck` · integrity/UAC · LSASS · AppContainer · Code Integrity · auditing |
| 🔗 Prev | [09 — Registry Internals](09-registry-internals.md) · **Next:** [11 — PE, Loader & Services](11-pe-loader-services.md) |

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 10.1 | [Principals & SIDs](#101-principals--sids) |
| 10.2 | [`_TOKEN` Deep Dive](#102-_token-deep-dive) |
| 10.3 | [ACLs, ACEs & Security Descriptors](#103-acls-aces--security-descriptors) |
| 10.4 | [`SeAccessCheck` — The Security Reference Monitor](#104-seaccesscheck--the-security-reference-monitor) |
| 10.5 | [Integrity Levels & UAC](#105-integrity-levels--uac) |
| 10.6 | [LSASS Architecture](#106-lsass-architecture) |
| 10.7 | [AppContainer Sandbox](#107-appcontainer-sandbox) |
| 10.8 | [Code Integrity (DSE, KMCS, HVCI, WDAC)](#108-code-integrity-dse-kmcs-hvci-wdac) |
| 10.9 | [Auditing & SACL](#109-auditing--sacl) |

---

## 10.1 Principals & SIDs

A **SID** (Security Identifier) is the immutable identity of a principal — user, group, machine, capability:

```text
S - 1 - 5 - 21-1004336348-1177238915-682003330 - 1001
    │   │   │                                │      └─ RID (relative id)
    │   │   └─ subauthorities (domain/machine)
    │   └─ identifier authority (5 = NT authority)
    └─ revision

Well-known SIDs (memorize these):
  S-1-1-0   Everyone
  S-1-5-11  Authenticated Users
  S-1-5-18  LOCAL SYSTEM
  S-1-5-32-544   BUILTIN\Administrators
  S-1-16-8192    Mandatory Label — Medium integrity
```

```c
// Anatomy in code — the SID structure behind the string
typedef struct _SID {
    BYTE  Revision;
    BYTE  SubAuthorityCount;
    SID_IDENTIFIER_AUTHORITY IdentifierAuthority;   // 48-bit authority
    ULONG SubAuthority[1];                          // RID last
} SID, *PSID;

LPSTR text; ConvertSidToStringSidA(pSid, &text);    // canonical printing
```

## 10.2 `_TOKEN` Deep Dive

Every process carries a **primary token** (`EPROCESS.Token`, see [03 — Processes](03-process-internals.md)); every thread may temporarily carry an **impersonation token**. The token is the kernel's answer to "who are you, and what may you do?"

```mermaid
flowchart TB
    T["🎫 _TOKEN (kernel object)"]:::tok

    subgraph IDS ["Identity"]
        SID["UserAndGroups<br/>array of SIDs — user + groups"]:::sid
        AUTH["TokenId · AuthenticationId<br/>(logon session id)"]:::auth
        IL["IntegrityLevel<br/>Untrusted 0x0 · Low 0x1000 · Medium 0x2000<br/>High 0x3000 · System 0x4000"]:::il
    end

    subgraph PRIV ["Privileges (SEP_TOKEN_PRIVILEGES)"]
        PRESENT["Present (bitmask)"]:::pv
        ENABLED["Enabled (bitmask)"]:::pv
        DEF["EnabledByDefault (bitmask)"]:::pv
    end

    subgraph FLAGS2 ["Modifiers"]
        REST["Restricted (second SID list — second pass checks)"]:::fl
        TYPE["TokenType: Primary / Impersonation<br/>(ImpersonationLevel: Anonymous·Identify·Impersonate·Delegation)"]:::fl
        CAPS["Capabilities (AppContainer SIDs, §10.7)"]:::fl
    end

    T --> IDS
    T --> PRIV
    T --> FLAGS2

    classDef tok  fill:#6c3483,stroke:#d2b4de,color:#ffffff
    classDef sid  fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef auth fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef il   fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef pv   fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef fl   fill:#21618c,stroke:#aed6f1,color:#ffffff
```

Privileges are **bit positions** in three 64-bit masks (`Present/Enabled/EnabledByDefault`). The famous ones:

| Privilege | Value | What it buys |
|-----------|:-----:|--------------|
| `SeDebugPrivilege` | 20 | open *any* process/thread regardless of DACL (the researcher's key) |
| `SeTcbPrivilege` | 7 | "trusted computer base" — act as the OS itself (create tokens) |
| `SeAssignPrimaryTokenPrivilege` | 3 | spawn a process with an arbitrary primary token |
| `SeLoadDriverPrivilege` | 10 | load kernel drivers |
| `SeBackupPrivilege` / `SeRestorePrivilege` | 17 / 18 | bypass DACLs for read/write (file system) |
| `SeImpersonatePrivilege` | 29 | impersonate another user's token (service-account classic) |

```c
// User mode: is SeDebugPrivilege ENABLED in my token?
BOOL HasDebugPrivilege(HANDLE hTok)
{
    LUID debugLuid = { 20, 0 };                       // SeDebugPrivilege = LUID 20
    PRIVILEGE_SET ps = { 0 };
    ps.PrivilegeCount = 1;
    ps.Control = PRIVILEGE_SET_ALL_NECESSARY;
    ps.Privilege[0].Luid = debugLuid;
    ps.Privilege[0].Attributes = 0;

    BOOL has = FALSE;
    PrivilegeCheck(hTok, &ps, &has);                  // → NtPrivilegeCheck → SePrivilegeCheck
    return has;                                       // checks the Enabled mask, bit 20
}
```

```c
// Kernel side — the same question, answered inside the kernel
LUID debugLuid = { 20, 0 };
BOOLEAN allowed = SeSinglePrivilegeCheck(debugLuid, KeGetPreviousMode());
// KeGetPreviousMode() → UserMode or KernelMode: WHERE did the request come from?
```

- **`EPROCESS.Token`** is an `EX_FAST_REF` (see [03 — Processes](03-process-internals.md)): strip the low nibble before dereferencing.
- Impersonation: a thread adopts a client token for a call (`ImpersonateNamedPipeClient`, RPC/ALPC impersonation, `SetThreadToken`) — the reason `SeImpersonatePrivilege` is *the* service-account privilege.
- **Adjusting** privileges (`AdjustTokenPrivileges`) only moves bits between `Enabled`/`Disabled` *if already present* — presence requires the logon to have granted it.

## 10.3 ACLs, ACEs & Security Descriptors

```text
SECURITY_DESCRIPTOR (SD)
├── Owner SID            ── who can rewrite the DACL (owner implicit rights)
├── Group SID            ── POSIX-style group
├── DACL (Discretionary) ── ordered ACE list: who gets/denies what access mask
└── SACL (System)        ── audit ACEs (what to log, §10.9)

ACE = { Type (ALLOW / DENY / SYSTEM_AUDIT / MANDATORY_LABEL),
        Flags (inheritance), AccessMask, SID }
```

- ACLs are evaluated **in stored order** (well-formed ACLs put deny ACEs first); one ordered pass, §10.4.
- **Inheritance flags** propagate ACEs to children (containers → contents); the registry and file systems lean on this heavily.
- NTFS stores shared SDs centrally (`$Secure`, see [08 — I/O](08-io-filesystem.md)); the object manager stores them in the object's security optional header (see [07 — Objects](07-object-manager-sync.md)).

## 10.4 `SeAccessCheck` — The Security Reference Monitor

This is *the* function that decides kernel security, and its algorithm is short enough to internalize fully:

```mermaid
flowchart TB
    S["🔍 SeAccessCheck<br/>inputs: TOKEN · SECURITY_DESCRIPTOR (DACL)<br/>DESIRED_ACCESS · previous mode"]:::s

    S --> M
    M{"Previous mode == KernelMode?"}:::m
    M -- "yes" --> GRANT["✅ Access granted<br/>(kernel is trusted by definition)"]:::g
    M -- "no" --> LOOP

    subgraph LOOP ["Evaluate DACL ACEs IN ORDER (one pass)"]
        direction TB
        A1["ACE = ACCESS_DENIED and SID matches token user/groups?"]:::d
        A1 -- "and desired access intersects the deny mask" --> DENY["❌ DENY — stop, access fails"]:::df
        A1 -- "no match" --> A2
        A2["ACE = ACCESS_ALLOWED and SID matches?"]:::a
        A2 -- "match" --> GR["granted = granted OR ace mask"]:::gr
        A2 -- "no" --> NEXT["next ACE..."]:::n
    end

    GR --> FIN
    GRANT --> FIN
    NEXT --> FIN
    FIN{"desired subset of granted?<br/>(plus owner implicit rights?)"}:::f
    FIN -- "yes" --> OK["✅ STATUS_ACCESS_GRANTED<br/>+ return granted mask"]:::g
    FIN -- "no" --> NO["🚫 STATUS_ACCESS_DENIED"]:::df

    classDef s  fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef m  fill:#b7950b,stroke:#f7dc6f,color:#ffffff
    classDef g  fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef d  fill:#7b241c,stroke:#f1948a,color:#ffffff
    classDef df fill:#943126,stroke:#f5b7b1,color:#ffffff
    classDef a  fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef gr fill:#1e8449,stroke:#a9dfbf,color:#ffffff
    classDef n  fill:#5d6d7e,stroke:#d5d8dc,color:#ffffff
    classDef f  fill:#1a5276,stroke:#aed6f1,color:#ffffff
```

The non-obvious details researchers actually get bitten by:

- **One ordered pass.** Deny-ACEs do not "go first" magically — the DACL is evaluated *in stored order* (canonical ACLs store denies first).
- **`Owner Rights` SID** can reduce what even the owner gets.
- **Restricted tokens** run the *entire check a second time* against the restricted-SID list; final access must pass **both** passes (this is what `CreateRestrictedToken` produces — sandboxing's kernel primitive).
- **Integrity policy** is checked separately from the DACL (§10.5: `No-Write-Up` blocks writes from lower to higher).
- Kernel callers must pass the correct **previous mode** (`KeGetPreviousMode`, see [04 — Threads](04-threads-scheduling.md)) — `Zw*` from a driver gets `KernelMode` semantics; `Nt*` preserves the caller's mode. Confusing the two is a classic vulnerability pattern.

## 10.5 Integrity Levels & UAC

- **Integrity levels** (from Vista): Untrusted `< Low `< Medium `< High `< System. The token's mandatory label + **policy** (`No-Write-Up`, `No-Read-Up`, `No-Execute-Up`) implement Mandatory Integrity Control: *lower can read, never write, unless the label allows*.
- **UAC** is the user-facing machinery: administrators log in with a **split token** — full admin token + a *filtered* token (admin group marked deny-only, privileges stripped) used for the normal desktop. Elevation (`RunAs`, consent UI) starts a process with the *full* token.
- Practical consequence: a Medium-IL process cannot write to a *higher*-IL (e.g., High-IL) process's objects even if the DACL allows — integrity is checked on top of the DACL. (Same-level writes remain purely DACL-governed — which is why Medium-to-Medium process injection is unremarkable.)

## 10.6 LSASS Architecture

```mermaid
flowchart TB
    WIN["🪟 winlogon / logon UI"]:::w
    LSASS["🏛️ lsass.exe (LSA server)<br/>· authentication policy engine<br/>· credential storage<br/>· security packages host"]:::l
    SAM["🗃️ SAM database<br/>(local users, via SAM RPC)"]:::s
    PKG["🧩 Authentication packages / SSPs<br/>MSV1_0 (NTLM) · Kerberos · Negotiate"]:::p
    VTL["🔒 PPL: lsass as Protected Process Light<br/>(+ Credential Guard → secrets in VTL1, see 01 — Architecture)"]:::v

    WIN -- "LsaLogonUser (ALPC)" --> LSASS
    LSASS --> PKG
    PKG --> SAM
    LSASS --- VTL

    classDef w fill:#1a5276,stroke:#aed6f1,color:#ffffff
    classDef l fill:#4a235a,stroke:#d7bde2,color:#ffffff
    classDef s fill:#7d6608,stroke:#f7dc6f,color:#ffffff
    classDef p fill:#117864,stroke:#a3e4d7,color:#ffffff
    classDef v fill:#7b241c,stroke:#f1948a,color:#ffffff
```

- **LSASS** validates logons (via authentication packages), enforces local policy, and *stores* credential material for SSO (hashes/tickets in memory).
- Its local API is **ALPC/RPC** — you cannot just `OpenProcess` it: modern builds run it as **PPL** (see [03 — Processes](03-process-internals.md)) and hardened builds move secrets to VTL1 (Credential Guard).
- Historical hardening timeline (relevant for detection engineering): WDigest plaintext caching disabled by default (8.1+), LSASS PPL available (8.1+), Credential Guard (10/11 enterprise) — each closed one memory-scraping technique class.

## 10.7 AppContainer Sandbox

**AppContainer** is the UWP/modern-app sandbox: a process gets a **lowbox token** — a normal token *plus* capability SIDs (`S-1-15-3-...`) and empty default rights:

- **Deny-by-default network/file/device access**: nothing reachable unless an ACE grants it to the container SID or a capability SID.
- **Named-object isolation**: the container gets a *private* `\Sessions\...\AppContainerNamedObjects` view — `CreateEvent("X")` inside a container does not see the global "X".
- The SD gains `App Container ACEs` (mandatory + capability checks) — `AccessChk`/`icacls` render them as `AC` entries.
- Breakout research = finding a capability-ACE'd resource that smuggles more rights than intended (each capability — `internetClient`, `picturesLibrary`... — is a documented contract).

## 10.8 Code Integrity (DSE, KMCS, HVCI, WDAC)

| Mechanism | Layer | What it enforces |
|-----------|-------|------------------|
| **DSE** (Driver Signature Enforcement) | `ci.dll` | Kernel drivers must be signed; x64 has no unsigned-driver option (except test-signing mode) |
| **KMCS** | `ci.dll` | Kernel-mode code signing policy: WHQL/attestation certs; SHA-2 era rules |
| **HVCI** | VTL1 (see [01 — Architecture](01-architecture-foundations.md)) | Every kernel page validated before execute — kernel becomes W^X |
| **WDAC** | Policy + `ci.dll` | Code-integrity *policy* for user + kernel: which binaries may run at all |

- `bcdedit /set testsigning on` (with a test-signed catalog) is the sanctioned research path; HVCI must be *off* for test-signed drivers.
- **Research relevance:** exploit chains that used to end with "load a signed-vulnerable driver" (BYOVD) now fight signing/revocation lists and WDAC — driver provenance is part of the threat model (see [02 — User vs Kernel](02-user-mode-vs-kernel-mode.md)).

## 10.9 Auditing & SACL

- **SACL** ACEs (`SYSTEM_AUDIT_*`) tell the SRM what to log: failures/successes per access mask per SID.
- Audit policy (`AuditPol`, Local Security Policy) gates categories: logon, object access, process creation...
- Events worth memorizing: **4624** (logon), **4688** (process creation — with command line when enabled), **4663** (object access), **4698** (scheduled task), **7045** (service installed).
- Kernel side, `SeAccessCheck` failures *and* successes feed the audit pipeline via the SACL — which is why the access-check diagram (§10.4) shows one path for both.

> 🔥 **Researcher's lens:** the token is the *destination* of classic LPE (overwrite `EPROCESS.Token` → inherit a system token), and the *gate* for everything else (every `OpenProcess`, `CreateFile`, device open is an `SeAccessCheck`). Memory corruption gives you the primitive; the token decides what that primitive is worth.

---

> 🔗 **Next:** [11 — PE, Loader & Services](11-pe-loader-services.md) — the file format, the user-mode loader, and the service machinery.
