# Objective D (performance): axis and indicators

- **Date:** 2026-12-16
- **Status:** proposal, to be validated by the mentor. No measurement has been made yet.

## 1. Axis

**Response time of the syscall path**: the time for a relibc call to cross Polaris's syscall layer (relibc → redox-rt → seL4 IPC → server → reply) and return.

**Why this axis.** On Redox, a simple call such as `write` is a direct trap. On seL4, the kernel has no files or processes, so every Redox syscall becomes at least one IPC round trip to a server ([obj1 §3.1](../obj1-hard-problem/01-hard-problem-characterization.md#31-cost-every-redox-syscall-becomes-at-least-one-ipc-round-trip)). This cost bounds the speed of the whole userland: startup, file I/O and process management all go through it. Redox itself reached the same conclusion and spent its 2026 NLnet work cutting its IPC round trip (https://www.redox-os.org/news/nlnet-rb-summary/, 2026-10-25).

## 2. Indicators

| # | Indicator | Formula | Tool |
| --- | --- | --- | --- |
| I0 | Raw seL4 round trip (reference) | median and p99 of `t1 − t0` over N calls, where `t0`/`t1` are TSC reads immediately before and after `seL4_Call` to a server that replies at once with `seL4_ReplyRecv` | Benchmark client thread with `rdtsc`; sel4bench IPC benchmark as cross-check |
| I1 | Null syscall latency | same formula around a getpid-like call made through the Polaris stack (relibc entry → `Pal` → redox-rt → IPC → server → back) | Benchmark client program linked with polibc |
| I2 | 4 KiB write cost | median cycles per `write(fd, buf, 4096)` to a sink server that discards the data; derived throughput = 4096 / median cycles (bytes per cycle) | Same client, sink server |
| I3 | Stack overhead | (median I1 − median I0) / median I1, i.e. the share of a null call spent outside the raw kernel IPC | Derived from I0 and I1 |

Measurement rules shared by all indicators:

- **N = 10,000** measured iterations after **1,000** warm-up iterations; report median and p99, never the mean alone.
- Serialise the timestamp reads (`lfence; rdtsc` or `rdtscp`) so that out-of-order execution does not move them.
- Subtract the cost of an empty timed region (two back-to-back TSC reads), measured in the same run.
- Raw samples are kept (CSV printed on the serial console and captured from QEMU) so that results can be re-analysed.

## 3. Conditions

| Condition | Value |
| --- | --- |
| Emulator | QEMU + KVM, `-cpu Skylake-Client-v4,+pdpe1gb` (current `Makefile` default), `-m 512M` |
| Host | Native Linux with KVM and the `pcid`, `invpcid`, `fsgsbase` flags. Host CPU model and governor recorded with every run. TODO(team): name the teammate and machine. The WSL dev machine lacks `pcid` and cannot run it. |
| Kernel | **Release** build with printing off. ADR-0001 states that the current debug kernel gives meaningless numbers. TODO(team): add a release kernel target to the `Makefile` and list its exact CMake options. |
| Versions | Pinned seL4, rust-sel4 and Rust nightly, recorded with each result. Planned upgrade to seL4 17.0.0 + rust-sel4 6.0.0 first, because 17.0.0 fixes an x86 IPC fastpath bug present in 16.0.0 (research log W2). |
| Clock | TSC cycles. TODO(team): confirm that the guest sees a constant TSC (QEMU `invtsc` flag or equivalent) before trusting cycle counts. |
| Load | Idle host, one measurement run at a time, three runs per configuration; report the median of the three medians |

## 4. Targets

| # | Target | Based on |
| --- | --- | --- |
| I0 | No target; it is the calibration point. Expected near the published 1,340–1,440 cycles | seL4 performance page (https://sel4.systems/performance.html, generated 2026-12-15): call/reply 741/598 cycles on Skylake, 791/653 on Haswell, x86_64 without Meltdown mitigation. The round-trip sum is ours. Bare metal, not KVM. |
| I1 | Median ≤ **2,700 cycles** | Redox's own round trip after its 2026 work (about 2,700 cycles, platform not stated): Polaris should not be slower than native Redox on this path |
| I2 | Median ≤ **5,400 cycles** per 4 KiB write (≈ 0.76 bytes/cycle) | 2 × the I1 target: one control round trip plus a shared-memory copy. The naive path needs at least 5 slowpath messages of 960 bytes. |
| I3 | ≤ **50 %** | Equivalent to I1 ≤ 2 × I0: half of a null call at most is spent in relibc, redox-rt and dispatch |

These match the success criteria proposed in [obj1 §5](../obj1-hard-problem/01-hard-problem-characterization.md#5-success-criteria-proposed-for-mentor-validation). TODO(team): adjust after the first real I0 measurement if KVM moves absolute numbers far from the published ones; keep I3 as the KVM-independent target.

## 5. Overlap with objective 1, and how D stays distinct

| | Objective 1 (hard problem) | Objective D (performance) |
| --- | --- | --- |
| Question | Which approach to the syscall layer (A1, A2, A3, A4)? | How fast is the path we implemented, and how much faster can we make it? |
| Use of the measurements | One comparison in January to choose the approach | Repeated measure → change → re-measure loops on the chosen path, February to May |
| Output | Decision (ADR) and success criteria | Indicator history, one record per optimisation loop (what changed, before/after, kept or reverted) |

Both use the same harness, so the January prototype results become the first data points of D.

## 6. Preview of the measurement protocol (full version due in January)

1. Build a release kernel and the benchmark image with pinned versions; record versions and the host CPU.
2. Boot under QEMU + KVM with the fixed CPU model; the benchmark runs as a client task and prints raw samples on the serial console.
3. Measure the empty timed region, then I0 (raw `seL4_Call`/`ReplyRecv`), then I1 and I2, each with 1,000 warm-up and 10,000 measured iterations.
4. Repeat the whole run three times; compute median and p99 per run and the median of the three medians.
5. Cross-check I0 with sel4bench in the same setup. TODO(team): confirm that sel4bench runs on `pc99` under QEMU + KVM.
6. Store results as CSV with the commit hash, kernel configuration and host details, next to this file (`results/YYYY-MM-DD-<commit>.csv`).
7. For each optimisation loop: state the hypothesis, change one thing, re-run steps 3–6, keep or revert, and log the outcome.
