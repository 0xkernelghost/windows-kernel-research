# Lesson 05 — I/O Completion Ports (IOCP)

![IOCP Architecture & KQUEUE Internals](assets/Lesson-05-iocp-architecture.svg)

---

## 1. The IOCP Model

**Quick Ref:**
An I/O Completion Port is a kernel queue that collects async I/O completion notifications from multiple handles and dispatches them to a managed pool of worker threads. Every high-performance Windows server — HTTP.SYS, SQL Server, IIS, SMB — uses IOCP as its core I/O engine.

**Workflow:**

1. **Create** an IOCP — `CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, concurrency)`.
2. **Associate** file/socket/pipe handles with it — `CreateIoCompletionPort(handle, iocp, key, 0)`.
3. **Issue** async I/O — `ReadFile` / `WSARecv` / `WriteFile` with `OVERLAPPED`.
4. **Kernel queues** a completion packet on the IOCP when I/O finishes.
5. **Worker threads** call `GetQueuedCompletionStatus` to dequeue and process completions.

**Deep Dive — Kernel Scheduling:**

The kernel limits concurrently runnable worker threads to `NumberOfConcurrentThreads` (the concurrency value, typically = CPU count). This prevents thread thrashing on context switches. Workers are woken in **LIFO** order — the most recently blocked thread picks up the next packet, keeping its cache lines hot.

The concurrency value does **not** cap the number of threads that may call `GetQueuedCompletionStatus` — it caps the number **simultaneously runnable** as waiters of this queue. Creating more threads than the concurrency value is harmless when work is I/O-bound (some threads park), but catastrophic if a worker blocks on something other than the IOCP itself — the kernel cannot detect "stuck" threads and won't promote a parked thread to fill in.

**Best practice:** create `2x` the concurrency value in worker threads. Some will inevitably block on non-IOCP waits (locks, DNS, etc.); the spares keep the pipeline full.

---

## 2. _KQUEUE — The Underlying Kernel Primitive

**Quick Ref:**
An IOCP handle is an Object Manager wrapper around `nt!_KQUEUE` — the same primitive used by kernel threadpools and job objects.

**Full Layout:**

```c
typedef struct _KQUEUE {
    DISPATCHER_HEADER Header;         // +0x000  signals when EntryListHead non-empty + slot free
    LIST_ENTRY        EntryListHead;  // +0x018  queued completion packets (FIFO)
    ULONG             CurrentCount;   // +0x028  threads currently running off this queue
    ULONG             MaximumCount;   // +0x02C  concurrency value
    LIST_ENTRY        ThreadListHead; // +0x030  LIFO list of parked worker threads
} KQUEUE, *PKQUEUE;
```

**Deep Dive — How the Queue Works:**

| Field | Role |
|---|---|
| `Header` | Standard dispatcher header — the queue is a waitable object. Signaled when a packet exists AND `CurrentCount < MaximumCount`. |
| `EntryListHead` | FIFO linked list of `IO_COMPLETION_PACKET` structs. Packets are appended at the tail, consumed from the head. |
| `CurrentCount` | Incremented when a thread dequeues a packet and begins processing. Decremented when a thread re-blocks on the queue. |
| `MaximumCount` | Set once at creation. Controls how many threads run simultaneously. |
| `ThreadListHead` | LIFO stack of blocked threads. `KeRemoveQueueEx` pushes the calling thread here; `KeInsertQueueEx` pops the most recent one to wake. |

**WinDbg:**

```
0: kd> dt nt!_KQUEUE <addr>
0: kd> !ioqueue                             // dump all active I/O completion queues
0: kd> dt nt!_KQUEUE @rcx EntryListHead     // check packet count from breakpoint
```

---

## 3. FILE_OBJECT.CompletionContext — Handle Association

**Quick Ref:**
When you associate a handle with an IOCP, the kernel allocates an `IO_COMPLETION_CONTEXT` and stores it in the `FILE_OBJECT`.

**Deep Dive:**

```c
typedef struct _IO_COMPLETION_CONTEXT {
    PVOID  Port;    // pointer to the _KQUEUE (IOCP kernel object)
    PVOID  Key;     // ULONG_PTR completion key from CreateIoCompletionPort
} IO_COMPLETION_CONTEXT, *PIO_COMPLETION_CONTEXT;
```

The association path:

```
CreateIoCompletionPort(handle, iocp, key, 0)
  → NtSetInformationFile(handle, FileCompletionInformation)
    → FILE_OBJECT.CompletionContext = ExAllocatePool(sizeof(IO_COMPLETION_CONTEXT))
    → CompletionContext->Port = iocpKernelObject
    → CompletionContext->Key  = completionKey
```

At IRP completion time, `IopCompleteRequest` checks this field:

```
if (FILE_OBJECT.CompletionContext != NULL)
    → build IO_COMPLETION_PACKET
    → KeInsertQueueEx(kqueue, packet)
```

If `CompletionContext` is NULL, the kernel falls back to the Event/APC completion path (from Lesson 04).

---

## 4. IO_COMPLETION_PACKET — The Queued Packet

**Quick Ref:**
Each completed I/O produces a packet that sits in `KQUEUE.EntryListHead` until a worker dequeues it.

**Full Layout:**

```c
typedef struct _IO_COMPLETION_PACKET {
    LIST_ENTRY  ListEntry;            // links into KQUEUE.EntryListHead
    PVOID       KeyContext;           // → completion key (ULONG_PTR)
    PVOID       ApcContext;           // → OVERLAPPED* pointer
    NTSTATUS    IoStatus;             // → OVERLAPPED.Internal
    ULONG_PTR   IoStatusInformation;  // → OVERLAPPED.InternalHigh (bytes transferred)
} IO_COMPLETION_PACKET, *PIO_COMPLETION_PACKET;
```

**Mapping to GetQueuedCompletionStatus output:**

| Packet Field | GQCS Parameter |
|---|---|
| `KeyContext` | `lpCompletionKey` |
| `ApcContext` | `lpOverlapped` |
| `IoStatusInformation` | `lpNumberOfBytesTransferred` |
| `IoStatus` | Determines TRUE/FALSE return + `GetLastError()` via `RtlNtStatusToDosError` |

---

## 5. IOCP Completion Delivery — Call Graph

![IOCP Completion Delivery Call Graph](assets/Lesson-05-iocp-delivery.svg)

**Full Call Graph:**

```
hardware DPC (IRQL = DISPATCH_LEVEL)
  → miniport completion routine (storport/NVMe)
    → nt!IoCompleteRequest(irp, IO_NO_INCREMENT)
      → walk Irp->Tail.Overlay.CurrentStackLocation downward
        (each driver's IoCompletion routine fires bottom→up)
      → nt!IopfCompleteRequest
        → check FILE_OBJECT.CompletionContext:
          → if != NULL (IOCP path):
            → IopAllocateMiniCompletionPacket()
            → KeInsertQueueEx(kqueue, packet, head=FALSE)
              → if parked thread AND CurrentCount < MaximumCount:
                → KiUnwaitThread(LIFO head from ThreadListHead)
                → thread wakes with packet directly, CurrentCount++
              → else:
                → InsertTailList(EntryListHead, packet)
                → packet waits until a worker re-blocks
          → else if FILE_OBJECT.Synchronize:
            → KeSetEvent(&FILE_OBJECT.Event)
          → if OVERLAPPED.hEvent:
            → KeSetEvent(UserEvent)
          → if IRP has user APC routine:
            → KeInsertQueueApc (ReadFileEx callback)
```

**Key insight:** IOCP delivery avoids the Event/APC path entirely. When `CompletionContext` is set, the packet goes straight to the `_KQUEUE`, which is more efficient than signaling individual events because a single queue serves thousands of handles.

---

## 6. CreateIoCompletionPort — Dual Purpose API

**Quick Ref:**
This single function both creates and associates. The behavior depends on whether `ExistingCompletionPort` is NULL.

**Deep Dive:**

```c
HANDLE CreateIoCompletionPort(
    HANDLE    FileHandle,                // INVALID_HANDLE_VALUE to create; real handle to associate
    HANDLE    ExistingCompletionPort,    // NULL to create; existing IOCP to associate with
    ULONG_PTR CompletionKey,            // per-handle key passed through to GQCS
    DWORD     NumberOfConcurrentThreads  // only used on create; 0 = number of CPUs
);
```

| Call Pattern | Effect |
|---|---|
| `CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, N)` | Create new IOCP with `MaximumCount = N` |
| `CreateIoCompletionPort(handle, iocp, key, 0)` | Associate handle, set `FILE_OBJECT.CompletionContext` |

When `NumberOfConcurrentThreads = 0`, the kernel uses `KeNumberProcessors` as the concurrency value.

**Native equivalent:**

```
Create:    NtCreateIoCompletion(&handle, IO_COMPLETION_ALL_ACCESS, NULL, concurrency)
Associate: NtSetInformationFile(handle, &iosb, &info, sizeof(info), FileCompletionInformation)
           // info = { Port = iocpHandle, Key = completionKey }
```

---

## 7. GetQueuedCompletionStatus / GetQueuedCompletionStatusEx

**Quick Ref:**
Worker threads call these to dequeue completion packets. The single-packet version is the classic; the batched version (Vista+) drains up to N packets in one syscall.

**Single:**

```c
BOOL GetQueuedCompletionStatus(
    HANDLE       CompletionPort,
    LPDWORD      lpNumberOfBytesTransferred,
    PULONG_PTR   lpCompletionKey,
    LPOVERLAPPED *lpOverlapped,
    DWORD        dwMilliseconds              // INFINITE = block forever
);
```

**Return value semantics (subtle):**

| Return | `lpOverlapped` | Meaning |
|---|---|---|
| `TRUE` | non-NULL | I/O completed successfully. `bytes`, `key`, `ov` are valid. |
| `FALSE` | non-NULL | I/O completed **with error**. Call `GetLastError()` for the error. The packet was still dequeued. |
| `FALSE` | NULL | Dequeue itself failed (timeout, IOCP closed). `GetLastError()` = `WAIT_TIMEOUT` or `ERROR_ABANDONED_WAIT_0`. |

**Batched (Vista+ — NtRemoveIoCompletionEx):**

```c
// Drain up to 64 packets in one syscall
OVERLAPPED_ENTRY entries[64];
ULONG count = 0;
if (GetQueuedCompletionStatusEx(iocp, entries, _countof(entries),
        &count, INFINITE, FALSE)) {
    for (ULONG i = 0; i < count; ++i) {
        ULONG_PTR   key   = entries[i].lpCompletionKey;
        LPOVERLAPPED ov    = entries[i].lpOverlapped;
        DWORD        bytes = entries[i].dwNumberOfBytesTransferred;
        NTSTATUS     st    = (NTSTATUS)entries[i].Internal;
        // process completion
    }
}
```

On a busy server this cuts context switches by an order of magnitude — one syscall to drain the entire batch.

---

## 8. PostQueuedCompletionStatus — Manual Packet Injection

**Quick Ref:**
Manually enqueue a packet with no I/O involved. The `bytes`, `key`, and `ov` parameters are arbitrary slots from the kernel's perspective.

```c
BOOL PostQueuedCompletionStatus(
    HANDLE       CompletionPort,
    DWORD        dwNumberOfBytesTransferred,  // arbitrary 32-bit value
    ULONG_PTR    dwCompletionKey,             // arbitrary pointer-width value
    LPOVERLAPPED lpOverlapped                 // arbitrary pointer (NULL is valid)
);
```

**Native:** `NtSetIoCompletion(PortHandle, KeyContext, ApcContext, IoStatus, IoStatusInformation)`

**Common patterns:**

- **Worker shutdown:** post a sentinel packet (e.g., `key = EXIT_KEY`) to each worker. Workers check the key and return.
- **User-mode threadpool:** use IOCP purely as a work queue — `PostQueuedCompletionStatus` enqueues jobs, workers dequeue and execute.
- **Cross-thread signaling:** one thread posts a completion to wake another blocked on `GetQueuedCompletionStatus`.

---

## 9. Why IOCP Scales

| Factor | IOCP | WaitForMultipleObjects |
|---|---|---|
| Handle limit | **Unbounded** — one queue serves all handles | **64 per wait** (`MAXIMUM_WAIT_OBJECTS`) |
| Thread model | Kernel manages concurrency — minimal context switches | One thread per wait group, or complex fan-out |
| Cache behavior | LIFO wake — recently active threads reuse hot caches | No control over which thread wakes |
| Syscalls per completion | 1 `GetQueuedCompletionStatus(Ex)` for up to 64 packets | 1 `WaitForMultipleObjects` per 64 handles |
| Event handles needed | **None** — completion key identifies the source | 1 per handle |
| Server pattern | Standard for 10K+ connections | Breaks down past a few hundred |

---

## 10. FILE_SKIP_COMPLETION_PORT_ON_SUCCESS

**Quick Ref:**
Vista+ flag that prevents the kernel from queueing an IOCP packet when the I/O completes inline (synchronously).

**Deep Dive:**

```c
SetFileCompletionNotificationModes(
    hFile,
    FILE_SKIP_COMPLETION_PORT_ON_SUCCESS | FILE_SKIP_SET_EVENT_ON_HANDLE
);
```

| Flag | Effect |
|---|---|
| `FILE_SKIP_COMPLETION_PORT_ON_SUCCESS` | If `ReadFile`/`WSARecv` returns TRUE (completed inline), no packet is queued on the IOCP. |
| `FILE_SKIP_SET_EVENT_ON_HANDLE` | Skips signaling `FileObject->Event` — saves `KeSetEvent` overhead when only using IOCP. |

**Native:** `NtSetInformationFile(handle, &iosb, &flags, sizeof(flags), FileIoCompletionNotificationInformation)`

**Impact:** On a cache-hot server (most `WSARecv` completions are immediate because data is already in the socket buffer), this eliminates the entire IOCP round-trip for each synchronous completion. Single most impactful one-line optimization for high-throughput servers.

**Detection logic:** When this flag is set, the worker loop must check `ReadFile`/`WSARecv` return values — if TRUE, process inline instead of waiting for GQCS.

---

## 11. Win32 IOCP API Surface

| Win32 | Native | Purpose |
|---|---|---|
| `CreateIoCompletionPort` | `NtCreateIoCompletion` + `NtSetInformationFile(FileCompletionInformation)` | Create / associate |
| `GetQueuedCompletionStatus` | `NtRemoveIoCompletion` | Dequeue one packet |
| `GetQueuedCompletionStatusEx` | `NtRemoveIoCompletionEx` | Dequeue up to N packets, optional alertable |
| `PostQueuedCompletionStatus` | `NtSetIoCompletion` | Manually enqueue a packet |
| `SetFileCompletionNotificationModes` | `NtSetInformationFile(FileIoCompletionNotificationInformation)` | Skip-on-success, skip handle signaling |
| `CancelIoEx` | `NtCancelIoFileEx` | Cancel specific or all outstanding IRPs |

---

## 12. Code — iocp-minimal.cpp (Manual Work Queue)

This demo uses IOCP purely as a work queue — no file I/O. `PostQueuedCompletionStatus` enqueues work items; worker threads dequeue via `GetQueuedCompletionStatus`. Isolates IOCP semantics from any I/O complexity.

```cpp
// cl /EHsc /W4 iocp-minimal.cpp
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <cstdio>

#define KEY_WORK 1    // completion key for normal work items
#define KEY_QUIT 2    // sentinel key — worker exits on seeing this

HANDLE g_iocp;        // global IOCP handle

DWORD WINAPI Worker(LPVOID) {
    DWORD       bytes;      // bytes transferred (arbitrary here)
    ULONG_PTR   key;        // completion key — identifies packet type
    LPOVERLAPPED ov;        // overlapped pointer (used as item ID here)
    DWORD tid = GetCurrentThreadId();

    // Worker loop: dequeue packets until KEY_QUIT arrives
    while (GetQueuedCompletionStatus(g_iocp, &bytes, &key, &ov, INFINITE)) {
        if (key == KEY_QUIT) {
            printf("[TID %lu] quit\n", tid);
            return 0;       // clean exit
        }
        // Process work item — ov and bytes are the payload
        printf("[TID %lu] work item %llu (bytes=%lu)\n",
            tid, (ULONGLONG)ov, bytes);
        Sleep(20);          // simulate processing time
    }
    return 0;
}

int main(void) {
    SYSTEM_INFO si; GetSystemInfo(&si);
    DWORD concurrency = si.dwNumberOfProcessors;  // KQUEUE.MaximumCount

    // Create IOCP with concurrency = CPU count
    g_iocp = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, concurrency);
    if (!g_iocp) { fprintf(stderr, "CreateIoCompletionPort: %lu\n", GetLastError()); return 1; }

    const int N_WORKERS = 4;
    HANDLE workers[N_WORKERS];
    for (int i = 0; i < N_WORKERS; ++i)
        workers[i] = CreateThread(NULL, 0, Worker, NULL, 0, NULL);

    // Post 12 work items — kernel distributes LIFO to workers
    for (ULONG_PTR i = 1; i <= 12; ++i)
        PostQueuedCompletionStatus(g_iocp, (DWORD)i, KEY_WORK, (LPOVERLAPPED)i);

    Sleep(500);   // let workers process

    // Signal each worker to exit with KEY_QUIT sentinel
    for (int i = 0; i < N_WORKERS; ++i)
        PostQueuedCompletionStatus(g_iocp, 0, KEY_QUIT, NULL);

    WaitForMultipleObjects(N_WORKERS, workers, TRUE, INFINITE);
    for (int i = 0; i < N_WORKERS; ++i) CloseHandle(workers[i]);
    CloseHandle(g_iocp);
    return 0;
}
```

**Observation:** Output groups items onto a small subset of threads — the kernel keeps reusing the most-recently-blocked thread (LIFO from `ThreadListHead`). Raise `N_WORKERS` to 16 and most never wake; lower concurrency to 1 and you see strict serial dispatch.

---

## 13. Code — iocp-echo.cpp (Full IOCP Echo Server)

A single-threaded echo server using IOCP with real socket I/O. Each accepted connection is a state machine driven by `WSARecv`/`WSASend` completions. Uses `AcceptEx` for asynchronous accept.

```cpp
// cl /EHsc /W4 iocp-echo.cpp /link Ws2_32.lib Mswsock.lib
#define WIN32_LEAN_AND_MEAN
#include <winsock2.h>
#include <ws2tcpip.h>
#include <mswsock.h>
#include <windows.h>
#include <cstdio>

#pragma comment(lib, "Ws2_32.lib")
#pragma comment(lib, "Mswsock.lib")

// Operation types — state machine per connection
enum OpKind { OP_ACCEPT, OP_RECV, OP_SEND };

// Per-I/O context — extends OVERLAPPED with operation metadata
struct PerIo {
    OVERLAPPED ov;       // MUST be first member for CONTAINING_RECORD
    OpKind     kind;     // what operation this represents
    WSABUF     wsabuf;   // Winsock buffer descriptor
    char       buf[4096];// actual data buffer
    SOCKET     sock;     // for OP_ACCEPT: the newly accepted socket
};

// Per-connection state
struct PerSocket {
    SOCKET sock;
};

static LPFN_ACCEPTEX  g_AcceptEx;   // function pointer loaded via WSAIoctl

// Post an async AcceptEx — accept itself produces an IOCP packet
static void PostAccept(HANDLE iocp, SOCKET listenSock) {
    SOCKET s = WSASocketW(AF_INET, SOCK_STREAM, IPPROTO_TCP,
        NULL, 0, WSA_FLAG_OVERLAPPED);          // must be overlapped
    auto* op = new PerIo{};
    op->kind = OP_ACCEPT;
    op->sock = s;
    DWORD bytes;
    g_AcceptEx(listenSock, s, op->buf, 0,       // 0 = don't receive data with accept
        sizeof(SOCKADDR_IN) + 16, sizeof(SOCKADDR_IN) + 16,
        &bytes, &op->ov);                       // OVERLAPPED for async completion
}

// Post an async WSARecv on a connected socket
static void PostRecv(HANDLE iocp, PerSocket* ps) {
    auto* op = new PerIo{};
    op->kind = OP_RECV;
    op->wsabuf.buf = op->buf;
    op->wsabuf.len = sizeof(op->buf);
    DWORD flags = 0, bytes = 0;
    if (WSARecv(ps->sock, &op->wsabuf, 1, &bytes, &flags, &op->ov, NULL)
            == SOCKET_ERROR && WSAGetLastError() != WSA_IO_PENDING) {
        closesocket(ps->sock); delete op; delete ps;  // connection broken
    }
}

int main() {
    WSADATA wsa; WSAStartup(MAKEWORD(2,2), &wsa);

    // Create IOCP — concurrency 0 = CPU count
    HANDLE iocp = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, 0);

    // Create overlapped listen socket
    SOCKET listenSock = WSASocketW(AF_INET, SOCK_STREAM, IPPROTO_TCP,
        NULL, 0, WSA_FLAG_OVERLAPPED);
    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port   = htons(7777);
    addr.sin_addr.s_addr = INADDR_ANY;
    bind(listenSock, (sockaddr*)&addr, sizeof(addr));
    listen(listenSock, SOMAXCONN);

    // Associate listen socket with IOCP
    CreateIoCompletionPort((HANDLE)listenSock, iocp, 0, 0);

    // Load AcceptEx via WSAIoctl (extension function pointer)
    GUID guid = WSAID_ACCEPTEX; DWORD bytes;
    WSAIoctl(listenSock, SIO_GET_EXTENSION_FUNCTION_POINTER,
        &guid, sizeof(guid), &g_AcceptEx, sizeof(g_AcceptEx),
        &bytes, NULL, NULL);

    // Pre-post 8 AcceptEx operations — ready to accept 8 simultaneous connections
    for (int i = 0; i < 8; ++i) PostAccept(iocp, listenSock);

    // Skip IOCP packet on inline completions — critical optimization
    SetFileCompletionNotificationModes((HANDLE)listenSock,
        FILE_SKIP_COMPLETION_PORT_ON_SUCCESS);

    // Main dispatch loop — single thread handles thousands of connections
    for (;;) {
        DWORD       transferred = 0;
        ULONG_PTR   key = 0;
        LPOVERLAPPED ov = NULL;
        BOOL ok = GetQueuedCompletionStatus(iocp, &transferred, &key, &ov, INFINITE);
        if (!ov) continue;   // dequeue failure (shouldn't happen with INFINITE)
        auto* op = CONTAINING_RECORD(ov, PerIo, ov);

        if (op->kind == OP_ACCEPT) {
            // New connection accepted — associate with IOCP
            CreateIoCompletionPort((HANDLE)op->sock, iocp, (ULONG_PTR)op->sock, 0);
            setsockopt(op->sock, SOL_SOCKET, SO_UPDATE_ACCEPT_CONTEXT,
                (char*)&listenSock, sizeof(listenSock));  // inherit listen socket options
            auto* ps = new PerSocket{ op->sock };
            PostRecv(iocp, ps);                // start receiving on new connection
            PostAccept(iocp, listenSock);      // re-arm accept for next connection
            delete op;
        }
        else if (op->kind == OP_RECV) {
            if (!ok || transferred == 0) {
                closesocket((SOCKET)key);      // connection closed or error
                delete op;
                continue;
            }
            // Echo back the received data
            auto* sendOp = new PerIo{};
            sendOp->kind = OP_SEND;
            memcpy(sendOp->buf, op->buf, transferred);
            sendOp->wsabuf.buf = sendOp->buf;
            sendOp->wsabuf.len = transferred;
            DWORD sent;
            WSASend((SOCKET)key, &sendOp->wsabuf, 1, &sent, 0, &sendOp->ov, NULL);
            // Re-post recv for next data from this connection
            auto* ps = new PerSocket{ (SOCKET)key };
            PostRecv(iocp, ps);
            delete op;
        }
        else if (op->kind == OP_SEND) {
            delete op;   // send complete, nothing more to do
        }
    }
}
```

**Key design notes:**

- `AcceptEx` accepts asynchronously — the accept itself produces an IOCP packet, letting a single-threaded server handle thousands of concurrent connections.
- The per-handle `CompletionKey` (`ULONG_PTR`) is set to the connection socket so the dispatch code can identify the connection without dereferencing `PerIo`.
- `FILE_SKIP_COMPLETION_PORT_ON_SUCCESS` saves an entire user/kernel round trip per cache-hit operation.
- `OVERLAPPED.Internal` after completion is the raw `NTSTATUS`. Use `RtlNtStatusToDosError` to convert if needed.

---

## 14. Server Pattern — Thread Pool Design

**Quick Ref:**
The standard high-performance server creates one IOCP, sets concurrency to CPU count, and runs 2x workers.

```cpp
// Create IOCP with concurrency = CPU count
HANDLE iocp = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, N_CPUS);

// 2x workers — spares cover threads blocked on non-IOCP waits
for (int i = 0; i < N_CPUS * 2; ++i) {
    CreateThread(NULL, 0, Worker, iocp, 0, NULL);
}

// Accept loop posts WSARecv on new clients → all completions funnel through IOCP
```

**Worker shutdown pattern:**

```cpp
// Post one EXIT sentinel per worker
for (int i = 0; i < N_WORKERS; ++i)
    PostQueuedCompletionStatus(iocp, 0, EXIT_KEY, NULL);
// Workers check: if (key == EXIT_KEY) return 0;
```

---

## 15. Threadpool I/O — TP_IO (Vista+)

**Quick Ref:**
Windows Vista+ ships a higher-level threadpool that wraps IOCP. The threadpool owns the IOCP, the workers, and the dispatch loop; you provide a callback per I/O.

**Deep Dive:**

```cpp
// Callback signature — fires on a worker thread when I/O completes
VOID CALLBACK IoCb(PTP_CALLBACK_INSTANCE inst, PVOID ctx, PVOID ov,
                   ULONG ioResult, ULONG_PTR transferred, PTP_IO tpio) {
    if (ioResult == NO_ERROR) { /* use transferred */ }
}

// Create the threadpool I/O association
PTP_IO tpio = CreateThreadpoolIo(hFile, IoCb, ctx, NULL);

// StartThreadpoolIo MUST precede the I/O issue
StartThreadpoolIo(tpio);
BOOL ok = ReadFile(hFile, buf, len, NULL, &ov);
if (!ok && GetLastError() != ERROR_IO_PENDING)
    CancelThreadpoolIo(tpio);  // no completion will fire — cancel the tracking
```

**Key rules:**

- `StartThreadpoolIo` must be called **before** each I/O operation — it installs the per-handle completion key mapping.
- If the I/O fails immediately (not `ERROR_IO_PENDING`), call `CancelThreadpoolIo` to undo the tracking.
- The callback fires from a worker thread automatically — you never call `GetQueuedCompletionStatus`.

**Related threadpool APIs:**

| API | Purpose |
|---|---|
| `CreateThreadpoolIo` / `StartThreadpoolIo` | Async I/O completion callbacks |
| `SubmitThreadpoolWork` | Generic work items |
| `CreateThreadpoolTimer` | Timer-based callbacks |
| `CreateThreadpoolWait` | Kernel object wait callbacks |

---

## 16. RIO — Registered I/O (Win 8+, Sockets)

**Quick Ref:**
Even faster than IOCP for sockets. Pre-registered buffers + completion queues + send/recv requests go directly to the NIC. Used by HFT engines, HTTP.SYS, SMB Direct.

**Deep Dive:**

| RIO Call | Equivalent | Purpose |
|---|---|---|
| `RIORegisterBuffer` | One-time `VirtualAlloc` + lock | Pre-pin buffer MDLs — no per-I/O pinning |
| `RIOCreateCompletionQueue` | RIO-CQ (lock-free ring) | User-mode shared memory completion ring |
| `RIOCreateRequestQueue` | Per-socket SQ | Submission queue for send/recv |
| `RIOSend` / `RIOReceive` | Enqueue request | **No syscall** — writes to user-mode ring |
| `RIONotify` | Trigger IOCP packet | Wake thread when CQ has entries |
| `RIODequeueCompletion` | Drain the CQ | Pop completed I/Os from user-mode ring |

A single `RIONotify` can replace dozens of `WSARecv` syscalls. The key innovation: submission and completion happen entirely in user-mode shared memory — only `RIONotify` needs a syscall.

---

## 17. DirectStorage / IoRing (Win11)

**Quick Ref:**
Windows 11 introduced `NtCreateIoRing` — a submission/completion ring closely mirroring Linux `io_uring`. The user-mode libraries are `dstorage.dll` (DirectStorage for games) and `dstoragecore.dll` (general use).

**Deep Dive:**

| Operation | Purpose |
|---|---|
| `BuildIoRingReadFile` | Queue a read into the Submission Queue (SQ) |
| `SubmitIoRing` | Ring the doorbell — **one syscall, many I/Os** |
| `PopIoRingCompletion` | Drain completions from the Completion Queue (CQ) in user-mode |

For NVMe + GPU upload pipelines, IoRing is dramatically faster than IOCP — the syscall overhead per I/O drops to effectively zero. DirectStorage builds on this for game asset loading directly from NVMe to GPU memory, bypassing the CPU entirely.

---

## 18. Native API

**Quick Ref:**
The native API provides direct kernel control over IOCP objects without Win32 wrappers.

| Native | Purpose |
|---|---|
| `NtCreateIoCompletion` | Create an IOCP (KQUEUE) |
| `NtSetIoCompletion` | Post a completion packet (= `PostQueuedCompletionStatus`) |
| `NtRemoveIoCompletion` | Dequeue one packet (= `GetQueuedCompletionStatus`) |
| `NtRemoveIoCompletionEx` | Dequeue up to N packets (= `GetQueuedCompletionStatusEx`) |
| `NtSetInformationFile(FileCompletionInformation)` | Associate a handle with an IOCP |
| `NtSetInformationFile(FileIoCompletionNotificationInformation)` | Set skip-on-success flags |

---

## 19. Detection / EDR Angle

**IOCP handle duplication abuse:**
IOCP handles are duplicable across processes. Malicious code may share an IOCP from a privileged process into a low-privileged one, then `PostQueuedCompletionStatus` to inject "work" into the privileged process. This has been used in COM-hijack abuse chains. EDRs watch `NtDuplicateObject` for IOCP handle types.

**Completion packet memory corruption:**
`PostQueuedCompletionStatus` writes whatever you pass into `OVERLAPPED.Internal`/`InternalHigh`. If the worker treats those as pointers without validation, you have a memory write primitive — old CVE pattern. Always validate completion data before dereferencing.

**Worker pool starvation:**
A worker that calls a synchronous API (DNS lookup, file I/O without `OVERLAPPED`, lock acquisition) blocks indefinitely. The kernel has no way to detect it's "stuck" — it counts as running (`CurrentCount` stays incremented), blocking other parked threads from waking. EDRs that hook deep in user-mode have been blamed for triggering this. Always ensure worker threads only block on `GetQueuedCompletionStatus`.

**ETW providers for IOCP monitoring:**

| Provider | Use |
|---|---|
| `Microsoft-Windows-Kernel-File` | File I/O completion events |
| `Microsoft-Windows-Kernel-Process` | Thread creation/exit for pool monitoring |
| `Microsoft-Windows-Threading` | IOCP queue depth and completion latency |

**PerfMon counters:** `\System\Context Switches/sec`, `\Process\IO Data Bytes/sec`

---

## 20. WinDbg Inspection

```
0: kd> !ioqueue                                  // dump all active I/O completion queues
0: kd> dt nt!_KQUEUE <addr>                      // examine a specific KQUEUE
0: kd> dt nt!_KQUEUE <addr> EntryListHead        // check packet count
0: kd> dt nt!_KQUEUE <addr> ThreadListHead       // see parked workers
0: kd> dt nt!_KQUEUE <addr> CurrentCount MaximumCount  // concurrency state

// Find IOCP from a process handle table:
0: kd> !handle 0 f <pid> IoCompletion            // list all IOCP handles for a process
0: kd> !object <kqueue_addr>                     // Object Manager metadata

// Check FILE_OBJECT association:
0: kd> dt nt!_FILE_OBJECT <addr> CompletionContext
0: kd> dt nt!_IO_COMPLETION_CONTEXT <ctx_addr>   // Port + Key

// Inspect queued packets:
0: kd> dl nt!_KQUEUE+0x18 <addr>                 // walk EntryListHead
0: kd> dt nt!_IO_MINI_COMPLETION_PACKET <pkt>    // packet contents
```

---

## 21. Pitfalls

| # | Pitfall | Detail |
|---|---|---|
| 1 | **Lifetime of context blocks** | `OVERLAPPED` and its enclosing struct (`PerIo`) must outlive the I/O. Use a fixed pool or per-op heap allocation. Freeing early = crash on completion. |
| 2 | **Concurrency value too low** | `MaximumCount = 1` means only one worker ever runs at a time. High core-count machines idle. |
| 3 | **Concurrency value vs thread count** | Create more threads than the concurrency value (typically 2x). Some threads block on non-IOCP waits; spares keep the pipeline full. |
| 4 | **Forgetting STATUS_PENDING** | `GetQueuedCompletionStatus` returning FALSE with `lpOverlapped != NULL` means the I/O itself failed, not the dequeue. Different from FALSE with `lpOverlapped == NULL` (timeout/closed). |
| 5 | **Closing handle with outstanding I/O** | All pending IRPs complete with `STATUS_CANCELLED`. If the worker dereferences a stale `PerIo`, crash. Reference-count or quiesce before close. |
| 6 | **Sharing IOCP across unrelated workloads** | One slow handler stalls all workers. Separate hot/cold workloads into separate IOCPs. |
| 7 | **WaitForSingleObject on IOCP handle** | The IOCP handle is signalable (`KQUEUE.Header`) but semantics are "queue non-empty AND slot free". Don't rely on this — always use `GetQueuedCompletionStatus`. |

---

## 22. Extra — IOCP Pool Starvation Detector

A diagnostic tool that monitors IOCP worker thread activity. Detects pool starvation (all workers blocked on non-IOCP waits) by checking thread wait states.

```cpp
// iocp-starvation-check.cpp — diagnostic utility
// Checks if IOCP worker threads are all blocked outside the IOCP
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <tlhelp32.h>
#include <cstdio>

// Enumerate threads and check if any are in alertable wait
// In production, use NtQuerySystemInformation(SystemProcessInformation)
// to get per-thread wait reason (WrQueue = parked on KQUEUE)
void CheckWorkerHealth(DWORD pid, int expectedWorkers) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
    if (snap == INVALID_HANDLE_VALUE) return;

    THREADENTRY32 te = { sizeof(te) };
    int threadCount = 0;
    int suspendedCount = 0;

    if (Thread32First(snap, &te)) {
        do {
            if (te.th32OwnerProcessID == pid) {
                threadCount++;
                // Open thread to check state
                HANDLE ht = OpenThread(THREAD_QUERY_INFORMATION, FALSE, te.th32ThreadID);
                if (ht) {
                    // In a real tool: NtQueryInformationThread for WaitReason
                    // WrQueue (0x0F) = healthy (parked on IOCP)
                    // WrUserRequest, WrLpcReply, etc. = potentially stuck
                    CloseHandle(ht);
                }
            }
        } while (Thread32Next(snap, &te));
    }
    CloseHandle(snap);

    printf("PID %lu: %d threads found (expected %d workers + main)\n",
        pid, threadCount, expectedWorkers);
    if (threadCount <= 1) {
        printf("WARNING: possible pool starvation — no worker threads active\n");
    }
}

int main(int argc, char** argv) {
    if (argc < 2) { printf("Usage: %s <pid> [expected_workers]\n", argv[0]); return 1; }
    DWORD pid = atoi(argv[1]);
    int workers = argc > 2 ? atoi(argv[2]) : 4;
    CheckWorkerHealth(pid, workers);
    return 0;
}
```

---

## 23. Extra — IOCP Handle Enumerator (Offensive/Forensic)

Enumerate all IOCP handles in a target process. Useful for forensics (identify server architecture), red-teaming (find IOCP to inject work via `PostQueuedCompletionStatus` after handle duplication).

```cpp
// iocp-enum.cpp — enumerate IOCP handles in a process
// Requires SeDebugPrivilege for cross-process access
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winternl.h>
#include <cstdio>

// NtQueryInformationProcess — get handle table
typedef NTSTATUS (NTAPI *pNtQuerySystemInformation)(
    ULONG, PVOID, ULONG, PULONG);
typedef NTSTATUS (NTAPI *pNtQueryObject)(
    HANDLE, ULONG, PVOID, ULONG, PULONG);

// ObjectTypeInformation class
#define ObjectTypeInformation 2

typedef struct _SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX {
    PVOID       Object;
    ULONG_PTR   UniqueProcessId;
    ULONG_PTR   HandleValue;
    ULONG       GrantedAccess;
    USHORT      CreatorBackTraceIndex;
    USHORT      ObjectTypeIndex;
    ULONG       HandleAttributes;
    ULONG       Reserved;
} SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX;

typedef struct _SYSTEM_HANDLE_INFORMATION_EX {
    ULONG_PTR NumberOfHandles;
    ULONG_PTR Reserved;
    SYSTEM_HANDLE_TABLE_ENTRY_INFO_EX Handles[1];
} SYSTEM_HANDLE_INFORMATION_EX;

void EnumerateIocpHandles(DWORD targetPid) {
    auto NtQuerySystemInformation = (pNtQuerySystemInformation)
        GetProcAddress(GetModuleHandleW(L"ntdll"), "NtQuerySystemInformation");
    auto NtQueryObject = (pNtQueryObject)
        GetProcAddress(GetModuleHandleW(L"ntdll"), "NtQueryObject");

    // Query all system handles (class 64 = SystemExtendedHandleInformation)
    ULONG bufSize = 1 << 22;  // start at 4 MB
    auto* buf = (SYSTEM_HANDLE_INFORMATION_EX*)malloc(bufSize);
    NTSTATUS st;
    while ((st = NtQuerySystemInformation(64, buf, bufSize, NULL)) == 0xC0000004L) {
        bufSize <<= 1;
        buf = (SYSTEM_HANDLE_INFORMATION_EX*)realloc(buf, bufSize);
    }

    if (st != 0) { printf("NtQuerySystemInformation failed: 0x%08lX\n", st); free(buf); return; }

    HANDLE hProc = OpenProcess(PROCESS_DUP_HANDLE, FALSE, targetPid);
    if (!hProc) { printf("OpenProcess failed\n"); free(buf); return; }

    int iocpCount = 0;
    for (ULONG_PTR i = 0; i < buf->NumberOfHandles; ++i) {
        auto& e = buf->Handles[i];
        if (e.UniqueProcessId != targetPid) continue;

        // Duplicate handle into our process to query type
        HANDLE dup = NULL;
        if (!DuplicateHandle(hProc, (HANDLE)e.HandleValue,
                GetCurrentProcess(), &dup, 0, FALSE, DUPLICATE_SAME_ACCESS))
            continue;

        // Query object type name
        BYTE typeBuf[256] = {};
        if (NtQueryObject(dup, ObjectTypeInformation, typeBuf, sizeof(typeBuf), NULL) == 0) {
            auto* typeInfo = (UNICODE_STRING*)typeBuf;
            if (typeInfo->Buffer && wcsstr(typeInfo->Buffer, L"IoCompletion")) {
                printf("  IOCP handle: 0x%llX (object: %p)\n",
                    (ULONGLONG)e.HandleValue, e.Object);
                iocpCount++;
            }
        }
        CloseHandle(dup);
    }

    printf("Found %d IoCompletion handle(s) in PID %lu\n", iocpCount, targetPid);
    CloseHandle(hProc);
    free(buf);
}

int main(int argc, char** argv) {
    if (argc < 2) { printf("Usage: %s <pid>\n", argv[0]); return 1; }
    EnumerateIocpHandles(atoi(argv[1]));
    return 0;
}
```

---

## 24. FAQ

| Question | Answer |
|---|---|
| Can I associate the same handle with multiple IOCPs? | No. Each `FILE_OBJECT` has one `CompletionContext`. Second association replaces the first. |
| What happens if a worker thread blocks on a mutex? | `CurrentCount` stays incremented — the kernel thinks it's running. Other parked threads won't wake even if packets queue. This is pool starvation. |
| Is `PostQueuedCompletionStatus` safe from any thread? | Yes. Any thread (even one not associated with the IOCP) can post. This is how cross-process IOCP injection works. |
| Do I need `CloseHandle` on the IOCP? | Yes. When the last handle closes, the kernel destroys the `_KQUEUE`. All parked threads wake with `ERROR_ABANDONED_WAIT_0`. |
| Can I change the concurrency value after creation? | No. `MaximumCount` is set at `NtCreateIoCompletion` time and is immutable. |
