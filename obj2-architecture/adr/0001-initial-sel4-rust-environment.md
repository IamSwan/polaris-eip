# ADR-0001: Initial seL4/Rust development environment

- **Date:** 2026-09-30 (merge of PR #20, which introduced the Makefile, `rust-toolchain.toml` and `.cargo/config.toml`; the proof of concept is commit `0cbd515` of 2026-09-28; the IPC example that illustrates D4 was merged in PR #29 on 2026-10-23)
- **Status:** Accepted

> Written retroactively. The decisions were first recorded by Colin Heurteaux on 2026-11-13 in `docs/content/adr/0001-initial-sel4-rust-environment.md` on the branch `docs/22-adr-0001-dev-environment` (commit `b951370`), which is not merged into `master` yet. This file restates that record in the team's ADR format on 2026-12-16. The content of the decisions is unchanged. `TODO(team)`: merge the branch, or replace its file with this one, so that the ADR lives in the repository.

This ADR groups five sub-decisions (D1–D5) that together define the initial environment. Each one can be superseded on its own by a later ADR. The Redox syscall strategy is out of scope.

## Context and problem

Polaris needs a reproducible way to build an seL4 kernel, build a Rust program that runs on top of it, and boot both in an emulator, on developer machines and in CI. Five questions had to be answered before any code could run:

- **D1** Which seL4 version, platform and kernel configuration?
- **D2** How do we obtain the Rust bindings for seL4 (rust-sel4)?
- **D3** Which Rust toolchain and compilation target?
- **D4** Which execution model on top of seL4 (how does our code start)?
- **D5** Which host and emulator setup is supported?

The answers are encoded in the `Makefile` (`download`, `extract`, `python-setup`, `kernel-build-debug`, `build-now`, `emulate`), `rust-toolchain.toml`, `.cargo/config.toml`, the Docker images and the `Hello World test` workflow.

## Options considered

**D1 — Kernel configuration**
- (a) seL4 16.0.0, `pc99`, x86_64, debug build with `KernelPrinting=ON`, `KernelVerificationBuild=OFF`.
- (b) AArch64 or RISC-V on QEMU `virt`, closer to some seL4 reference setups.
- (c) Verification build (`KernelVerificationBuild=ON`, printing off), closer to a production kernel.

**D2 — rust-sel4 acquisition**
- (a) Download the GitHub release tarballs of seL4 16.0.0 and rust-sel4 v5.0.0 with `make download`, use Cargo path dependencies into `seL4/seL4-rust/crates/`.
- (b) Git submodule pinned to a tag.
- (c) Cargo `git` dependencies pinned to a revision.
- (d) Vendor the sources into the repository.

**D3 — Toolchain and target**
- (a) Pinned `nightly-2026-04-04` with the built-in `x86_64-unknown-none` target and `relocation-model=static`.
- (b) Stable Rust.
- (c) A custom seL4 target JSON, as some rust-sel4 examples do.
- (d) Floating nightly.

**D4 — Execution model**
- (a) A dynamic root task using `#[root_task]` from `sel4-root-task`, loaded by QEMU as `-initrd`.
- (b) seL4 Microkit (static protection domains).
- (c) CAmkES (static component system).
- (d) A separate loader / elfloader.

**D5 — Host and emulator**
- (a) Linux x86_64 host with KVM, `qemu-system-x86_64 -enable-kvm` with a named CPU model selected by `SIM_TARGET`, plus Docker images for CI and developers.
- (b) TCG (no KVM), which runs anywhere including macOS.
- (c) `-cpu host`.

## Option chosen

- **D1:** (a) seL4 16.0.0, `pc99`, x86_64, debug, printing on. The kernel is built with the host GCC and Ninja, installed in `seL4/seL4-kernel-install`, and converted to `elf32-i386` (`seL4/kernel32.elf`) so QEMU's multiboot loader accepts it.
- **D2:** (a) release tarballs.
- **D3:** (a) `nightly-2026-04-04`, `x86_64-unknown-none`.
- **D4:** (a) dynamic root task.
- **D5:** (a) Linux + KVM, CPU model `Skylake-Client-v4,+pdpe1gb` by default (`SIM_TARGET` = `INTEL_CONS`, `INTEL_SERV`, `AMD_SERV`, `AMD_CONS`), CPU features `pcid`, `invpcid`, `fsgsbase` checked by `make check-cpu`.

## Reason

- **D1:** x86_64 matches the developers' hardware and allows KVM acceleration. The debug console is currently the only way to observe the system, and the boot test relies on `sel4::debug_println!`.
- **D2:** one command (`make init-dev`) fetches both upstream projects the same way. A submodule would add submodule handling to every clone and CI checkout and mix upstream history with ours. Cargo `git` dependencies would still need the kernel install (`SEL4_PREFIX`) to be fetched separately. Vendoring is large and hard to update.
- **D3:** rust-sel4 and the unstable Cargo features used in `.cargo/config.toml` (`target-applies-to-host`, `host-config`) need nightly. The built-in target is sufficient for a static root task. A floating nightly would break builds unpredictably.
- **D4:** Microkit and CAmkES describe a static system; the Redox userland needs dynamic process creation. The root task holds all initial authority and is the natural place for the first process and memory manager. On x86, QEMU's multiboot loader already handles kernel + initrd, so no extra loader is needed.
- **D5:** TCG is much slower and was not validated. Named CPU models keep runs comparable across developers, whereas `-cpu host` makes behaviour depend on each machine.

## Consequences accepted

- The kernel is a debug, non-verified build; performance numbers are not meaningful. Only `pc99` / x86_64 is built and tested.
- The `seL4/` directory is an untracked local artifact; `make purge` resets it.
- Tags are pinned but **the tarballs are not checksummed**: an upstream re-tag would go unnoticed.
- `make download` skips files that already exist, so a version bump requires `make purge-download` first.
- Builds stay reproducible only as long as `nightly-2026-04-04` stays available from rustup. Upgrading it is a deliberate change, ideally together with rust-sel4.
- On `master` the client runs in the root task's address space (no isolation); separate programs are addressed by ADR-0003.
- macOS, Windows and Linux hosts without KVM are not supported. CI must enable KVM on the runner.

### Open questions carried by this ADR

These were listed in the original record and are tracked in the technical debt log (`06-code-quality.md`):

1. Verify the tarballs with checksums, or move rust-sel4 to a pinned submodule/commit (would supersede D2).
2. Support a TCG fallback for non-Linux hosts?
3. The toolchain image installs an extra `nightly-2024-05-11` as rustup default before `nightly-2026-04-04`; remove or justify.
4. `tests/hello-world.sh` still defaults `EXPECTED` to `Hello, World!`; CI overrides it with `round trip OK` since PR #30.
5. When to add a release (non-debug, printing off) kernel configuration?
6. How user programs are packaged once there are several (embedded ELFs vs CPIO initrd): see ADR-0003.
