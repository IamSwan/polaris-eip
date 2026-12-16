# Applying the CI workflow

Files here are not applied to the repo. Run from the `polaris` repo root, `CI=../eip/obj2-architecture/ci`.

## Steps

1. `git apply $CI/repo-changes.patch` (see "Repo changes" below). **Required**: `ci.yml` no longer
   installs the clippy component or the `x86_64-unknown-none` target at run time, so the patch must be
   in the same PR as the workflow.
2. `cp $CI/ci.yml .github/workflows/ci.yml`
3. Append `$CI/Cargo-lints.toml.snippet` to `Cargo.toml` (optional; CI passes without it).
   It is only deny-level lints that the current code does not trigger.
4. Delete `.github/workflows/hello-world.yml`: the `Boot test (QEMU)` job runs the same
   steps (`make init-dev` is replaced by the cached `deps` job, `make build-now`, `tests/hello-world.sh`,
   `EXPECTED='round trip OK'`). Keeping both runs the QEMU test twice per PR.
   Keep `docs-build.yml` and `docs-deploy.yml`: they only trigger on `docs/**`, which `ci.yml` skips.
5. Open a PR and wait for one full run. The first run builds the seL4 tree and the toolchain image
   (about as slow as `hello-world.yml`); later runs restore both from the Actions cache.
   The check `CI` only appears in the branch rule picker after it has run once.
6. Settings, Branches, rule for `master`, "Require status checks to pass":
   - remove the old check `Root task prints "Hello, World!"`
   - add `CI` (the `ci-ok` job) and nothing else.

   `CI` fails unless every job succeeded. The individual jobs (`Rustfmt`, `ShellCheck`, `Clippy`,
   `Boot test (QEMU)`, `seL4 build tree`) must not be required on their own: a job skipped because
   `seL4 build tree` failed counts as passed for a required check, only `CI` catches that.
7. Merge the PR. Change the rule before merging: the old check no longer runs once `hello-world.yml` is
   deleted, so it would stay "Expected" and block the merge.

## Repo changes (`repo-changes.patch`)

Built against the committed files (`git apply --check` passes on a clean checkout of `HEAD`).
Apply it on a clean tree: `tests/hello-world.sh` has CRLF endings and local edits in some working trees,
and the patch is built against the committed LF blob.

- `Makefile`: `check-cpu` exits 1 on `CPU config is BAD`; before, the `Check CPU` step could never fail.
- `docker/toolchain.dockerfile`: the pinned nightly is installed with `--component clippy --target x86_64-unknown-none`
  (`rustup toolchain install`; the `rustup install` alias does not accept those flags). This replaces the per-run
  `rustup component add` / `rustup target add` steps. It changes the cache key, so the first run rebuilds the seL4 tree.
- `tests/hello-world.sh`: `# shellcheck disable=SC2317` above `cleanup()` (only called through `trap`), so ShellCheck
  runs with no `-e` exclusions.

## Things to know

- **Docs-only changes** (every changed file under `docs/**`) still start `ci.yml`, but the `changes` job sets
  `code=false` and `seL4 build tree`, `Clippy` and `Boot test (QEMU)` are skipped; `Rustfmt` and `ShellCheck`
  still run. `CI` accepts `skipped` only in that case. `changes` diffs against the PR base
  (`github.event.pull_request.base.sha`) or `github.event.before` on push; with no usable base
  (`workflow_dispatch`, new branch, all-zeros SHA, unknown commit) it sets `code=true`.
- **First `Clippy` run is the baseline.** `cargo clippy` could not run outside the container, so the
  existing code is unlinted. If it reports findings, fix them in the same PR that adds the workflow.
- **`--bins`, not `--all-targets`**: the bin's test harness needs the `test` crate, absent on
  `x86_64-unknown-none` (`E0463`, reproduced with a toy crate on the pinned toolchain).
- **No separate build job**: `make build-now` in `Boot test (QEMU)` builds the root task, so a build job only
  repeated it. A compile error now fails `Boot test (QEMU)`. `build-now` runs
  `cargo build` without `--locked`; `Clippy` runs with `--locked`, which already fails on a stale `Cargo.lock`.
- **Cache**: `seL4/` is keyed on `hashFiles('Makefile', 'docker/toolchain.dockerfile')`. Any Makefile edit
  rebuilds the seL4 tree (`make extract` is not idempotent, so no `restore-keys` fallback).
  `seL4 build tree` only probes the cache (`lookup-only`) and saves on a miss. If the cache is evicted
  before `Clippy` or `Boot test (QEMU)` restores it, those jobs run `make init-dev` themselves instead of failing.
  The Docker layers use the `gha` cache (`scope=toolchain`), written by `seL4 build tree` on every run.
- **Pinned tools**: `docker/*` and `actions/*` actions are pinned to commit SHAs (comment = tag at pinning time;
  bump both together). ShellCheck v0.10.0 is downloaded with a SHA-256 check instead of using the runner's copy,
  whose version changes with the runner image.
- **Concurrency**: PR runs cancel the previous run of the same PR; master and dispatch runs are grouped by SHA and
  never cancelled.
- `Rustfmt` runs `rustfmt --check --edition <Cargo.toml edition> src/main.rs` on the host runner with the
  pinned channel from `rust-toolchain.toml`; it follows the `mod` declarations. polibc is not linted.
- The Cargo registry is not cached; each container run re-downloads crates.
