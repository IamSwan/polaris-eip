# Objective 1: research log

Rules: one row per finding. Every row has a conclusion: what it changes for Polaris, or why no action was taken. Newest entries go at the bottom of each section.

## Count

| | Entries |
| --- | --- |
| Reconstructed from repository history (R1–R9) | 9 |
| Catch-up session of 2026-12-16 (W1–W14) | 14 |
| **Total** | **23** (minimum required: 20) |

Honest caveat: the log was not kept as it went. R1–R9 are rebuilt from commits, which prove the reading took place but not every source the author used. W1–W14 come from a single catch-up session on 2026-12-16. Regular entries start in January 2027 at the rhythm in [02-research-setup.md](02-research-setup.md#3-rhythm).

TODO(team): turn the exported Discord link history into entries where a dated conclusion can still be written honestly. Do not backdate conclusions.

## Reconstructed from repository history

Authors and areas are taken from git. Each row is "reconstructed from commit `<hash>`".

| # | Date | Who | Source | Subject | What it changes for Polaris | Action taken / why none |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | 2026-09-28 | Killian Cassard | rust-sel4 repository (crates built from source) | Minimal root-task "Hello World" with a custom build system | rust-sel4 crates can be used from a source tree with path dependencies, without the upstream build harness | Adopted: became ADR-0001 decision 2 (tarball + path deps). Reconstructed from commit `0cbd515`. |
| R2 | 2026-09-29 | Killian Cassard | QEMU x86_64 CPU models | Selecting the emulated CPU (`INTEL_CONS` and other presets) | Named CPU models keep runs comparable across machines; this matters later for benchmarks | Adopted: `SIM_TARGET` presets, ADR-0001 decision 5. Reconstructed from commit `7b69db4`. |
| R3 | 2026-10-17 | Colin Heurteaux | relibc upstream (https://gitlab.redox-os.org/redox-os/relibc) | Forking relibc as `polibc` | We need our own platform backend in relibc, so a fork is required | Adopted: `polibc` submodule. Reconstructed from commit `e7dfd68`. |
| R4 | 2026-10-18 | Samuel Bleau | rust-sel4 `sel4` crate (IPC buffer handling) | On `x86_64-unknown-none` there is no TLS, so the crate keeps one implicit IPC buffer owned by the root thread | Every secondary thread must pass its own IPC buffer explicitly (`cap.with(ipc_buffer)`). Any relibc thread on seL4 has the same constraint until TLS exists | Applied in `src/thread.rs` (comment at the top of the file). Reconstructed from commit `efa46cb`. |
| R5 | 2026-10-19 | Killian Cassard | relibc and redox-rt source code | How relibc and redox-rt split the work; procmgr as a userspace daemon; proc fd and `ProcCall` | redox-rt is not a thin assembly layer: it holds fork, exec, signals and process identity, so it must be reimplemented or re-backed for seL4 | Documented in `docs/redox-rt-explained.md` (220 lines; most of it removed from the branch on 2026-10-21 by commit `93b4103`, TODO(team): say whether that removal was intended). Reconstructed from commit `8c5d2c0`. |
| R6 | 2026-10-23 | Samuel Bleau | seL4 VSpace and CSpace API through rust-sel4 | Running the IPC client in its own address space | Child programs can be embedded as ELF in the root task and mapped into a child VSpace, keeping a single-image boot | Implemented on `feat/11-sel4-ipc-tasks` (`child_vspace.rs`, `build.rs`). Reconstructed from commit `eddcc6f`. |
| R7 | 2026-10-26 | Swan Sarli | relibc, redox-rt, `redox_syscall` 0.9.4, `redox_protocols` | Full trace of `write` from relibc to the trap; inventory of the Redox platform boundary (`Pal`, about 100 methods; redox-rt `sys.rs`; `FdTbl`; `SYS_CALL`) | Defines the boundary Polaris must implement: layers 1–4 of `write` stay, everything from the `syscall` crate down is replaced | Documented in `redox-syscall-trace.md` and `redox-platform-boundary.md`; basis of the hard problem. Reconstructed from commit `507160a`. |
| R8 | 2026-11-13 | Colin Heurteaux | seL4 Microkit, CAmkES, QEMU TCG versus KVM, `-cpu host` | Alternatives for the execution model and the emulation setup | Microkit and CAmkES are static and do not fit dynamic process creation; TCG not validated; `-cpu host` makes runs machine-dependent | Recorded in ADR-0001 (decisions 4 and 5). Reconstructed from commit `b951370`. |
| R9 | 2026-11-23 | Swan Sarli | relibc build system | Building polibc in the Docker toolchain image | polibc needs its own nightly (`nightly-2026-05-24` + `rust-src`), `cbindgen` 0.29.4 and GNU findutils; its default `x86_64-linux-gnu-*` tool names are absent on Alpine | `make polibc` for the Linux host target, marked `shortcut:` until the seL4 backend exists (#23). Reconstructed from commit `17afa89`. |

## Catch-up session, 2026-12-16

Who: Swan Sarli (to confirm). All sources were read on 2026-12-16 unless the row says "metadata only".

| # | Date | Who | Source | Subject | What it changes for Polaris | Action taken / why none |
| --- | --- | --- | --- | --- | --- | --- |
| W1 | 2026-12-16 | Swan (to confirm) | https://sel4.systems/performance.html (generated 2026-12-15) | Published x86_64 IPC numbers: call/reply 741/598 cycles on Skylake, 791/653 on Haswell | Gives a rough lower bound of about 1,340–1,440 cycles per naive syscall round trip (our sum) | Used as the provisional baseline in [01](01-hard-problem-characterization.md#4-naive-approach-and-why-it-is-not-enough), until we can measure. Local measurement blocked: the WSL dev machine lacks the `pcid` flag. |
| W2 | 2026-12-16 | Swan (to confirm) | https://github.com/seL4/seL4/releases/tag/17.0.0 (2026-10-30) | Fixes a missing ASID validity check in the x86 and RISC-V IPC fastpath and a NULL write in the MCS fastpath, both present in 16.0.0; breaking API changes | Our pinned 16.0.0 has a known fastpath bug on our exact path (x86 IPC). Benchmarks on 16.0.0 would measure a kernel that is about to be replaced | Plan an upgrade to 17.0.0 together with rust-sel4 6.0.0 before the January measurements; record it in a new ADR superseding ADR-0001 decisions 1–2. TODO(team): open the issue. |
| W3 | 2026-12-16 | Swan (to confirm) | https://github.com/seL4/rust-sel4/releases.atom | rust-sel4 6.0.0 (2026-10-30) targets seL4 17.0.0 and Microkit 2.4.0; 5.0.0 dated 2026-07-22 | We are one major version behind on both kernel and bindings. ADR-0001 already says the nightly should be upgraded together with rust-sel4 | Same upgrade as W2. Check whether 6.0.0 needs a newer nightly. |
| W4 | 2026-12-16 | Swan (to confirm) | https://docs.sel4.systems/Tutorials/ipc.html | Fastpath conditions: `seL4_Call` or `ReplyRecv` only, message fits the fast message registers, no capability transferred, no higher-priority thread runnable | The hot path (null call, small requests) must carry no caps and at most 4 words. Cap transfers (open, dup) are slowpath by construction | Design constraint for the protocol, used in [05](05-state-of-the-art.md). |
| W5 | 2026-12-16 | Swan (to confirm) | libsel4 `constants.h` and `sel4_arch/x86_64/constants.h` (seL4 master on GitHub) | `seL4_MsgMaxLength` = 120 words (960 bytes), `seL4_FastMessageRegisters` = 4, 3 extra caps per message | A 4 KiB write needs at least 5 messages or shared memory; anything above 32 bytes leaves the fastpath | Used in the payload analysis of [01](01-hard-problem-characterization.md#34-payload-limits). Check the same values in the 16.0.0 headers. |
| W6 | 2026-12-16 | Swan (to confirm) | https://www.redox-os.org/news/nlnet-rb-summary/ (2026-10-25) | Redox Rings: io_uring-like submission/completion queues shared between application and scheme without the kernel; IPC round trip cut from about 5,800 to about 2,700 cycles; ring API 14–15 × faster than synchronous syscalls in their benchmark; "each file description stores a handle to its scheme" | Redox itself treats per-call IPC cost as the bottleneck and moves bulk I/O to shared rings. The per-file-description scheme handle maps naturally to one badged endpoint per fd | Candidate A3 (data path) and support for A2 in [05](05-state-of-the-art.md). 2,700 cycles used as the null-call target. |
| W7 | 2026-12-16 | Swan (to confirm) | https://www.redox-os.org/news/nlnet-cap-nsmgr-cwd/ (2026-03-17) | Redox moves namespaces and the working directory to capability-based handles | Redox's model is getting closer to seL4 capabilities, which makes namespace and cwd fds easier to map to caps | No action yet. Check whether our polibc fork base already contains this work before designing path resolution. |
| W8 | 2026-12-16 | Swan (to confirm) | FOSDEM 2025 Redox slides, https://archive.fosdem.org/2025/events/attachments/fosdem-2025-5973-redox-os-a-microkernel-based-unix-like-os/slides/238806/redoxos-a_VThTapJ.pdf | The Redox syscall ABI is unstable; the stability layer is redox-rt; procmgr is a userspace process manager | Confirms that Polaris should target the `Pal` / redox-rt boundary, not the raw Redox syscall numbers | Kept as the boundary choice in [01](01-hard-problem-characterization.md). |
| W9 | 2026-12-16 | Swan (to confirm) | relibc upstream commits (latest 2026-12-15) versus polibc head `69cb657f` (2026-10-17) | Our fork is two months behind an active upstream | Every week of drift makes rebasing the future seL4 backend harder | Proposal: rebase polibc on upstream once a month, owned by the relibc watcher. TODO(team): agree. |
| W10 | 2026-12-16 | Swan (to confirm) | https://lionsos.org/docs/use/language_support/libc (LionsOS v0.4.0), https://github.com/au-ts/lionsos | LionsOS libc: a musl fork; syscalls go through `__sysinfo` to one in-process dispatcher; subset only (file I/O, TCP only, no symlinks, memory never freed); servers reached by protected procedure calls | Closest existing libc-on-seL4. It shows the "in-process dispatcher + PPC to servers" shape, but on a static Microkit system and with a different libc | Not adopted as a base (A4 in [05](05-state-of-the-art.md)); kept as a reference for subset scoping. |
| W11 | 2026-12-16 | Swan (to confirm) | https://github.com/au-ts/sddf | sDDF: shared-memory queues plus notifications for network, block, serial, I2C, audio; "largely experimental"; requires Microkit 2.4.0 | Concrete, maintained design for a shared-memory data path on seL4 | Reference for A3 design; code not reusable directly because of the Microkit dependency. |
| W12 | 2026-12-16 | Swan (to confirm) | https://github.com/seL4/seL4_libs (`libsel4muslcsys`) | muslc syscall stubs for the root task: direct stubs, not a service protocol, "no-assurance" prototyping code | No existing seL4 component offers a POSIX service protocol for a dynamic system that we could reuse | No action; confirms the problem is open. |
| W13 | 2026-12-16 | Swan (to confirm) | https://genode.org/news/genode-os-framework-release-25.08 (2025-09-16); CAmkES 3.13.1 (2026-10-30); Microkit 2.4.0 (2026-10-30, https://docs.sel4.systems/projects/microkit/) | Genode's seL4 base is at seL4 13.0; CAmkES and Microkit remain static (connectors, system description) | Genode is the only dynamic framework on seL4 but lags three major kernel versions and brings its own libc and component model | Confirms ADR-0001 decision 4 (root task); A4 rejected in [05](05-state-of-the-art.md). |
| W14 | 2026-12-16 | Swan (to confirm) | https://fuchsia.dev/fuchsia-src/the-book/life_of_an_open.md; RFC-0082 Starnix | fdio maps POSIX operations to `fuchsia.io` FIDL messages over Zircon channels; Starnix runs Linux UAPI in user space | A production system already maps fds onto capability handles in the libc, with one channel per open file | Model for A2 in [05](05-state-of-the-art.md). |

## Reading queue (not log entries yet)

These have only been checked at metadata level. They become entries once read, with a conclusion.

- Soares & Stumm, "FlexSC: Flexible System Call Scheduling with Exception-Less System Calls", OSDI 2010 (metadata only).
- Heiser & Elphinstone, "L4 Microkernels: The Lessons from 20 Years of Research and Deployment", ACM TOCS 34(1), 2016, DOI 10.1145/2893177 (metadata only).
- seL4 whitepaper, https://sel4.systems/About/seL4-whitepaper.pdf.
- Redox, "Towards userspaceification of POSIX part I", 2024-07-09 (URL not fetched yet).
