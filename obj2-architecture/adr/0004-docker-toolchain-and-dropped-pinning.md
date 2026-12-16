# ADR-0004: Docker Alpine toolchain image, and the package pinning we dropped

- **Date:** 2026-10-18 (commit `9859da0`, "There is now some Dockerfiles, docs has to be updated. Dropped the package version pinning idea for now", Water_s0urce / Watersrc-stack; merged in PR #27 on 2026-10-20)
- **Status:** Accepted

> Written retroactively on 2026-12-16 from the commit history and `docker/DOC.md`. This is the decision the team **went back on**: a pinned, archived toolchain image was planned and partly documented, then dropped in the same commit that introduced the Dockerfiles. The commit message only says "for now". The reasons for dropping it below are the team's to confirm: `TODO(team)`.

## Context and problem

Building Polaris needs a specific mix of tools: CMake, Ninja, a host GCC, Python with `sel4-deps`, QEMU, clang/libclang, and several Rust toolchains. Installing them by hand differs between distributions, and CI needs the exact same environment on a fresh runner every time. Two questions:

1. How do we give CI and developers the same environment?
2. How strictly do we pin that environment so that a build from October still works in June?

## Options considered

1. **Document a local installation only** (each developer installs packages; CI installs them in the workflow).
2. **A Docker toolchain image built from `docker/toolchain.dockerfile` (Alpine) with unpinned `apk` packages**, rebuilt locally or in CI; a second image (`docker/root-task.dockerfile`) adds the sources.
3. **The same Docker image, but fully pinned and archived**: pin every Alpine package to an exact version (`curl=8.14.1-r3`, `build-base=0.5-r3`, `cmake=3.31.7-r1`, `qemu-system-x86_64=10.0.0-r1`, `python3=3.12.15-r0`, `samurai=1.2-r7`, still visible commented out in `docker/toolchain.dockerfile`), then `docker save` the image, compress it with `xz -9e`, and keep the archive (`polaris-toolchain--1-0-0.tar.gz`) so it can be reloaded with `docker load` (procedure still visible commented out at the top of `docker/DOC.md`).

## Option chosen

Option 2. The image is tagged `polaris-toolchain:1.0.0` locally, based on `alpine:3.22.4`, packages unpinned, Rust toolchains pinned by date. Option 3 was the original plan and was dropped.

## Reason

Why a Docker image at all (option 2 over option 1):

- CI already runs the exact developer command inside the container (`docker run ... -c 'make init-dev && make build-now && ./tests/hello-world.sh'`), so "works on my machine" and "works in CI" mean the same thing.
- Developers who do not want to install the seL4 dependencies can use the same image (ADR-0001 D5).

Why pinning was dropped (option 2 over option 3) — what we can infer, to be confirmed:

- Alpine only keeps the current package version in each branch's repository; a pinned `apk add pkg=version` fails as soon as Alpine publishes a security update, which would break CI on a schedule we do not control. `TODO(team)`: confirm this was the problem encountered.
- The saved image archive is large and the commented procedure considered tracking it alongside the repository; storing large binaries in git was not acceptable, and no registry was set up. `TODO(team)`: confirm, and record the archive size if it was measured.
- The base image tag (`alpine:3.22.4`) and the Rust toolchain dates still give partial reproducibility at low cost, which was judged enough "for now". `TODO(team)`: confirm.

## Consequences accepted

- Two builds of the image on different days can contain different package versions (e.g. a newer QEMU). A CI failure can therefore come from an upstream package change rather than from our code.
- CI rebuilds the toolchain image from scratch on every run (no registry, no cache), which costs time and depends on Alpine mirrors, rustup and crates.io being up.
- The `polaris-toolchain:1.0.0` tag no longer means a fixed content: the version number is not bumped when the Dockerfile changes (e.g. the polibc additions on `feat/25-polibc-main-build`).
- `docker/DOC.md` and `toolchain.dockerfile` still carry the commented-out pinning material, which can mislead readers. `TODO(team)`: delete it or move it into this ADR.
- If reproducibility becomes a requirement (for the final defence demo, for example), the cheapest path is to push the built image to a registry (GitHub Container Registry) and reference it by digest, which should be recorded in a new ADR superseding this one.
