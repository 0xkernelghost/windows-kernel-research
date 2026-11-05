# Lesson 10 — ALPC Overview

> Module 5 · Object Manager & Synchronization
> Advanced Local Procedure Call — port-based IPC, PORT\_MESSAGE, \_ALPC\_PORT, attributes, call graph, common ports, DACLs, lifecycle.

---

## Diagram Table

| # | Diagram | Link |
|---|---------|------|
| 1 | ALPC architecture, PORT\_MESSAGE, common ports, attributes | ![ALPC architecture](assets/Lesson-10-alpc-architecture.svg) |
| 2 | \_ALPC\_PORT struct, call graph, port lifecycle | ![ALPC port & call graph](assets/Lesson-10-alpc-port-callgraph.svg) |
| 3 | DACLs, EDR angles, pitfalls, version timeline | ![DACLs, EDR & pitfalls](assets/Lesson-10-alpc-edr-pitfalls.svg) |

---

## 1. What is ALPC?

### Quick Revision

ALPC (Advanced Local Procedure Call) is the Windows kernel's primary IPC mechanism between user-mode processes (and kernel-to-user). Port-based, supports synchronous and asynchronous modes, carries attributes (tokens, sections, handles). Replaced LPC in Vista. RPC's local transport (`ncalrpc`) and COM LocalServer are built on ALPC.

### Deep Dive

ALPC is:

- **Port-based** — clients connect to a named port; messages flow over the connection
- **Synchronous and asynchronous** — `ALPC_MSGFLG_SYNC_REQUEST` for blocking request/reply; async via completion lists
- **Attribute-carrying** — tokens (impersonation), section views (shared memory), handles, contexts, security DACLs
- **Faster than RPC over named pipes** for local use — single syscall does send+receive atomically

The wire protocol is **reference-counted**: each `NtAlpcSendWaitReceivePort` increments the message's pointer count for the receiver and decrements it on reply. If a server crashes mid-handling, the kernel walks `_ALPC_PORT.MainQueueListHead` and forcibly cancels pending messages with `STATUS_PORT_DISCONNECTED`, propagating failure to all waiting clients.

---

## 2. Concepts

| Concept | Role |
|---------|------|
| **Connection port** | Server creates a named port; clients connect to it |
| **Communication port** | Per-connection bidirectional channel (one client-server pair) |
| **Section / View** | Optional shared-memory region for bulk data |
| **Message** | Header + body; can include attributes |

---

## 3. PORT\_MESSAGE Header

### Quick Revision

Every ALPC message starts with a `PORT_MESSAGE` header (24 bytes on x64): DataLength, TotalLength, Type, ClientId (PID+TID), MessageId. Attributes are a parallel structure passed alongside, not in the payload.

### Deep Dive

```c
typedef struct _PORT_MESSAGE {
    union {
        struct {
            CSHORT DataLength;          // +0x00 — payload bytes ONLY
            CSHORT TotalLength;         // +0x02 — header + payload
        } s1;
        ULONG Length;
    } u1;
    union {
        struct {
            CSHORT Type;                // +0x04 — LPC_REQUEST, LPC_CONNECTION_REQUEST, etc.
            CSHORT DataInfoOffset;      // +0x06 — offset to PORT_DATA_INFO
        } s2;
        ULONG ZeroInit;
    } u2;
    union {
        CLIENT_ID ClientId;             // +0x08 — PID+TID of sender (kernel-set)
        double DoNotUseThisField;       // alignment to 8 bytes
    };
    ULONG MessageId;                    // +0x18 — kernel-assigned correlation token
    union {
        SIZE_T ClientViewSize;          // for connect requests
        ULONG  CallbackId;             // for callback dispatch
    };
} PORT_MESSAGE, *PPORT_MESSAGE;         // total: 0x28 (40 bytes) on x64
```

**Critical fields**:

- `DataLength` = bytes of payload only (after header)
- `TotalLength` = `sizeof(PORT_MESSAGE) + DataLength`
- `u2.s2.Type` = message type (see enum below)
- `ClientId` = kernel-set PID+TID of sender (not user-settable from user-mode)
- `MessageId` / `CallbackId` = kernel-allocated correlation token; **never write from user-mode**

**Canonical bug**: Getting `DataLength`/`TotalLength` wrong by even one byte → `STATUS_INVALID_PARAMETER` from `NtAlpcSendWaitReceivePort` with no further diagnostic.

---

## 4. Message Type Enumeration

| Type Value | Constant | Direction |
|-----------|----------|-----------|
| 1 | `LPC_NEW_MESSAGE` | Datagram (no reply expected) |
| 2 | `LPC_REQUEST` | Request (sender expects reply) |
| 3 | `LPC_REPLY` | Reply |
| 4 | `LPC_DATAGRAM` | One-way message |
| 5 | `LPC_LOST_REPLY` | Reply for a vanished request |
| 6 | `LPC_PORT_CLOSED` | Connection-port disconnect notification |
| 7 | `LPC_CLIENT_DIED` | Client process exit notification |
| 8 | `LPC_EXCEPTION` | Exception during message handling |
| 9 | `LPC_DEBUG_EVENT` | Debug subsystem event |
| 10 | `LPC_ERROR_EVENT` | Hard error event |
| 11 | `LPC_CONNECTION_REQUEST` | Connect attempt |
| 12 | `LPC_CONNECTION_REPLY` | Connect acceptance/rejection |

Most user code sees only `REQUEST`, `REPLY`, `DATAGRAM`, and `CONNECTION_REQUEST`. The rest are kernel-synthesised events delivered to ports that subscribed via `ALPC_PORTFLG_CALLBACK`-style flags.

---

## 5. \_ALPC\_PORT Structure

### Quick Revision

The kernel object representing an ALPC port. Connection ports (Type=0) are named server endpoints; communication ports (Type=1 server-side, Type=2 client-side) are per-connection bidirectional channels.

### Deep Dive

```c
typedef struct _ALPC_PORT {
    LIST_ENTRY     PortListEntry;            // +0x00 — global port list
    LIST_ENTRY     ConnectionListEntry;       // +0x10 — child comm ports linked here
    LIST_ENTRY     MainQueueListEntry;        // +0x20 — pending messages queue
    LIST_ENTRY     LargeMessageListEntry;
    KSEMAPHORE     SemaphoreObject;           // signals new message arrival
    ULONG          OwnerProcessId;
    struct _ALPC_PORT*    ConnectionPort;     // back-pointer for comm ports → listener
    struct _ALPC_HANDLE_TABLE* HandleTable;   // for sent/received handles
    PVOID          OwnerProcess;              // _EPROCESS *
    union {
        ULONG Flags;
        struct {
            ULONG Initialized        : 1;
            ULONG Type               : 2;   // 0=connection, 1=comm-server, 2=comm-client
            ULONG ConnectionPending  : 1;
            ULONG ConnectionRefused  : 1;
            ULONG Disconnected       : 1;
            ULONG Closed             : 1;
            ULONG NoSharedSection    : 1;
            ULONG ReturnExtendedInfo : 1;
            ULONG Waitable           : 1;
            ULONG DynamicSecurity    : 1;
            ULONG Wow64              : 1;
            ULONG Lpc               : 1;    // legacy LPC compat
            ULONG LpcToLpc          : 1;
            ULONG HasCompletionList  : 1;
            ULONG HadCompletionList  : 1;
            ULONG EnableCompletionList : 1;
        };
    };
    EX_PUSH_LOCK   Lock;
    KEVENT         CallerCloseEvent;
    UNICODE_STRING PortName;
    LARGE_INTEGER  SequenceNo;
    // ... more fields
} ALPC_PORT;
```

**Key fields**:

- `Type` (2 bits): `0` = connection port (named listener), `1` = server-side comm port, `2` = client-side comm port
- `ConnectionPort`: back-reference from comm port → listener (used by `!alpc /lpc` for parent-child tree)
- `MainQueueListEntry`: head of pending messages linked list
- `SemaphoreObject`: `KSEMAPHORE` with depth = queue length; receivers wait on it, kernel ups it on send
- `ConnectionListEntry`: child comm ports linked here for the connection port

---

## 6. ALPC Attributes Catalogue

Messages can carry attributes — parallel data structures routed specially by the kernel:

| Constant | Bit | Carries | Receiver Semantics |
|----------|-----|---------|-------------------|
| `ALPC_MESSAGE_TOKEN_ATTRIBUTE` | 0x01 | Caller's token | Server can impersonate caller |
| `ALPC_MESSAGE_DIRECT_ATTRIBUTE` | 0x02 | Direct-event flag | Synchronous handoff |
| `ALPC_MESSAGE_HANDLE_ATTRIBUTE` | 0x04 | One or more handles | Transferred into receiver's handle table |
| `ALPC_MESSAGE_CONTEXT_ATTRIBUTE` | 0x08 | Port-specific context | Server keeps per-client context |
| `ALPC_MESSAGE_VIEW_ATTRIBUTE` | 0x10 | Section view | Receiver maps the section |
| `ALPC_MESSAGE_SECURITY_ATTRIBUTE` | 0x20 | SQOS for impersonation | Controls impersonation level |

Attributes are passed via `ALPC_MESSAGE_ATTRIBUTES` alongside the `PORT_MESSAGE`. `AllocatedAttributes` bitmask declares which slots are usable; `ValidAttributes` declares which are populated for this message. Kernel processes attributes in fixed order: **handles first, then views, then token** — and rolls back on failure.

The **token attribute** is most security-relevant. When set on a request, the server calls `NtAlpcImpersonateClientOfPort` (ALPC analogue of `ImpersonateNamedPipeClient`) to assume the client's security context. **Misuse — failing to revert after impersonation — is a classic privilege-escalation vector.**

---

## 7. Common Ports

| Port | Owner | Purpose |
|------|-------|---------|
| `\Windows\ApiPort` | csrss.exe | Win32 subsystem client |
| `\Windows\SbApiPort` | csrss.exe | smss client |
| `\RPC Control\LRPC-XXXXXX` | various | RPC endpoints (randomised names) |
| `\LsaAuthenticationPort` | lsass.exe | Authentication |
| `\SeRmCommandPort` | lsass.exe | Security reference monitor |
| `\SmpDbgKlPort` | smss | Debugger |

`\RPC Control` is the most populated directory at runtime — every RPC server creates one or more LRPC ports. Names are randomised (`LRPC-` + 16 hex chars) to avoid squatting; the server publishes the actual name via the endpoint mapper (`rpcss.exe`).

---

## 8. Common Port DACLs

| Port | Default DACL |
|------|-------------|
| `\Windows\ApiPort` | Everyone CONNECT; csrss SYSTEM full |
| `\RPC Control\LRPC-XXXXXX` | Per-RPC-endpoint, set by `RpcServerUseAllProtseqsEx` |
| `\LsaAuthenticationPort` | Authenticated Users CONNECT; lsass full |
| `\SeRmCommandPort` | LSA SYSTEM full; no one else |
| `\PdcPort` | PDC service, SYSTEM only |

ALPC ports are first-class kernel objects with DACLs. `\SeRmCommandPort` is particularly restricted — only SYSTEM can connect, which is why the security reference monitor is isolated from user-mode.

---

## 9. Full Call Graph — NtAlpcSendWaitReceivePort

```
NtAlpcSendWaitReceivePort(PortHandle, Flags, SendMsg, SendAttr,
                           RcvMsg, RcvMsgSize, RcvAttr, Timeout)
  → ObReferenceObjectByHandle(PortHandle, ..., &port)
  → AlpcpValidateAndCaptureSendMessage(SendMsg, SendAttr)
  → AlpcpRouteMessage:
      if SendMsg:
        - Allocate kernel-side message envelope
        - Copy header + payload from user-mode
        - Process attributes (handles, views, token) in fixed order
        - Append to destination port's MainQueueListEntry
        - KeReleaseSemaphore(port->SemaphoreObject) — wake receiver
      if RcvMsg:
        - KeWaitForSingleObject(port->SemaphoreObject) — block until msg
        - Dequeue head of MainQueueListEntry
        - Copy header + payload to user-mode buffer
        - Process receive-side attributes (map view, install handles)
  → ObDereferenceObject(port)
  → return STATUS_SUCCESS
```

**Key insight**: The single syscall does **both send and receive** — that's the "WaitReceive" in the name. A synchronous request/reply uses one syscall to send the request and wait for the reply; the send-then-wait is atomic with respect to dispatcher state, so no reply can be lost between send and wait. This is the core efficiency win over named-pipe RPC, which requires separate send and receive calls.

---

## 10. Worked Example — ALPC Port Lifecycle

```
1. Server calls NtAlpcCreatePort(\RPC Control\MyPort, pa).
   → Kernel allocates _ALPC_PORT with Type=0 (connection port).
   → Inserts named object into \RPC Control directory.
   → Returns hListen.

2. Server enters main loop:
   for (;;) NtAlpcSendWaitReceivePort(hListen, 0, NULL, NULL,
                                        &rcvBuf, &rcvSize, NULL, NULL);
   → Kernel waits on hListen->SemaphoreObject.
   → Client calls NtAlpcConnectPort(\RPC Control\MyPort, ...).
   → Kernel synthesises LPC_CONNECTION_REQUEST PORT_MESSAGE.
   → Appends to hListen->MainQueueListEntry; semaphore up.
   → Server's wait wakes; receives the message.

3. Server calls NtAlpcAcceptConnectPort(&hServerComm, hListen, ...).
   → Kernel allocates new _ALPC_PORT with Type=1 (server-side comm port).
   → Links into hListen->ConnectionListEntry.
   → Allocates parallel _ALPC_PORT with Type=2 (client-side comm port);
     returned to client through NtAlpcConnectPort.
   → Both comm ports' ConnectionPort fields point back to hListen.

4. Communication phase:
   Server: NtAlpcSendWaitReceivePort(hServerComm, ..., &reply, ..., &request, ...);
   Client: NtAlpcSendWaitReceivePort(hClient, ..., &request, ..., &reply, ...);
   Messages flow via comm ports' MainQueueListEntry — listener never touched.

5. Disconnect (either side closes comm port handle):
   → Kernel synthesises LPC_PORT_CLOSED on surviving side's queue.
   → Walks pending messages, returns STATUS_PORT_DISCONNECTED to waiters.

6. Server shuts down (closes hListen):
   → Kernel disconnects every remaining child comm port.
   → Frees the connection port object.
```

The parent (listener) → child (comm port) relationship is the source of the "few connection ports, many comm ports" pattern in `!alpc /lpc`. A busy `lsass.exe` has one `\LsaAuthenticationPort` listener and **thousands** of comm ports for every active client process.

---

## 11. Code — `alpc_demo.cpp` (from doc)

```cpp
// cl /std:c++17 alpc_demo.cpp ntdll.lib
// Minimal end-to-end ALPC exchange in a single process:
// worker thread = server, main thread = client.
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#include <thread>

typedef struct _PORT_MESSAGE {
    union { struct { CSHORT DataLength; CSHORT TotalLength; } s1; ULONG Length; } u1;
    union { struct { CSHORT Type; CSHORT DataInfoOffset; } s2; ULONG ZeroInit; } u2;
    union { CLIENT_ID ClientId; double DoNotUseThisField; };
    ULONG MessageId;
    union { SIZE_T ClientViewSize; ULONG CallbackId; };
} PORT_MESSAGE, *PPORT_MESSAGE;

typedef struct _ALPC_PORT_ATTRIBUTES {
    ULONG Flags; SECURITY_QUALITY_OF_SERVICE SecurityQos;
    SIZE_T MaxMessageLength; SIZE_T MemoryBandwidth; SIZE_T MaxPoolUsage;
    SIZE_T MaxSectionSize; SIZE_T MaxViewSize; SIZE_T MaxTotalSectionSize;
    ULONG DupObjectTypes; ULONG Reserved;
} ALPC_PORT_ATTRIBUTES;

// NtAlpc* function prototypes — resolved from ntdll.dll
extern "C" NTSTATUS NTAPI NtAlpcCreatePort(PHANDLE, POBJECT_ATTRIBUTES,
    ALPC_PORT_ATTRIBUTES*);
extern "C" NTSTATUS NTAPI NtAlpcConnectPort(PHANDLE, PUNICODE_STRING,
    POBJECT_ATTRIBUTES, ALPC_PORT_ATTRIBUTES*, ULONG, PSID,
    PPORT_MESSAGE, PULONG, PVOID, PVOID, PLARGE_INTEGER);
extern "C" NTSTATUS NTAPI NtAlpcAcceptConnectPort(PHANDLE, HANDLE, ULONG,
    POBJECT_ATTRIBUTES, ALPC_PORT_ATTRIBUTES*, PVOID, PPORT_MESSAGE,
    PVOID, BOOLEAN);
extern "C" NTSTATUS NTAPI NtAlpcSendWaitReceivePort(HANDLE, ULONG,
    PPORT_MESSAGE, PVOID, PPORT_MESSAGE, PULONG, PVOID, PLARGE_INTEGER);

#define LPC_CONNECTION_REQUEST 10
#define ALPC_MSGFLG_SYNC_REQUEST 0x20000

struct Msg { PORT_MESSAGE hdr; char payload[32]; };

int wmain() {
    UNICODE_STRING name;
    RtlInitUnicodeString(&name, L"\\RPC Control\\AlpcDemoPort");
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &name, OBJ_CASE_INSENSITIVE, nullptr, nullptr);

    ALPC_PORT_ATTRIBUTES pa{}; pa.MaxMessageLength = sizeof(Msg);

    // Create the listening (connection) port
    HANDLE hListen;
    NTSTATUS s = NtAlpcCreatePort(&hListen, &oa, &pa);
    if (s < 0) { wprintf(L"create=%08x\n", s); return 1; }

    // Server thread: waits for connection request, accepts it
    std::thread server([&] {
        Msg rcv{}; ULONG rcvSz = sizeof(rcv);
        s = NtAlpcSendWaitReceivePort(hListen, 0, nullptr, nullptr,
                                      &rcv.hdr, &rcvSz, nullptr, nullptr);
        wprintf(L"server: got type=%d msgid=%lu\n",
                rcv.hdr.u2.s2.Type, rcv.hdr.MessageId);
        if (rcv.hdr.u2.s2.Type == LPC_CONNECTION_REQUEST) {
            HANDLE hServerComm;
            // Accept the connection — creates server-side comm port
            s = NtAlpcAcceptConnectPort(&hServerComm, hListen, 0, nullptr,
                                        &pa, nullptr, &rcv.hdr, nullptr, TRUE);
            wprintf(L"server: accept=%08x\n", s);
        }
    });

    Sleep(100);  // let server enter receive before we connect

    // Client: connect to the named port
    HANDLE hClient;
    s = NtAlpcConnectPort(&hClient, &name, &oa, &pa,
                          ALPC_MSGFLG_SYNC_REQUEST, nullptr,
                          nullptr, nullptr, nullptr, nullptr, nullptr);
    wprintf(L"client: connect=%08x port=%p\n", s, hClient);

    server.join();
    if (hClient) CloseHandle(hClient);
    CloseHandle(hListen);
}
```

**How the handshake works**: `NtAlpcConnectPort` internally synthesises an `LPC_CONNECTION_REQUEST`-typed message, posts it to the listen port's queue, and blocks the client thread. `NtAlpcAcceptConnectPort` on the server side creates the communication port pair (Type=1 server-side, Type=2 client-side). The client-side comm port handle is returned through `NtAlpcConnectPort`. Subsequent messages flow over the comm ports — the listener is never touched again.

---

## 12. Code — `alpc_probe.cpp` (from doc)

```cpp
// cl /std:c++17 alpc_probe.cpp ntdll.lib
// Probes whether an ALPC port is reachable. Reports NTSTATUS error codes.
// Useful for service-monitoring agents.
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef struct _PORT_MESSAGE {
    union { struct { CSHORT DataLength; CSHORT TotalLength; } s1; ULONG Length; } u1;
    union { struct { CSHORT Type; CSHORT DataInfoOffset; } s2; ULONG ZeroInit; } u2;
    union { CLIENT_ID ClientId; double DoNotUseThisField; };
    ULONG MessageId;
    union { SIZE_T ClientViewSize; ULONG CallbackId; };
} PORT_MESSAGE, *PPORT_MESSAGE;

typedef struct _ALPC_PORT_ATTRIBUTES {
    ULONG Flags; SECURITY_QUALITY_OF_SERVICE SecurityQos;
    SIZE_T MaxMessageLength; SIZE_T MemoryBandwidth; SIZE_T MaxPoolUsage;
    SIZE_T MaxSectionSize; SIZE_T MaxViewSize; SIZE_T MaxTotalSectionSize;
    ULONG DupObjectTypes; ULONG Reserved;
} ALPC_PORT_ATTRIBUTES;

extern "C" NTSTATUS NTAPI NtAlpcConnectPort(PHANDLE, PUNICODE_STRING,
    POBJECT_ATTRIBUTES, ALPC_PORT_ATTRIBUTES*, ULONG, PSID,
    PPORT_MESSAGE, PULONG, PVOID, PVOID, PLARGE_INTEGER);

#define ALPC_MSGFLG_SYNC_REQUEST 0x20000

int wmain(int argc, wchar_t** argv) {
    const wchar_t* portPath = (argc >= 2) ? argv[1] : L"\\RPC Control\\epmapper";

    UNICODE_STRING name;
    RtlInitUnicodeString(&name, portPath);
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &name, OBJ_CASE_INSENSITIVE, nullptr, nullptr);

    ALPC_PORT_ATTRIBUTES pa{};
    pa.MaxMessageLength = 256;
    pa.SecurityQos.Length = sizeof(pa.SecurityQos);
    pa.SecurityQos.ImpersonationLevel = SecurityImpersonation;
    pa.SecurityQos.ContextTrackingMode = 0;
    pa.SecurityQos.EffectiveOnly = FALSE;

    HANDLE hPort;
    LARGE_INTEGER to;
    to.QuadPart = -50000000LL;  // 5-second timeout (negative = relative)

    NTSTATUS s = NtAlpcConnectPort(&hPort, &name, &oa, &pa,
                                    ALPC_MSGFLG_SYNC_REQUEST, nullptr,
                                    nullptr, nullptr, nullptr, nullptr, &to);
    if (s < 0) {
        switch ((ULONG)s) {
            case 0xC0000034: wprintf(L"port %s does not exist\n", portPath); break;
            case 0xC0000022: wprintf(L"access denied on %s\n", portPath); break;
            case 0xC0000056: wprintf(L"port being deleted\n"); break;
            case 0xC000020F: wprintf(L"port disconnected\n"); break;
            default:         wprintf(L"connect failed: 0x%08x\n", s); break;
        }
        return 1;
    }

    wprintf(L"connected to %s -> handle %p\n", portPath, hPort);
    CloseHandle(hPort);
    return 0;
}
```

**NTSTATUS error decoding**:

| Status | Constant | Meaning |
|--------|----------|---------|
| `0xC0000034` | `STATUS_OBJECT_NAME_NOT_FOUND` | Port doesn't exist |
| `0xC0000022` | `STATUS_ACCESS_DENIED` | DACL denies CONNECT |
| `0xC000020F` | `STATUS_PORT_DISCONNECTED` | Server died after port created |
| `0xC0000056` | `STATUS_DELETE_PENDING` | Port being torn down |

**SecurityQos note**: `SecurityImpersonation` grants the server ability to impersonate this client. For probing untrusted services, use `SecurityIdentification` instead (server can read token but not impersonate) — defense-in-depth.

---

## 13. Extra Code — `alpc_port_enumerator.cpp` (Claude)

```cpp
// cl /std:c++17 alpc_port_enumerator.cpp ntdll.lib
// Enumerates ALPC ports in \RPC Control and \Windows directories.
// Shows port names, owners, and connection status.
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

typedef struct _OBJECT_DIRECTORY_INFORMATION {
    UNICODE_STRING Name;
    UNICODE_STRING TypeName;
} OBJECT_DIRECTORY_INFORMATION;

extern "C" NTSTATUS NTAPI NtOpenDirectoryObject(PHANDLE, ACCESS_MASK,
    POBJECT_ATTRIBUTES);
extern "C" NTSTATUS NTAPI NtQueryDirectoryObject(HANDLE, PVOID, ULONG,
    BOOLEAN, BOOLEAN, PULONG, PULONG);

void enumerate_directory(const wchar_t* path) {
    UNICODE_STRING name;
    RtlInitUnicodeString(&name, path);
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &name, OBJ_CASE_INSENSITIVE, NULL, NULL);

    HANDLE hDir;
    NTSTATUS s = NtOpenDirectoryObject(&hDir, DIRECTORY_QUERY | DIRECTORY_TRAVERSE, &oa);
    if (s < 0) { wprintf(L"  Cannot open %s: 0x%08x\n", path, s); return; }

    BYTE buf[4096];
    ULONG ctx = 0, ret = 0;
    int portCount = 0;

    while (NtQueryDirectoryObject(hDir, buf, sizeof(buf), FALSE, FALSE, &ctx, &ret) >= 0) {
        auto* info = (OBJECT_DIRECTORY_INFORMATION*)buf;
        while (info->Name.Length) {
            // Filter for ALPC Port type
            if (wcsstr(info->TypeName.Buffer, L"ALPC Port") ||
                wcsstr(info->TypeName.Buffer, L"Port")) {
                wprintf(L"  [%s] %s\\%.*s\n",
                    info->TypeName.Buffer,
                    path,
                    info->Name.Length / sizeof(WCHAR), info->Name.Buffer);
                portCount++;
            }
            info++;
        }
        if (ret == 0) break;
    }

    wprintf(L"  Total ports in %s: %d\n\n", path, portCount);
    CloseHandle(hDir);
}

int wmain() {
    wprintf(L"=== ALPC Port Enumeration ===\n\n");
    enumerate_directory(L"\\RPC Control");
    enumerate_directory(L"\\Windows");
    enumerate_directory(L"\\Sessions\\0\\Windows");
}
```

---

## 14. Extra Code — `alpc_impersonation_check.cpp` (Claude)

```cpp
// cl /std:c++17 alpc_impersonation_check.cpp advapi32.lib
// Demonstrates the impersonation risk in ALPC servers.
// Shows how to safely impersonate and ALWAYS revert.
#include <windows.h>
#include <stdio.h>

// Simulates the server-side impersonation pattern
void safe_impersonation_demo() {
    // In a real ALPC server, you'd call NtAlpcImpersonateClientOfPort
    // after receiving a message with a token attribute.
    // Here we demonstrate the revert pattern.

    HANDLE token;
    if (!OpenProcessToken(GetCurrentProcess(), TOKEN_DUPLICATE | TOKEN_QUERY, &token)) {
        wprintf(L"  OpenProcessToken failed: %lu\n", GetLastError());
        return;
    }

    HANDLE impToken;
    if (!DuplicateTokenEx(token, TOKEN_ALL_ACCESS, NULL,
                           SecurityImpersonation, TokenImpersonation, &impToken)) {
        wprintf(L"  DuplicateToken failed\n");
        CloseHandle(token);
        return;
    }

    // IMPERSONATE — always wrap in __try/__finally or RAII
    if (SetThreadToken(NULL, impToken)) {
        wprintf(L"  Impersonating... (doing privileged work)\n");

        // Query who we are now
        DWORD len;
        GetTokenInformation(impToken, TokenUser, NULL, 0, &len);
        auto* info = (TOKEN_USER*)malloc(len);
        if (GetTokenInformation(impToken, TokenUser, info, len, &len)) {
            WCHAR name[256], dom[256];
            DWORD nlen = 256, dlen = 256;
            SID_NAME_USE use;
            if (LookupAccountSidW(NULL, info->User.Sid, name, &nlen, dom, &dlen, &use)) {
                wprintf(L"  Running as: %s\\%s\n", dom, name);
            }
        }
        free(info);

        // MUST REVERT — failing to revert = privilege escalation vulnerability
        RevertToSelf();
        wprintf(L"  Reverted to self.\n");
    }

    CloseHandle(impToken);
    CloseHandle(token);
}

int wmain() {
    wprintf(L"=== ALPC Impersonation Safety Demo ===\n");
    safe_impersonation_demo();

    wprintf(L"\n=== Key Rules ===\n");
    wprintf(L"  1. ALWAYS RevertToSelf() after NtAlpcImpersonateClientOfPort\n");
    wprintf(L"  2. Use SecurityIdentification when probing untrusted services\n");
    wprintf(L"  3. Wrap impersonation in RAII/try-finally\n");
    wprintf(L"  4. Never trust ClientId from captured messages (kernel exploits can fake it)\n");
}
```

---

## 15. Implications

- **RPC over ALPC**: Your C#/C++ COM Local calls go over ALPC (`ncalrpc` transport)
- **CSRSS messages**: Win32 console handles, hard error reports, subsystem init all use ALPC to csrss.exe
- **Security**: ALPC ports have DACLs — audit who can connect
- **Forensics**: ALPC ports tell who talks to whom locally — `!alpc /lpc` maps the entire IPC topology
- **Full ALPC internals**: Detailed in Module 10 Lesson 06

---

## 16. Detection / EDR Angles

1. **Cross-session ALPC connects**: A session 1 process connecting to a session 0 service is normal for system services but flagged for unusual targets. Sysmon logs ALPC connects via ProcessAccess provider; Defender does this natively.

2. **Token impersonation via `NtAlpcImpersonateClientOfPort`**: ALPC equivalent of pipe impersonation. Misuse for privilege escalation has been the basis of multiple CVEs (PrintNightmare follow-ups, etc.). EDRs alert on processes that call this followed by sensitive token-bearing syscalls.

3. **Unusual ALPC port DACLs**: A port that grants WRITE to non-system principals is a connection target for unprivileged code to interact with a privileged service. Periodic scans of `\RPC Control` and `\Sessions\<N>\Windows` for suspicious DACLs catch this.

4. **`NtAlpcSendWaitReceivePort` with `ALPC_MESSAGE_VIEW_ATTRIBUTE` to lsass**: Passing a shared section to lsass via ALPC is a credential-theft pattern (section can be repurposed to read lsass memory). **Critical alert.**

---

## 17. Pitfalls

1. **Wrong `DataLength`/`TotalLength` math**: `DataLength` = payload only; `TotalLength` = `sizeof(PORT_MESSAGE)` + payload. Off-by-one → `STATUS_INVALID_PARAMETER` with no further diagnostic.

2. **Forgetting `ZeroInit`**: Leaving `u2.ZeroInit` non-zero on a send produces unpredictable Type interpretation. **Always zero-initialise** the header before populating fields.

3. **Closing comm port before reading disconnect notification**: Leaves server's queue with pending `LPC_PORT_CLOSED` — minor pool leak.

4. **Calling `NtAlpcImpersonateClientOfPort` without reverting**: Server runs as client forever. **Must `RevertToSelf()`** after the operation.

5. **Sending handle attribute to port without `ALPC_PORTFLG_ALLOW_DUP_OBJECT`**: Returns `STATUS_NOT_SUPPORTED`. Receiving port must opt into handle reception.

6. **Trusting `ClientId` from captured messages**: Kernel sets `ClientId` on send, but kernel exploits can fake it via direct pool writes. Defense in depth: check actual `OwnerProcessId` via `NtAlpcQueryInformation`.

7. **Failing to handle `STATUS_PORT_DISCONNECTED`**: Server crashes mid-handle → all pending clients get this status. Code that doesn't check `NtAlpcSendWaitReceivePort` returns will use garbage reply buffers.

---

## 18. Version Differences

| Version | Change |
|---------|--------|
| NT 3.x — XP | LPC (legacy) — single port, simple synchronous request/reply |
| Vista | ALPC introduced — replaces LPC; multi-attribute messages, async support |
| Win 7 | `_ALPC_COMPLETION_LIST` for IOCP-style async dequeue |
| Win 8 | `ALPC_PORTFLG_ACCEPT_DUP_HANDLES` — explicit handle duplication via messages |
| Win 10 1607 | Per-process port quota; reduces DoS via port spam |
| Win 10 1809 | Win32k filtering integration — port-level filter on `NtUserBuildHwndList` etc. |
| Win 11 | ALPC handle table grows independently of process handle table |

---

## 19. WinDbg Commands

```
0: kd> !alpc /lpc \Windows\ApiPort             ; show listener + all child comm ports
0: kd> !alpc /p <port_addr>                     ; inspect specific port object
0: kd> dt nt!_ALPC_PORT <addr>                  ; dump ALPC_PORT structure
0: kd> !object \RPC Control                     ; list all objects in RPC Control directory
0: kd> !object \Windows                         ; list Windows directory (ApiPort, SbApiPort)
0: kd> dt nt!_PORT_MESSAGE <addr>               ; dump message header
0: kd> !alpc /lpc \LsaAuthenticationPort        ; lsass connections
0: kd> !alpc /msg <msg_addr>                    ; inspect a specific ALPC message
0: kd> !handle 0 7 <pid> ALPC Port              ; all ALPC port handles for a process
```

---

## 20. Revision Checklist

- [ ] What is ALPC: port-based IPC, replaced LPC in Vista, underlies RPC/COM/CSRSS
- [ ] Concepts: connection port, communication port, section/view, message
- [ ] PORT\_MESSAGE: 24 bytes (x64), DataLength/TotalLength, Type, ClientId, MessageId
- [ ] Message types: 12 values (CONNECTION\_REQUEST, REQUEST, REPLY, DATAGRAM, PORT\_CLOSED, etc.)
- [ ] \_ALPC\_PORT: Type (0=connection, 1=comm-server, 2=comm-client), ConnectionPort back-ref, SemaphoreObject, MainQueueListEntry
- [ ] Attributes: 6 types (Token, Direct, Handle, Context, View, Security) with bitmask
- [ ] Common ports: ApiPort, SbApiPort, LRPC-XXXXX, LsaAuthenticationPort, SeRmCommandPort
- [ ] Port DACLs: Everyone CONNECT on ApiPort, SYSTEM-only on SeRmCommandPort
- [ ] Call graph: NtAlpcSendWaitReceivePort — single syscall for send+receive, atomic
- [ ] Lifecycle: 6-step (create → listen → accept → communicate → disconnect → shutdown)
- [ ] Code: `alpc_demo.cpp` (server+client in one process), `alpc_probe.cpp` (port reachability)
- [ ] Extra: `alpc_port_enumerator.cpp` (enumerate \RPC Control), `alpc_impersonation_check.cpp` (safe impersonation)
- [ ] 4 EDR angles, 7 pitfalls, 7 version differences, 9+ WinDbg commands
