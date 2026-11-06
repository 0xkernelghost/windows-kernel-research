# Lesson 01 — Virtual Address Space (x64)

> **Module 4 — Memory Management**
> Understand the canonical x64 VAS — user vs kernel halves, the non-canonical hole, and which regions live where.

---

## 1. 48-bit Canonical VAS

x64 uses 48-bit virtual addresses (LA48), giving **256 TB total**. Hardware requires **canonical form**: bits 47..63 must all be 0 OR all be 1 — anything else triggers **#GP**.

This splits the address space into two halves with a non-canonical hole in the middle:

- **User half:** `0x0000_0000_0000_0000` to `0x0000_7FFF_FFFF_FFFF` (128 TB).
- **Non-canonical hole:** `0x0000_8000_0000_0000` to `0xFFFF_7FFF_FFFF_FFFF` — invalid.
- **Kernel half:** `0xFFFF_8000_0000_0000` to `0xFFFF_FFFF_FFFF_FFFF` (128 TB).

**LA57** (5-level paging, Win 10 1809+ on Ice Lake+) extends to 57-bit, adding a layer (PML5) — gives **128 PB total**.

The canonical-form requirement is a hardware sign-extension check done before any page-walk: the CPU computes `addr[63:47]` and faults with `#GP(0)` if those bits are not all-0 or all-1. This is what gives Mm a guaranteed always-invalid range to keep the two halves administratively separate without wasting PML4 entries — there is literally no PML4 slot that could ever route a non-canonical VA. The kernel takes advantage by reserving the top 256 PML4 entries (`0x100..0x1FF`) for the kernel half and the bottom 256 (`0x000..0x0FF`) for user. `nt!MmHighestUserAddress` is exposed at boot as `0x7FFFFFFEFFFF` (one page below the half-boundary) so that even a maximally-aligned user allocation cannot accidentally produce a canonical kernel pointer through pointer arithmetic.

When LA57 is active, Mm decides at boot whether the system runs 5-level (`ntkrla57.exe`) based on `CPUID.07h.0.ECX[16]` and the `INCREASEUSERVA` BCD knob. The user half then runs to `0x00FF_FFFF_FFFF_FFFF` (64 PB) but most images, ASLR slots and the loader still pack into the low 128 TB to keep DLL pointer math 48-bit-clean.

---

## 2. User Half Regions

```
0x0                                  null page (PAGE_NOACCESS)
0x10000                              UserMin — first usable VA
0x140000000+                         EXE base (ASLR)
0x7FF0_0000_0000+                    DLL space (ntdll, kernel32, user32, ...)
... heap, stacks, mappings, ...
0x7FFE_0000                          KUSER_SHARED_DATA (read-only mapping, fixed)
0x7FFF_FFFF_FFFF                     UserMax
```

**`KUSER_SHARED_DATA`** is a shared read-only page mapped at the same VA in every process. Contains:

- `SystemTime` (no syscall to read).
- `TickCount`.
- `NtMajorVersion`, `NtMinorVersion`.
- `SystemCall` flag (1 = use Hyper-V hypercall path).

Used by `GetTickCount`, `GetSystemTime`, etc. — saves a syscall.

---

## 3. Kernel Half Regions

```
0xFFFF_8000_0000_0000                kernel start
PML4 self-map / hyperspace
PFN database (~8 GB for 64 GB RAM, 30 bytes/page)
System PTEs (for transient I/O mappings)
NonPagedPool (NPP / NPP-NX)
PagedPool
SystemCache (for Cache Manager)
HAL heap, ntoskrnl, drivers (PsLoadedModuleList)
Session space (per-session: win32k.sys, GDI/USER objects)
HyperSpace (per-process kernel mapping)
```

The kernel is the same in every process — same mapping. Switching processes (CR3 change) doesn't affect kernel addresses.

---

## 4. WoW64

A 32-bit process under WoW64 sees only the low **4 GB** as user VAS (or 2 GB without `/LARGEADDRESSAWARE` in PE header). Kernel sees full 128 TB.

---

## 5. ARM64

Same model — 48-bit canonical, two halves. `TTBR0` for user, `TTBR1` for kernel. No "non-canonical hole" — instead, ARM splits via TTBR.

---

## 6. ASLR (Address Space Layout Randomization)

Win Vista+ randomizes:

- **Image base** (when PE has `IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE`).
- **Stack base.**
- **Heap base.**
- **Kernel base** (kASLR — Win 10+).

Bits of entropy: typically **14-19 bits** on user, fewer on kernel. Information disclosure vulnerabilities defeat ASLR.

---

## 7. Inspecting

```
0: kd> dx Debugger.Sessions[0].Processes[1234].Environment
0: kd> !vm 1                  ; system-wide VAS summary
0: kd> !address               ; per-process VA regions
0: kd> dq nt!MmHighestUserAddress L1
```

User-mode self:

```c
SYSTEM_INFO si;
GetNativeSystemInfo(&si);
printf("MinAddr=%p MaxAddr=%p PageSize=%lx\n",
    si.lpMinimumApplicationAddress,
    si.lpMaximumApplicationAddress,
    si.dwPageSize);
```

---

## 8. Practical Implications

- **For shellcode:** assume nothing about specific addresses. Use ASLR-tolerant techniques (PEB walking).
- **For drivers:** never assume kernel layout — query via `MmGetSystemRoutineAddress` etc.
- **For mappings:** shared sections appear at potentially different VAs in different processes (each process has its own mapping).

---

## 9. 4-Level vs 5-Level Paging — The Index Split

The canonical 48-bit VA is sliced into six fields by the MMU. Each level reads nine bits of the VA to index a 512-entry, 4 KB table; the bottom 12 bits address inside the 4 KB page. With LA57 the MMU consumes nine more bits at the top for the PML5 level, which pushes the canonical sign-extension boundary from bit 47 to bit 56.

### 4-level (LA48) — 256 TB total

```
 63                              47           39           30           21           12          0
 |  sign-ext (all 0 or all 1)   | PML4 (9b)  | PDPT (9b) | PD   (9b)  | PT   (9b)  | offset 12b |
```

### 5-level (LA57) — 128 PB total

```
 63                          56              47           39           30           21          12         0
 |  sign-ext (all 0 / all 1)| PML5 (9b)     | PML4 (9b)  | PDPT (9b)  | PD   (9b)  | PT   (9b)  | offset 12 |
```

The kernel selects 4-level or 5-level at boot through `KiSystemStartup` → `KiInitializeKernel` based on CPUID and the `INCREASEUSERVA` BCD knob. The 5-level path lives in a different kernel image (`ntkrla57.exe`) and `nt!MmVirtualBias` records the level so VAD insertion and `MiGetNextNode` can clamp child VPNs to the right canonical limit. Both halves of the VAS scale linearly with the level — at LA57 the user half reaches `0x00FF_FFFF_FFFF_FFFF` and the kernel half starts at `0xFF00_0000_0000_0000`.

The reason every level happens to be exactly nine bits is the 4 KB page-table size constraint: `4096 bytes / 8 bytes per entry = 512 entries = 2^9`. If Intel had picked 16 KB pages the levels would be eleven bits each and the address space would balloon further; that is exactly what happened on ARM64 in `TCR_EL1.TG0=2` mode, where Windows on ARM still uses 4 KB pages for compatibility but the hardware would allow up to 52-bit VAs at 64 KB granule.

---

## 10. Canonical-Form Enforcement

The CPU's canonical check happens before the page walk. The exact rule for LA48 is: the upper 17 bits (`addr[63:47]`) must all match — i.e. `addr[63:47]` is `0x0000` or `0x1FFFF`. Anything else faults with `#GP(0)` regardless of whether a PML4 entry would have routed it. This is the hardware mechanism Mm leans on for the kernel/user split: no software in any privilege level can construct a "canonical" pointer that crosses the boundary, because the boundary itself is hardware-rejected.

A consequence is that pointer arithmetic across the hole is poison. The compiler is free to use `LEA` to compute `base + offset` and `LEA` does not fault. If offset overshoots and produces a non-canonical address, the bug is silent until the next dereference, at which point the trap frame's `FaultAddr` is the non-canonical value and the error code's bit 3 (R) is set — that R bit is the easiest signal in a crash dump that the bug is "pointer crossed the canonical boundary" rather than the more common "page not present".

| VA bit pattern | Canonical? | Half | Notes |
|---------------|-----------|------|-------|
| `0x0000_0000_0000_xxxx` | yes | user | bottom of user VAS |
| `0x0000_7FFF_xxxx_xxxx` | yes | user | top of user VAS |
| `0x0000_8000_0000_0000` | no | hole | first non-canonical address |
| `0xFFFF_7FFF_FFFF_FFFF` | no | hole | last non-canonical address |
| `0xFFFF_8000_0000_0000` | yes | kernel | start of kernel VAS |
| `0xFFFF_F780_0000_0000` | yes | kernel | self-map base (`MmPteBase`) |
| `0xFFFF_FFFF_8000_0000` | yes | kernel | typical ntoskrnl base after KASLR |

---

## 11. KASLR — Per-Boot Kernel Base

`MiInitializeKernelAndSystemPages` randomizes the kernel base at every boot using `KeAslrSeed` derived from the TSC + RNG. The kernel image typically lands somewhere in `0xFFFF_F800_0000_0000` to `0xFFFF_F800_8000_0000` with about **17 bits of entropy** on Win 10+. Adjacent kernel structures (`PsLoadedModuleList`, `nt!MmPfnDatabase`, `nt!KiServiceTable`) are placed at fixed offsets from the image, so leaking any one of them yields the rest.

Drivers loaded by `IoLoadDriver` are also randomized but separately from the kernel — each driver image has its own ASLR slide. This is why kernel exploit chains need at least one info-leak per module they want to call into; chaining ntoskrnl + win32k + ndis.sys requires three leaks unless a single primitive lets you read `PsLoadedModuleList`.

To read the current bias from a privileged user-mode probe:

```c
// requires SeDebugPrivilege; SystemModuleInformation = 11
ULONG sz = 0;
NtQuerySystemInformation(SystemModuleInformation, NULL, 0, &sz);
PVOID buf = HeapAlloc(GetProcessHeap(), 0, sz);
NtQuerySystemInformation(SystemModuleInformation, buf, sz, &sz);
// buf->Modules[0].ImageBase = current ntoskrnl base (KASLR'd)
```

`SystemModuleInformation` is deliberately gated on the integrity level — a Medium-IL process gets `STATUS_ACCESS_DENIED` since Win 8.1 to avoid trivial KASLR leaks via `NtQuerySystemInformation`. The blue-team detection here is exactly that call from a non-System process — ETW provider `Microsoft-Windows-Kernel-General` event 76 covers it.

---

## 12. Self-Map (Recursive PTE)

Windows uses the classic recursive-PTE trick to make page tables addressable as ordinary VAs. PML4 entry `0x1ED` points to the PML4 itself; this means walking the page table four times lands you at any PTE, three times at any PDE, two times at any PPE, once at the PXE. The base addresses are exposed as:

```
nt!MmPteBase     = 0xFFFF_F680_0000_0000   ; PTE for any VA = MmPteBase + (VA>>12)*8
nt!MmPdeBase     = 0xFFFF_F6FB_4000_0000   ; PDE for any VA = MmPdeBase + (VA>>21)*8
nt!MmPpeBase     = 0xFFFF_F6FB_7DA0_0000   ; PPE for any VA = MmPpeBase + (VA>>30)*8
nt!MmPxeBase     = 0xFFFF_F6FB_7DBE_D000   ; PXE for any VA = MmPxeBase + (VA>>39)*8
```

The self-map address itself is randomized on Win 10+ — `MmPteBase` changes per boot inside a fixed slot of the kernel half. The base is a global the kernel reads to compute `!pte` output; once you have it, the page-walk in `MmAccessFault` becomes a single subtract + shift + dereference rather than four separate table reads.

---

## 13. Architecture Differences

| Arch | VA bits | Halves | Per-arch detail |
|------|---------|--------|----------------|
| x64 (LA48) | 48 | non-canonical hole at bits 47..63 | classic x64; canonical check is #GP |
| x64 (LA57) | 57 | hole at bits 56..63 | Ice Lake+; CR4.LA57=1; ntkrla57.exe |
| ARM64 | 48 (or 52 at 64K granule) | TTBR0_EL1 (user) / TTBR1_EL1 (kernel) | no hole; halves selected by VA bit 63 routing to a TTBR |
| ARM64EC | 48 | same as ARM64 | x64 user code emulated; system VAs are ARM64 |

On ARM64 the kernel and user halves do not share a single page-table root: `TTBR0_EL1` is per-process (gets swapped on context switch) and `TTBR1_EL1` is the global kernel root. The hardware picks which TTBR to use by inspecting bit 63 of the VA. There is no canonical-form check; bits between the supported VA size and bit 63 are simply ignored when `TCR_EL1.TBI{0,1}` is set, which is how ARM64 implements top-byte ignore for tagged pointers (MTE uses bits 56..59).

---

## 14. ARM64EC Layout

ARM64EC processes run x64 user code under emulation alongside ARM64 native code. The user VAS still looks 48-bit canonical x64 to the emulated x64 image (so `mov rax, qword ptr [0x7fff...]` works), but Mm tracks a per-VAD `ImageMachine` field telling `MiResolveImageReferences` which CHPE pages to bind. Two threads in the same process can be x64-emulated and ARM64-native respectively, and they share the same VAD tree.

---

## 15. User Half — Fixed VAs

A handful of user-mode VAs are not ASLR-randomized:

| VA | Region | Notes |
|----|--------|-------|
| `0x00000000_00000000` | NULL guard | always `PAGE_NOACCESS`, traps NULL deref |
| `0x00000000_00010000` | `lpMinimumApplicationAddress` | first allocatable VA, 64 KB-aligned |
| `0x7FFE_0000` | `KUSER_SHARED_DATA` | read-only system page (still ASLR-immune for compat) |
| `0x7FFF_0000` | Hypercall page (HVCI hosts) | hypervisor's call gate |
| `0x7FFF_FFFE_FFFF` | `lpMaximumApplicationAddress` | one page below half boundary |

`KUSER_SHARED_DATA` is the most important of these. It is a single page mapped read-only at the same VA in every process — kernel-writable, user-readable — used to publish time, version, and feature flags without a syscall. Reading `SharedUserData->TickCount` is a memory load; `GetTickCount()` is exactly that load.

```c
typedef struct _KUSER_SHARED_DATA {
    ULONG TickCountLow;
    ULONG TickCountMultiplier;
    volatile KSYSTEM_TIME InterruptTime;
    volatile KSYSTEM_TIME SystemTime;
    volatile KSYSTEM_TIME TimeZoneBias;
    USHORT ImageNumberLow;
    USHORT ImageNumberHigh;
    WCHAR  NtSystemRoot[260];
    ULONG MaxStackTraceDepth;
    ULONG CryptoExponent;
    ULONG TimeZoneId;
    ULONG LargePageMinimum;
    /* ... many more ... */
    ULONG NtMajorVersion;
    ULONG NtMinorVersion;
    BOOLEAN ProcessorFeatures[64];
    /* ... */
} KUSER_SHARED_DATA;
#define USER_SHARED_DATA ((KUSER_SHARED_DATA*)0x7FFE0000)
```

Malware loves `USER_SHARED_DATA` for AV evasion: reading `NtMajorVersion`, `ProcessorFeatures[]`, or `TickCount` to fingerprint Windows version and sandbox uptime never crosses the syscall boundary, which means no kernel ETW trace.

---

## 16. VAS Layout by Windows Version

| Version | x64 user max | KASLR entropy | LA57 supported | Notes |
|---------|-------------|---------------|----------------|-------|
| Win 7 SP1 | 8 TB | 9 bits | no | early HE-ASLR, kernel base fixed-ish |
| Win 8 | 128 TB | 13 bits | no | full 128 TB user VAS |
| Win 8.1 | 128 TB | 17 bits | no | CFG bitmap region appears |
| Win 10 1507 | 128 TB | 17 bits | no | KASLR per-boot, Mm `MmHighestUserAddress` stabilizes |
| Win 10 1809 | 128 TB (LA48) / 128 PB (LA57) | 18 bits | yes (Ice Lake+) | LA57 disabled by default in production |
| Win 11 | same | 19 bits | yes | LA57 still off by default; CET in user-mode |
| Server 2022 | same | 19 bits | yes (opt-in) | `bcdedit /set increaseuserva` retired |

LA57 is largely a server feature — desktop SKUs still ship with 4-level paging because the cost of an extra walk level on every TLB miss is non-trivial and very few user workloads need >128 TB. You can confirm at runtime with `IsProcessorFeaturePresent(PF_USER_LARGE_PAGE_SIZE_AVAILABLE)` plus a CPUID check on `0x7.0.ECX[16]`.

---

## 17. Code in Practice — `vas_info.cpp`

`GetSystemInfo` (or `GetNativeSystemInfo` on WoW64) returns the cached `KSYSTEM_INFO` populated at boot from Mm globals — `MmHighestUserAddress`, `MmSystemRangeStart`, `MmAllocationGranularity` and the CPU page size. The snippet below prints them next to the boundary that ASLR can reach for user images, so you can see directly how much VA the loader is randomizing inside.

```cpp
// cl /W4 /EHsc vas_info.cpp
#include <windows.h>
#include <stdio.h>

int main(void) {
    SYSTEM_INFO si;
    GetNativeSystemInfo(&si);

    printf("PageSize             = 0x%08lX (%lu bytes)\n",
           si.dwPageSize, si.dwPageSize);
    printf("AllocationGranularity= 0x%08lX (%lu bytes)\n",
           si.dwAllocationGranularity, si.dwAllocationGranularity);
    printf("MinimumApplicationVA = %p\n", si.lpMinimumApplicationAddress);
    printf("MaximumApplicationVA = %p\n", si.lpMaximumApplicationAddress);
    printf("NumberOfProcessors   = %lu\n", si.dwNumberOfProcessors);
    printf("ProcessorArchitecture= %u\n", si.wProcessorArchitecture);

    SIZE_T userSpan =
        (SIZE_T)si.lpMaximumApplicationAddress -
        (SIZE_T)si.lpMinimumApplicationAddress;
    printf("User VA span         = 0x%016zX bytes (~%zu TB)\n",
           userSpan, userSpan >> 40);
    return 0;
}
```

Observe that `lpMinimumApplicationAddress` is `0x10000` (the 64 KB allocation-granularity boundary above the always-`PAGE_NOACCESS` null region), and `lpMaximumApplicationAddress` is one page short of the 128 TB boundary. The allocation granularity is `0x10000` — distinct from the 4 KB page size — and any `VirtualAlloc` base address must respect it, which is why every VAD starts on a 64 KB boundary.

---

## 18. Mm Globals You Should Know

ntoskrnl exposes a small set of globals that completely describe the VAS shape; once you can read them (kernel debugger, or via a driver) you can reconstruct the entire layout without guessing.

| Symbol | Type | Meaning |
|--------|------|---------|
| `nt!MmHighestUserAddress` | `PVOID` | top of user half, e.g. `0x7FFFFFFEFFFF` |
| `nt!MmSystemRangeStart` | `PVOID` | start of kernel half, e.g. `0xFFFF800000000000` |
| `nt!MmUserProbeAddress` | `ULONG_PTR` | guard used by `ProbeForRead`/`ProbeForWrite` |
| `nt!MmHighSectionBase` | `PVOID` | top VA for image section placement |
| `nt!MmAllocationGranularity` | `ULONG` | `0x10000` always |
| `nt!MmPteBase` | `PMMPTE` | self-map PTE base (KASLR'd) |
| `nt!MmPdeBase` | `PMMPTE` | self-map PDE base |
| `nt!MmPpeBase` | `PMMPTE` | self-map PPE base |
| `nt!MmPxeBase` | `PMMPTE` | self-map PXE base (PML4-of-PML4) |
| `nt!MmPagedPoolStart` | `PVOID` | start of paged pool, KASLR'd |
| `nt!MmNonPagedPoolStart` | `PVOID` | start of non-paged pool |
| `nt!MmPfnDatabase` | `PMMPFN` | base of the PFN array |
| `nt!KdpDebuggerDataListHead` | `LIST_ENTRY` | references the KDBG block, which aggregates many of the above for `!ddinfo` |

The KDBG block is what livekd and volatility walk to bootstrap a memory analysis session against a crash dump. Knowing it exists is half the trick of identifying KASLR slides from a raw memory image — you find the kernel image by searching for the MZ header preceded by the matching KDBG tag (KDBG is `0x4742444B`).

---

## 19. Worked Example — `MEM_RESERVE` Step-by-Step

Let's trace a `VirtualAlloc(NULL, 1ULL << 30, MEM_RESERVE, PAGE_NOACCESS)` call from user mode to VAD insertion, end-to-end.

1. `kernelbase!VirtualAlloc` rewrites the call as `kernelbase!VirtualAllocEx(GetCurrentProcess(), NULL, sz, MEM_RESERVE, PAGE_NOACCESS)`.
2. `VirtualAllocEx` thunks into `ntdll!NtAllocateVirtualMemory(hProc, &base, ZeroBits=0, &size, MEM_RESERVE, PAGE_NOACCESS)`. The `ZeroBits` arg is the maximum number of high bits that must be zero — used to constrain ASLR placement for high-entropy callers.
3. The syscall transitions to kernel; `nt!NtAllocateVirtualMemory` validates arguments, opens the process via `ObReferenceObjectByHandle`, and acquires the target's `AddressCreationLock` push-lock.
4. Control flows to `nt!MiAllocateVirtualMemory`, which calls `MiPickVadAddress` to find a free VPN range of the requested size, 64 KB-aligned, respecting `MEM_TOP_DOWN` if set. `MiPickVadAddress` runs an AVL traversal of `EPROCESS.VadRoot` to find the first hole large enough.
5. With a base picked, `MiAllocateVad` allocates a `_MMVAD_SHORT` from the dedicated `Vad` pool tag. The fields are filled in:
   - `VadNode.RtlBalancedNode = {}`
   - `StartingVpn = base >> 12`, `EndingVpn = (base + size - 1) >> 12`
   - `u.VadFlags.VadType = VadNone` (private)
   - `u.VadFlags.Protection = MM_NOACCESS` (encoded form of `PAGE_NOACCESS`)
   - `u.VadFlags.MemCommit = 0` (reserve only)
6. `MiInsertVad` inserts the node into the tree (`RtlRbInsertNodeEx`), updates `EPROCESS.VadHint`, and rebalances if depth changes. No page tables are populated — the PML4/PDPT/PD entries for the new region are still zero.
7. The call returns; user-mode sees the base address. A subsequent fault on any VA inside this range will find the VAD with `Valid=0`, `Protection=NoAccess`, and raise `STATUS_ACCESS_VIOLATION` immediately.

If the same call had used `MEM_RESERVE | MEM_COMMIT`, step 6 would be followed by `MiCommitVadCharges` (charge commit to the process and system) and `MiPopulateVaForCommit` (allocate intermediate page-table pages and fill the leaf PTEs as demand-zero). The VAD's `MemCommit=1` and every PTE in the range becomes a software demand-zero PTE. Still no physical pages — those come on first touch.

---

## 20. Pitfalls

1. **64 KB granularity blocking small allocations.** `VirtualAlloc` always rounds up to 64 KB, so allocating 1024 bytes wastes 63 KB of VA. Use the heap (`HeapAlloc`) for small allocations.

2. **Reserving without committing forgets the commit charge.** Reserve-only allocations don't impact `MmTotalCommittedPages`; you must `MEM_COMMIT` before access or get `STATUS_ACCESS_VIOLATION`.

3. **`MEM_TOP_DOWN` is slow.** It forces `MiPickVadAddress` to walk the VAD tree from the top, which is O(n) in pathological cases — fine for one allocation, terrible if you do it in a loop.

4. **WoW64 processes see 4 GB, not 2 GB by default.** Only matters when `/LARGEADDRESSAWARE` is not set in the PE header.

5. **Pointer arithmetic across the canonical hole is undefined.** `base + 0x8000_0000_0000` from a user pointer produces a non-canonical address; the trap is on the next dereference, not the arithmetic.

6. **`KUSER_SHARED_DATA` is fixed VA but not in WoW64 the same way.** On WoW64, the 32-bit `KUSER_SHARED_DATA` is at `0x7FFE0000` while the 64-bit one is also at `0x7FFE0000` in the same process — they overlap. Read carefully.

7. **LA57 can break code that assumes 48-bit VAs.** Code that uses bits 47..63 as tag bits (LuaJIT, V8) will silently corrupt on 5-level systems.

---

## 21. Per-Process State — `EPROCESS.Vm` and `MmProcessAddresses`

Every process carries a `_MMSUPPORT_FULL` block embedded inside `_EPROCESS.Vm`. This block is the per-process anchor for the VAS:

```
_MMSUPPORT_FULL (selected fields)
  WorkingSetMutex          : KGUARDED_MUTEX
  PageFaultCount           : ULONG
  PeakWorkingSetSize       : SIZE_T
  MinimumWorkingSetSize    : SIZE_T
  MaximumWorkingSetSize    : SIZE_T
  WorkingSetSize           : SIZE_T
  VmWorkingSetList         : PMMWSL
  WorkingSetExpansionLinks : LIST_ENTRY
  AddressCreationLock      : EX_PUSH_LOCK
  WorkingSetLock           : EX_PUSH_LOCK
  Flags                    : MMSUPPORT_FLAGS
```

`AddressCreationLock` serializes every VAD mutation; `WorkingSetLock` serializes every PTE state transition that involves the working set list. Concurrent `VirtualAlloc` from two threads in the same process serializes inside the kernel on `AddressCreationLock`, which is why heap allocators front-load big reservations rather than calling `VirtualAlloc` per allocation.

The system also keeps a global `MmProcessList` (anchored at `nt!MmProcessList`) linking every process's `_MMSUPPORT_FULL` via `WorkingSetExpansionLinks`. The balance set manager walks this list looking for trim candidates when memory pressure rises.

---

## 22. Page-Table Accounting

Each process owns the page tables for its user half. On `MEM_COMMIT` the kernel allocates intermediate page-table pages as needed:

| Level | Covers per entry | Pages per process at full coverage |
|-------|-----------------|-----------------------------------|
| PML4 | 512 GB | 1 (always allocated) |
| PDPT | 1 GB | up to 512 (one per touched PML4 slot) |
| PD | 2 MB | up to 256 K |
| PT | 4 KB | up to 128 M |

The kernel half's page tables are shared — every process has the same kernel PML4 entries (slots `0x100..0x1FF`), so the kernel half costs nothing extra per process. Process creation cost on Windows is dominated by copying the parent's kernel PML4 entries into the new process's CR3 root, which is why `CreateProcess` is heavier than `pthread_create`.

The page tables themselves consume memory: a process touching the entire user half could in theory require ~512 MB of page-table pages, but in practice a typical process holds 1-4 MB of page tables (only PDPT/PD/PT pages for VAs that are actually committed). `EPROCESS.Vm.PageTableCount` tracks this.

---

## 23. Manual VAS Reconstruction via `NtQueryVirtualMemory`

You can build a complete map of any accessible process's VAS without WinDbg by issuing `NtQueryVirtualMemory(MemoryBasicInformation)` in a loop. The class `MemoryRegionInformation` (Win 10 1709+) is more interesting — it returns the VAD-level allocation base and size rather than the per-protection-run split that `MemoryBasicInformation` gives.

```cpp
// cl /W4 /EHsc vas_map.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>
#pragma comment(lib, "ntdll.lib")

typedef enum {
    MemoryBasicInformation = 0,
    MemoryRegionInformation = 2,
    MemoryWorkingSetExInformation = 4,
    MemoryImageInformation = 6
} MEMORY_INFORMATION_CLASS;

typedef struct _MEMORY_REGION_INFORMATION {
    PVOID AllocationBase;
    ULONG AllocationProtect;
    ULONG RegionType;
    SIZE_T RegionSize;
    SIZE_T CommitSize;
    ULONG_PTR PartitionId;
    ULONG_PTR NodePreference;
} MEMORY_REGION_INFORMATION;

EXTERN_C NTSTATUS NTAPI NtQueryVirtualMemory(
    HANDLE, PVOID, MEMORY_INFORMATION_CLASS, PVOID, SIZE_T, PSIZE_T);

int main(int argc, char** argv) {
    DWORD pid = (argc > 1) ? strtoul(argv[1], NULL, 0) : GetCurrentProcessId();
    HANDLE hp = OpenProcess(PROCESS_QUERY_INFORMATION |
                            PROCESS_VM_READ, FALSE, pid);
    if (!hp) { printf("OpenProcess: %lu\n", GetLastError()); return 1; }

    PBYTE addr = NULL;
    MEMORY_REGION_INFORMATION ri;
    SIZE_T ret;
    while (NtQueryVirtualMemory(hp, addr, MemoryRegionInformation,
                                &ri, sizeof(ri), &ret) >= 0) {
        printf("base=%p  size=%012zx  commit=%012zx  type=%08lx  prot=%08lx\n",
               ri.AllocationBase, ri.RegionSize, ri.CommitSize,
               ri.RegionType, ri.AllocationProtect);
        addr = (PBYTE)ri.AllocationBase + ri.RegionSize;
        if (addr < (PBYTE)ri.AllocationBase) break;
    }
    CloseHandle(hp);
    return 0;
}
```

The `RegionType` field exposes flags Win32 hides: `MEM_PRIVATE`, `MEM_MAPPED`, `MEM_IMAGE`, `MEM_SOFTWARE_ENCLAVE` (SGX), `MEM_PHYSICAL`, `MEM_LARGE_PAGES`, `MEM_RESERVE_PLACEHOLDER`. Walking with `MemoryRegionInformation` is also faster than `MemoryBasicInformation` because each iteration covers an entire VAD instead of the smallest protection run.

---

## 24. Detection — KASLR Slide Leak via `SystemModuleInformation`

A common red-team trick is to query `NtQuerySystemInformation(SystemModuleInformation)` from a Medium-IL process and check whether the call succeeds. On a hardened system it returns `STATUS_ACCESS_DENIED`; on a misconfigured one (or any pre-8.1 system) the array starts with `ntoskrnl.exe` and `ImageBase` is the current KASLR slide.

The blue-team perspective: ETW provider `Microsoft-Windows-Kernel-Audit-API-Calls` (provider GUID `e02a841c-75a3-4fa7-afc8-ae09cf9b7f23`) emits event ID 1 whenever an unsanctioned `NtQuerySystemInformation` class is queried from non-System integrity. Some EDRs additionally hook `NtQuerySystemInformation` in user-mode to zero the `ImageBase` field for classes 11 (modules) and 22 (pool tags) before returning.

---

## 25. FAQ

**Q: Why 64 KB allocation granularity instead of 4 KB?**

A: Historical compatibility with Alpha AXP, which had 8 KB pages but 64 KB allocation granularity for `MapViewOfFile`. Windows kept it portable across architectures so that section mappings (which must align to 64 KB on all platforms) work uniformly. Internally PTEs are still per-page; the granularity only applies to `VirtualAlloc` base picking.

**Q: Can I read kernel addresses from user-mode if I know the KASLR slide?**

A: No. The user-mode CR3 has the kernel PML4 entries marked `Owner=0` (supervisor), so a user-mode access faults with `#PF.U=1` and bit 2 of the error code identifies it as user-mode-to-kernel access. KPTI further isolates by giving user-mode a CR3 with kernel entries removed entirely.

**Q: Why does `IsBadReadPtr` exist if I have ASLR?**

A: Don't use it. `IsBadReadPtr` is racy (the page can be unmapped between the check and the use), it serializes against the address-creation lock, and it suppresses access violations rather than letting SEH handle them properly. Use `__try/__except` instead.

**Q: How does ASLR interact with hibernation?**

A: On hibernate the kernel writes the page tables to `hiberfil.sys` along with all of RAM. On resume, the same ASLR slide is restored — KASLR does not re-randomize on resume from hibernation. Only a cold boot re-rolls KASLR. This is why analyzing a hibernation file can leak the KASLR slide of the running system if you can read `hiberfil.sys`.

**Q: Are there VAs that can never be allocated?**

A: Yes — the first 64 KB (`0..0xFFFF`) is permanently `PAGE_NOACCESS` to catch null-pointer derefs (technically `MmHighestUserAddress` enforces this via the VAD layer rejecting any reserve below `0x10000`). The non-canonical hole is hardware-impossible. The top page of the user half is also reserved to avoid pointer overflow into the kernel half.

**Q: How is the kernel half kept consistent across processes if each process has its own CR3?**

A: When a process is created, `MmCreateProcessAddressSpace` clones the parent's kernel PML4 entries into the new CR3. Since the kernel half PML4 entries point to shared PDPT pages, every process ends up with identical kernel-half translations without copying the lower levels. Updates to the kernel half (e.g. growing the paged pool) walk every active CR3 to keep them coherent — `nt!MmCopyKernelPageDirectoryEntries` is the routine.

**Q: Does Hyper-V change the VAS shape?**

A: Yes, subtly. With VBS/HVCI enabled, the host OS runs inside VTL0 with a second-level page table (SLAT/EPT) managed by the hypervisor. The guest CR3 still points to a regular PML4, but every translation also goes through EPT before reaching physical RAM. KASLR is unchanged; what's new is that kernel pages can be marked NX at the EPT level, which is how HVCI enforces "no kernel write+exec" even against a compromised kernel.

---

## 26. Memory Partitions (Win 10 1809+)

Windows supports memory partitions — disjoint physical-page pools for isolating workloads (containers, Hyper-V root, game mode). The API is `CreatePartition`, `MapUserPhysicalPagesScatter`, and per-partition `NtAllocateVirtualMemoryEx`. The VAS shape per process is unchanged; the partition only affects which physical pages back the VAs.

For most user-mode developers this is invisible — the default partition holds all RAM. Server SKUs use it for "memory islands" giving containers fixed RAM quotas without paging contention. The kernel global `nt!MiPartitionList` enumerates the partitions; each has its own PFN sub-database and its own balance-set manager state.

---

## 27. ASLR — Entropy Budget Breakdown

The total ASLR entropy a defender can rely on is not the sum of every randomized region; it's the entropy of the weakest one the attacker can target. Typical Win 10/11 budgets:

| Region | Entropy (bits) | Notes |
|--------|---------------|-------|
| EXE image base | 17-19 | depends on `DYNAMIC_BASE` + `HIGH_ENTROPY_VA` |
| DLL image base | 19 | shared system-wide, per-boot |
| Process heap base | 5 | randomized inside a fixed slot |
| Thread stack base | 14 | per-thread random in a 64 KB-aligned slot |
| TEB / PEB | 12 | bottom-up randomization |
| Kernel base | 17-19 | per-boot KASLR |
| HAL base | independent | own slide |

The "DLLs are randomized per boot, not per process" rule is critical: every process on the system sees `ntdll.dll` at the same base, so an info-leak in any process leaks the base for all of them. Microsoft has explored per-process DLL randomization (Arbitrary Code Guard + CFG bitmap relocation) but the cost is paid in working-set sharing — DLLs at different VAs in different processes cannot share physical pages.

---

## 28. Context Switch — CR3 Swap

On every context switch between threads of different processes, `SwapContext` (in `nt!KiSwapContext`) writes the destination process's `_KPROCESS.DirectoryTableBase` into CR3. This single instruction is what changes the user half of the VAS. With PCID enabled (Win 10+ on Haswell+), CR3 is written with `MOV CR3, value & ~TLB_FLUSH_BIT` so the TLB is not flushed for the new PCID; entries cached for that PCID remain valid.

The kernel half is unaffected because the kernel PML4 entries are identical across CR3 values. The TLB entries for the kernel half are also typically tagged as "global" (PTE bit 8 set), so they survive any CR3 reload regardless of PCID. This is the entire reason syscalls are fast on x64 — entry to ring 0 doesn't need a TLB flush, only a CR3 toggle in KPTI mode.

**KPTI complicates this.** With KPTI active (Meltdown mitigation), each thread has two CR3 values: a "user" CR3 with kernel entries removed (so a speculative Meltdown read can't leak kernel data) and a "kernel" CR3 with the full mapping. Syscall entry writes the kernel CR3, syscall exit writes the user CR3. `_KPROCESS.DirectoryTableBase` is the kernel CR3; the user CR3 is computed by toggling one bit.

---

## 29. Useful Win32 Surfaces That Touch VAS Shape

| API | What it actually reads |
|-----|----------------------|
| `GetSystemInfo` | `KSYSTEM_INFO` — page size, granularity, user-VA min/max |
| `GlobalMemoryStatusEx` | `MmTotalCommittedPages`, `MmAvailablePages`, page-file totals |
| `GetPhysicallyInstalledSystemMemory` | SMBIOS — real RAM (not what Windows can address) |
| `IsWow64Process2` | tells you if VAS is the 4 GB WoW slice or the full 128 TB |
| `GetLargePageMinimum` | the smallest large page (always 2 MB on x64) |
| `VirtualQueryEx` | per-region VAD-derived data |
| `NtQueryVirtualMemory(MemoryWorkingSetExInformation)` | per-page residency + PFN |
| `NtQuerySystemInformation(SystemBasicInformation)` | global page size + granularity + RAM totals |

`SystemBasicInformation` is the cheapest path to the same numbers `GetSystemInfo` returns, and it works against remote process handles too. Most "VAS dumper" tools combine `MemoryRegionInformation` for ranges + `MemoryWorkingSetExInformation` for residency to produce a complete picture without WinDbg.

---

## 30. Bonus — WinDbg Commands for VAS

```
0: kd> !vm 1                                           ; system-wide VAS summary
0: kd> !vm 2                                           ; per-pool breakdown
0: kd> !address -summary                               ; per-process summary
0: kd> !address                                        ; full per-process VA dump
0: kd> dq nt!MmHighestUserAddress L1                   ; user half top
0: kd> dq nt!MmSystemRangeStart L1                     ; kernel half start
0: kd> dq nt!MmPteBase L1                              ; self-map PTE base (KASLR'd)
0: kd> dq nt!MmPfnDatabase L1                          ; PFN database base
0: kd> dq nt!MmPagedPoolStart L1                       ; paged pool start
0: kd> dq nt!MmNonPagedPoolStart L1                    ; non-paged pool start
0: kd> !pte <va>                                       ; walk page tables for any VA
0: kd> !process 0 0                                    ; all processes (CR3 values)
0: kd> dt nt!_MMSUPPORT_FULL @$proc Vm                 ; per-process VAS state
0: kd> !vad @$proc VadRoot                             ; VAD tree dump
```

---

## 31. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | 48-bit canonical VAS | 256 TB total; 128 TB user + 128 TB kernel; non-canonical hole in middle; LA57 = 128 PB |
| 2 | User half regions | NULL page → UserMin (0x10000) → EXE/DLLs → heap/stacks → KUSER_SHARED_DATA (0x7FFE0000) |
| 3 | Kernel half regions | PML4 self-map, PFN DB, system PTEs, NPP, paged pool, cache, drivers, session space |
| 4 | WoW64 | 32-bit sees 4 GB (or 2 GB without LARGEADDRESSAWARE); kernel sees full 128 TB |
| 5 | ARM64 | TTBR0 (user) / TTBR1 (kernel); no canonical hole; bit 63 selects TTBR |
| 6 | ASLR | Image, stack, heap, kernel randomized; 14-19 bits entropy; info-leak defeats it |
| 7 | Inspecting | `!vm 1`, `!address`, `dq nt!MmHighestUserAddress`, `GetNativeSystemInfo` |
| 8 | Practical | Shellcode: PEB walking; drivers: query Mm; mappings: per-process VAs differ |
| 9 | 4-level vs 5-level paging | 9 bits per level × 4 or 5; 4KB page = 512 entries = 2^9 |
| 10 | Canonical enforcement | Hardware sign-extension check → #GP(0); error code bit 3 = boundary cross |
| 11 | KASLR | Per-boot via TSC+RNG; 17-19 bits; adjacent structures at fixed offsets from image |
| 12 | Self-map | PML4[0x1ED] → PML4; MmPteBase KASLR'd on Win 10+; VA>>12 * 8 + base = PTE |
| 13 | Architecture table | x64 LA48/LA57, ARM64, ARM64EC — 4 rows |
| 14 | ARM64EC | x64 emulated + ARM64 native in same process; per-VAD ImageMachine |
| 15 | Fixed VAs | NULL, UserMin, KUSER_SHARED_DATA (0x7FFE0000), hypercall page, UserMax |
| 16 | Version table | Win 7 (8TB/9bits) → Win 11 (128TB/19bits); LA57 off by default |
| 17 | `vas_info.cpp` | GetNativeSystemInfo: page size, granularity, min/max VA, user span |
| 18 | Mm globals | 13 symbols: MmHighestUserAddress, MmPteBase, MmPfnDatabase, KDBG, etc. |
| 19 | MEM_RESERVE walkthrough | VirtualAlloc → NtAllocateVirtualMemory → MiPickVadAddress → MiInsertVad |
| 20 | Pitfalls | 7 items: 64KB granularity, reserve≠commit, MEM_TOP_DOWN slow, canonical hole poison |
| 21 | EPROCESS.Vm | _MMSUPPORT_FULL: AddressCreationLock, WorkingSetLock, MmProcessList |
| 22 | Page-table accounting | PML4(1) → PDPT(512) → PD(256K) → PT(128M); kernel half shared |
| 23 | `vas_map.cpp` | NtQueryVirtualMemory(MemoryRegionInformation) — full VAS dump without WinDbg |
| 24 | Detection | SystemModuleInformation KASLR leak; ETW Kernel-Audit-API-Calls event 1 |
| 25 | FAQ | 7 Q&A: 64KB granularity, KPTI, IsBadReadPtr, hibernation, Hyper-V, kernel consistency |
| 26 | Memory partitions | Win 10 1809+; disjoint physical pools; MiPartitionList; containers |
| 27 | ASLR entropy | Per-region bits: EXE 17-19, DLL 19 (per-boot!), heap 5, stack 14, kernel 17-19 |
| 28 | CR3 swap | KiSwapContext → MOV CR3; PCID avoids TLB flush; KPTI dual CR3 |
| 29 | Win32 API table | 8 APIs: GetSystemInfo, GlobalMemoryStatusEx, VirtualQueryEx, etc. |

![Virtual Address Space Overview](assets/Lesson-01-virtual-address-space.svg)

![Paging & KASLR](assets/Lesson-01-vas-paging-kaslr.svg)

![VAS Regions & Allocation](assets/Lesson-01-vas-regions-allocation.svg)
