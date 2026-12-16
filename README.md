# Polaris: EIP Technical Track deliverables (Tech 4, 2026/2027)

Status on 2026-12-16. Complementary objectives chosen: **B (open the project to contributions)** and **D (measure, test and optimize performance)**.
Hard problem: **implementing the Redox syscall layer (relibc `Pal` / redox-rt) on seL4 IPC and capabilities.**

Nothing has been submitted to the mentor yet. Several October/November items are late; each document says so instead of backdating. Items marked `TODO(team)` need input only the team has (review data, screenshots, confirmations, measurements).

## Deliverables due by end of December 2026

| Objective | Item | Due | File | Status |
| --- | --- | --- | --- | --- |
| 1 | Hard problem characterization + success criteria | end Oct | [obj1-hard-problem/01-hard-problem-characterization.md](obj1-hard-problem/01-hard-problem-characterization.md) | Draft, late. Criteria X/N/Y to validate with mentor |
| 1 | Research setup (sources, tools, rhythm, split) | end Oct | [obj1-hard-problem/02-research-setup.md](obj1-hard-problem/02-research-setup.md) | Draft, late. Automation (feeds → Discord) still to set up |
| 1 | Research log (≥ 20 entries, Oct–May) | ongoing | [obj1-hard-problem/03-research-log.md](obj1-hard-problem/03-research-log.md) | 23 entries (9 rebuilt from commits, 14 dated 2026-12-16). Needs spreading over time |
| 1 | Internal sharing ritual + presentation records | from Nov | [obj1-hard-problem/04-internal-sharing.md](obj1-hard-problem/04-internal-sharing.md) | Ritual defined, 0 recorded presentations |
| 1 | State of the art (≥ 3 approaches compared) | end Dec | [obj1-hard-problem/05-state-of-the-art.md](obj1-hard-problem/05-state-of-the-art.md) | Draft, 4 approaches, sources dated |
| 1 | Technical communities (Nov–May) | ongoing | [obj1-hard-problem/06-community-contributions.md](obj1-hard-problem/06-community-contributions.md) | Venues + ideas, 0 contributions yet |
| 2 | Architecture diagram + data diagram + failure points | end Nov | [obj2-architecture/01-architecture.md](obj2-architecture/01-architecture.md) | Draft, late |
| 2 | Decision record (ADR, ≥ 4, one reversed) | ongoing | [obj2-architecture/adr/](obj2-architecture/adr/README.md) | 4 ADRs (written retroactively). ADR-0004 is the reversed decision |
| 2 | README, API and operations docs | end Dec | [02-readme-proposal](obj2-architecture/02-readme-proposal.md), [03-api](obj2-architecture/03-api.md), [04-operations](obj2-architecture/04-operations.md) | Drafts, not yet in the repo |
| 2 | CI pipeline running | end Dec | [obj2-architecture/05-ci-pipeline.md](obj2-architecture/05-ci-pipeline.md), [ci/](obj2-architecture/ci/APPLY.md) | Workflow drafted and audited, not applied: never ran on GitHub |
| 2 | Code quality baseline + debt log | Dec | [obj2-architecture/06-code-quality.md](obj2-architecture/06-code-quality.md) | rustfmt baseline clean; clippy baseline not run yet |
| 2 | Code review history | ongoing | [obj2-architecture/07-code-review-log.md](obj2-architecture/07-code-review-log.md) | 8 merged PRs found; review details need GitHub export |
| D | Axis, indicators, target figure | end Dec | [objD-performance/01-axis-and-indicators.md](objD-performance/01-axis-and-indicators.md) | Draft, targets based on published numbers |

Objective B has nothing due before end of January (license note, contributor docs, 5 newcomer issues).

## Actions the team must take (not documents)

1. Apply the CI workflow: follow [ci/APPLY.md](obj2-architecture/ci/APPLY.md) (copy `ci.yml`, apply `repo-changes.patch`, then set `CI` as the single required check on `master`). Check the GitHub plan first: branch protection on a private repo of a personal account needs GitHub Pro (free with the Student Developer Pack).
2. Run the clippy baseline on the first CI run and fill the table in `06-code-quality.md`.
3. Merge the long-lived doc branches (`docs/22-adr-0001-dev-environment`, `docs/redox-syscall-trace-boundary`) and copy the ADRs into `docs/content/adr/`.
4. Set up the feed automation in `02-research-setup.md` and take the screenshots it lists.
5. Hold the first internal presentation and record it; post the first community contribution.
6. Measure the raw seL4 IPC round trip on a native Linux + KVM machine (the WSL machine lacks `pcid`) to replace the published figures.
7. Export GitHub PR reviews into `07-code-review-log.md`, and the Discord history into the research log (no backdating).
8. Open an issue for the seL4 17.0.0 / rust-sel4 6.0.0 upgrade (17.0.0 fixes an x86 IPC fastpath bug present in our 16.0.0).
