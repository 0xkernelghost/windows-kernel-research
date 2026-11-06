# Lesson 05 — VirtualAlloc and the VA APIs

> **Module 4 — Memory Management**
> Master `VirtualAlloc(Ex)`, `VirtualProtect(Ex)`, `VirtualQuery(Ex)`, `VirtualFree(Ex)`, their flags, the difference between Reserve/Commit, and the native `Nt*` equivalents.

---

## 1. The Functions

| API | Purpose |
|-----|---------|
| `VirtualAlloc(Ex)` | reserve and/or commit pages |
| `VirtualProtect(Ex)` | change protection of existing pages |
| `VirtualQuery(Ex)` | get info about a VA region |
| `VirtualFree(Ex)` | decommit / release |
| `VirtualLock` / `VirtualUnlock` | pin to physical |

The `Ex` variants take a process handle for cross-process operations.

---

## 2. Reserve vs Commit

```c
// reserve 1 GB but commit none — reserves VA range, doesn't allocate physical pages
PVOID p = VirtualAlloc(NULL, 1ULL<<30, MEM_RESERVE, PAGE_NOACCESS);

// commit a piece of it
VirtualAlloc(p, 4096, MEM_COMMIT, PAGE_READWRITE);
```

- **Reserve:** VA range marked unavailable for other allocations; no PTEs allocated yet (no physical pages either).
- **Commit:** PTEs allocated (mostly demand-zero); subsequent access faults will resolve.
- You can `MEM_RESERVE | MEM_COMMIT` together to do both at once.

The two states map to distinct kernel objects. `MEM_RESERVE` creates a `_MMVAD` whose `MemCommit` flag is 0; no commit charge is taken against the system's commit limit (`MmTotalCommittedPages` / `MmTotalCommitLimit`) and no page tables for the range are populated — the PML4/PDPT/PD entries are still zero. `MEM_COMMIT` over a previously reserved sub-range calls `MiCommitVadCharges`, which charges commit to the process job and to the system, allocates intermediate page-table pages on demand (`MiMakePageTableValid`), and writes demand-zero PTEs (`Valid=0`, `Protection=requested protection`, `PFN=0`). No physical page is consumed until first touch — that is the soft fault path covered in Lesson 03.

A common pitfall is committing a huge region "just in case". Because commit is system-wide and bounded by `MmTotalCommitLimit` (RAM + pagefile), over-committing can fail with `ERROR_COMMITMENT_LIMIT` even when plenty of RAM is free; conversely an over-reserved range costs only VA slots in the VAD tree, no commit. This is why allocators like mimalloc reserve large arenas and commit lazily as buckets fill up.

---

## 3. Important Flags

**MEM_\*:**

| Flag | Value | Purpose |
|------|-------|---------|
| `MEM_RESERVE` | 0x2000 | Reserve VA range |
| `MEM_COMMIT` | 0x1000 | Commit pages |
| `MEM_DECOMMIT` | 0x4000 | For `VirtualFree` — decommit |
| `MEM_RELEASE` | 0x8000 | For `VirtualFree` — release |
| `MEM_LARGE_PAGES` | 0x20000000 | 2 MB pages, needs `SeLockMemoryPrivilege` |
| `MEM_TOP_DOWN` | 0x100000 | Allocate from high VAS |
| `MEM_PHYSICAL` | 0x400000 | For AWE |

**PAGE_\*:**

| Flag | Value | Purpose |
|------|-------|---------|
| `PAGE_NOACCESS` | 0x01 | Always faults |
| `PAGE_READONLY` | 0x02 | Data, no write |
| `PAGE_READWRITE` | 0x04 | Classic RW |
| `PAGE_WRITECOPY` | 0x08 | COW on write |
| `PAGE_EXECUTE` | 0x10 | Execute-only (rare) |
| `PAGE_EXECUTE_READ` | 0x20 | Code |
| `PAGE_EXECUTE_READWRITE` | 0x40 | RWX — suspicious |
| `PAGE_EXECUTE_WRITECOPY` | 0x80 | Image .data initial |
| `PAGE_GUARD` | 0x100 | Single-shot exception modifier |
| `PAGE_NOCACHE` | 0x200 | Device memory |
| `PAGE_WRITECOMBINE` | 0x400 | Framebuffers |

---

## 4. VirtualProtect Example

```c
DWORD oldProt;
VirtualProtect(addr, size, PAGE_EXECUTE_READ, &oldProt);
// ... execute ...
VirtualProtect(addr, size, oldProt, &oldProt);
```

---

## 5. VirtualQuery

```c
MEMORY_BASIC_INFORMATION mbi;
SIZE_T n = VirtualQuery(addr, &mbi, sizeof(mbi));
// mbi.BaseAddress, RegionSize, AllocationBase, AllocationProtect,
// State (MEM_FREE/MEM_RESERVE/MEM_COMMIT), Protect, Type (MEM_PRIVATE/MEM_MAPPED/MEM_IMAGE)
```

To walk the entire VAS:

```c
PVOID addr = NULL;
while (VirtualQueryEx(hProc, addr, &mbi, sizeof(mbi))) {
    addr = (PUCHAR)mbi.BaseAddress + mbi.RegionSize;
}
```

---

## 6. VirtualFree

```c
VirtualFree(addr, size, MEM_DECOMMIT);   // commit → reserve
VirtualFree(addr, 0,    MEM_RELEASE);    // release reserve (size MUST be 0 for full release)
```

---

## 7. Cross-Process

```c
HANDLE hProc = OpenProcess(PROCESS_VM_OPERATION | PROCESS_VM_WRITE, FALSE, pid);
PVOID remote = VirtualAllocEx(hProc, NULL, size, MEM_COMMIT, PAGE_EXECUTE_READWRITE);
WriteProcessMemory(hProc, remote, payload, size, NULL);
// ... CreateRemoteThread to start ...
```

This is the classic remote allocation step of injection.

---

## 8. Native Equivalents

| Win32 | Native |
|-------|--------|
| `VirtualAllocEx` | `NtAllocateVirtualMemory` |
| `VirtualProtectEx` | `NtProtectVirtualMemory` |
| `VirtualQueryEx` | `NtQueryVirtualMemory` |
| `VirtualFreeEx` | `NtFreeVirtualMemory` |
| `VirtualLock` | `NtLockVirtualMemory` |

```c
PVOID base = NULL;
SIZE_T sz = 0x1000;
NtAllocateVirtualMemory(hProc, &base, 0, &sz,
    MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
```

---

## 9. AWE — Address Windowing Extensions (Legacy)

For 32-bit apps to access >4 GB physical: `AllocateUserPhysicalPages` + `MapUserPhysicalPages`. Largely obsolete on x64 but still works.

---

## 10. Security Implications

- **RWX page:** alarm. EDRs flag.
- **`VirtualProtect` flipping R → RX:** shellcode unpacking pattern.
- **`VirtualAllocEx` cross-process:** injection step. ETW `Microsoft-Windows-Threat-Intelligence` reports.
- **`MEM_LARGE_PAGES`:** needs privilege; rarely used by malware.

---

## 11. Inspecting

```
0: kd> !address                     ; per-process regions
0: kd> !vad <EPROC.VadRoot>         ; VAD tree
0: kd> .process /i <addr>; g; .reload /user
0: kd> !address 0x12340000
```

User-mode: VMMap (Sysinternals). See screenshots of every VAD with type and protection.

---

## 12. Code in Practice — `reserve_commit.cpp`

A common arena pattern is to reserve a large contiguous VA hole up-front (so future commits stay close together and the VAD doesn't get fragmented) and then commit slabs as needed. The program below reserves 1 GB of `PAGE_NOACCESS`, commits 64 KB at the start as RW, queries the region back so you can see commit vs reserve in one place, then decommits and finally releases.

```cpp
// cl /W4 /EHsc reserve_commit.cpp
#include <windows.h>
#include <stdio.h>

static void show(PVOID base, SIZE_T probe) {
    MEMORY_BASIC_INFORMATION mbi;
    if (!VirtualQuery((BYTE*)base + probe, &mbi, sizeof(mbi))) {
        printf("VirtualQuery failed: %lu\n", GetLastError()); return;
    }
    printf("  probe %p: base=%p size=%012zx state=%lx protect=%lx type=%lx\n",
           (BYTE*)base + probe, mbi.BaseAddress, mbi.RegionSize,
           mbi.State, mbi.Protect, mbi.Type);
}

int main(void) {
    const SIZE_T arena = 1ULL << 30;             // 1 GB
    const SIZE_T slab  = 64 * 1024;

    PVOID p = VirtualAlloc(NULL, arena, MEM_RESERVE, PAGE_NOACCESS);
    if (!p) { printf("reserve: %lu\n", GetLastError()); return 1; }
    printf("reserved 1 GB at %p\n", p);
    show(p, 0);
    show(p, arena - 1);

    if (!VirtualAlloc(p, slab, MEM_COMMIT, PAGE_READWRITE)) {
        printf("commit: %lu\n", GetLastError()); return 1;
    }
    printf("committed 64 KB at base\n");
    show(p, 0);
    show(p, slab);                                // still reserved-only

    ((volatile BYTE*)p)[0] = 0xAB;                // soft fault, no I/O
    show(p, 0);

    VirtualFree(p, slab, MEM_DECOMMIT);
    show(p, 0);

    VirtualFree(p, 0, MEM_RELEASE);               // size MUST be 0
    return 0;
}
```

Observe the three states the same VAD passes through: after `MEM_RESERVE` the region reports `State=MEM_RESERVE`/`Protect=0` everywhere; after the 64 KB `MEM_COMMIT` only the first slab reports `MEM_COMMIT`/`PAGE_READWRITE` while the rest remains reserved; after `MEM_DECOMMIT` the slab drops back to reserved with `Protect=0` — the PTEs are wiped and commit charge is returned, but the VAD reservation stands so a future commit at the same VA is guaranteed to succeed.

---

## 13. Mm Call Graph — VirtualAlloc to VAD Insert

```
VirtualAllocEx (kernelbase)
  └─ NtAllocateVirtualMemory (ntdll syscall stub)
      └─ KiSystemCall64 → sysenter / syscall
          └─ nt!NtAllocateVirtualMemory
              ├─ ObReferenceObjectByHandle(ProcessHandle, PROCESS_VM_OPERATION)
              ├─ Acquire EPROCESS.AddressCreationLock (push-lock, exclusive)
              ├─ MiAllocateVirtualMemory
              │   ├─ MiPickVadAddress              // find a hole if base=NULL
              │   ├─ MiCheckForConflictingVad       // ensure no overlap
              │   ├─ MiAllocateVad                  // allocate _MMVAD_SHORT
              │   │   └─ ExAllocatePoolWithTag(NonPagedPool, 0x40, 'Vad ')
              │   ├─ MiInsertVad                    // AVL insert + rebalance
              │   ├─ if MEM_COMMIT:
              │   │   ├─ MiChargeCommitment         // bump MmTotalCommittedPages
              │   │   ├─ MiMakeProtectionPte        // build software PTE template
              │   │   └─ MiMakePageTableValid       // populate PT pages
              │   └─ if MEM_LARGE_PAGES:
              │       └─ MiAllocateLargePages       // claim physical 2 MB pages
              ├─ Release AddressCreationLock
              └─ Return STATUS_SUCCESS + base address
```

The flow for `MEM_RESERVE` stops at `MiInsertVad`; no page tables are populated and `MmTotalCommittedPages` is not bumped. `MEM_COMMIT` over an existing reservation goes back through the same syscall but `MiAllocateVirtualMemory` recognizes the VAD already exists and goes straight to the charge / PTE-template / page-table-prep steps.

The `MiMakeProtectionPte` step is where Win32 `PAGE_*` flags get encoded into the 5-bit VAD Protection field plus a software PTE template that subsequent demand-zero faults will copy. The encoding table is `MmProtectToValue[32]`; the reverse `MmProtectToPteMask[32]` produces the hardware bits.

---

## 14. `MEM_EXTENDED_PARAMETER` and `VirtualAlloc2` (Win 10 1803+)

`VirtualAlloc2` adds an extensible parameter array, replacing the older flag bits with a structured list:

```c
typedef enum MEM_EXTENDED_PARAMETER_TYPE {
    MemExtendedParameterInvalidType,
    MemExtendedParameterAddressRequirements,    // align/min/max VA
    MemExtendedParameterNumaNode,                // pin to NUMA node
    MemExtendedParameterPartitionHandle,         // memory partition
    MemExtendedParameterUserPhysicalHandle,      // AWE
    MemExtendedParameterAttributeFlags,          // additional flags
    MemExtendedParameterImageMachine             // for ARM64EC
} MEM_EXTENDED_PARAMETER_TYPE;

typedef struct DECLSPEC_ALIGN(8) MEM_EXTENDED_PARAMETER {
    struct {
        DWORD64 Type     : 8;
        DWORD64 Reserved : 56;
    };
    union {
        DWORD64 ULong64;
        PVOID   Pointer;
        SIZE_T  Size;
        HANDLE  Handle;
        DWORD   ULong;
    };
} MEM_EXTENDED_PARAMETER;

MEM_ADDRESS_REQUIREMENTS req = { 0 };
req.LowestStartingAddress = (PVOID)0x7FF800000000;
req.HighestEndingAddress  = (PVOID)0x7FFFFFFEFFFF;
req.Alignment             = 64 * 1024;

MEM_EXTENDED_PARAMETER xp = { 0 };
xp.Type = MemExtendedParameterAddressRequirements;
xp.Pointer = &req;

PVOID p = VirtualAlloc2(GetCurrentProcess(), NULL, 0x10000,
                        MEM_RESERVE | MEM_COMMIT, PAGE_READWRITE,
                        &xp, 1);
```

`VirtualAlloc2FromApp` is the AppContainer-safe variant — same semantics, restricted parameter set. Combined with `MEM_RESERVE_PLACEHOLDER`, `VirtualAlloc2` enables the modern split / coalesce flow used by mimalloc and mi-os for arena management.

---

## 15. Placeholders — `MEM_RESERVE_PLACEHOLDER` (Win 10+)

Placeholders are VADs that reserve VA but cannot be touched — any access faults. They serve as splittable anchors:

```c
PVOID p = VirtualAlloc2(NULL, NULL, 0x100000,
    MEM_RESERVE | MEM_RESERVE_PLACEHOLDER, PAGE_NOACCESS, NULL, 0);

// Split into two halves
VirtualFree(p, 0x80000, MEM_RELEASE | MEM_PRESERVE_PLACEHOLDER);
// Now: [0, 0x80000) is unreserved, [0x80000, 0x100000) is placeholder

// Replace one placeholder with a mapping
HANDLE hMap = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL,
    PAGE_READWRITE, 0, 0x80000, NULL);
MapViewOfFile3(hMap, NULL, (BYTE*)p + 0x80000, 0, 0x80000,
    MEM_REPLACE_PLACEHOLDER, PAGE_READWRITE, NULL, 0);

// Coalesce back
VirtualFree(p, 0x100000, MEM_RELEASE | MEM_COALESCE_PLACEHOLDERS);
```

This API replaces the old "reserve big, map small" hack which suffered from race conditions during `UnmapViewOfFile` → `MapViewOfFile` swaps. Placeholders are atomic at the VAD level.

---

## 16. Page Protection Flag Table

The full set of `PAGE_*` flags and their NT-internal `MM_PROTECT_*` indexes:

| Win32 flag | Value | MM_PROTECT index | NX bit | Notes |
|-----------|-------|-----------------|--------|-------|
| `PAGE_NOACCESS` | 0x01 | 0 | 1 | always faults |
| `PAGE_READONLY` | 0x02 | 1 | 1 | data, no exec |
| `PAGE_READWRITE` | 0x04 | 4 | 1 | classic RW |
| `PAGE_WRITECOPY` | 0x08 | 5 | 1 | COW on write |
| `PAGE_EXECUTE` | 0x10 | 2 | 0 | execute-only (rare) |
| `PAGE_EXECUTE_READ` | 0x20 | 3 | 0 | code |
| `PAGE_EXECUTE_READWRITE` | 0x40 | 6 | 0 | RWX — flagged |
| `PAGE_EXECUTE_WRITECOPY` | 0x80 | 7 | 0 | image .data initial |
| `PAGE_GUARD` | 0x100 | OR-able modifier | — | single-shot fault |
| `PAGE_NOCACHE` | 0x200 | OR-able modifier | — | device memory |
| `PAGE_WRITECOMBINE` | 0x400 | OR-able modifier | — | framebuffers |
| `PAGE_TARGETS_INVALID` | 0x40000000 | CFG-related | — | every byte is an invalid call target |
| `PAGE_TARGETS_NO_UPDATE` | 0x40000000 | CFG-related | — | prevents CFG bitmap from auto-updating |
| `PAGE_ENCLAVE_THREAD_CONTROL` | 0x80000000 | enclave | — | for SGX enclave thread state |
| `PAGE_REVERT_TO_FILE_MAP` | 0x80000000 | section | — | drop COW; revert to file backing |

The `MM_PROTECT_*` indexes 0-7 are the base protections; indexes 8-15 add `PAGE_NOCACHE`, 16-23 add `PAGE_GUARD`, 24-31 add `PAGE_WRITECOMBINE`. This is what the 5-bit `_MMVAD_SHORT.u.VadFlags.Protection` encodes.

---

## 17. Worked Example — Cross-Process Injection

The canonical injection sequence using `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread`:

```cpp
// cl /W4 /EHsc inject.cpp
#include <windows.h>
#include <stdio.h>

int main(int argc, char** argv) {
    if (argc < 2) return 1;
    DWORD pid = strtoul(argv[1], NULL, 0);

    HANDLE hp = OpenProcess(PROCESS_VM_OPERATION |
                            PROCESS_VM_WRITE |
                            PROCESS_CREATE_THREAD |
                            PROCESS_QUERY_INFORMATION, FALSE, pid);
    if (!hp) return 1;

    const char dll[] = "C:\\test\\evil.dll";
    SIZE_T sz = sizeof(dll);

    // Step 1: VirtualAllocEx in target — creates a VAD in their address space
    PVOID remote = VirtualAllocEx(hp, NULL, sz,
        MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
    if (!remote) { printf("alloc: %lu\n", GetLastError()); return 1; }
    printf("remote alloc at %p (size %zu)\n", remote, sz);

    // Step 2: WriteProcessMemory — touches each page, triggers demand-zero
    SIZE_T written;
    if (!WriteProcessMemory(hp, remote, dll, sz, &written)) {
        printf("write: %lu\n", GetLastError()); return 1;
    }

    // Step 3: CreateRemoteThread targeting LoadLibraryA(remote)
    HMODULE k32 = GetModuleHandleW(L"kernel32.dll");
    LPTHREAD_START_ROUTINE proc =
        (LPTHREAD_START_ROUTINE)GetProcAddress(k32, "LoadLibraryA");
    HANDLE ht = CreateRemoteThread(hp, NULL, 0, proc, remote, 0, NULL);
    if (!ht) { printf("CRT: %lu\n", GetLastError()); return 1; }
    WaitForSingleObject(ht, INFINITE);

    CloseHandle(ht);
    VirtualFreeEx(hp, remote, 0, MEM_RELEASE);
    CloseHandle(hp);
    return 0;
}
```

**Detection:** `Microsoft-Windows-Threat-Intelligence` ETW provider emits `EVENT_ID_TI_RWX_MEMORY` whenever `VirtualAllocEx` (with `PAGE_EXECUTE_*`) or `VirtualProtectEx` upgrades cross-process. Even without RWX, the `CreateRemoteThread` step is logged via the same provider as `EVENT_ID_TI_REMOTE_THREAD`. Modern EDRs cross-correlate these to flag injection within milliseconds.

The `VirtualAllocEx` step alone doesn't require RWX because `LoadLibraryA` only reads from the buffer — `PAGE_READWRITE` is enough. Shellcode injection (without LoadLibrary) needs `PAGE_EXECUTE_READWRITE` (or the trickier two-step: alloc RW, `WriteProcessMemory`, then `VirtualProtectEx` to RX), which is the louder pattern.

---

## 18. Code in Practice — `arena_placeholder.cpp`

`MEM_RESERVE_PLACEHOLDER` makes it trivial to build an arena that hands out slabs which can be later replaced with file mappings — useful for huge-buffer file readers and for cross-process IPC.

```cpp
// cl /W4 /EHsc arena_placeholder.cpp
#include <windows.h>
#include <stdio.h>

int main(void) {
    const SIZE_T arenaSize = 0x200000;             // 2 MB
    const SIZE_T slab      = 0x100000;             // 1 MB halves

    PVOID base = VirtualAlloc2(GetCurrentProcess(), NULL, arenaSize,
        MEM_RESERVE | MEM_RESERVE_PLACEHOLDER, PAGE_NOACCESS, NULL, 0);
    if (!base) { printf("Reserve placeholder: %lu\n", GetLastError()); return 1; }
    printf("placeholder reserved at %p\n", base);

    // Split: release the second half so we can replace it with a file map.
    if (!VirtualFree((BYTE*)base + slab, slab,
                     MEM_RELEASE | MEM_PRESERVE_PLACEHOLDER)) {
        printf("split: %lu\n", GetLastError()); return 1;
    }
    printf("split into two halves\n");

    HANDLE hMap = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL,
        PAGE_READWRITE, 0, slab, NULL);
    if (!hMap) { printf("CreateFileMapping: %lu\n", GetLastError()); return 1; }

    PVOID view = MapViewOfFile3(hMap, GetCurrentProcess(),
        (BYTE*)base + slab, 0, slab,
        MEM_REPLACE_PLACEHOLDER, PAGE_READWRITE, NULL, 0);
    if (!view) { printf("MapViewOfFile3: %lu\n", GetLastError()); return 1; }
    printf("replaced placeholder at %p with section view\n", view);

    strcpy_s((char*)view, 64, "section is at second half");
    printf("read back: %s\n", (char*)view);

    UnmapViewOfFile2(GetCurrentProcess(), view, MEM_PRESERVE_PLACEHOLDER);
    VirtualFree(base, arenaSize, MEM_RELEASE | MEM_COALESCE_PLACEHOLDERS);
    CloseHandle(hMap);
    return 0;
}
```

The arena keeps a contiguous VA hole while individual slabs swap between private memory and mapped sections — exactly the pattern modern shared-memory IPC libraries (e.g. Apache Arrow Plasma, libfabric) use to avoid VAD fragmentation. Note `UnmapViewOfFile2` (not `UnmapViewOfFile`) is required to preserve the placeholder slot.

---

## 19. Version Differences

| API | Win 7 | Win 10 1803 | Win 11 |
|-----|-------|-------------|--------|
| `VirtualAlloc` / `VirtualAllocEx` | yes | yes | yes |
| `VirtualAlloc2` / `VirtualAlloc2FromApp` | no | yes | yes |
| `MapViewOfFile3` | no | yes | yes |
| `MEM_RESERVE_PLACEHOLDER` | no | yes | yes |
| `MEM_EXTENDED_PARAMETER` | no | yes | yes |
| Per-partition allocation | no | yes (1809+) | yes |
| `MemExtendedParameterImageMachine` (ARM64EC) | no | no | yes (21H2+) |

---

## 20. Detection — RWX Scanning and VirtualProtect Flip

A common detection rule: every call to `NtProtectVirtualMemory` whose `NewProtect` flips a region from R-- to R-X is suspicious — the legitimate uses (JIT compilers, runtime patching) are few and well-known. ETW provider `Microsoft-Windows-Threat-Intelligence` emits:

| Event ID | Trigger | Fields |
|----------|---------|--------|
| 1 | `NtAllocateVirtualMemory` with executable | ProcessId, ThreadId, BaseAddress, Size, Protect |
| 2 | `NtProtectVirtualMemory` upgrading to executable | + OldProtect, NewProtect |
| 3 | Cross-process `NtAllocateVirtualMemoryEx` | + TargetPid |
| 4 | `NtMapViewOfSection` with executable | + SectionHandle |

The "R → RX flip" pattern matches almost every shellcode loader (Cobalt Strike, Sliver, Metasploit). Sophisticated implants now write the shellcode straight into RW memory and call it through a thunk that doesn't need executable pages on the loader side; the actual exec page comes from a hollowed-DLL trick instead. EDRs counter with stack-walk on the protect call to flag callers outside known image bases.

---

## 21. Pitfalls

1. **`MEM_DECOMMIT` does not release reservation.** A reservation that's been "fully decommitted" still occupies VAD slots. Use `MEM_RELEASE` with size 0 to truly free.

2. **Cross-process `VirtualProtectEx` requires `PROCESS_VM_OPERATION`.** Many handles you get from `OpenProcess` lack it; check the access mask.

3. **`PAGE_GUARD` is single-shot.** After it raises `STATUS_GUARD_PAGE_VIOLATION` the bit is automatically cleared. Re-apply if you want continuous monitoring.

4. **`VirtualAlloc` aligns DOWN, size aligns UP.** Passing `(addr=0x12345, size=0x100)` reserves `[0x12000, 0x14000)` — a 8 KB region with a 4 KB base offset.

5. **`MEM_TOP_DOWN` is O(n) on the VAD tree.** Repeated use in a hot loop dominates allocator cost; use once per arena.

6. **`VirtualFree` returning success doesn't mean RAM is reclaimed.** It frees the VAD; physical pages return to the free list only after the page tables are torn down by `MiDeleteVirtualAddresses`.

7. **AppContainer / Low-IL processes cannot `VirtualAllocEx` into Medium-IL targets.** Integrity-level check happens in `ObReferenceObjectByHandle`.

---

## 22. FAQ

**Q: Why does `VirtualAlloc(NULL, ...)` sometimes return a high address (0x7FF...)?**

A: That's bottom-up vs top-down ASLR plus `MEM_TOP_DOWN`-equivalent process flags. Win 8+ enables `EnableForceRelocateImages`-style randomization for `VirtualAlloc` as well, so even with `base=NULL` the chosen address falls into a randomized slot.

**Q: Can two `VirtualAllocEx` calls in the same process race?**

A: They're serialized inside the kernel on `EPROCESS.AddressCreationLock`. Two threads calling `VirtualAlloc(NULL, ...)` simultaneously will see distinct base addresses; neither call returns until both have run their VAD insertion under the lock.

**Q: What's the difference between `MEM_PHYSICAL` and `MEM_LARGE_PAGES`?**

A: `MEM_PHYSICAL` requests an AWE (Address Windowing Extensions) region whose physical pages are managed manually via `MapUserPhysicalPages`. `MEM_LARGE_PAGES` requests a regular VAD backed by 2 MB physical pages. They're unrelated.

**Q: Why does `VirtualLock` not require `SeLockMemoryPrivilege`?**

A: It's bounded by `MinimumWorkingSetSize` — the kernel only lets you lock pages that fit your WS quota. `MEM_LARGE_PAGES` requires the privilege because it bypasses that quota (the lock is on the underlying 2 MB page).

**Q: Can `VirtualProtect` downgrade an Image region's protection?**

A: Yes — going from `PAGE_EXECUTE_READ` to `PAGE_READONLY` works (drops the X bit). The VAD already permitted EXEC at maximum, so any lower setting is allowed. Going the other direction (RW → RX) is what ACG / CIG / signed-only block.

**Q: Why does `VirtualAlloc` of 1 byte succeed?**

A: It rounds up to a full page. The caller pays 4 KB whether they asked for 1 byte or 4096. This is why `HeapAlloc` exists — sub-page allocations are amortized within a 4 KB heap segment.

**Q: How can I write-watch a region?**

A: `VirtualAlloc(..., MEM_WRITE_WATCH, ...)` creates a VAD with `WriteWatch=1`. `GetWriteWatch` then returns the list of pages that have been written since the last reset. Used by .NET GC to track card-dirty pages without per-write barriers.

**Q: Why does `VirtualFree` with `MEM_COALESCE_PLACEHOLDERS` fail mid-arena?**

A: The coalesce only works when both endpoints are placeholders or both are released. Mixing a real mapping with a placeholder mid-range returns `STATUS_CONFLICTING_ADDRESSES`. Unmap any sections first.

**Q: How is `VirtualLock` priority counted?**

A: Each successful lock decrements `EPROCESS.Vm.MinimumWorkingSetSize` by the page count temporarily. If the locked set would exceed `MinimumWorkingSetSize`, the lock fails with `ERROR_WORKING_SET_QUOTA`. Increasing the WS minimum via `SetProcessWorkingSetSizeEx` raises the ceiling.

**Q: What's the relationship between `NtAllocateVirtualMemoryEx` and `NtAllocateVirtualMemory`?**

A: The `Ex` form (Win 10 1803+) accepts an `MEM_EXTENDED_PARAMETER` array as the last argument. The non-Ex form remains for compatibility but doesn't expose NUMA / partition / address-requirements parameters.

**Q: Does `VirtualFree(addr, 0, MEM_DECOMMIT)` decommit the entire reservation?**

A: Only when called against the base address of the reservation. Decommit on a sub-range with `size > 0` decommits just that range; decommit at base with `size 0` decommits the entire VAD's committed sub-regions but leaves the reservation.

**Q: Are AppContainer processes restricted from cross-process `VirtualAllocEx`?**

A: Yes — AppContainer integrity prevents opening handles to processes outside the same AppContainer SID. The integrity check happens before the `VirtualAllocEx` reaches Mm. A cross-container `OpenProcess` fails with `STATUS_ACCESS_DENIED`.

---

## 23. Bonus — WinDbg Commands for VA APIs

```
0: kd> !address                            ; all regions for current process
0: kd> !address <VA>                       ; specific address info
0: kd> !vad <EPROC.VadRoot>               ; full VAD tree dump
0: kd> !vm 1                               ; system-wide virtual memory summary
0: kd> dt nt!_MMVAD <addr>                 ; specific VAD details
0: kd> dt nt!_MMVAD_FLAGS <addr>           ; VAD flags + protection
0: kd> dq nt!MmTotalCommittedPages L1      ; current commit charge
0: kd> dq nt!MmTotalCommitLimit L1         ; commit limit (RAM + pagefile)
0: kd> bp nt!NtAllocateVirtualMemory       ; break on alloc
0: kd> bp nt!NtProtectVirtualMemory        ; break on protect change
0: kd> bp nt!NtFreeVirtualMemory           ; break on free
0: kd> bp nt!MiInsertVad                   ; break on VAD insertion
0: kd> bp nt!MiChargeCommitment            ; break on commit charge
0: kd> .process /i <EPROC>; g; .reload /user  ; switch to target process context
0: kd> !pte <VA>                           ; verify PTE state after alloc
```

---

## 24. Bonus — Quick Revision Summary

| # | Topic | Key Point |
|---|-------|-----------|
| 1 | Functions | VirtualAlloc(Ex), VirtualProtect(Ex), VirtualQuery(Ex), VirtualFree(Ex), VirtualLock |
| 2 | Reserve vs Commit | Reserve = VAD only, no commit charge, no PTEs; Commit = charge + demand-zero PTEs |
| 3 | Important flags | MEM_RESERVE/COMMIT/DECOMMIT/RELEASE/LARGE_PAGES; PAGE_NOACCESS through PAGE_EXECUTE_READWRITE |
| 4 | VirtualProtect | Change protection; returns old protect; ACG blocks RW→RX upgrade |
| 5 | VirtualQuery | MEMORY_BASIC_INFORMATION: State, Protect, Type; walk VAS with loop |
| 6 | VirtualFree | MEM_DECOMMIT = commit→reserve; MEM_RELEASE = full free (size must be 0) |
| 7 | Cross-process | VirtualAllocEx + WriteProcessMemory + CreateRemoteThread = classic injection |
| 8 | Native equivalents | NtAllocateVirtualMemory, NtProtectVirtualMemory, NtQueryVirtualMemory, NtFreeVirtualMemory |
| 9 | AWE | Legacy 32-bit >4 GB; AllocateUserPhysicalPages + MapUserPhysicalPages |
| 10 | Security | RWX = alarm; R→RX flip = unpacking; cross-process alloc = injection; ETW TI provider |
| 11 | Inspecting | !address, !vad, VMMap; .process /i for context switch |
| 12 | reserve_commit.cpp | Reserve 1 GB → commit 64 KB → touch (soft fault) → decommit → release |
| 13 | Mm call graph | VirtualAllocEx → NtAllocateVirtualMemory → MiPickVadAddress → MiInsertVad → MiChargeCommitment |
| 14 | VirtualAlloc2 | MEM_EXTENDED_PARAMETER: address requirements, NUMA node, partition; Win 10 1803+ |
| 15 | Placeholders | MEM_RESERVE_PLACEHOLDER: split/coalesce VADs atomically; MapViewOfFile3 + MEM_REPLACE_PLACEHOLDER |
| 16 | Protection table | 15 PAGE_* flags → MM_PROTECT_* indexes 0-31; 5-bit VAD encoding; NX bit mapping |
| 17 | inject.cpp | VirtualAllocEx(RW) → WriteProcessMemory → CreateRemoteThread(LoadLibraryA); ETW detection |
| 18 | arena_placeholder.cpp | VirtualAlloc2 placeholder → split → MapViewOfFile3 replace → coalesce; IPC pattern |
| 19 | Version differences | VirtualAlloc2/MapViewOfFile3/placeholders = Win 10 1803+; ARM64EC = Win 11 |
| 20 | Detection | ETW TI events 1-4; R→RX flip matches Cobalt Strike/Sliver; stack-walk countermeasure |
| 21 | Pitfalls | 7: decommit≠release, PAGE_GUARD single-shot, alignment rounding, MEM_TOP_DOWN O(n) |
| 22 | FAQ | 12: ASLR randomization, AddressCreationLock serialization, MEM_PHYSICAL vs LARGE_PAGES, write-watch, placeholders coalesce |

![VirtualAlloc Call Graph](assets/Lesson-05-virtualalloc-call-graph.svg)

![Injection & Detection](assets/Lesson-05-injection-detection.svg)
