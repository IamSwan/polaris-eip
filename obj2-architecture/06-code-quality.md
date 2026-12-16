# Polaris — Code quality

## 1. Tools

| Tool | Scope | Why this tool | In CI today |
| --- | --- | --- | --- |
| `rustfmt` (`cargo fmt`) | Polaris Rust code (`src/`, later `crates/`) | Standard Rust formatter; removes formatting from code review. Default configuration (there is no `rustfmt.toml` at the repository root). | no |
| `clippy` (`cargo clippy`) | same | Standard Rust linter; catches common bugs and non-idiomatic code. | no |
| `cargo check` | same | Fast compile check; counts compiler warnings separately from clippy's. | indirectly (build inside the boot test) |
| `cargo-audit` | `Cargo.lock` | Reports crates with known RustSec advisories. Today `Cargo.lock` holds the rust-sel4 dependency tree; `feat/11` adds `object` from crates.io. | no |
| `shellcheck` | `tests/*.sh` | Shell scripts drive the boot test; quoting and process-group mistakes there produce false passes or hangs. | no |
| `markdownlint` (optional) | `docs/content/**/*.md`, root `*.md` | Documentation is a deliverable; consistent headings and lists help Docusaurus. | no |

**Out of scope:** the `polibc/` submodule. It is upstream relibc code with its own `rustfmt.toml`, `fmt.sh` and `check.sh`; linting it with our rules would drown our own results in upstream findings. We will apply our rules to the files we change in it once the seL4 backend (#23) starts. `TODO(team)`: confirm.

## 2. Rules

### 2.1 Adopted

- `rustfmt` with default settings; CI fails on any difference (`Rustfmt` job of `ci/ci.yml`).
- `clippy` default lint groups (`correctness`, `suspicious`, `style`, `complexity`, `perf`) with **`-D warnings`**: no warning reaches `master` (`Clippy` job, `cargo clippy --locked --bins -- -D warnings`).
- Compiler warnings are errors in the clippy job (same `-D warnings`).
- Extra lints, set in `Cargo.toml` by `ci/Cargo-lints.toml.snippet` (none of them is triggered by the current code):
  - `unsafe_op_in_unsafe_fn = "deny"`: edition 2024 already warns; `deny` prevents a crate-level `allow` from silencing it.
  - `clippy::dbg_macro`, `clippy::todo`, `clippy::unimplemented` = `"deny"`: a leftover `todo!()` in the root task would panic and stop the whole system.
- Any lint exception is local, never crate-wide, and written as `#[expect(clippy::lint_name, reason = "...")]` (stable since Rust 1.81) so it fails if the exception becomes unnecessary. A bare `#[allow]` without a reason is refused in review.
- Every `unsafe` block carries a comment explaining why it is sound (seL4 work needs `unsafe` for raw IPC buffer pointers, `transmute` of entry points and linker symbols such as `__executable_start`, as in `src/thread.rs`).
- Known shortcuts are marked in code with `// shortcut: <limit>, <when to upgrade>` and listed in the debt log below (the Makefile already does this for polibc).
- `shellcheck` (pinned v0.10.0 in CI) with default severity (`style` and above) on every tracked `*.sh` outside `polibc`, no global exclusion.

### 2.2 Deliberately not adopted

| Lint / group | Decision | Reason |
| --- | --- | --- |
| `clippy::pedantic`, `clippy::nursery` | off | Too noisy for a 4-file bootstrap; revisit when the code base stabilises. `TODO(team)`: confirm. |
| `clippy::unwrap_used`, `clippy::expect_used`, `clippy::panic` (restriction group) | off | The root task deliberately panics with a message when boot-time setup fails (`expect("untyped_retype failed")`, `expect("no empty CSpace slot left")`): there is no supervisor to recover, and the message on the serial console is the diagnosis. This will be revisited when the root task becomes a long-running process manager, where a panic kills the whole system. |
| `clippy::indexing_slicing` | off | Message-register access (`msg_regs()[0]`) is bounded by the seL4 IPC buffer layout. |
| `clippy::missing_safety_doc` | **on** (default) | We keep it: every public `unsafe fn` must document its contract. |
| `clippy::undocumented_unsafe_blocks` (restriction) | off for now | It would enforce the `unsafe` comment rule automatically, but `src/thread.rs` has three `unsafe` blocks/impls without a `// SAFETY:` comment, so enabling it fails CI immediately. Enable it in the same PR that documents those three (debt item 18). |
| `clippy --all-targets` | not used (`--bins` instead) | A test harness needs the `test` crate, which `x86_64-unknown-none` does not provide (`E0463`); a `no_std` root task has no tests to lint. |
| ShellCheck `SC2317` (command appears unreachable) | disabled **locally**, on `cleanup()` in `tests/hello-world.sh` only (`# shellcheck disable=SC2317`, in `ci/repo-changes.patch`) | False positive for a function only called through the `EXIT` trap. Disabling it inline keeps the check active everywhere else. |
| Lints that conflict with `no_std` / `no_main` code | `TODO(team)` | None is known to conflict yet. If the baseline shows one (for example around the `#[root_task]` macro expansion or `static` IPC buffer types), record it here with its reason instead of disabling it globally. |

## 3. December baseline procedure

The baseline has **not been run yet**. It must be run once on the `master` commit of the day, before the new CI is merged, so that later measurements can be compared to it.

Run everything inside the project container (same tools as CI). Lint does not need KVM.

```bash
# On the host, from the polaris repository root
git checkout master && git pull
git rev-parse --short HEAD                      # record the commit
docker build -t polaris-toolchain:1.0.0 -f docker/toolchain.dockerfile .
docker build -t polaris-core:latest -f docker/root-task.dockerfile .
docker run --rm -it polaris-core:latest         # opens bash in /core
```

Inside the container:

```bash
make init-dev                                   # sel4 crates and kernel install are needed to compile
rustup component add rustfmt clippy             # missing from the image (minimal profile)
rustup target add x86_64-unknown-none
apk add --no-cache shellcheck
cargo install cargo-audit --locked

# rustfmt: number of files that would be reformatted (same scope as the CI job;
# `cargo fmt --all` would also check the rust-sel4 path dependencies under seL4/)
rustfmt --check -l --edition 2024 src/main.rs | wc -l

# Only count findings in our own files: the rust-sel4 crates are path
# dependencies, so Cargo also prints their warnings.
OURS='^(src|crates)/[^:]+:[0-9]+:[0-9]+: '

# compiler warnings / errors
cargo check --message-format=short 2>&1 | tee check.log
grep -cE "${OURS}warning:" check.log ; grep -cE "${OURS}error" check.log

# clippy warnings / errors (default groups)
cargo clippy --bins --message-format=short 2>&1 | tee clippy.log
grep -cE "${OURS}warning:" clippy.log ; grep -cE "${OURS}error" clippy.log
# top lints by frequency
grep -o 'clippy::[a-z_]*' clippy.log | sort | uniq -c | sort -rn | head

# cargo-audit: vulnerabilities and warnings (needs network for the advisory DB)
cargo audit 2>&1 | tee audit.log | tail -5

# shellcheck: findings by severity
# (until ci/repo-changes.patch is applied, expect one SC2317 note on cleanup())
shellcheck -f gcc tests/*.sh | tee shellcheck.log
grep -c ': error:' shellcheck.log ; grep -c ': warning:' shellcheck.log ; grep -c ': note:' shellcheck.log
```

Optional, on the host:

```bash
npx markdownlint-cli2 "*.md" "docs/content/**/*.md" 2>&1 | tail -1
```

Keep the `.log` files (copy them out with `docker cp` or run with a bind mount) and attach them to the deliverable as evidence.

### 3.1 Results

| Date | Commit | Tool | Errors | Warnings | Notes (top rules) |
| --- | --- | --- | --- | --- | --- |
| | | `cargo fmt --check` (files) | | | |
| | | `cargo check` | | | |
| | | `cargo clippy` | | | |
| | | `cargo audit` (vulns / warnings) | | | |
| | | `shellcheck` (error / warning / note) | | | |
| | | `markdownlint` (optional) | | | |

`TODO(team)`: run the procedure and fill the table before the end of December 2026.

## 4. Technical debt log

Each entry: what it is, where, why it is not fixed yet, and a rough cost. Costs are first estimates written on 2026-12-16 (`TODO(team)`: validate): **S** = under half a day, **M** = 1–3 days, **L** = more than a week.

| # | Debt | Where | Why not fixed yet | Cost |
| --- | --- | --- | --- | --- |
| 1 | polibc is built for the Linux host target, not for seL4 (marked `shortcut:`) | `Makefile`, branch `feat/25-polibc-main-build` | The seL4 platform backend of polibc (#23) does not exist; the host build only proves polibc compiles in our toolchain. | S to switch the target once #23 is done; #23 itself is L |
| 2 | seL4 and rust-sel4 tarballs are downloaded without checksum verification | `Makefile` `download` | Tags were considered enough at bootstrap (ADR-0001 open question 1). An upstream re-tag or a corrupted download would go unnoticed. | S (store SHA-256 and run `sha256sum -c`) |
| 3 | No TCG (non-KVM) fallback; WSL2/macOS developers cannot boot | `Makefile` `emulate` | Not validated and much slower (ADR-0001 D5, open question 2). | S to add a variable, M to validate |
| 4 | Toolchain image installs an unused `nightly-2024-05-11` as rustup default | `docker/toolchain.dockerfile` | Left over from the first Dockerfile; nobody has checked whether removing it breaks the image (ADR-0001 open question 3). Costs image size and CI time. | S |
| 5 | `tests/hello-world.sh` defaults `EXPECTED` to `Hello, World!`; the CI job is still named after it | `tests/hello-world.sh`, `.github/workflows/hello-world.yml` | CI overrides it since PR #30, so nothing is red. Misleads anyone running the script by hand. | S |
| 6 | No release (non-debug, printing off) kernel configuration | `Makefile` | The debug console is the only observation channel; performance is not measured yet (ADR-0001 open question 5). | M |
| 7 | Packaging of several user programs not decided (embedded ELF vs CPIO initrd) | ADR-0003 | Only one child program exists; embedding is enough until there are several (ADR-0001 open question 6). | M–L |
| 8 | Object allocator never frees CSpace slots or memory, and only uses the single largest Untyped | `src/object_allocator.rs` | Nothing is destroyed yet; a free list is useless until processes can exit. Leads to `no empty CSpace slot left` as load grows (`01-architecture.md` §4.3). | M |
| 9 | Only one secondary thread possible: static 16 KiB stack and IPC buffer in the root image | `src/thread.rs` | Enough for the PING/OK demo. Replaced by separate tasks on `feat/11-sel4-ipc-tasks`, which deletes this file. | S if `feat/11` is merged; M otherwise |
| 10 | Temporary PING/OK protocol, no error message, badge ignored | `src/protocol.rs` | Explicitly a demo for #11; the real protocol is the Redox syscall layer, not designed yet. | L (replaced by the syscall layer) |
| 11 | No fault endpoint for the client (`tcb_configure` with `NULL`) | `src/thread.rs`, `feat/11` `src/main.rs` | A faulting client is only visible in the debug kernel output; fault handling belongs to the future process manager. | M |
| 12 | Long-lived unmerged branches: `feat/11-sel4-ipc-tasks` (since 2026-10-23), `docs/redox-syscall-trace-boundary` (2026-10-26), `docs/22-adr-0001-dev-environment` (2026-11-13), `feat/25-polibc-main-build` (2026-11-23); stale branches `docs/relibc-entrypoint` (based on an old commit, holds `docs/redox-rt-explained.md`), `add/dev-env`, `docs/3-docusaurus-github-pages`, `refactor/3-docusaurus-under-docs`, `fix/11-ci-expected-output`, `heurteaux/issue-templates` | remote branches | Reviews not done or not requested (`TODO(team)`: check open PRs). Every week of divergence makes the merge more expensive, and the ADR and design docs are invisible on `master`. | S per branch now, growing |
| 13 | Commented-out pinning procedure and pinned package list kept in files | `docker/DOC.md`, `docker/toolchain.dockerfile` | Dropped "for now" in `9859da0` (ADR-0004); kept as a reminder. Misleads readers. | S |
| 14 | Toolchain image rebuilt on every CI run, not published; tag `1.0.0` never bumped when the Dockerfile changes | `.github/workflows/hello-world.yml`, `docker/` | Simplest setup; no registry configured (ADR-0004). | M |
| 15 | `rustfmt`/`clippy` and the `x86_64-unknown-none` target are not installed in the image's `nightly-2026-04-04` (installed with the minimal profile) | `docker/toolchain.dockerfile` | Never needed until now: no lint in CI. Fixed by `ci/repo-changes.patch` (installs the toolchain with `--component clippy --target x86_64-unknown-none`), to merge with the new workflow. rustfmt is installed on the host runner in CI, not in the image. | S (patch ready) |
| 16 | Submodule URL uses SSH (`git@github.com:heurteaux/polibc.git`) | `.gitmodules` | Works for team members with keys; awkward for CI and newcomers. `TODO(team)`: check how CI authenticates on `feat/25`. | S |
| 17 | `make build-now` always runs `cargo clean`; `make extract` is not idempotent | `Makefile` | Simplicity at bootstrap. Slows the edit–build–boot loop, and forces the CI cache to be all-or-nothing. `TODO(team)`: was `cargo clean` added to work around a stale-build problem? | S |
| 18 | Three `unsafe` blocks/impls in `src/thread.rs` without a `// SAFETY:` comment | `src/thread.rs` | Written before the rule existed. Blocks enabling `clippy::undocumented_unsafe_blocks`. Disappears if `feat/11` (which deletes the file) is merged, but `src/child_vspace.rs` and `src/main.rs` on that branch have their own `unsafe` blocks to document. | S |
| 19 | `make check-cpu` always exits 0, so the CI `Check CPU` step cannot fail | `Makefile` | Written as an informational target. Fixed by `ci/repo-changes.patch` (`exit 1` on `CPU config is BAD`). | S (patch ready) |
