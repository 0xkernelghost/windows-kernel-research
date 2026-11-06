# Lesson 07 — Affinity, Processor Groups, NUMA

> **Module 3 — Threads & Scheduling**
> How to bind threads to specific CPUs, how Processor Groups handle systems with > 64 logical processors, and how to place threads on the right NUMA node.

---

## 1. Affinity Mask

A bitmap selecting which logical processors a thread can run on. 64-bit on x64 → up to 64 LPs per group.

```c
DWORD_PTR mask = (1ULL << 0) | (1ULL << 2);   // CPU 0 and CPU 2 only
SetThreadAffinityMask(GetCurrentThread(), mask);
```

Process-level: `SetProcessAffinityMask`.

---

## 2. Processor Groups (Win 7+)

For systems with > 64 LPs (HEDT, server), Microsoft introduced **groups**:

- Each group has up to **64 LPs**.
- A **process** can span multiple groups (via group affinity).
- A **thread** is assigned to **one group** at any time.

Internally, `KPRCB` is per-LP and per-group; the scheduler maintains separate ready lists for each LP, and the group is encoded in `_KTHREAD.UserAffinity.Group` and `_KTHREAD.Affinity.Group`. `SetThreadGroupAffinity` updates these fields under a lock and, if the new group does not contain the LP the thread is currently running on, schedules an **IPI** to force migration on the way out of the next syscall or quantum. The classical 32-bit `DWORD_PTR` `SetThreadAffinityMask` API is therefore implicitly **group-0**; on a >64-LP machine it cannot reach the higher groups.

Beginning with **Windows 10 build 20348** and **Server 2022**, processes are **group-aware by default** (no longer pinned to a single group at creation time), so a `CreateThread` can pick any group based on load — but legacy binaries built before then still get the single-group behaviour.

```c
GROUP_AFFINITY ga;
ga.Group = 1;
ga.Mask = 0xF;          // first 4 LPs of group 1
SetThreadGroupAffinity(GetCurrentThread(), &ga, NULL);
```

---

## 3. NUMA

**Non-Uniform Memory Access** — multi-socket systems where:

- Each CPU socket has its own memory bank ("**local**").
- Accessing memory of another socket is **slower** (1.5×–3×).
- Group ≠ NUMA node necessarily, but on most HEDT/server, each socket is a node.

```c
ULONG nodeNumber = 0;
GetNumaProcessorNodeEx(&procNum, &nodeNumber);
```

For best performance: allocate memory on the **same node** as the thread.

```c
PVOID ptr = VirtualAllocExNuma(GetCurrentProcess(), NULL, 1 << 20,
    MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE, nodeNumber);
```

---

## 4. Topology

```c
DWORD len = 0;
GetLogicalProcessorInformationEx(RelationAll, NULL, &len);
auto* info = (SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*)malloc(len);
GetLogicalProcessorInformationEx(RelationAll, info, &len);

// iterate through info — Cache, Group, NumaNode, ProcessorCore, ProcessorPackage
```

---

## 5. Affinity Tradeoffs

| | |
|---|---|
| **Pro** | Cache locality, predictable latency, exclusive access |
| **Con** | Load imbalance, can't migrate when "your" CPU is busy |

**Guidance**: For most apps — leave to scheduler. For high-throughput, custom thread pools, real-time work — use affinity.

---

## 6. APIs Reference

| API | Layer | Purpose |
|-----|-------|---------|
| `SetThreadAffinityMask` | Win32 | Single-group |
| `SetThreadGroupAffinity` | Win32 | Multi-group |
| `GetThreadGroupAffinity` | Win32 | Read |
| `SetProcessAffinityMask` | Win32 | Process-level |
| `SetThreadIdealProcessor` | Win32 | Hint, not strict |
| `SetThreadIdealProcessorEx` | Win32 | Group-aware |
| `GetCurrentProcessorNumber(Ex)` | Win32 | Where am I? |
| `GetNumaProcessorNodeEx` | Win32 | NUMA node of LP |
| `VirtualAllocExNuma` | Win32 | Alloc on specific node |
| `KeSetSystemGroupAffinityThread` | Kernel | Driver-side |
| `KeQueryNodeActiveAffinity` | Kernel | NUMA query |

---

## 7. ARM64 Specifics

ARM64 Windows uses similar group/affinity model. Some Snapdragon SoCs have **DynamIQ big.LITTLE** — performance + efficiency cores. Windows scheduler treats this as heterogeneous cores; you can pin to specific class via `THREAD_POWER_THROTTLING_STATE` and `SetProcessInformation`.

---

## 8. Hybrid Intel CPUs (Intel Thread Director, 12th Gen+)

Similar — **performance (P) cores** + **efficiency (E) cores**. Hardware feedback to scheduler via "**Thread Director**" — `IntelTd` driver. App can hint via `SetProcessInformation(ProcessPowerThrottling)`.

---

## 9. Inspecting

```powershell
PS> Get-CimInstance Win32_Processor | Format-List Name, NumberOfCores, NumberOfLogicalProcessors
```

```
0: kd> !smt
0: kd> !cpuinfo
0: kd> !numa
```

---

## 10. Practical Patterns

1. **Per-CPU worker pool**: one thread per LP, each pinned. Common in HFT, high-perf databases.
2. **NUMA-aware thread pool**: spawn workers per node, allocate work-item memory on node.
3. **Avoid hyperthread contention**: pin two compute-intensive threads to non-sibling LPs (sibling = HT pair).

---

## 11. Code in Practice — `numa_pin.cpp`

The snippet inspects the running CPU's group/number, asks the kernel for that LP's NUMA node, then pins the current thread to all LPs of that node by walking `GetLogicalProcessorInformationEx(RelationNumaNode, ...)` and finally calls `SetThreadGroupAffinity`. The previous affinity is captured so it can be restored.

```cpp
// cl /W4 /EHsc numa_pin.cpp
#include <windows.h>
#include <stdio.h>
#include <vector>

int main(void) {
    PROCESSOR_NUMBER pn = {0};
    GetCurrentProcessorNumberEx(&pn);          // which LP am I on?
    USHORT node = 0;
    if (!GetNumaProcessorNodeEx(&pn, &node)) {
        printf("GetNumaProcessorNodeEx failed=%lu\n", GetLastError());
        return 1;
    }
    printf("running on group=%u LP=%u  node=%u\n",
           pn.Group, pn.Number, node);

    // enumerate NUMA nodes to find our node's GROUP_AFFINITY
    DWORD len = 0;
    GetLogicalProcessorInformationEx(RelationNumaNode, NULL, &len);
    std::vector<BYTE> buf(len);
    auto* info = (SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*)buf.data();
    if (!GetLogicalProcessorInformationEx(RelationNumaNode, info, &len)) {
        printf("GLPI failed=%lu\n", GetLastError());
        return 1;
    }

    GROUP_AFFINITY target = {0};
    BYTE* end = buf.data() + len;
    for (auto* p = info; (BYTE*)p < end;
         p = (SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*)((BYTE*)p + p->Size)) {
        if (p->Relationship == RelationNumaNode &&
            p->NumaNode.NodeNumber == node) {
            target = p->NumaNode.GroupMask;     // GROUP_AFFINITY for this node
            break;
        }
    }
    printf("node %u mask: group=%u mask=0x%llx\n",
           node, target.Group, (unsigned long long)target.Mask);

    GROUP_AFFINITY prev = {0};
    if (!SetThreadGroupAffinity(GetCurrentThread(), &target, &prev)) {
        printf("SetThreadGroupAffinity failed=%lu\n", GetLastError());
        return 1;
    }
    printf("pinned. previous: group=%u mask=0x%llx\n",
           prev.Group, (unsigned long long)prev.Mask);

    GetCurrentProcessorNumberEx(&pn);
    printf("post-pin LP: group=%u LP=%u\n", pn.Group, pn.Number);
    return 0;
}
```

---

## 12. `numa_pin.cpp` Behaviour

On a **single-socket laptop** this typically reports `node=0` and a mask covering every logical processor, which is the degenerate single-NUMA case. On a **multi-socket Xeon/EPYC** box you will see the mask restricted to that socket's LPs, and post-pin `GetCurrentProcessorNumberEx` confirms the thread is now scheduled inside that mask. The previous `GROUP_AFFINITY` returned by `SetThreadGroupAffinity` is what you'd feed back in to restore default scheduling.

---

## 13. Affinity-Related Fields in `_KTHREAD` and `_KPROCESS`

The affinity machinery lives across several structures. Knowing where each value comes from removes a lot of mystery from "why did this thread end up on that LP".

---

## 14. `nt!_KTHREAD` (24H2, Affinity-Relevant)

```
   +0x18D UserAffinity         : _GROUP_AFFINITY    ; what the app requested
   +0x1A0 Affinity             : _GROUP_AFFINITY    ; effective (with sysmask AND)
   +0x192 IdealProcessor       : UChar              ; LP # within the group
   +0x18C UserIdealProcessor   : UChar              ; LP # the app asked for
   +0x193 PreferredNode        : UChar              ; NUMA node hint
   +0x1A0 GroupNumber          : UCHAR              ; lives inside the GROUP_AFFINITY
```

---

## 15. `nt!_GROUP_AFFINITY`

```
   +0x000 Mask                 : Uint8B             ; 64-bit affinity mask
   +0x008 Group                : Uint2B             ; processor group ID
   +0x00A Reserved             : [3] Uint2B
```

---

## 16. `nt!_KPROCESS` (Affinity-Relevant)

```
   +0x0A8 Affinity             : _KAFFINITY_EX      ; per-group affinity array
   +0x0F8 ActiveGroupsMask     : Uint8B             ; bitmap of groups in use
```

---

## 17. Field Relationships

- `_KTHREAD.UserAffinity` is what the app requested (last `SetThread{Group}Affinity` call).
- `_KTHREAD.Affinity` is what the scheduler will honor — typically `UserAffinity & SystemAffinity` (with hot-add masking out unavailable LPs).
- `IdealProcessor` is a **hint**: when multiple LPs in the affinity mask are available, the scheduler prefers this one. Used by `KiSelectIdealProcessor` to pick the destination LP in `KiDeferredReadyThread`.
- `PreferredNode` is the NUMA hint. Set automatically based on `IdealProcessor` if not explicit.
- `_KAFFINITY_EX` is an array indexed by group, each entry containing a per-group mask. The process-wide affinity can therefore span multiple groups even though each thread can be in only one group at a time.

---

## 18. KAFFINITY Mask Semantics

`KAFFINITY` is `ULONG_PTR` (64-bit on x64). Bit _n_ set means "may run on logical processor _n_ of the current group". `KAFFINITY` covers **exactly one group**; for multi-group affinity, use `GROUP_AFFINITY` with explicit `Group` field. Setting bit 0 means LP0 of group 0 (or LP0 of group N if `Group = N`). On a 32-LP single-group system, bits 0–31 are valid; on a 96-LP three-group system, each `KAFFINITY` value covers one of the three groups' 64 bits.

`SystemAffinityMask` (`GetProcessAffinityMask` out-param) returns the LPs available to the process at the current moment — affected by hot-add, parking, and group restrictions.

---

## 19. Processor-Group Anatomy

Processor groups were added in Windows 7 specifically because `KAFFINITY` is 64-bit and many server SKUs ship more than 64 LPs. Each group:

- Has **1 to 64 LPs**.
- Is created at boot based on NUMA topology.
- Has its own `KPRCB.ReadyListHead[]` per LP (no shared queues across groups).
- Is identified by `Group` (`USHORT`, 0-based).

Multiple groups can share a NUMA node (rare) or one group can span multiple nodes (also rare). The mapping is in `GetLogicalProcessorInformationEx(RelationGroup)` and `RelationNumaNode`.

```c
SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX *info;
DWORD len = 0;
GetLogicalProcessorInformationEx(RelationGroup, NULL, &len);
info = (decltype(info))malloc(len);
GetLogicalProcessorInformationEx(RelationGroup, info, &len);
// info->Group has:
//   info->Group.ActiveGroupCount
//   info->Group.GroupInfo[i].MaximumProcessorCount
//   info->Group.GroupInfo[i].ActiveProcessorCount
//   info->Group.GroupInfo[i].ActiveProcessorMask
```

A process can opt into multi-group at creation time via `PROC_THREAD_ATTRIBUTE_PROCESS_AFFINITY_GROUP_MASK` (Win 10 20348+) or by calling `SetProcessAffinityMask` after the fact with a `KAFFINITY_EX`-aware path. Most legacy binaries are single-group: they pick a group at first thread creation and stay there.

---

## 20. Scheduler Placement — `KiSelectIdealProcessor`

When a thread enters `DeferredReady`, `KiDeferredReadyThread` calls `KiSelectIdealProcessor` to choose which LP to enqueue on. The logic, simplified:

```
KiSelectIdealProcessor(KTHREAD* t):
    candidate = t->IdealProcessor in t->Affinity.Group
    if t->Affinity.Mask & (1 << candidate) and
       KPRCB[candidate].CurrentThread->Priority < t->Priority:
        return candidate                    # ideal is free; take it

    // Walk affinity mask, scoring each LP
    best = NULL
    for lp in t->Affinity.Mask:
        score = 0
        if lp == t->IdealProcessor: score += 10
        if lp is SMT sibling of IdealProcessor: score += 5
        if KPRCB[lp].CurrentThread is idle: score += 8
        if KPRCB[lp].PreferredNode == t->PreferredNode: score += 3
        if KPRCB[lp].HwClassificationFeedback indicates good fit: score += 4
        score -= KPRCB[lp].ReadyListReady_count   # depth penalty
        if score > best.score:
            best = lp
    return best
```

The actual `KiSelectIdealProcessor` in 24H2 is more elaborate (it integrates Intel Thread Director feedback, ARM big.LITTLE preferences, and core-parking state), but the structure is the same: **bias toward the ideal LP, fall back to nearby LPs, avoid busy LPs**.

---

## 21. NUMA in Detail

NUMA topology is exposed via `GetNumaHighestNodeNumber`, `GetNumaProcessorNodeEx`, and `GetLogicalProcessorInformationEx(RelationNumaNode)`. Each node has:

- A set of LPs (across one or more groups).
- A local memory bank.
- Distance metrics to other nodes (via `GetNumaDistance` since Win 11 22H2; older systems use `GetNumaProximityNode`).

The Windows memory manager honors NUMA in two ways:

1. **Page allocation**. `MmAllocatePagesForMdlEx` and `VirtualAllocExNuma` accept a node hint; the kernel attempts to allocate physical pages from that node's pool first.
2. **First-touch placement**. For VA ranges allocated without explicit node, pages are physically backed by the node of the LP that first faults them in.

**For best performance:**

- Pin worker threads to a NUMA node (`SetThreadGroupAffinity` with the node's `GROUP_AFFINITY`).
- Allocate per-worker buffers with `VirtualAllocExNuma` on the same node.
- Avoid cross-node memory sharing; if necessary, use `PROC_THREAD_ATTRIBUTE_NUMA_NODE` for child processes.

---

## 22. Heterogeneous Scheduling (P/E Cores, big.LITTLE)

Hybrid CPUs (Alder Lake / Raptor Lake / Snapdragon X) have asymmetric cores. Windows models these via `KHETERO_*` enums in `_KPROCESS.HeteroSchedulingPolicy`:

| Policy | Behavior |
|--------|----------|
| `KHeteroPolicyAll` | Use all cores (default) |
| `KHeteroPolicyOnly` | Restrict to one type (Performance) |
| `KHeteroPolicyPreferLP` | Prefer low-power (E) cores |
| `KHeteroPolicyPreferP` | Prefer performance (P) cores |
| `KHeteroPolicyAutomatic` | Let scheduler decide based on thread classification |

Apps can hint via `THREAD_POWER_THROTTLING_STATE`:

```c
THREAD_POWER_THROTTLING_STATE state;
state.Version = THREAD_POWER_THROTTLING_CURRENT_VERSION;
state.ControlMask = THREAD_POWER_THROTTLING_EXECUTION_SPEED;
state.StateMask   = THREAD_POWER_THROTTLING_EXECUTION_SPEED;  // throttle on
SetThreadInformation(GetCurrentThread(),
    ThreadPowerThrottling, &state, sizeof(state));
```

With the throttle bit set, the scheduler biases toward E-cores. Intel Thread Director (12th gen+) provides per-LP hardware feedback at ~1 ms granularity via `KPRCB.HwClassificationFeedback`, which the scheduler integrates into `KiSelectIdealProcessor`. The classification has four classes:

| Class | Description |
|-------|-------------|
| 0 | Scalar code |
| 1 | Vector code |
| 2 | Pause loops / spin |
| 3 | Idle |

The scheduler keeps class-0 and class-1 threads on **P-cores**, class-2 on **E-cores**, class-3 **anywhere**.

---

## 23. Worked Example — Pinning a High-Throughput Pipeline

A pipeline of three stages (parse, transform, output), each handling 10K msg/sec, on a **dual-socket Xeon** (40 LPs total, 2 NUMA nodes, 2 groups). Goal: per-stage cache locality, no cross-socket traffic.

1. **Enumerate topology**. `GetLogicalProcessorInformationEx(RelationNumaNode)` returns two nodes; node 0 = group 0 LPs 0–19, node 1 = group 1 LPs 0–19.
2. **Allocate per-stage buffers** with `VirtualAllocExNuma` on node 0.
3. **Pin all three stage threads** to node 0 via `SetThreadGroupAffinity({.Group=0, .Mask=0xFFFFF})`.
4. Within node 0, **set ideal processors**: parse on LP0, transform on LP1, output on LP2. The scheduler will prefer these but allow migration if needed.
5. To make migration genuinely rare, use `SetThreadGroupAffinity({.Group=0, .Mask=1<<n})` — restrict to a **single LP**. Cache stays hot at the expense of unable-to-migrate-when-busy.
6. If throughput needs grow beyond what node 0 can handle, **replicate the pipeline on node 1** (allocate node-1 buffers, pin three threads to group 1 LPs). Cross-pipeline communication is zero — each pipeline is self-contained. This is the canonical "**shared-nothing**" NUMA architecture used by high-perf databases (e.g., SQL Server with `MAXDOP` per NUMA node).

---

## 24. Pitfalls

1. **`SetThreadAffinityMask` ignores group**. The 32-bit `DWORD_PTR` API operates only within the thread's current group. On a >64-LP machine, the high LPs are unreachable via this API. Use `SetThreadGroupAffinity` for anything multi-group.

2. **Affinity vs `IdealProcessor`**. `SetThreadAffinityMask` is **prescriptive** (only these LPs). `SetThreadIdealProcessor` is a **hint** (prefer this LP, but any in the affinity mask is fine). Confusing them leads to over-constrained workloads.

3. **Cross-group migration is impossible**. A thread can be moved between LPs within a group automatically; between groups requires `SetThreadGroupAffinity`. Auto-balancing across groups requires the process to be group-aware.

4. **NUMA-blind allocations are slow**. `VirtualAlloc` (without `ExNuma`) allocates from whichever node has free pages — usually the local node by first-touch, but under pressure can spill cross-node. For predictable latency, use `VirtualAllocExNuma`.

5. **Hyperthreading hides as topology**. Two SMT siblings on the same core share L1/L2 caches and execution ports. Pinning two compute-bound threads to siblings **halves throughput** compared to non-sibling LPs. Use `RelationProcessorCore` to identify sibling pairs.

6. **Hot-add changes affinity at runtime**. `SystemAffinityMask` can grow when CPUs are hot-added (rare on bare metal, common in VMs). A thread's `Affinity.Mask` is intersected with the system mask — if your code cached the pre-hot-add mask, it may miss new LPs.

7. **Core parking conceals LPs**. Windows can park (deep-sleep) idle LPs to save power. A parked LP returns from `GetSystemInfo` but the scheduler avoids it. If you pin to a parked LP, the scheduler will unpark it on demand (~100 µs latency for the first run).

8. **EcoQoS overrides affinity preference**. A thread marked EcoQoS may be scheduled on E-cores even if pinned to P-cores via affinity — affinity is a hard constraint, but EcoQoS bias affects which of the pinned LPs is preferred. Read `_KTHREAD.PowerThrottling`.

---

## 25. FAQ

**Q. Should I always pin threads to LPs?**
No. The Windows scheduler is good at placement for general workloads. Pinning makes sense only when (a) you have measured cache-miss costs are significant, (b) you have a clear NUMA topology to honor, (c) you can avoid load-imbalance scenarios. For typical app code, leave it to the scheduler.

**Q. What's the difference between `SetThreadGroupAffinity` and `SetThreadAffinityMask`?**
The `Group` variant explicitly takes `GROUP_AFFINITY {Group, Mask}` and can target any group. The `Mask` variant takes a 64-bit `DWORD_PTR` and applies to the thread's current group. On single-group systems they're equivalent; on multi-group they differ.

**Q. Can a process span groups?**
Yes since Win 10 20348 / Server 2022. Pre-that, processes were pinned to a single group at creation. Modern processes are group-aware by default; `CreateThread` can place new threads in any group based on load.

**Q. Is NUMA-awareness automatic?**
The Windows kernel is NUMA-aware (scheduler placement, memory manager). Your app is **not** automatically NUMA-aware — you must use `VirtualAllocExNuma`, `SetThreadGroupAffinity`, and `GetNumaProcessorNodeEx` to participate. Most apps ignore NUMA and rely on first-touch placement, which works adequately for small working sets.

**Q. How do I detect hybrid CPUs?**
`GetLogicalProcessorInformationEx(RelationProcessorCore)` returns `EfficiencyClass` per core. Class 0 = E-core, class 1+ = P-core. Use this to allocate latency-critical threads to P-cores and background to E-cores.

**Q. What's MMCSS?**
Multimedia Class Scheduler Service. A registered media app calls `AvSetMmThreadCharacteristics("Audio"/"Games"/etc.)` to be put in a privileged scheduling class with higher priority and CPU reservation. MMCSS is the right way to do "real-time audio" without crashing the box — it interfaces with the scheduler to guarantee minimum CPU share without RT priority.

---

## 26. Code in Practice — Variant B (`per_lp_pool.cpp`)

A pattern common in high-perf services: spawn one worker per LP, pin each, and give each worker its own NUMA-local buffer. The snippet enumerates LPs, spawns workers, pins them, and has each allocate and use a 4 MiB local buffer.

```cpp
// cl /W4 /EHsc /O2 per_lp_pool.cpp
#include <windows.h>
#include <stdio.h>
#include <vector>

struct WorkerArg {
    USHORT group;
    UCHAR  lp;
    USHORT node;
};

static DWORD WINAPI Worker(LPVOID p) {
    auto* arg = (WorkerArg*)p;

    // Pin this worker to exactly one LP
    GROUP_AFFINITY ga = {0};
    ga.Group = arg->group;
    ga.Mask  = (KAFFINITY)1ULL << arg->lp;
    SetThreadGroupAffinity(GetCurrentThread(), &ga, NULL);

    // Allocate 4 MiB on the worker's NUMA node
    void* buf = VirtualAllocExNuma(GetCurrentProcess(), NULL,
        4 * 1024 * 1024, MEM_COMMIT | MEM_RESERVE,
        PAGE_READWRITE, arg->node);

    if (!buf) {
        printf("[lp %u.%u node %u] alloc fail=%lu\n",
               arg->group, arg->lp, arg->node, GetLastError());
        return 1;
    }

    // First-touch all pages -- forces physical backing from the right node.
    memset(buf, 0xAB, 4 * 1024 * 1024);

    PROCESSOR_NUMBER pn = {0};
    GetCurrentProcessorNumberEx(&pn);
    printf("[lp %u.%u node %u] running on group=%u LP=%u buf=%p\n",
           arg->group, arg->lp, arg->node,
           pn.Group, pn.Number, buf);

    VirtualFree(buf, 0, MEM_RELEASE);
    return 0;
}

int main(void) {
    // Enumerate groups to discover all LPs
    DWORD len = 0;
    GetLogicalProcessorInformationEx(RelationGroup, NULL, &len);
    std::vector<BYTE> buf(len);
    auto* info = (SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*)buf.data();
    GetLogicalProcessorInformationEx(RelationGroup, info, &len);

    std::vector<HANDLE> handles;
    std::vector<WorkerArg> args;

    for (WORD g = 0; g < info->Group.ActiveGroupCount; ++g) {
        KAFFINITY active = info->Group.GroupInfo[g].ActiveProcessorMask;
        for (UCHAR lp = 0;
             lp < info->Group.GroupInfo[g].ActiveProcessorCount; ++lp) {
            if (!(active & ((KAFFINITY)1 << lp))) continue;
            PROCESSOR_NUMBER pn = { g, lp, 0 };
            USHORT node = 0;
            GetNumaProcessorNodeEx(&pn, &node);
            args.push_back({ g, lp, node });
        }
    }

    // Spawn after args is fully built so pointers don't move.
    for (auto& a : args) {
        HANDLE h = CreateThread(NULL, 0, Worker, &a, 0, NULL);
        if (h) handles.push_back(h);
    }
    WaitForMultipleObjects((DWORD)handles.size(), handles.data(),
                           TRUE, INFINITE);
    for (HANDLE h : handles) CloseHandle(h);
    return 0;
}
```

---

## 27. `per_lp_pool.cpp` Behaviour

On a **single-NUMA laptop** you'll see all workers report `node=0`; on a **dual-socket box** you'll see workers correctly partition: LPs 0–N/2 on node 0, N/2–N on node 1. The `VirtualAllocExNuma` call ensures each worker's 4 MiB buffer is backed by physical pages from its node's local memory bank, which is verifiable via `QueryWorkingSetEx` returning the node ID per page.

---

## 28. Version Differences

| Version | Change |
|---------|--------|
| **Win 7** | Processor Groups introduced. `SetThreadGroupAffinity` / `GetThreadGroupAffinity` added. |
| **Win 8** | NUMA-aware `KAFFINITY_EX` for per-group masks. `PROC_THREAD_ATTRIBUTE_NUMA_NODE`. |
| **Win 8.1** | Hot-add processor support solidified; `SystemAffinityMask` can grow. |
| **Win 10 1507** | `VirtualAllocExNuma` extended to support large-page allocations on specific nodes. |
| **Win 10 1607** | `_KPROCESS.HeteroSchedulingPolicy` field; first ARM big.LITTLE support. |
| **Win 10 1809** | `THREAD_POWER_THROTTLING_STATE` for per-thread EcoQoS. |
| **Win 10 2004** | `GetCurrentProcessorNumberEx` widened to support 64-bit group counts. |
| **Win 11 21H2** | Intel Thread Director integration; `KPRCB.HwClassificationFeedback`. |
| **Win 11 22H2** | `GetNumaDistance` exposed for explicit topology queries. |
| **Win 11 20348 / Server 2022** | Processes group-aware by default; new threads can pick any group at creation. |
| **Win 11 24H2** | Improved E-core preference for background workloads on Snapdragon X. |

---

## 29. Detection / Red-Team / Blue-Team

1. **Single-LP affinity on long-lived workers** — Affinity restricted to one LP on a long-lived worker is a classical CPU-pinning malware tell — the attacker wants predictable timing for crypto or anti-debug. Detection: `_KTHREAD.UserAffinity.Mask` is a single-bit value for unusual processes.

2. **Cross-group thread migration** — Exotic and almost never benign on systems with > 64 LPs. EDR rule: alert on `SetThreadGroupAffinity` calls that change `Group` field for non-system processes.

3. **NUMA-node steering for side-channel attacks** — Pinning a victim and a snooper on the same node lets the snooper observe cache state. Defense: pin sensitive workloads to dedicated nodes and isolate from co-located tenants.

4. **Core-parking abuse** — Forcing low-priority threads onto only-parked LPs to keep them dormant is unusual but documented as a power-side-channel evasion. Easy to detect: `_KTHREAD.IdealProcessor` matches a parked LP for non-power-aware code.

---

## 30. SMT Siblings and Physical-Core Enumeration

Two LPs that share a physical core (SMT siblings, "Hyper-Threading siblings" on Intel) share L1 data, L1 instruction, L2, micro-op cache, and execution port allocation. Two compute-bound threads on SMT siblings **throughput-compete**; two latency-bound threads on SMT siblings **cache-help** each other. Knowing the topology is essential for either case.

```c
// Identify sibling pairs:
DWORD len = 0;
GetLogicalProcessorInformationEx(RelationProcessorCore, NULL, &len);
auto* info = (SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*)malloc(len);
GetLogicalProcessorInformationEx(RelationProcessorCore, info, &len);

BYTE* end = (BYTE*)info + len;
for (auto* p = info; (BYTE*)p < end;
     p = (SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX*)((BYTE*)p + p->Size)) {
    if (p->Relationship != RelationProcessorCore) continue;
    // p->Processor.GroupCount = how many groups this core spans (usually 1)
    // p->Processor.GroupMask[0].Mask has the bitmask of LPs in this core
    // If two bits are set, the core has two SMT siblings.
}
```

`p->Processor.Flags & LTP_PC_SMT` indicates the core has multiple LPs (i.e., SMT is enabled). Each set bit in `GroupMask[0].Mask` is one LP of that physical core.

**Common pinning pattern** — "spread across cores, ignore siblings": for N compute threads on a system with C cores (each with 2 LPs), assign each thread to the first LP of one core. Use only N ≤ C threads to avoid sibling contention. For latency-bound work that benefits from sibling proximity, do the opposite — explicitly pin sibling pairs.

---

## 31. Core Parking and How Affinity Interacts

The Windows power manager **parks** LPs that haven't been used recently to save power. A parked LP appears in `GetSystemInfo` but has `KPRCB.IsLogicallyParked = TRUE`. The scheduler avoids parked LPs when picking destinations; if a thread is pinned to a parked LP, the manager **unparks it on demand** (~50–100 microseconds for the first run after a long park, ~1 microsecond for a short park).

Controlling parking is via **power-plan settings** (`powercfg /setacvalueindex` with the `SUB_PROCESSOR` subgroup) — useful for latency-critical workloads where the unpark latency is unacceptable. For per-process control, `PROCESS_POWER_THROTTLING_STATE` with `ProcessPowerThrottling = FALSE` keeps the process's threads off parked LPs entirely.

---

## 32. Quick Recipes

| Goal | API Call |
|------|----------|
| Restrict to LP 0 of current group | `SetThreadAffinityMask(h, 1)` |
| Restrict to all LPs of group 1 | `SetThreadGroupAffinity(h, &{Group=1, Mask=~0}, NULL)` |
| Pin to NUMA node 2's LPs | Enumerate `RelationNumaNode`, pull `GroupMask`, call `SetThreadGroupAffinity` |
| Allocate buffer on local NUMA node | `VirtualAllocExNuma(p, NULL, size, MEM_COMMIT, PAGE_READWRITE, node)` |
| Hint ideal LP | `SetThreadIdealProcessorEx(h, &{Group, Number, 0}, NULL)` |
| Force background scheduling | `SetThreadPriority(h, THREAD_MODE_BACKGROUND_BEGIN)` |
| EcoQoS | `SetThreadInformation(h, ThreadPowerThrottling, ...)` |

---

## 33. Bonus — WinDbg Commands for Affinity & NUMA

```
0: kd> !smt                                          ; SMT topology, sibling pairs
0: kd> !cpuinfo                                      ; per-LP info (group, speed, features)
0: kd> !numa                                         ; NUMA nodes → LP mapping
0: kd> dt nt!_KTHREAD @$thread UserAffinity Affinity IdealProcessor PreferredNode
0: kd> dt nt!_KTHREAD @$thread UserIdealProcessor
0: kd> dt nt!_GROUP_AFFINITY @$thread+0x18D          ; UserAffinity in detail
0: kd> dt nt!_KPROCESS @$proc Affinity ActiveGroupsMask
0: kd> dp nt!KeNumberProcessors                      ; total LP count
0: kd> dp nt!KeActiveGroupCount                      ; number of processor groups
0: kd> !running -t                                   ; which thread on which LP
0: kd> dt nt!_KPRCB @$prcb IsLogicallyParked         ; is this LP parked?
0: kd> dt nt!_KPRCB @$prcb HwClassificationFeedback  ; Thread Director class
0: kd> dt nt!_KPROCESS @$proc HeteroSchedulingPolicy  ; P/E core policy
0: kd> !topology                                     ; full topology dump (Win 11+)
```

---

## 34. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | Affinity mask | 64-bit bitmap, selects which LPs a thread can run on |
| 2 | Processor Groups | Up to 64 LPs per group; >64 LP systems need groups |
| 3 | NUMA | Multi-socket: local memory = fast, remote = 1.5×–3× slower |
| 4 | Topology API | `GetLogicalProcessorInformationEx` — Cache, Group, NumaNode, Core, Package |
| 5 | Affinity tradeoffs | Pro: cache locality. Con: load imbalance |
| 6 | APIs | 11 APIs from `SetThreadAffinityMask` to `KeQueryNodeActiveAffinity` |
| 7 | ARM64 | DynamIQ big.LITTLE → `THREAD_POWER_THROTTLING_STATE` |
| 8 | Hybrid Intel | Thread Director → `KPRCB.HwClassificationFeedback`, 4 classes |
| 9 | Inspecting | `!smt`, `!cpuinfo`, `!numa` in WinDbg |
| 10 | Practical patterns | Per-CPU pool, NUMA-aware pool, avoid HT sibling contention |
| 11 | `numa_pin.cpp` | Discover NUMA node → pin to node's LPs → `SetThreadGroupAffinity` |
| 12 | `_KTHREAD` fields | `UserAffinity`, `Affinity`, `IdealProcessor`, `PreferredNode` |
| 13 | `_GROUP_AFFINITY` | `{Mask, Group, Reserved}` — one group's 64-bit mask |
| 14 | `_KPROCESS` fields | `_KAFFINITY_EX` array + `ActiveGroupsMask` |
| 15 | Field relationships | `Affinity = UserAffinity & SystemAffinity`; `IdealProcessor` = hint |
| 16 | `KAFFINITY` semantics | `ULONG_PTR`, covers one group; multi-group = `GROUP_AFFINITY` |
| 17 | Group anatomy | Per-group `KPRCB.ReadyListHead[]`, no cross-group queues |
| 18 | `KiSelectIdealProcessor` | Scoring: ideal +10, sibling +5, idle +8, NUMA +3, HwClass +4 |
| 19 | NUMA detail | Page allocation (node hint) + first-touch placement |
| 20 | Heterogeneous scheduling | `KHeteroPolicy*` enums, `THREAD_POWER_THROTTLING_STATE` |
| 21 | Worked example | Dual-socket Xeon, 3-stage pipeline, shared-nothing NUMA arch |
| 22 | Pitfalls | 8 items: group-0 only API, affinity vs ideal, cross-group impossible, NUMA-blind, HT siblings, hot-add, parking, EcoQoS |
| 23 | FAQ | 6 Q&A: pin?, group vs mask, span groups?, NUMA auto?, hybrid detect?, MMCSS? |
| 24 | `per_lp_pool.cpp` | 1 worker per LP, `VirtualAllocExNuma` per-node buffers |
| 25 | Version differences | 11 entries: Win 7 through Win 11 24H2 |
| 26 | Detection | 4 signals: single-LP pin, cross-group migration, NUMA side-channel, parking abuse |
| 27 | SMT siblings | `RelationProcessorCore` + `LTP_PC_SMT` flag; spread vs sibling pin |
| 28 | Core parking | `KPRCB.IsLogicallyParked`; unpark latency 50–100 µs; `powercfg` control |
| 29 | Quick recipes | 7-row table: LP restrict, group pin, NUMA alloc, ideal hint, EcoQoS |

![Affinity, Groups & NUMA Overview](assets/Lesson-07-affinity-groups-numa-overview.svg)

![Detection, Versions & Recipes](assets/Lesson-07-detection-versions-recipes.svg)
