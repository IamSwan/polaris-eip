# README proposal

This file is a proposed full replacement for `polaris/README.md`. Everything between the two horizontal rules below is meant to be copied as is. It describes `master` as of 2026-12-16; lines that depend on the unmerged branch `feat/25-polibc-main-build` are marked as such. `TODO(team)` items must be resolved before the copy.

---

# Polaris — RedoxOS userland on seL4

Polaris is a progressive port of the [RedoxOS](https://www.redox-os.org/) userland to the [seL4](https://sel4.systems/) microkernel, written in Rust.

The long-term goal is to run RedoxOS programs, starting with simple ones, on top of seL4. Particular attention goes to [relibc](https://github.com/redox-os/relibc), the RedoxOS C library, which Polaris carries as a fork named **polibc**.

## Project status

Early bootstrap. Today Polaris is a single seL4 **root task** that:

1. boots on seL4 16.0.0 (x86_64, debug kernel) under QEMU with KVM;
2. creates an IPC endpoint and a second thread;
3. performs one request/response round trip (`PING(41)` → `OK(42)`) and prints `round trip OK` on the serial console.

The relibc fork is present as a submodule but does not run on seL4 yet. See the [roadmap](docs/content/roadmap.md).

## Prerequisites

Polaris is built and run on **Linux x86_64 with KVM**. macOS, Windows and Linux without KVM are not supported (no TCG fallback).

| Requirement | How to check |
| --- | --- |
| Linux x86_64 host | `uname -m` prints `x86_64` |
| KVM available and accessible | `ls -l /dev/kvm` exists and your user can read/write it |
| CPU features `pcid`, `invpcid`, `fsgsbase` | `make check-cpu` prints `CPU config is OK` |
| Git with access to the polibc submodule (SSH URL `git@github.com:heurteaux/polibc.git`) | `ssh -T git@github.com` |
| **Either** Docker **or** the local packages below | `docker --version` |

Note: WSL2 does not expose all the required CPU flags (`make check-cpu` reports `CPU config is BAD`), so it cannot run the emulator.

### Local packages (only if you do not use Docker)

The Docker toolchain image (`docker/toolchain.dockerfile`, Alpine 3.22.4) is the reference list:

- `curl`, a C toolchain (`build-base` on Alpine), `cmake`, `ninja` (Alpine `samurai`), `python3` with `venv`, `bash`, `grep`, `findutils`, `libxml2` + `libxml2-utils`, `clang` + `libclang` (Alpine `clang20-dev`, `clang20-libclang`), `qemu-system-x86_64`;
- [rustup](https://rustup.rs). The toolchain `nightly-2026-04-04` is selected automatically by `rust-toolchain.toml`; `make init-dev` adds the `x86_64-unknown-none` target;
- for polibc (branch `feat/25-polibc-main-build`): toolchain `nightly-2026-05-24` with `rust-src` (selected by `polibc/rust-toolchain.toml`) and `cbindgen 0.29.4` (`cargo install cbindgen --version 0.29.4 --locked`).

`TODO(team)`: validate the equivalent package names on Ubuntu/Debian and Fedora and list them here.

## Installation

### Clone

```bash
git clone --recurse-submodules git@github.com:heurteaux/polaris.git
cd polaris
# if you cloned without submodules:
git submodule update --init --recursive
```

### Option A — Docker (recommended, same as CI)

```bash
# 1. Build the toolchain image (once, or after docker/toolchain.dockerfile changes)
docker build -t polaris-toolchain:1.0.0 -f docker/toolchain.dockerfile .

# 2. Build the project image (copies the repository into /core)
docker build -t polaris-core:latest -f docker/root-task.dockerfile .

# 3. Build everything and run the boot test, exactly like CI
docker run --rm --device /dev/kvm --group-add "$(stat -c '%g' /dev/kvm)" \
    -e EXPECTED='round trip OK' \
    polaris-core:latest -c 'make init-dev && make build-now && ./tests/hello-world.sh'

# Or open an interactive shell in the container
docker run --rm -it --device /dev/kvm --group-add "$(stat -c '%g' /dev/kvm)" polaris-core:latest
```

The project image contains a copy of the sources: rebuild it (step 2) after changing code.

### Option B — Local

```bash
make init-dev    # download seL4 + rust-sel4, create the Python venv, build and install the kernel
make build-now   # build the root task (and polibc on feat/25-polibc-main-build)
make emulate     # boot under QEMU; quit with Ctrl-A then X
```

`make init-dev` writes everything into `seL4/` (untracked). It only needs to be run again after `make purge`.

## Configuration and environment variables

| Variable | Where it is read | Default | Purpose |
| --- | --- | --- | --- |
| `SIM_TARGET` | `Makefile` (`emulate`) | unset → `-cpu Skylake-Client-v4,+pdpe1gb` | QEMU CPU model: `INTEL_CONS` (default), `INTEL_SERV` (`ClearwaterForest-v1`), `AMD_SERV` (`EPYC-Turin-v1`), `AMD_CONS` (`phenom-v1` + required flags). Example: `make emulate SIM_TARGET=AMD_SERV`. |
| `SEL4_PREFIX` | `.cargo/config.toml` `[env]` | `seL4/seL4-kernel-install` (relative to the repo) | Where rust-sel4 finds the installed kernel headers and configuration. Set automatically for Cargo; only override it to use another kernel build. |
| `TIMEOUT` | `tests/hello-world.sh` | `60` | Seconds to wait for the expected line in the serial output. |
| `EXPECTED` | `tests/hello-world.sh` | `Hello, World!` | String the boot test looks for. Set it to `round trip OK` for the current root task (CI does). |
| `POLIBC_TARGET` | `Makefile` (`polibc`, branch `feat/25-polibc-main-build`) | `x86_64-unknown-linux-gnu` | Rust target used to build polibc. Temporary host target until the seL4 backend exists (#23). |

Fixed configuration (change through a pull request, ideally with an ADR):

- `rust-toolchain.toml`: `nightly-2026-04-04`.
- `.cargo/config.toml`: build target `x86_64-unknown-none`, `relocation-model=static`.
- `Makefile`: seL4 `16.0.0`, rust-sel4 `v5.0.0`, `sel4-deps==0.9.0`, kernel options `pc99` / `x86_64` / printing ON, QEMU `-m 512M`.

## Main commands

| Command | What it does |
| --- | --- |
| `make init-dev` | `download` + `extract` + `python-setup` + `kernel-build-debug`. |
| `make download` | Fetch the seL4 and rust-sel4 release tarballs into `seL4/` (skipped if already there). |
| `make extract` | Unpack them to `seL4/seL4-kernel` and `seL4/seL4-rust`. |
| `make python-setup` | Create `seL4/seL4-build-env` and install `setuptools==84.0.0 sel4-deps==0.9.0`. |
| `make kernel-build-debug` | Configure (CMake), build (Ninja) and install the kernel, then produce `seL4/kernel32.elf`. |
| `make build-now` | `cargo clean && cargo build` of the root task (plus `make polibc` on `feat/25-polibc-main-build`). |
| `make polibc` | Build polibc for `POLIBC_TARGET` (branch `feat/25-polibc-main-build`). |
| `make emulate` | Boot `seL4/kernel32.elf` + `target/x86_64-unknown-none/debug/polaris-core` under QEMU/KVM, serial on the terminal. |
| `make hello-world` | `init-dev` + `build-now` + `emulate`. |
| `make check-cpu` | Check `/dev/kvm` and the `pcid`, `invpcid`, `fsgsbase` CPU flags. |
| `make purge-download` / `purge-kernel` / `purge` | Remove the tarballs / the kernel build and install / the whole `seL4/` directory. |

## Running the tests

The only automated test today is the boot test. It boots the system and checks the serial output.

```bash
# Locally (after make init-dev build-now)
EXPECTED='round trip OK' ./tests/hello-world.sh

# With a longer timeout
TIMEOUT=120 EXPECTED='round trip OK' ./tests/hello-world.sh
```

It prints the full emulator output, then `PASS: found "..."` (exit 0) or `FAIL: ... not found within Ns` (exit 1). CI runs it in Docker on every push and pull request to `master` that touches files outside `docs/` (workflow `.github/workflows/hello-world.yml`).

Static checks run by CI (workflow `CI`, once merged; see `eip/obj2-architecture/05-ci-pipeline.md`), which you can run before pushing:

```bash
rustfmt --check --edition 2024 src/main.rs        # formatting
cargo clippy --locked --bins -- -D warnings        # lint (after make init-dev)
shellcheck tests/*.sh                              # shell scripts
```

`TODO(team)`: drop the "once merged" above when the workflow is on `master`.

## Repository layout

```text
.
├── src/
│   ├── main.rs              root task: endpoint, client thread, one PING/OK round trip
│   ├── object_allocator.rs  allocates kernel objects from untyped memory into empty CSpace slots
│   ├── thread.rs            secondary thread (static stack + IPC buffer in the root image)
│   └── protocol.rs          temporary PING/OK message encoding
├── polibc/                  submodule: relibc fork (C library), not used at runtime yet
├── tests/hello-world.sh     boot test (QEMU + grep on serial output)
├── docker/                  toolchain and project Dockerfiles, DOC.md
├── docs/                    Docusaurus site (published on GitHub Pages)
├── .github/                 CI workflows, PR and issue templates
├── .cargo/config.toml       build target, SEL4_PREFIX
├── rust-toolchain.toml      pinned nightly
├── Makefile                 download / build / emulate commands
├── CONTRIBUTING.md          branch naming, pull request and review rules
└── seL4/                    (generated, untracked) kernel and rust-sel4 sources, build, venv
```

## Documentation

- [Getting started](docs/content/getting-started.md), [Development workflow](docs/content/development.md)
- [Architecture](docs/content/architecture.md) and [Architecture Decision Records](docs/content/adr/)
- [Roadmap](docs/content/roadmap.md)
- Published site: `TODO(team)`: GitHub Pages URL.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). In short: one branch per issue named `<type>/<issue>-<description>`, a pull request to `master`, one approval from another team member, and `master` must stay buildable.

## Team

`TODO(team)`: confirm names and roles — Colin Heurteaux, Samuel Bleau, Killian (Water_s0urce / Watersrc-stack), Swan Sarli.

## License

[GNU Affero General Public License v3.0](LICENSE). The `polibc` submodule keeps relibc's MIT licence.

---
