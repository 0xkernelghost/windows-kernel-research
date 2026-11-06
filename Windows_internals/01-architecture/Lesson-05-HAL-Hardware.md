# Lesson 05 — HAL & Hardware

> **Goal:** Understand what the HAL (Hardware Abstraction Layer) is, what it hides from the kernel, IRQL and the interrupt priority system, DPCs and ISRs, ACPI interface, DMA, CPU topology, per-CPU structures, and MSRs.

---

## HAL Purpose

![IRQL Tower](assets/Lesson-05-irql-tower.svg)

The HAL (`hal.dll`) is the lowest Windows layer still in ring 0 — responsible for isolating the rest of the kernel from platform differences:

- Interrupt controller differences (APIC vs GIC on ARM64)
- BIOS vs UEFI boot firmware
- Legacy PIC 8259 vs APIC vs x2APIC
- Timer hardware (PIT, HPET, TSC-deadline, ARM Generic Timer)
- DMA controllers (ISA, PCI, PCIe IOMMU)

**Core idea:** If you change hardware, only HAL changes. The rest of `ntoskrnl.exe` stays untouched.

### History

NT 3.1 distributed multiple HALs (`halacpi.dll`, `halaacpi.dll`, `halapic.dll`, `halmps.dll`, `halmacpi.dll`) and the installer chose the right one. In NT 6+ (Vista onwards), a single `hal.dll` detects the platform at runtime and selects appropriate routines via pointer tables (`HalDispatchTable`, `HalPrivateDispatchTable`).

`hal.dll` is typically very small (~700KB) compared to `ntoskrnl.exe` (~10MB).

### Typical Exported Functions

| Category    | Examples |
|-------------|----------|
| Interrupts  | `HalGetInterruptVector`, `HalEnableSystemInterrupt`, `HalRequestSoftwareInterrupt`, `HalEndSystemInterrupt` |
| IRQL        | `KeRaiseIrql` (forwarded to HAL on some builds), `HalRaiseIrql`, `KfLowerIrql` |
| Timers      | `HalCalibratePerformanceCounter`, `KeQueryPerformanceCounter`, `HalQueryRealTimeClock` |
| DMA         | `HalAllocateCommonBuffer`, `HalGetDmaAdapter`, `HalAllocateAdapterChannel` |
| Bus Enum    | `HalGetBusData`, `HalSetBusData`, `HalAssignSlotResources` |
| Power       | `HalProcessorIdle`, `HalReadStateZ` |
| Display     | `HalAcquireDisplayOwnership` (boot graphics) |
| Misc        | `HalGetEnvironmentVariable`, `HalSetEnvironmentVariable` |

Most are called by ntoskrnl, not by drivers directly — drivers use `Ke*` wrappers.

---

## IRQL — Interrupt Request Level

The IRQL is an NT concept (not directly hardware) defining execution priority within the kernel. It is a number 0–15 stored in `KPCR.Irql`.

### The Full Table

| IRQL | Name | Use |
|------|------|-----|
| 0 | `PASSIVE_LEVEL` | Normal thread execution, page faults OK, blocking OK, paged memory OK |
| 1 | `APC_LEVEL` | APC dispatch active, page faults OK, limited blocking |
| 2 | `DISPATCH_LEVEL` | DPC dispatch, scheduler — cannot block, cannot page fault, cannot touch paged memory |
| 3–11 | `DIRQL` | Hardware ISR (varies per device) |
| 12 | `PROFILE_LEVEL` | Profiler interrupts |
| 13 | `CLOCK_LEVEL` | Timer/clock interrupt |
| 14 | `IPI_LEVEL` | Inter-processor interrupts |
| 15 | `HIGH_LEVEL` | Machine check, NMI |

### Rules

- Never block or wait when IRQL ≥ `DISPATCH_LEVEL` (the scheduler is suspended).
- Don't touch paged memory above `DISPATCH_LEVEL` — the page fault handler needs the scheduler. Bug check `0xA` (`IRQL_NOT_LESS_OR_EQUAL`) is the most frequent BSOD in beginner drivers.
- Spinlocks raise IRQL to `DISPATCH_LEVEL` automatically. If you forget a spinlock before an operation that blocks, you will BSOD.
- APIs document max allowed IRQL — always check MSDN/WDK.

### Spinlock Code Template

```c
KIRQL old;
KeAcquireSpinLock(&g_lock, &old);   // raises IRQL to DISPATCH_LEVEL
// ... can only use non-paged memory ...
// ... cannot call IoAllocateMdl, ZwReadFile, etc. ...
KeReleaseSpinLock(&g_lock, old);    // lowers back
```

### Check Current IRQL

```c
KIRQL irql = KeGetCurrentIrql();
```

```
kd> !pcr    ; shows Irql: in the header
```

### Hardware Mirror Concept

IRQL is a software mirror of the LAPIC Task Priority Register (TPR). Each `KeRaiseIrql` / spinlock acquisition writes TPR. Pending interrupts at vectors below the new TPR are queued in the LAPIC and delivered only when TPR drops again. This is why a long-held spinlock at `DISPATCH_LEVEL` silently delays unrelated hardware interrupts — and why `KeAcquireSpinLock` is one of the most carefully audited operations in the kernel.

---

## Per-CPU Structures

Each logical processor has a **KPCR** (Processor Control Region), accessed via `gs:[0]` in kernel mode.

### _KPCR Layout (x64, Win 11 23H2)

| Offset | Size | Field | Notes |
|--------|------|-------|-------|
| +0x0000 | 8 | `GdtBase` | Pointer to per-CPU GDT |
| +0x0008 | 8 | `TssBase` | Task State Segment base |
| +0x0010 | 8 | `UserRsp` | Transiently used by KiSystemCall64 |
| +0x0018 | 8 | `Self` | Points back to this _KPCR |
| +0x0020 | 8 | `CurrentPrcb` | Pointer to embedded _KPRCB |
| +0x0028 | 8 | `LockArray` | Array of inactive spinlocks |
| +0x0030 | 8 | `Used_Self` | Tib-style alias |
| +0x0038 | 4 | `IdtBase` | Pointer to IDT |
| +0x0050 | 8 | `IdtBase64` | Redundant 64-bit alias |
| +0x0180 | ... | `Prcb` | **Embedded _KPRCB** (huge sub-struct) |
| +0x5680 | 1 | `Irql` | **Current IRQL byte** |
| +0x5681 | 1 | `SecondLevelCacheAssociativity` | |
| +0x5688 | 8 | `StallScaleFactor` | |

> **Note:** Offsets shift between builds. Always resolve with WinDbg `dt` rather than hardcoding.

### _KPRCB Key Fields (at KPCR+0x180)

| Offset | Size | Field | Notes |
|--------|------|-------|-------|
| +0x0000 | 4 | `MxCsr` | SSE control/status |
| +0x0008 | 8 | `LegacyNumber` | Logical CPU index |
| +0x0010 | 8 | `ProcessorNumber` | Group/Number pair |
| +0x0180 | 8 | `CurrentThread` | `_KTHREAD *` — the running thread on this LP |
| +0x0188 | 8 | `NextThread` | Thread the scheduler will switch to |
| +0x0190 | 8 | `IdleThread` | Per-LP idle thread |
| +0x0198 | 8 | `DpcStackBase` | Separate stack for DPC routines |
| +0x2DA0 | ... | `DpcData[2]` | Normal + Threaded DPC queues |

The `CurrentThread` slot is what every "what is running right now?" debug command reads (`!pcr`, `!prcb`, `!thread`).

---

## ISR (Interrupt Service Routine)

![Interrupt Pipeline](assets/Lesson-05-interrupt-pipeline.svg)

When a hardware interrupt happens:

1. CPU consults IDT at the corresponding vector
2. CPU jumps to the handler in ring 0 (kernel)
3. HAL maps IRQ ↔ vector; raises IRQL
4. The driver's ISR is called, at DIRQL

### ISR Code Template

```c
BOOLEAN MyIsr(PKINTERRUPT Interrupt, PVOID Context) {
    // IRQL = high DIRQL
    // cannot touch paged memory
    // MUST be fast — other interrupts waiting
    PMY_DEV dev = (PMY_DEV)Context;

    if (!DeviceInterruptIsOurs(dev)) return FALSE; // not ours, let next handler

    AcknowledgeInterrupt(dev);                     // ack to hardware

    // queue DPC for the real work:
    KeInsertQueueDpc(&dev->Dpc, NULL, NULL);

    return TRUE;
}

// Registration (DriverEntry):
IoConnectInterruptEx(...);
```

ISRs must be minimal — just acknowledge the interrupt and queue work via DPC.

---

## DPC (Deferred Procedure Call)

DPCs run at `DISPATCH_LEVEL`, outside any specific thread context (or in the context of the interrupted thread). Used for post-ISR work.

### DPC Code Template

```c
KDPC g_dpc;
KeInitializeDpc(&g_dpc, MyDpcRoutine, dev);

// in ISR:
KeInsertQueueDpc(&g_dpc, arg1, arg2);

// DPC routine:
VOID MyDpcRoutine(PKDPC Dpc, PVOID DeferredCtx, PVOID Arg1, PVOID Arg2) {
    PMY_DEV dev = (PMY_DEV)DeferredCtx;
    // still at DISPATCH_LEVEL
    // can do more work than ISR, but still limited
    // cannot block or touch paged memory

    // if more flexibility is needed, queue work item:
    IoQueueWorkItem(g_workItem, MyWorkRoutine, DelayedWorkQueue, dev);
}
```

DPC dispatch is per-CPU via `KPRCB.DpcQueue`. Drain happens at various points: IRQ return, `KiQuantumEnd`, scheduler events.

---

## Work Items — When You Need PASSIVE_LEVEL

When you need page-fault-able operations (read file, query registry, create device, etc.), queue a work item:

### Work Item Code Template

```c
IoQueueWorkItem(g_workItem, MyWorkRoutine, DelayedWorkQueue, ctx);

VOID MyWorkRoutine(PDEVICE_OBJECT dev, PVOID ctx) {
    // PASSIVE_LEVEL now — anything goes
    ZwReadFile(...);
    ExAllocatePool2(POOL_FLAG_PAGED, ...);
}
```

Internally, work items are executed by system worker pool threads (`nt!ExpWorkerThread`).

---

## NIC Interrupt Call Graph — Wire to Thread

![NIC Trace](assets/Lesson-05-nic-trace.svg)

Trace what happens between a NIC raising its IRQ line and a user-mode `recv()` returning:

```
[Hardware]
NIC asserts MSI-X vector 0x68 → IOAPIC delivers IPI to local APIC of target LP

[Local APIC]
LAPIC sets ISR bit 0x68 → CPU takes interrupt → consults IDT[0x68]

[Ring 0, IRQL raised to DIRQL=8]
nt!KiInterruptDispatch
  → hal!HalpInterruptCommon
    → nt!KiInterruptDispatchNoLock     ; locates KINTERRUPT object
      → driver!MyMsiIsr                ; the ISR registered via IoConnectInterruptEx
        ; ISR: ack hardware register, capture descriptor index
        → nt!KeInsertQueueDpc          ; queue DPC on this LP's KPRCB.DpcData
        ← return TRUE

[Ring 0, IRQL lowered, DPCs drain on IRQ-return path]
nt!KiRetireDpcList                      ; runs DPCs at DISPATCH_LEVEL
  → driver!MyDpcRoutine
    → driver!ProcessRxRing              ; build NET_BUFFER_LIST
    → ndis!ndisMIndicateNetBufferListsInternal
      → ndis!ndisCallReceiveHandler
        → tcpip!ipv4ReceiveDatagrams
          → tcpip!TcpDeliverDataToClient
            → afd!AfdIndicateDatagram   ; AFD = Ancillary Function Driver (socket)
              → nt!KeSetEvent           ; signal the waiter inside select/epoll

[Ring 0, IRQL = DISPATCH]
nt!KiQuantumEnd                         ; eventually re-evaluates ready queue
nt!KiSwapContext                        ; switch to the recv()-blocked thread

[Ring 0 → Ring 3, sysret]
user thread resumes inside ws2_32!recv  ; returns bytes
```

**Key insight:** The ISR ran at DIRQL (no page faults, no mutexes). The DPC did the heavy lifting at DISPATCH_LEVEL. The bulk of the work happens after the DPC chain returns and a normal thread wakes — only there can pageable memory and waits be safely used.

---

## IRQL Transitions — Cost Table

| From → To | Mechanism | Side Effects |
|-----------|-----------|--------------|
| PASSIVE → APC | `KeEnterCriticalRegion` / `KeAcquireGuardedMutex` | Disables normal APC delivery; cheap (one bit flip in KTHREAD) |
| APC → DISPATCH | `KeAcquireSpinLock` or explicit `KeRaiseIrql` | Disables scheduler quantum interrupts; writes KPCR.Irql |
| DISPATCH → DIRQL | Hardware IRQ arrival, or `KeRaiseIrql` to a device level | Hardware sets TPR (Task Priority Register) on x64; ARM sets PMR |
| DIRQL → IPI | `HalRequestSoftwareInterrupt` of IPI_LEVEL | Cross-LP signalling; goes through LAPIC ICR |
| IPI → HIGH | NMI / MCE | All other interrupts masked |
| HIGH → PASSIVE | `KeLowerIrql` cascade | TLB shootdowns may fire if there were pending |

---

## _KTRAP_FRAME (x64)

When any kernel entry happens (syscall, interrupt, exception), the kernel builds a `_KTRAP_FRAME` on the kernel stack:

| Offset | Size | Field | Notes |
|--------|------|-------|-------|
| +0x0000 | ... | `P1Home..P4Home` | x64 shadow-space slots |
| +0x0020 | 8 | `P5` | |
| **+0x0028** | **1** | **`PreviousMode`** | **KernelMode (0) or UserMode (1)** |
| +0x0030 | 1 | `ExceptionActive` | |
| +0x0040 | 4 | `MxCsr` | |
| +0x0048 | 8 | `Rax` | Return value register |
| +0x0050 | 8 | `Rcx` | |
| +0x0058 | 8 | `Rdx` | |
| +0x0060 | 8 | `R8` | |
| +0x0068 | 8 | `R9` | |
| +0x0070 | 8 | `R10` | |
| +0x0078 | 8 | `R11` | |
| +0x0090 | 2 | `SegCs` | |
| +0x00A8 | 4 | `EFlags` | |
| +0x00B8 | 8 | `Rsp` | User RSP at point of trap |
| +0x00F8 | 8 | `Rip` | User RIP at point of trap |
| +0x0168 | 8 | `ErrorCode` | For exceptions |

### PreviousMode — The Critical Field

The Object Manager, Memory Manager, and Security Reference Monitor read `PreviousMode` on every parameter probe:

- **Kernel driver calling `Zw*`:** forces `PreviousMode = KernelMode` → probes become no-ops
- **User-mode caller:** has `PreviousMode = UserMode` → pays the full validation cost

---

## ACPI — Machine Description

ACPI (Advanced Configuration and Power Interface) is the standard by which firmware (BIOS/UEFI) describes hardware to the OS via tables:

| Table | Purpose |
|-------|---------|
| **RSDP** | Root System Description Pointer |
| **RSDT/XSDT** | Table list (root of all other tables) |
| **MADT** | Multiple APIC Description Table (CPUs, APICs, IOAPICs) |
| **HPET** | High Precision Event Timer location |
| **DSDT** | Differentiated System Description Table (AML bytecode describing devices) |
| **FADT** | Fixed ACPI Description Table |

Windows has `acpi.sys` (driver) which parses these tables and exposes devices via PnP.

### Inspection Commands

```powershell
Get-CimInstance -Namespace root\WMI -Class MSAcpi_ThermalZoneTemperature
```

Tools: AcpiDump (ACPICA), RWEverything.

---

## DMA — Direct Memory Access

Modern DMA goes through IOMMU (Intel VT-d, AMD-Vi):

```c
PDMA_ADAPTER dma = IoGetDmaAdapter(...);
PVOID buf = HalAllocateCommonBuffer(dma, size, &physAddr, FALSE);
```

Common buffer = virtually contiguous region mapped via IOMMU for the device. Ensures alignment and cache coherency.

### Security Warning

Hardware with DMA (USB-C/Thunderbolt) can read RAM if IOMMU is not configured. **Kernel DMA Protection** (Win 10 1803+) enables IOMMU for external PCIe.

---

## CPU Features and Topology

The kernel assembles a layered topology survey at boot:

1. HAL parses ACPI MADT → learns LAPIC IDs and inter-processor wakeup mechanism
2. Each processor walks CPUID leaf 0xB/0x1F (Intel) or 0x8000001E (AMD) → learns SMT/core/die/package hierarchy
3. Result materializes as: **KNODE** (NUMA node) → **KGROUP** (processor group, max 64 LPs) → individual **KPRCB** blocks

### Processor Groups

Processor groups are **not** a NUMA concept — they are a 64-bit affinity-mask workaround from Windows 7. A machine with 80 LPs gets carved into two groups even if both NUMA nodes are uniform. Modern APIs use `PROCESSOR_NUMBER { Group, Number }`. Legacy `SetProcessAffinityMask` is silently limited to a single group.

### Topology Query APIs

```c
KeQueryActiveProcessorCountEx(ALL_PROCESSOR_GROUPS);  // total LP count
KeQueryNodeActiveAffinity(...);                        // affinity per NUMA node
KeGetCurrentProcessorNumberEx(...);                    // which CPU
KeQueryLogicalProcessorRelationship(...);              // full topology
```

### Code Example — Topology Dump (User Mode)

```cpp
// cl /EHsc /W4 05_topology.cpp
#include <windows.h>
#include <cstdio>
#include <cstdlib>

int wmain(void) {
    DWORD len = 0;
    GetLogicalProcessorInformationEx(RelationAll, NULL, &len);
    if (GetLastError() != ERROR_INSUFFICIENT_BUFFER) return 1;

    auto buf = static_cast<BYTE*>(malloc(len));
    if (!buf) return 1;
    if (!GetLogicalProcessorInformationEx(RelationAll,
            reinterpret_cast<SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*>(buf), &len)) {
        free(buf); return 1;
    }

    int cores = 0, numaNodes = 0;
    BYTE* p = buf;
    while (p < buf + len) {
        auto* info = reinterpret_cast<SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*>(p);
        if (info->Relationship == RelationProcessorCore) {
            cores++;
            ULONG_PTR mask = info->Processor.GroupMask[0].Mask;
            int lps = 0;
            for (int b = 0; b < 64; ++b) if (mask & (1ULL << b)) lps++;
            wprintf(L"Core %d: group=%u mask=0x%016llX (%d LPs)%ls\n",
                    cores, info->Processor.GroupMask[0].Group,
                    (unsigned long long)mask, lps,
                    (info->Processor.Flags & LTP_PC_SMT) ? L"  [SMT]" : L"");
        } else if (info->Relationship == RelationNumaNode) {
            numaNodes++;
            wprintf(L"NUMA node %lu: group=%u mask=0x%016llX\n",
                    info->NumaNode.NodeNumber,
                    info->NumaNode.GroupMask.Group,
                    (unsigned long long)info->NumaNode.GroupMask.Mask);
        }
        p += info->Size;
    }
    wprintf(L"\nTotal cores: %d  NUMA nodes: %d\n", cores, numaNodes);
    free(buf);
    return 0;
}
```

On a typical 8c/16t desktop: eight Core lines, each with two bits set in the mask and `[SMT]` flagged. On a hybrid CPU (Alder Lake+), P-cores carry `[SMT]` while E-cores do not.

---

## MSRs the HAL Touches on x64

| MSR | Number | Meaning | When Written |
|-----|--------|---------|--------------|
| `IA32_LSTAR` | 0xC0000082 | syscall handler RIP (`nt!KiSystemCall64`) | Once per LP at boot |
| `IA32_CSTAR` | 0xC0000083 | Compat-mode syscall RIP (unused on Windows x64) | Boot |
| `IA32_STAR` | 0xC0000081 | syscall CS/SS encoding | Once per LP at boot |
| `IA32_FMASK` | 0xC0000084 | RFLAGS mask cleared on syscall | Once per LP at boot |
| `IA32_KERNEL_GS_BASE` | 0xC0000102 | Kernel GS staged here, swapped via `swapgs` | Once per LP at boot |
| `IA32_GS_BASE` | 0xC0000101 | Current GS base | Toggled by `swapgs` |
| `IA32_SYSENTER_*` | 0x174–0x176 | Legacy sysenter (unused on x64 entry) | Boot |
| `IA32_APIC_BASE` | 0x1B | Local APIC physical base | Read at boot |
| `IA32_TSC_DEADLINE` | 0x6E0 | TSC-deadline timer target | **Every scheduler tick** |

`HalInitSystem` writes LSTAR, STAR, FMASK, and KERNEL_GS_BASE once per LP during boot. After that the kernel only touches `TSC_DEADLINE` on every scheduler tick.

---

## Boot Graphics & Display Ownership

`HalAcquireDisplayOwnership` is called when the system needs to "take" video (e.g., BSOD, sleep). Modern UEFI uses GOP (Graphics Output Protocol).

Before graphics drivers load, NT uses BGRT (Boot Graphics Resource Table) and the framebuffer set by firmware.

---

## Code Example — IPI Cost Measurement

```cpp
// cl /EHsc /W4 05b_ipi_cost.cpp
#include <windows.h>
#include <intrin.h>
#include <cstdio>

static unsigned __int64 Rdtscp(void) {
    unsigned int aux;
    return __rdtscp(&aux);
}

int wmain(void) {
    DWORD_PTR procMask = 0, sysMask = 0;
    GetProcessAffinityMask(GetCurrentProcess(), &procMask, &sysMask);
    int lps = 0;
    for (int b = 0; b < (int)(sizeof(DWORD_PTR) * 8); ++b)
        if (sysMask & ((DWORD_PTR)1 << b)) lps++;
    wprintf(L"System LPs (this group): %d\n", lps);

    HANDLE t = GetCurrentThread();
    SetThreadAffinityMask(t, (DWORD_PTR)1);  // pin to LP0
    Sleep(0);  // let it migrate

    const int iters = 100000;
    unsigned __int64 t0 = Rdtscp();
    for (int i = 0; i < iters; ++i) {
        DWORD_PTR mask = (DWORD_PTR)1 << (i % lps);
        SetThreadAffinityMask(t, mask);
    }
    unsigned __int64 t1 = Rdtscp();
    SetThreadAffinityMask(t, procMask);

    wprintf(L"SetThreadAffinityMask cost: %.1f cycles/op (avg over %d iter)\n",
            (double)(t1 - t0) / iters, iters);
    wprintf(L"  (each migration triggers an IPI to the destination LP)\n");
    return 0;
}
```

Expected: a few thousand cycles per call on single-socket; step function on multi-socket NUMA (cross-socket IPIs ~2x cost due to UPI/Infinity Fabric traversal).

---

## HAL Version History

| Release | HAL / Hardware Change |
|---------|----------------------|
| NT 3.1 | Multiple HAL DLLs shipped per platform (PIC, MPS, etc.) |
| NT 5.0 | x2APIC support added; ACPI-based HAL becomes default |
| NT 5.2 / 6.0 | Single hal.dll autodetects platform; PnP-based bus enum |
| NT 6.1 (Win 7) | Processor Groups (>64 LPs supported); `KAFFINITY_EX` for big systems |
| Win 8 | ARM HAL variant; Connected Standby support |
| Win 10 1607 | TSC-deadline timer mode default; legacy PIT relegated to fallback |
| Win 10 1709 | Power-aware scheduling reworked; HAL exposes PPM per-LP |
| Win 11 21H2 | Heterogeneous scheduling (P/E cores) via `KeQueryHeteroProcessorSet` |
| Win 11 24H2 | New IPI batching reduces TLB shootdown cost on multi-LP systems |

---

## Security Implications

- **DMA Attacks:** Hardware with DMA (USB-C/Thunderbolt) can read RAM if IOMMU is not configured. Kernel DMA Protection (Win 10 1803+) enables IOMMU for external PCIe.
- **HAL Hooks:** Sophisticated rootkits could patch `HalDispatchTable[1]` (used by jpcsp/Cliffhanger). PatchGuard protects this.
- **ACPI Exploitation:** AML is a Turing-complete (with restrictions) language interpreted in ring 0; ACPI parser vulnerabilities have led to LPE.

---

## WinDbg Inspection Commands

```
kd> lm m hal                    ; HAL module info
kd> dt hal!_HAL_DISPATCH         ; dispatch table layout
kd> dt hal!HalpInterruptVectorBlock
kd> !idt                         ; list IDT entries and which driver owns each vector
kd> !apic                        ; APIC state
kd> !arbiter                     ; PnP resource arbiters
kd> !pcitree                     ; PCI hierarchy
kd> !devnode 0 1                 ; PnP device tree
kd> !pcr                         ; KPCR dump
kd> !prcb                        ; KPRCB details
kd> dt nt!_KPCR                  ; full KPCR struct
kd> dt nt!_KPRCB                 ; full KPRCB struct
kd> dt nt!_KTRAP_FRAME           ; trap frame layout
```

---

## Common Pitfalls

1. **Touching paged memory at DISPATCH_LEVEL** — Classic BSOD `IRQL_NOT_LESS_OR_EQUAL` (0x0A). Fix: always allocate with `POOL_FLAG_NON_PAGED` when buffer will be accessed at DISPATCH or above.

2. **Forgetting that `KeAcquireSpinLock` raises IRQL** — The IRQL raise to `DISPATCH_LEVEL` is mandatory. The rest of the locked region must obey DISPATCH rules.

3. **Calling `KeWaitForSingleObject` with a non-zero timeout at DISPATCH_LEVEL** — Bug check `0xC2` (`BAD_POOL_CALLER`) or `0xA` immediately. Wait functions are PASSIVE-only.

4. **Mismatched `KeRaiseIrql`/`KeLowerIrql`** — Forgetting the matching `KeLowerIrql` leaves the LP at the raised IRQL forever; subsequent thread switches malfunction silently.

5. **Calling `KeQueryActiveProcessorCount` without the Ex suffix** on systems > 64 LPs — The legacy API truncates to the first group. Use `KeQueryActiveProcessorCountEx(ALL_PROCESSOR_GROUPS)`.

6. **Hardcoding ISR connections to vector numbers** — Always go through `IoConnectInterruptEx`. Hardcoding vector 0x40 will work on one box and fail on another.

7. **Assuming `KeStallExecutionProcessor` is a real sleep** — It is a busy wait. Use it for microsecond-scale waits only; anything longer should be a timer object.

8. **Allocating from paged pool inside DriverEntry** — Technically OK at PASSIVE_LEVEL, but some early boot PnP paths briefly raise IRQL. Prefer `NonPagedPoolNx` for early-boot drivers.
