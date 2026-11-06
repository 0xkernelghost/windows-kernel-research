# Lesson 05 — Context Switch

> **Module 3 — Threads & Scheduling**
> Understand KiSwapContext step by step — register save/restore, CR3 swap on cross-process, FXSAVE/XSAVE, KPCR/KPRCB switching, and the typical cost.

---

## 1. Triggers

A context switch happens when:

1. The current thread **blocks** (`KeWaitForXxx`).
2. **Quantum expires** (`KiQuantumEnd`).
3. **Higher-priority thread becomes ready** (preemption).
4. **DPC drained** at quantum end.
5. Thread **terminates**.
6. **Affinity change**.

The function `nt!KiSwapContext` (or `nt!SwapContext` in older Windows) does the heavy lift.

![Context Switch — KiSwapContext (x64)](assets/Lesson-05-context-switch.svg)

---

## 2. Before KiSwapContext — Policy Work

Before `KiSwapContext` is even invoked, two higher-level routines do the policy work.

**KiSelectNextThread** (called from `KiSwapThread`, `KiQuantumEnd`, and the wake path) walks the current CPU's `KPRCB.ReadyListHead[31..0]` from highest priority down and returns the head of the first non-empty list, biasing toward the thread's `IdealProcessor` and SMT-sibling cores in some configurations.

**KiSwapThread** then assigns the chosen thread to `KPRCB.NextThread`, sets the outgoing thread's `State = Ready` (or `Waiting`/`Terminated` as appropriate), and finally jumps into `KiSwapContext`. The reverse path on entry runs `KiQueueReadyThread` to re-park the outgoing thread on the right per-CPU ready list — except for `Waiting`/`Terminated` exits, which don't re-queue.

---

## 3. KiSwapContext — Mechanics Only

`KiSwapContext` itself only handles the mechanics of the register/stack/CR3 swap; it does **not** touch ready queues, priorities, or boost. By the time it runs, the dispatcher lock has been released (since modern Windows uses per-CPU ready queues and per-thread spinlocks instead of a single global dispatcher lock — that was the big scheduler rewrite in Windows 7).

---

## 4. Steps (x64)

```asm
SwapContext:
    cli                                  ; IF=0 (no interrupts during switch)
    
    ; save nonvolatile regs of OUTGOING thread on its kernel stack:
    push rbx, rbp, r12, r13, r14, r15
    sub  rsp, ROUND_FOR_FXSAVE
    fxsave [rsp]                         ; save x87/MMX/SSE state
    ; (or xsave [rsp] for AVX/AVX-512/AMX)
    
    ; save outgoing kernel RSP into outgoing KTHREAD:
    mov [rax + KTHREAD.KernelStack], rsp ; rax = outgoing thread
    
    ; load incoming kernel RSP:
    mov rsp, [rcx + KTHREAD.KernelStack] ; rcx = incoming thread
    
    ; if cross-process, switch CR3:
    cmp [rax + KTHREAD.Process], [rcx + KTHREAD.Process]
    je  same_proc
    mov rax, [rcx + KTHREAD.Process]
    mov rax, [rax + KPROCESS.DirectoryTableBase]
    mov cr3, rax                         ; flushes most TLB entries (PCID mitigates)
same_proc:
    
    ; load incoming FPU state:
    fxrstor [rsp]
    add rsp, ROUND_FOR_FXSAVE
    pop r15, r14, r13, r12, rbp, rbx
    
    sti                                  ; IF=1
    ret                                  ; returns to caller of incoming thread
```

---

## 5. Volatile vs Nonvolatile Registers

The Windows x64 ABI defines:

- **Nonvolatile (callee-saves):** RBX, RBP, RDI, RSI, R12–R15, XMM6–XMM15. Saved/restored across function calls.
- **Volatile:** RAX, RCX, RDX, R8–R11, XMM0–XMM5. May be clobbered.

`SwapContext` only needs to save nonvolatile regs — volatiles are already presumed dead when control transferred from the caller.

---

## 6. CR3 (Page Directory) Swap

If incoming thread is in a different process, switch CR3 → switches the entire VAS. Most TLB entries flush unless **PCID** (Process Context Identifier) is enabled, in which case TLB entries are tagged and selectively reused.

`INVPCID` instruction does selective per-PCID flushes.

---

## 7. FXSAVE / XSAVE

For floating-point and vector state:

- **FXSAVE** saves x87, MMX, SSE (~512 bytes).
- **XSAVE** (with XCR0 bits set) saves AVX, AVX-512, MPX, AMX, etc. (up to ~10 KB with AMX).

Modern Windows uses **lazy FPU restore** in some configs — defers XRSTOR until first FPU instruction (saves cycles when no FPU used).

---

## 8. KPCR / KPRCB

Per-CPU `KPCR` (Processor Control Region) and embedded `KPRCB` (Processor Control Block) hold:

- `CurrentThread`, `NextThread`, `IdleThread`.
- `ReadyListHead[32]` — one queue per priority.
- `DpcQueue` — pending DPCs.
- `IpiFrozen`, `BugCheckCount`.
- Affinity mask, scheduling stats.

Accessed via `gs:[0]` in kernel mode.

---

## 9. Cost of a Context Switch

| Component | Cost |
|-----------|------|
| Save/restore ~16 nonvolatile regs | Tens of cycles |
| FXSAVE/XSAVE/XRSTOR | Hundreds (depends on enabled state size) |
| CR3 swap + TLB flush | Few hundreds (with PCID); thousands without |
| Cache pollution (L1/L2/LLC) | Variable, often the dominant cost |
| Branch predictor flush (with mitigations like IBPB) | Hundreds |

**Typical cost: 1–5 µs.** Measured via `KeQueryPerformanceCounter` in benchmarks.

---

## 10. How to Measure

```
0: kd> !running -i
0: kd> dx -g @$cursession.Processes.Where(p => p.Name == "notepad.exe")
0: kd> dx -g @$cursession.Devices
```

PerfMon counter: `System\Context Switches/sec`. Sysinternals Process Explorer: per-thread CPU + cycles columns.

---

## 11. Implications

- **Heavy context-switching = poor cache locality.** Affinity helps (pin worker threads to a CPU).
- **Real-time threads minimize context switches** (locks held briefly, no I/O in critical sections).
- **For high-throughput servers:** minimize the # of threads (use IOCP + threadpool, not 1 thread per connection).

---

## 12. ARM64

Similar idea but different mechanism:

- Saves **x19–x30** (callee-saves), **q8–q15**.
- `MSR_TPIDR_EL1` or `TPIDR_EL2` for KPCR equivalent.
- **TTBR0/1** for kernel/user page table base.

---

## 13. Code — ctxsw_bench.cpp

To measure a context-switch upper bound, ping-pong two threads on two events. Thread A signals event-B and waits on event-A; thread B does the symmetric thing. Each ping-pong involves two `SetEvent` + `WaitForSingleObject` pairs, which between them force two thread state transitions through the scheduler. We pin both threads to a single LP so the cost reflects context switching, not cache migration.

```cpp
// cl /W4 /EHsc /O2 ctxsw_bench.cpp
#include <windows.h>
#include <stdio.h>
#include <stdint.h>

#define ITERS 200000

static HANDLE evA, evB;

static DWORD WINAPI Pong(LPVOID) {
    SetThreadAffinityMask(GetCurrentThread(), 1);
    for (int i = 0; i < ITERS; ++i) {
        WaitForSingleObject(evB, INFINITE);
        SetEvent(evA);
    }
    return 0;
}

int main(void) {
    evA = CreateEventW(NULL, FALSE, FALSE, NULL);
    evB = CreateEventW(NULL, FALSE, FALSE, NULL);
    SetThreadAffinityMask(GetCurrentThread(), 1);

    HANDLE h = CreateThread(NULL, 0, Pong, NULL, 0, NULL);
    Sleep(50); // let it park on evB

    LARGE_INTEGER f, t0, t1;
    QueryPerformanceFrequency(&f);
    QueryPerformanceCounter(&t0);
    for (int i = 0; i < ITERS; ++i) {
        SetEvent(evB);
        WaitForSingleObject(evA, INFINITE);
    }
    QueryPerformanceCounter(&t1);
    WaitForSingleObject(h, INFINITE);

    double secs = (double)(t1.QuadPart - t0.QuadPart) / (double)f.QuadPart;
    double ns_per_switch = secs * 1e9 / (2.0 * ITERS);
    printf("iters=%d  total=%.3fs  ~%.0f ns per context switch\n",
           ITERS, secs, ns_per_switch);
    CloseHandle(h); CloseHandle(evA); CloseHandle(evB);
    return 0;
}
```

**Expected:** 1500–5000 ns/switch on modern client x64 silicon. The number includes the wait-completion boost (+1 for Event), `KiUnwaitThread`, dispatch onto LP0, the full register/FXSAVE save-restore, and the kernel transition back through `KiSystemServiceExit`. Compare with a CPU pair that crosses NUMA nodes by changing the affinity mask to `1 | 0x10`: TLB cost stays the same (same process, same CR3) but L1/L2 cache misses dominate.

---

## 14. Full Scheduler Call Graph Around KiSwapContext

`KiSwapContext` is the destination of every voluntary or involuntary context switch on the system. The road to it differs depending on the trigger.

```
+----------------------+      +----------------------+      +---------------------+
| KeWaitForXxxObject   |      | clock-tick ISR       |      | dispatcher IPI / DPC|
| (user/kernel wait)   |      | KiUpdateRunTime      |      | (preempt request)   |
+----------+-----------+      +----------+-----------+      +----------+----------+
           |                             |                             |
           v                             v                             v
+----------------------+      +----------------------+      +---------------------+
| KiCommitThreadWait   |      | KiQuantumEnd         |      | KiDispatchInterrupt |
|  - State = Waiting   |      |  - decay boosted pri |      |  - drain DPC queue  |
|  - link waitblocks   |      |  - decide preempt    |      |  - check NextThread |
+----------+-----------+      +----------+-----------+      +----------+----------+
           |                             |                             |
           +--------------+--------------+-----------------------------+
                          v
                +-------------------+
                | KiSwapThread       |
                |  - pick next       |
                |  - update Standby  |
                |  - jump KiSwapCtx  |
                +---------+----------+
                          v
                +-------------------+
                | KiSelectNextThread |
                |  - scan KPRCB rdy  |
                |  - apply NUMA/IP   |
                +---------+----------+
                          v
                +-------------------+
                | KiSwapContext     |
                |  - save regs/FPU  |
                |  - CR3 swap       |
                |  - load incoming  |
                +-------------------+
```

**Non-obvious flows:**

- **KiUnwaitThread** (wake path) typically does not call `KiSwapContext` itself. Instead it stages the unwaited thread into `DeferredReady`, calls `KiDeferredReadyThread`, and the actual switch happens lazily on the chosen LP via `KiDispatchInterrupt` once that LP returns to a dispatcher-eligible state.
- **KiYieldProcessor** (the kernel-side of `SwitchToThread`) goes through `KiSelectNextThread` but only if it finds an equal-priority ready thread; otherwise it returns immediately without switching.
- **PspExitThread** uses `KiSwapThread` to switch away from the dying thread; it does not re-queue. The outgoing thread's kernel stack is later freed by `PspReaper` after rundown.
- **Thread freeze / `NtSetInformationProcess(ProcessFreezeInformation)`** uses a dedicated `KiFreezeThread` which marks the thread `Waiting` with `WaitReason = WrCpuRateControl`, then forces a context switch.

---

## 15. Step-by-Step on x64 — Annotated

Below is the modern `KiSwapContext` walked through with annotations. The actual assembly is in ntoskrnl.exe, `KiSwapContext` and the helper `KiSwapContext_Helper`.

```asm
; rcx = outgoing KTHREAD (current)
; rdx = incoming KTHREAD (new)
KiSwapContext:
    cli                                  ; IF=0 -- atomic switch window
    sub rsp, SwitchFrameSize             ; reserve room for nonvols + FPU

    ; (1) Save nonvolatile regs of OUTGOING -- the SwitchFrame layout:
    mov [rsp + SwitchFrame.Rbx], rbx
    mov [rsp + SwitchFrame.Rbp], rbp
    mov [rsp + SwitchFrame.Rsi], rsi
    mov [rsp + SwitchFrame.Rdi], rdi
    mov [rsp + SwitchFrame.R12], r12
    mov [rsp + SwitchFrame.R13], r13
    mov [rsp + SwitchFrame.R14], r14
    mov [rsp + SwitchFrame.R15], r15

    ; (2) Save FPU state -- lazy switch first checks ownership:
    mov rax, gs:[KPCR.CurrentPrcb]
    cmp [rax + KPRCB.FpuOwner], rcx       ; this thread owns FPU?
    jne fpu_skip
    fxsave [rsp + SwitchFrame.FpuArea]    ; or xsave with XCR0 mask
    mov dword ptr [rcx + KTHREAD.FpuFlags], FPU_VALID
fpu_skip:

    ; (3) Save outgoing kernel stack pointer to outgoing KTHREAD:
    mov [rcx + KTHREAD.KernelStack], rsp

    ; (4) Load incoming kernel stack pointer:
    mov rsp, [rdx + KTHREAD.KernelStack]

    ; (5) Update KPRCB.CurrentThread <- incoming:
    mov [rax + KPRCB.CurrentThread], rdx

    ; (6) Update GS-base TEB pointer (KiUserSharedData TEB slot):
    mov rbx, [rdx + KTHREAD.Teb]
    mov [rax + KPCR.NtTib.Self], rbx

    ; (7) Cross-process? Swap CR3.
    mov r8,  [rcx + KTHREAD.Process]
    mov r9,  [rdx + KTHREAD.Process]
    cmp r8, r9
    je   same_process
    mov  r9, [r9 + KPROCESS.DirectoryTableBase]
    test cr4, CR4.PCIDE                   ; PCID enabled?
    jz   cr3_no_pcid
    or   r9, [rdx + KTHREAD.Process + KPROCESS.PcidValue]
cr3_no_pcid:
    mov  cr3, r9
same_process:

    ; (8) Update LDT / SS / TR if needed (rare on x64 Win; CS/SS/DS are flat).

    ; (9) If incoming has FPU_VALID and Wow64 mode differs, restore now;
    ;     otherwise leave for the lazy NM trap to fault on first FPU insn.
    test dword ptr [rdx + KTHREAD.FpuFlags], FPU_VALID
    jz   fpu_restore_skip
    fxrstor [rsp + SwitchFrame.FpuArea]
fpu_restore_skip:

    ; (10) Restore incoming nonvolatiles:
    mov rbx, [rsp + SwitchFrame.Rbx]
    mov rbp, [rsp + SwitchFrame.Rbp]
    mov rsi, [rsp + SwitchFrame.Rsi]
    mov rdi, [rsp + SwitchFrame.Rdi]
    mov r12, [rsp + SwitchFrame.R12]
    mov r13, [rsp + SwitchFrame.R13]
    mov r14, [rsp + SwitchFrame.R14]
    mov r15, [rsp + SwitchFrame.R15]
    add rsp, SwitchFrameSize

    sti                                  ; IF=1
    ret                                  ; returns into incoming's caller
```

---

## 16. Lazy FPU Restore Trick

The trap-on-first-FPU-use trick (steps 2 and 9) deserves a note. Rather than always `fxsave`/`fxrstor` 512+ bytes on every switch, the kernel marks `CR0.TS` after the switch. The first FPU instruction in the new thread faults (`#NM`), the kernel handler restores the FPU lazily, then clears `TS`.

Workloads that switch frequently but rarely use FPU win big from this. With AVX-512 and AMX (XSAVE regions of 8–10 KB), the lazy strategy is the difference between **200 ns** and **2 µs** per switch.

---

## 17. Full _KTHREAD Fields Touched Per Switch

For each switch, `KiSwapContext` reads or writes these `_KTHREAD` fields:

| Offset (24H2) | Field | Read/Write |
|---------------|-------|-----------|
| +0x070 | `KernelStack` | W (out) / R (in) |
| +0x180 | `State` | (W earlier by KiSwapThread) |
| +0x1B0 | `Process` | R, both |
| +0x128 | `Teb` | R (in) |
| FPU area | `FpuFlags`, embedded XSAVE region | R/W |
| +0x186 | `Priority` | (R earlier by KiSelectNextThread) |
| +0x05C | `CycleTime` | W (commit elapsed) |

The `CycleTime` write uses `rdtscp` to commit elapsed cycles since the previous `rdtscp` snapshot stored in `KPRCB.CycleTime`. This is what `NtQueryInformationThread(ThreadCycleTime)` and Process Explorer's "Cycles Delta" surface.

---

## 18. KPRCB Layout — Scheduler-Relevant Fields

```
nt!_KPRCB (subset relevant to KiSwapContext / KiSelectNextThread)
   +0x000 MxCsr                : Uint4B
   +0x008 LegacyNumber         : UChar
   +0x080 CurrentThread        : Ptr64 _KTHREAD
   +0x088 NextThread           : Ptr64 _KTHREAD
   +0x090 IdleThread           : Ptr64 _KTHREAD
   +0x0a0 NestingLevel         : Uint4B
   +0x100 PrcbLock             : Uint8B
   +0x180 DpcQueueDepth        : Uint4B
   +0x1c8 DpcListHead          : _LIST_ENTRY
   +0x2f0 InterruptCount       : Uint4B
   +0x540 DispatcherReadyListHead : [32] _LIST_ENTRY  ; aka ReadyListHead
   +0x740 ReadyListReady       : Uint4B               ; bitmap of non-empty queues
   +0x788 IpiFrozen            : Uint4B
   +0x7a0 ParentNode           : Ptr64 _KNODE
   +0x7b8 CpuVendor            : UChar
   +0x8c0 HwClassificationFeedback : Uint4B           ; Intel TD input
   ...
```

`ReadyListHead` is a 32-entry array of `LIST_ENTRY`. `ReadyListReady` is a 32-bit summary bitmap; `KiSelectNextThread` does `BitScanReverse(ReadyListReady)` and dispatches the head of that priority's queue. `NextThread` is the thread that `KiSwapThread` has selected but not yet switched in — **Standby** state on the thread side.

---

## 19. CR3 Swap and PCID

On every cross-process switch, the kernel writes a new value to CR3. Without PCID (Process Context Identifier), `mov cr3` flushes all non-global TLB entries — typically thousands of cycles of cumulative re-walk cost spread over the next many memory accesses. With PCID (`CR4.PCIDE = 1`), TLB entries are tagged with their PCID, and a CR3 write that includes a new PCID preserves the entries for the old PCID for possible reuse.

Windows allocates PCIDs lazily: each `_EPROCESS` records its assigned PCID in `_KPROCESS.PcidValue`, and the scheduler ORs this into the CR3 write. Up to 4096 PCIDs are addressable; Windows uses the lower 12 bits and recycles aggressively. On systems without PCID support (pre-Westmere Intel, old AMD), the flush is unconditional.

The `INVPCID` instruction lets the kernel invalidate specific PCID-tagged entries (e.g., on cross-process TLB shootdowns). It is used in the Meltdown/Spectre mitigation path: when **KPTI** is active, each user-mode-to-kernel-mode transition swaps to a "kernel PCID" via `mov cr3`, then back on return. The cost is real (~50 ns per swap) and is the headline cost of Meltdown mitigations.

---

## 20. Pitfalls

1. **Measuring switch latency naively.** Microbenchmarks that ping-pong two threads on events measure the entire path — wake, dispatch, context switch, kernel return, user setup — not just `KiSwapContext`. The raw switch is ~500–1500 ns; the rest is wake-side bookkeeping. Use ETW: `Microsoft-Windows-Kernel-Scheduler` or `xperf -on Latency` to isolate.

2. **Pinned threads don't have zero-cost wakes.** Pinning two threads to the same LP eliminates cross-LP migration, but they still serialize through the LP's ready queue. For ping-pong workloads, putting them on different LPs is usually faster despite cache loss.

3. **PCID exhaustion.** On boxes with thousands of processes (servers, containers), PCID values cycle and the TLB benefit diminishes. PCID is not a silver bullet — affinity-pinned long-lived processes still beat PCID-tagged migrations.

4. **Lazy FPU is observable.** The first FPU instruction after a switch faults `#NM`. If you profile FPU-heavy workloads with high-frequency switches, that fault path can dominate. Setting `nt!KeFlushCurrentTbImmediately = 0` (registry tweak) is not the answer; lazy save/restore is generally the right default.

5. **SetThreadContext mid-switch races.** If a thread is in Standby (`KPRCB.NextThread`) and another thread calls `SetThreadContext` on it, the change races with the actual switch. The kernel handles this with `KTHREAD.ThreadLock`, but user code that depends on exact context after a `SuspendThread` + `SetThreadContext` sequence on a freshly-created thread should suspend before the thread can ever run.

6. **TR/LDT changes on x64.** The kernel skips most segment-register reloads because x64 user mode is flat. If you're writing a driver that intentionally sets a non-flat LDT (rare), be aware that `KiSwapContext` does not reload LDTR — you must do it manually on the affected thread.

---

## 21. FAQ

**Q. How long does a context switch take, really?**
Three numbers worth knowing on contemporary x64 silicon: ~500 ns for the bare switch (regs + FPU, no CR3, no cache misses), ~1.5 µs end-to-end including wake-side work, ~5–10 µs across NUMA boundaries with cold cache. ARM64 Snapdragon is in the same ballpark, sometimes faster on the bare switch due to wider register file.

**Q. Why is cli/sti used around the switch?**
To prevent interrupt delivery during the moment when `KPRCB.CurrentThread` is being updated. An interrupt that fires mid-switch would see an inconsistent per-CPU state (current thread doesn't match the kernel stack it's running on). Modern Windows actually raises IRQL to `DISPATCH_LEVEL` rather than disabling interrupts globally, but the effect is the same.

**Q. Does SwitchToThread always context-switch?**
No. `SwitchToThread` is a cooperative yield. It calls `KiYieldProcessor`, which scans the current LP's ready list for a thread at >= current priority. If none found, it returns `FALSE` without switching. If found, it swaps. This is why `SwitchToThread` is a useful spin hint but unreliable as a synchronization primitive.

**Q. What happens if both threads are in the same process?**
The CR3 write is skipped (step 7 in the assembly above). All other steps still run — regs, FPU, stack pointer, `KPRCB.CurrentThread`. TLB is preserved entirely; this is the cheapest possible switch and the reason same-process thread pools beat cross-process IPC for tight workloads.

**Q. Is FXSAVE/XSAVE the most expensive part?**
On modern silicon with AVX-512 enabled, yes. A full XSAVE/XRSTOR pair with the full state mask is ~150–300 ns. With AMX (Sapphire Rapids), it's ~1 µs. The kernel partitions state into "compact" via `XSAVEC` to skip unused regions.

**Q. How do mitigations (Meltdown/Spectre/MDS) affect this?**
Each adds work to either the switch path or the kernel-entry path. Meltdown KPTI adds a CR3 swap on every syscall (~50 ns each). Spectre v2 (IBPB on context switch to untrusted processes) adds a few hundred nanoseconds. MDS clears CPU buffers on kernel exit. Cumulatively, a switch on a fully-mitigated box is roughly **2x slower** than on an unmitigated one.

---

## 22. Code — ctxsw_cross.cpp (Cross-Process Variant B)

The first snippet pinged two threads in one process. To measure the **cross-process cost** (CR3 swap + cache cold), use named events and a shared section. The launcher runs one copy as parent and spawns a child with `argv[1] = "child"`.

```cpp
// cl /W4 /EHsc /O2 ctxsw_cross.cpp
#include <windows.h>
#include <stdio.h>
#include <string.h>

#define ITERS 100000

int main(int argc, char** argv) {
    HANDLE evA = CreateEventW(NULL, FALSE, FALSE, L"Local\\ctxA");
    HANDLE evB = CreateEventW(NULL, FALSE, FALSE, L"Local\\ctxB");
    SetThreadAffinityMask(GetCurrentThread(), 1);

    if (argc > 1 && strcmp(argv[1], "child") == 0) {
        for (int i = 0; i < ITERS; ++i) {
            WaitForSingleObject(evA, INFINITE);
            SetEvent(evB);
        }
        return 0;
    }

    STARTUPINFOW si = { sizeof(si) };
    PROCESS_INFORMATION pi = {0};
    WCHAR cmd[MAX_PATH];
    GetModuleFileNameW(NULL, cmd, MAX_PATH);
    WCHAR cmdLine[MAX_PATH + 16];
    swprintf_s(cmdLine, L"\"%s\" child", cmd);
    if (!CreateProcessW(cmd, cmdLine, NULL, NULL, FALSE, 0, NULL, NULL,
                        &si, &pi)) {
        printf("CreateProcess=%lu\n", GetLastError()); return 1;
    }

    LARGE_INTEGER f, t0, t1;
    QueryPerformanceFrequency(&f);
    Sleep(100);
    QueryPerformanceCounter(&t0);
    for (int i = 0; i < ITERS; ++i) {
        SetEvent(evA);
        WaitForSingleObject(evB, INFINITE);
    }
    QueryPerformanceCounter(&t1);

    double secs = (double)(t1.QuadPart - t0.QuadPart) / (double)f.QuadPart;
    double ns_per_switch = secs * 1e9 / (2.0 * ITERS);
    printf("cross-proc iters=%d total=%.3fs  ~%.0f ns per ctxsw\n",
           ITERS, secs, ns_per_switch);
    WaitForSingleObject(pi.hProcess, INFINITE);
    CloseHandle(pi.hProcess); CloseHandle(pi.hThread);
    CloseHandle(evA); CloseHandle(evB);
    return 0;
}
```

**Comparison:** Cross-process numbers are typically **2–4x slower** than the in-process version due to the CR3 swap and L1/L2 cache pollution from the unrelated process working set. With KPTI mitigations enabled, the gap is wider (each direction also pays the kernel-entry CR3 cost). **Architectural takeaway: keep tightly-coupled threads in the same process.**

---

## 23. Version Differences

| Version | Change |
|---------|--------|
| **Win 7** | Original scheduler rewrite. Per-LP `KPRCB.PrcbLock` replaced `KiDispatcherLock`. `KiSwapContext` rewrote to use the new lock protocol. |
| **Win 8** | INVPCID support added; XSAVE regions extended for AVX. |
| **Win 8.1** | `KiSwapContext` fast-path for same-LP idle wake-ups. |
| **Win 10 1507** | PCID support enabled by default on capable silicon. |
| **Win 10 1709** | Meltdown KPTI shipped; per-syscall CR3 swap added. |
| **Win 10 1803** | Retpoline + IBPB Spectre v2 mitigations integrated into context-switch path. |
| **Win 10 1903** | XSAVEC introduced for compact FPU state, reducing switch cost. |
| **Win 10 2004** | MDS clear-on-kernel-exit instructions added (MD_CLEAR). |
| **Win 11 21H2** | Hybrid scheduling integration for Intel Thread Director. |
| **Win 11 22H2** | Per-thread classification feedback in `KPRCB.HwClassificationFeedback`. |
| **Win 11 24H2** | UMS-related state slots removed from `_KTHREAD`. Slightly smaller switch frame. |

---

## 24. Detection / Red-Team / Blue-Team

1. **Context-switch rate spikes as DoS indicator.** `\System\Context Switches/sec` baselines around 5–50K on a desktop, 50–500K on a busy server. Sudden 10x spikes correlate with thread-storm attacks (e.g., spawning thousands of suspended threads to thrash the dispatcher).

2. **SetThreadContext from non-debugger processes is a strong injection signal.** EDRs hook `NtSetContextThread` and inspect the source process's relationship to the target.

3. **Cross-process context-switch traces in ETW** (`Microsoft-Windows-Kernel-Scheduler` event 36) reveal exactly which threads ran when. Useful in DFIR: walk back from a malicious payload's execution window to find every thread that ran on the same LP in the preceding 100 ms.

4. **Lazy FPU NM-fault rate as stealth-channel indicator.** An attacker that wants to detect being scheduled out can deliberately fault on FPU to measure scheduling latency — visible in `Microsoft-Windows-Kernel-Memory` exception events. Rare in practice but documented.

---

## 25. Cycle Accounting

`_KTHREAD.CycleTime` is updated on every context switch (both directions). The mechanism:

- **On switch-out:** `rdtscp` reads the current TSC. `KTHREAD.CycleTime += (TSC_now - KPRCB.StartCycles)`.
- **On switch-in:** `KPRCB.StartCycles = rdtscp()`.

This gives per-thread cycle counts that are precise to a few TSC ticks per switch. `NtQueryInformationThread(ThreadCycleTime)` exposes this to user mode. Unlike `KernelTime`/`UserTime` (which charge in clock-tick increments and miss subtick activity), cycle time captures every cycle a thread actually consumes.

For benchmarking, **cycles per work unit** is far more stable than wall time per work unit because it excludes time the thread was off-CPU. This is why Process Explorer's "Cycles Delta" column is the right metric for spotting which thread is actually burning CPU.

---

## 26. Idle-Thread Oddities

Each LP has a dedicated idle thread (`KPRCB.IdleThread`) that runs at priority 0. It is the only thread that ever runs at priority 0 — user code is forbidden from this level. The idle thread's job:

1. **Loop on `hlt`** (or platform equivalent) to put the CPU into a low-power state.
2. **Check `KPRCB.NextThread`** for any newly-ready higher-priority work; if found, exit the loop and let `KiSwapContext` bring it in.
3. **Drive `KeBalanceSetManager` polls** (on a designated CPU only).
4. **Service DPCs** queued specifically for the idle path.

`KiSwapContext` from a regular thread into the idle thread is a normal switch. Out of it is a special path (`KiIdleLoop`) that doesn't go through `KiSwapContext` — instead the idle loop detects `NextThread` and jumps into the new thread's resume point directly. This saves a few hundred cycles on the wake path, which matters because **wake-from-idle is the most-frequent transition on lightly-loaded systems**.

---

## 27. Reading Switch Counts from KPRCB

The kernel maintains per-LP counters useful for diagnosing scheduler health:

| Counter | Meaning |
|---------|---------|
| `KPRCB.ContextSwitches` | Total switches on this LP |
| `KPRCB.InterruptCount` | Total interrupts |
| `KPRCB.DpcCount` | DPCs delivered |
| `KPRCB.IdleThreadCount` | Times idle thread ran |

`!cpuinfo` in WinDbg dumps these per-LP. Sudden divergence between LPs (one with 10x the switches of another) indicates imbalance: one LP is the "kitchen sink" and the others are nearly idle. Common causes are device interrupts pinned to one LP (e.g., NIC IRQ affinity) and unbalanced workloads.

---

## Bonus A — WinDbg Commands

```
0: kd> !running -i                                  ; running threads per LP with IRQL
0: kd> !pcr                                          ; KPCR dump for current CPU
0: kd> !prcb                                         ; KPRCB dump for current CPU
0: kd> dt nt!_KPCR @$pcr                             ; full KPCR structure
0: kd> dt nt!_KPRCB @$prcb                           ; full KPRCB structure
0: kd> dt nt!_KPRCB @$prcb CurrentThread NextThread IdleThread
0: kd> dt nt!_KPRCB @$prcb DispatcherReadyListHead   ; 32 ready queues
0: kd> dt nt!_KPRCB @$prcb ReadyListReady            ; bitmap of non-empty queues
0: kd> dt nt!_KPRCB @$prcb ContextSwitches InterruptCount DpcCount
0: kd> !cpuinfo                                      ; per-LP counters (switches, interrupts)
0: kd> dt nt!_KTHREAD <addr> KernelStack Process Teb FpuFlags CycleTime
0: kd> !thread <addr>                                ; full thread dump with switch-relevant fields
0: kd> !ready                                        ; ready queues per LP
0: kd> dx @$cursession.Processes.Where(p => p.Name == "notepad.exe").Select(p => p.Threads.Select(t => t.KernelObject.CycleTime))
; per-thread cycle time query
0: kd> r cr3                                         ; current page table base
0: kd> r cr4                                         ; check PCIDE bit (bit 17)
0: kd> dt nt!_KPROCESS <addr> DirectoryTableBase PcidValue
```

```powershell
# PerfMon counters
Get-Counter '\System\Context Switches/sec'
Get-Counter '\Thread(*)\Context Switches/sec'
Get-Counter '\Processor(*)\% Interrupt Time'
```

---

## Bonus B — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | Triggers | Block, quantum end, preempt, DPC, terminate, affinity |
| 2 | Policy vs mechanics | KiSelectNextThread/KiSwapThread = policy; KiSwapContext = mechanics only |
| 3 | KiSwapContext steps | cli → save nonvols → fxsave → save RSP → load RSP → CR3? → fxrstor → restore → sti → ret |
| 4 | Nonvolatile regs | RBX, RBP, RDI, RSI, R12-R15; volatiles presumed dead |
| 5 | CR3 swap | Cross-process only; flushes TLB without PCID |
| 6 | PCID | Tags TLB entries by process; up to 4096; preserves across switch |
| 7 | FXSAVE/XSAVE | 512B (SSE) to 10KB (AMX); lazy restore via CR0.TS + #NM fault |
| 8 | Lazy FPU | Skip fxrstor, set TS, first FPU faults #NM, handler restores; saves 200ns→2µs with AVX-512 |
| 9 | KPCR/KPRCB | Per-CPU: CurrentThread, NextThread, ReadyListHead[32], DpcQueue; gs:[0] |
| 10 | Cost breakdown | Regs: tens of cycles; FPU: hundreds; CR3: hundreds-thousands; cache: dominant |
| 11 | Typical cost | Same-process ~500ns bare, ~1.5µs e2e; cross-process 2-4x; NUMA 5-10µs |
| 12 | KPRCB layout | +0x080 CurrentThread, +0x540 ReadyListHead, +0x740 ReadyListReady bitmap |
| 13 | Cycle accounting | rdtscp on switch-out/in; CycleTime precise to TSC ticks; ProcExp Cycles Delta |
| 14 | Idle thread | Priority 0, MmZeroPageThread; KiIdleLoop bypasses KiSwapContext on wake |
| 15 | KPTI cost | ~50ns per syscall CR3 swap; 2x total switch cost with all mitigations |
| 16 | INVPCID | Selective TLB flush by PCID; used in Meltdown mitigation path |
| 17 | SwitchToThread | Cooperative yield; returns FALSE if no equal-or-higher ready thread |
| 18 | Detection | Switch-rate spikes (DoS), SetThreadContext injection, ETW event 36, FPU #NM side-channel |
| 19 | Bench: in-process | Ping-pong on events, pin to 1 LP; 1500-5000 ns/switch |
| 20 | Bench: cross-process | Named events, separate processes; 2-4x slower than in-process |
| 21 | ARM64 | x19-x30, q8-q15, TTBR0/1, TPIDR_EL1; similar cost ballpark |
| 22 | Per-LP counters | KPRCB.ContextSwitches, InterruptCount, DpcCount; !cpuinfo |
| 23 | Scheduler call graph | KeWaitForXxx/KiQuantumEnd/KiDispatchInterrupt → KiSwapThread → KiSelectNextThread → KiSwapContext |

![SwapContext Steps](assets/Lesson-05-swap-context-steps.svg)

![Call Graph & Detection](assets/Lesson-05-call-graph-detection.svg)
