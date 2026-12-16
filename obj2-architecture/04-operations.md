# Polaris — Operations guide

"Operations" for Polaris means building, booting and observing the system under QEMU, locally or in CI. There is no deployed service. This guide is for a team member who has to find out why a build or a boot does not work.

## 1. Where the logs are

| Log | Where | How long it is kept |
| --- | --- | --- |
| seL4 kernel output and every `sel4::debug_println!` of the root task and client | The **QEMU serial console**, connected to the terminal by `-nographic -serial mon:stdio` in `make emulate`. It is the only output channel of the guest. | Not stored. Redirect it yourself if needed: `make emulate 2>&1 \| tee boot.log`. |
| Boot test output | `tests/hello-world.sh` writes the serial output to a temporary file (`mktemp`), prints it between `----- emulator output -----` markers at the end, then deletes the file. | Only on the terminal / CI log. |
| CI boot test | GitHub → Actions → workflow **Hello World test** → job → step **Build and run root task** (the emulator output and `PASS`/`FAIL` line are at the end of the step). Image build problems are in the steps **Build toolchain image** / **Build polaris-core image**. | GitHub's log retention for the repository (`TODO(team)`: check Settings → Actions → General; the GitHub default is 90 days). |
| CI docs | Workflows **Build documentation** (PRs touching `docs/`) and **Deploy to GitHub Pages** (push to `master`). | Same. |
| Docker runs | The output of `docker run …` on the terminal. Containers are started with `--rm`, so `docker logs` is not available afterwards. | Not stored. |
| Kernel build | Output of `make kernel-build-debug` (CMake configure, Ninja build). The CMake cache and logs stay in `seL4/seL4-kernel-build/`. | Until `make purge-kernel-build`. |
| Rust build | Output of `cargo build`. Build-script output (rust-sel4 reading `SEL4_PREFIX`) under `target/x86_64-unknown-none/debug/build/*/output`. | Until the next `make build-now` (it runs `cargo clean`). |

Reading a boot log: a healthy run ends with

```text
server: received PING(41)
client: received OK(42)
round trip OK
```

A root task panic prints the panic message (for example `no empty CSpace slot left`, `untyped_retype failed`, `server: unexpected request`) on the same console.

## 2. How to stop and restart

| Situation | Action |
| --- | --- |
| Quit QEMU started by `make emulate` | Press **Ctrl-A**, then **X**. (Ctrl-A then C switches to the QEMU monitor and back; Ctrl-C is sent to the guest because of `mon:stdio`.) |
| QEMU hangs or runs in the background | From another terminal: `pkill -f qemu-system-x86_64`. The boot test kills its own QEMU process group when it exits. |
| Reboot the guest with the same binaries | Quit QEMU and run `make emulate` again (no rebuild). |
| Rebuild the root task | `make build-now` (always does `cargo clean` first), then `make emulate`. |
| Rebuild the kernel | `make purge-kernel && make kernel-build-debug`. |
| Start over completely (e.g. after a version bump of seL4 or rust-sel4) | `make purge && make init-dev && make build-now`. `make purge` deletes the whole `seL4/` directory, including the downloaded tarballs and the Python venv. |
| Docker: pick up source changes | Rebuild the project image: `docker build -t polaris-core:latest -f docker/root-task.dockerfile .` (it copies the sources at build time). |
| Docker: rebuild the toolchain from scratch | `docker build --no-cache -t polaris-toolchain:1.0.0 -f docker/toolchain.dockerfile .` |
| CI: rerun a failed job | GitHub → Actions → the run → **Re-run failed jobs**, or trigger **Hello World test** manually (`workflow_dispatch`). |

## 3. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `FAIL: /dev/kvm is missing, run the container with --device /dev/kvm` | The test runs without KVM: container started without `--device /dev/kvm`, or the host has no KVM. | Add `--device /dev/kvm --group-add "$(stat -c '%g' /dev/kvm)"` to `docker run`. On the host, enable virtualization in the BIOS/UEFI and load `kvm_intel` or `kvm_amd`. |
| QEMU reports it cannot access or initialise KVM (permission denied on `/dev/kvm`) | The user is not allowed to open `/dev/kvm`. | Add the user to the `kvm` group (log out and in), or in Docker use `--group-add` as above. In CI, the **Enable KVM** step sets a udev rule with mode `0666`. |
| `make check-cpu` prints `CPU config is BAD` | `/dev/kvm` is missing, or the CPU (or the VM you are in) does not expose all of `pcid`, `invpcid`, `fsgsbase`. WSL2 does not expose all of them. | Use a native Linux host (or a VM with nested virtualization that passes these flags). On an AMD consumer CPU try `make emulate SIM_TARGET=AMD_CONS`. `TODO(team)`: record the exact kernel/QEMU message seen in this case. |
| After changing the seL4 or rust-sel4 version in the Makefile, the old version is still built | `make download` skips tarballs that already exist, and `make extract` moves the new tree inside the old directory. | `make purge` (or `make purge-download` and delete `seL4/seL4-kernel` and `seL4/seL4-rust`), then `make init-dev`. |
| Running `make extract` twice produced `seL4/seL4-kernel/seL4-16.0.0/` | `extract` is not idempotent. | `rm -rf seL4/seL4-kernel seL4/seL4-rust && make extract`. |
| rustup says the toolchain `nightly-2026-04-04` (or `nightly-2026-05-24` for polibc) is not installed | Inside the Docker image, automatic installs are disabled (`rustup set auto-install disable`) and the image is older than the toolchain change. Locally, rustup may be offline or the nightly may have been removed upstream. | Rebuild the toolchain image. Locally: `rustup toolchain install nightly-2026-04-04`. If the nightly no longer exists upstream, the pin has to be bumped through a PR (and an ADR superseding ADR-0001 D3). |
| `cargo build` cannot find the `sel4` crates, or a rust-sel4 build script fails looking for the kernel install | `make init-dev` was not run (no `seL4/seL4-rust`, no `seL4/seL4-kernel-install`), or Cargo is run from outside the repository so `.cargo/config.toml` (which sets `SEL4_PREFIX`) is not read. | Run `make init-dev` from the repository root, and run Cargo from the repository root. |
| `make kernel-build-debug` fails on `. seL4/seL4-build-env/bin/activate` or on missing Python modules | Python venv not created (`make python-setup` skipped) or PyPI unreachable. | `make python-setup`, then retry. |
| Boot test prints `FAIL: "Hello, World!" not found within 60s` but the log shows `round trip OK` | `EXPECTED` not set; the script's default is still `Hello, World!`. | `EXPECTED='round trip OK' ./tests/hello-world.sh`. (CI sets it since PR #30.) |
| Boot test fails with a timeout and the log stops early | Slow machine, or the system is stuck (server or client blocked, root task panic). | Read the log printed by the test. If it is just slow: `TIMEOUT=120`. If a panic is printed, fix the code. |
| `QEMU exited before printing the expected message` | QEMU failed to start (KVM, CPU model, missing `seL4/kernel32.elf` or root task ELF). | Read the emulator output printed just after; run `make emulate` by hand. |
| `polibc/` is empty, or `make polibc` fails immediately | Submodules not initialised. | `git submodule update --init --recursive`. |
| Submodule checkout fails with `Permission denied (publickey)` | The polibc URL is SSH (`git@github.com:heurteaux/polibc.git`). | Add an SSH key to GitHub, or override locally: `git config submodule.polibc.url https://github.com/heurteaux/polibc.git`. |
| `make polibc` complains about `x86_64-linux-gnu-gcc` or similar on Alpine (branch `feat/25`) | polibc's defaults expect cross-prefixed tools. | Use the Makefile target, which passes `CC=gcc LD=ld AR=ar NM=nm OBJCOPY=objcopy`. |
| `docker build -f docker/root-task.dockerfile` fails on `FROM polaris-toolchain:1.0.0` | The toolchain image was not built on this machine (it is not pushed to any registry). | Build `docker/toolchain.dockerfile` first. |
| `./tests/hello-world.sh: Permission denied` or `/bin/bash^M: bad interpreter` | The file was edited from Windows through `\\wsl.localhost\…`, which can drop the executable bit or convert line endings. This happened in a working copy on 2026-12-16 (`git diff` showed mode `100755 → 100644` and every line changed). | `git checkout -- tests/hello-world.sh`, or `chmod +x` and convert back to LF. Edit from inside Linux, or set `core.autocrlf=false`. |
| CI step **Build toolchain image** fails on `apk add` | An Alpine mirror is down or a package changed (versions are not pinned, see ADR-0004). | Re-run the job; if it persists, reproduce with `docker build --no-cache` locally. |
