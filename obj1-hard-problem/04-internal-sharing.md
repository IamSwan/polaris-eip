# Objective 1: internal knowledge sharing

- **Date:** 2026-12-16
- **Status:** proposal. No internal presentation has been recorded so far. The ritual should have started in November 2026; it starts in January 2027.

## 1. Ritual

| Item | Rule |
| --- | --- |
| Format | 20 minutes: 10 minutes of talk by one member, 10 minutes of questions and the monthly review of `#veille` ([02](02-research-setup.md#3-rhythm)) |
| Material | Slides or a short Markdown note, stored next to this file (`presentations/YYYY-MM-DD-topic.md`) |
| Slot | First team meeting of the month. TODO(team): fix the weekday and time. |
| Channel | Team Discord voice channel; the note is posted in the text channel afterwards |
| Minimum | One presentation per month, rotating presenter |
| Record | One row in the records table below, filled the same day |

## 2. Presentation record template

```markdown
### YYYY-MM-DD: <topic>

- Presenter:
- Audience (members present):
- Research log entries it builds on: W?, R?
- Takeaways (3 lines max):
- Reused? (link to the issue, ADR or commit that used it, or "not yet")
- Material: presentations/YYYY-MM-DD-topic.md
```

## 3. Records

| Date | Presenter | Topic | Audience | Takeaways | Reused? |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

No records yet. TODO(team): add any past session that can be proven (a Discord message, a calendar invite, slides with a date). Leave the table empty otherwise.

## 4. Suggested calendar, January to May 2027

Six presentations, at least one per month. Topics come from existing work or the log; presenters follow the areas guessed from git (to confirm).

| # | When | Presenter | Topic | Builds on |
| --- | --- | --- | --- | --- |
| 1 | Early January | Swan Sarli | The relibc `Pal` / redox-rt boundary and the hard problem | R7, [01](01-hard-problem-characterization.md) |
| 2 | Late January | Samuel Bleau | seL4 IPC fastpath, badges and reply caps; the A1 versus A2 prototype protocol | W1, W4, W5, [05](05-state-of-the-art.md) |
| 3 | February | Killian Cassard | Moving to seL4 17.0.0 and rust-sel4 6.0.0; release kernel configuration for benchmarks | W2, W3 |
| 4 | March | Colin Heurteaux | Shared-memory data paths: Redox Rings, sDDF, FlexSC | W6, W11, reading queue |
| 5 | April | Samuel or Swan | Results of the first performance loops (objective D) | [../objD-performance/01-axis-and-indicators.md](../objD-performance/01-axis-and-indicators.md) |
| 6 | May | Killian or Colin | `fork` without copy-on-write, or the outcome of community contributions | [01 §3.5](01-hard-problem-characterization.md#35-fork-without-kernel-copy-on-write), [06](06-community-contributions.md) |

TODO(team): confirm presenters and dates.

## 5. Reused from research

Target: at least 3 findings from the watch that changed something concrete in Polaris (code, ADR, issue, protocol).

| # | Finding (log entry) | Where it was reused | Status |
| --- | --- | --- | --- |
| 1 | seL4 17.0.0 fixes an x86 IPC fastpath bug present in 16.0.0 (W2, W3) | Kernel and rust-sel4 upgrade, new ADR superseding ADR-0001 decisions 1–2 | Candidate, not done. TODO(team) |
| 2 | Fastpath conditions and message limits (W4, W5) | Message layout of the syscall protocol: hot calls carry no caps and at most 4 words | Candidate, not done. TODO(team) |
| 3 | Redox Rings and sDDF shared queues (W6, W11) | Data path for bulk `read`/`write` (A3) | Candidate, not done. TODO(team) |
| 4 | Published seL4 IPC numbers (W1) | Provisional baseline and targets in objective D | Used in documents only; counts once a measurement is compared against it |

None is confirmed yet. Earlier reuses already in the repository (R1 → ADR-0001 decision 2, R4 → `src/thread.rs`, R8 → ADR-0001 decision 4) can be listed here if the mentor accepts reconstructed entries. TODO(team): ask.
