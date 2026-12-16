# Objective 1: community contributions

- **Date:** 2026-12-16
- **Status:** no contribution made yet. Register empty.

## 1. Target

- **2 communities**: seL4 and Redox (rust-osdev as a third if useful).
- **5 contributions** in total by May 2027: questions with context, answers, issues, merge requests, documentation fixes.
- **1 external**: TODO(team): confirm what the EIP grid means by "external" (a contribution merged in an upstream project, or a talk or post outside the school). Our reading: at least one contribution accepted upstream.

The Polaris repository is private, so contributions cannot link to our code yet. This ties in with complementary objective B (open source). Until the repository is public, posts must carry enough context to stand on their own.

## 2. Venues

| Community | Venue | URL | Status |
| --- | --- | --- | --- |
| seL4 | Discourse forum | https://sel4.discourse.group/ | Live |
| seL4 | Mattermost | https://mattermost.trustworthy.systems/sel4-external/ | Not confirmed |
| seL4 | GitHub issues and PRs (seL4, rust-sel4, docs) | https://github.com/seL4 | Live |
| Redox | Matrix `#redox-join:matrix.org` (entry point to the other rooms) | https://www.redox-os.org/community/ | Live |
| Redox | GitLab (relibc issues and merge requests) | https://gitlab.redox-os.org/redox-os/relibc | Live |
| Rust OS dev | rust-osdev Zulip | https://rust-osdev.zulipchat.com/ | Live |
| General OS dev | r/osdev, forum.osdev.org | https://www.reddit.com/r/osdev/, https://forum.osdev.org/ | forum.osdev.org not confirmed |

## 3. Register

| # | Date | Community / venue | Link | Context (why, which Polaris work) | Outcome |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

TODO(team): fill one row per contribution, on the day it is posted. Add the outcome (answered, merged, closed, no reply) when known.

## 4. First contribution ideas

Each idea comes from existing Polaris work. Before posting, search the venue to avoid duplicates.

1. **seL4 Discourse: mapping fd-style handles onto badged endpoints.** Question with context: we port relibc (Redox) to seL4 on a dynamic root-task system; we consider one badged endpoint capability per open file description (A2 in [05](05-state-of-the-art.md)). Ask about CSpace sizing per process, the cost of minting and transferring caps off the fastpath on `open`/`dup`, and how others handle `fork`. Owner suggestion: Samuel.
2. **rust-sel4: IPC buffer on `x86_64-unknown-none` without TLS.** Our `src/thread.rs` documents that secondary threads must pass their IPC buffer explicitly (`cap.with(ipc_buffer)`). If the rust-sel4 docs (https://sel4.github.io/rust-sel4/) do not say this, propose a short documentation PR or open an issue. TODO(team): check the current docs first. Owner suggestion: Samuel or Killian.
3. **relibc GitLab: build on non-Debian hosts.** polibc's Makefile defaults to `x86_64-linux-gnu-*` tool names, absent on Alpine; we override them (`CC=gcc LD=ld …`, commit `17afa89`). If upstream still has the same defaults, open an issue or a small merge request documenting or allowing the override. Owner suggestion: Swan.
4. **Redox Matrix: stability of the redox-rt boundary for another kernel.** Ask which parts of `Pal` and redox-rt upstream considers stable enough for a non-Redox backend, and whether the 2026 capability namespace work (W7 in the log) changes `openat` path resolution. Owner suggestion: Swan.
5. **rust-osdev Zulip or seL4 Discourse: share the relibc → seL4 boundary inventory.** Post a summary of the `write` trace and the boundary inventory (R7) and ask for feedback on the A1/A2/A3 comparison. Needs the document published somewhere public (objective B). Owner suggestion: Colin.

## 5. How we demonstrate it

The register, with public links. Screenshots only for venues without permanent links (Matrix, Mattermost). TODO(team)
