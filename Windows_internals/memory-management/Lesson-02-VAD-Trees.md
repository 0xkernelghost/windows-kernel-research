# Lesson 02 — VAD Trees

> **Module 4 — Memory Management**
> Understand `_MMVAD` — the kernel's per-process AVL tree describing every range of VA, with its protection, type, and backing.

---

## 1. What's a VAD?

A **Virtual Address Descriptor** is a kernel structure (`_MMVAD` / `_MMVAD_SHORT`) describing a contiguous VA range in a process. Every `VirtualAlloc`, `MapViewOfFile`, EXE/DLL load creates VAD nodes.

Stored in an AVL tree at `EPROCESS.VadRoot` (`_RTL_AVL_TREE`).

---

## 2. `_MMVAD_SHORT`

```
+0x00  VadNode          : RTL_BALANCED_NODE
+0x18  StartingVpn      : ULONG (low) + StartingVpnHigh : UCHAR
+0x1C  EndingVpn        : ULONG + EndingVpnHigh : UCHAR
+0x20  ReferenceCount   : LONG
+0x24  PushLock         : EX_PUSH_LOCK
+0x30  u                : MMVAD_FLAGS (bit-field)
         Lock, VadType, Protection, LargePages,
         PrivateMemory, WriteWatch, ...
+0x40  EventList        : MI_VAD_EVENT_BLOCK *
```

VPN = Virtual Page Number = VA / 0x1000.

---

## 3. `MMVAD_FLAGS.VadType`

| Value | Type | Description |
|-------|------|-------------|
| 0 | VadNone (DllMappedView) | DLL/EXE image mapping |
| 1 | VadDevicePhysicalMemory | physical memory mapping |
| 2 | VadImageMap | image (executable) mapping |
| 3 | VadAwePhysical | AWE allocation (legacy) |
| 4 | VadWriteWatch | with `MEM_WRITE_WATCH` |
| 5 | VadLargePages | `MEM_LARGE_PAGES` |
| 6 | VadRotatePhysical | rotate physical |
| 7 | VadLargePageSection | large-page section |

---

## 4. `MMVAD_FLAGS.Protection`

5-bit value mapping to `PAGE_*` constants:

| Index | PAGE_* constant |
|-------|----------------|
| 0 | PAGE_NOACCESS |
| 1 | PAGE_READONLY |
| 2 | PAGE_EXECUTE |
| 3 | PAGE_EXECUTE_READ |
| 4 | PAGE_READWRITE |
| 5 | PAGE_WRITECOPY |
| 6 | PAGE_EXECUTE_READWRITE |
| 7 | PAGE_EXECUTE_WRITECOPY |
| 8-15 | same as 0-7 with PAGE_NOCACHE |
| 16-23 | same as 0-7 with PAGE_GUARD |
| 24-31 | same as 0-7 with PAGE_WRITECOMBINE |

---

## 5. `_MMVAD` (Long Form, for Mappings)

For mapped sections (file-backed), additional fields:

```
inherits _MMVAD_SHORT
+0x40  Subsection        : _SUBSECTION *
+0x48  FirstPrototypePte : _MMPTE *
+0x50  LastContiguousPte : _MMPTE *
+0x58  ViewLinks         : LIST_ENTRY (all views of this section across processes)
+0x68  VadsProcess       : _EPROCESS *
+0x70  ControlArea       : _CONTROL_AREA *
```

---

## 6. How VAD Is Consulted

When code accesses a VA:

1. CPU walks page tables.
2. If PTE invalid → page fault → `MmAccessFault`.
3. `MmAccessFault` consults the VAD to decide:
   - VAD says `VadType=Image` and PTE points to prototype → demand-paging from file.
   - VAD says `VadType=PrivateMemory` and demand-zero → allocate page, zero, retry.
   - VAD says `VadType=NoAccess` → `STATUS_ACCESS_VIOLATION`.
4. Returns to user-mode after resolving.

The lookup itself is `MiLocateAddress` — an AVL search over `EPROCESS.VadRoot` using the faulting VPN as key. The tree is balanced on each insert/delete (`MiInsertVad` / `MiRemoveVad`) under the `EPROCESS.AddressCreationLock` push-lock, so reads can race with VAD walks from other threads but never with structural mutation. Once located, the `_MMVAD_SHORT.u.VadFlags` bit-field tells `MiResolveProtoPteFault` whether to take the private path (charge commit, fetch a zero page from the zeroed list, fill a hardware PTE) or the prototype path (compute the prototype PTE address from `Subsection->SubsectionBase + (VPN - StartingVpn)` and resolve via the section's shared state).

A subtle property is that the VAD describes **maximum protection**, not current. `VadFlags.Protection` is the protection requested at `MEM_RESERVE` time; subsequent `VirtualProtect` calls modify the PTE protection but cannot exceed what the VAD permits. This is why `VirtualProtect` to `PAGE_EXECUTE_READWRITE` succeeds on a region originally reserved as RWX even if currently RW, and why the same call fails on a region whose VAD was created with `PAGE_READONLY` — the protection check happens against the VAD bits before the PTE rewrite. ACG (Lesson 09) hooks exactly this VAD-level check to refuse any executable upgrade in a process that has opted out of dynamic code.

---

## 7. Walking VADs

**User-mode (limited):**

```c
MEMORY_BASIC_INFORMATION mbi;
PVOID addr = NULL;
while (VirtualQueryEx(GetCurrentProcess(), addr, &mbi, sizeof(mbi))) {
    printf("Base=%p Size=%zu State=%lx Protect=%lx Type=%lx\n",
        mbi.BaseAddress, mbi.RegionSize,
        mbi.State, mbi.Protect, mbi.Type);
    addr = (PUCHAR)mbi.BaseAddress + mbi.RegionSize;
}
```

`VirtualQueryEx` reads VAD info indirectly. `mbi.Type` matches `MEM_PRIVATE`/`MEM_MAPPED`/`MEM_IMAGE`.

**Kernel-mode:**

```c
// from a driver, given EPROCESS
PMM_AVL_TABLE root = (PMM_AVL_TABLE)&proc->VadRoot;
// walk via MiEnumerateGenericTableLikeADerelict — undocumented; use !vad in WinDbg
```

---

## 8. Inspecting

```
0: kd> !process <addr> 0
0: kd> !vad <EPROCESS+800>     ; VadRoot offset
VAD     Level Start End          Commit
ffffe50105... 5 0x140 0x150       0x10  Mapped     Exe Image
ffffe50105... 4 0x150 0x161       0x12  Private    RW
...
0: kd> !vad <addr>           ; specific VA
0: kd> dt nt!_MMVAD <addr>
0: kd> dt nt!_MMVAD_SHORT <addr>
```

---

## 9. Tools

- **VMMap** (Sysinternals): GUI viewer of all VADs in a process — type, size, protection, backing file.
- **Process Explorer**: Properties → Virtual Memory tab.

---

## 10. Common Patterns

| Region | VadType |
|--------|---------|
| EXE / DLL load | Image |
| Stack | Private |
| Default heap | Private |
| CreateFileMapping view | Mapped |
| Read-only data | Mapped |
| VirtualAllocEx(MEM_RESERVE) | Private |

---

## 11. Security Implications

- **Process hollowing detection:** legitimate process should have `ImageBase` mapping as Image; if it's Private RWX with PE bytes, it was hollowed.
- **DLL injection detection:** extra Image mappings from non-default paths.
- **Shellcode detection:** Private RWX regions (executable + writable + private = unusual).
- **VMMap diff:** snapshot before and after, look for anomalies.

---

## 12. AVL Tree Internals

`EPROCESS.VadRoot` is a `_RTL_AVL_TREE` — an AVL-balanced binary search tree keyed by VPN. The structure is the same `_RTL_BALANCED_NODE` used by `RtlAvl*` and `RtlGenericTableAvl`, with the balance factor encoded in the low two bits of the `ParentValue` pointer field.

```
_RTL_AVL_TREE
  Root : PRTL_BALANCED_NODE

_RTL_BALANCED_NODE                 // sizeof = 0x18
  Children[0] : PRTL_BALANCED_NODE  // left
  Children[1] : PRTL_BALANCED_NODE  // right
  ParentValue : ULONG_PTR           // parent pointer | balance (low 2 bits)
                                    //   00 = balanced
                                    //   01 = right-heavy
                                    //   10 = left-heavy
                                    //   11 = unused
```

The tree is height-balanced: after every insert or delete the kernel walks up the tree from the modified node and runs single/double rotations until each node's left/right height difference is ≤ 1. The rotation routines are `MiRotateAvlNodeRight`, `MiRotateAvlNodeLeft`, and combined paths for LR / RL cases. For an N-VAD tree, all operations are O(log N) with N typically 100-2000 even for large processes.

Lookups are biased by `EPROCESS.VadHint`, a one-slot cache of the most-recently-found VAD. The hint dramatically helps the common case where one routine probes many adjacent VAs (e.g. an iterator). On a hit, `MiLocateAddress` returns in O(1); on a miss it falls back to AVL search from the root.

---

## 13. Lookup Algorithm — `MiLocateAddress`

Pseudocode for the actual kernel routine (real impl is in assembly-favored C):

```c
PMMVAD MiLocateAddress(ULONG_PTR Va) {
    PEPROCESS proc = PsGetCurrentProcess();
    PMMVAD hint = proc->VadHint;
    ULONG_PTR vpn = Va >> PAGE_SHIFT;

    if (hint &&
        vpn >= hint->StartingVpn &&
        vpn <= hint->EndingVpn) {
        return hint;                            // O(1)
    }

    PRTL_BALANCED_NODE n = proc->VadRoot.Root;
    while (n) {
        PMMVAD v = CONTAINING_RECORD(n, MMVAD, VadNode);
        if (vpn < v->StartingVpn)      n = n->Children[0];
        else if (vpn > v->EndingVpn)   n = n->Children[1];
        else { proc->VadHint = v; return v; }   // O(log n)
    }
    return NULL;                                // not found
}
```

The hint is updated on every successful lookup, which makes the next probe of an adjacent VA O(1) and means the working set's hot path (page fault → `MmAccessFault` → `MiLocateAddress`) is essentially free for code that touches one region at a time.

---

## 14. `_MMVAD_SHORT` vs `_MMVAD` (Long) — Full Layout

The kernel uses two VAD layouts depending on whether the region is private memory or a mapped section. The short form is 64 bytes, the long form is 128 bytes — Mm allocates whichever fits.

```
_MMVAD_SHORT                    // sizeof = 0x40
+0x00 VadNode          : RTL_BALANCED_NODE  // 0x18 bytes
+0x18 StartingVpn      : ULONG              // low 32 bits of start VPN
+0x1C EndingVpn        : ULONG              // low 32 bits of end VPN
+0x20 StartingVpnHigh  : UCHAR              // high 8 bits (LA57)
+0x21 EndingVpnHigh    : UCHAR
+0x22 CommitChargeHigh : UCHAR
+0x23 SpareNT64VadUChar: UCHAR
+0x24 ReferenceCount   : LONG
+0x28 PushLock         : EX_PUSH_LOCK
+0x30 u                : MMVAD_FLAGS         // bit-field
+0x34 u1               : MMVAD_FLAGS1        // bit-field
+0x38 EventList        : PMI_VAD_EVENT_BLOCK

_MMVAD                          // sizeof = 0x80, inherits _MMVAD_SHORT
+0x40 u2                : MMVAD_FLAGS2        // bit-field, second word
+0x48 Subsection        : PSUBSECTION         // for mapped sections
+0x50 FirstPrototypePte : PMMPTE              // base of prototype-PTE array
+0x58 LastContiguousPte : PMMPTE              // last contiguous proto PTE
+0x60 ViewLinks         : LIST_ENTRY          // chain of views of same section
+0x70 VadsProcess       : PEPROCESS           // pointer back to owner
+0x78 SectionObjectPointer : PVOID
```

The `Subsection` pointer connects the VAD to the section subsystem (Lesson 07). Multiple processes mapping the same section have separate `_MMVAD` nodes whose `Subsection` and `FirstPrototypePte` all point to the same shared `_CONTROL_AREA` and prototype-PTE array. The `ViewLinks` chains all such views — `MiUnlinkAndUnmapView` walks the list when a section is dismissed.

---

## 15. `MMVAD_FLAGS` Bit-Field

The 32-bit `u.VadFlags` packs many properties:

```c
struct MMVAD_FLAGS {                  // 32 bits
    ULONG Lock              : 1;       // bit 0
    ULONG LockContended     : 1;       // bit 1
    ULONG DeleteInProgress  : 1;       // bit 2
    ULONG NoChange          : 1;       // bit 3  (SEC_NO_CHANGE)
    ULONG VadType           : 3;       // bits 4-6  (VadDeviceMappedPhysical, etc.)
    ULONG Protection        : 5;       // bits 7-11 (encoded PAGE_* protection)
    ULONG PreferredNode     : 6;       // bits 12-17 (NUMA preference)
    ULONG PageSize          : 2;       // bits 18-19 (4K / 2M / 1G)
    ULONG PrivateMemory     : 1;       // bit 20 (private vs mapped)
    ULONG Spare             : 7;       // bits 21-27
    ULONG MemCommit         : 1;       // bit 28
    ULONG WriteWatch        : 1;       // bit 29
    ULONG LargePages        : 1;       // bit 30
    ULONG Image             : 1;       // bit 31
};
```

Protection encoding is a 5-bit index into a kernel table `MmProtectToValue[32]` mapping to the full `PAGE_*` constants. The encoding is dense:

| Index | PAGE_* constant |
|-------|----------------|
| 0 | PAGE_NOACCESS |
| 1 | PAGE_READONLY |
| 2 | PAGE_EXECUTE |
| 3 | PAGE_EXECUTE_READ |
| 4 | PAGE_READWRITE |
| 5 | PAGE_WRITECOPY |
| 6 | PAGE_EXECUTE_READWRITE |
| 7 | PAGE_EXECUTE_WRITECOPY |
| 8-15 | same as 0-7 with PAGE_NOCACHE |
| 16-23 | same as 0-7 with PAGE_GUARD |
| 24-31 | same as 0-7 with PAGE_WRITECOMBINE |

This compact encoding is why `_MMVAD_SHORT.u.VadFlags.Protection` is only 5 bits.

---

## 16. Tree Mutations — `MiInsertVad` / `MiRemoveVad`

When `MEM_RESERVE` allocates, `MiInsertVad` runs:

1. Acquire `EPROCESS.AddressCreationLock` push-lock (exclusive).
2. Verify no overlap by walking the tree — fail with `STATUS_CONFLICTING_ADDRESSES` if any.
3. Allocate `_MMVAD_SHORT` from pool tag `Vad` (`ExAllocatePoolWithTag(NonPagedPool, 0x40, 'Vad ')`).
4. Insert as a leaf and rotate up.
5. Update `VadHint` to the new node.
6. Release the push-lock.

`MiRemoveVad` runs the inverse on `VirtualFree(MEM_RELEASE)`:

1. Acquire `AddressCreationLock` exclusively.
2. Verify the VAD's `ReferenceCount == 1` (no in-flight faults referencing it). If higher, set `DeleteInProgress=1` and spin via a wait event.
3. Free all underlying physical pages (private) or decrement section refs (mapped) via `MiDeleteVirtualAddresses`.
4. Tear down per-VAD page tables — release PT pages back to the system.
5. Remove the node and rebalance.
6. Free the `_MMVAD_SHORT` back to pool.

The `ReferenceCount` field protects against use-after-free in the fault path: `MmAccessFault` bumps it before consulting the VAD's fields and decrements after, so even if another thread releases the VAD, the page-fault handler sees a stable structure until it's done.

---

## 17. VAD Type Enum

`_MMVAD.u.VadFlags.VadType` is a 3-bit value:

| Value | Name | Created by | Notes |
|-------|------|-----------|-------|
| 0 | VadNone | VirtualAlloc(MEM_PRIVATE) | private memory; default for heaps, stacks |
| 1 | VadDevicePhysicalMemory | driver-only | maps physical device memory (BARs) |
| 2 | VadImageMap | section-loaded EXE/DLL | image with PE relocation applied |
| 3 | VadAwePhysical | AllocateUserPhysicalPages | AWE memory; rarely used |
| 4 | VadWriteWatch | VirtualAlloc(MEM_WRITE_WATCH) | tracks dirty pages |
| 5 | VadLargePages | VirtualAlloc(MEM_LARGE_PAGES) | 2 MB pages, locked in WS |
| 6 | VadRotatePhysical | DirectX rotate physical | GPU video memory rotation |
| 7 | VadLargePageSection | section + large pages | rare; DB workloads |

`mbi.Type` from `VirtualQueryEx` collapses these: `VadNone`/`VadWriteWatch`/`VadAwePhysical`/`VadLargePages` all map to `MEM_PRIVATE`; `VadImageMap`/`VadLargePageSection` map to `MEM_IMAGE`; everything else maps to `MEM_MAPPED`.

---

## 18. Code in Practice — `vad_walk.cpp`

User-mode does not see `_MMVAD` directly, but `VirtualQueryEx` walks the same tree the kernel uses — each `MEMORY_BASIC_INFORMATION` corresponds to a contiguous run of PTEs that the VAD layer reports as a single "region". The program below opens another process (pass its PID on the command line) and enumerates every VAD-derived region, decoding state, protection and backing type as the VAD knows them.

```cpp
// cl /W4 /EHsc vad_walk.cpp
#include <windows.h>
#include <stdio.h>
#include <stdlib.h>

static const char* state_str(DWORD s) {
    switch (s) { case MEM_FREE: return "FREE";
                 case MEM_RESERVE: return "RESERVE";
                 case MEM_COMMIT:  return "COMMIT"; }
    return "?";
}
static const char* type_str(DWORD t) {
    switch (t) { case MEM_PRIVATE: return "Private";
                 case MEM_MAPPED:  return "Mapped";
                 case MEM_IMAGE:   return "Image"; }
    return "-";
}

int main(int argc, char** argv) {
    if (argc < 2) { fprintf(stderr, "usage: vad_walk <pid>\n"); return 1; }
    DWORD pid = (DWORD)strtoul(argv[1], NULL, 0);
    HANDLE hp = OpenProcess(PROCESS_QUERY_INFORMATION |
                            PROCESS_VM_READ, FALSE, pid);
    if (!hp) { fprintf(stderr, "OpenProcess: %lu\n", GetLastError()); return 1; }

    MEMORY_BASIC_INFORMATION mbi;
    PBYTE addr = NULL;
    while (VirtualQueryEx(hp, addr, &mbi, sizeof(mbi)) == sizeof(mbi)) {
        if (mbi.State != MEM_FREE) {
            printf("%p  size=%012zx  %-7s  prot=%08lx  %s\n",
                   mbi.BaseAddress, mbi.RegionSize,
                   state_str(mbi.State), mbi.Protect, type_str(mbi.Type));
        }
        addr = (PBYTE)mbi.BaseAddress + mbi.RegionSize;
        if (addr < (PBYTE)mbi.BaseAddress) break; // overflow
    }
    CloseHandle(hp);
    return 0;
}
```

Observe that adjacent regions sharing the same `AllocationBase` originated from a single VAD/reserve — `VirtualQueryEx` splits the report whenever protection or commit state changes inside that reservation. Image mappings appear as a contiguous `AllocationBase` block with several Protect runs (typically R, RX, RW, WriteCopy) reflecting the PE's section table; shared memory shows up as `MEM_MAPPED` with a single protection; thread stacks are `MEM_PRIVATE` with a small `PAGE_GUARD` page at the bottom.

---

## 19. Cross-Process VAD Walk (Kernel-Mode Pattern)

A driver inspecting another process's VAD tree must attach to the target's address space before walking. The kernel exposes `KeStackAttachProcess` for exactly this; once attached, `EPROCESS.VadRoot` is dereferenceable and the VPN encoding is correct for the target.

```c
// driver-mode VAD walker — kernel-only, IRQL <= APC_LEVEL
VOID WalkVadTree(PEPROCESS Target) {
    KAPC_STATE apcState;
    KeStackAttachProcess(Target, &apcState);

    PRTL_AVL_TREE root = (PRTL_AVL_TREE)((PUCHAR)Target +
        OFFSET_EPROC_VADROOT);          // version-specific offset
    if (!root || !root->Root) {
        KeUnstackDetachProcess(&apcState);
        return;
    }

    // In-order traversal via parent pointers (no allocator dependency)
    PRTL_BALANCED_NODE n = root->Root;
    while (n->Children[0]) n = n->Children[0];       // leftmost
    while (n) {
        PMMVAD_SHORT vad = CONTAINING_RECORD(n, MMVAD_SHORT, VadNode);
        DbgPrint("VAD %p  VPN %llx..%llx  prot=%u type=%u commit=%u\n",
                 vad,
                 ((ULONG64)vad->StartingVpnHigh << 32) | vad->StartingVpn,
                 ((ULONG64)vad->EndingVpnHigh   << 32) | vad->EndingVpn,
                 vad->u.VadFlags.Protection,
                 vad->u.VadFlags.VadType,
                 vad->u.VadFlags.MemCommit);

        // Successor: right subtree's leftmost, or walk up
        if (n->Children[1]) {
            n = n->Children[1];
            while (n->Children[0]) n = n->Children[0];
        } else {
            PRTL_BALANCED_NODE p =
                (PRTL_BALANCED_NODE)(n->ParentValue & ~3ULL);
            while (p && n == p->Children[1]) {
                n = p;
                p = (PRTL_BALANCED_NODE)(n->ParentValue & ~3ULL);
            }
            n = p;
        }
    }
    KeUnstackDetachProcess(&apcState);
}
```

The `OFFSET_EPROC_VADROOT` value is version-specific — Mm doesn't expose a stable accessor, so drivers either hardcode per-build offsets, use `ZwQueryInformationProcess(ProcessVmCounters)` for coarse data, or use the documented `MmGetVirtualForPhysical`/`MmCopyVirtualMemory` paths that avoid the offset entirely.

Note the `ParentValue & ~3ULL` mask: the low two bits hold the AVL balance factor, so the parent pointer must be sign-extended only after masking.

---

## 20. Detection — Hollowing & Manual Mapping via VAD Anomalies

Threat-detection products rely heavily on VAD anomalies because the VAD type field is set at creation and immutable. Common patterns:

| Anomaly | Indicator | Likely cause |
|---------|-----------|-------------|
| Private RWX | MEM_PRIVATE + PAGE_EXECUTE_READWRITE | shellcode in heap or stack |
| Image PE bytes in MEM_PRIVATE | MZ header at base of private VAD | manual mapping (LoadLibrary bypass) |
| Module path empty on image VAD | MEM_IMAGE but GetMappedFileName returns "" | image was unmapped after load (process doppelganging) |
| Image VAD with wrong PE name | image at base of ntdll.dll's normal VA but different file | process hollowing |
| Private mapping at known DLL base | MEM_PRIVATE at 0x7FF8_... (ntdll slot) | NTDLL unhooking via remap |
| Image VAD writable | MEM_IMAGE + Write bit set on PTE | module stomping (writing into legitimate DLL's .text) |

A defender that walks every process's VAD tree on a schedule can catch every one of these because none of them can hide from the VAD: `MEM_IMAGE` requires going through `NtCreateSection(SEC_IMAGE)`, which atomically records the file pointer. Faking the VAD type requires kernel-mode arbitrary write.

---

## 21. NTDLL Unhooking via VAD Walk

A common offensive technique is "unhook NTDLL by reading the clean copy from disk". The procedure relies on the VAD revealing exactly which range to overwrite:

```c
// Find the ntdll image VAD in the local process
MEMORY_BASIC_INFORMATION mbi;
HMODULE ntdll = GetModuleHandleW(L"ntdll.dll");
VirtualQuery(ntdll, &mbi, sizeof(mbi));
// mbi.AllocationBase = image VAD base
// mbi.RegionSize     = first protection-run inside the image

// Iterate the VAD's protection runs to find the .text section (R-X)
PBYTE p = (PBYTE)mbi.AllocationBase;
PBYTE end = (PBYTE)mbi.AllocationBase + GetImageSize(ntdll);
while (p < end) {
    VirtualQuery(p, &mbi, sizeof(mbi));
    if (mbi.Protect == PAGE_EXECUTE_READ) {
        // This is the .text run; read clean copy from disk and overwrite
        DWORD oldProt;
        VirtualProtect(p, mbi.RegionSize, PAGE_EXECUTE_READWRITE, &oldProt);
        // memcpy(p, clean_text, mbi.RegionSize);
        VirtualProtect(p, mbi.RegionSize, oldProt, &oldProt);
    }
    p += mbi.RegionSize;
}
```

This works because the VAD records `VadImageMap` and the per-page PTE protection upgrades are allowed under the VAD's max-protection field (which `SEC_IMAGE` always sets to executable). ACG (Lesson 09) blocks this by refusing the `PAGE_EXECUTE_READWRITE` upgrade.

---

## 22. VAD-Derived `ReferenceCount` Race

`_MMVAD_SHORT.ReferenceCount` is bumped on every page-fault touch and decremented on completion. A VAD with `ReferenceCount > 0` cannot be released by `VirtualFree(MEM_RELEASE)` — the kernel sets `DeleteInProgress=1` and waits on `EX_PUSH_LOCK` until the count drops to zero.

This is the source of one of the most subtle Windows races: a thread mid-page-fault in process A holds a VAD ref; another thread in process A calls `VirtualFree`; a third thread in the same process calls `VirtualAlloc` at the same VA. The third call cannot succeed until the first finishes, even though logically the second call already released the region.

User-mode workaround: never `VirtualFree` from a thread different from the one that may still be touching the region. Better: use placeholder VAs (`MEM_RESERVE_PLACEHOLDER`, Win 10+) which lets you split/coalesce reservations atomically.

---

## 23. Pitfalls

1. **VAD Protection is the maximum.** `VirtualProtect` can only choose protections at or below what the VAD allows. Reserving as `PAGE_READONLY` and then trying to `VirtualProtect` to `PAGE_READWRITE` fails with `ERROR_INVALID_PARAMETER`.

2. **Adjacent same-protection regions don't merge.** Each `VirtualAlloc` creates its own VAD even if neighbors have identical protection; `VirtualQueryEx` reports them as separate runs of the same `AllocationBase` only when they share one reservation.

3. **`MEM_RELEASE` requires size 0.** Releasing part of a VAD (`size != 0` with `MEM_RELEASE`) returns `ERROR_INVALID_PARAMETER`. Use placeholder splits for partial release.

4. **VAD tree depth affects fault latency.** With ~2000 VADs the tree is ~11 deep — every uncached page fault walks 11 nodes. Allocators that fragment the VAS into thousands of small reservations hurt fault latency.

5. **`MEM_RESERVE` doesn't allocate page tables.** Touching a reserved-but-uncommitted page faults with `STATUS_ACCESS_VIOLATION` because the PTE is zero and the VAD says no commit; the same touch on a committed page produces a demand-zero soft fault.

6. **VAD type cannot be changed.** Once a region is `VadImageMap`, no API converts it to `VadNone`. Section unmap + private alloc at the same VA is the only path, and that requires `MEM_RELEASE` first.

7. **WoW64 has its own VAD tree.** Inside a WoW64 process, the 32-bit `_MMVAD32` tree lives in `EPROCESS.Wow64Process->Vad`, separate from the 64-bit native VAD root. `VirtualQueryEx` reads both transparently.

---

## 24. FAQ

**Q: Why an AVL tree instead of a B-tree or a hashmap?**

A: AVL gives O(log n) for the dominant operation (point lookup by VPN during page faults), supports range queries (find first VAD with VPN >= x for `MiPickVadAddress`), and has stable node addresses (matters for the in-flight reference counting). A hashmap would defeat the range query; a B-tree would add cache-line overhead with no benefit at n ≤ 2000.

**Q: How is the VAD tree protected against concurrent walks?**

A: `EPROCESS.AddressCreationLock` is an `EX_PUSH_LOCK` — a slim reader/writer lock. Mutations take it exclusively; walks (including page-fault lookups) take it shared. Push-locks are cheap when uncontended: a single interlocked operation.

**Q: Can I read the VAD tree from user-mode?**

A: Indirectly. `NtQueryVirtualMemory(MemoryRegionInformation)` returns one VAD's worth of data per call. To enumerate the whole tree you iterate by `AllocationBase + RegionSize`. There is no API that returns the tree structure or balance factors.

**Q: What happens to VADs on fork-like operations?**

A: Windows has no fork, but `NtCreateProcessEx` with a "clone" parent supports CSRSS-style replication for POSIX/WSL. The new process gets a deep copy of every VAD via `MiCloneProcessAddressSpace`, with all private regions converted to copy-on-write (`PTE.CopyOnWrite=1`) and all section views re-referenced.

**Q: Do EPROCESS's VadCount and VadRoot always agree?**

A: They should, but `VadCount` is denormalized and can drift if a driver corrupts the tree. Forensic tools compare a manual in-order traversal count to `VadCount` and flag any discrepancy as evidence of tampering.

---

## 25. Bonus — WinDbg Commands for VAD Analysis

```
0: kd> !process 0 0                                ; list all processes with EPROCESS
0: kd> !vad <EPROCESS+VadRoot offset>              ; dump entire VAD tree
0: kd> !vad <specific_va>                          ; find VAD for a VA
0: kd> dt nt!_MMVAD <vad_addr>                     ; raw long-form VAD
0: kd> dt nt!_MMVAD_SHORT <vad_addr>               ; raw short-form VAD
0: kd> dt nt!_MMVAD_FLAGS <vad_addr>+0x30           ; decoded bit-field
0: kd> dt nt!_RTL_BALANCED_NODE <vad_addr>          ; AVL node: children + balance
0: kd> ?? ((nt!_MMVAD_SHORT*)<addr>)->u.VadFlags    ; quick flags read
0: kd> !vm 1                                        ; system-wide VAS summary
0: kd> !address -f:MEM_PRIVATE                      ; filter by type
0: kd> !address -p:<pid>                            ; per-process VA dump
0: kd> dq nt!MmProtectToValue L20                   ; protection encoding table
```

**Forensic VAD walk for anomaly detection:**
```
0: kd> !for_each_process "!vad @#Process"          ; walk every process's VAD tree
```

---

## 26. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | What's a VAD | Kernel struct (_MMVAD/_MMVAD_SHORT) per contiguous VA range; AVL tree in EPROCESS.VadRoot |
| 2 | _MMVAD_SHORT | 0x40 bytes: VadNode, StartingVpn/EndingVpn, ReferenceCount, PushLock, MMVAD_FLAGS |
| 3 | VadType | 3-bit: 0=None, 1=DevicePhysical, 2=ImageMap, 3=AWE, 4=WriteWatch, 5=LargePages, 6=Rotate, 7=LargePageSection |
| 4 | Protection encoding | 5-bit index into MmProtectToValue[32]; 0-7 base + 8-15 NOCACHE + 16-23 GUARD + 24-31 WRITECOMBINE |
| 5 | _MMVAD (long) | 0x80 bytes; adds Subsection, FirstPrototypePte, ViewLinks, ControlArea for mapped sections |
| 6 | VAD consultation | Page fault → MmAccessFault → MiLocateAddress (AVL search) → private path or prototype path |
| 7 | Walking VADs | User: VirtualQueryEx loop; Kernel: !vad or driver KeStackAttachProcess + AVL walk |
| 8 | Inspecting | !vad, dt nt!_MMVAD, dt nt!_MMVAD_SHORT, VMMap, Process Explorer |
| 9 | Tools | VMMap (Sysinternals GUI), Process Explorer (VM tab) |
| 10 | Common patterns | EXE/DLL=Image, stack/heap=Private, file mapping=Mapped |
| 11 | Security | Hollowing=Private+RWX+PE, injection=extra Image paths, shellcode=Private RWX |
| 12 | AVL internals | _RTL_AVL_TREE, _RTL_BALANCED_NODE, balance in low 2 bits of ParentValue, O(log N) |
| 13 | MiLocateAddress | VadHint=O(1) cache; miss → AVL walk from root; hint updated on hit |
| 14 | Short vs Long layout | Short=0x40 (private); Long=0x80 (mapped); Subsection→CONTROL_AREA→prototype PTEs |
| 15 | MMVAD_FLAGS | 32-bit: Lock, VadType(3), Protection(5), PreferredNode(6), PageSize(2), PrivateMemory, MemCommit, Image |
| 16 | MiInsertVad/MiRemoveVad | Insert: lock → overlap check → alloc → leaf insert → rotate → hint. Remove: lock → refcount wait → free pages → remove → rebalance |
| 17 | VAD type enum | 8 values; VirtualQueryEx collapses to MEM_PRIVATE/MEM_IMAGE/MEM_MAPPED |
| 18 | vad_walk.cpp | VirtualQueryEx loop; decodes state, protection, type per region |
| 19 | Kernel VAD walk | KeStackAttachProcess + in-order traversal via ParentValue & ~3ULL |
| 20 | Detection table | 6 anomalies: Private RWX, PE in private, empty path image, wrong PE, private at DLL base, writable image |
| 21 | NTDLL unhooking | VirtualQuery → find .text (R-X) → VirtualProtect RWX → overwrite with disk copy; ACG blocks it |
| 22 | ReferenceCount race | Ref bumped during page fault; VirtualFree waits for ref=0; MEM_RESERVE_PLACEHOLDER is the fix |
| 23 | Pitfalls | 7: max protection, no merge, MEM_RELEASE size=0, depth→latency, reserve≠commit, type immutable, WoW64 separate tree |
| 24 | FAQ | 5: AVL vs B-tree/hash, push-lock concurrency, user-mode access, fork/clone, VadCount drift |

![VAD Tree Architecture](assets/Lesson-02-vad-tree.svg)

![VAD AVL Tree Internals](assets/Lesson-02-vad-avl-internals.svg)

![VAD Detection & Security](assets/Lesson-02-vad-detection-security.svg)
