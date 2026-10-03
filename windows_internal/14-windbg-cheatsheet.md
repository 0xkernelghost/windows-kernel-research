# 🧰 14 — WinDbg Cheat Sheet for Kernel Research

> Part of the [Windows Internals — For Kernel Researchers](README.md) series.

| | |
|---|---|
| ⏱️ Scope | Setup · command families · worked walks · bugcheck triage · verifier · workflows |
| 🔗 Prev | [13 — Instrumentation](13-instrumentation.md) · **Back to:** [README](README.md) |

> **Note:** every transcript in this file is **abridged and illustrative** — your addresses, counts and offsets will differ. All commands are standard WinDbg/`kd`.

---

## 📑 Contents

| § | Section |
|:-:|---------|
| 14.1 | [Setup & Symbols](#141-setup--symbols) |
| 14.2 | [Which Category for Which Problem](#142-which-category-for-which-problem) |
| 14.3 | [Worked Example — Process & Token Walk](#143-worked-example--process--token-walk) |
| 14.4 | [Memory Work](#144-memory-work) |
| 14.5 | [Pool Work](#145-pool-work) |
| 14.6 | [Objects & Handles](#146-objects--handles) |
| 14.7 | [I/O Work](#147-io-work) |
| 14.8 | [CPU & Interrupt State](#148-cpu--interrupt-state) |
| 14.9 | [Context & Breakpoints](#149-context--breakpoints) |
| 14.10 | [Bugcheck Analysis](#1410-bugcheck-analysis) |
| 14.11 | [Driver Verifier](#1411-driver-verifier) |
| 14.12 | [The Cheat Sheet — Kernel Research Edition](#1412-the-cheat-sheet--kernel-research-edition) |
| 14.13 | [Scripting & Research Workflows](#1413-scripting--research-workflows) |

---

## 14.1 Setup & Symbols

```text
:: Symbol path (the single most important setup step)
set _NT_SYMBOL_PATH=srv*C:\symbols*https://msdl.microsoft.com/download/symbols

:: Target side — enable network kernel debugging
bcdedit /debug on
bcdedit /dbgsettings net hostip:<IP> port:50000 key:1.2.3.4

:: Host side
windbg -k net:port=50000,key=1.2.3.4     :: or -kl for local kernel debugging
```

```text
0: kd> .symfix                     ; default to the Microsoft symbol server
0: kd> .reload /f                  ; force-resolve symbols
0: kd> lm m nt                     ; list the nt module + its info
0: kd> lmvm ntoskrnl               ; build details (timestamp = build identity)
```

## 14.2 Which Category for Which Problem

```mermaid
flowchart LR
    P0["❓ What am I hunting?"]:::q
    A["🧬 A process / its token<br/>→ §14.3"]:::a
    B["🧮 A bad address / page fault<br/>→ §14.4"]:::a
    C["🛢️ Pool corruption<br/>→ §14.5"]:::a
    D["📦 Object / handle questions<br/>→ §14.6"]:::a
    E["🔌 Driver / IRP / hang<br/>→ §14.7"]:::a
    F["💀 A bugcheck<br/>→ §14.10"]:::a
    G["🎲 Everything else<br/>→ §14.12"]:::a

    P0 --> A
    P0 --> B
    P0 --> C
    P0 --> D
    P0 --> E
    P0 --> F
    P0 --> G

    classDef q fill:#212f3d,stroke:#85929e,color:#ffffff
    classDef a fill:#1a5276,stroke:#aed6f1,color:#ffffff
```

## 14.3 Worked Example — Process & Token Walk

```text
0: kd> !process 0 0 cmd.exe
PROCESS ffff938e6c9e9080
    SessionId: 1  Cid: 1234    Peb: 0098e000  ParentCid: 0f34
    DirBase: 4a3b9000  ObjectTable: ffffda86f3352ec0  HandleCount:  32.
    Image: cmd.exe

0: kd> dt nt!_EPROCESS ffff938e6c9e9080 UniqueProcessId ImageFileName Token
   +0x440 UniqueProcessId  : 0x00000000`00001234 Void
   +0x4b8 Token            : _EX_FAST_REF
   +0x5a8 ImageFileName    : [15]  "cmd.exe"
        (offsets shown for a Win10 2004-era build — build-specific, illustrative)

0: kd> !token <token-pointer & ~0xF>       ; strip the EX_FAST_REF low nibble (see 03 — Processes)
Token ffffda86f2a4c060 is an impersonation token? no ...
    User: S-1-5-21-...-1001
    Groups: ... BUILTIN\Users ...
    Privs:  19 0x000000013 SeShutdownPrivilege ...
```

Then go deeper:

```text
0: kd> !process ffff938e6c9e9080 7        ; full listing: all threads + stacks
0: kd> .process /p ffff938e6c9e9080       ; switch page tables to that process
0: kd> !peb                               ; PEB of the now-current process
0: kd> !teb                               ; current thread's TEB
0: kd> dt nt!_TOKEN <addr> Privileges TokenId
```

## 14.4 Memory Work

```text
0: kd> !pte 00007ff6`aaa51000        ; decompose a user VA into its walk
    PDE at ...  PTE at ...
    contains 0000000007DD3063   contains 800000000475E867
    pfn 7dd3       ---DA--KWEV        pfn 475e6      ---DA--U-V
    (flag letters = Present/Write/User/eXecute/... per the PTE bit table — see 05 — Memory)

0: kd> !vtop 4a3b9000 00007ff6aaa51000     ; manual translation via DirBase
0: kd> !vad <VadRoot from !process>        ; the process's VAD tree
0: kd> !vm                                  ; system memory stats
0: kd> !memusage                            ; PFN database summary
```

Reading `!pte` output is a skill in itself: the flag letters mirror the PTE bit table — `U` user, `K` kernel, `E` execute-allowed, `V` valid, `A` accessed, `D` dirty.

## 14.5 Pool Work

```text
0: kd> !pool ffff938e6c9e9080         ; which pool page holds this allocation?
0: kd> !poolused                      ; tag-based usage summary (non-paged + paged)
0: kd> !poolfind Proc                 ; every live allocation tagged 'Proc'
```

- `!pool` on a suspicious pointer answers "is this even pool memory, whose tag, what neighbours" — the first command in every pool-corruption investigation.
- With **special pool** active (§14.11), `!pool` shows the isolated page + guard state instead.

## 14.6 Objects & Handles

```text
0: kd> !object \BaseNamedObjects      ; list a namespace directory (see 07 — Objects)
0: kd> !object \ObjectTypes           ; every _OBJECT_TYPE
0: kd> !object <address>              ; dump one object: header, type, name

0: kd> !handle 0 0 ffff938e6c9e9080   ; list ALL handles of a process
0: kd> !handle 1234                   ; full detail for one handle value
0: kd> !sd <security-descriptor>      ; SD → owner/DACL/SACL
0: kd> !acl <acl-address>             ; ACE walk (see 10 — Security)
```

## 14.7 I/O Work

```text
0: kd> !drvobj \Driver\Disk           ; driver object + its device objects (see 08 — I/O)
0: kd> !devstack <device-object>      ; who is attached above/below
0: kd> !devnode 0 1                   ; the PnP device tree
0: kd> !irp <irp-address>             ; full IRP: stack locations + status
0: kd> !irpfind                       ; all outstanding IRPs (hung-I/O hunts)
```

## 14.8 CPU & Interrupt State

```text
0: kd> !pcr                           ; KPCR of current CPU: IDT/GDT/TSS/threads
0: kd> !idt                           ; interrupt dispatch table entries
0: kd> !irql                          ; current IRQL (the ladder lives in 04 — Threads)
0: kd> !running                       ; what runs on every CPU right now
0: kd> !dpcs                          ; queued DPCs per CPU
```

*(Use `!pcr 0`, `!pcr 1` … to walk processors; the per-CPU story is where IRQL/DPC bugs live.)*

## 14.9 Context & Breakpoints

```text
0: kd> .process /i ffff938e6c9e9080   ; INVASIVE switch — re-executes, needs 'g'
0: kd> g
0: kd> .thread <ethread>              ; switch thread context
0: kd> bp nt!NtCreateFile             ; breakpoint on syscall entry
0: kd> ba r1 nt!_EPROCESS+0x4b8       ; hardware watchpoint on a Token field
0: kd> bu mydrv!DriverEntry           ; unresolved bp — set before the driver loads
```

## 14.10 Bugcheck Analysis

```text
0: kd> !analyze -v                    ; THE first command after any crash
    BUGCHECK_CODE:  139 (KERNEL_SECURITY_CHECK_FAILURE)   ; etc.
    STACK_TEXT:  ...
0: kd> .bugcheck                      ; raw code + parameters
0: kd> kv                             ; stack with frame info
0: kd> .trap <address>                ; switch into a trap frame from the stack
0: kd> .cxr <address>                 ; switch into a context record
0: kd> .exr <address>                 ; exception record decode
```

Method: `!analyze -v` → read the blamed module/stack → `.trap/.cxr` into the faulting context → `r`/`kv`/`dt` the involved structures. The bugcheck *code family* (pool corruption vs IRQL vs security check) tells you which file of this series to re-read.

## 14.11 Driver Verifier

```text
:: target machine
verifier /standard /driver mydrv.sys      ; pool + IRQL + locking discipline
verifier /faults 5                        ; low-resources simulation
verifier /reset
```

```text
0: kd> !verifier                          ; verifier state in the debugger
```

Special pool (part of `/standard`) isolates chosen tags: an overflow faults instantly at the guard — converting silent corruption into an exact crash site.

## 14.12 The Cheat Sheet — Kernel Research Edition

Every command below is standard WinDbg/`kd` — grouped by what you are actually *doing*, not by extension name. Scan the category, take the command, go.

### A. Session, housekeeping & symbols (general)

| Purpose | Command | Notes |
|---------|---------|-------|
| Target version/uptime | `vertarget` | build identity + session age |
| Last break reason | `.lastevent` | why am I sitting at a prompt |
| Session timing | `.time` | kernel/user time consumed |
| Symbol server | `.symfix` / `.symfix+` | set / *append* the MS symbol path |
| Custom symbol path | `.sympath srv*C:\sym*https://msdl.microsoft.com/download/symbols` | same as `_NT_SYMBOL_PATH` |
| Force reload | `.reload /f` (per module: `.reload /f nt`) | after build/test cycles |
| Diagnose symbol misses | `!sym noisy` | shows *why* a symbol failed |
| Module list | `lm` · `lm m <pattern>` · `lmvm <module>` | timestamp = build fingerprint |
| Module deep info | `!lmi <module>` | checksum, PDB path, load address |
| Number decode | `.formats 0x1a2b3c` | hex/dec/ascii/FILETIME in one shot |
| Hardware info | `!sysinfo cpu` | CPU/board details when target exposes them (also `bios`, `smbios` variants) |
| Clickable output | `.prefer_dml 1` | DML links for every extension |

### B. Process & thread recon (kernel)

| Purpose | Command | Notes |
|---------|---------|-------|
| List processes | `!process 0 0` | EPROCESS, Cid, Peb, DirBase, ObjectTable |
| Filter by image | `!process 0 0 cmd.exe` | |
| Full process dump | `!process <eprocess> 7` | all threads + stacks |
| Run command per process | `!for_each_process "!process @#ProcessAddress 1"` | `@#ProcessAddress` alias resolves per process |
| Run command per thread | `!for_each_thread "<cmd>"` | same alias family |
| Switch process (paging) | `.process /p <eprocess>` | for `dt`/`!peb` in that space |
| Invasive switch | `.process /i <eprocess>` → `g` | needed before user-space breakpoints |
| Switch thread | `.thread <ethread>` | register/stack context |
| Ready threads | `!ready` | scheduler view: who is waiting for a CPU |
| Stack summary | `!stacks` | all threads at a glance — hang triage first stop |
| PEB / TEB | `!peb` · `!teb` | in switched context |
| Environment block | `!envvar` | current process env vars (after `.process /p`) |
| Token dump | `!token <addr>` | mask the `EX_FAST_REF` low nibble first (see 03 — Processes) |

### C. Memory — translate, inspect, search

| Purpose | Command | Notes |
|---------|---------|-------|
| Page walk | `!pte <va>` | flag letters mirror the PTE bits (see 05 — Memory) |
| Translate via DirBase | `!vtop <dirbase> <va>` | independent of current context |
| VAD tree | `!vad <vadroot>` | from `!process` output |
| User VA map | `!address <va>` | current process context |
| Read memory | `db` `dw` `dd` `dq` `da` `du` `dps <addr>` | `dps` = pointers + symbols |
| Inline deref | `dq poi(<addr>)` | `poi()` = pointer dereference |
| Structure size | `?? sizeof(nt!_EPROCESS)` | C++ evaluator; compare across builds |
| Field offsets (this build) | `dt nt!_EPROCESS` (no address) | prints every field's offset — *offset extraction in one command* |
| Search ASCII | `s -a <range> "text"` | |
| Search values | `s -d <range> <val32>` / `s -q <range> <val64>` | |
| Write memory | `ed / eq <addr> <value>` | ⚠️ live kernel — patch with a plan |
| Capture dump | `.dump C:\research\dump.dmp` | freeze the evidence |

### D. Pool, objects & handles

| Purpose | Command | Notes |
|---------|---------|-------|
| Whose pool page | `!pool <addr>` | tag, neighbours, page type |
| Tag accounting | `!poolused` | non-paged + paged by tag |
| Find by tag | `!poolfind <tag>` | every live block with that tag |
| Lookaside list | `!lookaside <addr>` | per-CPU cache state (see 06 — Pool) |
| Namespace walk | `!object \<path>` · `!object <addr>` | directories, types, one object |
| All handles | `!handle 0 0 <eprocess>` | |
| One handle | `!handle <value>` | entry incl. GrantedAccess mask |
| Security descriptor | `!sd <addr>` · `!acl <addr>` | owner/DACL/SACL, ACE order |
| SID decode | `!sid <addr>` | raw SID → readable string (see 10 — Security) |

### E. I/O, drivers & frameworks

| Purpose | Command | Notes |
|---------|---------|-------|
| Driver object | `!drvobj \Driver\<name>` | + its device objects |
| Device object | `!devobj <addr>` | |
| Attach chain | `!devstack <devobj>` | who sits above/below (see 08 — I/O) |
| PnP tree | `!devnode 0 1` | the whole device tree |
| Device extension | `!devext <devext-addr> <driver>` | interpret extension as driver's type |
| IRP decode | `!irp <addr>` | every IO_STACK_LOCATION |
| Outstanding IRPs | `!irpfind` | hung-I/O hunts |
| Minifilter world | `!fltkd.filters` · `!fltkd.volumes` | frames, altitudes |
| KMDF trace | `!wdfkd.wdflogdump <driver>` | framework in-flight log |

### F. CPU, IRQL, locks

| Purpose | Command | Notes |
|---------|---------|-------|
| Per-CPU state | `!pcr [n]` | KPCR: IDT/GDT/TSS/current thread |
| PRCB deep view | `!prcb [n]` | per-CPU dispatcher internals beyond `!pcr` |
| Interrupt table | `!idt` | vector → routine |
| Current IRQL | `!irql` | ladder in 04 — Threads |
| Who runs where | `!running` | all CPUs at a glance |
| DPC backlog | `!dpcs` | queued DPCs per CPU |
| Locks held | `!locks` | ERESOURCE ownership/contention |
| Deadlock audit | `!deadlock` | with verifier deadlock detection on |

### G. Breakpoints, stepping & stacks (general)

| Purpose | Command | Notes |
|---------|---------|-------|
| Software bp | `bp <sym>` | |
| Unresolved bp | `bu <module>!<sym>` | set *before* the driver loads |
| Wildcard bp | `bm <module>!<wild>` | |
| Hardware bp/watch | `ba r1 / w4 / x1 <addr>` | watch a Token field change live |
| Conditional (classic) | `bp nt!NtCreateFile "j (@rdx & 0x10000) ''; 'gc'"` | break only when `DELETE` (0x10000) requested — rdx = DesiredAccess |
| Conditional (Preview) | `bp /w "<expression>" <addr>` | expression condition, WinDbg Preview |
| Flow | `g` · `p` · `t` · `gu` | go / step over / into / out |
| Step to point | `pa <addr>` | step until address |
| Step to return | `pt` / `tt` | next ret of this/any frame |
| Trace + stats | `wt` | call-count profile of a function |
| Stack | `k` · `kv` · `kn` · `kP` | `kP` = full params per frame |
| Edit register | `r @rax=<value>` | rewrite context before `g` |
| Switch frame | `.frame <n>` → `dv` | locals (`/v` verbose, `/p` params) |
| Unassemble | `u <addr>` · `u <addr> L<50>` · `uf <func>` | `L<n>` = instruction count |
| Nearest symbol | `ln <addr>` | "what code owns this address" |
| Find symbols | `x nt!<pattern>` | |
| Structure dump | `dt nt!_<type> <addr>` · `dt -r2 ...` · selective `dt nt!_EPROCESS <addr> Field1 Field2` | |

### H. Crash triage

| Purpose | Command |
|---------|---------|
| Full automated analysis | `!analyze -v` |
| Raw bugcheck code/params | `.bugcheck` |
| Stack with arguments | `kv` |
| Trap frame context | `.trap <addr>` |
| Context record | `.cxr <addr>` · `.ecxr` |
| Exception record | `.exr <addr>` |

## 14.13 Scripting & Research Workflows

**Housekeeping:**

```text
0: kd> .logopen C:\research\session.log      ; start logging
0: kd> .logappend C:\research\day2.log       ; append later sessions
0: kd> .logclose
0: kd> .echo "--- phase 1 ---"
0: kd> .printf "EPROCESS %p\n", ffff938e6c9e9080
0: kd> $$>a< C:\research\walk-eprocess.txt   ; run a saved command script
```

Small scripts (`$$>a<` files) plus `.foreach` automate repetitive structure dumps — build a personal command library early; it pays for itself every session.

**Workflow 1 — new driver recon (first 10 minutes):**

```text
lm m <driver>                 ; did it load? which build?
x <driver>!*dispatch*         ; find MajorFunction table fills
uf <driver>!DriverEntry       ; what does it register (devices, callbacks)?
!drvobj \Driver\<name>        ; its device objects
!devstack <devobj>            ; where it attached in the stack
```

**Workflow 2 — pool corruption hunt:**

```text
!analyze -v                   ; who faulted, on what access
!pool <faulting-address>      ; tag + neighbours of the crime scene
!poolfind <tag>               ; every sibling block of that tag
ba w4 <neighbour-address>     ; hardware watchpoint — catch the corrupter live
```

**Workflow 3 — hang / stall triage:**

```text
!running                      ; what every CPU is executing
!dpcs                         ; DPC backlog?
!locks                        ; who owns the stuck ERESOURCE
!irpfind                      ; IRPs parked forever (dead device?)
```

---

> 🔗 **Back to:** [README — the series index](README.md)
