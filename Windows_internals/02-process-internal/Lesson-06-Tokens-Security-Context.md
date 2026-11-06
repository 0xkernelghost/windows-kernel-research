# Lesson 06 — Tokens & Security Context (Intro)

> **Goal**: introduce primary tokens, impersonation tokens, the security context of a process, and prepare for the deep dive in Module 08.

---

## Token = Security Identity

![Token Architecture](assets/Lesson-06-token-architecture.svg)

Every process has a **primary token** — the kernel object that defines who the process "is" for access control purposes:

- User SID + group SIDs.
- Privileges enabled/disabled.
- Integrity Level.
- Logon session ID.
- Pointer in `EPROCESS.Token` (an `EX_FAST_REF`).

The token object is `_TOKEN` in the kernel, allocated from non-paged pool with tag `Toke`. Beyond the obvious fields, it carries a `TokenId` (`LUID` assigned at creation), an `AuthenticationId` (the logon session `LUID` — same across every token from a given logon), and an `ImpersonationLevel` for impersonation tokens. The `_SEP_TOKEN_PRIVILEGES` substructure holds three 64-bit bitmasks (`Present`, `Enabled`, `EnabledByDefault`) because privileges have well-known LUIDs that fit in one bit position each. Token cloning — `NtDuplicateToken` — bumps the token reference count and copies the `_TOKEN` body, but the group/privilege/restricted-SID arrays are shared and ref-counted independently. This is why a `CreateRestrictedToken` call on a parent token doesn't break the parent: it allocates a new token with new SID/privilege arrays that intersect-or-deny the parent's.

A thread can also have an **impersonation token** — the kernel uses this token (instead of the primary) for any access check the thread does. Used by services to act as the user. The check happens in `SeAccessCheck`: the kernel reads `KTHREAD.ClientSecurity.ClientToken` first; if `NULL` it falls back to `EPROCESS.Token`. The `ClientToken` is itself an `EX_FAST_REF`, so the same low-bit-mask rule applies.

```c
// "Run this code as the impersonated user":
ImpersonateLoggedOnUser(hUserToken);
// access check uses hUserToken
RevertToSelf();
```

---

## Token Types

```c
typedef enum {
    TokenPrimary       = 1,      // can be assigned to a process
    TokenImpersonation = 2       // can impersonate a thread
} TOKEN_TYPE;

typedef enum {
    SecurityAnonymous,           // server cannot identify
    SecurityIdentification,      // server can identify
    SecurityImpersonation,       // server can act locally
    SecurityDelegation           // server can act remotely (Kerberos)
} SECURITY_IMPERSONATION_LEVEL;
```

`DuplicateTokenEx` converts between Primary and Impersonation:

```c
HANDLE primary;
DuplicateTokenEx(impersonationToken,
    TOKEN_ALL_ACCESS, NULL,
    SecurityImpersonation,
    TokenPrimary,
    &primary);
```

---

## Privileges

A token has a list of `SE_*` privileges (each can be enabled or disabled):

- **SeDebugPrivilege** — bypass DACL check on `OpenProcess` (god mode for PIDs).
- **SeImpersonatePrivilege** — impersonate other accounts.
- **SeAssignPrimaryTokenPrivilege** — set primary token of a child process.
- **SeBackupPrivilege** / **SeRestorePrivilege** — bypass file ACLs for backup/restore.
- **SeLoadDriverPrivilege** — load kernel drivers.
- **SeTakeOwnershipPrivilege** — claim ownership of objects.

Adjust:

```c
TOKEN_PRIVILEGES tp = {1};
tp.Privileges[0].Luid = LookupPrivilegeValue("SeDebugPrivilege");
tp.Privileges[0].Attributes = SE_PRIVILEGE_ENABLED;
AdjustTokenPrivileges(hToken, FALSE, &tp, sizeof(tp), NULL, NULL);
```

Privilege adjustment is also where EDRs install some of their loudest hooks. `NtAdjustPrivilegesToken` is the only path to enabling `SeDebugPrivilege`, `SeLoadDriverPrivilege`, or `SeTakeOwnershipPrivilege` — all classic precursors to credential theft or driver-loading attacks. ETW's Threat-Intelligence provider emits an event whenever `SeDebugPrivilege` is enabled, and many EDRs surface this directly. A subtle gotcha: `AdjustTokenPrivileges` returns `TRUE` even when `GetLastError()` is `ERROR_NOT_ALL_ASSIGNED` — the call succeeded at the API level but the privilege wasn't actually toggled because the token doesn't have it in its `Present` mask. Always check both the return value and `GetLastError()`.

---

## Integrity Levels (Overview)

Each token also has a mandatory integrity level (MIL) SID:

| Level | SID | Use |
|---|---|---|
| Untrusted | `S-1-16-0` | |
| Low | `S-1-16-4096` | IE Protected Mode, AppContainer |
| Medium | `S-1-16-8192` | Default user |
| Medium Plus | `S-1-16-8448` | |
| High | `S-1-16-12288` | Admin elevated |
| System | `S-1-16-16384` | Services |
| Protected | `S-1-16-20480` | PPL |

Default policy: **NoWriteUp** — process cannot write to objects with higher IL. Detailed in Module 08 Lesson 04.

---

## Common Operations

```c
HANDLE hToken;
OpenProcessToken(hProc, TOKEN_QUERY | TOKEN_DUPLICATE | TOKEN_ASSIGN_PRIMARY, &hToken);

// query info:
TOKEN_USER user;  DWORD sz;
GetTokenInformation(hToken, TokenUser, &user, sizeof(user), &sz);

// duplicate as primary:
HANDLE hDup;
DuplicateTokenEx(hToken, TOKEN_ALL_ACCESS, NULL,
    SecurityImpersonation, TokenPrimary, &hDup);

// spawn process as user (needs SeAssignPrimaryTokenPrivilege):
CreateProcessAsUserW(hDup, L"cmd.exe", NULL, ...);

// or as impersonation (needs SeImpersonatePrivilege):
CreateProcessWithTokenW(hDup, 0, L"cmd.exe", NULL, ...);
```

---

## Linked Tokens (UAC)

When an admin user logs in with UAC enabled:

1. LSA creates a **filtered token** (Medium IL, Admins removed) → primary token of all child processes.
2. LSA also creates a **linked token** (full High, Admins enabled) → kept linked.

Get the linked token from a Medium-IL process:

```c
DWORD sz;
TOKEN_LINKED_TOKEN linked;
GetTokenInformation(hToken, TokenLinkedToken, &linked, sizeof(linked), &sz);
HANDLE hHigh = linked.LinkedToken;
```

---

## Token Stealing — The Classic

If you have `SeImpersonatePrivilege`:

1. Open a SYSTEM-owned process: `OpenProcess(MAXIMUM_ALLOWED, FALSE, sysPid)`.
2. `OpenProcessToken(hProc, TOKEN_DUPLICATE, &hSysTok)`.
3. `DuplicateTokenEx(..., SecurityImpersonation, TokenPrimary, &hDup)`.
4. `CreateProcessWithTokenW(hDup, ..., L"cmd.exe", ...)`.

Now you have a SYSTEM cmd.

**PPL processes cannot have their tokens stolen this way** (handle access denied).

---

## APIs to Remember

| API | Use |
|---|---|
| `OpenProcessToken` / `OpenThreadToken` | Get token handle |
| `GetTokenInformation` / `SetTokenInformation` | Query/set fields |
| `AdjustTokenPrivileges` / `AdjustTokenGroups` | Toggle |
| `DuplicateTokenEx` | Copy & convert |
| `ImpersonateLoggedOnUser` / `RevertToSelf` | Impersonation |
| `CreateRestrictedToken` | Filtered token |
| `CreateProcessAsUserW` | Spawn with primary |
| `CreateProcessWithTokenW` | Spawn with impersonation |
| `LogonUserW` | Login → primary token |
| `WTSQueryUserToken` | Get logged-on session token |

Native equivalents: `NtOpenProcessToken`, `NtAdjustPrivilegesToken`, `NtFilterToken`, `NtCreateLowBoxToken` (AppContainer).

---

## Code in Practice — whoami_lite.cpp

The canonical first step in any token-aware tool is "who am I?" — open the current process token, query `TokenUser`, and resolve the SID to a name. The snippet adds two follow-on queries (`TokenIntegrityLevel` and `TokenElevation`) so the same program tells you not just who you are but how trusted the kernel considers you. Useful as a launcher's pre-flight check.

```cpp
// cl /EHsc whoami_lite.cpp /link advapi32.lib
#include <windows.h>
#include <sddl.h>
#include <stdio.h>

#pragma comment(lib, "advapi32.lib")

static void print_user(HANDLE token) {
    DWORD sz = 0;
    GetTokenInformation(token, TokenUser, NULL, 0, &sz);
    TOKEN_USER* tu = (TOKEN_USER*)malloc(sz);
    if (!tu) return;
    if (GetTokenInformation(token, TokenUser, tu, sz, &sz)) {
        LPWSTR sidStr = NULL;
        ConvertSidToStringSidW(tu->User.Sid, &sidStr);
        WCHAR name[256], domain[256];
        DWORD nameLen = 256, domLen = 256;
        SID_NAME_USE use;
        if (LookupAccountSidW(NULL, tu->User.Sid, name, &nameLen,
                              domain, &domLen, &use)) {
            wprintf(L"User : %s\\%s\n", domain, name);
        }
        wprintf(L"SID  : %s\n", sidStr);
        LocalFree(sidStr);
    }
    free(tu);
}

static void print_integrity(HANDLE token) {
    DWORD sz = 0;
    GetTokenInformation(token, TokenIntegrityLevel, NULL, 0, &sz);
    TOKEN_MANDATORY_LABEL* tml = (TOKEN_MANDATORY_LABEL*)malloc(sz);
    if (!tml) return;
    if (GetTokenInformation(token, TokenIntegrityLevel, tml, sz, &sz)) {
        DWORD rid = *GetSidSubAuthority(tml->Label.Sid,
            (DWORD)(UCHAR)(*GetSidSubAuthorityCount(tml->Label.Sid) - 1));
        const wchar_t* lbl = L"?";
        if (rid < 0x1000) lbl = L"Untrusted";
        else if (rid < 0x2000) lbl = L"Low";
        else if (rid < 0x3000) lbl = L"Medium";
        else if (rid < 0x4000) lbl = L"High";
        else lbl = L"System";
        wprintf(L"IL   : %s (RID 0x%04lX)\n", lbl, rid);
    }
    free(tml);
}

int wmain(void) {
    HANDLE token;
    if (!OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &token)) {
        wprintf(L"OpenProcessToken: %lu\n", GetLastError());
        return 1;
    }
    print_user(token);
    print_integrity(token);

    TOKEN_ELEVATION elev = {};
    DWORD sz = sizeof(elev);
    if (GetTokenInformation(token, TokenElevation, &elev, sz, &sz))
        wprintf(L"Elev : %s\n", elev.TokenIsElevated ? L"yes" : L"no");

    CloseHandle(token);
    return 0;
}
```

**What to look for**: run unelevated, then run elevated (right-click → "Run as administrator"). The unelevated run shows Medium IL and `Elev: no`; the elevated run shows High IL and `Elev: yes`. The SID is identical across both — UAC produces two tokens for the same user. Now run as SYSTEM (e.g., via `psexec -s -i`): you'll see RID `0x4000` and the SID becomes `S-1-5-18`. The IL RID is what `EPROCESS->Token` ultimately encodes via the mandatory label group, and it is the byte Mimikatz manipulates when "elevating" by editing the token group list in memory.

---

## `_TOKEN` Structure (Win11 24H2)

```
+0x000 TokenSource            : _TOKEN_SOURCE         // 12 bytes (SourceName[8] + SourceIdentifier LUID)
+0x010 TokenId                : _LUID                 // unique per-token (PsCreateTokenLuid++)
+0x018 AuthenticationId       : _LUID                 // logon session id (matches LSA logon)
+0x020 ParentTokenId          : _LUID                 // tokens duplicated from a parent share this
+0x028 ExpirationTime         : _LARGE_INTEGER        // future-use; nearly always max
+0x030 TokenLock              : Ptr64 _ERESOURCE
+0x038 ModifiedId             : _LUID                 // bumped on AdjustTokenPrivileges/Groups
+0x040 Privileges             : _SEP_TOKEN_PRIVILEGES // {Present, Enabled, EnabledByDefault} (3x 64-bit)
+0x058 AuditPolicy            : _SEP_AUDIT_POLICY
+0x078 SessionId              : ULONG                 // WTS session
+0x07c UserAndGroupCount      : ULONG
+0x080 RestrictedSidCount     : ULONG
+0x084 VariableLength         : ULONG
+0x088 DynamicCharged         : ULONG                 // bytes reserved for default DACL / primary group
+0x08c DynamicAvailable       : ULONG
+0x090 DefaultOwnerIndex      : ULONG                 // which UserAndGroups[] is the owner
+0x098 UserAndGroups          : Ptr64 _SID_AND_ATTRIBUTES   // array; [0] is the user SID
+0x0a0 RestrictedSids         : Ptr64 _SID_AND_ATTRIBUTES
+0x0a8 PrimaryGroup           : Ptr64 _SID
+0x0b0 DynamicPart            : Ptr64 ULONG
+0x0b8 DefaultDacl            : Ptr64 _ACL
+0x0c0 TokenType              : _TOKEN_TYPE           // Primary=1, Impersonation=2
+0x0c4 ImpersonationLevel     : _SECURITY_IMPERSONATION_LEVEL
+0x0c8 TokenFlags             : ULONG                 // see bitfield below
+0x0cc TokenInUse             : UCHAR                 // attached to a process/thread
+0x0d0 IntegrityLevelIndex    : ULONG                 // index into UserAndGroups[] for the IL SID
+0x0d4 MandatoryPolicy        : ULONG                 // NoWriteUp / NewProcessMin
+0x0d8 LogonSession           : Ptr64 _SEP_LOGON_SESSION_REFERENCES
+0x0e0 OriginatingLogonSession: _LUID
+0x0e8 SidHash                : _SID_AND_ATTRIBUTES_HASH   // O(1) IsTokenMember
+0x168 RestrictedSidHash      : _SID_AND_ATTRIBUTES_HASH
+0x1e8 pSecurityAttributes    : Ptr64 _AUTHZBASEP_SECURITY_ATTRIBUTES_INFORMATION  // claims
+0x1f0 Package                : Ptr64 Void           // AppContainer package SID
+0x1f8 Capabilities           : Ptr64 _SID_AND_ATTRIBUTES
+0x200 CapabilityCount        : ULONG
+0x208 CapabilitiesHash       : _SID_AND_ATTRIBUTES_HASH
+0x288 LowboxNumberEntry      : Ptr64 _SEP_LOWBOX_NUMBER_ENTRY  // AppContainer slot
+0x290 LowboxHandlesEntry     : Ptr64 _SEP_LOWBOX_HANDLES_ENTRY
+0x298 pClaimAttributes       : Ptr64 _AUTHZBASEP_CLAIMS_ATTRIBUTES
+0x2a0 TrustLevelSid          : Ptr64 _SID            // VBS trustlet SID (Win10+)
+0x2a8 TrustLinkedToken       : Ptr64 _TOKEN
+0x2b0 IntegrityLevelSidValue : Ptr64 _SID
+0x2b8 TokenSidValues         : Ptr64 _SEP_CACHED_SIDS
```

---

## TokenFlags Bits

| Bit | Constant | Meaning |
|---|---|---|
| `0x1` | `TOKEN_HAS_TRAVERSE_PRIVILEGE` | Bypass-traverse-checking optimisation |
| `0x2` | `TOKEN_HAS_BACKUP_PRIVILEGE` | Cached so `SeAccessCheck` can short-circuit |
| `0x4` | `TOKEN_HAS_RESTORE_PRIVILEGE` | Same |
| `0x8` | `TOKEN_HAS_ADMIN_GROUP` | Caller is local admin |
| `0x10` | `TOKEN_IS_RESTRICTED` | `CreateRestrictedToken` applied |
| `0x20` | `TOKEN_SESSION_NOT_REFERENCED` | Special session-less |
| `0x40` | `TOKEN_SANDBOX_INERT` | Skips AppLocker/SAFER |
| `0x80` | `TOKEN_HAS_IMPERSONATE_PRIVILEGE` | Cached `SeImpersonate` |
| `0x100` | `TOKEN_VIRTUALIZE_ALLOWED` | UAC file/registry virtualisation |
| `0x200` | `TOKEN_VIRTUALIZE_ENABLED` | Virtualisation currently active |
| `0x400` | `TOKEN_IS_FILTERED` | Filtered token (UAC linked-token lower half) |
| `0x800` | `TOKEN_UIACCESS` | Bypass UIPI |
| `0x1000` | `TOKEN_NOT_LOW` | Marked above Low IL |
| `0x2000` | `TOKEN_LOWBOX` | AppContainer lowbox |
| `0x4000` | `TOKEN_HAS_OWN_CLAIM_ATTRIBUTES` | Has claims separate from logon session |
| `0x8000` | `TOKEN_PRIVATE_NAMESPACE` | Private object namespace |
| `0x10000` | `TOKEN_DO_NOT_USE_GLOBAL_ATTRIBS_FOR_QUERY` | Skip cached info |
| `0x40000` | `TOKEN_NO_CHILD_PROCESS` | New process creation blocked |
| `0x80000` | `TOKEN_AUDIT_NO_CHILD_PROCESS` | Audit but allow |
| `0x200000` | `TOKEN_PERMISSIVE_LEARNING_MODE` | AppLocker learning |

`TOKEN_NO_CHILD_PROCESS` is the bit set by `PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY = PROCESS_CREATION_CHILD_PROCESS_RESTRICTED`. Chrome and Edge use this on their renderer tokens — even if you achieve RCE in a renderer, you can't fork `cmd.exe`.

---

## Privilege LUID Bitmap

Every `SE_*` privilege has a well-known LUID, fitting neatly in a 64-bit mask. The kernel stores three masks in `_SEP_TOKEN_PRIVILEGES`:

- **Present** — privileges in the token.
- **Enabled** — privileges currently active.
- **EnabledByDefault** — original enabled state at creation.

| LUID | Privilege constant | Use |
|---|---|---|
| 2 | `SeCreateTokenPrivilege` | `NtCreateToken` — historically TCB-only |
| 3 | `SeAssignPrimaryTokenPrivilege` | Set primary token on child process |
| 4 | `SeLockMemoryPrivilege` | AWE / large pages |
| 5 | `SeIncreaseQuotaPrivilege` | Modify process quota |
| 6 | `SeMachineAccountPrivilege` | Join domain (workstations) |
| 7 | `SeTcbPrivilege` | Act as part of OS — granted to SYSTEM |
| 8 | `SeSecurityPrivilege` | Manage audit log |
| 9 | `SeTakeOwnershipPrivilege` | Bypass DACL for ownership |
| 10 | `SeLoadDriverPrivilege` | Load/unload drivers |
| 11 | `SeSystemProfilePrivilege` | Profile system performance |
| 12 | `SeSystemtimePrivilege` | Set clock |
| 13 | `SeProfileSingleProcessPrivilege` | Profile a single process |
| 14 | `SeIncreaseBasePriorityPrivilege` | Set thread priority above base |
| 15 | `SeCreatePagefilePrivilege` | Create swap file |
| 16 | `SeCreatePermanentPrivilege` | Create permanent shared objects |
| 17 | `SeBackupPrivilege` | Bypass file ACLs (read-only) |
| 18 | `SeRestorePrivilege` | Bypass file ACLs (write) |
| 19 | `SeShutdownPrivilege` | Shut down system |
| 20 | `SeDebugPrivilege` | Bypass DACL on `OpenProcess`/`OpenThread` |
| 21 | `SeAuditPrivilege` | Generate audit records |
| 22 | `SeSystemEnvironmentPrivilege` | Modify firmware variables |
| 23 | `SeChangeNotifyPrivilege` | Bypass traverse checking (default) |
| 24 | `SeRemoteShutdownPrivilege` | Force shutdown from network |
| 25 | `SeUndockPrivilege` | Remove laptop from dock |
| 26 | `SeSyncAgentPrivilege` | LDAP sync agent |
| 27 | `SeEnableDelegationPrivilege` | Allow account delegation |
| 28 | `SeManageVolumePrivilege` | Volume maintenance (disk defrag) |
| 29 | `SeImpersonatePrivilege` | Impersonate other clients |
| 30 | `SeCreateGlobalPrivilege` | Create objects in `Global\` |
| 31 | `SeTrustedCredManAccessPrivilege` | Access cred manager via trust |
| 32 | `SeRelabelPrivilege` | Change object's mandatory label upward |
| 33 | `SeIncreaseWorkingSetPrivilege` | Modify working set |
| 34 | `SeTimeZonePrivilege` | Change timezone |
| 35 | `SeCreateSymbolicLinkPrivilege` | Create symbolic links |
| 36 | `SeDelegateSessionUserImpersonatePrivilege` | RDP shadow / WinSta impersonation |

A SYSTEM token typically has bits 7, 8, 17, 18, 20, 23 set in `Present`, with 23 (and a few cached fast bits) actually `Enabled`. To use `SeDebug`, you must explicitly enable it via `AdjustTokenPrivileges` — being SYSTEM gives you the privilege in `Present`, not in `Enabled`.

---

## Token Call Graph (NtCreateToken → Se → Sep)

```
NtCreateToken / NtCreateTokenEx
 │  validate caller has SeCreateTokenPrivilege (or is TCB)
 │  validate AccessMask, SECURITY_QUALITY_OF_SERVICE, ImpersonationLevel
 │  ObCreateObject(SeTokenObjectType)
 │
 └─ SepDuplicateToken (or SepCreateToken)
       │ allocate variable part (UserAndGroups, RestrictedSids, Privileges, DefaultDacl, etc.)
       │ SepSidInTokenSidHashBuild (build O(1) hash table)
       │ if (Type == TokenImpersonation) SeCaptureSecurityQos
       │ assign new TokenId (PsCreateTokenLuid via atomic++)
       │ if (Restricted) set TokenFlags |= TOKEN_IS_RESTRICTED
       │ SepReferenceLogonSession (bumps logon session refcount)
       └─ return Token

NtFilterToken
 │ build new token with Disabled SIDs + Restricted SIDs
 │ DisableSidCount / RestrictedSidCount bumped via SepFilterToken
 └─ SepLoadAndCheckProvenance — validates the filter doesn't elevate

AdjustTokenPrivileges (kernel side via NtAdjustPrivilegesToken)
 │ acquire Token->TokenLock as ERESOURCE shared
 │ for each privilege in new array:
 │     SepCheckPrivilegePresent
 │     update Privileges.Enabled mask bit
 │ Token->ModifiedId.LowPart++ (per-bit visibility)
 └─ release lock
```

### Locks Worth Knowing

| Lock | Type | Held during |
|---|---|---|
| `Token->TokenLock` | `ERESOURCE` | All field reads/writes |
| `SeSubjectLock` (per-thread) | `EX_PUSH_LOCK` | `SeCaptureSubjectContext` |
| `SeLsaAuditPolicy` | `ERESOURCE` | Audit policy adjust |
| `SepLogonSessionsLock` | `EX_PUSH_LOCK` | Walking logon session list |

---

## UAC Linked-Token Mechanics

![UAC Token Flow](assets/Lesson-06-uac-token-flow.svg)

When an admin logs in with UAC enabled, `lsass.exe` performs two operations during `LogonUserExEx`:

1. Build the **full token** from the user's group SIDs (Administrators present, High IL).
2. Build the **filtered token** via `NtFilterToken` with the Admins group marked as `SE_GROUP_USE_FOR_DENY_ONLY` and a stripped privilege set. The result has Medium IL.
3. Set both tokens' `LinkedToken` field to point at each other (`Token->TrustLinkedToken` chain).

`explorer.exe` starts with the filtered (Medium) token. When you right-click → "Run as administrator":

1. Explorer calls `ShellExecuteEx` with `SEE_MASK_INVOKEIDLIST`.
2. Shell triggers `consent.exe` via the `AppInfo` service.
3. If approved, `AppInfo` retrieves the linked token via `GetTokenInformation(TokenLinkedToken)` from the consenting user's primary token.
4. `AppInfo` calls `CreateProcessAsUserW` with the High-IL linked token.
5. New process runs with full admin privileges.

Tooling like `runas /trustlevel:0x20000` (low) or `psexec -h` (high) flips between linked tokens. UAC bypass research mostly targets the consent prompt path — auto-elevated COM objects (SilentCleanup, Fodhelper, etc.) that auto-elevate without consent UI.

---

## Variant B — Restricted Token Sandbox

`CreateRestrictedToken` is the standard primitive for building a lower-privilege child while reusing the caller's identity. Chrome uses this; so does the Office Protected View. The snippet below builds a restricted token, removes all privileges except `SeChangeNotify`, marks Admins as `DENY_ONLY`, and spawns a child cmd inside it. The child's `whoami /priv` shows the stripped privilege list.

```cpp
// cl /EHsc /std:c++17 restricted_sandbox.cpp /link advapi32.lib
#include <windows.h>
#include <sddl.h>
#include <stdio.h>
#include <vector>

#pragma comment(lib, "advapi32.lib")

static HANDLE current_token() {
    HANDLE t;
    if (!OpenProcessToken(GetCurrentProcess(),
            TOKEN_DUPLICATE | TOKEN_QUERY | TOKEN_ASSIGN_PRIMARY |
            TOKEN_ADJUST_DEFAULT | TOKEN_ADJUST_GROUPS | TOKEN_ADJUST_PRIVILEGES,
            &t)) return NULL;
    return t;
}

int wmain(void) {
    HANDLE base = current_token();
    if (!base) { wprintf(L"OpenProcessToken %lu\n", GetLastError()); return 1; }

    // Find the Administrators SID — mark it deny-only.
    PSID adminSid;
    SID_IDENTIFIER_AUTHORITY ntAuth = SECURITY_NT_AUTHORITY;
    AllocateAndInitializeSid(&ntAuth, 2,
        SECURITY_BUILTIN_DOMAIN_RID, DOMAIN_ALIAS_RID_ADMINS,
        0, 0, 0, 0, 0, 0, &adminSid);
    SID_AND_ATTRIBUTES denyAdmins = { adminSid, 0 };

    // Build the list of privileges to KEEP (all others removed).
    LUID keep[1];
    LookupPrivilegeValueW(NULL, SE_CHANGE_NOTIFY_NAME, &keep[0]);

    // Get the current privilege list to compute the "to remove" set.
    DWORD sz = 0;
    GetTokenInformation(base, TokenPrivileges, NULL, 0, &sz);
    std::vector<BYTE> buf(sz);
    auto* tp = (TOKEN_PRIVILEGES*)buf.data();
    GetTokenInformation(base, TokenPrivileges, tp, sz, &sz);

    std::vector<LUID_AND_ATTRIBUTES> deletePrivs;
    for (DWORD i = 0; i < tp->PrivilegeCount; ++i) {
        bool keepIt = false;
        if (tp->Privileges[i].Luid.LowPart == keep[0].LowPart &&
            tp->Privileges[i].Luid.HighPart == keep[0].HighPart) keepIt = true;
        if (!keepIt) deletePrivs.push_back(tp->Privileges[i]);
    }

    HANDLE restricted = NULL;
    if (!CreateRestrictedToken(base,
            DISABLE_MAX_PRIVILEGE,        // and remove all but keep[]
            1, &denyAdmins,
            (DWORD)deletePrivs.size(),
            deletePrivs.empty() ? NULL : (LUID_AND_ATTRIBUTES*)deletePrivs.data(),
            0, NULL,
            &restricted)) {
        wprintf(L"CreateRestrictedToken %lu\n", GetLastError());
        return 2;
    }

    // Lower IL to Low for added isolation.
    PSID lowSid;
    ConvertStringSidToSidW(L"S-1-16-4096", &lowSid);
    TOKEN_MANDATORY_LABEL ml = {};
    ml.Label.Sid = lowSid;
    ml.Label.Attributes = SE_GROUP_INTEGRITY;
    SetTokenInformation(restricted, TokenIntegrityLevel, &ml,
        sizeof(ml) + GetLengthSid(lowSid));

    STARTUPINFOW si = { sizeof(si) };
    PROCESS_INFORMATION pi = {};
    WCHAR cmd[] = L"cmd.exe /k whoami /priv && whoami /groups";
    if (!CreateProcessAsUserW(restricted, NULL, cmd, NULL, NULL, FALSE,
            CREATE_NEW_CONSOLE, NULL, NULL, &si, &pi)) {
        wprintf(L"CreateProcessAsUserW %lu\n", GetLastError());
        return 3;
    }

    wprintf(L"Spawned restricted cmd PID %lu\n", pi.dwProcessId);
    WaitForSingleObject(pi.hProcess, INFINITE);
    CloseHandle(pi.hThread); CloseHandle(pi.hProcess);
    CloseHandle(restricted); CloseHandle(base);
    FreeSid(adminSid); LocalFree(lowSid);
    return 0;
}
```

**What to look for**: in the spawned cmd, `whoami /priv` shows only `SeChangeNotifyPrivilege` enabled. `whoami /groups` shows the Administrators group with the `Group used for deny only` attribute. Try `net session` — fails with access denied even though the underlying logon is the same user. Try writing to `HKLM\Software` — fails. This is the exact sandbox pattern Chrome's renderer uses (with additional job restrictions).

---

## Worked Trace — `runas /user:Administrator notepad.exe`

1. `runas.exe` calls `LogonUserExExW(L"Administrator", L"DOMAIN", L"pw", LOGON32_LOGON_INTERACTIVE, LOGON32_PROVIDER_DEFAULT, NULL, &hToken, ...)`.
2. `secur32!LogonUserExExW` LPC-calls `lsass.exe`.
3. lsass validates creds via the negotiate package (NTLM or Kerberos), then `SspipLogonUser` builds the primary token. The token has:
   - User SID = Administrator SID.
   - Groups = Domain Admins, Enterprise Admins (if any), Users, etc.
   - IL SID = High.
   - Privileges = Debug, Backup, Restore, Load Driver, etc. (full admin set).
4. LSA returns `hToken` (a primary token) to `runas`.
5. `runas` calls `CreateProcessWithLogonW(L"Administrator", L"DOMAIN", L"pw", LOGON_NETCREDENTIALS_ONLY, ...)` — which actually creates the process using `seclogon.exe` (the Secondary Logon service) so the token can be assigned (`SeAssignPrimaryTokenPrivilege` lives in the SCM/seclogon, not in `runas`).
6. `seclogon` calls `CreateProcessAsUserW` with the new token. Kernel `NtCreateUserProcess` sees `PsAttributeToken` and bakes that token into `EPROCESS.Token` instead of inheriting from `runas`.

New `notepad.exe` runs as Administrator. ETW Threat-Intelligence emits a `TokenChange` event recording the impersonation/assignment.

---

## Version Differences

| Version | Token feature |
|---|---|
| NT 4 | Basic primary/impersonation tokens, fixed privilege table. |
| Win2000 | Restricted tokens (`CreateRestrictedToken`). |
| XP | UIAccess, audit policy fields. |
| Vista | UAC linked tokens; integrity levels added. |
| Win7 | `TOKEN_TYPE` claims; `TokenElevation`. |
| Win8 | AppContainer LowBox tokens, Package SIDs, Capability SIDs. |
| Win8.1 | Token signing level for PPL processes. |
| Win10 1507 | `TokenVirtualizationAllowed`/`Enabled` exposed. |
| Win10 1607 | LPAC (Less Privileged AppContainer). |
| Win10 1709 | `TOKEN_NO_CHILD_PROCESS` flag. |
| Win10 1803 | Token claims attribute API surface expanded. |
| Win10 19H1 | `TokenAuditPolicy` enhanced for granular audit. |
| Win11 21H2 | Process Token Mitigation Policy includes signature requirements. |
| Win11 22H2 | Smart App Control reads `TokenIsRestricted` + signature claims. |
| Win11 24H2 | Pluton-backed trustlet tokens carry HW attestation claims. |

---

## Detection / Red-Team Angles

1. **Sysmon EID 1 + IntegrityLevel** — log every spawn with IL; pivot on unexpected High/System.
2. **EID 4624 (logon) → 4672 (special privileges)** — pair to see which privileges were assigned.
3. **ETW `Microsoft-Windows-Security-Auditing` SE_PRIVILEGE_USED events** — alerts on `SeDebug` enable.
4. **Token impersonation via `SetThreadToken`** — visible in EtwTi `SetThreadToken` event (PPL-Antimalware only).
5. **Pass-the-Token attacks** — duplicate a SYSTEM token from a service to spawn cmd as SYSTEM; mitigated by RunAsPPL on lsass + signed token assignment validation.
6. **Forensic angle**: tokens persist in memory after process death until refcount hits 0. Volatility's `tokens` plugin enumerates them via `nt!SeTokenObjectType` walk.

---

## Pitfalls

1. **`AdjustTokenPrivileges` returns `TRUE` on partial success**. Always check `GetLastError() == ERROR_NOT_ALL_ASSIGNED` after.
2. **Setting an impersonation token as a primary**. Must `DuplicateTokenEx` with `TokenPrimary` first.
3. **Calling `CreateProcessAsUserW` without `SeAssignPrimaryTokenPrivilege`**. Returns `ERROR_PRIVILEGE_NOT_HELD`. Use `CreateProcessWithTokenW` (needs `SeImpersonate`) or run from a service.
4. **Forgetting `SECURITY_MANDATORY_LABEL_AUTHORITY` when crafting an IL SID**. The SID format is `S-1-16-<rid>`; the authority is `SECURITY_MANDATORY_LABEL_AUTHORITY` (16), not NT (5).
5. **Setting IL via `SetTokenInformation(TokenIntegrityLevel)` upward**. Fails — IL can only go down without `SeRelabelPrivilege`.
6. **Duplicate token → assign to process race**: between `DuplicateTokenEx` and `CreateProcessAsUser` you may hit a `TOKEN_FLAG` change (e.g. policy update). Re-query critical fields after duplication.
7. **AppContainer tokens cannot be primary'd by non-AppContainer processes**. You need `NtCreateLowBoxToken` semantics.
8. **`ImpersonateLoggedOnUser` followed by `LoadLibrary` from a UNC path** — auth uses the impersonated token, not your primary. Often causes "DLL not found" when network access has a different identity.

---

## WinDbg Commands

```
!token                                ; dump current thread's effective token
!token -n <addr>                      ; dump specific token with SID names
dt nt!_TOKEN <addr>                   ; full structure dump
dt nt!_TOKEN <addr> Privileges        ; see Present/Enabled/EnabledByDefault bitmasks
dt nt!_TOKEN <addr> TokenFlags        ; check flags (restricted, lowbox, etc.)
dt nt!_TOKEN <addr> UserAndGroups     ; pointer to SID array
dt nt!_SEP_TOKEN_PRIVILEGES <addr>    ; decode the three 64-bit privilege masks
!process 0 1                          ; shows token address per process
dt nt!_EPROCESS <addr> Token          ; EX_FAST_REF — mask low 4 bits for pointer
.process /i <addr>; g; !token         ; switch to process context, dump token
bp nt!NtAdjustPrivilegesToken         ; catch privilege enable/disable
bp nt!SeAccessCheck                   ; catch access checks (high frequency!)
bp nt!SepDuplicateToken               ; catch token duplication
```

---

## Quick Revision Summary

| Concept | Key Point |
|---|---|
| Primary token | `EPROCESS.Token` (EX_FAST_REF) — process identity for access checks |
| Impersonation token | `KTHREAD.ClientSecurity.ClientToken` — per-thread override |
| `_SEP_TOKEN_PRIVILEGES` | 3 × 64-bit masks: Present, Enabled, EnabledByDefault |
| `SeDebugPrivilege` | LUID 20 — bypass DACL on `OpenProcess` — must be explicitly enabled |
| Integrity levels | `S-1-16-<RID>` — NoWriteUp policy prevents write to higher IL |
| UAC linked tokens | Filtered (Medium) + Full (High) linked via `TrustLinkedToken` |
| Token stealing | `OpenProcessToken` → `DuplicateTokenEx` → `CreateProcessWithTokenW` |
| `CreateRestrictedToken` | Strip privs + DENY_ONLY groups — Chrome/Edge sandbox |
| `TOKEN_NO_CHILD_PROCESS` | Blocks `CreateProcess` from renderer tokens |
| TokenFlags | 20 bits — `TOKEN_IS_RESTRICTED`, `TOKEN_LOWBOX`, `TOKEN_IS_FILTERED` |
| Token call graph | `NtCreateToken` → `SepDuplicateToken` → hash build → logon session ref |
| Present vs Enabled | SYSTEM has `SeDebug` in Present but NOT in Enabled by default |

![Token Call Graph](assets/Lesson-06-token-call-graph.svg)
