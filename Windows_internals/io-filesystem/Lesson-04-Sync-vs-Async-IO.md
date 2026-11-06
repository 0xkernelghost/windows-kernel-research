# Lesson 04 — Synchronous vs Asynchronous I/O

![Sync vs Async I/O](assets/Lesson-04-sync-vs-async.svg)

---

## 1. Overview

**Quick Revision:**  
Synchronous I/O blocks the calling thread until the IRP completes. Asynchronous I/O (FILE_FLAG_OVERLAPPED) returns immediately — the thread is free while the IRP is in flight. Async completion is signaled via an event, an IOCP packet, or an APC callback.

**Deep Dive:**  
At the kernel level, `NtReadFile` is always "potentially async." The sync/async decision depends on how the file handle was opened:
- **No FILE_FLAG_OVERLAPPED:** `NtReadFile` calls `KeWaitForSingleObject` on the `FILE_OBJECT.Event` before returning. The thread goes to Wait state in the scheduler.
- **FILE_FLAG_OVERLAPPED:** `NtReadFile` returns `STATUS_PENDING` immediately if the IRP cannot complete inline. The thread continues running. On completion, the kernel signals `OVERLAPPED.hEvent` (via `KeSetEvent`), inserts an IOCP packet (via `KeInsertQueueEx`), or queues a user APC (for `ReadFileEx`).

The OVERLAPPED structure is not just user-mode bookkeeping — its address travels with the IRP. The kernel writes `IoStatus.Status` and `IoStatus.Information` back into `OVERLAPPED.Internal` and `OVERLAPPED.InternalHigh` on completion.

---

## 2. Synchronous I/O

### Quick Reference

```c
DWORD read;
ReadFile(hFile, buf, 1024, &read, NULL);   // returns when done
```

Behind the scenes: I/O Manager sends IRP, blocks the calling thread until complete.

### Deep Dive

**Limitations:**
- Single-threaded server scales poorly — one I/O at a time per thread.
- For high-throughput, need many threads → context switch overhead.
- The thread consumes a kernel stack slot while blocked — at scale this wastes non-paged pool.

**Internal flow:**
1. `ReadFile` → `KERNELBASE!ReadFile` → `ntdll!NtReadFile` → syscall
2. `nt!NtReadFile` allocates IRP, sets up `IO_STACK_LOCATION` for `IRP_MJ_READ`
3. `IoCallDriver` dispatches through the device stack
4. `NtReadFile` calls `KeWaitForSingleObject(&FileObject->Event)` — thread blocks
5. When IRP completes, `IoCompleteRequest` signals `FileObject->Event`
6. Thread wakes, `NtReadFile` copies `IoStatus.Information` to `*lpBytesRead`, returns `STATUS_SUCCESS`
7. Win32 layer converts NTSTATUS to BOOL (TRUE = success)

**WinDbg — identify blocked sync I/O:**
```
kd> !thread <ETHREAD>
// State: Waiting
// Wait reason: Executive
// Wait objects: nt!_KEVENT at <FILE_OBJECT+offset>

kd> !irpfind
// find outstanding IRPs — match to the blocked thread
```

---

## 3. Asynchronous (OVERLAPPED) I/O

### Quick Reference

Open file with `FILE_FLAG_OVERLAPPED`, supply an `OVERLAPPED` structure to `ReadFile`:

```c
HANDLE h = CreateFileW(L"data.bin", GENERIC_READ, 0, NULL, OPEN_EXISTING,
    FILE_FLAG_OVERLAPPED, NULL);

OVERLAPPED ov = {};
ov.hEvent = CreateEvent(NULL, TRUE, FALSE, NULL);   // manual-reset event
ov.Offset = 0;       // start offset (file pointer NOT used in async mode)
ov.OffsetHigh = 0;

BOOL ok = ReadFile(h, buf, 1024, NULL, &ov);
if (!ok && GetLastError() == ERROR_IO_PENDING) {
    // I/O in progress — thread can do other work
}

// later, wait for it:
WaitForSingleObject(ov.hEvent, INFINITE);
DWORD bytesRead;
GetOverlappedResult(h, &ov, &bytesRead, FALSE);
```

### Deep Dive — OVERLAPPED ↔ IRP Mapping

The OVERLAPPED is not just bookkeeping for user mode — its address travels with the IRP:

| OVERLAPPED field | IRP field | Purpose |
|---|---|---|
| `Internal` | `IoStatus.Status` | NTSTATUS — `STATUS_PENDING` while inflight |
| `InternalHigh` | `IoStatus.Information` | Bytes transferred |
| `hEvent` | `UserEvent` | `KeSetEvent` on completion |
| `Offset / OffsetHigh` | `Parameters.Read.ByteOffset` | Captured once by `NtReadFile` |
| `&ov` (address) | `Tail.Overlay.UserIosb` | Kernel writes back `IoStatus` here |

**How it works internally:**
1. `NtReadFile` reads the user-mode `OVERLAPPED*` once
2. Captures `Offset/OffsetHigh` into `IRP->Parameters.Read.ByteOffset`
3. Stashes the original `OVERLAPPED*` in `Tail.Overlay.UserIosb` — so completion can write `IoStatus.Status/Information` back into `Internal/InternalHigh`
4. The `hEvent` you set is captured into the kernel — the file-system driver calls `KeSetEvent` on it from the completion path

**The hEvent signal logic:**
- If `hEvent` is non-NULL → only the event is signaled
- If `hEvent` is NULL → the file handle itself signals (works only with one outstanding I/O)
- The "manual-reset" requirement isn't enforced by the kernel — it matters because auto-reset events get consumed by the first waiter, so if two threads race on the same OVERLAPPED you lose the wakeup

**Critical rule:** Never reuse an `OVERLAPPED` until `GetOverlappedResult` returns — the kernel writes back `Internal/InternalHigh` asynchronously.

---

## 4. Callback Completion (ReadFileEx)

### Quick Reference

```c
VOID CALLBACK MyCompletion(DWORD err, DWORD bytes, LPOVERLAPPED ov) {
    // runs as user APC in the issuing thread, only during alertable wait
}

OVERLAPPED ov = {};
ReadFileEx(hFile, buf, 1024, &ov, MyCompletion);

// thread MUST do alertable wait for callback to fire:
SleepEx(INFINITE, TRUE);   // or WaitForSingleObjectEx, etc.
```

### Deep Dive

- **Pros:** No event handle needed; callback fires automatically.
- **Cons:** Requires an alertable wait — limits design patterns. The thread must enter an alertable wait (`SleepEx`, `WaitForSingleObjectEx`, `MsgWaitForMultipleObjectsEx`) for the APC to be delivered.
- **Internally:** `NtReadFile` is called with `ApcRoutine` set. On IRP completion, the kernel queues a user-mode APC to the issuing thread. The APC delivers during the next alertable wait.
- **Thread affinity:** The callback always fires on the issuing thread — you cannot migrate it. This is a key difference from IOCP, where any thread in the port's pool can dequeue.

---

## 5. Cancellation

### Quick Reference

```c
CancelIo(hFile);          // cancels all pending I/O on this handle by current thread
CancelIoEx(hFile, &ov);   // cancels specific I/O (or all if ov=NULL)
```

Native: `NtCancelIoFile`.

### Deep Dive — Cancellation Semantics

`CancelIoEx(hFile, &ov)` sets `IRP.Cancel = TRUE`, raises IRQL to `DISPATCH_LEVEL`, locks the IRP's cancel spinlock, then calls the driver's registered `CancelRoutine`. If no cancel routine is registered the IRP simply continues — **cancellation is cooperative**.

**Per-driver cancel behavior:**
- **NTFS:** Sets cancel routines on every IRP queued on a per-FCB cancel list.
- **storport:** Sets one on every IRP queued on the LUN.
- **Cache Manager reads:** Never get a cancel routine because there's nothing to cancel — `CcCopyRead` runs synchronously.

**Testing for pending before cleanup:**
```c
if ((NTSTATUS)ov.Internal == STATUS_PENDING) {
    CancelIoEx(h, &ov);
    WaitForSingleObject(ov.hEvent, INFINITE);   // must wait for completion/cancellation
}
```

**CancelSynchronousIo:** The only way to cancel a synchronous I/O from a different thread — how a GUI cancels a slow `ReadFile` invoked by a background worker.

---

## 6. Practical Pattern: Many Parallel Reads

### Quick Reference

```c
const int N = 10;
HANDLE evts[N];
OVERLAPPED ovs[N];
char* bufs[N];

for (int i = 0; i < N; ++i) {
    evts[i] = CreateEvent(NULL, TRUE, FALSE, NULL);
    bufs[i] = (char*)malloc(4096);
    ovs[i] = {};
    ovs[i].hEvent = evts[i];
    ovs[i].Offset = i * 4096;
    ReadFile(hFile, bufs[i], 4096, NULL, &ovs[i]);
}

// wait all:
WaitForMultipleObjects(N, evts, TRUE, INFINITE);
```

### Deep Dive

For `N > MAXIMUM_WAIT_OBJECTS (64)` → must move to IOCP (Lesson 05). `WaitForMultipleObjects` simply refuses larger sets. The per-slot pattern is the user-mode mirror of how the kernel's storport queues outstanding IRPs at the miniport — keeping the storage queue depth healthy without IOCP complexity.

---

## 7. Mixing Sync and Async on Same Handle

**Don't.** Open the handle async; for "sync" reads, just use sync wait afterwards (`WaitForSingleObject` + `GetOverlappedResult`).

If you open with `FILE_FLAG_OVERLAPPED` but pass `NULL` for `OVERLAPPED` to `ReadFile`, the call returns `FALSE` with `ERROR_INVALID_PARAMETER`. Conversely, passing an `OVERLAPPED` to a non-async handle ignores it and uses the file pointer.

---

## 8. Important Quirks

- Reading past EOF in async returns `ERROR_HANDLE_EOF`, not `ERROR_IO_PENDING`.
- `SetFilePointer` on async handle is meaningless — use `OVERLAPPED.Offset/OffsetHigh`.
- Buffers must remain valid until I/O completes — lifetime matters.

---

## 9. API Table — Sync vs Async

| Operation | Sync | Async |
|---|---|---|
| Read | `ReadFile` | `ReadFile` + OVERLAPPED, or `ReadFileEx` |
| Write | `WriteFile` | `WriteFile` + OVERLAPPED, or `WriteFileEx` |
| IOCTL | `DeviceIoControl` | with OVERLAPPED |
| ConnectNamedPipe | sync | async |
| WSARecv / WSASend (sockets) | sync | with OVERLAPPED |
| ReadDirectoryChangesW | both | typically async |

---

## 10. Native Equivalents

| Win32 | Native |
|---|---|
| `ReadFile` (sync) | `NtReadFile` (with `Event=NULL`, `ApcRoutine=NULL`) |
| `ReadFile` (async) | `NtReadFile` (with `Event` or `ApcRoutine`) |

`NtReadFile` is always "potentially async" — the wait happens (or not) based on flags. The `FILE_OBJECT.Flags` field (`FO_SYNCHRONOUS_IO`) determines whether the I/O Manager waits on the internal event before returning to user mode.

---

## 11. Code — async-read.cpp

Single async ReadFile, concurrent work while IRP is in flight, then GetOverlappedResult.

```cpp
// cl /EHsc /W4 async-read.cpp
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <cstdio>

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { fwprintf(stderr, L"Usage: %s <file>\n", argv[0]); return 1; }

    // Open with FILE_FLAG_OVERLAPPED — enables async I/O
    HANDLE h = CreateFileW(argv[1], GENERIC_READ, FILE_SHARE_READ,
        NULL, OPEN_EXISTING, FILE_FLAG_OVERLAPPED, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        fwprintf(stderr, L"CreateFile: %lu\n", GetLastError()); return 2;
    }

    BYTE buf[8192];
    OVERLAPPED ov{};
    ov.hEvent  = CreateEventW(NULL, TRUE, FALSE, NULL);   // manual-reset event
    ov.Offset  = 0;          // read from file offset 0
    ov.OffsetHigh = 0;       // high 32 bits of offset

    // Issue async read — may return TRUE (cache hit) or FALSE+ERROR_IO_PENDING
    BOOL ok = ReadFile(h, buf, sizeof(buf), NULL, &ov);
    DWORD err = GetLastError();
    if (!ok && err != ERROR_IO_PENDING) {
        fprintf(stderr, "ReadFile: %lu\n", err);
        CloseHandle(ov.hEvent); CloseHandle(h); return 3;
    }
    printf("ReadFile returned ok=%d err=%lu (ERROR_IO_PENDING=%d)\n",
        ok, err, ERROR_IO_PENDING);

    // Do other work while the IRP is in flight
    volatile ULONGLONG spin = 0;
    for (int i = 0; i < 50'000'000; ++i) spin += i;
    printf("Did concurrent work (spin=%llu); now waiting.\n", spin);

    // Wait for completion
    WaitForSingleObject(ov.hEvent, INFINITE);
    DWORD bytes = 0;
    if (!GetOverlappedResult(h, &ov, &bytes, FALSE)) {
        fprintf(stderr, "GetOverlappedResult: %lu\n", GetLastError());
    } else {
        printf("Async read complete: %lu bytes\n", bytes);
        printf("First 16 bytes:");
        for (DWORD i = 0; i < 16 && i < bytes; ++i) printf(" %02X", buf[i]);
        printf("\n");
        // IoStatusBlock is overlayed in OVERLAPPED.Internal/InternalHigh:
        printf("IoStatus.Status=0x%lX  Information=%llu\n",
            (DWORD)ov.Internal, (ULONGLONG)ov.InternalHigh);
    }

    CloseHandle(ov.hEvent);
    CloseHandle(h);
    return 0;
}
```

**Key observations:**
- `ReadFile` often returns `TRUE` immediately when data is already in the Cache Manager — NTFS satisfies the read via `CcCopyRead` without queuing an IRP at all. In this case, `hEvent` is signaled before you ever check `GetLastError`.
- With cold-cache data, the call returns `FALSE + ERROR_IO_PENDING`, the spin work runs in parallel with the actual disk transfer.
- `ov.Internal` ends up holding the raw `NTSTATUS` while `ov.InternalHigh` holds the byte count — the same `IO_STATUS_BLOCK` the kernel filled.

---

## 12. Full Call Graph — User-Mode ReadFile to Disk Completion

![Async Call Graph](assets/Lesson-04-async-call-graph.svg)

A single `ReadFile` on an OVERLAPPED-opened file walks a long chain. Actual frames on Windows 11 (x64) with NTFS and minifilters:

```
kernel32!ReadFile
  → KERNELBASE!ReadFile
    → ntdll!NtReadFile                  (syscall stub: mov eax, <syscall#>; syscall)
      → nt!KiSystemServiceCopyEnd      (kernel transition, captures args)
        → nt!NtReadFile                 (real implementation)
          → nt!IopXxxControlFile / nt!IopSynchronousServiceTail
            → nt!IoAllocateIrp          (carve _IRP from per-CPU lookaside)
            → nt!IopAllocateIrpMustSucceed (fallback path)
            → nt!IoGetRelatedDeviceObject
            → set up _IO_STACK_LOCATION for IRP_MJ_READ
            → nt!IoCallDriver(devobj, irp)
              → fltmgr!FltpDispatch     (FltMgr attached above NTFS)
                → fltmgr!FltpPerformPreCallbacks  (altitude TOP → DOWN)
                  → WdFilter!WdReadPreOp     (Defender, alt 328010)
                  → luafv!LuafvPreRead       (alt 135000, UAC virtualization)
                → fltmgr!FltpPassThroughInternal
                  → nt!IoCallDriver(NTFS devobj, irp)
                    → Ntfs!NtfsFsdRead
                      → Ntfs!NtfsCommonRead
                        → CcCopyRead         (cache manager — fast path)
                          → on cache miss: nt!MmAccessFault on mapped view
                            → nt!MiResolveDemandZeroFault / paging IRP
                              → nt!IoCallDriver(volume devobj)
                                → volsnap!VolSnapRead
                                → volume manager
                                → nt!IoCallDriver(disk devobj)
                                  → classpnp!ClassReadWrite
                                    → storport!RaidProcessRequest
                                      → StorAhci / NVMe miniport
                                        → hardware DMA
                → (interrupt) DpcForIsr completes the lowest IRP
                → nt!IofCompleteRequest cascades upward
                → fltmgr!FltpPerformPostCallbacks  (altitude BOTTOM → UP)
                ← IoCompleteRequest finishes top IRP
          → nt!KeSetEvent(file->Event or OVERLAPPED.hEvent)
          → if IOCP: nt!KeInsertQueueEx on FILE_OBJECT.CompletionContext
  ← syscall return (NTSTATUS → Win32 BOOL via BaseSetLastNTError)
```

### Key Callouts

- **`IoCallDriver`** is just `(*devobj->DriverObject->MajorFunction[Stk->MajorFunction])(devobj, irp)`. It's the universal pass-through. Filters intercept by being attached above the next device in the stack.
- **`IoCompleteRequest`** walks the stack downward (`Irp->CurrentStackLocation--`) firing every registered `CompletionRoutine` until a routine returns `STATUS_MORE_PROCESSING_REQUIRED` (paused) or it reaches the top.
- **`IopParseDevice`** is the function that turns a name like `\??\C:\foo.txt` into a FILE_OBJECT + initial IRP — it lives on the path before the chain above, called by `ObOpenObjectByName` on the `CreateFile` side.
- **`IoQueueWorkItem`** is the kernel's deferred-work helper. Cache Manager (`Cc*`) uses it to push lazy writes onto system worker threads; minifilters use `FltQueueDeferredIoWorkItem`.

---

## 13. _IRP and _IO_STACK_LOCATION Structure Layouts

Truncated to fields that matter for sync/async understanding (full layout in [Lesson 02](Lesson-02-IRP-Anatomy.md)):

```c
typedef struct _IRP {
    CSHORT  Type;                 //  +0x00  IO_TYPE_IRP (0x06)
    USHORT  Size;                 //  +0x02  total bytes including stack locations
    PMDL    MdlAddress;           //  +0x08  user buffer for direct/neither I/O
    ULONG   Flags;                //  +0x10  IRP_NOCACHE, IRP_PAGING_IO, ...
    union {
        struct _IRP*    MasterIrp;
        LONG            IrpCount;
        PVOID           SystemBuffer; // METHOD_BUFFERED copies live here
    } AssociatedIrp;              //  +0x18
    LIST_ENTRY ThreadListEntry;   //  +0x20  on issuing ETHREAD's IrpList
    IO_STATUS_BLOCK IoStatus;     //  +0x30  .Status (NTSTATUS), .Information (size_t)
    KPROCESSOR_MODE RequestorMode;//  +0x40  UserMode / KernelMode
    BOOLEAN PendingReturned;      //  +0x41  set by IoMarkIrpPending
    CHAR    StackCount;           //  +0x42  total locations
    CHAR    CurrentLocation;      //  +0x43  decrements as it descends
    BOOLEAN Cancel;               //  +0x44  set by IoCancelIrp
    KIRQL   CancelIrql;           //  +0x45
    CCHAR   ApcEnvironment;
    UCHAR   AllocationFlags;
    PIO_STATUS_BLOCK UserIosb;    //  +0x48  user-mode IO_STATUS_BLOCK* (OVERLAPPED*)
    PKEVENT UserEvent;            //  +0x50  hEvent from OVERLAPPED
    union {
        struct {
            union {
                PIO_APC_ROUTINE UserApcRoutine;   // ReadFileEx callback
                PVOID           IssuingProcess;
            };
            PVOID UserApcContext;
        } AsynchronousParameters;
        LARGE_INTEGER AllocationSize;
    } Overlay;                    //  +0x58
    PDRIVER_CANCEL CancelRoutine; //  +0x68
    PVOID UserBuffer;             //  +0x70  user buffer pointer (METHOD_NEITHER)
    union {
        struct {
            union {
                KDEVICE_QUEUE_ENTRY DeviceQueueEntry;
                struct { PVOID DriverContext[4]; };
            };
            PETHREAD Thread;
            PCHAR    AuxiliaryBuffer;
            struct {
                LIST_ENTRY ListEntry;
                union {
                    struct _IO_STACK_LOCATION* CurrentStackLocation;
                    ULONG PacketType;
                };
            };
            PFILE_OBJECT OriginalFileObject;
        } Overlay;
        KAPC  Apc;
        PVOID CompletionKey;        // IOCP key
    } Tail;
} IRP, *PIRP;
```

```c
typedef struct _IO_STACK_LOCATION {
    UCHAR  MajorFunction;          //  +0x00  IRP_MJ_*
    UCHAR  MinorFunction;          //  +0x01
    UCHAR  Flags;                  //  +0x02  SL_OVERRIDE_VERIFY_VOLUME, etc.
    UCHAR  Control;                //  +0x03  SL_INVOKE_ON_SUCCESS, _ERROR, _CANCEL
    union {
        struct { ULONG Length; ULONG Key;
                 LARGE_INTEGER ByteOffset; } Read;
        struct { ULONG Length; ULONG Key;
                 LARGE_INTEGER ByteOffset; } Write;
        struct { ULONG OutputBufferLength; ULONG InputBufferLength;
                 ULONG IoControlCode;
                 PVOID Type3InputBuffer; } DeviceIoControl;
        struct { PIO_SECURITY_CONTEXT SecurityContext; ULONG Options;
                 USHORT FileAttributes; USHORT ShareAccess;
                 ULONG  EaLength; } Create;
        /* ... 30+ other union arms, one per major function ... */
    } Parameters;
    PDEVICE_OBJECT DeviceObject;
    PFILE_OBJECT   FileObject;
    PIO_COMPLETION_ROUTINE CompletionRoutine;
    PVOID Context;
} IO_STACK_LOCATION, *PIO_STACK_LOCATION;
```

Every device in the stack gets its own `IO_STACK_LOCATION`. `IoGetCurrentIrpStackLocation(Irp)` returns the slot the receiving driver should read. `IoGetNextIrpStackLocation(Irp)` is what you fill in before calling `IoCallDriver`. `IoCopyCurrentIrpStackLocationToNext` is the "pass through unchanged" idiom.

---

## 14. IRP Major Function Table

These are the dispatch slots `DRIVER_OBJECT.MajorFunction[]` holds. Most drivers only fill a handful; the rest default to `IopInvalidDeviceRequest`.

| Code | Name | Triggered by |
|---|---|---|
| 0x00 | IRP_MJ_CREATE | CreateFile / NtCreateFile |
| 0x01 | IRP_MJ_CREATE_NAMED_PIPE | named-pipe FS internal |
| 0x02 | IRP_MJ_CLOSE | last CloseHandle on FILE_OBJECT |
| 0x03 | IRP_MJ_READ | ReadFile, NtReadFile |
| 0x04 | IRP_MJ_WRITE | WriteFile, NtWriteFile |
| 0x05 | IRP_MJ_QUERY_INFORMATION | NtQueryInformationFile |
| 0x06 | IRP_MJ_SET_INFORMATION | NtSetInformationFile (rename, delete-disposition, EOF) |
| 0x07 | IRP_MJ_QUERY_EA | NtQueryEaFile |
| 0x08 | IRP_MJ_SET_EA | NtSetEaFile |
| 0x09 | IRP_MJ_FLUSH_BUFFERS | FlushFileBuffers |
| 0x0A | IRP_MJ_QUERY_VOLUME_INFORMATION | GetVolumeInformation |
| 0x0B | IRP_MJ_SET_VOLUME_INFORMATION | SetVolumeLabel |
| 0x0C | IRP_MJ_DIRECTORY_CONTROL | FindFirstFile / ReadDirectoryChangesW |
| 0x0D | IRP_MJ_FILE_SYSTEM_CONTROL | FSCTL_* IOCTLs to FS |
| 0x0E | IRP_MJ_DEVICE_CONTROL | DeviceIoControl |
| 0x0F | IRP_MJ_INTERNAL_DEVICE_CONTROL | driver-to-driver IOCTLs |
| 0x10 | IRP_MJ_SHUTDOWN | system shutdown notification |
| 0x11 | IRP_MJ_LOCK_CONTROL | LockFileEx / UnlockFileEx |
| 0x12 | IRP_MJ_CLEANUP | last handle close on FILE_OBJECT (precedes _CLOSE) |
| 0x13 | IRP_MJ_CREATE_MAILSLOT | mailslot FS |
| 0x14 | IRP_MJ_QUERY_SECURITY | GetKernelObjectSecurity on file handles |
| 0x15 | IRP_MJ_SET_SECURITY | SetKernelObjectSecurity |
| 0x16 | IRP_MJ_POWER | power IRPs (PnP) |
| 0x17 | IRP_MJ_SYSTEM_CONTROL | WMI |
| 0x18 | IRP_MJ_DEVICE_CHANGE | media arrival |
| 0x19 | IRP_MJ_QUERY_QUOTA | NtQueryQuotaInformationFile |
| 0x1A | IRP_MJ_SET_QUOTA | NtSetQuotaInformationFile |
| 0x1B | IRP_MJ_PNP | PnP IRPs (start device, remove, etc.) |

Minor functions exist only for a few majors (PnP, Power, Directory Control, File System Control). Examples: `IRP_MN_QUERY_DIRECTORY` (0x01) vs `IRP_MN_NOTIFY_CHANGE_DIRECTORY` (0x02) under `IRP_MJ_DIRECTORY_CONTROL`.

---

## 15. Code — async-batch.cpp

A more representative async pattern: issue several reads at once and harvest them with `WaitForMultipleObjects`. Mirrors how a media decoder, log compactor, or sector-by-sector forensic tool streams from disk — N reads in flight keeps the storage queue depth healthy without IOCP.

```cpp
// cl /EHsc /W4 /std:c++17 async-batch.cpp
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <cstdio>
#include <cstdlib>
#include <vector>

struct Slot {
    OVERLAPPED ov{};
    HANDLE     hEvent = NULL;
    BYTE*      buf = nullptr;
    DWORD      bufSize = 0;
    BOOL       inflight = FALSE;
    DWORD      bytes = 0;
    DWORD      err = 0;
};

int wmain(int argc, wchar_t** argv) {
    if (argc < 2) { fwprintf(stderr, L"Usage: %s <file>\n", argv[0]); return 1; }

    // Open async + no buffering + sequential hint
    HANDLE h = CreateFileW(argv[1], GENERIC_READ, FILE_SHARE_READ,
        NULL, OPEN_EXISTING,
        FILE_FLAG_OVERLAPPED | FILE_FLAG_NO_BUFFERING | FILE_FLAG_SEQUENTIAL_SCAN,
        NULL);
    if (h == INVALID_HANDLE_VALUE) {
        fprintf(stderr, "CreateFile: %lu\n", GetLastError());
        return 2;
    }

    // FILE_FLAG_NO_BUFFERING: sector-aligned buffers + lengths required
    // 64 KiB chunks — safe on any commodity drive
    constexpr DWORD CHUNK   = 65536;
    constexpr int   NSLOTS  = 8;

    std::vector<Slot> slots(NSLOTS);
    for (auto& s : slots) {
        s.hEvent = CreateEventW(NULL, TRUE, FALSE, NULL);       // manual-reset
        s.buf    = (BYTE*)VirtualAlloc(NULL, CHUNK, MEM_COMMIT, PAGE_READWRITE);
        s.bufSize = CHUNK;
    }

    LARGE_INTEGER fileSize{};
    GetFileSizeEx(h, &fileSize);
    LONGLONG nextOffset = 0;
    LONGLONG remaining  = fileSize.QuadPart;
    ULONGLONG totalRead = 0;

    // Lambda: issue one async read for a slot
    auto issue = [&](Slot& s) -> BOOL {
        if (remaining <= 0) return FALSE;
        s.ov = {};
        s.ov.hEvent     = s.hEvent;
        s.ov.Offset     = (DWORD)(nextOffset & 0xFFFFFFFF);
        s.ov.OffsetHigh = (DWORD)(nextOffset >> 32);
        DWORD want = (DWORD)(remaining < CHUNK ? remaining : CHUNK);
        want &= ~(DWORD)(512 - 1);   // align down to sector boundary
        if (!want) return FALSE;
        ResetEvent(s.hEvent);
        BOOL ok = ReadFile(h, s.buf, want, NULL, &s.ov);
        s.err = ok ? 0 : GetLastError();
        if (!ok && s.err != ERROR_IO_PENDING) {
            fprintf(stderr, "ReadFile @ %lld: %lu\n", nextOffset, s.err);
            return FALSE;
        }
        s.inflight = TRUE;
        nextOffset += want;
        remaining  -= want;
        return TRUE;
    };

    // Prime the queue — issue N reads simultaneously
    for (auto& s : slots) issue(s);

    HANDLE waits[NSLOTS];
    for (;;) {
        // Collect in-flight events
        int alive = 0;
        for (int i = 0; i < NSLOTS; ++i)
            if (slots[i].inflight) { waits[alive++] = slots[i].hEvent; }
        if (!alive) break;

        // Wait for any one to complete
        DWORD w = WaitForMultipleObjects(alive, waits, FALSE, INFINITE);
        if (w >= WAIT_OBJECT_0 && w < WAIT_OBJECT_0 + (DWORD)alive) {
            HANDLE sig = waits[w - WAIT_OBJECT_0];
            for (auto& s : slots) {
                if (s.inflight && s.hEvent == sig) {
                    GetOverlappedResult(h, &s.ov, &s.bytes, FALSE);
                    totalRead += s.bytes;
                    s.inflight = FALSE;
                    issue(s);   // re-issue with next chunk
                    break;
                }
            }
        }
    }

    printf("Total bytes read: %llu / %lld\n", totalRead, fileSize.QuadPart);

    for (auto& s : slots) {
        VirtualFree(s.buf, 0, MEM_RELEASE);
        CloseHandle(s.hEvent);
    }
    CloseHandle(h);
    return 0;
}
```

### Key Observations

- **`FILE_FLAG_NO_BUFFERING`** bypasses Cache Manager entirely — no `CcCopyRead`, every read becomes a real disk IRP. Buffers, lengths, and offsets must be sector-aligned (use `GetDiskFreeSpace` or `STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR` to confirm; 512/4096 always works on retail hardware).
- **`FILE_FLAG_SEQUENTIAL_SCAN` + `NO_BUFFERING`** is fine: the flag is honored by the prefetcher and storage stack hint paths even when the cache is bypassed.
- **Wait loop scales to `MAXIMUM_WAIT_OBJECTS` (64).** Beyond that → must move to IOCP. `WaitForMultipleObjects` refuses larger sets.
- The per-slot pattern is the user-mode mirror of how the kernel's storport queues outstanding IRPs at the miniport.

---

## 16. Cancellation Semantics in Depth

`CancelIoEx(hFile, &ov)`:
1. Sets `IRP.Cancel = TRUE`
2. Raises IRQL to `DISPATCH_LEVEL`
3. Locks the IRP's cancel spinlock
4. Calls the driver's registered `CancelRoutine`
5. If no cancel routine registered → IRP simply continues (cancellation is cooperative)

**`OVERLAPPED.Internal` lifecycle:**
- `STATUS_PENDING` while in flight
- `STATUS_SUCCESS` on successful completion
- `STATUS_CANCELLED` if cancelled
- `STATUS_END_OF_FILE` if read past EOF
- Test it before destroying the structure

**`CancelSynchronousIo(hThread)`** — cancels synchronous I/O issued by the specified thread. Used by UI threads to cancel slow blocking reads on background workers. Introduced in Vista.

---

## 17. Version Differences

| Version | Feature |
|---|---|
| **Windows XP** | `OVERLAPPED.hEvent == NULL` causes file handle to signal — works but fragile for > 1 outstanding I/O |
| **Vista** | `FILE_FLAG_OVERLAPPED` + IOCP improvements; `CancelIoEx` introduced |
| **Windows 8** | `SetFileCompletionNotificationModes(FILE_SKIP_COMPLETION_PORT_ON_SUCCESS)` — if request finishes inline, no IOCP packet queued. Saves a context switch on every cache hit |
| **Windows 8.1** | `GetOverlappedResultEx` (with timeout parameter) |
| **Windows 10 1809** | `SetFileIoOverlappedRange` — kernel locks buffer once and reuses across many requests, removing per-IRP MDL fixup cost |
| **Windows 11 22H2** | **IoRing** (`NtCreateIoRing` / `NtSubmitIoRing`) — Linux io_uring-inspired submission/completion ring that batches requests with zero syscalls per request. DirectStorage API for games builds on this |

---

## 18. Pitfalls

1. **Mixing modes.** If you open with `FILE_FLAG_OVERLAPPED` but pass `NULL` for `OVERLAPPED` to `ReadFile`, the call returns `FALSE` with `ERROR_INVALID_PARAMETER`. Conversely, passing an `OVERLAPPED` to a non-async handle ignores it and uses the file pointer.

2. **Stack-allocated OVERLAPPED.** If the surrounding function returns before completion, the kernel writes to freed stack memory. Allocate on the heap or as a member of a long-lived object.

3. **Reusing OVERLAPPED before `GetOverlappedResult`.** The kernel updates `Internal`/`InternalHigh` after completion; reusing earlier means racing the kernel.

4. **Auto-reset hEvent with multiple waiters.** Only the first wakes; the second deadlocks. Always use manual-reset for `OVERLAPPED.hEvent`.

5. **Forgetting `BaseSetLastNTError`.** `ERROR_IO_PENDING` is the success-but-async signal — treating it as failure is a common bug.

6. **Handle closed before completion.** The kernel cancels the IRP automatically with `STATUS_CANCELLED`, but if you've already destroyed the `OVERLAPPED`, you race on writeback.

7. **`SetFilePointer` on async handle.** Silently ignored; only `OVERLAPPED.Offset/OffsetHigh` is consulted.

---

## 19. WinDbg Inspection

```
kd> !irpfind
// find all outstanding IRPs — shows pending async operations

kd> !irp <IRP_addr>
// dump IRP — check Flags for IRP_PAGING_IO, Cancel status
// check IoStatus for STATUS_PENDING vs completed

kd> dt nt!_IRP <addr> UserEvent UserIosb Cancel PendingReturned
// key async fields

kd> !thread <ETHREAD>
// check if thread is waiting (sync) or running (async)

kd> !process <EPROCESS> 4
// show all threads with their wait reasons

kd> dt nt!_FILE_OBJECT <addr> Flags
// check FO_SYNCHRONOUS_IO bit to see if handle is sync or async
```

---

## 20. Extra Code — ReadFileEx with APC Callback

```cpp
#include <windows.h>
#include <stdio.h>

struct ReadContext {
    OVERLAPPED ov;
    BYTE buf[4096];
    const wchar_t* label;
};

// APC callback — fires only during alertable wait on the ISSUING thread
VOID CALLBACK ReadDone(DWORD dwError, DWORD dwBytes, LPOVERLAPPED lpOv) {
    ReadContext* ctx = CONTAINING_RECORD(lpOv, ReadContext, ov);
    if (dwError == 0) {
        printf("[%ls] APC callback: %lu bytes read. First byte: 0x%02X\n",
               ctx->label, dwBytes, ctx->buf[0]);
    } else {
        printf("[%ls] APC callback: error %lu\n", ctx->label, dwError);
    }
}

int wmain() {
    HANDLE h = CreateFileW(L"C:\\Windows\\notepad.exe", GENERIC_READ,
        FILE_SHARE_READ, NULL, OPEN_EXISTING, FILE_FLAG_OVERLAPPED, NULL);
    if (h == INVALID_HANDLE_VALUE) return 1;

    ReadContext ctx1 = {};
    ctx1.label = L"chunk0";
    ctx1.ov.Offset = 0;            // read from offset 0

    ReadContext ctx2 = {};
    ctx2.label = L"chunk1";
    ctx2.ov.Offset = 4096;         // read from offset 4096

    // Issue two async reads with APC callbacks
    ReadFileEx(h, ctx1.buf, sizeof(ctx1.buf), &ctx1.ov, ReadDone);
    ReadFileEx(h, ctx2.buf, sizeof(ctx2.buf), &ctx2.ov, ReadDone);

    printf("Two reads issued. Entering alertable wait...\n");

    // SleepEx with bAlertable=TRUE — APCs fire here
    // Need two alertable waits because each APC wakes the sleep once
    SleepEx(INFINITE, TRUE);   // first APC fires
    SleepEx(INFINITE, TRUE);   // second APC fires

    printf("Both reads complete.\n");
    CloseHandle(h);
    return 0;
}
```

---

## 21. Extra Code — CancelIoEx Demonstration

```cpp
#include <windows.h>
#include <stdio.h>

int wmain() {
    // Create a named pipe — reads on it will pend indefinitely (no writer)
    HANDLE hPipe = CreateNamedPipeW(L"\\\\.\\pipe\\CancelDemo",
        PIPE_ACCESS_INBOUND | FILE_FLAG_OVERLAPPED,
        PIPE_TYPE_BYTE, 1, 4096, 4096, 0, NULL);
    if (hPipe == INVALID_HANDLE_VALUE) return 1;

    OVERLAPPED ov = {};
    ov.hEvent = CreateEventW(NULL, TRUE, FALSE, NULL);

    BYTE buf[256];
    BOOL ok = ReadFile(hPipe, buf, sizeof(buf), NULL, &ov);
    DWORD err = GetLastError();
    printf("ReadFile: ok=%d err=%lu\n", ok, err);
    // Should be FALSE + ERROR_IO_PENDING — no data, read pends

    // Check Internal — should be STATUS_PENDING
    printf("ov.Internal = 0x%lX (STATUS_PENDING = 0x103)\n", (DWORD)ov.Internal);

    // Cancel the specific I/O operation
    if (CancelIoEx(hPipe, &ov)) {
        printf("CancelIoEx succeeded\n");
    }

    // Wait for cancellation to complete
    WaitForSingleObject(ov.hEvent, 1000);

    DWORD bytes;
    ok = GetOverlappedResult(hPipe, &ov, &bytes, FALSE);
    err = GetLastError();
    printf("GetOverlappedResult: ok=%d err=%lu (ERROR_OPERATION_ABORTED=%d)\n",
           ok, err, ERROR_OPERATION_ABORTED);
    printf("ov.Internal = 0x%lX (STATUS_CANCELLED = 0xC0000120)\n",
           (DWORD)ov.Internal);

    CloseHandle(ov.hEvent);
    CloseHandle(hPipe);
    return 0;
}
```
