# Lesson 07 — Mutex, Event, Semaphore, Waitable Timer

> Module 5 · Object Manager & Synchronization
> The four classical kernel dispatcher objects exposed via Win32 — when to use each, internal mechanics, named vs unnamed, gotchas.

---

## Diagram Table

| # | Diagram | Link |
|---|---------|------|
| 1 | Four dispatcher objects overview — structs, access masks, use cases | ![Four dispatcher objects](assets/Lesson-07-four-objects-overview.svg) |
| 2 | Ob* call graph, named-event open path, timer DPC internals | ![Ob call graph & timer DPC](assets/Lesson-07-ob-callgraph-timer-dpc.svg) |
| 3 | Native flags, EDR angles, pitfalls, version timeline | ![Native flags, EDR & pitfalls](assets/Lesson-07-native-edr-pitfalls.svg) |

---

## 1. Mutex (Mutant)

### Quick Revision

Mutual-exclusion lock. **Cross-process** (when named), **recursive**, supports **abandonment detection**. Backed by `KMUTANT` in the kernel. If the owner thread terminates while holding, `SignalState` goes to `1` with `Abandoned` flag set — waiters receive `WAIT_ABANDONED`.

### Deep Dive

The kernel object is `_KMUTANT` (`0x30` bytes on x64):

| Offset | Field | Size | Meaning |
|--------|-------|------|---------|
| +0x00 | `Header` | 0x10 | `DISPATCHER_HEADER`, `Type = 2` (MutantObject) |
| +0x10 | `MutantListEntry` | 0x10 | `LIST_ENTRY` — linked into `KTHREAD.MutantListHead` when owned |
| +0x20 | `OwnerThread` | 0x08 | `KTHREAD *` — current owner (NULL when free) |
| +0x28 | `Abandoned` | 0x01 | Bit 0: set if previous owner terminated without release |
| +0x29 | `ApcDisable` | 0x01 | Kernel APCs disabled while held (kernel-mode mutants only) |

**SignalState semantics**:
- `1` = free (no owner)
- `0` = owned once
- `-N` = owned, recursion depth N

When the owner thread terminates, the kernel walks `KTHREAD.MutantListHead`, sets each `KMUTANT.Abandoned = 1`, increments `SignalState` to `1`, and wakes waiters. The next waiter receives `STATUS_ABANDONED` (`WAIT_ABANDONED` in Win32) — a signal that the protected state may be inconsistent.

**Recursion**: same thread can acquire the same mutex multiple times. Each `WaitForSingleObject` decrements `SignalState`; each `ReleaseMutex` increments it. Only when `SignalState` reaches `1` is the mutex free.

```c
// Basic cross-process mutex usage
HANDLE m = CreateMutex(NULL, FALSE, L"Global\\MyAppMutex");  // FALSE = not initially owned
DWORD r = WaitForSingleObject(m, INFINITE);
if (r == WAIT_ABANDONED) {
    // previous owner thread died without releasing — state may be inconsistent
}
// ... critical region ...
ReleaseMutex(m);
CloseHandle(m);
```

**Use cases**:
- **Cross-process lock**: the primary reason to choose Mutex over Critical Section or SRW Lock
- **Single-instance app**: `CreateMutex` + check `GetLastError() == ERROR_ALREADY_EXISTS`

---

## 2. Event

### Quick Revision

Boolean signal with two flavors: **manual-reset** (stays signaled until explicit `ResetEvent`, all waiters released) and **auto-reset** (auto-resets after one waiter passes). Backed by `_KEVENT` (16 bytes — just a `DISPATCHER_HEADER`).

### Deep Dive

| Type | `DISPATCHER_HEADER.Type` | Behaviour |
|------|--------------------------|-----------|
| Manual-reset (Notification) | `0` (`EventNotificationObject`) | `SetEvent` → `SignalState = 1` → ALL waiters wake → stays `1` until `ResetEvent` |
| Auto-reset (Synchronization) | `1` (`EventSynchronizationObject`) | `SetEvent` → `SignalState = 1` → ONE waiter passes → `SignalState` auto-returns to `0` |

```c
HANDLE e = CreateEvent(NULL, FALSE, FALSE, L"Global\\MyEvent");
// FALSE FALSE = auto-reset, initially non-signaled

// thread A (consumer):
WaitForSingleObject(e, INFINITE);   // blocks until signaled
// ... do work ...

// thread B (producer):
SetEvent(e);                         // wakes exactly one waiter (auto-reset)
```

**PulseEvent** (deprecated): sets event, releases currently-waiting threads, then immediately resets. Race-prone — if no waiter is parked at the exact moment of the pulse, the signal is **lost forever**. Microsoft officially deprecated it.

**Use cases**:
- Producer/consumer signaling (auto-reset for 1:1, manual-reset for broadcast)
- "Operation complete" notification (manual-reset — stays signaled)
- Reset gate for batch processing

---

## 3. Semaphore

### Quick Revision

Counted resource pool. Has an **initial count** and a **max count** (`Limit`). Each `Wait` decrements the count; each `Release` increments it. Blocks when count reaches zero. Backed by `_KSEMAPHORE` (0x18 bytes).

### Deep Dive

| Offset | Field | Size | Meaning |
|--------|-------|------|---------|
| +0x00 | `Header` | 0x10 | `DISPATCHER_HEADER`, `Type = 5` (SemaphoreObject) |
| +0x10 | `Limit` | 0x04 | Maximum count — `ReleaseSemaphore` cannot exceed this |

`SignalState` = current free count. Signaled when `SignalState >= 1`. Each successful `WaitForSingleObject` atomically decrements `SignalState` by 1. `ReleaseSemaphore(h, N, &prev)` atomically increments by N — but **rejects the entire operation** if `SignalState + N > Limit` (returns `ERROR_TOO_MANY_POSTS`).

```c
HANDLE s = CreateSemaphore(NULL, 4, 4, NULL);   // 4 slots free, max 4
// acquire one:
WaitForSingleObject(s, INFINITE);
// release one (or more):
ReleaseSemaphore(s, 1, NULL);
```

**Critical subtlety**: `ReleaseSemaphore` does **not** partially succeed. If you try to release 5 but only 3 fit, the entire call fails — `SignalState` is untouched, even partially. Code that wants "release up to N" must serialise on its own counter:

```c
// Robust bounded-capacity release pattern
LONG prev;
if (!ReleaseSemaphore(h, count, &prev)) {
    if (GetLastError() == ERROR_TOO_MANY_POSTS) {
        // Compute how many *would* fit and release only that many
        LONG fit = Limit - prev;
        if (fit > 0) ReleaseSemaphore(h, fit, NULL);
    }
}
// prev gives the value BEFORE the release — combined with known Limit, enough to compute headroom
```

**Use cases**:
- **Throttle**: max N concurrent operations
- **Bounded queue**: N slots
- **Resource pool**: connections, buffers

---

## 4. Waitable Timer

### Quick Revision

Timer that signals at a specified time. Supports one-shot or periodic, absolute or relative due times, optional APC callback. Backed by `_KTIMER` (0x40 bytes). Win 10 1803+ adds **high-resolution timers** (`CREATE_WAITABLE_TIMER_HIGH_RESOLUTION`) for sub-ms accuracy.

### Deep Dive

| Offset | Field | Size | Meaning |
|--------|-------|------|---------|
| +0x00 | `Header` | 0x10 | `DISPATCHER_HEADER`, `Type = 8` or `9` (NotificationTimer / SynchronizationTimer) |
| +0x10 | `DueTime` | 0x08 | `ULARGE_INTEGER` — absolute 100-ns ticks since 1601-01-01 UTC |
| +0x18 | `TimerListEntry` | 0x10 | `LIST_ENTRY` — hashed into `KPRCB.TimerTable[256]` by DueTime low 8 bits |
| +0x28 | `Dpc` | 0x08 | `KDPC *` — fires at DISPATCH_LEVEL on expiry |
| +0x30 | `Processor` | 0x02 | CPU affinity for the DPC |
| +0x34 | `Period` | 0x04 | Milliseconds; 0 = one-shot |

**The 100-ns unit and negative-means-relative trick**:

The kernel stores timer expiry as absolute `KSYSTEM_TIME` (100-ns ticks since 1601-01-01 UTC). User-mode passes `LARGE_INTEGER` with the same units. When the value is **negative** (high bit set), `KeSetTimerEx` adds the absolute value to the current `InterruptTime` to produce the absolute deadline. When **positive**, the value is taken as-is (absolute time).

- `-10000000` = "10 million ticks × 100 ns in the future" = exactly 1 second
- `-1` = "fire in one tick" (one 100-ns interval)
- `0` = "fire at absolute time 1601-01-01" — long since past, fires immediately but kernel marks it as **overdue**, with knock-on effects on the next periodic round

```c
HANDLE t = CreateWaitableTimerEx(NULL, NULL,
    CREATE_WAITABLE_TIMER_MANUAL_RESET, TIMER_ALL_ACCESS);

LARGE_INTEGER dueTime;
dueTime.QuadPart = -10000000LL;   // negative = relative; 1 sec from now
SetWaitableTimer(t, &dueTime, 0, NULL, NULL, FALSE);  // one-shot
// or periodic: SetWaitableTimer(t, &due, 1000 /*ms*/, ...);

WaitForSingleObject(t, INFINITE);
```

**With APC callback** (alertable wait required):

```c
SetWaitableTimer(t, &due, 0, MyApcCallback, ctx, FALSE);
SleepEx(INFINITE, TRUE);   // alertable; APC fires
```

**Timer DPC and user-mode APC chain**: The timer DPC fires from a non-paged ISR-like context, then queues either a normal kernel APC (for in-kernel callers) or a **user-mode APC** into the calling thread. The thread only dispatches that user-APC when it next does an **alertable wait** (`SleepEx(_, TRUE)`, `WaitForSingleObjectEx(_, _, TRUE)`). Setting an APC callback but waiting non-alertably silently swallows the callback — the APC sits in `KTHREAD.ApcState.ApcListHead[UserMode]` forever until the thread exits.

**`CREATE_WAITABLE_TIMER_HIGH_RESOLUTION`** (Win 10 1803+): Tells the kernel to bypass the 15.625-ms tick coalescing and route through the high-resolution timer wheel. Sub-millisecond audio/video pacing. Cost: prevents CPU from entering deep C-states between firings; mobile-optimised SKUs limit simultaneous HRTs.

---

## 5. Native Equivalents

| Win32 | Native |
|-------|--------|
| `CreateMutex` | `NtCreateMutant` |
| `OpenMutex` | `NtOpenMutant` |
| `ReleaseMutex` | `NtReleaseMutant` |
| `CreateEvent` | `NtCreateEvent` |
| `SetEvent` | `NtSetEvent` |
| `ResetEvent` | `NtResetEvent` |
| `CreateSemaphore` | `NtCreateSemaphore` |
| `ReleaseSemaphore` | `NtReleaseSemaphore` |
| `CreateWaitableTimer` | `NtCreateTimer` |
| `SetWaitableTimer` | `NtSetTimer` |

---

## 6. DACL & Security

All four objects accept `SECURITY_ATTRIBUTES`. For sensitive named objects, set an **explicit DACL** allowing only specific principals. The SDDL string `D:(A;;GA;;;SY)(A;;GA;;;BA)(A;;0x100000;;;AU)` gives:
- SYSTEM: `GENERIC_ALL`
- Built-in Administrators: `GENERIC_ALL`
- Authenticated Users: `0x100000` = `SYNCHRONIZE` only (can wait but cannot modify)

---

## 7. Naming Convention for IPC

Use a GUID + version: `Global\MyCompany_MyApp_StatusUpdate_v1_{GUID}`.

Avoid short generic names — **squatting risk**. A malicious process that creates the name first gets the legitimate service to unwittingly operate on the attacker's object.

---

## 8. Access Masks per Object Type

### Mutex (Mutant)

| Mask | Value | Allows |
|------|-------|--------|
| `MUTANT_QUERY_STATE` | `0x0001` | `NtQueryMutant` |
| `MUTEX_MODIFY_STATE` | `0x0001` | `ReleaseMutex` (alias for QUERY_STATE) |
| `SYNCHRONIZE` | `0x00100000` | Any `WaitFor*` |
| `MUTEX_ALL_ACCESS` | `0x1F0001` | All of the above + `STANDARD_RIGHTS_REQUIRED` |

### Event

| Mask | Value | Allows |
|------|-------|--------|
| `EVENT_QUERY_STATE` | `0x0001` | `NtQueryEvent` |
| `EVENT_MODIFY_STATE` | `0x0002` | `SetEvent`, `ResetEvent`, `PulseEvent` |
| `SYNCHRONIZE` | `0x00100000` | Any `WaitFor*` |
| `EVENT_ALL_ACCESS` | `0x1F0003` | All of the above |

### Semaphore

| Mask | Value | Allows |
|------|-------|--------|
| `SEMAPHORE_QUERY_STATE` | `0x0001` | `NtQuerySemaphore` |
| `SEMAPHORE_MODIFY_STATE` | `0x0002` | `ReleaseSemaphore` |
| `SYNCHRONIZE` | `0x00100000` | Any `WaitFor*` |
| `SEMAPHORE_ALL_ACCESS` | `0x1F0003` | All of the above |

### Timer

| Mask | Value | Allows |
|------|-------|--------|
| `TIMER_QUERY_STATE` | `0x0001` | `NtQueryTimer` |
| `TIMER_MODIFY_STATE` | `0x0002` | `SetWaitableTimer`, `CancelWaitableTimer` |
| `SYNCHRONIZE` | `0x00100000` | Any `WaitFor*` |
| `TIMER_ALL_ACCESS` | `0x1F0003` | All of the above |

**Common pattern**: `QUERY_STATE` for read-only inspection, `MODIFY_STATE` for state-change operations, `SYNCHRONIZE` for the right to wait. `EVENT_ALL_ACCESS = 0x1F0003` decomposes as `STANDARD_RIGHTS_REQUIRED (0x1F0000) | SYNCHRONIZE (0x100000) | EVENT_QUERY_STATE | EVENT_MODIFY_STATE`.

A handle **without** `SYNCHRONIZE` cannot be passed to `WaitForSingleObject` — the kernel returns `STATUS_ACCESS_DENIED`. This is the basis of **"read-only" handle distribution**: a server hands out `QUERY_STATE`-only handles for inspection without permitting mutation or waiting.

---

## 9. Ob* Call Graph for CreateMutex

```
CreateMutexW (kernel32)
  → CreateMutexExW (kernel32)
    → NtCreateMutant (ntdll syscall stub)
      → NtCreateMutant (kernel side)
        → ObCreateObject(*ExMutantObjectType, ..., &km)
          → ObpAllocateObject (Header + KMUTANT body)
          → KeInitializeMutant(km, InitialOwner)
            → DISPATCHER_HEADER setup, Type=2, SignalState=1 or 0
            → if InitialOwner: SignalState=0, OwnerThread=current,
                               link into KTHREAD.MutantListHead
        → ObInsertObject(km, ..., DesiredAccess, ..., &handle)
          → if name was provided: ObpLookupOrInsertNamedObject in BNO
          → ObpCreateHandle
        → return handle to user
```

**Same path for all four types** — differences are confined to:

| Factor | Mutex | Event | Semaphore | Timer |
|--------|-------|-------|-----------|-------|
| Object type pointer | `ExMutantObjectType` | `ExEventObjectType` | `ExSemaphoreObjectType` | `ExTimerObjectType` |
| Body initialiser | `KeInitializeMutant` | `KeInitializeEvent` | `KeInitializeSemaphore` | `KeInitializeTimer` |
| Body size | `0x30` | `0x10` | `0x18` | `0x40` |

`ObCreateObject` handles allocation; `ObInsertObject` handles handle insertion plus optional name registration. The named-object check is the same `ObpLookupOrInsertNamedObject` for all dispatcher types — which is why squatting on `Global\MyEvent` works regardless of the type of object the legitimate creator intended.

---

## 10. Worked Example: Full Open Path of a Named Event

**Scenario**: Service in session 0 creates `Global\ServiceReady`, client in session 1 opens it.

```
SERVICE (session 0):
  CreateEventW(NULL, TRUE, FALSE, L"Global\\ServiceReady")
    → kernel32!CreateEventExW
      → ntdll!NtCreateEvent
        → ObCreateObject(ExEventObjectType) → KEVENT body
          DISPATCHER_HEADER.Type = 0 (Notification)
          DISPATCHER_HEADER.SignalState = 0
        → ObInsertObject with name "\BaseNamedObjects\ServiceReady"
          → ObpLookupObjectName walks "\BaseNamedObjects"
            → Found directory (always exists, session-0 root BNO)
          → Hash "ServiceReady" → bucket → not present
          → ObpInsertDirectoryEntry: KEVENT linked into bucket
          → ObpCreateHandle in service's handle table
        → return handle 0x214

CLIENT (session 1):
  OpenEventW(SYNCHRONIZE, FALSE, L"Global\\ServiceReady")
    → kernel32 prepends "\BaseNamedObjects\" → "\BaseNamedObjects\ServiceReady"
    → ntdll!NtOpenEvent
      → ObOpenObjectByName with that path
        → ObpLookupObjectName walks the path
          → Hash "ServiceReady" → bucket hit
          → Returns KEVENT pointer
        → SeAccessCheck(KEVENT.SD, requested SYNCHRONIZE)
          → SD has DACL granting Everyone SYNCHRONIZE → granted
        → ObpCreateHandle in client's handle table
        → handle has GrantedAccess = SYNCHRONIZE only
      → return handle 0x180

CLIENT later:
  WaitForSingleObject(0x180, INFINITE)
    → ntdll!NtWaitForSingleObject
      → ObReferenceObjectByHandle(0x180, SYNCHRONIZE, ...)
        → granted access check (already SYNCHRONIZE) passes
      → KeWaitForSingleObject on KEVENT
        → SignalState==0, park in WaitListHead
        ... eventually signaled by service ...
      → return WAIT_OBJECT_0
```

The client's handle has **only** `SYNCHRONIZE` access — it cannot call `SetEvent` because that requires `EVENT_MODIFY_STATE`. This is the standard service-ready-event pattern: server holds full access, clients get wait-only handles.

---

## 11. Code — `timer_apc.cpp` (from doc)

```cpp
// cl /std:c++17 timer_apc.cpp
// Demonstrates manual-reset waitable timer with user-mode APC callback.
// Proves the alertable-wait dispatch contract and periodic re-firing.
#include <windows.h>
#include <stdio.h>

static ULONG g_fired = 0;   // APC fire counter

// APC callback — fires at IRQL PASSIVE_LEVEL in the context of the waiting thread
VOID CALLBACK OnTimer(PVOID ctx, DWORD low, DWORD high) {
    LARGE_INTEGER now; QueryPerformanceCounter(&now);
    ++g_fired;
    wprintf(L"  APC fired #%lu  ctx=%p  filetime=%lu%lu\n",
            g_fired, ctx, high, low);   // low/high = FILETIME of fire
}

int wmain() {
    // Create manual-reset + high-resolution timer
    HANDLE t = CreateWaitableTimerExW(nullptr, nullptr,
        CREATE_WAITABLE_TIMER_MANUAL_RESET | CREATE_WAITABLE_TIMER_HIGH_RESOLUTION,
        TIMER_ALL_ACCESS);
    if (!t) { wprintf(L"create err=%lu\n", GetLastError()); return 1; }

    LARGE_INTEGER due;
    due.QuadPart = -10000000LL;          // 1.0 s relative (negative = relative)
    // First fire in 1 sec, then every 250 ms. APC callback = OnTimer.
    if (!SetWaitableTimer(t, &due, 250,  // period in ms, NOT 100-ns ticks!
                          OnTimer, (PVOID)0xCAFE, FALSE)) {
        wprintf(L"set err=%lu\n", GetLastError()); return 1;
    }

    // Alertable sleep loop — APCs ONLY fire when bAlertable==TRUE.
    // Replace TRUE with FALSE → program hangs forever (APCs pile up in queue).
    while (g_fired < 4) {
        DWORD r = SleepEx(INFINITE, TRUE);   // TRUE = alertable
        if (r == WAIT_IO_COMPLETION) wprintf(L"  woke from APC\n");
        else                          wprintf(L"  woke r=%lu\n", r);
    }

    CancelWaitableTimer(t);   // remove from per-CPU timer table
    CloseHandle(t);           // decrement refcount
}
```

**Three behaviours from a real run**:

1. **First APC arrives ~1 second after `SetWaitableTimer`** — the negative due time encodes "now + 100 ns × 10^7"
2. **Subsequent APCs every 250 ms** — the period parameter is in **milliseconds**, not 100-ns ticks (a Win32 vs Nt mismatch that catches people moving down to `NtSetTimer`)
3. **Loop only progresses because `SleepEx(..., TRUE)`** opens the alertable window; replace `TRUE` with `FALSE` and the program hangs forever even as the kernel keeps firing the timer — APCs queue up in `ApcState.ApcListHead[UserMode]` with nowhere to dispatch

---

## 12. Code — `server_ready.cpp` (from doc)

```cpp
// cl /std:c++17 server_ready.cpp advapi32.lib
// Robust named-event server-ready pattern with explicit DACL,
// defensive squatting check, and clean teardown.
#include <windows.h>
#include <sddl.h>
#include <stdio.h>

static HANDLE g_ready;

static bool CreateReadyEvent(const wchar_t* name) {
    // DACL: SYSTEM and Admins get full; Authenticated Users get SYNCHRONIZE only.
    SECURITY_ATTRIBUTES sa{ sizeof(sa) };
    PSECURITY_DESCRIPTOR psd = nullptr;
    // D:(A;;GA;;;SY)        = SYSTEM gets GENERIC_ALL
    // (A;;GA;;;BA)          = Built-in Admins gets GENERIC_ALL
    // (A;;0x100000;;;AU)    = Authenticated Users get SYNCHRONIZE (0x100000)
    if (!ConvertStringSecurityDescriptorToSecurityDescriptorW(
            L"D:(A;;GA;;;SY)(A;;GA;;;BA)(A;;0x100000;;;AU)",
            SDDL_REVISION_1, &psd, nullptr)) {
        wprintf(L"SDDL parse failed err=%lu\n", GetLastError());
        return false;
    }
    sa.lpSecurityDescriptor = psd;

    g_ready = CreateEventW(&sa, TRUE /*manual-reset*/, FALSE /*initially non-signaled*/, name);
    DWORD err = GetLastError();
    LocalFree(psd);   // SD was allocated by ConvertString..., must free
    if (!g_ready) {
        wprintf(L"create failed err=%lu\n", err);
        return false;
    }
    if (err == ERROR_ALREADY_EXISTS) {
        // Someone squatted the name! Refuse to use this handle.
        wprintf(L"name %s already exists — possible squat\n", name);
        CloseHandle(g_ready); g_ready = nullptr;
        return false;
    }
    return true;
}

int wmain() {
    if (!CreateReadyEvent(L"Global\\MyService_Ready_v1_{1A2B-3C4D}")) return 1;

    // Pretend to initialise...
    Sleep(500);

    // Signal readiness; manual-reset stays signaled forever.
    SetEvent(g_ready);
    wprintf(L"service ready\n");

    // Event stays alive for the lifetime of the process —
    // clients can WaitForSingleObject on it any time.
    Sleep(3000);

    CloseHandle(g_ready);
    return 0;
}
```

**Key patterns**:

- **`ERROR_ALREADY_EXISTS` check** — the squat defense. If a malicious process creates the name first, the legitimate service's `CreateEvent` returns a handle to the attacker's object. Returning failure + refusing to use the handle is correct.
- **SDDL DACL** — clients get `SYNCHRONIZE` only (can wait, cannot `SetEvent`)
- **GUID-tagged name** — defeats accidental collisions, makes squatting harder

---

## 13. Extra Code — `dispatcher_objects_demo.cpp` (Claude)

```cpp
// cl /std:c++17 dispatcher_objects_demo.cpp
// Demonstrates all 4 dispatcher objects: mutex (single-instance check),
// event (producer/consumer), semaphore (throttle), timer (periodic).
#include <windows.h>
#include <stdio.h>
#include <thread>
#include <vector>
#include <atomic>

// --- Mutex: single-instance check ---
static bool EnsureSingleInstance() {
    HANDLE m = CreateMutexW(NULL, FALSE, L"Global\\Demo_SingleInstance_{DEADBEEF}");
    if (!m) return false;
    if (GetLastError() == ERROR_ALREADY_EXISTS) {
        wprintf(L"[Mutex] Another instance already running!\n");
        CloseHandle(m);
        return false;
    }
    wprintf(L"[Mutex] Single instance confirmed\n");
    // Don't close m — keep it alive for process lifetime
    return true;
}

// --- Event: producer/consumer ---
static HANDLE g_evt;
static std::atomic<int> g_data{0};

static void Consumer() {
    for (int i = 0; i < 5; ++i) {
        WaitForSingleObject(g_evt, INFINITE);   // auto-reset: wakes exactly once per SetEvent
        wprintf(L"[Event] Consumer got data = %d\n", g_data.load());
    }
}

static void Producer() {
    for (int i = 1; i <= 5; ++i) {
        Sleep(200);
        g_data.store(i);
        SetEvent(g_evt);   // wake one consumer
    }
}

// --- Semaphore: throttle ---
static void ThrottledWorker(HANDLE slots, int id) {
    WaitForSingleObject(slots, INFINITE);   // acquire slot
    wprintf(L"[Sem] Worker %d running (slot acquired)\n", id);
    Sleep(300);   // simulate work
    wprintf(L"[Sem] Worker %d done (releasing slot)\n", id);
    ReleaseSemaphore(slots, 1, NULL);       // release slot
}

// --- Timer: periodic with WaitForSingleObject ---
static void PeriodicTimer() {
    HANDLE tmr = CreateWaitableTimerExW(NULL, NULL,
        CREATE_WAITABLE_TIMER_MANUAL_RESET, TIMER_ALL_ACCESS);
    LARGE_INTEGER due;
    due.QuadPart = -5000000LL;   // 500 ms relative
    SetWaitableTimer(tmr, &due, 500, NULL, NULL, FALSE);   // then every 500 ms

    for (int i = 0; i < 3; ++i) {
        WaitForSingleObject(tmr, INFINITE);
        wprintf(L"[Timer] Tick %d\n", i + 1);
    }
    CancelWaitableTimer(tmr);
    CloseHandle(tmr);
}

int wmain() {
    if (!EnsureSingleInstance()) return 1;

    // Event demo: auto-reset
    g_evt = CreateEventW(NULL, FALSE /*auto-reset*/, FALSE /*initially non-signaled*/, NULL);
    std::thread cons(Consumer);
    std::thread prod(Producer);
    cons.join(); prod.join();
    CloseHandle(g_evt);

    // Semaphore demo: max 2 concurrent
    HANDLE slots = CreateSemaphoreW(NULL, 2, 2, NULL);
    std::vector<std::thread> workers;
    for (int i = 0; i < 6; ++i)
        workers.emplace_back(ThrottledWorker, slots, i);
    for (auto& w : workers) w.join();
    CloseHandle(slots);

    // Timer demo: periodic
    PeriodicTimer();

    wprintf(L"\nAll demos complete.\n");
    return 0;
}
```

---

## 14. Extra Code — `object_inspector.cpp` (Claude)

```cpp
// cl /std:c++17 object_inspector.cpp ntdll.lib
// Enumerates named objects in \BaseNamedObjects and dumps type + SignalState.
// Useful for forensic inspection of named mutexes, events, semaphores, timers.
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

// Undocumented structures
typedef struct _OBJECT_DIRECTORY_INFORMATION {
    UNICODE_STRING Name;
    UNICODE_STRING TypeName;
} OBJECT_DIRECTORY_INFORMATION;

typedef NTSTATUS (NTAPI *PFN_NtOpenDirectoryObject)(PHANDLE, ACCESS_MASK, POBJECT_ATTRIBUTES);
typedef NTSTATUS (NTAPI *PFN_NtQueryDirectoryObject)(HANDLE, PVOID, ULONG, BOOLEAN, BOOLEAN, PULONG, PULONG);

int wmain() {
    HMODULE ntdll = GetModuleHandleW(L"ntdll.dll");
    auto NtOpenDir = (PFN_NtOpenDirectoryObject)GetProcAddress(ntdll, "NtOpenDirectoryObject");
    auto NtQueryDir = (PFN_NtQueryDirectoryObject)GetProcAddress(ntdll, "NtQueryDirectoryObject");
    if (!NtOpenDir || !NtQueryDir) { wprintf(L"Failed to resolve ntdll APIs\n"); return 1; }

    // Open \BaseNamedObjects
    UNICODE_STRING dirName;
    RtlInitUnicodeString(&dirName, L"\\BaseNamedObjects");
    OBJECT_ATTRIBUTES oa;
    InitializeObjectAttributes(&oa, &dirName, OBJ_CASE_INSENSITIVE, NULL, NULL);

    HANDLE hDir;
    NTSTATUS st = NtOpenDir(&hDir, DIRECTORY_QUERY | DIRECTORY_TRAVERSE, &oa);
    if (st != 0) { wprintf(L"NtOpenDirectoryObject failed: 0x%08X\n", st); return 1; }

    // Enumerate entries
    BYTE buf[4096];
    ULONG ctx = 0, retLen;
    BOOLEAN firstCall = TRUE;
    int mutants = 0, events = 0, semaphores = 0, timers = 0, other = 0;

    while (TRUE) {
        st = NtQueryDir(hDir, buf, sizeof(buf), FALSE, firstCall, &ctx, &retLen);
        firstCall = FALSE;
        if (st != 0) break;   // STATUS_NO_MORE_ENTRIES or error

        auto* info = (OBJECT_DIRECTORY_INFORMATION*)buf;
        while (info->Name.Buffer != NULL) {
            wprintf(L"  %-20.*s  %.*s\n",
                info->TypeName.Length / 2, info->TypeName.Buffer,
                info->Name.Length / 2, info->Name.Buffer);

            // Count by type
            if (wcsncmp(info->TypeName.Buffer, L"Mutant", 6) == 0) mutants++;
            else if (wcsncmp(info->TypeName.Buffer, L"Event", 5) == 0) events++;
            else if (wcsncmp(info->TypeName.Buffer, L"Semaphore", 9) == 0) semaphores++;
            else if (wcsncmp(info->TypeName.Buffer, L"Timer", 5) == 0) timers++;
            else other++;
            info++;
        }
    }

    wprintf(L"\n--- Summary ---\n");
    wprintf(L"  Mutants:    %d\n", mutants);
    wprintf(L"  Events:     %d\n", events);
    wprintf(L"  Semaphores: %d\n", semaphores);
    wprintf(L"  Timers:     %d\n", timers);
    wprintf(L"  Other:      %d\n", other);

    CloseHandle(hDir);
    return 0;
}
```

---

## 15. Periodic Timer DPC — Kernel Internals

Setting a periodic timer (`Period > 0` in `SetWaitableTimer`) installs a `_KDPC` callback that re-arms the timer after each fire:

```
KiTimerExpirationDpc(Dpc, DeferredContext, SystemArgument1, SystemArgument2):
  Timer = CONTAINING_RECORD(DeferredContext, KTIMER, Dpc)
  KiSignalTimer(Timer)                       // flip SignalState, wake waiters
  if Timer.Period > 0:
      Timer.DueTime = current_time + Period
      KiInsertTreeTimer(Timer)               // re-arm in per-CPU table
```

**Key consequence**: If the previous fire's user-mode handler runs slow, the next fire is **not delayed** — the kernel re-arms the absolute deadline based on the **previous deadline**, not the current time. A slow handler taking 1.5× the period results in firings that pile up; user-mode sees `WaitForSingleObject` return immediately because the timer is already signaled again.

This is why `CancelWaitableTimer` followed by `SetWaitableTimer` is the canonical **"reset the schedule"** idiom — it removes the timer from the per-CPU queue, clearing any accumulated catch-up firings, then re-inserts with a fresh deadline.

---

## 16. Memory Footprint at Scale

A single named event consumes:

| Component | Approximate Size |
|-----------|-----------------|
| `_OBJECT_HEADER` + optional sub-headers | ~80 bytes (name info + creator info) |
| `_KEVENT` body | 16 bytes |
| Hash bucket entry in `\BaseNamedObjects` | ~24 bytes |
| One `_HANDLE_TABLE_ENTRY` per holder | 16 bytes each |
| Name string | 30-60 bytes (variable) |
| **Total per named event** | **~150-200 bytes** |

`KMUTANT` is ~40 bytes larger (owner tracking + abandonment list link). `KTIMER` is ~80 bytes (DPC + timer-table link).

**Scaling warning**: 100K named events → ~20 MB pool memory before handle-table cost. The `\BaseNamedObjects` hash table is sized for a few thousand entries; 100K names cause hash-chain depth of ~30 per bucket → visibly slow `OpenEvent` calls. Use **unnamed events with `DuplicateHandle`** instead for high-fanout signal designs.

---

## 17. Native Flags Reference

| Native flag | Win32 equivalent | Effect |
|-------------|------------------|--------|
| `EVENT_TYPE.NotificationEvent` | `bManualReset = TRUE` | Stays signaled until reset |
| `EVENT_TYPE.SynchronizationEvent` | `bManualReset = FALSE` | Auto-reset on each wait |
| `TIMER_TYPE.NotificationTimer` | `bManualReset` in `SetWaitableTimer` | Stays signaled |
| `TIMER_TYPE.SynchronizationTimer` | (default) | Auto-resets |
| `OBJ_PERMANENT` (attribute) | (none) | Survives last `CloseHandle`; needs `SeCreatePermanentPrivilege` |
| `OBJ_EXCLUSIVE` (attribute) | (none) | Subsequent opens fail with `STATUS_OBJECT_NAME_COLLISION` |
| `OBJ_OPENIF` (attribute) | (none) | Open existing if name collision; otherwise create |

### OBJ_OPENIF

`CreateMutex` always behaves as if `OBJ_OPENIF` is set — returns `ERROR_ALREADY_EXISTS` when the name pre-existed. Direct callers of `NtCreateMutant` who pass `OBJ_OPENIF=0` get `STATUS_OBJECT_NAME_COLLISION` and must handle it explicitly.

### OBJ_PERMANENT

A permanent object has `_OBJECT_HEADER.PermanentObject` bit set; the kernel skips the "delete when refcount drops to zero" check. Used by `\KnownDlls` section objects and a handful of system events. Requires `SeCreatePermanentPrivilege`, normally held only by SYSTEM.

**Cleanup path**: `NtMakeTemporaryObject` clears the `PermanentObject` flag. Sysinternals tools use this to tear down stale `\KnownDlls` entries left by failed installers — make temporary, close handle, kernel reclaims. Without the two-step the entry survives until reboot.

**Inverse**: `NtMakePermanentObject` exists symmetrically but requires both `SeCreatePermanentPrivilege` and `SeTcbPrivilege` on modern Windows.

The Win32 layer hides both APIs entirely — must `GetProcAddress(GetModuleHandle("ntdll"), "NtMakeTemporaryObject")` and call directly. This shows up in EDR telemetry as a **raw syscall** — useful signal for identifying tools operating at the OB layer.

---

## 18. Practical Scenarios

### Service Start Synchronization

```c
// Service side:
HANDLE serviceReady = CreateEvent(NULL, TRUE, FALSE, L"Global\\MyServiceReady");
// ... initialization ...
SetEvent(serviceReady);    // signal — manual-reset stays signaled forever

// Client side:
HANDLE h = OpenEvent(SYNCHRONIZE, FALSE, L"Global\\MyServiceReady");
WaitForSingleObject(h, 5000);   // wait up to 5 seconds for service
```

### Bounded Thread Pool

```c
HANDLE slots = CreateSemaphore(NULL, 4, 4, NULL);   // max 4 concurrent
WaitForSingleObject(slots, INFINITE);                 // acquire slot
QueueThreadWork(...);
// in callback:
ReleaseSemaphore(slots, 1, NULL);                     // release slot
```

---

## 19. Inspecting — WinDbg Commands

```
0: kd> !object \BaseNamedObjects                         ; list all named objects in BNO
0: kd> !object 0x<addr>                                  ; dump any object by kernel address
0: kd> dt nt!_KEVENT <addr>                              ; event struct
0: kd> dt nt!_KMUTANT <addr>                             ; mutant struct — check OwnerThread, Abandoned
0: kd> dt nt!_KSEMAPHORE <addr>                          ; semaphore struct — check Limit
0: kd> dt nt!_KTIMER <addr>                              ; timer struct — check DueTime, Period, Dpc
0: kd> !handle <handle> f <pid>                          ; dump handle with full info (type + access mask)
0: kd> dt nt!_DISPATCHER_HEADER <addr>                   ; raw header — Type, SignalState
0: kd> !timer                                            ; list all system timers
0: kd> !locks                                            ; show critical section / resource locks
0: kd> !object \BaseNamedObjects\MyMutex                 ; lookup specific named object
```

---

## 20. Detection / EDR Angles

1. **`NtCreateMutant` to `\BaseNamedObjects` from non-system processes**: Most legitimate apps use the Win32 layer's path-prefixing; direct `NtCreateMutant` to a full OB path is unusual and a known **C2 pattern** (malware uses named mutexes as execution gates)
2. **`ERROR_ALREADY_EXISTS` audit**: Instrumenting Win32 wrappers to log every `CreateMutex`/`CreateEvent` that gets `ALREADY_EXISTS` reveals both squatters and their targets. Microsoft's "Object name collision" audit policy uses this
3. **High-resolution timer abuse**: `CREATE_WAITABLE_TIMER_HIGH_RESOLUTION` keeps CPU out of low-power C-states. Battery devices with unexpected wake-from-sleep latency frequently trace to a process with lingering HRTs. Power Group Policy "Maximum HRT count per process" tames this
4. **Abandoned named mutexes**: Process consistently crashing while holding a named mutex → abandoned state on every restart. Detectable via event log 4660 or `!alpc /a` showing mutants with `Abandoned=1`

---

## 21. Version Differences

| Version | Change |
|---------|--------|
| NT 3.x | Mutex, Event, Semaphore |
| NT 4 | Waitable Timer (notification + synchronization variants) |
| Win 2000 | Named timer support via `Global\` |
| Vista | `CreateMutexEx`/`CreateEventEx`/`CreateSemaphoreEx` (with explicit desired access) |
| Win 7 | Sentinel timers (idle-coalesce hint) |
| Win 10 1803 | `CREATE_WAITABLE_TIMER_HIGH_RESOLUTION` |
| Win 10 1809 | Timer affinitisation per processor group |
| Win 11 | Reduced timer DPC latency through per-CPU queue sharding |

---

## 22. Pitfalls

1. **Forgetting `bManualReset` semantics**: Manual-reset event needs explicit `ResetEvent`; auto-reset resets itself on each successful wait. Mixing them up creates "missed signals" or "every waiter wakes when only one should"
2. **`ReleaseMutex` from wrong thread**: Returns `ERROR_NOT_OWNER`. Mutexes are kernel-thread-affine — cannot release from a different thread
3. **Periodic timer with period < tick**: Kernel coalesces. Don't expect 1-ms ticks on a 16-ms tick system unless you opt into HRT
4. **`SetWaitableTimer` with APC callback but non-alertable wait**: The APC sits in `KTHREAD.ApcState.ApcListHead[UserMode]` forever. Always pair with `SleepEx(_, TRUE)` or `WaitForSingleObjectEx(_, _, TRUE)`
5. **Forgetting to handle crash-restart case**: A service that crashes without closing leaves the mutex in abandoned state; next start must handle `WAIT_ABANDONED`
6. **Naming with sensitive data**: The name shows up in WinObj / `!object`. Never embed credentials or PII in a named-object name
7. **Mixing `CREATE_WAITABLE_TIMER_MANUAL_RESET` with periodic logic**: Manual-reset variant doesn't auto-clear after a wait — stale fired-state confuses periodic logic

---

## 23. ALPC Cross-Reference

Mutex / Event / Semaphore / Timer share the dispatcher infrastructure but do **not** exchange named messages. A server can use a named event as a "wakeup signal" for an ALPC consumer thread, freeing the consumer to poll an in-memory queue. This pattern — events for liveness, ALPC for payload — is what `csrss.exe` uses for its console subsystem. Full ALPC mechanics deferred to **Lesson 10**.

---

## 24. Bonus WinDbg Commands

```
0: kd> !handle 0 7 <pid> Mutant                         ; all mutant handles in a process
0: kd> !handle 0 7 <pid> Event                          ; all event handles
0: kd> !handle 0 7 <pid> Semaphore                      ; all semaphore handles
0: kd> !handle 0 7 <pid> Timer                           ; all timer handles
0: kd> dt nt!_KMUTANT <addr> OwnerThread Abandoned       ; quick check: who owns, abandoned?
0: kd> dt nt!_KTIMER <addr> DueTime Period Dpc           ; timer details
0: kd> !pooltag MutE                                     ; pool allocations for mutant objects
0: kd> !pooltag Even                                     ; pool allocations for event objects
0: kd> dx @$cursession.Processes[<pid>].Io.Handles.Where(h => h.Type == "Mutant")
                                                         ; LINQ-style handle query (WinDbg Preview)
0: kd> !obtrace <addr>                                   ; object reference trace (if enabled)
```

---

## 25. Revision Checklist

- [ ] Four objects: Mutex (cross-proc, recursive, abandonment), Event (manual/auto-reset), Semaphore (counted), Timer (absolute/relative, APC, HRT)
- [ ] Access masks: QUERY_STATE / MODIFY_STATE / SYNCHRONIZE / ALL_ACCESS per type
- [ ] Ob* call graph: ObCreateObject → body init → ObInsertObject → handle
- [ ] Named event open path: CreateEvent → hash insert → OpenEvent → SeAccessCheck → handle
- [ ] Native equivalents table: NtCreate* / NtSet* / NtRelease*
- [ ] DACL pattern: SDDL with SYNCHRONIZE-only for clients
- [ ] Native flags: OBJ_PERMANENT, OBJ_EXCLUSIVE, OBJ_OPENIF, NtMakeTemporaryObject
- [ ] Timer internals: 100-ns ticks, negative-relative, DPC re-arm, HRT, period in ms not ticks
- [ ] Semaphore: all-or-nothing release, ERROR_TOO_MANY_POSTS
- [ ] Memory footprint: ~150-200 bytes per named event, 100K names degrades hash
- [ ] Code: timer_apc.cpp (alertable APC demo), server_ready.cpp (DACL + squat defense)
- [ ] Extra: dispatcher_objects_demo.cpp (all 4 objects), object_inspector.cpp (BNO enum)
- [ ] 4 EDR angles, 7 pitfalls, 8 version differences, 12+ WinDbg commands
