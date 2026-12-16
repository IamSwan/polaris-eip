# ADR-0003: Child programs as separate crates embedded as ELF in the root task

- **Date:** 2026-10-23 (commit `eddcc6f`, "feat: run the IPC client in an isolated task", Samuel Bleau; last updated on the branch on 2026-11-19)
- **Status:** Proposed — implemented on branch `feat/11-sel4-ipc-tasks`, not merged into `master`

> Written retroactively on 2026-12-16 from the branch content and the unmerged ADR-0001 (D4 consequences and open question 6). `TODO(team)`: Samuel to confirm the reasons, and the team to decide whether to merge the branch, at which point the status becomes Accepted.

## Context and problem

On `master` (PR #29), the IPC client is a second thread of the root task (`src/thread.rs`). It shares the root task's CSpace and VSpace, uses a static 16 KiB stack and an IPC buffer frame carved out of the root task image, and can only exist once. That demonstrates IPC but not isolation: the client holds every capability the root task holds. A Redox process needs its own address space and capability space. The question is how the code of a separate program reaches the machine and gets loaded, while the system still boots with QEMU `-kernel` + one `-initrd` (ADR-0001 D4, D5).

## Options considered

1. **Keep threads inside the root task image** (current `master`): add more `spawn()` calls and static stacks.
2. **Build each program as its own crate and embed its ELF in the root task at build time**: `build.rs` runs `cargo build --package ipc-client` into a separate target directory and exports the path as `CLIENT_ELF`; the root task includes it with `include_bytes!`, parses it with the `object` crate and maps its segments into a fresh VSpace (`src/child_vspace.rs`, adapted from rust-sel4's `spawn-task` example).
3. **Pack programs into a CPIO archive passed as the initrd**, with the root task reading the archive at runtime.

## Option chosen

Option 2, as implemented on `feat/11-sel4-ipc-tasks`: crates `crates/ipc-client` and `crates/ipc-protocol` in a Cargo workspace; the client gets its own VSpace, a 4-slot CNode holding only a call-only copy of the endpoint (`write` + `grant_reply` rights) at slot 1 and its own TCB at slot 2 (`ipc_protocol::client_slots`).

## Reason

- Option 1 gives no isolation, which is the whole point of the next step, and cannot scale past one thread without reworking the static stack.
- Option 2 keeps the boot unchanged: still one `-kernel` and one `-initrd`, so the Makefile, the boot test and CI need no change.
- It reuses a maintained upstream example (rust-sel4 `spawn-task`, BSD-2-Clause, attribution kept in the file header) rather than writing an ELF loader from scratch.
- Option 3 needs a CPIO reader in the root task and changes to the QEMU command line; it is only worth it once there are several programs. ADR-0001 open question 6 already names it as the likely successor.
- `TODO(team)`: confirm whether option 3 was actually evaluated or only noted.

## Consequences accepted

- Each embedded program makes the root task image larger and is rebuilt whenever anything under `crates/` changes (`cargo:rerun-if-changed=crates`).
- `build.rs` spawns a nested Cargo build; build errors in the client appear as "building the client task failed" from the root task's build script, which is harder to read.
- The root task needs a heap (`#[root_task(heap_size = 64 * 1024)]`) and a new crates.io dependency (`object 0.38.1`).
- The root task unmaps one page of its own image (`FREE_PAGE_PLACEHOLDER`) to use as a copy window.
- Slot consumption grows with program size (one root CNode slot per ELF page and per translation table), which brings CSpace exhaustion closer because the allocator never frees (see `01-architecture.md` §4.3).
- The branch has been open since 2026-10-23 and diverges from `master` (it deletes `src/thread.rs` and `src/protocol.rs`); the longer it stays open, the more expensive the merge.
