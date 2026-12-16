# Polaris — Code review log

## 1. Review rules in place

From `CONTRIBUTING.md` and `.github/pull_request_template.md` (merged in PR #13 on 2026-09-29):

- One branch per change, named `<type>/<issue-number>-<short-description>` (`feat`, `fix`, `docs`, `refactor`, `chore`).
- Every change goes through a pull request against `master`; no direct pushes.
- Every pull request must be **approved by at least one other team member**; the author does not approve their own PR. Reviewers check correctness, scope, and the verification the author performed.
- The PR template asks for: summary, related issue (`Closes #`), list of changes, **verification commands actually run**, a checklist (focused, issue linked, checks run, unverified parts stated, `master` stays buildable, docs updated), and reviewer notes.
- `master` must stay buildable; a PR known to break the build is not merged.

Whether GitHub **enforces** the approval rule (branch protection) is unknown; see `05-ci-pipeline.md` §4.

## 2. Merged pull requests found in git

Source: merge commits and squash-merge titles on `origin/master` (`git log --first-parent origin/master`). The repository is private, so review data (reviewers, comments, requested changes) is not visible from git. Columns marked `TODO(team)` must be filled from GitHub.

For squash merges, git records the PR author but not who clicked "merge". For merge commits, the commit author is the person who merged.

| PR | Title | Branch | Author (from commits) | Merge date | Merged by | Reviewer(s) | Review comments | Changes requested? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #1 (`TODO(team)`: confirm this is a PR and not the issue number) | Update issue templates | `heurteaux/issue-templates` | Colin Heurteaux | 2026-09-29 (squash `4089a4a`) | `TODO(team)` | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #13 | docs: define development workflow (#2) | `TODO(team)` | Colin Heurteaux | 2026-09-29 (squash `8d97815`) | `TODO(team)` | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #14 | Update master branch name in README | `TODO(team)` | Colin Heurteaux | 2026-09-29 (squash `24a6f6f`) | `TODO(team)` | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #15 | Add Docusaurus documentation and GitHub Pages (#3) | probably `docs/3-docusaurus-github-pages` (remote branch with the same commits) | Colin Heurteaux | 2026-09-29 (squash `b63ca0c`) | `TODO(team)` | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #16 | Move Docusaurus site into docs | probably `refactor/3-docusaurus-under-docs` | Colin Heurteaux | 2026-09-29 (squash `db6649b`) | `TODO(team)` | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #20 | Add/dev env | `add/dev-env` | Water_s0urce / Watersrc-stack | 2026-09-30 (squash `9849070`) | `TODO(team)` | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #27 | Merge `heurteaux/add/dev-env` (Dockerfiles, CI boot test) | `add/dev-env` | Watersrc-stack | 2026-10-20 (merge `e14029f`) | Water_s0urce | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #29 | Merge `heurteaux/feat/11-sel4-ipc-threads` (endpoint, client thread, PING/OK) | `feat/11-sel4-ipc-threads` | Samuel Bleau | 2026-10-23 (merge `f967f4b`) | Samuel Bleau | `TODO(team)` | `TODO(team)` | `TODO(team)` |
| #30 | Merge `heurteaux/fix/11-ci-expected-output` (CI expects `round trip OK`) | `fix/11-ci-expected-output` | Samuel Bleau | 2026-11-19 (merge `6939f66`) | Samuel Bleau | `TODO(team)` | `TODO(team)` | `TODO(team)` |

Observations from git alone:

- PRs #27, #29 and #30 were merged by their own author. This is allowed by `CONTRIBUTING.md` only if another member approved first; the approvals must be shown from GitHub.
- PR #30 is a one-line fix written on 2026-10-23 (`a576124`) but merged 27 days later, on 2026-11-19. `TODO(team)`: explain the delay (waiting for review?). If the delay was a review bottleneck, say so: it is a finding about the process.
- PR #20 and PR #27 came from the same branch `add/dev-env`, which was reused after its first squash merge.
- Swan Sarli has no merged PR yet: the work is on `docs/redox-syscall-trace-boundary` and `feat/25-polibc-main-build`, both unmerged.

### How to fill the `TODO(team)` columns

With the GitHub CLI, authenticated as a member of the repository:

```bash
gh pr list --repo heurteaux/polaris --state merged --limit 100 \
  --json number,title,headRefName,author,mergedBy,mergedAt,reviewDecision

# per PR: reviews (state APPROVED / CHANGES_REQUESTED / COMMENTED) and inline comments
gh api repos/heurteaux/polaris/pulls/29/reviews --jq '.[] | [.user.login, .state, .submitted_at] | @tsv'
gh api repos/heurteaux/polaris/pulls/29/comments --jq 'length'
gh pr view 29 --repo heurteaux/polaris --comments
```

Also list the PRs that are still open (`gh pr list --state open`): branches such as `feat/11-sel4-ipc-tasks` may already have a PR under review.

## 3. Target and progress

Target for the year: **15 reviewed PRs**, spread across all four members (as author and as reviewer), with **at least 3 documented cases where the review changed the code**.

| Indicator | Target | Count on 2026-12-16 | Source |
| --- | --- | --- | --- |
| Merged PRs | — | 8 (#13, #14, #15, #16, #20, #27, #29, #30), 9 if #1 is a PR | git |
| Merged PRs with at least one approving review from another member | 15 | `TODO(team)` | GitHub |
| PRs authored, per member | spread | Colin 4 (+#1?), Killian 2, Samuel 2, Swan 0 | git (`TODO(team)`: confirm identities) |
| Reviews given, per member | spread | `TODO(team)` | GitHub |
| Cases where review changed the code | 3 | `TODO(team)` | GitHub |

Candidates to reach the target before the end of the year (each one is a natural, reviewable PR): `feat/11-sel4-ipc-tasks`, `feat/25-polibc-main-build`, `docs/22-adr-0001-dev-environment`, `docs/redox-syscall-trace-boundary`, the new CI workflow (`eip/obj2-architecture/ci/ci.yml`), the README replacement (`02-readme-proposal.md`) and the ADRs of this folder. Assign each one a reviewer who is not the author and who has not reviewed much yet.

## 4. Template for a "review changed the code" case

```markdown
### Review case N — PR #<number>: <title>

- **Author / reviewer:** <name> / <name>
- **Date of the review:** YYYY-MM-DD
- **What the reviewer pointed out:** <quote or link to the comment>
- **Category:** bug / safety (unsafe, capabilities) / design / readability / tests / docs
- **What changed in response:** commit <hash> — <one line>
- **What would have happened without the review:** <concrete consequence>
- **Evidence:** link to the review comment and to the fixing commit
```
