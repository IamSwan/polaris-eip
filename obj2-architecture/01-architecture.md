# Polaris — Architecture

Status of this document: written on 2026-12-16 from the `master` branch (`6939f66`, last merge PR #30 on 2026-11-19) and the open branches listed below. Every statement is backed by a file in the repository; anything that needs a measurement or a team decision is marked `TODO(team)`.

Polaris is a progressive port of the RedoxOS userland to the seL4 microkernel, written in Rust and licensed under AGPL-3.0. Today the system is a single Rust **root task** that boots on seL4 under QEMU/KVM, creates an IPC endpoint and a second thread, and performs one request/response round trip (`PING(41)` → `OK(42)`), printing `round trip OK` on the serial console. The CI boot test checks for that line.

What is on `master` and what is only on a branch matters for this document:

| Element | Where it lives | State on 2026-12-16 |
| --- | --- | --- |
| Root task, object allocator, client thread, PING/OK protocol | `master` (`src/`) | merged (PR #29, 2026-10-23) |
| CI boot test expecting `round trip OK` | `master` (`.github/workflows/hello-world.yml`) | merged (PR #30, 2026-11-19) |
| `polibc` (relibc fork) as git submodule | `master` (`.gitmodules`) | merged (commit `e7dfd68`, 2026-10-17), **not built on `master`** |
| Building polibc for the Linux host target in `make build-now` and CI | branch `feat/25-polibc-main-build` (`17afa89`) | not merged |
| Client as a separate ELF in its own VSpace/CSpace | branch `feat/11-sel4-ipc-tasks` (`eddcc6f`) | not merged |
| ADR-0001 | branch `docs/22-adr-0001-dev-environment` (`b951370`) | not merged |
| Redox platform boundary and syscall trace docs | branch `docs/redox-syscall-trace-boundary` (`f0a7823`) | not merged |

The current-state diagram below shows `master` plus the polibc host build from `feat/25-polibc-main-build`, drawn with a dashed border, because that branch is the one the team is integrating next.

## 1. Current architecture

### 1.1 Diagram

```mermaid
flowchart LR
    subgraph EXT["External services (outside the team's control)"]
        GH_SEL4["GitHub release tarball<br/>seL4 16.0.0"]
        GH_RS["GitHub release tarball<br/>rust-sel4 v5.0.0"]
        RUSTUP["rustup / static.rust-lang.org<br/>nightly-2026-04-04<br/>(+ nightly-2024-05-11, nightly-2026-05-24 in image)"]
        PYPI["PyPI<br/>sel4-deps 0.9.0, setuptools 84.0.0"]
        ALPINE["Alpine 3.22 package mirrors<br/>(cmake, qemu, clang20, samurai...)"]
        CRATES["crates.io<br/>cbindgen 0.29.4 (image), polibc deps"]
        POLIBC_REMOTE["github.com/heurteaux/polibc (relibc fork)<br/>+ gitlab.redox-os.org nested submodules"]
        GHA["GitHub Actions<br/>ubuntu-latest runner with KVM"]
        PAGES["GitHub Pages<br/>(Docusaurus site)"]
    end

    subgraph BUILD["Build pipeline (developer machine or Docker container)"]
        MAKE["Makefile<br/>download / extract / python-setup /<br/>kernel-build-debug / build-now / emulate"]
        DOCKER["docker/toolchain.dockerfile (Alpine 3.22.4)<br/>docker/root-task.dockerfile"]
        CMAKE["CMake + Ninja (samurai) + host GCC<br/>builds seL4 kernel"]
        CARGO["cargo build<br/>target x86_64-unknown-none<br/>SEL4_PREFIX from .cargo/config.toml"]
        POLIBC_BUILD["make polibc<br/>TARGET=x86_64-unknown-linux-gnu<br/>(branch feat/25, shortcut)"]
        ARTIFACTS[("Artifacts<br/>seL4/kernel32.elf<br/>target/x86_64-unknown-none/debug/polaris-core<br/>polibc/target/...")]
    end

    subgraph HOST["Deployment boundary: Linux x86_64 host with /dev/kvm"]
        subgraph QEMU["qemu-system-x86_64 -enable-kvm -m 512M -serial mon:stdio"]
            KERNEL["seL4 16.0.0 kernel<br/>pc99 / x86_64, debug, printing ON"]
            subgraph ROOT["polaris-core root task (one VSpace, one CSpace)"]
                MAIN["main.rs<br/>server: serve_one()"]
                ALLOC["object_allocator.rs<br/>bump allocator over largest<br/>non-device Untyped + empty slots"]
                THREAD["thread.rs<br/>client thread: static 16 KiB stack,<br/>4 KiB IPC buffer frame in root image"]
                PROTO["protocol.rs<br/>PING label 1 / OK label 0, 1 MR"]
                EP(("Endpoint"))
            end
            SERIAL["Serial console<br/>kernel + sel4::debug_println!"]
        end
        TERM["Developer terminal / CI log"]
        TEST["tests/hello-world.sh<br/>greps EXPECTED in serial output, TIMEOUT 60 s"]
    end

    GH_SEL4 -->|"curl, make download"| MAKE
    GH_RS -->|"curl, make download"| MAKE
    PYPI -->|"pip, make python-setup"| MAKE
    RUSTUP -->|"toolchain"| CARGO
    ALPINE -->|"apk add"| DOCKER
    CRATES -->|"cargo install / fetch"| POLIBC_BUILD
    POLIBC_REMOTE -->|"git submodule"| POLIBC_BUILD
    DOCKER -->|"provides tools for"| MAKE
    MAKE --> CMAKE
    MAKE --> CARGO
    MAKE -.-> POLIBC_BUILD
    CMAKE -->|"kernel.elf to elf32-i386"| ARTIFACTS
    CARGO -->|"root task ELF"| ARTIFACTS
    POLIBC_BUILD -.->|"libc.a, crt0.o (host target)"| ARTIFACTS
    ARTIFACTS -->|"-kernel / -initrd"| QEMU

    KERNEL -->|"BootInfo + initial caps"| MAIN
    MAIN -->|"retype requests"| ALLOC
    ALLOC -->|"seL4_Untyped_Retype"| KERNEL
    MAIN -->|"tcb_configure, write_registers"| THREAD
    THREAD -->|"Call PING(41)"| EP
    EP -->|"Recv"| MAIN
    MAIN -->|"Reply OK(42)"| THREAD
    MAIN -.->|"uses"| PROTO
    THREAD -.->|"uses"| PROTO
    KERNEL -->|"debug output"| SERIAL
    MAIN -->|"debug_println"| SERIAL
    THREAD -->|"debug_println"| SERIAL
    SERIAL -->|"stdio"| TERM
    SERIAL -->|"stdout captured to log file"| TEST

    GHA -->|"docker build + docker run --device /dev/kvm"| DOCKER
    GHA -->|"runs"| TEST
    GHA -->|"docs-deploy.yml"| PAGES

    classDef planned stroke-dasharray: 5 5;
    class POLIBC_BUILD planned;
```

Legend: solid arrows are data or control flow on `master`; dashed arrows and the dashed `make polibc` node come from the unmerged branch `feat/25-polibc-main-build`. Arrow direction is the direction of the data (artifacts flow from the build into QEMU, messages flow from the client to the endpoint and back).

### 1.2 Components, responsibilities and dependencies

| Component | File(s) | Responsibility | Depends on |
| --- | --- | --- | --- |
| seL4 kernel | built from the seL4 16.0.0 tarball by `make kernel-build-debug` | Scheduling, IPC, capability checks, memory isolation. Debug build with `KernelPrinting=ON`, the only I/O channel today. | CMake, Ninja, host GCC, Python `sel4-deps` |
| Root task `polaris-core` | `src/main.rs` | Entry point (`#[root_task]`). Receives `BootInfo`, allocates an Endpoint and a TCB, spawns the client, serves exactly one request, then suspends itself. | `sel4`, `sel4-root-task` (rust-sel4 v5.0.0) |
| Object allocator | `src/object_allocator.rs` | Picks the largest non-device Untyped at boot and retypes objects from it into the next empty slot of the root CNode. Never frees. | `BootInfo::empty()`, `BootInfo::untyped_list()` |
| Client thread | `src/thread.rs` | Configures a second TCB that shares the root task's CSpace and VSpace, with a static 16 KiB stack and a 4 KiB IPC buffer frame located inside the root task image. A trampoline passes the explicit IPC buffer because `x86_64-unknown-none` has no TLS. | `sel4-stack`, `BootInfo::user_image_frames()` |
| Temporary protocol | `src/protocol.rs` | Encodes/decodes `PING(n)` (label 1) and `OK(n)` (label 0), one message register each. Explicitly temporary (issue #11), not the syscall layer. | `sel4::IpcBuffer`, `sel4::MessageInfo` |
| Serial console | QEMU `-serial mon:stdio` | Carries kernel and `debug_println!` output to the terminal; also the QEMU monitor (Ctrl-A C). | QEMU |
| Build orchestration | `Makefile` | Downloads, builds and boots. Not a dependency graph: targets run commands (`build-now` always runs `cargo clean`). | curl, tar, python3, cmake, ninja, cargo, qemu |
| Toolchain image | `docker/toolchain.dockerfile` | Alpine 3.22.4 with all build tools and Rust toolchains, tagged `polaris-toolchain:1.0.0`. Built locally or in CI, never pushed to a registry. | Alpine mirrors, rustup, crates.io |
| Project image | `docker/root-task.dockerfile` | Copies the repository into `/core` on top of the toolchain image; entry point `bash`. | `polaris-toolchain:1.0.0` |
| Boot test | `tests/hello-world.sh` | Runs `make emulate` in its own session, waits up to `TIMEOUT` seconds for `EXPECTED` in the serial output, kills QEMU, prints the log, exits 0/1. | `/dev/kvm`, `make`, `grep` |
| CI | `.github/workflows/hello-world.yml`, `docs-build.yml`, `docs-deploy.yml` | Boot test on push/PR to `master` (non-docs paths); docs build on docs PRs; docs deploy to GitHub Pages on push to `master`. | GitHub Actions `ubuntu-latest` with KVM |
| polibc | submodule `polibc/` → `git@github.com:heurteaux/polibc.git` | Fork of relibc that will become the C library of Polaris programs. On `feat/25` it is compiled for the Linux host target only, to prove it builds in our toolchain. | Its own toolchain `nightly-2026-05-24` + `rust-src`, `cbindgen` |
| Documentation | `docs/` (Docusaurus) | Project site published on GitHub Pages. | Node 20, npm |

### 1.3 Deployment boundaries

There are three boundaries, and the system crosses each one in only one direction at runtime:

1. **Internet → build environment.** Everything external is fetched at build time (tarballs, toolchains, packages, crates, submodule). Nothing is fetched at runtime.
2. **Build environment → QEMU guest.** Only two files cross: `seL4/kernel32.elf` (`-kernel`) and `target/x86_64-unknown-none/debug/polaris-core` (`-initrd`). The guest has 512 MiB of RAM and no network or disk device.
3. **seL4 kernel → user level.** The root task is the only user-level program. It holds all initial capabilities. The client thread runs in the same address space and CSpace, so there is no isolation between them yet (that is what `feat/11-sel4-ipc-tasks` adds).

The only output channel from the guest is the serial console.

## 2. Target architecture (target, not implemented)

> **Target, not implemented.** Nothing in this section exists in the code on 2026-12-16. It is drawn from the README approach (steps 3–7), the unmerged ADR-0001 ("the root task … is the natural place for the first process manager and memory manager") and the unmerged platform boundary inventory (`docs/content/redox-platform-boundary.md`). The concrete IPC encoding of Redox syscalls has not been decided and will need its own ADR. `TODO(team)`: confirm this picture before it is presented.

```mermaid
flowchart TB
    subgraph APP["User program (own VSpace + CSpace) — target, not implemented"]
        PROG["C or Rust program<br/>(e.g. RedoxOS userland tool)"]
        RELIBC["polibc (relibc fork)<br/>POSIX API, Pal trait"]
        REDOXRT["redox-rt port<br/>FdTbl, proc/thread calls,<br/>posix_read/posix_write..."]
        SHIM["seL4 platform backend (issue #23)<br/>replaces syscall3 trap with seL4 Call<br/>on a badged endpoint cap"]
    end

    subgraph ROOTT["Root task — target, not implemented"]
        PM["Process manager<br/>create / exec / exit / waitpid"]
        MM["Memory manager<br/>Untyped pool, frames, mmap / munmap"]
        CAPM["Capability manager<br/>CSpace slots, badges, revocation"]
        LOADER["ELF loader<br/>(child VSpace, as on feat/11)"]
    end

    subgraph SERVERS["Scheme servers (separate tasks) — target, not implemented"]
        CONS["console / log scheme"]
        FS["file system scheme"]
        PIPE["pipe scheme"]
    end

    K["seL4 kernel"]

    PROG -->|"write(fd, buf, n)"| RELIBC
    RELIBC -->|"Pal::write"| REDOXRT
    REDOXRT -->|"posix_write"| SHIM
    SHIM -->|"seL4_Call(fd endpoint cap, label, MRs)"| K
    K -->|"IPC to the server holding the badge"| CONS
    K -->|"IPC"| FS
    K -->|"IPC"| PIPE
    SHIM -->|"proc / thread / memory calls"| PM
    PM --> LOADER
    PM --> MM
    PM --> CAPM
    MM -->|"Untyped_Retype, frame_map"| K
    CAPM -->|"CNode mint / copy / revoke"| K
```

The idea behind this target is the one recorded in the unmerged syscall trace (`redox-syscall-trace.md`): in Redox, layers 1–4 (`write` → `Pal::write` → `Sys::write` → `redox_rt::sys::posix_write`) do not depend on how the kernel is entered; only the `syscall3` trap, the `SYS_*` numbers and the `mux`/`demux` error convention have to be replaced. On seL4 the natural replacement is an IPC `Call` on an endpoint capability whose badge identifies the open file, answered by the server that implements the scheme.

## 3. Data model

For an operating system, the "data" are kernel objects and the capabilities that name them, plus (later) the per-process tables that the Redox runtime keeps. There is no database.

### 3.1 Entities and relationships

```mermaid
erDiagram
    BOOTINFO ||--|{ UNTYPED : "lists"
    BOOTINFO ||--|| CNODE : "describes root CNode and empty slot range"
    BOOTINFO ||--|{ FRAME : "lists user image frames"
    UNTYPED ||--o{ KERNEL_OBJECT : "retyped into"
    CNODE ||--|{ SLOT : "contains 2^size_bits"
    SLOT ||--o| CAPABILITY : "holds at most one"
    CAPABILITY }o--|| KERNEL_OBJECT : "names"
    KERNEL_OBJECT ||--o| TCB : "is a"
    KERNEL_OBJECT ||--o| ENDPOINT : "is a"
    KERNEL_OBJECT ||--o| VSPACE : "is a"
    KERNEL_OBJECT ||--o| FRAME : "is a"
    TCB ||--|| CNODE : "CSpace root"
    TCB ||--|| VSPACE : "address space"
    TCB ||--|| IPC_BUFFER : "uses"
    IPC_BUFFER ||--|| FRAME : "backed by one 4 KiB"
    VSPACE ||--o{ FRAME : "maps"
    TCB }o--o{ ENDPOINT : "calls or receives on"

    PROCESS ||--|{ TCB : "has threads (planned)"
    PROCESS ||--|| VSPACE : "owns (planned)"
    PROCESS ||--|| CNODE : "owns (planned)"
    PROCESS ||--|| FDTBL : "has (planned)"
    FDTBL ||--o{ FD : "maps (planned)"
    FD }o--|| BADGED_ENDPOINT_CAP : "is backed by (planned)"
    BADGED_ENDPOINT_CAP }o--|| ENDPOINT : "badged copy of (planned)"
    SCHEME ||--|| ENDPOINT : "listens on (planned)"

    UNTYPED {
        int size_bits
        bool is_device
        word paddr
    }
    SLOT {
        int index
    }
    CAPABILITY {
        word rights
        word badge
    }
    ENDPOINT {
        word label_in_use
    }
    IPC_BUFFER {
        int msg_regs
    }
    FD {
        int posix_fd
    }
    SCHEME {
        string name
    }
```

Entities marked "(planned)" come from the Redox runtime (`redox-rt/src/sys.rs`: `FdTbl`, `PosixFdTbl`, `UpperFdTbl`; `redox-rt/src/proc.rs`: process creation) as listed in the platform boundary inventory. How they map onto seL4 objects (one badged endpoint capability per open file, one CNode per process) is the intended direction, not a decision yet.

### 3.2 Objects created today and expected volumes

What the code allocates on `master` at boot:

| Object | Count | Source | Size / volume |
| --- | --- | --- | --- |
| Endpoint | 1 | `allocate_fixed_sized::<Endpoint>()` in `main.rs` | `TODO(team)`: print `sel4::ObjectBlueprint::physical_size_bits()` for exact bytes |
| TCB | 1 (client) + the initial root TCB created by the kernel | `allocate_fixed_sized::<Tcb>()` | `TODO(team)`: same measurement |
| Client stack | 1 | `static STACK: Stack<{16 * 1024}>` in `thread.rs` | 16 KiB, fixed at compile time, inside the root task image |
| Client IPC buffer | 1 | `static IPC_BUFFER_FRAME` in `thread.rs` | 1 frame of 4 KiB (`FrameObjectType::GRANULE`), inside the root task image |
| CSpace slots consumed | 2 | `empty_slots.next()` per allocation | out of `bootinfo.empty()`: `TODO(team)`: log `bootinfo.empty().range().len()` (depends on the kernel's root CNode size) |
| Untyped used | 1 (largest non-device) | `find_largest_kernel_untyped()` | `TODO(team)`: log `size_bits` of the chosen Untyped under `-m 512M` |
| Guest RAM | — | `make emulate` (`-m 512M`) | 512 MiB |

On `feat/11-sel4-ipc-tasks` the root task additionally allocates a VSpace, intermediate translation tables, one 4 KiB frame per page of the client ELF plus one IPC buffer frame, a client CNode of `2^2 = 4` slots, and uses a 64 KiB heap (`#[root_task(heap_size = 64 * 1024)]`). Each of those objects takes one root CNode slot (VSpace, CNode, TCB, IPC buffer frame, every translation table and every ELF page), so the per-program slot cost is `4 + tables + pages(ELF)`; `TODO(team)`: measure it on that branch by logging `empty_slots` before and after `spawn_client`.

## 4. Points of failure

### 4.1 When a component is down

| Failure | Effect today | Detection | Mitigation in place |
| --- | --- | --- | --- |
| Root task panics (e.g. `expect("untyped_retype failed")`) | The whole system stops; there is no other user-level component to restart it. | Panic message on the serial console; boot test times out. | None. Acceptable at this stage. |
| Client thread faults | No fault handler is configured (`tcb_configure` passes `NULL` as fault endpoint), so the kernel stops the faulting thread (the debug kernel prints a diagnostic) and the server stays blocked in `recv`. | Boot test does not see `round trip OK` and fails after `TIMEOUT`. | None. |
| Server never replies | Client blocks forever in `call`. | Boot test timeout. | None. |
| QEMU cannot start (no `/dev/kvm`, CPU flags missing) | Nothing boots. | `make check-cpu` prints `CPU config is BAD`; `hello-world.sh` fails fast if `/dev/kvm` is missing. | `SIM_TARGET` CPU models. |

### 4.2 When an external service is down

| External service | Used by | Effect if unavailable | Mitigation |
| --- | --- | --- | --- |
| GitHub release tarballs (seL4, rust-sel4) | `make download` | `make init-dev` fails on a fresh checkout or a fresh CI run. Existing local `seL4/` trees keep working. | Files are skipped if already present. No mirror, no checksum. |
| rustup / static.rust-lang.org | `rust-toolchain.toml`, toolchain image | Cannot build without a cached toolchain; dated nightlies can also be removed upstream in the long term. | Toolchains baked into the Docker image (rebuilt on every CI run, so CI is not protected). |
| PyPI | `make python-setup` | Kernel cannot be configured. | Versions pinned, not cached. |
| Alpine package mirrors | `docker build` of the toolchain image | CI cannot build the image; package versions may change between builds (not pinned, see ADR-0004). | None since pinning was dropped. |
| crates.io | `cargo install cbindgen`, polibc and `feat/11` dependencies | Image or polibc build fails. | `Cargo.lock`, `--locked` for cbindgen. |
| github.com/heurteaux/polibc | submodule checkout | Checkout with submodules fails (`git@` SSH URL also needs an SSH key locally). | None. |
| gitlab.redox-os.org | polibc's own submodules (`openlibm`, `dlmalloc-rs`) | Recursive submodule checkout fails. | None. |
| GitHub Actions runner with KVM | Boot test | No automated verification. Since each run rebuilds the image and the kernel from scratch, it is also the slowest step (`timeout-minutes: 45`). | Same commands can be run locally (`docker/DOC.md`). |

### 4.3 When the load doubles

"Load" for this project means the number of kernel objects, threads and programs the root task manages.

- **CSpace exhaustion.** The allocator walks a `Range<usize>` of empty slots and never returns any. Every object costs one slot forever; once the range is exhausted the root task panics with `no empty CSpace slot left`. Doubling the number of objects halves the headroom. `feat/11` consumes many more slots per program (one per ELF page). Fix: a slot allocator with a free list, then CNode revocation when a process exits.
- **Untyped exhaustion.** Only the single largest non-device Untyped is used; the other Untypeds are ignored. When it is full, `untyped_retype` fails and the root task panics. Fix: allocate across all Untypeds and track free memory.
- **Single static thread.** `thread.rs` has exactly one static stack and one IPC buffer frame. Spawning a second thread with the same `spawn()` would reuse the same stack and buffer and corrupt both. Doubling the thread count is not possible without changing the code.
- **Single request.** `serve_one()` handles exactly one message. A second client or a second request would block forever.
- **CI time.** Every CI run rebuilds the toolchain image and the seL4 kernel. Doubling the number of PRs doubles the runner time; there is no caching. `TODO(team)`: record a typical run duration from the Actions tab.

## 5. Structuring choices and the alternatives set aside

The detailed reasoning is in the ADRs (`adr/`). Summary:

| Choice | Alternative set aside | Reason |
| --- | --- | --- |
| x86_64 `pc99` seL4 under QEMU with KVM (ADR-0001 §1, §5) | AArch64/RISC-V `virt` platforms; TCG without KVM | Matches developers' hardware and allows KVM acceleration; TCG is much slower and was not validated. |
| Debug kernel with printing (ADR-0001 §1) | Verification build without printing | The debug console is the only way to observe the system. |
| rust-sel4 v5.0.0 from a release tarball (ADR-0001 §2) | Submodule; Cargo `git` dependency; vendoring | One `make init-dev` fetches kernel and bindings the same way; Cargo git deps would still need the kernel install separately; vendoring is large and hard to update. |
| Pinned nightly + built-in `x86_64-unknown-none` (ADR-0001 §3) | Stable Rust; custom target JSON; floating nightly | rust-sel4 and the unstable Cargo features need nightly; the built-in target is enough for a static root task; a floating nightly breaks builds unpredictably. |
| Dynamic root task (ADR-0001 §4) | seL4 Microkit; CAmkES | Their static system description does not fit the dynamic process creation that the Redox userland needs. |
| relibc fork as a submodule (ADR-0002) | Upstream relibc as a dependency; vendored patch set | Polaris needs to change relibc's platform layer; see ADR-0002. |
| Child programs as separate crates embedded as ELF (ADR-0003, branch only) | Threads in the root image; CPIO initrd | Gives real isolation while keeping the single `-kernel` + `-initrd` boot. |
| Docker Alpine toolchain without package pinning (ADR-0004) | Install everything locally; pinned saved image tarball | One reproducible environment for CI and developers; pinning was dropped. |
