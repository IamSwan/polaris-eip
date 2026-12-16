# Objective 1: hard problem characterization

- **Date:** 2026-12-16
- **Status:** draft, to be validated by the mentor
- **Deadline note:** this characterization was due in October 2026. It is late. The work it relies on (boundary inventory, IPC prototype, ADR-0001) was done in October and November, but it was not written up or submitted until now.

## 1. Statement

Polaris ports the RedoxOS userland (relibc + redox-rt) to the seL4 microkernel. The hard problem is:

> **Implement the Redox system-call layer on seL4.** relibc reaches the operating system through its `Pal` trait (about 100 methods) and the redox-rt runtime, which assume Redox concepts: scheme-backed file descriptors, a `SYS_CALL` request protocol to a userspace process manager, and kernel-managed file tables. Polaris must map this boundary onto seL4 IPC and capabilities, with a per-call cost that keeps the userland usable and with enough coverage to run unmodified relibc programs.

Scope today: process startup, basic I/O and memory, the three paths inventoried in `docs/content/redox-platform-boundary.md` (branch `docs/redox-syscall-trace-boundary`, commit `507160a`, 2026-10-26).

## 2. Where we start from

- seL4 16.0.0, x86_64 `pc99`, **debug** kernel with printing, rust-sel4 v5.0.0, Rust `nightly-2026-04-04`, root-task model, QEMU + KVM (ADR-0001, 2026-11-13).
- The only IPC code is a root task and one client thread exchanging `PING(41)` / `OK(42)` over one seL4 endpoint (`src/main.rs`). Branch `feat/11-sel4-ipc-tasks` moves the client into its own VSpace (commit `eddcc6f`, 2026-10-23).
- polibc (the relibc fork) builds for the Linux host target only. The seL4 backend does not exist yet (issue #23).
- No performance measurement has been made. ADR-0001 states that debug-kernel numbers are not meaningful.

## 3. Why it is hard

### 3.1 Cost: every Redox syscall becomes at least one IPC round trip

On Redox, `write` is a direct trap (`SYS_WRITE` through `syscall3`, see `redox-syscall-trace.md`). On seL4, the kernel knows nothing about files or processes, so each such call becomes at least one `seL4_Call` to a server and one reply. Calls that Redox already routes to a userspace daemon (`exit`, `waitpid`, `kill` through `ProcCall` on the proc fd) keep that cost and may add more. The cost of this round trip bounds the speed of the whole userland.

### 3.2 Semantics mismatch: scheme fds and `SYS_CALL` versus capabilities

- Redox file descriptors are kernel-side handles to *schemes*. relibc and redox-rt keep a userspace `FdTbl` (`PosixFdTbl`, `UpperFdTbl`) in sync with the kernel table on every `open`, `dup`, `fcntl` and `sys_call(FD)`.
- Process management goes through `SYS_CALL` with `ProcCall` / `ThreadCall` payloads (`redox_protocols`) sent to procmgr.
- seL4 has no file descriptors. Authority is a capability in a CSpace; a server identifies its client by the badge of the endpoint capability it was called through. Every `open`, `dup`, `close`, `fork` and `exec` therefore turns into capability operations (mint, copy, delete), done by whichever component holds the authority.
- Transferring a capability in a message disables the seL4 IPC fastpath (fastpath conditions: `seL4_Call` or `ReplyRecv` only, message fits the fast message registers, no capability transferred, no higher-priority thread runnable; https://docs.sel4.systems/Tutorials/ipc.html, read 2026-12-16).
- redox-rt's `wrapper()` expects a blocked call to return `EINTR` when a signal arrives, then retries it if `SA_RESTART` applies. How a thread blocked in `seL4_Call` is interrupted for signal delivery is an open design question.

### 3.3 Coverage: about 100 `Pal` methods

`trait Pal` (`relibc/src/platform/pal/mod.rs:38`) covers read/write and vectored variants, `openat/close/dup2/pipe2/lseek/fstat`, `mmap/mprotect/munmap/mremap/brk`, `fork/execve/exit/exit_thread`, `waitpid`, signals and futexes. redox-rt adds its own surface (`sys.rs`: I/O, process identity, `sys_call*`, futex, `FdTbl`; `proc.rs`: `fexec_impl`, `fork_impl`; `thread.rs`; `signal.rs`). An unmodified relibc program can touch any of them during startup alone: `relibc_start_v1` reads the `AT_REDOX_*_FD` auxv entries, sets up TLS, installs signal handling and asks procmgr for process metadata before `main` runs.

### 3.4 Payload limits

From libsel4 (`constants.h` and `sel4_arch/x86_64/constants.h`, master branch, read 2026-12-16; TODO(team): confirm against the 16.0.0 headers we build with):

| Limit | Value on x86_64 |
| --- | --- |
| Fast message registers (`seL4_FastMessageRegisters`) | 4 words = 32 bytes |
| Maximum message length (`seL4_MsgMaxLength`) | 120 words = 960 bytes |
| Extra capabilities per message (`seL4_MsgMaxExtraCaps`) | 3 |

A `write` of 4 KiB, a long path for `openat`, or an `execve` argument vector does not fit in one message. Anything above 32 bytes already leaves the fastpath. Bulk data needs shared memory between client and server, which means frame capabilities, mappings and a lifetime protocol.

### 3.5 `fork` without kernel copy-on-write

redox-rt's `fork_impl` duplicates the address space through the Redox kernel (`addrspace` → `exclusive`). seL4 has no copy-on-write. Polaris must either copy every frame eagerly at `fork` or build copy-on-write in a user-level pager, where each first write becomes a fault delivered as IPC to the pager, followed by a frame copy and a remap.

## 4. Naive approach and why it is not enough

**Naive approach (A1):** one synchronous `seL4_Call` per syscall, sent to a single server running in the root task, which decodes the request, executes it and replies. This is what the current PING/OK code would grow into.

**Rough cost, from published figures (no local measurement yet).** The seL4 performance page (https://sel4.systems/performance.html, generated 2026-12-15, sel4bench-manifest `25325fc6`, seL4 version not stated) gives for x86_64 without Meltdown mitigation:

| CPU | IPC call (cycles) | IPC reply (cycles) | Call + reply (our sum) |
| --- | --- | --- | --- |
| i7-4770 Haswell | 791 | 653 | ≈ 1,440 |
| i7-6700 Skylake | 741 | 598 | ≈ 1,340 |

The sum is our own addition, not a published round-trip figure. It is a lower bound for one naive syscall: it excludes request decoding, the relibc and redox-rt layers, any data copy, and the effect of running under QEMU/KVM. For comparison, Redox reports its own IPC round trip went from about 5,800 to about 2,700 cycles after its 2026 ring-buffer work (https://www.redox-os.org/news/nlnet-rb-summary/, 2026-10-25, platform not stated).

**Why it is not enough:**

1. **One server serialises every process.** All calls queue on one endpoint. A call that must wait (a `read` on a terminal, a `waitpid`) blocks the server for everyone, unless the server saves reply capabilities and answers later, which is no longer the naive design.
2. **Payloads do not fit.** Above 32 bytes a call leaves the fastpath; above 960 bytes it needs several calls or shared memory. A naive 4 KiB `write` through the IPC buffer takes at least 5 round trips (4 × 960 + 256 bytes), all on the slowpath, whose cost the performance page does not publish.
3. **Bulk I/O pays the full per-call cost for every chunk**, which is the case Redox's ring work and FlexSC-style exception-less designs target.
4. **No isolation between clients.** A single server holding all authority, with requests identified only by a client badge, reimplements a monolithic kernel in user space, which works against the reason for using seL4.

The naive approach remains useful as the **baseline** that the January prototype measures other options against.

## 5. Success criteria (proposed, for mentor validation)

Figures are proposals. `X`, `N` and `Y` stay adjustable after the first real measurement in January.

| # | Criterion | Proposed target | Basis |
| --- | --- | --- | --- |
| a | Null syscall (getpid-like, no payload) from a relibc program to its server, median over 10,000 calls, release kernel, QEMU + KVM | **X = 2,700 cycles**, and at most **2 ×** the raw `seL4_Call` + reply measured in the same setup | 2,700 = Redox's own post-2026 round trip, so Polaris would be no slower than native Redox on this path. The 2 × ratio keeps the target valid if KVM shifts absolute numbers away from the bare-metal 1,340–1,440. |
| b | relibc test programs from `polibc/tests` that pass unmodified (same expected output as on Redox/Linux) on Polaris | **N = 20 by end of April 2027** | `Makefile.tests.mk` lists about 185 expected-output tests (rough line count, 2026-12-16; TODO(team): exact count). 20 is about 10 % of them, chosen from the startup, basic I/O and memory paths already inventoried, without `fork`, signals or pthreads. |
| c | 4 KiB `write` to a sink server, median cycles per call | **Y ≤ 5,400 cycles** (2 × X), i.e. about 0.76 bytes/cycle | The naive path needs at least 5 slowpath round trips (> 5 × 1,340). Reaching 2 × X requires a single control round trip plus shared-memory data, which is the design question. Redox reports ≥ 32k cycles per call for UserScheme page borrowing in a dd-like benchmark, a different scenario, given only for scale. |

TODO(team): agree on X, N, Y with the mentor and record the validated values here.

## 6. Links

- Research setup and log: [02-research-setup.md](02-research-setup.md), [03-research-log.md](03-research-log.md)
- Approaches compared: [05-state-of-the-art.md](05-state-of-the-art.md)
- Performance indicators (objective D): [../objD-performance/01-axis-and-indicators.md](../objD-performance/01-axis-and-indicators.md)
