# Lesson 04 — Priorities & Classes

> **Module 3 — Threads & Scheduling**
> Master the 32 priority levels, the Real-Time vs Dynamic split, priority class + thread priority interplay, and the boost mechanism.

---

## 1. 32 Priority Levels

The Windows scheduler operates on **32 discrete priority levels** (0–31). Every thread's scheduling decision reduces to a single integer index into per-LP ready queues.

| Range | Type | Behavior |
|-------|------|----------|
| 16–31 | **Real-Time** | Fixed priority; no boost; scheduler always picks higher first |
| 1–15 | **Dynamic** | Base + boost; scheduler can promote/demote |
| 0 | **Idle** | Only when nothing else is runnable (one thread per CPU) |

A thread's effective priority = **process priority class** + **thread priority offset**.

![Scheduler — 32 priorities (Real-Time vs Dynamic)](assets/Lesson-04-scheduler-priorities.svg)

---

## 2. Process Priority Class (SetPriorityClass)

| Class | Base Value |
|-------|-----------|
| `IDLE_PRIORITY_CLASS` | 4 |
| `BELOW_NORMAL_PRIORITY_CLASS` | 6 |
| `NORMAL_PRIORITY_CLASS` | 8 |
| `ABOVE_NORMAL_PRIORITY_CLASS` | 10 |
| `HIGH_PRIORITY_CLASS` | 13 |
| `REALTIME_PRIORITY_CLASS` | 24 |

`REALTIME_PRIORITY_CLASS` requires **SeIncreaseBasePriorityPrivilege** (admin).

---

## 3. Thread Priority (SetThreadPriority)

| Priority | Offset | Final (NORMAL class = base 8) |
|----------|--------|-------------------------------|
| `THREAD_PRIORITY_TIME_CRITICAL` | +15 (or saturation) | 15 |
| `THREAD_PRIORITY_HIGHEST` | +2 | 10 |
| `THREAD_PRIORITY_ABOVE_NORMAL` | +1 | 9 |
| `THREAD_PRIORITY_NORMAL` | 0 | 8 |
| `THREAD_PRIORITY_BELOW_NORMAL` | -1 | 7 |
| `THREAD_PRIORITY_LOWEST` | -2 | 6 |
| `THREAD_PRIORITY_IDLE` | (sat to 1 / 16 for RT) | 1 |

In `REALTIME_PRIORITY_CLASS` (base 24):

- `TIME_CRITICAL` → **31**
- `IDLE` → **16**

---

## 4. Effective Priority Computation

The scheduler never reads "process class + offset" at dispatch time — that arithmetic happens **once** inside `KeSetBasePriorityThread` and the result is stored in `_KTHREAD.BasePriority`. When you call `SetThreadPriority(h, THREAD_PRIORITY_ABOVE_NORMAL)` on a `NORMAL_PRIORITY_CLASS` process, the kernel computes `8 + 1 = 9` and writes it.

The runtime field `_KTHREAD.Priority` starts equal to `BasePriority` and is the value actually compared against `KPRCB.ReadyListHead[]` indices, so **32 ready queues per CPU map directly to priority levels**. Boost code paths bump `Priority` (never `BasePriority`); decay code paths walk it back toward `BasePriority` one notch per quantum.

`SetThreadPriority(THREAD_PRIORITY_TIME_CRITICAL)` is a special case: it triggers **saturation**. In a dynamic class, the kernel sets `Priority = 15` and `Saturation = +1` so the boost decay code skips this thread until `SetThreadPriority` is called again with a non-saturating value. The same `TIME_CRITICAL` symbol means `Priority = 31` in `REALTIME` class. Conversely, `THREAD_PRIORITY_IDLE` saturates downward to 1 (dynamic) or 16 (REALTIME).

---

## 5. Boost Rules

The scheduler temporarily raises a thread's priority for responsiveness. Rules (from Windows Internals):

- **+1** when releasing a Mutex/Event (the unblocked thread inherits the unblocker's class temporarily)
- **+I/O priority boost** when an I/O completes — driver-defined value:
  - Keyboard/mouse: **+6**
  - Audio: **+1..+8**
  - Disk: **+1**
- **Foreground boost** if PriorityBoost is enabled (default): foreground thread **+2**
- **Starvation avoidance** (BalanceSetManager runs ~1 Hz): if a thread has been Ready ≥ 4 seconds without CPU, it's boosted to **15** with a **4× quantum**
- After boost, priority **decays by 1 per quantum** until back to base

**Boost does NOT apply to RT threads (≥ 16).**

---

## 6. AutoBoost (Win 8+)

The kernel can detect that a low-priority thread holds a lock that a high-priority thread is waiting for → automatically boosts the lock owner's priority to drain the wait list. Mitigates **priority inversion**.

AutoBoost is chained: A holds X, B waits on X, A waits on Y owned by C — both A and C are boosted to B's priority.

---

## 7. Saturation

`_KTHREAD.Saturation` allows pushing a thread's priority to the max of its class regardless of base. Set when you really, really want this thread to run.

| Value | Meaning | Set by |
|-------|---------|--------|
| **+1** | Saturate upward — pin to max priority of class | `SetThreadPriority(THREAD_PRIORITY_TIME_CRITICAL)` |
| **0** | Normal — decay applies | Default |
| **-1** | Saturate downward — pin to min priority of class | `SetThreadPriority(THREAD_PRIORITY_IDLE)` |

A non-zero saturation skips `KiQuantumEnd` decay entirely. To clear saturation, set the priority to any non-saturating value (e.g., `THREAD_PRIORITY_NORMAL`).

---

## 8. Common Pitfalls (Quick List)

1. **Setting RT priority on a non-essential thread** = system unresponsive (mouse, keyboard starve)
2. **Holding a lock at high priority while doing slow I/O** = priority inversion
3. **Polling thread at NORMAL priority** will burn CPU starving lower-priority threads

---

## 9. APIs

| API | Use |
|-----|-----|
| `GetPriorityClass` / `SetPriorityClass` | Process class |
| `GetThreadPriority` / `SetThreadPriority` | Thread priority |
| `GetProcessPriorityBoost` / `SetProcessPriorityBoost` | Disable boost |
| `SetThreadPriorityBoost` | Per-thread |
| `THREAD_MODE_BACKGROUND_BEGIN` / `END` (via `SetThreadPriority`) | I/O priority + CPU priority lowered for background |
| `NtSetInformationThread(ThreadBasePriority)` | Native |

---

## 10. Inspecting

```
0: kd> dt nt!_KTHREAD <addr> Priority BasePriority Saturation
   +0x186 Priority         : 0x8 ''
   +0x187 BasePriority     : 0x8 ''
   +0x188 Saturation       : 0 ''
```

```powershell
PS> Get-Process notepad | Format-List ProcessName, BasePriority, PriorityClass
```

---

## 11. Code — priorities.cpp

The program moves the process across several priority classes and reads back what the scheduler actually accepted via `GetThreadPriority`. It then tries to enter `REALTIME_PRIORITY_CLASS`, which silently degrades to `HIGH_PRIORITY_CLASS` unless the calling token holds `SeIncreaseBasePriorityPrivilege` (admin or LocalSystem). The privilege check is performed by the kernel inside `NtSetInformationProcess(ProcessBasePriority)`.

```cpp
// cl /W4 /EHsc priorities.cpp advapi32.lib
#include <windows.h>
#include <stdio.h>

static const char* PcName(DWORD c) {
    switch (c) {
        case IDLE_PRIORITY_CLASS:         return "IDLE";
        case BELOW_NORMAL_PRIORITY_CLASS: return "BELOW_NORMAL";
        case NORMAL_PRIORITY_CLASS:       return "NORMAL";
        case ABOVE_NORMAL_PRIORITY_CLASS: return "ABOVE_NORMAL";
        case HIGH_PRIORITY_CLASS:         return "HIGH";
        case REALTIME_PRIORITY_CLASS:     return "REALTIME";
        default:                          return "?";
    }
}

static BOOL EnablePrivilege(LPCWSTR name) {
    HANDLE tok;
    if (!OpenProcessToken(GetCurrentProcess(),
            TOKEN_ADJUST_PRIVILEGES, &tok)) return FALSE;
    TOKEN_PRIVILEGES tp = { 1 };
    if (!LookupPrivilegeValueW(NULL, name, &tp.Privileges[0].Luid))
        { CloseHandle(tok); return FALSE; }
    tp.Privileges[0].Attributes = SE_PRIVILEGE_ENABLED;
    BOOL ok = AdjustTokenPrivileges(tok, FALSE, &tp, 0, NULL, NULL)
              && GetLastError() == ERROR_SUCCESS;
    CloseHandle(tok);
    return ok;
}

static void Probe(DWORD pc, int tp) {
    SetPriorityClass(GetCurrentProcess(), pc);
    SetThreadPriority(GetCurrentThread(), tp);
    DWORD actualPc = GetPriorityClass(GetCurrentProcess());
    int   actualTp = GetThreadPriority(GetCurrentThread());
    printf("requested class=%-12s tp=%+d  -> got class=%-12s tp=%+d\n",
           PcName(pc), tp, PcName(actualPc), actualTp);
}

int main(void) {
    Probe(NORMAL_PRIORITY_CLASS,        THREAD_PRIORITY_NORMAL);
    Probe(HIGH_PRIORITY_CLASS,          THREAD_PRIORITY_ABOVE_NORMAL);

    BOOL got = EnablePrivilege(SE_INC_BASE_PRIORITY_NAME);
    printf("SeIncreaseBasePriority enabled=%d (last=%lu)\n",
           got, GetLastError());

    Probe(REALTIME_PRIORITY_CLASS, THREAD_PRIORITY_TIME_CRITICAL);
    return 0;
}
```

**Behavior:** Run as non-admin and the third probe reports `class=HIGH tp=+15` even though you requested `REALTIME/TIME_CRITICAL` — Windows silently caps the process at HIGH without `SeIncreaseBasePriority`, and `TIME_CRITICAL` saturates to 15 (the top of the dynamic range). Run elevated and you see `class=REALTIME tp=+15`, with `GetThreadPriority` returning the symbolic `+15` while the underlying `_KTHREAD.Priority` is actually **31**.

---

## 12. Full Priority Level Table

Every value from 0 to 31 has a name and a role. The dispatcher walks `KPRCB.ReadyListHead[31..0]` from top down on each scheduling decision, so the index is the priority. The 32-bit `KPRCB.ReadySummary` bitmap accelerates this walk: one bit per priority level, set if and only if the corresponding queue is non-empty.

| Level | Range | Symbolic / Typical Use | Notes |
|-------|-------|----------------------|-------|
| 31 | RT | REALTIME + TIME_CRITICAL | The hardware-interrupt-floor for user-mode code |
| 30 | RT | REALTIME + +6 | |
| 29 | RT | REALTIME + HIGHEST | |
| 28 | RT | REALTIME + +4 | |
| 27 | RT | REALTIME + ABOVE_NORMAL | |
| 26 | RT | REALTIME + +2 | |
| 25 | RT | REALTIME + +1 | |
| 24 | RT | REALTIME + NORMAL | Default for REALTIME_PRIORITY_CLASS |
| 23 | RT | REALTIME + -1 | |
| 22 | RT | REALTIME + LOWEST | |
| 21 | RT | REALTIME + -3 | |
| 20 | RT | REALTIME + -4 | |
| 19 | RT | REALTIME + -5 | |
| 18 | RT | REALTIME + -6 | |
| 17 | RT | REALTIME + +1 above IDLE | |
| 16 | RT | REALTIME + IDLE (sat-down) | Floor of RT range |
| 15 | Dyn | TIME_CRITICAL in any dynamic class (saturated) | The "max dynamic" |
| 14 | Dyn | HIGH + HIGHEST boost cap, BalanceSetManager target | |
| 13 | Dyn | HIGH class base | |
| 12 | Dyn | ABOVE_NORMAL + HIGHEST | |
| 11 | Dyn | ABOVE_NORMAL + ABOVE_NORMAL | |
| 10 | Dyn | ABOVE_NORMAL base, or NORMAL + HIGHEST | |
| 9 | Dyn | NORMAL + ABOVE_NORMAL | |
| 8 | Dyn | NORMAL base | Default for almost everything |
| 7 | Dyn | NORMAL + BELOW_NORMAL | |
| 6 | Dyn | NORMAL + LOWEST, or BELOW_NORMAL base | |
| 5 | Dyn | BELOW_NORMAL + BELOW_NORMAL | |
| 4 | Dyn | IDLE_PRIORITY_CLASS base | |
| 3 | Dyn | IDLE + ABOVE_NORMAL | |
| 2 | Dyn | IDLE + NORMAL, or BELOW_NORMAL + LOWEST | |
| 1 | Dyn | THREAD_PRIORITY_IDLE in any dynamic class | The "min dynamic" |
| 0 | System | Zero-page thread only | One per LP; never runs user code |

The level-0 zero-page thread is a system thread (`MmZeroPageThread`) that runs only when the CPU is otherwise idle. It zeros pages in the background to keep the zero-page list stocked, and is preempted by the very first ready thread at any level >= 1.

---

## 13. Scheduling-Class Enumeration

A separate axis from priority is the scheduling class assigned to a job. `JobObjectGroupInformationEx` (Vista+) accepts a `JOBOBJECT_BASIC_LIMIT_INFORMATION.SchedulingClass` value 0–9 which scales the quantum allotment for processes in the job:

| Class | Relative Quantum |
|-------|-----------------|
| 0 | 6 units (smallest) |
| 1 | 12 |
| 2 | 18 |
| 3 | 24 |
| 4 | 30 |
| 5 | 36 (server default) |
| 6 | 42 |
| 7 | 48 |
| 8 | 54 |
| 9 | 60 (largest) |

A "unit" is roughly 30 ms on workstation, 60 ms on server. Setting a job's class to 0 makes its processes feel snappier responsiveness-wise but throughput-poor; setting it to 9 is the opposite. This is one of the few knobs that survives unchanged across Windows 7 through 11.

---

## 14. Sources of KPRIORITY_BOOST

The kernel symbol `KPRIORITY_BOOST` is the per-boost-source numeric value the dispatcher applies on top of `BasePriority`. Full enumeration as of 24H2:

| Source | Default Boost | Object/Event |
|--------|--------------|-------------|
| `IO_NO_INCREMENT` | 0 | I/O with no boost (timer, generic) |
| `IO_CD_ROM_INCREMENT` | 1 | CDROM driver completions |
| `IO_DISK_INCREMENT` | 1 | Disk I/O completion |
| `IO_KEYBOARD_INCREMENT` | 6 | Keyboard input |
| `IO_MAILSLOT_INCREMENT` | 2 | Mailslot |
| `IO_MOUSE_INCREMENT` | 6 | Mouse input |
| `IO_NAMED_PIPE_INCREMENT` | 2 | Named-pipe completion |
| `IO_NETWORK_INCREMENT` | 2 | Network I/O completion |
| `IO_PARALLEL_INCREMENT` | 1 | Parallel port |
| `IO_SERIAL_INCREMENT` | 2 | Serial port |
| `IO_SOUND_INCREMENT` | 8 | Audio buffer |
| `IO_VIDEO_INCREMENT` | 1 | Video driver |
| `EVENT_INCREMENT` | 1 | KeSetEvent wake |
| `MUTANT_INCREMENT` | 1 | Mutex release wake |
| `SEMAPHORE_INCREMENT` | 1 | Semaphore release wake |
| `IOPRIORITY_BOOST` | 1 | I/O priority class boost |
| `LPC_RELEASE_WAIT_BOOST` | 1 | ALPC reply wake |
| `LPC_BOOST` | 2 | ALPC server-side boost |
| BalanceSetManager starvation | up to 15 | Threads ready >= 4 sec |
| Foreground boost | 2 | Foreground process owner |
| GUI-thread focus boost | 2 | GUI thread with focus |
| AutoBoost (lock chain) | up to waiter's priority | Critical Sec / SRW / Resource |

The exact symbol names live in `wdm.h`. Drivers that complete IRPs choose their boost by passing one of these constants to `IoCompleteRequest(Irp, IO_xxx_INCREMENT)`. Boost is never applied to RT threads; the IRP completion path skips the call to `KiAdjustPriorityThread` if `BasePriority >= 16`.

---

## 15. Priority Decay Walk

After a boost, the boosted priority decays back to base, one level per quantum. The walk is implemented in `KiQuantumEnd`:

```
KiQuantumEnd(KTHREAD* t):
    if (t->Saturation == 0 && t->Priority > t->BasePriority &&
        t->BasePriority < LOW_REALTIME_PRIORITY) {
        t->Priority = max(t->Priority - 1, t->BasePriority);
    }
    if (a higher- or equal-priority thread is ready on this LP) {
        re-queue current thread, context switch.
    } else {
        refill t->Quantum from PspForegroundQuantum or PspBackgroundQuantum.
    }
```

**Subtleties:**

- The decay only runs at **quantum end**. A thread that blocks before its quantum expires keeps its current boosted priority until it next exhausts a quantum after waking.
- **Saturation non-zero** pins `Priority = max` for class. `THREAD_PRIORITY_TIME_CRITICAL` sets `Saturation = +1`; `THREAD_PRIORITY_IDLE` sets `Saturation = -1`. Both bypass decay.
- The decay **skips RT threads** entirely (`BasePriority < LOW_REALTIME_PRIORITY` check). RT threads have no boost, no decay — `Priority == BasePriority` always.

---

## 16. Worked Example — Boost Lifecycle

A `NORMAL_PRIORITY_CLASS` worker thread waiting on an event. Trace the priority field from the moment the event signals:

1. **Pre-wake.** `_KTHREAD.Priority = 8`, `BasePriority = 8`, `State = Waiting`, `WaitReason = UserRequest`, queued on event's `WaitListHead`.
2. **Signaler calls SetEvent.** `nt!NtSetEvent` → `KeSetEvent(..., EVENT_INCREMENT=1, FALSE)`.
3. **KeSetEvent** walks `DispatcherHeader.WaitListHead`, calls `KiSignalThread` for each waiter.
4. **KiSignalThread** calls `KiUnwaitThread(thread, STATUS_SUCCESS, EVENT_INCREMENT=1)`.
5. **KiUnwaitThread** decides the new priority. `NewPriority = max(BasePriority + EVENT_INCREMENT, Priority) = max(9, 8) = 9`. Sets `Priority = 9`. Computes Quantum bonus: gives one extra quantum.
6. **KiDeferredReadyThread** picks an LP based on `IdealProcessor`, sets `State = Ready`, links into `KPRCB.ReadyListHead[9]`.
7. **KiDispatchInterrupt** on the chosen LP sees a level-9 ready thread; if the currently-running thread is at level 8, it preempts.
8. **KiSwapContext** runs. Thread starts executing user code at **priority 9**.
9. **Quantum end #1.** `Priority > BasePriority`, so `Priority = 8`. Decay step.
10. **Subsequent quanta** keep `Priority = 8` (already at base).

The whole window during which the thread runs boosted is between step 5 and step 9 — typically **one quantum (~30 ms on client)** but variable. If the thread blocks again before quantum end, the decay step is skipped and it stays at priority 9 across the next wake.

**Keyboard example:** For the same scenario with `IO_KEYBOARD_INCREMENT = 6`: step 5 lands at `Priority = max(8 + 6, 8) = 14`. Decay walks: `14, 13, 12, 11, 10, 9, 8` — **six quanta** to fully decay. That is why a key press is so responsive on a loaded system: the receiving thread runs at priority 14 for nearly **200 ms** after the IRP completes.

---

## 17. Version Differences

| Version | Change |
|---------|--------|
| **Win 7** | Scheduler rewrite. The dispatcher database (global `KiDispatcherLock`) was replaced with per-LP `KPRCB.PrcbLock` and per-thread spinlocks. Boost/decay path rewritten; the `DeferredReady` state was added to handle the new two-step wake. |
| **Win 8** | AutoBoost introduced for Critical Sections, SRW Locks, and Resources. `KeSetIoPriority` API for per-thread I/O priority. New `THREAD_POWER_THROTTLING_STATE` for EcoQoS (sets `_KTHREAD.PowerThrottling`). |
| **Win 8.1** | `THREAD_MODE_BACKGROUND_BEGIN` works correctly through `SetThreadPriority`; previously caused unintended I/O throttling. |
| **Win 10 1607** | `_KTHREAD.PpmPolicy` added for per-thread power policy hints feeding into CPPC/Speed Shift on supported CPUs. |
| **Win 10 1809** | Heterogeneous scheduling (`KHETERO_*`) added for ARM big.LITTLE; default policy biases toward little cores until thread sustains > 25% utilization. |
| **Win 10 2004** | AutoBoost broadened to include `RtlAcquireSRWLockExclusive` and `RtlAcquireSRWLockShared` paths previously missed. |
| **Win 11 21H2** | EcoQoS formally exposed. `_KTHREAD.SchedulingGroup` field added (initially unused). |
| **Win 11 22H2** | Intel Thread Director integration: per-LP `KPRCB.HwClassificationFeedback` consumed by `KiSelectIdealProcessor`. |
| **Win 11 24H2** | UMS removal does not affect priority computation, but the `KSCHEDULING_GROUP` plumbing is now active and used by container/silo workloads. AutoBoost added for keyed events. |

---

## 18. Detection / Red-Team / Blue-Team

1. **RT-class abuse:** A non-system process running threads at priority 24+ that aren't `audiodg.exe`, `csrss.exe`, `mmcss.exe`-managed, or a recognized media client is suspicious. Blue-side rule: `WHERE BasePriority >= 16 AND ProcessName NOT IN (allowlist)`.

2. **Priority inversion as defense bypass:** Some EDR scanners run at lower priorities to avoid impacting the user. An attacker can pin a worker thread at `THREAD_PRIORITY_TIME_CRITICAL` while the EDR scan is at NORMAL, briefly starving the scanner. Detection: cross-correlate sustained scanner-thread Ready time with attacker process activity.

3. **AutoBoost as side-channel:** A high-priority "victim" thread waiting on a lock that an attacker process holds will cause the attacker's Priority to be boosted to the victim's level — observable via `_KTHREAD.Priority > BasePriority + 2` on the attacker.

4. **SeIncreaseBasePriorityPrivilege:** Rarely required by legitimate apps. Token-based detection: alert on user processes that hold this privilege at runtime without being a known media or industrial-control app.

5. **Saturation as red-team signal:** A thread with `_KTHREAD.Saturation == +1` is at the top of its dynamic class and never decays. Legitimate uses are limited (audio threads at 15; some game-engine threads). Walking processes for `Saturation == 1` outside known apps is a useful hunting query.

---

## 19. Pitfalls

1. **Setting RT on a chatty thread.** RT threads are never boosted, never decayed, and never preempted by dynamic threads. An RT thread that blocks frequently on I/O or syncs is fine; one that runs unbounded user code can starve `csrss.exe` and freeze the UI within seconds.

2. **SetThreadPriority silently saturates.** If you request a value the kernel can't honor (e.g., `+15` in `IDLE_PRIORITY_CLASS`), the kernel caps to the legal max and you won't notice without reading back. Always `GetThreadPriority` after setting.

3. **Background mode is a one-way ratchet without resetting.** `THREAD_MODE_BACKGROUND_BEGIN` drops the thread to priority 4 and I/O priority 1; forgetting `THREAD_MODE_BACKGROUND_END` leaves it crawling forever.

4. **Cross-class arithmetic surprises.** `THREAD_PRIORITY_HIGHEST` is `+2`, but in `HIGH_PRIORITY_CLASS` that lands at 15 (one above the dynamic ceiling — saturates). In `REALTIME_PRIORITY_CLASS`, `+2` is at 26. Mental model must include both axes.

5. **AutoBoost masking actual contention.** AutoBoost is silent; lock-held latency that should be a code-review red flag gets papered over by the kernel. Use `!locks` and `!critmark` in WinDbg to find heavily-contended locks even if AutoBoost is keeping their owners fast.

6. **Foreground boost depends on Win32PrioritySeparation.** Setting bits 0–1 (Short/Long quantum), 2–3 (Variable/Fixed), 4–5 (Boost off/+1/+2) controls behavior. Setting to `0x18` (server profile) disables foreground boost entirely — common mistake when "tuning for performance".

7. **Saturation interacts with decay quirkily.** If you set `+15` (`TIME_CRITICAL`, saturating up), then later `+0` (`NORMAL`), saturation drops, decay resumes from current priority. Don't rely on stable priority across these transitions.

---

## 20. FAQ

**Q. Why aren't there 32 distinct symbolic priority names?**
Because the API surface treats priority as class + offset rather than raw level. With 6 classes and ~7 offsets, you cover the 32-level space but with collisions (e.g., `NORMAL + HIGHEST = 10 = ABOVE_NORMAL + NORMAL`). The kernel doesn't care about the symbolic names — it only sees the final integer in `BasePriority`.

**Q. Can a thread temporarily enter RT range via boost?**
No. The kernel caps boost at level 15 for dynamic-class threads. You need an explicit `SetPriorityClass(REALTIME_PRIORITY_CLASS)` plus the right privilege to get above 15.

**Q. Does SetThreadPriority require a process handle with PROCESS_SET_INFORMATION?**
No — it operates on a thread handle with `THREAD_SET_INFORMATION` (or `THREAD_SET_LIMITED_INFORMATION` since Win 8). The process-class API (`SetPriorityClass`) is the one needing `PROCESS_SET_INFORMATION`.

**Q. What is THREAD_MODE_BACKGROUND_BEGIN actually?**
A composite mode toggled via `SetThreadPriority(h, THREAD_MODE_BACKGROUND_BEGIN)`. It sets the thread's CPU priority to 4 (`IDLE`-class equivalent), its I/O priority to `IoPriorityVeryLow` (= 1), and its memory priority to `MEMORY_PRIORITY_VERY_LOW`. Backup utilities, indexers, and antivirus background scans use it.

**Q. Does priority boost work for WaitOnAddress?**
Yes since Win 10 2004. The keyed-event fallback that backs `WaitOnAddress` now goes through the same `KiUnwaitThread(... boost = 1 ...)` path as classical events. Pre-2004, WaitOnAddress wakes were boost-less.

**Q. Is there a way to query the effective (boosted) priority from user mode?**
Not directly — `GetThreadPriority` returns the symbolic offset, which corresponds to `BasePriority - ProcessClass`, not the current boosted value. You can query `NtQueryInformationThread(ThreadBasicInformation)` for `BasePriority`, and PerfMon's `Thread\Priority Current` reports the live boosted value. Otherwise, kernel debugger.

---

## 21. Code — priority_observe.cpp (Boost Observation via PerfCounters)

Uses PDH (Performance Data Helper) to read `Thread\Priority Current` for a specific thread, which surfaces the live boosted priority — the only safe way to see boost from user mode.

```cpp
// cl /W4 /EHsc /O2 priority_observe.cpp pdh.lib
#include <windows.h>
#include <pdh.h>
#include <stdio.h>

static volatile LONG g_stop = 0;

static DWORD WINAPI Burner(LPVOID) {
    SetThreadPriority(GetCurrentThread(), THREAD_PRIORITY_NORMAL);
    HANDLE ev = CreateEventW(NULL, FALSE, FALSE, NULL);
    while (!g_stop) {
        // Wait briefly then run hot. Each wake gets +1 boost.
        WaitForSingleObject(ev, 50);
        volatile ULONGLONG x = 0;
        for (ULONGLONG i = 0; i < 5000000ULL; ++i) x += i;
    }
    CloseHandle(ev);
    return 0;
}

int main(void) {
    DWORD tid = 0;
    HANDLE h = CreateThread(NULL, 0, Burner, NULL, 0, &tid);

    PDH_HQUERY q;
    PdhOpenQueryW(NULL, 0, &q);

    WCHAR path[256];
    swprintf_s(path, L"\\Thread(_Total/%lu)\\Priority Current", tid);

    PDH_HCOUNTER c;
    PDH_STATUS s = PdhAddCounterW(q, path, 0, &c);
    if (s != ERROR_SUCCESS) {
        printf("PdhAddCounter=0x%08lx\n", s);
    }

    PdhCollectQueryData(q);
    for (int i = 0; i < 50; ++i) {
        Sleep(100);
        PdhCollectQueryData(q);
        PDH_FMT_COUNTERVALUE v = {0};
        if (PdhGetFormattedCounterValue(c, PDH_FMT_LONG, NULL, &v) == 0) {
            printf("[%2d] tid=%lu  Priority Current=%ld\n",
                   i, tid, v.longValue);
        }
    }

    InterlockedExchange(&g_stop, 1);
    WaitForSingleObject(h, INFINITE);
    CloseHandle(h);
    PdhCloseQuery(q);
    return 0;
}
```

**Behavior:** You will see `Priority Current` oscillate between 8 (base) and 9 (boosted +1 by the event wake) and back. If you change the wait object to a Mutex or change the counter target to a thread of an audio-playing process, you'll observe the +8 audio boost lifting `Priority Current` to 16 briefly after each playback IRP completion.

---

## 22. Priority Inheritance vs AutoBoost

Two superficially similar mechanisms but different in scope:

**Classical priority inheritance** (POSIX `PTHREAD_PRIO_INHERIT`): a mutex that records its owner; when a higher-priority thread waits, the owner's priority is raised to the waiter's. Released on unlock. **Windows mutex objects (Mutant) do not implement this** — they use the +1 wake boost but no inheritance.

**AutoBoost (Win 8+)**: the kernel notices a wait dependency and applies boost transparently across critical sections, SRW locks, ERESOURCEs, and (24H2) keyed events. Chained: A holds X, B waits on X, A waits on Y owned by C — both A and C are boosted to B's priority.

**Practical difference:** AutoBoost is broader (covers many sync primitives, not just mutexes) but less precise (it caps at 8 floor entries per owner, may miss exotic patterns). For new code, treat AutoBoost as a safety net, not a design pillar — design priorities to avoid inversion in the first place.

---

## 23. Effective-Priority Cheat Sheet

```
Final Priority = clamp_to_class(BasePriority + Boost)
   - decay each quantum if boosted and not saturated
   - cap at LOW_REALTIME_PRIORITY-1 = 15 for dynamic class
   - cap at HIGH_PRIORITY = 31 for REALTIME class
   - BasePriority itself = clamp(ProcessClassBase + ThreadPriorityOffset)
```

**Sample calculations:**

**NORMAL_PRIORITY_CLASS + THREAD_PRIORITY_ABOVE_NORMAL:**
- `ProcessClassBase = 8`, `Offset = +1`. `BasePriority = 9`.
- Wake from event: `Priority = max(9 + 1, 9) = 10`. Decays to 9 after one quantum.
- Wake from keyboard IRP: `Priority = max(9 + 6, 9) = 15`. Decays `15→14→...→9` over six quanta.
- Wait completes while running: priority capped at 15 (dynamic ceiling), no transition into RT.

**HIGH_PRIORITY_CLASS + THREAD_PRIORITY_HIGHEST:**
- `BasePriority = clamp(13 + 2, 1, 15) = 15`. (Saturates because 15 is the dynamic ceiling.)
- Already at the top; boosts cannot raise it. Decay never kicks in because `Priority == BasePriority`.

**REALTIME_PRIORITY_CLASS + THREAD_PRIORITY_NORMAL:**
- `BasePriority = 24`. No boost, no decay. Runs at exactly 24 forever until reconfigured.

---

## 24. Reading Priority from a Kernel Debugger

The most reliable way to see the live priority field:

```
0: kd> !process 0 0 notepad.exe
PROCESS ffff850000000000
   ImageFileName: notepad.exe
   ThreadCount   2
   ...

0: kd> !thread ffff850000001000
THREAD ffff850000001000  Cid 1234.1238  Teb: 00007ff8`12340000
   ...
   Priority         10  BasePriority 8  PriorityDecrement 2 ...
                                        ^-- 2 more notches of decay to go
```

The `Priority`, `BasePriority`, and `PriorityDecrement` fields tell the full story: the thread is currently boosted by 2 above base, the boost was originally larger and has decayed by some amount, and it will decay 2 more times before settling at 8.

**Alternative without kernel debugger:** PerfMon's `Thread\Priority Current` counter, polled at sub-second intervals.

---

## 25. When to Actually Reach for SetThreadPriority

Most application code should **not** set thread priorities. The Windows scheduler defaults are well-tuned for general workloads, and changing priorities tends to cause more problems (inversion, starvation) than it solves. The legitimate use cases are narrow:

1. **Real-time media work** (audio, video, industrial control). Use `AvSetMmThreadCharacteristics`, not raw `SetPriorityClass(REALTIME)`. MMCSS provides RT-equivalent latency without the system-stability risks.
2. **Cooperative background work** (indexers, backup, defrag). Use `THREAD_MODE_BACKGROUND_BEGIN` to drop both CPU and I/O priority. The system's BSM will not rescue it because it's not starved — it's running.
3. **Interactive priority bumps** for foreground GUI threads. Already automatic via foreground boost — explicit `SetThreadPriority` is usually unnecessary.
4. **Tight benchmarking** where you need to minimize scheduling noise. `THREAD_PRIORITY_TIME_CRITICAL` for the duration, restored after.

If you find yourself wanting to set priorities elsewhere, first ask: is this an architecture problem (too many threads, wrong synchronization)? Priority tweaks rarely fix bad design.

---

## 26. Saturation Field Semantics Summary

`_KTHREAD.Saturation` is a signed byte with three meaningful values:

| Value | Meaning | Set by |
|-------|---------|--------|
| `+1` | Saturate upward — pin to max priority of class | `SetThreadPriority(THREAD_PRIORITY_TIME_CRITICAL)` |
| `0` | Normal — decay applies | Default |
| `-1` | Saturate downward — pin to min priority of class | `SetThreadPriority(THREAD_PRIORITY_IDLE)` |

A non-zero saturation skips `KiQuantumEnd` decay entirely. To clear saturation, set the priority to any non-saturating value (e.g., `THREAD_PRIORITY_NORMAL`).

---

## Bonus A — WinDbg Commands

```
0: kd> dt nt!_KTHREAD <addr> Priority BasePriority Saturation PriorityDecrement
0: kd> dt nt!_KTHREAD <addr> Quantum QuantumTarget
0: kd> !thread <addr>                              ; full thread dump with priority fields
0: kd> !process 0 4                                ; all processes + thread priorities
0: kd> !ready                                      ; per-LP ready queues with priority levels
0: kd> !running                                    ; currently running threads per LP
0: kd> dt nt!_KPRCB <addr> ReadySummary             ; bitmap of non-empty ready queues
0: kd> dt nt!_KPRCB <addr> ReadyListHead            ; array of 32 LIST_ENTRYs
0: kd> !locks                                      ; ERESOURCE lock contention
0: kd> !critmark                                   ; heavily-contended critical sections
0: kd> dt nt!_KTHREAD <addr> PowerThrottling        ; EcoQoS state
0: kd> dt nt!_KTHREAD <addr> PpmPolicy              ; power policy hints
0: kd> !token <addr> -n                             ; check SeIncreaseBasePriorityPrivilege
0: kd> dt nt!_KPRCB <addr> HwClassificationFeedback ; Thread Director feedback (22H2+)
0: kd> dx @$cursession.Processes.Where(p => p.Threads.Any(t => t.KernelObject.Saturation != 0))
; hunt for saturated threads — red-team detection query
```

```powershell
# PowerShell quick-check
Get-Process | Select-Object ProcessName, BasePriority, PriorityClass | Sort-Object BasePriority -Descending | Format-Table
Get-CimInstance Win32_Thread | Where-Object { $_.PriorityBase -ge 16 } | Select-Object Handle, ProcessHandle, PriorityBase, Priority
```

---

## Bonus B — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | 32 levels | 0=idle, 1–15=dynamic, 16–31=real-time |
| 2 | Process class | IDLE=4, BELOW_NORMAL=6, NORMAL=8, ABOVE_NORMAL=10, HIGH=13, REALTIME=24 |
| 3 | Thread priority | Offset from class base; TIME_CRITICAL/IDLE saturate |
| 4 | Effective priority | `BasePriority = clamp(ClassBase + Offset)`; `Priority` = `BasePriority + boost` |
| 5 | BasePriority vs Priority | BasePriority written once by KeSetBasePriority; Priority bumped by boost, decayed back |
| 6 | Saturation | +1=max, -1=min, 0=normal; bypasses all decay |
| 7 | Boost rules | Mutex/Event +1, I/O +1..+8, Foreground +2, Starvation to 15 with 4x quantum |
| 8 | Decay | -1 per quantum until Priority == BasePriority; only at quantum end |
| 9 | RT threads | No boost, no decay, Priority == BasePriority always |
| 10 | AutoBoost | Win 8+; detects lock chains, boosts holder to waiter's priority |
| 11 | KPRIORITY_BOOST | 22 source constants in wdm.h; IoCompleteRequest passes increment |
| 12 | Full level table | 32 rows mapping level to symbolic class+offset combos |
| 13 | Job scheduling class | 0–9 scales quantum; 30 ms units workstation, 60 ms server |
| 14 | Decay walk | KiQuantumEnd: if Saturation==0 && Priority>Base → Priority-- |
| 15 | Boost lifecycle | Signal → KiUnwaitThread (Priority=max(Base+Boost,Current)) → decay |
| 16 | Keyboard boost | +6 → 6 quanta to decay → ~200 ms responsiveness window |
| 17 | Win32PrioritySeparation | Bits 0–5: quantum length, variable/fixed, boost off/+1/+2 |
| 18 | THREAD_MODE_BACKGROUND | CPU pri=4, IoPriorityVeryLow=1, MemoryPriorityVeryLow |
| 19 | SeIncreaseBasePriority | Required for REALTIME class; silent cap to HIGH without it |
| 20 | Detection | RT abuse, saturation hunting, AutoBoost side-channel, privilege audit |
| 21 | PerfMon trick | Thread\Priority Current = live boosted value from user mode |
| 22 | MMCSS | AvSetMmThreadCharacteristics — prefer over raw REALTIME class |
| 23 | Priority inheritance | Windows has none for Mutant; AutoBoost is the substitute |
| 24 | Zero-page thread | Level 0, MmZeroPageThread, one per LP, preempted by anything |

![Boost Lifecycle](assets/Lesson-04-boost-lifecycle.svg)

![Detection & Pitfalls](assets/Lesson-04-detection-pitfalls.svg)
