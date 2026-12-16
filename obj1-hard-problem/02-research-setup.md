# Objective 1: technology watch setup

- **Date:** 2026-12-16
- **Status:** proposal. Until now the watch was informal: links shared by hand in the team Discord, and reading done for specific tasks (see the reconstructed entries in [03-research-log.md](03-research-log.md)).

## 1. Sources followed

| Source | What it brings | Why we keep it | Feed |
| --- | --- | --- | --- |
| seL4 releases (https://github.com/seL4/seL4/releases) | Kernel releases, API breaks, security and fastpath fixes | We pin a kernel version. 17.0.0 (2026-10-30) fixes fastpath bugs that affect our 16.0.0. | `https://github.com/seL4/seL4/releases.atom` |
| rust-sel4 releases (https://github.com/seL4/rust-sel4) | Rust bindings, `sel4-root-task`, `sel4-shared-memory`, `sel4-sync`; docs at https://sel4.github.io/rust-sel4/ | Our only binding layer. 6.0.0 (2026-10-30) targets seL4 17.0.0. | `https://github.com/seL4/rust-sel4/releases.atom` |
| seL4 performance page (https://sel4.systems/performance.html) | Published sel4bench IPC and notification numbers per platform | Our baseline until we measure locally | none (check monthly) |
| seL4 docs: IPC tutorial, Microkit (https://docs.sel4.systems/) | Fastpath rules, static-system tooling | Design constraints for the protocol | none |
| seL4 Discourse (https://sel4.discourse.group/) | Design discussions, announcements, people to ask | Main venue for questions (see [06](06-community-contributions.md)) | `https://sel4.discourse.group/latest.rss` |
| relibc upstream (https://gitlab.redox-os.org/redox-os/relibc, MIT) | Changes to `Pal`, redox-rt, tests | polibc is a fork. Upstream moved on after our fork base (polibc head `69cb657f`, 2026-10-17; upstream latest commit 2026-12-15). | `https://gitlab.redox-os.org/redox-os/relibc/-/commits/master?format=atom` |
| Redox news (https://www.redox-os.org/news/) | NLnet reports, This Month in Redox | Ring buffers (2026-10-25) and capability namespaces (2026-03-17) bear directly on our design | `https://www.redox-os.org/news/index.xml` |
| LionsOS (https://github.com/au-ts/lionsos) and sDDF (https://github.com/au-ts/sddf) | A libc on seL4 and shared-memory driver queues | Closest existing work on libc + I/O over seL4 | GitHub "Watch → Releases" (TODO(team): check that they publish releases; otherwise follow commits) |
| Fuchsia fdio and Starnix docs (https://fuchsia.dev/) | POSIX over capability handles; Linux UAPI in user space | Proven model for mapping fds onto IPC handles | none |
| Papers: FlexSC (OSDI 2010), Heiser & Elphinstone, "L4 Microkernels: The Lessons from 20 Years…" (ACM TOCS 34(1), 2016), seL4 whitepaper | Exception-less syscalls; L4 IPC design rationale | Background for the data path and IPC design | none (reading queue; only metadata checked so far) |

## 2. Tools and automation

Goal: new releases and posts reach the team without anyone checking by hand, and every finding ends up in the log.

1. **Discord channel `#veille`** in the team server, read-only for humans, fed automatically.
   - Recommended: **MonitoRSS** (a hosted Discord RSS bot, no code to maintain), subscribed to every feed in the table above.
   - Fallback if the bot is not allowed: a scheduled GitHub Action (daily cron) in a small separate repository that reads the feeds and posts new items to a Discord webhook. TODO(team): pick one and set it up.
2. **GitHub "Watch → Custom → Releases"** on `seL4/seL4`, `seL4/rust-sel4`, `au-ts/lionsos`, `au-ts/sddf`, for each member. This gives e-mail or GitHub notifications as a second channel.
3. **Shared note base = the research log** ([03-research-log.md](03-research-log.md)) in this `eip/` folder. A link posted in Discord counts only once it has a log entry with a conclusion. TODO(team): decide whether the log moves into the repository docs (Docusaurus) once the repository is public.
4. **Discord history.** TODO(team): export the existing links channel (date, author, link) so that past shares can be turned into log entries where a conclusion can still be written honestly.

## 3. Rhythm

- **Each member: 1 hour per week** on their sources (section 4).
- **One log entry per member per fortnight at least**, with a conclusion ("changes X" or "no action because Y"). Four members over the 10 fortnights from January to May give about 40 entries, well above the minimum of 20.
- **Monthly 10-minute review** at the end of the internal presentation slot ([04-internal-sharing.md](04-internal-sharing.md)): skim `#veille`, decide which findings need an issue or an ADR.

## 4. Split per member

Areas are inferred from git history. To confirm by the team.

| Member | Area (to confirm) | Sources owned |
| --- | --- | --- |
| Samuel Bleau | seL4 IPC, threads, tasks | seL4 releases, seL4 performance page, IPC docs, seL4 Discourse |
| Killian Cassard | Toolchain, Docker, CI, redox-rt notes | rust-sel4 releases and docs, Microkit, LionsOS, sDDF |
| Swan Sarli | relibc/polibc integration, syscall boundary | relibc upstream commits, Redox news, Redox Matrix |
| Colin Heurteaux | Docs, workflow, ADRs | Papers, Fuchsia and Genode, log upkeep and ADR follow-up |

## 5. How we demonstrate it

- Screenshot of `#veille` with automated posts. TODO(team)
- Screenshot of the MonitoRSS feed list or of the GitHub Action run history. TODO(team)
- Screenshot of each member's GitHub watch settings. TODO(team)
- The research log itself, with dates, authors and conclusions.
- Findings that led to a decision, traced in the "reused from research" tracker ([04-internal-sharing.md](04-internal-sharing.md#reused-from-research)).
