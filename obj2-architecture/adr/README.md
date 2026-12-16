# Architecture Decision Records

An Architecture Decision Record (ADR) captures one technical decision, the options that were weighed, why one was chosen, and what the team accepted as a consequence. ADRs let a newcomer, a reviewer or our future selves understand why the code looks the way it does without re-opening the debate.

## Rules

1. **One ADR per decision.** If a document needs "and" in its title, it is probably two decisions. ADR-0001 is the one exception: it groups the five decisions that together form the initial development environment, and each sub-decision keeps its own options and reasons.
2. **Write it when the decision is made**, in the same pull request as the change it explains, so the reviewer reviews both.
3. **Never edit an accepted ADR to change its decision.** Write a new ADR, set its status to `Accepted`, and set the old one to `Superseded by ADR-XXXX`. Typos and broken links may be fixed in place.
4. **At least two options genuinely considered.** "Do nothing" counts only if it was a real candidate.
5. **Consequences include the bad ones.** An ADR that lists only benefits is a sales pitch.
6. **Numbering** is sequential and never reused: `NNNN-short-title.md`.

## Status values

`Proposed` (under review in a PR) → `Accepted` → optionally `Deprecated` (no longer relevant) or `Superseded by ADR-XXXX`.

## Format

Every ADR uses exactly these sections:

```markdown
# ADR-NNNN: Title

- **Date:** YYYY-MM-DD (date the decision was made)
- **Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXXX

## Context and problem
## Options considered
## Option chosen
## Reason
## Consequences accepted
```

## Note on the existing records

The decisions below were made between September and November 2026, before the team adopted this format. They were written **retroactively on 2026-12-16** from the commit history, the unmerged branch `docs/22-adr-0001-dev-environment`, and comments in the code. The decision date of each ADR is the date of the commit that introduced it. Where the reasoning could not be proven from the repository, the text says `TODO(team)` and must be confirmed by the people who made the decision. From now on, ADRs are written at decision time.

## Index

| ADR | Title | Decision date | Status |
| --- | --- | --- | --- |
| [0001](0001-initial-sel4-rust-environment.md) | Initial seL4/Rust development environment | 2026-09-28 → 2026-10-23 (recorded 2026-11-13) | Accepted |
| [0002](0002-polibc-relibc-fork-submodule.md) | relibc fork `polibc` as a git submodule | 2026-10-17 | Accepted |
| [0003](0003-child-programs-as-embedded-elf.md) | Child programs as separate crates embedded as ELF | 2026-10-23 | Proposed (branch not merged) |
| [0004](0004-docker-toolchain-and-dropped-pinning.md) | Docker Alpine toolchain, package pinning dropped | 2026-10-18 | Accepted |
