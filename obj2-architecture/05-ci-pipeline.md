# Polaris — CI pipeline

## 1. Current pipeline (on `master`, 2026-12-16)

Three GitHub Actions workflows, all on `ubuntu-latest`:

| Workflow | File | Trigger | What it does | Duration |
| --- | --- | --- | --- | --- |
| **Hello World test** | `.github/workflows/hello-world.yml` | push and PR to `master`, except when only `docs/**` changed; manual (`workflow_dispatch`) | Checks out the repo, opens `/dev/kvm` to all users with a udev rule, runs `make check-cpu`, builds `polaris-toolchain:1.0.0` and `polaris-core:latest` from `docker/`, then runs `make init-dev && make build-now && ./tests/hello-world.sh` in the container with `EXPECTED='round trip OK'`. | `TODO(team)`: typical duration from the Actions tab (limit `timeout-minutes: 45`) |
| **Build documentation** | `.github/workflows/docs-build.yml` | PR to `master` touching `docs/**` or this workflow | `npm install` + `npm run build` of the Docusaurus site (Node 20). | `TODO(team)` |
| **Deploy to GitHub Pages** | `.github/workflows/docs-deploy.yml` | push to `master` (all paths), manual | Builds the site and deploys it to GitHub Pages. | `TODO(team)` |

Workflow permissions are minimal (`contents: read`; the deploy job adds `pages: write`, `id-token: write`).

```mermaid
flowchart LR
    PR["Push or PR to master"] --> F{"Only docs/** changed?"}
    F -->|"no"| HW["Hello World test<br/>docker build x2, init-dev, build-now, boot test"]
    F -->|"yes, PR"| DB["Build documentation"]
    PR -->|"push to master"| DD["Deploy to GitHub Pages"]
    HW --> R{"round trip OK<br/>within 60 s?"}
    R -->|"yes"| OK["green"]
    R -->|"no"| KO["red"]
```

Branch `feat/25-polibc-main-build` changes the boot test workflow to check out submodules recursively and builds polibc inside `make build-now`.

## 2. Gaps against the guide

| Expected by the guide | State | Gap |
| --- | --- | --- |
| Formatting check on every PR | none | No `cargo fmt --check`. |
| Lint with warnings as errors | none | No `cargo clippy -- -D warnings`. |
| Build on every PR | partial | The build only happens as part of the boot test, which is skipped for docs-only PRs. Fine for docs, but a required check that is path-filtered never reports on docs-only PRs and would block them (see §4). The `Check CPU` step can never fail (`make check-cpu` always exits 0). |
| Tests | partial | One end-to-end boot test. No unit tests (hard on `no_std` / `x86_64-unknown-none`, see `06-code-quality.md`). |
| Dependency audit | none | No `cargo audit` on `Cargo.lock`. |
| Checks are **required** before merge | unknown | Branch protection status of `master` is not visible from the repository. `TODO(team)`: screenshot Settings → Branches. |
| Review required before merge | written rule only | `CONTRIBUTING.md` requires one approval from another member; whether GitHub enforces it is unknown (same TODO). |
| Speed | slow | Every run rebuilds the toolchain image and the seL4 kernel from scratch; no cache. |
| Naming | misleading | The job is still named `Root task prints "Hello, World!"` although it checks `round trip OK`. |

### Evidence that checks are not enforced (to confirm)

PR #29 (`feat/11-sel4-ipc-threads`) was merged on 2026-10-23 (`f967f4b`). After that merge, `src/main.rs` no longer prints `Hello, World!`, while the workflow on `master` still ran `tests/hello-world.sh` with its default `EXPECTED='Hello, World!'`. The fix (`EXPECTED='round trip OK'`, commit `a576124`, written the same day) was only merged as PR #30 on 2026-11-19. So, unless the workflow did not run, **`master` had a red boot test for 27 days** and the PR that broke it could be merged. `TODO(team)`: confirm in the Actions history (runs of *Hello World test* on PR #29 and on `master` between 2026-10-23 and 2026-11-19). If confirmed, this is the clearest argument for the branch protection settings below.

## 3. Proposed pipeline

The proposed workflow is **`eip/obj2-architecture/ci/ci.yml`** (workflow name `CI`). It comes with `ci/APPLY.md` (how to apply it), `ci/repo-changes.patch` (small repository changes it depends on) and `ci/Cargo-lints.toml.snippet` (optional extra lints). It replaces `hello-world.yml`; the two docs workflows stay. The summary below matches the files as of 2026-12-16; if they change, the files are the reference.

Triggers: push and PR to `master`, manual. No `paths-ignore`: a `Detect code changes` job decides whether the expensive jobs run, so the workflow always reports a status. A new push to a PR cancels the previous run of that PR; runs on `master` are never cancelled.

| Job (check name) | Runs on | Command | Fails on |
| --- | --- | --- | --- |
| `Detect code changes` | host runner | `git diff --name-only <base> HEAD`; `code=true` if anything outside `docs/` changed or no base is known | — |
| `Rustfmt` | host runner, channel read from `rust-toolchain.toml` | `rustfmt --check --edition 2024 src/main.rs` (follows `mod` declarations; no seL4 tree needed; polibc not checked) | any formatting difference |
| `ShellCheck` | host runner, ShellCheck v0.10.0 downloaded with a SHA-256 check | `shellcheck` on every tracked `*.sh` outside `polibc` | any finding |
| `seL4 build tree` | toolchain container, only if `code=true` | builds the toolchain image (Docker layer cache) and runs `make init-dev` on a cache miss; `seL4/` is stored in the Actions cache, keyed on `Makefile` + `docker/toolchain.dockerfile` | image or kernel build error |
| `Clippy` | toolchain container, only if `code=true` | `cargo clippy --locked --bins -- -D warnings` | any warning, stale `Cargo.lock` |
| `Boot test (QEMU)` | toolchain container with `/dev/kvm`, only if `code=true` | `make build-now && ./tests/hello-world.sh` with `EXPECTED='round trip OK'` (this is also the build check) | compile error, or line not seen within `TIMEOUT` |
| `CI` | host runner, always | checks the results of all jobs: everything `success`, or the gated jobs `skipped` when `code=false` | any other result |

```mermaid
flowchart LR
    T["Push or PR to master"] --> CH["Detect code changes"]
    T --> FMT["Rustfmt"]
    T --> SC["ShellCheck"]
    CH -->|"code=true"| DEPS["seL4 build tree<br/>(cached)"]
    DEPS --> CL["Clippy"]
    DEPS --> BOOT["Boot test (QEMU)"]
    CH --> OK["CI<br/>(single required check)"]
    FMT --> OK
    SC --> OK
    DEPS --> OK
    CL --> OK
    BOOT --> OK
```

Design points:

- The heavy jobs run **inside the toolchain image**, so CI and developers use the same tools (ADR-0004). Docker layers and the `seL4/` tree are cached, which removes today's cost of rebuilding everything on every run after the first one.
- **One required check.** Branch protection requires only `CI`. A job skipped because a job it depends on failed counts as "passed" for a required check, so requiring the individual jobs would let a broken PR through; the `CI` job inspects every result instead.
- **Docs-only PRs** still start the workflow: `Rustfmt` and `ShellCheck` run, the gated jobs are skipped, and `CI` accepts `skipped` only in that case. This solves the "required check never reports" problem of `paths-ignore` (§4).
- **Repository changes needed in the same PR** (`ci/repo-changes.patch`): the toolchain image installs `nightly-2026-04-04` with `--component clippy --target x86_64-unknown-none` (they were missing because of the minimal profile, debt item 15 in `06-code-quality.md`); `make check-cpu` exits 1 on `CPU config is BAD` (today the CI `Check CPU` step can never fail); `tests/hello-world.sh` gets an inline `# shellcheck disable=SC2317` on `cleanup()`, which is only called through `trap`.
- `--bins`, not `--all-targets`: a test harness needs the `test` crate, which `x86_64-unknown-none` does not have (`E0463`, reproduced by the CI author on the pinned toolchain).
- Third-party actions are pinned to commit SHAs.
- The first `Clippy` run on `master` code is also the clippy part of the December baseline (`06-code-quality.md` §3): any finding is fixed in the PR that adds the workflow.
- Still missing after this workflow: `cargo audit`, building polibc (only on `feat/25`), caching the Cargo registry.

## 4. Branch protection to enable on `master`

GitHub → repository **Settings → Branches → Add branch protection rule** (or **Rules → Rulesets → New branch ruleset**), branch name pattern `master`:

| Setting | Value | Why |
| --- | --- | --- |
| Require a pull request before merging | **on** | `CONTRIBUTING.md`: "Do not push development changes directly to `master`". |
| Required approvals | **1** | `CONTRIBUTING.md`: one other team member must approve. |
| Dismiss stale pull request approvals when new commits are pushed | **on** | An approval must cover the code that is merged. |
| Require approval of the most recent reviewable push | **on** | The author cannot approve their own last push. |
| Require conversation resolution before merging | **on** | Review comments must be answered, which also gives us evidence for the review log. |
| Require status checks to pass before merging | **on** | Enforces "master stays buildable". |
| Status checks that are required | **`CI` only** (the aggregating job of `ci.yml`). It appears in the picker after its first run. Remove the old `Root task prints "Hello, World!"`. Do not require the individual jobs (see §3). Change the rule before merging the workflow PR, otherwise `master` is protected by a check that no longer runs. | Every merge is formatted, lint-clean, built and booted. |
| Require branches to be up to date before merging | **on** | Prevents two green PRs from producing a red `master`. |
| Do not allow bypassing the above settings (include administrators) | **on** | Applies the rule to the repository owner too. |
| Allow force pushes / Allow deletions | **off** | Protects history. |

Prerequisite: the repository is private. On a personal account, protected branches and rulesets on private repositories need GitHub Pro (free with the GitHub Student Developer Pack) or a Team organization. `TODO(team)`: check the plan of the account that owns `heurteaux/polaris`.

Warning about path filters: a required check that does not run (because of `paths-ignore`) stays in "Expected — Waiting for status to be reported" and blocks the PR. The current `Hello World test` workflow ignores `docs/**`, so it must not be made a required check: docs-only PRs would be blocked. The proposed `ci.yml` has no `paths-ignore` for this reason (§3).

## 5. Template: "the pipeline stopped a broken change"

Fill one block per case (target: at least one before the end of the year). Copy it into this file or into the review log.

```markdown
### Case N — <short title>

- **Date:** YYYY-MM-DD
- **Pull request:** #<number> — <title> (author: <name>)
- **Failing check:** <workflow / job name> — link to the run: <URL>
- **What broke:** <the exact error line from the log, e.g. clippy lint name, compiler error, "FAIL: "round trip OK" not found within 60s">
- **Why it would have hurt `master`:** <what would have stopped working for the others>
- **Was the merge blocked by branch protection?** yes / no (if no: why not)
- **Fix:** commit <hash> — <one line>
- **Time from failure to green:** <hours/days>
- **Follow-up:** <new rule, new test, ADR, or "none">
- **Evidence:** screenshot of the PR checks box (blocked merge button) + link to the run
```

Candidate already known (to verify, see §2): PR #29 / PR #30, boot test expecting the old output. It is a "the pipeline caught it but did not stop it" case, which is still worth documenting honestly.
