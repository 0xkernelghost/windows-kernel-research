# Lesson 02 — _PEB (Process Environment Block)

**Goal**: know `_PEB` — its key fields, anti-debug usage, command-line / environment access, and the loader's `Ldr` sub-structure.

---

## What is the PEB?

The PEB lives in **user-mode** (mapped in every user process). The kernel knows where it is (via `EPROCESS.Peb`), and ntdll uses it constantly. Its address is normally fixed per session for security via ASLR.

Access it from your own process:

```c
// x64
PPEB peb = (PPEB)__readgsqword(0x60);

// portable (works for any process):
PROCESS_BASIC_INFORMATION pbi;
NtQueryInformationProcess(GetCurrentProcess(), ProcessBasicInformation,
                          &pbi, sizeof(pbi), NULL);
PPEB peb = pbi.PebBaseAddress;
```

For a remote process: `ReadProcessMemory(hProc, peb, &local_peb, sizeof(PEB), &n)`.

---

## Structure Diagram

![PEB Structure Overview](assets/Lesson-02-peb-structure.svg)

---

## Key Fields (Win 11 23H2 x64)

```
+0x000  InheritedAddressSpace : UCHAR
+0x001  ReadImageFileExecOptions : UCHAR
+0x002  BeingDebugged : UCHAR              ← IsDebuggerPresent()
+0x003  BitField : UCHAR                   (ImageUsesLargePages, IsProtectedProcess, ...)
+0x008  Mutant : HANDLE
+0x010  ImageBaseAddress : PVOID           ← EXE base
+0x018  Ldr : _PEB_LDR_DATA *              ← loader data
+0x020  ProcessParameters : _RTL_USER_PROCESS_PARAMETERS *
+0x030  ProcessHeap : PVOID
+0x038  FastPebLock : _RTL_CRITICAL_SECTION *
+0x058  IFEOKey : PVOID                    ← Image File Execution Options
+0x068  KernelCallbackTable : PVOID        ← used by win32k (hijack target)
+0x070  NtGlobalFlag : ULONG               ← FLG_HEAP_ENABLE_FREE_CHECK etc.
+0x080  HeapSegmentReserve / Commit : SIZE_T
+0x0A0  NumberOfHeaps / MaximumNumberOfHeaps
+0x0A8  ProcessHeaps : PVOID *
+0x0B8  ApiSetMap : _API_SET_NAMESPACE *   ← ApiSet schema
+0x0C8  TlsExpansionBitmap, TlsExpansionBitmapBits
+0x108  CSDVersion : UNICODE_STRING        ← Service Pack
+0x120  ActivationContextData              ← SxS
+0x180  pImageHeaderHash                   ← used by mitigations
+0x1A8  TracingFlags
+0x1F0  WaitOnAddressHashTable
```

---

## Key Fields — Deep Dive

### BeingDebugged (offset +0x002)

The classic anti-debug. `IsDebuggerPresent()` simply reads this byte:

```c
BOOL IsDebuggerPresent(void) {
    PEB* peb = (PEB*)__readgsqword(0x60);
    return peb->BeingDebugged;
}
```

Set when a debugger attaches. Easily bypassed by writing `0` to the PEB. Anti-anti-debug tools like ScyllaHide do this.

A more robust check: `NtQueryInformationProcess(ProcessDebugPort)` returns 0 if no debugger. Or `NtQueryInformationProcess(ProcessDebugObjectHandle)`.

The kernel sets `BeingDebugged` during `DbgkpPostFakeProcessCreateMessages` when a `_DEBUG_OBJECT` is attached to the process via `NtDebugActiveProcess`. The byte is also flipped to `1` when a process is started with `DEBUG_PROCESS` / `DEBUG_ONLY_THIS_PROCESS` creation flags — the kernel walks back through the new process's PEB and sets the byte before the initial thread runs. That is why even `CREATE_SUSPENDED` debugged processes already show `BeingDebugged == 1` from the very first instruction of `LdrInitializeThunk`. From an EDR perspective, watching for cross-process writes targeting `PEB + 2` (often via `NtWriteVirtualMemory` with a 1-byte length) is a high-signal indicator of ScyllaHide/TitanHide style debugger cloaking.

### Ldr (offset +0x018) — _PEB_LDR_DATA

![Ldr Module Lists](assets/Lesson-02-ldr-module-lists.svg)

Loader's database of currently loaded modules:

```
+0x000 Length : ULONG
+0x004 Initialized : BOOLEAN
+0x008 SsHandle : PVOID
+0x010 InLoadOrderModuleList : LIST_ENTRY            ← order of LoadLibrary calls
+0x020 InMemoryOrderModuleList : LIST_ENTRY          ← order of base addresses
+0x030 InInitializationOrderModuleList : LIST_ENTRY  ← order of DllMain calls
+0x040 EntryInProgress : PVOID
+0x048 ShutdownInProgress : BOOLEAN
+0x050 ShutdownThreadId : HANDLE
```

Each list contains `LDR_DATA_TABLE_ENTRY` nodes (linked by different fields):

```
+0x00 InLoadOrderLinks
+0x10 InMemoryOrderLinks
+0x20 InInitializationOrderLinks
+0x30 DllBase : PVOID
+0x38 EntryPoint : PVOID
+0x40 SizeOfImage : ULONG
+0x48 FullDllName : UNICODE_STRING
+0x58 BaseDllName : UNICODE_STRING
+0x68 Flags : ULONG
+0x6C ObsoleteLoadCount
+0x6E TlsIndex
+0x70 HashLinks (LDRP_HASH_TABLE bucket)
+0x80 TimeDateStamp
```

Loaded module enumeration without kernel32/psapi is done by walking these lists. Classic shellcode technique:

```c
PPEB peb = (PPEB)__readgsqword(0x60);
PLIST_ENTRY head = &peb->Ldr->InMemoryOrderModuleList;
for (PLIST_ENTRY e = head->Flink; e != head; e = e->Flink) {
    auto* entry = CONTAINING_RECORD(e, LDR_DATA_TABLE_ENTRY, InMemoryOrderLinks);
    if (matches(entry->BaseDllName, L"kernel32.dll")) {
        return entry->DllBase;
    }
}
```

### ProcessParameters (offset +0x020)

Pointer to `_RTL_USER_PROCESS_PARAMETERS`:

```
+0x040 CommandLine : UNICODE_STRING
+0x070 ImagePathName : UNICODE_STRING
+0x080 EnvironmentBlock : PWSTR             ← env vars
+0x0A0 CurrentDirectory : CURDIR
+0x0E0 StandardInput / Output / Error : HANDLE
```

Want to read another process's command line? `ReadProcessMemory` to read PEB, then read `ProcessParameters`, then read its `CommandLine.Buffer`.

`_RTL_USER_PROCESS_PARAMETERS` is built by `RtlCreateProcessParametersEx` in the parent process, then mapped into the child's address space during `NtCreateUserProcess` via a copy-on-write section. The block is contiguous and its pointers (`CommandLine.Buffer`, `ImagePathName.Buffer`, the env block) are stored as offsets from the block's base while in transit — `RtlNormalizeProcessParams` fixes them up to absolute VAs inside the child, and `RtlDeNormalizeProcessParams` reverses the operation if you need to serialize them. That round-trip is why command-line spoofing techniques that overwrite the strings after `LdrInitializeThunk` runs can desync the buffer with the `Length` field, leaving a tell-tale embedded NUL or trailing garbage that defenders fingerprint. Sysmon, EDRs, and `wmic process` all read `ProcessParameters` cooperatively via `NtQueryInformationProcess(ProcessBasicInformation)` + `ReadProcessMemory`, so a single corrupted byte can make the command-line column appear empty or truncated.

### KernelCallbackTable (offset +0x068)

![KernelCallbackTable Hijack](assets/Lesson-02-kernelcallback-hijack.svg)

Array of function pointers used by win32k when calling back from kernel to user-mode (e.g., for WindowProc dispatch). Hijack target: replacing entries with attacker code triggers code execution when the next callback fires (e.g., on next `SendMessage`). CFG (Control Flow Guard) mitigates by validating targets.

### ApiSetMap (offset +0x0B8)

Pointer to the ApiSet schema — the table that resolves names like `api-ms-win-core-processthreads-l1-1-2.dll` to real DLLs (kernel32/kernelbase). Format: `_API_SET_NAMESPACE` (Geoff Chappell documents).

### NtGlobalFlag (offset +0x070)

Per-process global flags. Can include:

```
FLG_HEAP_ENABLE_TAIL_CHECK     (0x10)
FLG_HEAP_ENABLE_FREE_CHECK     (0x20)
FLG_HEAP_VALIDATE_PARAMETERS   (0x40)
FLG_HEAP_PAGE_ALLOCS           (0x02000000)
```

When debugger attaches, kernel often sets the heap-debug flags → heap allocator becomes the debug heap, which detects bugs. Malware uses `peb->NtGlobalFlag != 0` as anti-debug.

---

## APIs to Read PEB

| API | Use |
|---|---|
| `NtQueryInformationProcess(ProcessBasicInformation)` | Returns `PROCESS_BASIC_INFORMATION` with `PebBaseAddress` |
| `NtQueryInformationProcess(ProcessWow64Information)` | 32-bit PEB pointer for WoW64 |
| `RtlQueryProcessDebugInformation` (legacy) | High-level summary |
| `ReadProcessMemory` | Cross-process read of PEB or sub-fields |

---

## Security Implications

### Defensive

- Read PEB to verify integrity (e.g., compare Ldr list with PE file hashes).
- Hashing `_PEB.Ldr->InMemoryOrderModuleList` is a fingerprinting technique.
- Watch for changes to `KernelCallbackTable`.

### Offensive

- **Anti-debug**: check `BeingDebugged`, `NtGlobalFlag`, Ldr for known debugger DLLs.
- **DLL hiding**: unlink an entry from one of the three Ldr lists (broken — easy to detect if you check all three).
- **PEB walking** to resolve API addresses without static imports → core technique of position-independent shellcode.
- **CommandLine spoofing**: modify `ProcessParameters->CommandLine` after process create to fool tools that read PEB (Process Hacker, command_line column in Sysmon Event 1).

---

## Inspecting in WinDbg

```
0:000> dt ntdll!_PEB @$peb
   +0x000 InheritedAddressSpace : 0 ''
   +0x001 ReadImageFileExecOptions : 0 ''
   +0x002 BeingDebugged    : 0x1 ''        ← debugger attached
   +0x010 ImageBaseAddress : 0x00007ff7`12340000 Void
   +0x018 Ldr              : 0x00007ff8`73a4d4c0 _PEB_LDR_DATA
   +0x020 ProcessParameters : 0x00000211`12340000 _RTL_USER_PROCESS_PARAMETERS
   ...
0:000> dt _RTL_USER_PROCESS_PARAMETERS 0x00000211`12340000
0:000> dx -r1 ((ntdll!_PEB*)@$peb)->Ldr->InLoadOrderModuleList
```

Additional commands:

```
; === PEB Basics ===
!peb                                         ; formatted PEB dump
dt ntdll!_PEB @$peb                          ; raw structure dump
dt ntdll!_PEB @$peb BeingDebugged Ldr ProcessParameters NtGlobalFlag

; === Ldr Module Lists ===
dt ntdll!_PEB_LDR_DATA poi(@$peb+0x18)      ; dump Ldr structure
!dlls                                         ; all loaded modules
dt ntdll!_LDR_DATA_TABLE_ENTRY <addr>        ; single module entry

; === ProcessParameters ===
dt ntdll!_RTL_USER_PROCESS_PARAMETERS poi(@$peb+0x20)
du poi(poi(@$peb+0x20)+0x70+8)               ; CommandLine.Buffer

; === KernelCallbackTable ===
dps poi(@$peb+0x58) L10                      ; dump first 16 callback pointers
u poi(poi(@$peb+0x58)+0x10)                  ; disassemble slot [2]

; === Anti-Debug Fields ===
db @$peb+0x2 L1                              ; BeingDebugged
dd @$peb+0xBC L1                             ; NtGlobalFlag
dd poi(@$peb+0x30)+0x70 L1                   ; ProcessHeap.Flags
dd poi(@$peb+0x30)+0x74 L1                   ; ProcessHeap.ForceFlags

; === ApiSetMap ===
dt ntdll!_API_SET_NAMESPACE poi(@$peb+0xB8)

; === WoW64 ===
!peb                                         ; current arch PEB
.effmach x86                                 ; switch to 32-bit
!peb                                         ; 32-bit PEB
.effmach amd64                               ; switch back
```

---

## Code in Practice — peb_dump.cpp

The most direct way to inspect your own PEB is through the TEB pointer at `GS:[0x60]` (x64) or `FS:[0x30]` (x86). The snippet below grabs the PEB, walks the loader's in-memory-order module list, prints the image base, and dumps the command line — three sites every malware author and every memory forensicator pokes at constantly.

```cpp
// cl /EHsc peb_dump.cpp
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

int wmain(int argc, wchar_t** argv) {
#ifdef _WIN64
    PPEB peb = (PPEB)__readgsqword(0x60);
#else
    PPEB peb = (PPEB)__readfsdword(0x30);
#endif

    wprintf(L"PEB              : %p\n", peb);
    wprintf(L"ImageBaseAddress : %p\n", peb->Reserved3[1]);
    wprintf(L"BeingDebugged    : %u\n", peb->BeingDebugged);

    // Reserved3[1] is ImageBaseAddress in the SDK's stripped PEB; full PEB layout
    // gives ProcessParameters at offset 0x20 on x64. Use the raw offset:
    PRTL_USER_PROCESS_PARAMETERS pp = *(PRTL_USER_PROCESS_PARAMETERS*)((PUCHAR)peb + 0x20);
    wprintf(L"CommandLine      : %.*s\n",
        pp->CommandLine.Length / (USHORT)sizeof(WCHAR),
        pp->CommandLine.Buffer);
    wprintf(L"ImagePathName    : %.*s\n",
        pp->ImagePathName.Length / (USHORT)sizeof(WCHAR),
        pp->ImagePathName.Buffer);

    // Walk InMemoryOrderModuleList
    PPEB_LDR_DATA ldr = peb->Ldr;
    PLIST_ENTRY head = &ldr->InMemoryOrderModuleList;
    wprintf(L"\nLoaded modules:\n");
    for (PLIST_ENTRY e = head->Flink; e != head; e = e->Flink) {
        // LDR_DATA_TABLE_ENTRY layout: InMemoryOrderLinks is at +0x10
        PLDR_DATA_TABLE_ENTRY ent =
            (PLDR_DATA_TABLE_ENTRY)((PUCHAR)e - 0x10);
        PVOID base    = *(PVOID*)((PUCHAR)ent + 0x30);
        // simpler: read BaseDllName at fixed +0x58 (UNICODE_STRING)
        UNICODE_STRING* bdn = (UNICODE_STRING*)((PUCHAR)ent + 0x58);
        wprintf(L"  %p  %.*s\n", base,
            bdn->Length / (USHORT)sizeof(WCHAR), bdn->Buffer);
    }
    return 0;
}
```

**What to look for**: the first three entries of the `InMemoryOrderModuleList` are always the EXE, `ntdll.dll`, then either `kernel32.dll`/`kernelbase.dll` — that ordering is what classic position-independent shellcode relies on to resolve `LoadLibrary`/`GetProcAddress` without imports. If `BeingDebugged` reads as `1`, the process was launched with a debugger attached or something flipped the byte. Run the program under and without WinDbg to see the difference; then write `0` into `PEB+2` from a debugger and re-run `IsDebuggerPresent` to confirm the trivial bypass.

---

## Full _PEB Field Map (Win 11 23H2 x64)

Modern PEB is just over `0x7C8` bytes. The complete field list — verified against `dt ntdll!_PEB` on Win11 26100 — includes many more fields than the SDK's stripped `winnt.h` view:

```
+0x000 InheritedAddressSpace             : UCHAR
+0x001 ReadImageFileExecOptions          : UCHAR
+0x002 BeingDebugged                     : UCHAR
+0x003 BitField                          : UCHAR
        .ImageUsesLargePages             : bit 0
        .IsProtectedProcess              : bit 1
        .IsImageDynamicallyRelocated     : bit 2
        .SkipPatchingUser32Forwarders    : bit 3
        .IsPackagedProcess               : bit 4
        .IsAppContainer                  : bit 5
        .IsProtectedProcessLight         : bit 6
        .IsLongPathAwareProcess          : bit 7
+0x004 Padding0                          : [4] UChar
+0x008 Mutant                            : Ptr64 Void
+0x010 ImageBaseAddress                  : Ptr64 Void
+0x018 Ldr                               : Ptr64 _PEB_LDR_DATA
+0x020 ProcessParameters                 : Ptr64 _RTL_USER_PROCESS_PARAMETERS
+0x028 SubSystemData                     : Ptr64 Void
+0x030 ProcessHeap                       : Ptr64 Void
+0x038 FastPebLock                       : Ptr64 _RTL_CRITICAL_SECTION
+0x040 AtlThunkSListPtr                  : Ptr64 _SLIST_HEADER
+0x048 IFEOKey                           : Ptr64 Void
+0x050 CrossProcessFlags                 : Uint4B
        .ProcessInJob                    : bit 0
        .ProcessInitializing             : bit 1
        .ProcessUsingVEH                 : bit 2
        .ProcessUsingVCH                 : bit 3
        .ProcessUsingFTH                 : bit 4
        .ProcessPreviouslyThrottled      : bit 5
        .ProcessCurrentlyThrottled       : bit 6
        .ProcessImagesHotPatched         : bit 7
+0x058 KernelCallbackTable               : Ptr64 Void
+0x058 UserSharedInfoPtr                 : Ptr64 Void   ; union with KernelCallbackTable
+0x060 SystemReserved                    : Uint4B
+0x064 AtlThunkSListPtr32                : Uint4B
+0x068 ApiSetMap                         : Ptr64 _API_SET_NAMESPACE
+0x070 TlsExpansionCounter               : Uint4B
+0x078 TlsBitmap                         : Ptr64 Void
+0x080 TlsBitmapBits                     : [2] Uint4B
+0x088 ReadOnlySharedMemoryBase          : Ptr64 Void
+0x090 SharedData                        : Ptr64 Void
+0x098 ReadOnlyStaticServerData          : Ptr64 Ptr64 Void
+0x0A0 AnsiCodePageData                  : Ptr64 Void
+0x0A8 OemCodePageData                   : Ptr64 Void
+0x0B0 UnicodeCaseTableData              : Ptr64 Void
+0x0B8 NumberOfProcessors                : Uint4B
+0x0BC NtGlobalFlag                      : Uint4B
+0x0C0 CriticalSectionTimeout            : _LARGE_INTEGER
+0x0C8 HeapSegmentReserve                : Uint8B
+0x0D0 HeapSegmentCommit                 : Uint8B
+0x0D8 HeapDeCommitTotalFreeThreshold    : Uint8B
+0x0E0 HeapDeCommitFreeBlockThreshold    : Uint8B
+0x0E8 NumberOfHeaps                     : Uint4B
+0x0EC MaximumNumberOfHeaps              : Uint4B
+0x0F0 ProcessHeaps                      : Ptr64 Ptr64 Void
+0x0F8 GdiSharedHandleTable              : Ptr64 Void
+0x100 ProcessStarterHelper              : Ptr64 Void
+0x108 GdiDCAttributeList                : Uint4B
+0x110 LoaderLock                        : Ptr64 _RTL_CRITICAL_SECTION
+0x118 OSMajorVersion                    : Uint4B
+0x11C OSMinorVersion                    : Uint4B
+0x120 OSBuildNumber                     : Uint2B
+0x122 OSCSDVersion                      : Uint2B
+0x124 OSPlatformId                      : Uint4B
+0x128 ImageSubsystem                    : Uint4B       ; IMAGE_SUBSYSTEM_WINDOWS_*
+0x12C ImageSubsystemMajorVersion        : Uint4B
+0x130 ImageSubsystemMinorVersion        : Uint4B
+0x138 ActiveProcessAffinityMask         : Uint8B
+0x140 GdiHandleBuffer                   : [60] Uint4B
+0x230 PostProcessInitRoutine            : Ptr64
+0x238 TlsExpansionBitmap                : Ptr64 Void
+0x240 TlsExpansionBitmapBits            : [32] Uint4B
+0x2C0 SessionId                         : Uint4B
+0x2C8 AppCompatFlags                    : _ULARGE_INTEGER
+0x2D0 AppCompatFlagsUser                : _ULARGE_INTEGER
+0x2D8 pShimData                         : Ptr64 Void
+0x2E0 AppCompatInfo                     : Ptr64 Void
+0x2E8 CSDVersion                        : _UNICODE_STRING
+0x2F8 ActivationContextData             : Ptr64 _ACTIVATION_CONTEXT_DATA
+0x300 ProcessAssemblyStorageMap         : Ptr64
+0x308 SystemDefaultActivationContextData: Ptr64 _ACTIVATION_CONTEXT_DATA
+0x310 SystemAssemblyStorageMap          : Ptr64
+0x318 MinimumStackCommit                : Uint8B
+0x320 SparePointers                     : [2] Ptr64 Void
+0x330 PatchLoaderData                   : Ptr64 Void
+0x338 ChpeV2ProcessInfo                 : Ptr64 _CHPEV2_PROCESS_INFO    ; ARM64EC
+0x340 AppModelFeatureState              : Uint4B
+0x344 SpareUlongs                       : [2] Uint4B
+0x350 ActiveCodePage                    : Uint2B
+0x352 OemCodePage                       : Uint2B
+0x354 UseCaseMapping                    : Uint2B
+0x356 UnusedNlsField                    : Uint2B
+0x358 WerRegistrationData               : Ptr64 Void
+0x360 WerShipAssertPtr                  : Ptr64 Void
+0x368 EcCodeBitMap                      : Ptr64 Void    ; ARM64EC
+0x370 pImageHeaderHash                  : Ptr64 Void
+0x378 TracingFlags                      : Uint4B
        .HeapTracingEnabled              : bit 0
        .CritSecTracingEnabled           : bit 1
        .LibLoaderTracingEnabled         : bit 2
+0x380 CsrServerReadOnlySharedMemoryBase : Uint8B
+0x388 TppWorkerpListLock                : Uint8B
+0x390 TppWorkerpList                    : _LIST_ENTRY
+0x3A0 WaitOnAddressHashTable            : [128] Ptr64
+0x7A0 TelemetryCoverageHeader           : Ptr64
+0x7A8 CloudFileFlags                    : Uint4B
+0x7AC CloudFileDiagFlags                : Uint4B
+0x7B0 PlaceholderCompatibilityMode      : Char
+0x7B1 PlaceholderCompatibilityModeReserved : [7] Char
+0x7B8 LeapSecondData                    : Ptr64 _LEAP_SECOND_DATA
+0x7C0 LeapSecondFlags                   : Uint4B
+0x7C4 NtGlobalFlag2                     : Uint4B
```

---

## _RTL_USER_PROCESS_PARAMETERS Field Map

The block passed across the kernel boundary at `NtCreateUserProcess` time. Built by `RtlCreateProcessParametersEx` in the parent, written into the child's address space as a contiguous blob with internal pointers normalized to offsets-from-base, then re-normalized after mapping.

```
+0x000 MaximumLength                     : Uint4B
+0x004 Length                            : Uint4B
+0x008 Flags                             : Uint4B       ; RTL_USER_PROC_PARAMS_NORMALIZED etc.
+0x00C DebugFlags                        : Uint4B
+0x010 ConsoleHandle                     : Ptr64 Void
+0x018 ConsoleFlags                      : Uint4B
+0x020 StandardInput                     : Ptr64 Void
+0x028 StandardOutput                    : Ptr64 Void
+0x030 StandardError                     : Ptr64 Void
+0x038 CurrentDirectory                  : _CURDIR
+0x050 DllPath                           : _UNICODE_STRING
+0x060 ImagePathName                     : _UNICODE_STRING
+0x070 CommandLine                       : _UNICODE_STRING
+0x080 Environment                       : Ptr64 Void
+0x088 StartingX                         : Uint4B
+0x08C StartingY                         : Uint4B
+0x090 CountX                            : Uint4B
+0x094 CountY                            : Uint4B
+0x098 CountCharsX                       : Uint4B
+0x09C CountCharsY                       : Uint4B
+0x0A0 FillAttribute                     : Uint4B
+0x0A4 WindowFlags                       : Uint4B
+0x0A8 ShowWindowFlags                   : Uint4B
+0x0B0 WindowTitle                       : _UNICODE_STRING
+0x0C0 DesktopInfo                       : _UNICODE_STRING
+0x0D0 ShellInfo                         : _UNICODE_STRING
+0x0E0 RuntimeData                       : _UNICODE_STRING
+0x0F0 CurrentDirectores                 : [32] _RTL_DRIVE_LETTER_CURDIR
+0x3F0 EnvironmentSize                   : Uint8B
+0x3F8 EnvironmentVersion                : Uint8B
+0x400 PackageDependencyData             : Ptr64 Void
+0x408 ProcessGroupId                    : Uint4B
+0x40C LoaderThreads                     : Uint4B
+0x410 RedirectionDllName                : _UNICODE_STRING
+0x420 HeapPartitionName                 : _UNICODE_STRING
+0x430 DefaultThreadpoolCpuSetMasks      : Ptr64 Uint8B
+0x438 DefaultThreadpoolCpuSetMaskCount  : Uint4B
+0x43C DefaultThreadpoolThreadMaximum    : Uint4B
+0x440 HeapMemoryTypeMask                : Uint4B
```

### ProcessParameters Flags

```
RTL_USER_PROC_PARAMS_NORMALIZED        0x00000001
RTL_USER_PROC_PROFILE_USER             0x00000002
RTL_USER_PROC_PROFILE_KERNEL           0x00000004
RTL_USER_PROC_PROFILE_SERVER           0x00000008
RTL_USER_PROC_RESERVE_1MB              0x00000020
RTL_USER_PROC_RESERVE_16MB             0x00000040
RTL_USER_PROC_CASE_SENSITIVE           0x00000080
RTL_USER_PROC_DISABLE_HEAP_DECOMMIT    0x00000100
RTL_USER_PROC_DLL_REDIRECTION_LOCAL    0x00001000
RTL_USER_PROC_APP_MANIFEST_PRESENT     0x00002000
RTL_USER_PROC_IMAGE_KEY_MISSING        0x00004000
RTL_USER_PROC_OPTIN_PROCESS            0x00020000
```

When `RTL_USER_PROC_PARAMS_NORMALIZED` is set, all the embedded `UNICODE_STRING.Buffer` pointers are absolute VAs; when clear, they're offsets from `&pp`. `RtlNormalizeProcessParams` flips the flag and fixes them up, `RtlDeNormalizeProcessParams` reverses. Tooling that reads command lines via `ReadProcessMemory` must check the flag before dereferencing.

---

## Per-Architecture Differences

**x86 (32-bit)**: PEB lives at `fs:[0x30]`, TEB at `fs:[0x18]`. PEB layout is similar but every pointer is 4 bytes — total size ~0x480. `ProcessParameters` at +0x10 (not 0x20).

**WoW64**: a 32-bit process running on 64-bit Windows has **two PEBs**:

- 32-bit PEB at `fs:[0x30]` (inside the 4GB region the WoW64 image uses).
- 64-bit PEB at `gs:[0x60]` (used by the WoW64 emulation layer in ntdll.dll's 64-bit copy).

`NtQueryInformationProcess(ProcessWow64Information)` returns the 32-bit PEB pointer from a 64-bit observer process. The two PEBs are not kept synchronized — modifying one does not affect the other. Anti-debug tricks abuse this: a debugger that only resets the 32-bit `BeingDebugged` byte leaves the 64-bit one at 1, and a clever check via the 64-bit ntdll detects the difference.

**ARM64**: PEB at `x18`, but `x18` is a TEB pointer; the PEB is reached the same way as on x64 (deref). ARM64EC (Compiled Hybrid PE) processes have an additional `ChpeV2ProcessInfo` field at +0x338 carrying the x64-emulation jump tables.

**ARM64 + WoW**: ARM64 can run x86 (via xtajit64 JIT), x64 (also via xtajit64), and ARM32 (legacy). Each emulation flavor introduces its own PEB-twin. Tools reading PEB data on ARM64 systems must select the right one based on `IMAGE_FILE_MACHINE_*` of the target.

---

## Anti-Debug Fields and Bits

`_PEB.BeingDebugged` is just the most famous of nearly a dozen debugger-presence signals visible from user-mode. The complete catalog:

```
PEB.BeingDebugged                      ; classic 1-byte flag
PEB.NtGlobalFlag                       ; bits FLG_HEAP_ENABLE_TAIL_CHECK (0x10),
                                       ;     FLG_HEAP_ENABLE_FREE_CHECK (0x20),
                                       ;     FLG_HEAP_VALIDATE_PARAMETERS (0x40)
                                       ; set when launched under debugger
PEB.ProcessHeap.Flags                  ; HEAP_GROWABLE | HEAP_VALIDATE_PARAMETERS_ENABLED
                                       ; & HEAP_FLAGS_BEING_DEBUGGED bits
PEB.ProcessHeap.ForceFlags             ; same; should be 0 on non-debugged
PEB.IFEOKey                            ; non-NULL if Image File Execution Options
                                       ; "Debugger" registry key is set
PEB.NtGlobalFlag2                      ; Win11+ additional global flags
TEB.LastErrorValue                     ; can be probed by anti-debug code
TEB.NtTib.ArbitraryUserPointer         ; some debuggers stash data here
TEB.GdiClientPID                       ; GDI association exposes win32k debugger state
NtQueryInformationProcess.ProcessDebugPort         ; 0 if no debugger
NtQueryInformationProcess.ProcessDebugFlags        ; reciprocal of inherit
NtQueryInformationProcess.ProcessDebugObjectHandle ; non-NULL handle if attached
NtQueryInformationProcess.ProcessBreakOnTermination ; critical bit
NtQuerySystemInformation.SystemKernelDebuggerInformation ; kd attached
```

The cheap reads (PEB) are spoofable from user-mode (an anti-anti-debug tool zeros them). The native-API queries are also spoofable but require the spoof to live in kernel (most commercial unpacking tools do).

A subtler signal: `KUSER_SHARED_DATA.KdDebuggerEnabled` at the fixed address `0x7FFE02D4` (user-readable). A kernel debugger flips this. Malware reads it without any syscall:

```c
UCHAR kd = *(UCHAR*)0x7FFE02D4;
if (kd & 0x02) anti_debug();   // KD attached
```

### Anti-Debug Matrix

![Anti-Debug Matrix](assets/Lesson-02-antidebug-matrix.svg)

#### PEB Direct Checks (User-Mode, Spoofable)

| Check | Normal | Debugged | Bypass |
|---|---|---|---|
| `PEB.BeingDebugged` (+0x002) | 0 | 1 | Write 0 to PEB+2 |
| `PEB.NtGlobalFlag` (+0x0BC) | 0x00 | 0x70 | Write 0 to PEB+0xBC |
| `ProcessHeap.Flags` (+0x70) | 0x02 | 0x50000062 | Patch heap header |
| `ProcessHeap.ForceFlags` (+0x74) | 0x00 | 0x40000060 | Patch heap header |
| `PEB.IFEOKey` (+0x058) | NULL | non-NULL | Clear IFEO reg key |
| `KUSD.KdDebuggerEnabled` (0x7FFE02D4) | 0x00 | bit 1 set | **Requires kernel** |
| `OutputDebugString` + `GetLastError` | GLE preserved | GLE changed | Hook OutputDebugString |
| Ldr list: known debugger DLLs | absent | dbghelp.dll present | Hide DLL from Ldr |
| WoW64 dual-PEB desync | both = 0 | one PEB = 1 | Zero both PEBs |

#### Kernel-Level Checks (NtQuery*, Harder to Spoof)

| API | Signal |
|---|---|
| `NtQueryInformationProcess(ProcessDebugPort = 7)` | non-zero = debugger attached |
| `NtQueryInformationProcess(ProcessDebugObjectHandle = 30)` | valid handle = debugger |
| `NtQueryInformationProcess(ProcessDebugFlags = 31)` | 0 = debugger present |
| `CheckRemoteDebuggerPresent()` | TRUE = remote/kernel debug |
| `NtQuerySystemInformation(SystemKernelDebuggerInfo)` | kd attached (global) |

Spoofing kernel-level checks requires a kernel driver (TitanHide hooks `NtQueryInformationProcess` in SSDT) or hypervisor-level interception (DdiMon, HyperDbg).

---

## _PEB_LDR_DATA and _LDR_DATA_TABLE_ENTRY — Extended

The three module lists (`InLoadOrderModuleList`, `InMemoryOrderModuleList`, `InInitializationOrderModuleList`) all point at slightly different offsets inside the same `_LDR_DATA_TABLE_ENTRY` nodes. The complete entry layout on Win 11 23H2:

```
+0x000 InLoadOrderLinks                  : _LIST_ENTRY
+0x010 InMemoryOrderLinks                : _LIST_ENTRY
+0x020 InInitializationOrderLinks        : _LIST_ENTRY
+0x030 DllBase                           : Ptr64 Void
+0x038 EntryPoint                        : Ptr64 Void
+0x040 SizeOfImage                       : Uint4B
+0x048 FullDllName                       : _UNICODE_STRING
+0x058 BaseDllName                       : _UNICODE_STRING
+0x068 FlagGroup                         : [4] UChar
+0x068 Flags                             : Uint4B
        .PackagedBinary                  : bit 0
        .MarkedForRemoval                : bit 1
        .ImageDll                        : bit 2
        .LoadNotificationsSent           : bit 3
        .TelemetryEntryProcessed         : bit 4
        .ProcessStaticImport             : bit 5
        .InLegacyLists                   : bit 6
        .InIndexes                       : bit 7
        .ShimDll                         : bit 8
        .InExceptionTable                : bit 9
        .LoadInProgress                  : bit 12
        .LoadConfigProcessed             : bit 13
        .EntryProcessed                  : bit 14
        .ProtectDelayLoad                : bit 15
        .ProcessAttachCalled             : bit 18
        .ProcessAttachFailed             : bit 19
        .CorDeferredValidate             : bit 20
        .CorImage                        : bit 21
        .DontRelocate                    : bit 22
        .CorILOnly                       : bit 23
        .ChpeImage                       : bit 24
        .ChpeEmulatorImage               : bit 25
        .Redirected                      : bit 28
        .CompatDatabaseProcessed         : bit 31
+0x06C ObsoleteLoadCount                 : Uint2B
+0x06E TlsIndex                          : Uint2B
+0x070 HashLinks                         : _LIST_ENTRY
+0x080 TimeDateStamp                     : Uint4B
+0x088 EntryPointActivationContext       : Ptr64
+0x090 Lock                              : Ptr64 Void
+0x098 DdagNode                          : Ptr64 _LDR_DDAG_NODE
+0x0A0 NodeModuleLink                    : _LIST_ENTRY
+0x0B0 LoadContext                       : Ptr64 _LDRP_LOAD_CONTEXT
+0x0B8 ParentDllBase                     : Ptr64 Void
+0x0C0 SwitchBackContext                 : Ptr64 Void
+0x0C8 BaseAddressIndexNode              : _RTL_BALANCED_NODE
+0x0E0 MappingInfoIndexNode              : _RTL_BALANCED_NODE
+0x0F8 OriginalBase                      : Uint8B
+0x100 LoadTime                          : _LARGE_INTEGER
+0x108 BaseNameHashValue                 : Uint4B
+0x10C LoadReason                        : _LDR_DLL_LOAD_REASON
+0x110 ImplicitPathOptions               : Uint4B
+0x114 ReferenceCount                    : Uint4B
+0x118 DependentLoadFlags                : Uint4B
+0x11C SigningLevel                      : UChar
```

The `Flags.ShimDll`/`Flags.Redirected`/`Flags.ChpeImage` bits are diagnostic gold: a non-zero `ShimDll` means the AppCompat shim engine injected this DLL, `Redirected` indicates ApiSet redirection rewrote the import, `ChpeImage` is set on ARM64EC hybrid binaries.

---

## KernelCallbackTable — Full Attack Surface

`PEB.KernelCallbackTable` is an array of ~80 user-mode function pointers used by `win32k.sys` whenever it needs to call back into user-mode (paint a window, dispatch a message, run a hook). The first few entries:

```
[0]  __fnCOPYDATA            ; WM_COPYDATA
[1]  __fnCOPYGLOBALDATA      ; cross-process WM_COPYDATA
[2]  __fnDWORD               ; generic 1-DWORD callback
[3]  __fnNCDESTROY           ; WM_NCDESTROY
[4]  __fnDWORDOPTINF         ; ...
[5]  __fnINOUTDRAG           ; drag callback
[6]  __fnGETTEXTLENGTHS
[7]  __fnINCBOXSTRINGW
[8]  __fnINPUTLANGCHANGE
...
```

**Hijack pattern** (well-known in 2018–2022 red-team toolkits): a process opens a target's handle with `PROCESS_VM_WRITE`, walks `PEB.KernelCallbackTable`, rewrites one entry (say `__fnDWORD`) to point at shellcode mapped into the target, then triggers a `SendMessage` that causes win32k to invoke the slot. Result: **code execution in the target without `CreateRemoteThread`**. CFG mitigates because the target's CFG bitmap forbids indirect calls to non-CFG-valid targets; processes with `PROCESS_CREATION_MITIGATION_POLICY_CONTROL_FLOW_GUARD_ALWAYS_ON` are immune.

**Detection**: monitor cross-process writes targeting `PEB + 0x58` via Sysmon Event 10 or ETW Threat Intelligence. The destination address is unusual enough to be a high-signal IOC.

---

## FLS Slots and Process-Exit Pitfalls

`FlsAlloc`/`FlsSetValue`/`FlsGetValue` are the fiber-local storage primitives, but they double as a generic "run this callback when the thread or process exits" mechanism. Slot bookkeeping lives in PEB-adjacent structures, and the loader runs the callbacks during `LdrShutdownProcess` after DLL detach but before the kernel does final cleanup.

Two pitfalls:

1. **FLS callback after DLL unload**: if the FLS slot's owning DLL was already freed via `FreeLibrary`, the callback pointer points into freed memory. Result: AV during shutdown. Always `FlsFree` in `DLL_PROCESS_DETACH`.
2. **Reentrant FLS**: an FLS callback that calls `FlsSetValue` on another slot can recurse indefinitely if the slots reference each other. The loader does not detect cycles.

---

## Code in Practice — Variant B (Anti-Debug Check Matrix)

The previous sample dumped the PEB once. This variant runs every known PEB-derived anti-debug check and reports them as a matrix — useful for both red-team payload self-checks and blue-team analysis of suspect binaries via dynamic execution.

```cpp
// cl /EHsc /std:c++17 antidebug_matrix.cpp /link ntdll.lib
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

#pragma comment(lib, "ntdll.lib")

typedef NTSTATUS (NTAPI* pNtQIP)(HANDLE, ULONG, PVOID, ULONG, PULONG);

int wmain(void) {
    HMODULE nt = GetModuleHandleW(L"ntdll.dll");
    auto NtQueryInformationProcess = (pNtQIP)GetProcAddress(nt, "NtQueryInformationProcess");

#ifdef _WIN64
    PPEB peb = (PPEB)__readgsqword(0x60);
#else
    PPEB peb = (PPEB)__readfsdword(0x30);
#endif

    // 1. BeingDebugged
    wprintf(L"BeingDebugged                    : %u\n", peb->BeingDebugged);

    // 2. NtGlobalFlag at offset 0xBC on x64
    ULONG nflag = *(PULONG)((PUCHAR)peb + 0xBC);
    BOOL heapDebug = (nflag & 0x70) != 0;     // mask of FLG_HEAP_*
    wprintf(L"NtGlobalFlag                     : 0x%08lX (heap-debug=%d)\n",
        nflag, heapDebug);

    // 3. ProcessHeap.Flags / ForceFlags  (at +0x70 / +0x74 of _HEAP on x64)
    PVOID heap = *(PVOID*)((PUCHAR)peb + 0x30);
    ULONG hFlags = *(PULONG)((PUCHAR)heap + 0x70);
    ULONG hForce = *(PULONG)((PUCHAR)heap + 0x74);
    wprintf(L"ProcessHeap.Flags / ForceFlags   : 0x%08lX / 0x%08lX\n", hFlags, hForce);

    // 4. NtQueryInformationProcess(ProcessDebugPort=7)
    HANDLE port = NULL;
    NtQueryInformationProcess(GetCurrentProcess(), 7, &port, sizeof(port), NULL);
    wprintf(L"ProcessDebugPort                 : %p\n", port);

    // 5. NtQueryInformationProcess(ProcessDebugObjectHandle=30)
    HANDLE dobj = NULL;
    NtQueryInformationProcess(GetCurrentProcess(), 30, &dobj, sizeof(dobj), NULL);
    wprintf(L"ProcessDebugObjectHandle         : %p\n", dobj);

    // 6. NtQueryInformationProcess(ProcessDebugFlags=31) -- inverse of "inherit"
    ULONG dflags = 0;
    NtQueryInformationProcess(GetCurrentProcess(), 31, &dflags, sizeof(dflags), NULL);
    wprintf(L"ProcessDebugFlags                : 0x%08lX  (0=debugger present)\n", dflags);

    // 7. CheckRemoteDebuggerPresent
    BOOL remote = FALSE;
    CheckRemoteDebuggerPresent(GetCurrentProcess(), &remote);
    wprintf(L"CheckRemoteDebuggerPresent       : %d\n", remote);

    // 8. KUSER_SHARED_DATA.KdDebuggerEnabled  at 0x7FFE02D4
    UCHAR kd = *(volatile UCHAR*)0x7FFE02D4;
    wprintf(L"KdDebuggerEnabled (KUSD)         : 0x%02X  (bit1=KD attached)\n", kd);

    // 9. OutputDebugString trick: GetLastError preserved?
    SetLastError(0xDEADBEEF);
    OutputDebugStringW(L"probe");
    DWORD err = GetLastError();
    wprintf(L"OutputDebugString preserves GLE  : %s\n",
        err == 0xDEADBEEF ? L"yes (no debugger)" : L"no (debugger likely)");

    return 0;
}
```

**What to look for**: run it (a) standalone, (b) under WinDbg, (c) under x64dbg with ScyllaHide enabled. The standalone run is the baseline. WinDbg flips `BeingDebugged`, `NtGlobalFlag`, heap flags, and `ProcessDebugPort` simultaneously — most anti-debug authors only check one. ScyllaHide hides `BeingDebugged` and `ProcessDebugPort` but typically misses `KdDebuggerEnabled` (a kernel-debugger artefact). The `OutputDebugString` trick is a fun one: when no debugger is attached, `OutputDebugStringA/W` doesn't touch `GetLastError`; when one is attached, it sets `LastError` because the debug-event delivery path overwrites the slot.

---

## Detection / EDR / Red-Team Angles

| Signal | Technique | Detection |
|---|---|---|
| Cross-process write at `PEB+2` | 1-byte write to `BeingDebugged` — ScyllaHide-style cloaking | ETW Threat Intelligence `NtWriteVirtualMemory` events surface size and destination |
| Ldr list manipulation | Classic shellcode walks `InMemoryOrderModuleList` to resolve kernel32/ntdll. Rootkits unlink DLL entries to hide injected modules | Enumerate all three lists independently and compare; hidden module appears in at most 2 of 3 |
| KernelCallbackTable swap | Cross-process write to `PEB + 0x58` overwrites callback slot | Sysmon Event 10 cross-process write to `PEB + 0x58` |
| `ProcessParameters.CommandLine` overwrite | Command-line spoofing post-`LdrInitializeThunk` | Discrepancy between `CommandLine` and original `RtlCreateProcessParametersEx`-time content; embedded NUL or trailing garbage fingerprint |
| PEB walking for IAT-less imports | Position-independent shellcode resolves `LoadLibrary`/`GetProcAddress` by hashing `BaseDllName` against pre-computed hashes (0x0E4A1FE0 for kernel32.dll) | ML-based memory-region classifiers spot RWX shellcode pages |
| `PEB.ImageBaseAddress` mismatch | Process hollowing replaces EXE mapping but leaves PEB pointing at old base | Compare image-load events against PEB base |

---

## Pitfalls

1. **64-bit vs 32-bit PEB on WoW64**: writing to one doesn't update the other. Anti-debug tools that only zero one byte leave the other readable.
2. **Reading ProcessParameters for another process**: must use `ReadProcessMemory` with the right PEB offset and then follow the `UNICODE_STRING.Buffer` pointer which itself lives in the target's address space — a second `ReadProcessMemory` call.
3. **Ldr is NULL early in process lifetime**: between `NtCreateUserProcess` returning and `LdrpInitialize` running, `PEB.Ldr` is NULL. Code injected via `CREATE_SUSPENDED` + early `SetThreadContext` must wait for the loader to populate it.
4. **PEB lock contention**: `PEB.FastPebLock` is a critical section; holding it across long operations (a `LoadLibrary` from inside a `DllMain` callback that already runs under loader lock) is a classic deadlock.
5. **Wow64Process field meaning**: not NULL means "this process is WoW64". On ARM64 with x86-on-ARM, it's also non-NULL but points to ARM-specific emulator data. Don't infer architecture from it alone.
6. **ImageBaseAddress after manual-mapping**: process hollowing replaces the EXE's mapping but leaves `PEB.ImageBaseAddress` pointing at the old base. A defender checking image-load events against the PEB base finds a mismatch.
7. **Heap layout depends on Heap implementation**: the offsets 0x70/0x74 for `Flags`/`ForceFlags` are for the NT heap. Segment Heap (default for some apps since Win10 1809) has a different layout — the same anti-debug check returns garbage.
8. **NtGlobalFlag is also set for gflags-instrumented processes**: a benign Application Verifier session looks identical to a debugger to a naive check.

---

## Quick Revision Summary

- **_PEB** = user-mode per-process structure, ~0x7C8 bytes, readable/writable from user-mode
- **BeingDebugged** = classic anti-debug byte at +0x002, set by `DbgkpPostFakeProcessCreateMessages`
- **Ldr** = three doubly-linked circular lists of loaded modules (Load order, Memory order, Init order)
- **ProcessParameters** = command line, image path, environment block; normalize/denormalize with `RtlNormalizeProcessParams`
- **KernelCallbackTable** = ~80 user-mode function pointers for win32k callbacks — hijack target for code exec without `CreateRemoteThread`
- **NtGlobalFlag** = heap debug flags (0x70 mask) — anti-debug signal
- **WoW64** = two PEBs (32-bit + 64-bit), not synchronized — anti-debug desync vector
- **ARM64EC** = `ChpeV2ProcessInfo` at +0x338 for hybrid PE metadata
- **Anti-debug** = ~15 signals from PEB/TEB/KUSD/NtQuery — cheap reads spoofable, kernel checks need driver
- **Detection** = cross-process writes to PEB+2/+0x58, Ldr list inconsistency, CommandLine desync
