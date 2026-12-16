# ADR-0002: relibc fork `polibc` as a git submodule

- **Date:** 2026-10-17 (commit `e7dfd68`, "Add relibc fork "polibc" as a git submodule", Colin Heurteaux)
- **Status:** Accepted

> Written retroactively on 2026-12-16 from the commit history. The commit itself contains no rationale; the reasons below are derived from the README, the platform boundary inventory (branch `docs/redox-syscall-trace-boundary`) and the polibc build branch (`feat/25-polibc-main-build`). `TODO(team)`: Colin to confirm the reasons and the options that were actually discussed.

## Context and problem

relibc is the C library of RedoxOS and the centre of its POSIX compatibility (README: "particular attention will be given to relibc"). Polaris must run relibc-based programs on seL4. relibc reaches the kernel through its platform layer: the `Pal` trait (`relibc/src/platform/pal/mod.rs`, about 100 methods), implemented for Redox in `src/platform/redox/` on top of `redox-rt`, which ends in `syscall3` traps (see the unmerged `redox-syscall-trace.md`). Polaris has to add a new platform backend for seL4 (issue #23) and probably adapt `redox-rt`. The question is how the relibc source code enters the Polaris repository, given that we will modify it and that upstream relibc keeps moving (the submodule is at upstream merge `69cb657f`, 2026-10-17).

## Options considered

1. **Fork relibc into `heurteaux/polibc` and add it as a git submodule** at `polibc/`.
2. **Depend on upstream relibc** (Cargo git dependency or submodule of the upstream repository) and keep the Polaris backend outside it.
3. **Vendor a patch set**: keep upstream relibc unmodified and store our changes as patch files applied at build time.

## Option chosen

Option 1: the fork `git@github.com:heurteaux/polibc.git`, checked out as the `polibc` submodule.

## Reason

- The seL4 backend has to live inside relibc's `platform` module and modify `redox-rt`, which option 2 cannot do without patching upstream code anyway.
- A fork keeps our changes as normal commits that can be reviewed, rebased on upstream relibc and, if useful, proposed upstream later. Patch files (option 3) are harder to review and break silently when upstream changes context lines.
- A submodule pins an exact commit of the fork in the Polaris repository, so every Polaris commit builds against a known libc version, and the large relibc history stays out of the Polaris history.
- `TODO(team)`: confirm whether upstream contribution or licence compatibility (relibc is MIT, Polaris is AGPL-3.0) played a part.

## Consequences accepted

- Every clone and CI checkout must initialise submodules recursively (polibc has its own submodules, e.g. `openlibm`, `dlmalloc-rs`). The `Hello World test` workflow only does this on `feat/25-polibc-main-build` (`submodules: recursive`), not on `master`.
- The submodule URL uses SSH (`git@github.com:`), so a checkout needs an SSH key with access to the fork. `TODO(team)`: check whether an HTTPS URL would be simpler for CI and new contributors.
- polibc pins its own toolchain (`nightly-2026-05-24` with `rust-src`, in `polibc/rust-toolchain.toml`), different from the root task's `nightly-2026-04-04`. The toolchain image has to carry both, plus `cbindgen 0.29.4`, which Alpine 3.22 does not package.
- Keeping the fork up to date with upstream relibc is manual work that someone has to own. `TODO(team)`: name the owner and the rebase cadence.
- Until the seL4 backend exists, polibc is compiled for the Linux host target only (`POLIBC_TARGET = x86_64-unknown-linux-gnu`, marked `shortcut:` in the Makefile on `feat/25-polibc-main-build`). That proves it builds in our toolchain but not that it runs on seL4.
