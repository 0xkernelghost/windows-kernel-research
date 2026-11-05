# Lesson 06 — Quantum, Boost, BalanceSetManager

> **Goal**: understand the time slice (quantum), how it varies on workstation vs server, all boost rules in detail, and starvation avoidance.

---

## Quantum

![Quantum, Boost & BalanceSetManager Overview](assets/Lesson-06-quantum-boost-overview.svg)

A quantum is the maximum CPU time a thread runs before the scheduler considers preemption. Measured in clock ticks (typically 15.6 ms on Win client).

---

## Workstation vs Server Defaults

- **Workstation (Windows 10/11 client)**: short, variable quantum favoring foreground responsiveness. Quantum = 2 clock ticks (~30 ms) by default; foreground gets 6 ticks (~94 ms) — but can be configured.
- **Server**: long, fixed quantum favoring throughput. Quantum = 12 clock ticks (~187 ms).
- **Configure**: `HKLM\SYSTEM\CCS\Control\PriorityControl\Win32PrioritySeparation` (`REG_DWORD`).

---

## Quantum Decrement

Each clock tick (HAL fires `KeUpdateRunTime`):

- `KTHREAD.Quantum` decrements by **3**.
- When `Quantum <= 0`: `KiQuantumEnd` runs.

`KiQuantumEnd`:

- If higher-priority thread ready → context switch.
- Else: refill quantum, keep running.
- For RT threads (≥ 16): **no quantum exhaustion preemption** — they run until they block voluntarily.

The "decrement by 3" is the scheduler's accounting trick to charge partial ticks. The full quantum value is `3 × <clock ticks the thread is allowed>`, and the clock-tick ISR debits **3** if the thread was running on this CPU for the entire interval and **1** if it only ran briefly (because a DPC or higher-priority thread stole most of the tick). This is also how a thread that wakes up just before a tick boundary isn't unfairly charged a full quantum. The base quantum value comes from the `PsPrioritySeparation` global, indexed by the registry `Win32PrioritySeparation` value's Short/Long, Fixed/Variable, and Disabled/Enabled boost bits.

---

## KiQuantumEnd in Detail

At quantum end, the scheduler asks two questions: (1) was this thread boosted? If yes, drop `Priority` by 1 (toward `BasePriority`), unless `Saturation != 0`. (2) Is there a same-or-higher priority thread on this CPU's ready list? If yes, switch. If the answer to both is no, the running thread keeps the CPU and is given a fresh quantum.

---

## Boost — Full Rules

### Wait Completion Boosts

When a thread waits for a dispatcher object and the wait completes, the kernel boosts the thread's priority temporarily. Boost amount depends on object type:

| Object Type | Boost |
|---|---|
| Mutex | +1 |
| Event | +1 |
| Semaphore | +1 |
| Timer | +0 |
| I/O completion (fs) | +1 |
| Network / video | +2 |
| Mouse / keyboard | +6 |
| Audio | +8 |

### Foreground Boost

If `Win32PrioritySeparation` includes "variable quantum, boost foreground":

- Threads in the foreground process get **+2** to their priority.
- Foreground = process owning the focused window (or last-focused desktop).

### GUI Thread Boost

Threads that own windows of the foreground process get an additional **+2** in some configs.

### Scheduler-Class Boost (Vista+)

Per-job scheduling class via `JobObjectGroupInformationEx` — affects how long a quantum lasts for processes in the job.

### Decay

After boost, priority decays by **1 per quantum** until back to `BasePriority`. Boost **cannot** push priority into RT range (≥ 16).

---

## Starvation Avoidance — BalanceSetManager

A kernel thread `nt!KeBalanceSetManager` runs ~once per second. It scans:

1. **Threads with `State = Ready` for ≥ 4 seconds** → boost priority to 15, give 4× quantum, run once.
2. **Working sets** that are oversubscribed → trim.
3. **Stack sizes** → swap idle threads' kernel stacks to disk.

---

## KiQuantumEnd Interplay

Even with boost, RT threads can starve dynamic-priority threads forever if not careful. BalanceSetManager boost respects RT — does **NOT** preempt them.

---

## AutoBoost (Win 8+)

If thread A holds a lock and thread B (higher priority) waits for it:

1. Kernel records that B is waiting on A's lock.
2. A's priority is boosted to at least B's priority temporarily.
3. When A releases, boost drains.

Implemented for Critical Sections, SRW Locks, and Resources. Mitigates priority inversion without explicit programming.

---

## Inspecting

```
0: kd> dt nt!_KTHREAD <addr> Quantum Priority BasePriority
   +0x098 Quantum          : 0x18 ''
   +0x186 Priority         : 0xa ''
   +0x187 BasePriority     : 0x8 ''
0: kd> !ready
Processor 0: Ready Threads at priority 8
   THREAD ...
```

PerfMon: `Process\Priority Base`, `Thread\Priority Current`.

---

## Practical Effects

1. **Game running at NORMAL in foreground**: boost makes it more responsive than equal-priority background tasks.
2. **Audio thread with high I/O boost**: rarely starves even on busy CPU.
3. **Background backup thread** can be set to `THREAD_MODE_BACKGROUND_BEGIN` → priority 4 + I/O priority 1 → minimal interference.

---

## Code in Practice — `boost.cpp`

`SetThreadPriorityBoost(hThread, FALSE)` enables boost (the parameter is `DisablePriorityBoost`); passing `TRUE` opts the thread out of all wait-completion and foreground boosts. The snippet enables and disables boost, then queries the live state with `GetThreadPriorityBoost` and also reads the CPU count via `NtQuerySystemInformation(SystemBasicInformation)` to confirm how many ready queues the scheduler is juggling.

```cpp
// cl /W4 /EHsc boost.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

typedef struct {
    ULONG Reserved;
    ULONG TimerResolution;
    ULONG PageSize;
    ULONG NumberOfPhysicalPages;
    ULONG LowestPhysicalPageNumber;
    ULONG HighestPhysicalPageNumber;
    ULONG AllocationGranularity;
    ULONG_PTR MinimumUserModeAddress;
    ULONG_PTR MaximumUserModeAddress;
    ULONG_PTR ActiveProcessorsAffinityMask;
    CCHAR    NumberOfProcessors;
} SYSTEM_BASIC_INFORMATION_T;

extern "C" NTSTATUS NTAPI NtQuerySystemInformation(ULONG, PVOID, ULONG, PULONG);

int main(void) {
    HANDLE me = GetCurrentThread();
    BOOL state = TRUE;

    GetThreadPriorityBoost(me, &state);
    printf("initial DisableBoost=%d\n", state);

    SetThreadPriorityBoost(me, TRUE);     // disable boost
    GetThreadPriorityBoost(me, &state);
    printf("after disable: DisableBoost=%d\n", state);

    SetThreadPriorityBoost(me, FALSE);    // re-enable boost
    GetThreadPriorityBoost(me, &state);
    printf("after enable:  DisableBoost=%d\n", state);

    SYSTEM_BASIC_INFORMATION_T sbi = {0};
    ULONG ret = 0;
    NTSTATUS st = NtQuerySystemInformation(0 /*SystemBasicInformation*/,
                                           &sbi, sizeof(sbi), &ret);
    if (st == 0) {
        printf("LPs=%d  Page=%lu  TimerRes(100ns)=%lu  ActiveMask=0x%llx\n",
               (int)sbi.NumberOfProcessors, sbi.PageSize,
               sbi.TimerResolution,
               (unsigned long long)sbi.ActiveProcessorsAffinityMask);
    }
    return 0;
}
```

Two things worth observing. First, on a thread with boost disabled, after a `WaitForSingleObject` on an event the `_KTHREAD.Priority` field never deviates from `BasePriority` — confirmed with `dt nt!_KTHREAD <addr> Priority BasePriority` in a kernel debugger or via `!thread`. Second, `TimerResolution` is reported in units of 100 ns; the default is **156250** (= 15.625 ms), and any process that called `timeBeginPeriod(1)` drops this system-wide to ~10000 (= 1 ms), which directly shortens every quantum since quanta are measured in clock ticks.

---

## Quantum Bookkeeping in Detail

Every clock tick (default 15.625 ms on workstation, 10 ms on server) the timer ISR fires and one of its terminal calls is `nt!KeUpdateRunTime`. That function:

1. Increments `KPRCB.InterruptCount`.
2. Charges the current thread's `KTHREAD.CycleTime` and `UserTime`/`KernelTime`.
3. Decrements `KTHREAD.Quantum` by **3** if the thread ran the entire interval; by **1** if a DPC or higher-priority interrupt stole most of the slice.
4. If `Quantum <= 0`, schedules a software interrupt at `DISPATCH_LEVEL`, which on dispatch lands in `nt!KiQuantumEnd`.

The "3 per full tick, 1 per partial tick" accounting is what makes quantum a unit of **useful CPU time**, not wall time. A thread that gets preempted by 14 ms of DPCs per tick effectively burns one debit unit, allowing it nearly three times the wall clock to consume its quantum. This is why CPU-bound threads finish their quanta predictably while I/O-laden ones can run for surprisingly long without quantum exhaustion.

---

## Win32PrioritySeparation Bit Table

The base quantum value depends on the registry-controlled `PsPrioritySeparation` global, which is itself indexed by the six-bit `Win32PrioritySeparation` value:

```
bit 0-1: Quantum length         0=Short  1=Long    2=OS-default
bit 2-3: Quantum variability    0=Variable 1=Fixed 2=OS-default
bit 4-5: Foreground boost       0=Disabled 1=+1   2=+2  3=Reserved
```

| Profile | Win32PrioritySep | Default Quantum (NORMAL/FG) | Boost |
|---|---|---|---|
| Workstation, "Programs" | `0x26` | 6 / 18 (Variable, Short) | +2 |
| Workstation, "Background services" | `0x18` | 36 / 36 (Fixed, Long) | 0 |
| Server, default | `0x18` | 36 / 36 (Fixed, Long) | 0 |

The "Programs" profile uses three discrete quantum tiers: priority class IDLE/BELOW_NORMAL get 6 units, NORMAL/ABOVE_NORMAL get 12, HIGH/REALTIME get 18. The "Background services" profile uses a flat 36 for every class, eliminating both the dynamic quantum scaling and foreground boost. The unit is 1/3 of a clock tick, so on workstation 6 units = 2 ticks ≈ 31 ms; on server 36 units = 12 ticks ≈ 187 ms.

---

## KiQuantumEnd Full Pseudocode

```
KiQuantumEnd(KTHREAD* t):
    // (1) Decay boost
    if (t->Saturation == 0 &&
        t->Priority > t->BasePriority &&
        t->BasePriority < LOW_REALTIME_PRIORITY) {
        t->Priority = max(t->Priority - 1, t->BasePriority);
    }

    // (2) Look for a higher-or-equal priority thread on this LP
    KPRIORITY top = KiPrcb->ReadyListReady;
    if (top == 0) goto refill_and_continue;   // nothing else ready
    KPRIORITY hi = BitScanReverse(top);
    if (hi < t->Priority) goto refill_and_continue;

    // (3) Preempt: re-queue current, switch in head of hi-priority list
    KTHREAD* next = HeadOf(KiPrcb->ReadyListHead[hi]);
    Unlink(next);
    next->State = Standby;
    KiPrcb->NextThread = next;
    t->State = Ready;
    Enqueue(KiPrcb->ReadyListHead[t->Priority], t);
    KiSwapThread();           // ... reaches KiSwapContext eventually

refill_and_continue:
    t->Quantum = PspPriorityToQuantum(t->Priority, IsForeground(t));
    return;                   // current thread keeps the CPU
```

A handful of refinements:

- The `IsForeground(t)` check looks at `_KPROCESS.Flags & PROCESS_FOREGROUND` and the `Win32PrioritySeparation` boost bits to decide whether the refill is the foreground or background value.
- If `t->Saturation != 0`, step 1 is skipped entirely — the thread stays pinned at its saturated priority forever.
- Step 3's preemption only happens at quantum boundaries. A higher-priority thread becoming ready during the quantum can also preempt, but that's via `KiDispatchInterrupt` not `KiQuantumEnd`.

---

## Boost Sources — Full Table

| Source | Boost | Affects |
|---|---|---|
| `EVENT_INCREMENT` | +1 | wake from event |
| `MUTANT_INCREMENT` | +1 | wake from mutex release |
| `SEMAPHORE_INCREMENT` | +1 | wake from semaphore |
| `IO_DISK_INCREMENT` | +1 | disk IRP completion |
| `IO_NETWORK_INCREMENT` | +2 | TCP/UDP IRP completion |
| `IO_PARALLEL_INCREMENT` | +1 | LPT IRP completion |
| `IO_SERIAL_INCREMENT` | +2 | COM IRP completion |
| `IO_KEYBOARD_INCREMENT` | +6 | keyboard interrupt completion |
| `IO_MOUSE_INCREMENT` | +6 | mouse interrupt completion |
| `IO_SOUND_INCREMENT` | +8 | audio buffer completion |
| `IO_VIDEO_INCREMENT` | +1 | video driver completion |
| `IO_CD_ROM_INCREMENT` | +1 | optical-disk completion |
| `IO_MAILSLOT_INCREMENT` | +2 | mailslot |
| `IO_NAMED_PIPE_INCREMENT` | +2 | named-pipe completion |
| `LPC_RELEASE_WAIT_BOOST` | +1 | ALPC wait release |
| `LPC_BOOST` | +2 | ALPC server boost on receive |
| Foreground boost | +1 or +2 | depends on Win32PrioritySeparation |
| GUI thread focus | +2 | thread owns focused window |
| BalanceSetManager starvation | up to 15 | thread ready >= 4 seconds |
| AutoBoost | up to waiter's priority | lock owner has higher-priority waiter |

The boost is additive to `BasePriority`, **not** to current `Priority`:

```
NewPriority = max(CurrentPriority, BasePriority + Boost)
```

This means stacking boosts does not exceed `BasePriority + max_individual_boost`. The dispatcher will not lift `Priority` higher than that — the only way to get above is via BalanceSetManager starvation rescue, which uses its own ceiling of 15.

---

## Foreground Boost Mechanics

The "foreground process" is determined by `Win32k.sys`. When a window becomes the foreground window (`SetForegroundWindow`, `BringWindowToTop`, click), Win32k calls `PsSetForegroundProcess(EPROCESS*)` which sets `EPROCESS.Flags2 & ProcessForeground = TRUE` and clears the bit on the previous foreground process. New threads created in the foreground process inherit a foreground bit at `KTHREAD.Foreground = TRUE`.

At quantum refill time (in `KiQuantumEnd`), the refill value is selected via:

```c
Quantum = (KTHREAD.Foreground) ? PspForegroundQuantum[class]
                                : PspBackgroundQuantum[class];
```

where `class` is one of 0/1/2 mapped from priority class. With the workstation default profile, foreground gets 18 units (6 ticks ≈ 94 ms) and background gets 6 units (2 ticks ≈ 31 ms). That's the "foreground app feels snappy" effect.

The +2 boost on wakes for foreground threads is separate: it is applied in `KiUnwaitThread` when the unwait happens on a thread whose `KTHREAD.Foreground` bit is set. This is what makes a Win32 app's UI thread leap to priority 10 on every input event, decaying back to 8 over the next ~250 ms.

---

## BalanceSetManager — Full Role

![BalanceSetManager, DFSS & Detection](assets/Lesson-06-bsm-dfss-detection.svg)

`nt!KeBalanceSetManagerThread` runs at priority 16 (RT), wakes every ~1 second by waiting on a timer with `WrCpuRateControl` reason. On each wake, it does three things:

1. **Starvation rescue**. Walks `KiProcessListHead` for threads with `State == Ready` and `_KTHREAD.ReadyTransition < (currentTick - 4*60)` (last became ready more than 4 seconds ago). Boosts the priority to 15, gives 4× quantum, sets `KTHREAD.StarvationCount++` so the rescue can be skipped if applied recently.
2. **Working set trim**. Walks `MmProcessList` for processes whose WS exceeds the target; calls `MmTrimWorkingSet` to age out unused pages.
3. **Kernel stack swap**. For threads in `Waiting` state with `WaitTime > some_threshold` and the system under memory pressure, calls `MmOutSwapKernelStack` to swap the kernel stack out. The thread transitions to `Transition` state until something wakes it.

The starvation rescue is most relevant here. After the boost to 15, the thread runs one quantum (4× normal), then `KiQuantumEnd` decays it. The 4-second threshold is not tunable from user mode; the kernel constant is `nt!KiStarvationThreshold = 0xF0` (240 ticks ≈ 3.75 seconds at 15.625 ms/tick).

---

## AutoBoost Mechanics

AutoBoost (Win 8+) addresses priority inversion in user-mode locks. The mechanism:

1. **Lock acquired**. Critical Section / SRW Lock / Resource owner sets `_KTHREAD.LockOwned` and records itself as the owner in the lock's metadata. The wait list is initially empty.
2. **Waiter arrives**. A higher-priority thread tries to acquire and blocks. Before going to `Waiting`, it calls `KeAttachWaitingPriority(ownerThread, waiterPriority)`, which adds an entry to `_KTHREAD.PriorityFloor[]` on the owner.
3. **Owner boost**. The kernel scans all entries in `PriorityFloor[]` and sets `Owner.Priority = max(Owner.Priority, max(PriorityFloor[]))`. The owner now runs at the highest waiting priority.
4. **Owner releases**. The release path walks `PriorityFloor[]`, removes its entry (for itself as a waiter), and recomputes the floor. If empty, drops `Priority` back to `BasePriority`.
5. **Next waiter wakes** with the usual +1 wake boost.

The data structure `PriorityFloor[]` is an array of **8 entries** on the owner thread (`KTHREAD.PriorityFloors`); if more than 8 waiters chain, the AutoBoost effect is capped at the floor of the 8 hottest waiters. In practice this is enough — chains deeper than 8 are exotic.

AutoBoost integrates with `KiAdjustPriorityThread`, the routine that any priority-change goes through. It also handles **transitive boosts**: if owner A is boosted because waiter B is high-priority, and A is itself waiting on owner C's lock, then C also gets boosted to B's priority. Win 11 24H2 extended this chain to keyed events.

---

## Inspecting Boost in Flight

```
0: kd> !thread <ETHREAD>
...
   Priority         15  BasePriority 8  PriorityDecrement 7 ...
                                        ^-- shows how much boost is decaying
0: kd> dt nt!_KTHREAD <addr> Priority BasePriority Saturation \
       Quantum PriorityDecrement Foreground PowerThrottling \
       PriorityFloors
```

`PriorityDecrement` is the running tally of how much priority must still decay. On wake, `Priority = BasePriority + Boost` and `PriorityDecrement = Boost`. Each quantum end decrements both. The thread is fully decayed when `PriorityDecrement == 0`.

`PriorityFloors` is the AutoBoost floor array. Inspect it after `WaitForSingleObject` on a heavily-contended SRW lock to see who is being held up by whom.

---

## Worked Example — Keyboard Input Lifecycle

Trace a single keypress from the I/O completion to the thread running boosted.

1. **Hardware interrupt fires** at the keyboard IRQ. Handler runs at hardware IRQL.
2. `kbdclass!KeyboardClassServiceCallback` **queues a DPC**.
3. **DPC runs** at `DISPATCH_LEVEL`. Calls `IoCompleteRequest(Irp, IO_KEYBOARD_INCREMENT)` where the IRP was issued by `csrss.exe`'s raw-input thread.
4. `IoCompleteRequest` walks the IRP's completion routine chain and finally calls `KeSetEvent(&irp->UserEvent, IO_KEYBOARD_INCREMENT=6, FALSE)`.
5. `KeSetEvent` → `KiSignalThread` for the waiter (csrss raw-input thread).
6. `KiUnwaitThread` computes `NewPriority = max(8 + 6, current) = 14`, sets `Priority = 14`, `PriorityDecrement = 6`, `Quantum` bonus +6 ticks.
7. `KiDeferredReadyThread` parks the thread on `KPRCB.ReadyListHead[14]` on its `IdealProcessor`.
8. `KiDispatchInterrupt` **preempts** the current low-priority thread. The raw-input thread runs.
9. It processes the key, posts a window message via `NtUserPostMessage`, which queues the message on the foreground GUI thread.
10. `NtUserPostMessage` also calls `KeSetEvent(&msgEvent, EVENT_INCREMENT=1)`, waking the GUI thread.
11. The GUI thread is in the foreground process. `KiUnwaitThread` computes `NewPriority = max(8 + 1, 8) = 9`, and the foreground boost adds +2 on top because `KTHREAD.Foreground = TRUE`. Final: **priority 11**.
12. The GUI thread runs at priority 11, processes the message, refreshes the UI.
13. **Six quantum ends later**, the raw-input thread decays back to 8. The GUI thread decays from 11 → 10 → 9 → 8 over three quanta.

That ~200 ms boost window is why keyboard latency feels stable even on a loaded system: from interrupt to UI repaint, the priority field stays well above background work.

---

## Pitfalls

1. **Foreground boost depends on Win32PrioritySeparation**. If the system is configured for server-style "Background services", foreground boost is disabled. Many MMO games and music apps mis-tune this and complain about input lag — the fix is `Win32PrioritySeparation = 0x26`.
2. **BalanceSetManager rescue is rare in practice**. The 4-second threshold means a thread must be starved for nearly four seconds before rescue kicks in. By then user experience is already degraded. Don't rely on it; design priorities so starvation never approaches that threshold.
3. **AutoBoost doesn't cover all locks**. Critical sections, SRW locks, ERESOURCEs, and (in Win 11 24H2) keyed events are covered. **Mutexes (Mutant) are not** — they use the old +1 wake boost only. If you have a high-priority thread waiting on a mutex held by a low-priority thread, you have inversion that AutoBoost won't fix.
4. **Quantum stretching via I/O**. A CPU-bound thread can effectively avoid quantum exhaustion by intersperse-issuing I/O — the I/O completion debits only 1 unit instead of 3. Pathological case: a thread issuing async reads of tiny buffers can run nearly indefinitely without quantum-end preemption. Real workloads don't do this, but it has been used as an anti-detection trick.
5. **`SetThreadPriorityBoost(TRUE)` is rarely the right answer**. Disabling boost on a worker thread means it permanently runs at base priority — fine for batch work but disastrous for responsive workers. Most apps should leave boost enabled.
6. **EcoQoS overrides scheduling decisions**. A thread marked `THREAD_POWER_THROTTLING_EXECUTION_SPEED` may be scheduled on E-cores even with high priority. This is intentional (battery savings) but surprising; check `_KTHREAD.PowerThrottling` if a high-priority thread appears slow.
7. **Quantum value reads in user mode are unreliable**. `Thread\Priority Current` in PerfMon is accurate; `_KTHREAD.Quantum` is not exposed. Don't try to time-slice algorithms by quantum.

---

## FAQ

**Q. Can I see if a thread is currently boosted?**
Yes via `_KTHREAD.PriorityDecrement` in WinDbg or `Thread\Priority Current` in PerfMon. The decrement value tells you how much boost has yet to decay; the current priority tells you the live value.

**Q. Does `Sleep(0)` consume a quantum?**
`Sleep(0)` is `SwitchToThread`-like: it yields to any thread at >= current priority on this LP, returning immediately if none. The kernel does not charge a full quantum for `Sleep(0)`; the thread simply re-enters the run queue. `Sleep(n>0)` charges the partial-tick rate (1 unit).

**Q. How is quantum charged when a thread is preempted?**
At preemption, the remaining quantum is preserved on `_KTHREAD.Quantum`. When the thread resumes, it continues from where it left off. Quantum reset only happens at `KiQuantumEnd` (full exhaustion).

**Q. Why does my batch processor never get foreground boost?**
The foreground boost requires the process owning the active window. A batch processor with no UI is by definition background. To force foreground behaviour, use `SetForegroundWindow` on any window owned by the process — but this is generally a misuse.

**Q. Does Hyper-Threading affect boost or quantum?**
Indirectly. Boost values are unchanged, but `KiSelectIdealProcessor` prefers to put boosted threads on non-SMT-sibling cores when possible. Quantum is per-thread; SMT siblings each have their own.

**Q. What is the relationship between quantum and tick rate?**
The tick rate determines how often `KiUpdateRunTime` fires. A multimedia app calling `timeBeginPeriod(1)` raises the rate from 64 Hz to 1000 Hz, making each "tick" 1 ms. Quanta still consume the same number of 3-unit debits, so a 6-unit quantum at 64 Hz lasts ~31 ms; at 1000 Hz it lasts ~2 ms — the effective quantum length scales inversely with tick rate. This is why audio apps and games sometimes feel laggier when they raise the timer res: they preempt themselves faster.

---

## Code in Practice — Variant B (`boost_decay.cpp`)

To watch decay in flight, alternate between waking a thread (giving it boost) and watching `Priority Current` decay over time. The snippet below creates a thread, has it wait on an event with a high-boost source (use an alertable wait with APC since user code can't easily trigger keyboard-level boost), wakes it once, then polls priority every 30 ms (roughly one quantum on workstation) to see the decay walk.

```cpp
// cl /W4 /EHsc /O2 boost_decay.cpp ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

extern "C" NTSTATUS NTAPI NtQueryInformationThread(HANDLE, ULONG, PVOID, ULONG, PULONG);

typedef struct {
    NTSTATUS ExitStatus;
    PVOID    TebBaseAddress;
    CLIENT_ID ClientId;
    KAFFINITY AffinityMask;
    LONG     Priority;
    LONG     BasePriority;
} THREAD_BASIC_INFORMATION_T;

static HANDLE g_ev;

static DWORD WINAPI Worker(LPVOID) {
    SetThreadAffinityMask(GetCurrentThread(), 1);
    WaitForSingleObject(g_ev, INFINITE);
    // Now boosted. Burn cycles so KiQuantumEnd can decay us.
    volatile ULONGLONG x = 0;
    for (ULONGLONG i = 0; i < 100000000ULL; ++i) x += i;
    return 0;
}

int main(void) {
    g_ev = CreateEventW(NULL, FALSE, FALSE, NULL);
    SetThreadAffinityMask(GetCurrentThread(), 2);  // poll from different LP

    DWORD tid = 0;
    HANDLE h = CreateThread(NULL, 0, Worker, NULL, 0, &tid);
    Sleep(100);                  // let it park on the event

    SetEvent(g_ev);              // wake -> +1 boost, Priority becomes 9
    LARGE_INTEGER f, t0;
    QueryPerformanceFrequency(&f);
    QueryPerformanceCounter(&t0);

    for (int i = 0; i < 25; ++i) {
        THREAD_BASIC_INFORMATION_T tbi = {0};
        NtQueryInformationThread(h, 0 /*ThreadBasicInformation*/,
                                 &tbi, sizeof(tbi), NULL);
        LARGE_INTEGER tn; QueryPerformanceCounter(&tn);
        double ms = (double)(tn.QuadPart - t0.QuadPart) * 1000.0 /
                    (double)f.QuadPart;
        printf("t=%6.1f ms  Priority=%ld  Base=%ld\n",
               ms, tbi.Priority, tbi.BasePriority);
        Sleep(20);
    }

    WaitForSingleObject(h, INFINITE);
    CloseHandle(h); CloseHandle(g_ev);
    return 0;
}
```

You should see `Priority = 9` for the first sample or two and then a transition back to 8 once a quantum has fully elapsed (roughly 30 ms into the run). Crank the event up to a mutex release for the same +1 effect, or wrap into an audio playback ring for the +8 case. The `ThreadBasicInformation` query is the cleanest user-mode way to read the live priority field.

---

## Version Differences

| Version | Feature |
|---|---|
| Win 7 | Original scheduler rewrite; per-LP ready queues; new boost-decay accounting. `WrCpuRateControl` wait reason added for BalanceSetManager |
| Win 8 | AutoBoost introduced for Critical Sections, SRW Locks, ERESOURCEs. `KeBoostPriorityThread` API for drivers |
| Win 8.1 | Foreground boost rules updated to account for Windows Store / Modern UI apps |
| Win 10 1607 | `_KTHREAD.PriorityFloors` size doubled (4 → 8 entries) |
| Win 10 1809 | Foreground boost respects `THREAD_POWER_THROTTLING_STATE` — an EcoQoS thread does not receive foreground boost even when in foreground |
| Win 10 2004 | AutoBoost coverage extended to SRW shared/exclusive paths previously missed |
| Win 11 21H2 | BalanceSetManager scan throttled on hybrid platforms to avoid waking E-cores unnecessarily |
| Win 11 22H2 | `KSCHEDULING_GROUP` integration with quantum refill — group members can share quantum pools |
| Win 11 24H2 | AutoBoost extended to keyed events (the substrate for `WaitOnAddress` and contended critical sections). UMS removal eliminates `KiUmsBoost*` codepaths |

---

## Detection / Red-Team / Blue-Team

1. **Anomalous AutoBoost chains**. A long-lived thread whose `_KTHREAD.PriorityFloors` is consistently full of high-priority entries suggests heavy lock contention with privileged callers — sometimes a sign of a low-privilege component being held back by privileged work, or of deliberate lock-grab-and-hold patterns by malware to slow scanners.
2. **Quantum-stretch detection**. A thread that consistently runs for several wall-clock seconds without a quantum-end preemption (visible via the absence of `Microsoft-Windows-Kernel-Scheduler/Analytic` event 36 entries) is doing partial-tick accounting — likely interleaving I/O to dodge full debits. This can be benign (event-driven server) or malicious (sandbox-evasion CPU pacing).
3. **`timeBeginPeriod` abuse**. Calling `timeBeginPeriod(1)` system-wide raises the tick rate, shortening quanta. Some malware uses this to make analysis tools (which often assume default tick rate) miscalculate timing. Detection: ETW `Microsoft-Windows-Kernel-Power` event 53 (timer-resolution change).
4. **Boost manipulation as a covert channel**. A thread observing its own `Priority Current` from PerfMon and a cooperating thread that signals events at specific cadences can communicate via the boost rate — slow and bandwidth-limited but obscure. Mostly academic.

---

## DFSS — Dynamic Fair Share Scheduling

Server SKUs default to DFSS (Dynamic Fair Share Scheduling), enabled via `nt!KiSchedulerType = KiSchedulerTypeDfss`. The mechanism:

1. Each session (terminal-services session) has a `KSCHEDULING_GROUP` bucket.
2. Each bucket accumulates a CPU-cycle balance.
3. At quantum end, instead of refilling based on priority class, the kernel checks whether the thread's group has exceeded its fair share. If yes, the thread is parked in `Waiting` with `WaitReason = WrCpuRateControl` until the group's balance refills.
4. Replenishment happens at the rate of the LP's clock — fair share = (LP cycles per second / number of groups).

DFSS prevents a runaway session from monopolizing CPU on a multi-tenant box. Workstation SKUs default to the older priority-only scheduler (`KiSchedulerTypeStandard`), which is what the bulk of this lesson covers. To check at runtime: read `MultiSessionFairShareScheduling` via `NtQuerySystemInformation(SystemCpuQuotaInformation)`.

The interaction with quantum: a DFSS-throttled thread sees its remaining quantum **frozen** while parked. When the group's balance refills, the thread becomes `Ready` again with the same `Quantum` value it had at park time. Quantum decay and boost decay are independent of DFSS — they apply normally during the thread's actual run time.

---

## Practical Knobs Summary

| Knob | Effect | When to Use |
|---|---|---|
| `SetThreadPriority(h, ABOVE_NORMAL)` | +1 to base | rare; foreground GUI tweaks |
| `SetThreadPriority(h, TIME_CRITICAL)` | saturate at 15 | tight latency loops |
| `SetThreadPriorityBoost(h, TRUE)` | disable boost | predictable, benchmark-stable threads |
| `SetThreadPriorityBoost(h, FALSE)` | enable boost (default) | normal case |
| `SetProcessPriorityBoost(p, TRUE)` | disable boost for all process threads | rare |
| `AvSetMmThreadCharacteristics(L"Audio")` | MMCSS class assignment | audio/video apps |
| `SetThreadInformation(h, ThreadPowerThrottling, ...)` | EcoQoS | background workers |
| `timeBeginPeriod(1)` | system-wide 1 ms tick | latency-critical, but expensive battery-wise |
| `Win32PrioritySeparation` registry | quantum scaling + foreground boost | system tuning |
| `Job\SchedulingClass` | quantum class for job processes | container/silo isolation |

---

## Quantum Interaction with `Sleep(0)`

`Sleep(0)` is a special case: it yields the remaining quantum only if a same-priority thread is ready on the LP. The implementation calls `NtYieldExecution` → `KiYieldProcessor`, which returns immediately if `KPRCB.ReadyListHead[currentPriority]` is empty. If non-empty, the head is dispatched and the caller is re-queued at the tail of its priority list — round-robin behaviour. This is the canonical "back off and let another thread run" hint.

Contrast with `SwitchToThread`: nearly identical mechanism but checks all priorities >= current rather than only same-priority. `Sleep(1)` is yet different — it requests a 1 ms timer wait, which on default tick rate rounds up to ~15.6 ms; the thread parks in `WrDelayExecution` and loses the rest of its quantum to a real wait.

---

## Bonus — WinDbg Commands

```
dt nt!_KTHREAD <addr> Quantum Priority BasePriority PriorityDecrement
                                        ; quantum and boost state
dt nt!_KTHREAD <addr> Saturation Foreground PowerThrottling PriorityFloors
                                        ; AutoBoost floors + scheduling hints
!ready                                  ; per-LP ready queues
!thread <ETHREAD>                       ; full thread dump (includes PriorityDecrement)
!running                                ; currently running threads per CPU
dt nt!_KPROCESS <addr> Flags            ; ProcessForeground bit check
!process 0 4                            ; all processes with thread scheduling info
.thread <ETHREAD>                       ; set implicit thread context
dt nt!_KSCHEDULING_GROUP <addr>         ; DFSS group info (server)
dp nt!PsPrioritySeparation              ; current Win32PrioritySeparation value
dp nt!KiStarvationThreshold             ; BalanceSetManager ready-threshold (0xF0)
dp nt!KiSchedulerType                   ; 0=Standard, 1=DFSS
```

---

## Bonus — Quick Revision Summary

| Concept | Key Point |
|---|---|
| Quantum | Max CPU time before preemption; measured in 1/3-tick units |
| Workstation default | Short, variable, foreground-boosted (6/18 units, `0x26`) |
| Server default | Long, fixed, no foreground boost (36 units, `0x18`) |
| Quantum decrement | 3 per full tick, 1 per partial tick (`KeUpdateRunTime`) |
| `KiQuantumEnd` | Decay boost → check ready list → preempt or refill |
| Wait completion boost | Object-type-dependent: +0 (timer) to +8 (audio) |
| Foreground boost | +2 priority + 3× quantum for foreground threads |
| GUI thread boost | +2 additional for window-owning foreground threads |
| Decay | -1 per quantum until `BasePriority` reached |
| BalanceSetManager | Starvation rescue (boost to 15, 4× quantum after 4 s ready) |
| BalanceSetManager WS trim | Trims working sets of oversubscribed processes |
| BalanceSetManager stack swap | Swaps kernel stacks of long-waiting threads |
| AutoBoost | Lock owner boosted to highest waiter's priority; transitive; 8-entry floor |
| `PriorityDecrement` | Running tally of remaining boost decay |
| `PriorityFloors[8]` | AutoBoost floor array on owner thread |
| Boost formula | `NewPriority = max(CurrentPriority, BasePriority + Boost)` |
| `PsSetForegroundProcess` | Win32k sets/clears `ProcessForeground` flag on focus change |
| `KiStarvationThreshold` | `0xF0` = 240 ticks ≈ 3.75 s; not user-tunable |
| DFSS | Server-only; per-session CPU-cycle fairness via `KSCHEDULING_GROUP` |
| `WrCpuRateControl` | Wait reason for DFSS-throttled and BSM-scanned threads |
| `Win32PrioritySeparation` | 6-bit: quantum length + variability + foreground boost |
| `Sleep(0)` | Yields to same-priority thread only; no quantum charge |
| `SwitchToThread` | Yields to >= current priority; returns FALSE if none |
| `Sleep(1)` | Real wait (~15.6 ms); loses remaining quantum |
| `timeBeginPeriod(1)` | Raises tick rate to 1 ms; shortens all quanta proportionally |
| Quantum stretching | Partial-tick I/O debits only 1 unit → can dodge preemption |
| `boost.cpp` | Toggle `SetThreadPriorityBoost`, read `SystemBasicInformation` |
| `boost_decay.cpp` | Observe live priority decay after event wake |
