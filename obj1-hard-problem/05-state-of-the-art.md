# Objective 1: state of the art and approach comparison

- **Date:** 2026-12-16
- **Status:** literature and documentation review only. **Nothing has been run yet.** All performance statements come from the cited sources, not from Polaris measurements.

## 1. Existing approaches

| Work | Date of source | What it does | Relevance |
| --- | --- | --- | --- |
| **Redox native** (relibc + redox-rt + schemes) | relibc commit 2026-12-15; FOSDEM 2025 slides | `Pal` implemented over Redox syscalls; fds are kernel handles to schemes; process management through `SYS_CALL`/`ProcCall` to procmgr; redox-rt is the stable layer | The semantics we must preserve |
| **Redox Rings** | 2026-10-25, https://www.redox-os.org/news/nlnet-rb-summary/ | io_uring-like SQ/CQ shared between application and scheme, kernel not involved (crate `redox-rings`); round trip about 5,800 → 2,700 cycles; ring API 14–15 × faster than synchronous calls in their benchmark | Shared-memory data path designed for the same userland |
| **Fuchsia fdio / Starnix** | https://fuchsia.dev/fuchsia-src/the-book/life_of_an_open.md; RFC-0082 | fdio turns POSIX calls into `fuchsia.io` FIDL messages over Zircon channels, one channel per open file; Starnix serves the Linux UAPI from user space | Production proof that fds can be capability handles held by the libc |
| **LionsOS libc** | v0.4.0 docs, repo active 2026 | musl fork; syscalls go through `__sysinfo` into one in-process dispatcher; servers reached by protected procedure calls, clients by shared memory + notifications; subset only | Only libc-on-seL4 in active development; static Microkit system |
| **sDDF** | repo active 2026 | Shared-memory queues + notifications for drivers; "largely experimental"; needs Microkit 2.4.0 | Data-path pattern on seL4 |
| **libsel4muslcsys** | seL4_libs | Direct syscall stubs inside the root task, no service protocol, "no-assurance" | Shows that seL4 ships no POSIX service layer |
| **Genode on seL4** | 25.08, 2025-09-16 | Dynamic component framework; seL4 base at version 13.0 | Only dynamic framework on seL4, own libc and component model |
| **FlexSC** | OSDI 2010 (metadata only) | Exception-less system calls through shared syscall pages | Origin of the shared-page syscall idea |

## 2. Candidate approaches for Polaris

- **A1: central synchronous server (naive).** One endpoint in the root task. Each syscall is one `seL4_Call` with an opcode and arguments; the server badge identifies the client process; fd numbers are interpreted by the server. Payloads go through the IPC buffer (at most 960 bytes per message).
- **A2: per-scheme servers, one badged endpoint capability per fd.** Each Redox scheme (file system, pipe, pty, proc) is a server. Opening a file gives the client a capability minted with a badge that identifies the open file description, stored in the client's CSpace next to its `FdTbl` entry. `read`/`write` on an fd is a `seL4_Call` on that capability. This mirrors "each file description stores a handle to its scheme" (Redox Rings article) and fdio's one channel per file.
- **A3: shared-memory rings + notifications for the data path.** Per client and server, a submission and a completion queue in shared frames, signalled with seL4 notifications (Redox Rings, sDDF, FlexSC). Control operations (open, close, dup) stay on IPC.
- **A4: adopt an existing framework.** Build on Microkit with the LionsOS libc, or on Genode.

## 3. Comparison

Ratings are qualitative and justified in the cell. "Per-call latency" means the expected cost of a small call; none of it is measured yet.

| Criterion | A1 central server | A2 badged cap per fd | A3 shared rings (data path) | A4 existing framework |
| --- | --- | --- | --- | --- |
| Per-call latency (small call) | One fastpath round trip, ≈ 1,340–1,440 cycles raw (published figures, our sum), plus dispatch | Same round trip; dispatch is simpler because the badge already names the file | Not lower for a single call: needs a notification (1,540 cycles published on Haswell) unless batched or polled | Depends on framework; LionsOS uses PPC, similar to IPC |
| Bulk I/O throughput (4 KiB) | Poor: ≥ 5 slowpath messages per 4 KiB, or ad hoc shared memory | Needs a shared buffer per client and server; one control round trip per call | Best: no kernel entry per request when batched; Redox reports 14–15 × gains | sDDF queues give it, but only inside Microkit |
| Fit with relibc `Pal` / redox-rt and Redox schemes | Low: one server reimplements all schemes; `FdTbl` becomes a server-side table | High: fd ↔ open file description ↔ scheme, as in Redox | High for `read`/`write`; matches Redox's own direction | Low: different libc (musl or Genode's), relibc not used |
| Capability security / isolation | Weak: one server holds all authority; clients separated only by badge | Strong: a client can only reach files it holds a cap to; servers isolated from each other | Good if each ring is per client and per server; shared memory must be validated by the server | Strong in Microkit and Genode, but static (Microkit) |
| Implementation complexity | Low | Medium: CSpace management on open/dup/close/fork/exec, cap transfers off the fastpath | High: ring protocol, memory lifetime, wake-up policy | High integration cost, rewrites the relibc side |
| Maturity of the idea | Prototype level (our PING/OK) | Proven in Fuchsia (fdio); new on seL4 for Redox | Proven in Redox Rings, sDDF ("largely experimental"), FlexSC | LionsOS v0.4.0, Genode 25.08 |
| Dependencies | rust-sel4 only | rust-sel4 only | rust-sel4 (`sel4-shared-memory`, `sel4-sync`), maybe `redox-rings` | Microkit 2.4.0 or Genode toolchain |
| License compatibility with AGPL-3.0 | Own code | Own code | Own code; `redox-rings` license TODO(team): check before reuse | LionsOS BSD-2-Clause (compatible); Genode TODO(team): check |
| Community / maintenance | n/a | Fuchsia docs; seL4 Discourse for cap questions | Redox (active), au-ts (active 2026) | au-ts active; Genode active but seL4 base at 13.0 |

**Why A4 fits poorly.** Microkit and CAmkES describe a static system at build time, while Redox needs `fork` and `exec` at run time (already noted in ADR-0001 decision 4). The LionsOS libc is a musl fork with a deliberately small subset (TCP only, no symlinks, memory never freed), so adopting it would mean abandoning relibc, which is the point of the project. Genode is dynamic but runs on seL4 13.0 and brings its own libc and component model.

## 4. Working hypothesis

**A2 for the control path, with A3 added later for bulk I/O.** A1 stays as the measured baseline.

- A2 keeps Redox semantics (fd → open file description → scheme) and gets isolation from capabilities.
- A3 addresses the case A2 cannot fix with one round trip per call: many small or large `read`/`write` calls.
- Open questions to settle in January: where the CSpace operations for `open`/`dup`/`fork` run (scheme server, procmgr or root task); how a blocked call is interrupted for a signal (`EINTR` in redox-rt's `wrapper()`); copy-on-write for `fork`.

## 5. What the January decision prototype must measure

Two candidates, same scenario, same protocol:

- **Candidate 1:** A1, the naive central server, payload in the IPC buffer (chunks of at most 960 bytes).
- **Candidate 2:** A2, one badged endpoint per fd, with one shared 4 KiB page per client for payload.

| Item | Rule |
| --- | --- |
| Scenarios | (1) null call: getpid-like, no payload, server replies immediately; (2) `write` of 4 KiB to a sink server that discards data |
| Repetitions | 1,000 warm-up calls, then N = 10,000 measured calls; report median and p99 in cycles |
| Timer | `rdtsc` around the call in the client, serialised (details in objective D) |
| Environment | Same QEMU + KVM CPU model (`-cpu Skylake-Client-v4,+pdpe1gb`), same host, **release kernel** with printing off, same pinned seL4 / rust-sel4 / Rust versions |
| Reference | Raw `seL4_Call` + reply with an empty server in the same setup, to compare with the published numbers |
| Decision rule | Keep A2 unless it is more than 20 % slower than A1 on the null call (proposed threshold, TODO(team): validate) |

The same measurements feed objective D: [../objD-performance/01-axis-and-indicators.md](../objD-performance/01-axis-and-indicators.md).

Blocker: the main dev machine (WSL) lacks the `pcid` CPU flag required by our kernel configuration, so it cannot boot the system under KVM. A teammate with native Linux and KVM must run the measurements. TODO(team): name who.
