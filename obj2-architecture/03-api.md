# Polaris — Interfaces

Polaris is an operating-system project, so it has no HTTP API. The interfaces it exposes on 2026-12-16 are:

1. the **IPC protocol** between the root task and its client (seL4 messages);
2. the **boot interface** of the root task (what it expects from the seL4 kernel);
3. the **developer interface**: Makefile targets and the boot test script;
4. planned, not implemented: the **Redox syscall surface** that relibc/polibc will call.

Each section says whether it is on `master` or only on a branch.

## 1. IPC protocol (temporary PING/OK)

Source: `src/protocol.rs` on `master`; moved unchanged to `crates/ipc-protocol/src/lib.rs` on branch `feat/11-sel4-ipc-tasks`. The module header states it is "temporary … for issue #11, not the syscall compatibility layer". It exists to prove that a request/response over an seL4 endpoint works end to end.

### 1.1 Transport

- seL4 synchronous IPC on one **Endpoint** object created by the root task.
- The client uses `seL4_Call` (send + wait for reply); the server uses `seL4_Recv` then `seL4_Reply`.
- Message metadata travels in `seL4_MessageInfo` (`label`, `length` = number of message registers). Payload travels in message registers (`MR0`…), read from and written to the thread's **IPC buffer**.
- The badge returned by `recv` is ignored (`let (info, _badge) = endpoint.recv(())`). All senders are treated the same.

### 1.2 Messages

| Message | Direction | `label` | `length` | `MR0` | Meaning |
| --- | --- | --- | --- | --- | --- |
| `PING(n)` | client → server | `1` | `1` | `n` (`seL4_Word`) | Request; the server answers with `n + 1`. |
| `OK(n)` | server → client (reply) | `0` | `1` | `n` (`seL4_Word`) | Successful response. |

Functions (all take the caller's IPC buffer explicitly):

```rust
pub fn ping(ipc_buffer: &mut sel4::IpcBuffer, value: sel4::Word) -> sel4::MessageInfo;
pub fn ok(ipc_buffer: &mut sel4::IpcBuffer, value: sel4::Word) -> sel4::MessageInfo;
pub fn read_ping(info: &sel4::MessageInfo, ipc_buffer: &sel4::IpcBuffer) -> Option<sel4::Word>;
pub fn read_ok(info: &sel4::MessageInfo, ipc_buffer: &sel4::IpcBuffer) -> Option<sel4::Word>;
```

`read_*` returns `Some(MR0)` only if both the label **and** `length == 1` match, otherwise `None`.

### 1.3 Example calls

Client side (from `client_main` in `src/main.rs`):

```rust
let request = protocol::ping(ipc_buffer, 41);
let info = endpoint.with(&mut *ipc_buffer).call(request);   // blocks until the reply
match protocol::read_ok(&info, ipc_buffer) {
    Some(42) => sel4::debug_println!("round trip OK"),
    _ => sel4::debug_println!("round trip FAILED: label={}", info.label()),
}
```

Server side (`serve_one` in `src/main.rs`):

```rust
let (info, _badge) = endpoint.recv(());
let value = sel4::with_ipc_buffer(|b| protocol::read_ping(&info, b))
    .expect("server: unexpected request");
sel4::with_ipc_buffer_mut(|b| {
    let response = protocol::ok(b, value + 1);
    sel4::reply(b, response);
});
```

Expected serial output of a successful run:

```text
server: endpoint created: <capability debug print>
client: sending PING(41)
server: received PING(41)
client: received OK(42)
round trip OK
```

### 1.4 Error cases

| Situation | Behaviour today |
| --- | --- |
| Server receives a message whose label is not `1` or whose length is not `1` | `read_ping` returns `None`; the server **panics** with `server: unexpected request`. The client stays blocked in `call`. |
| Client receives a reply with a wrong label, wrong length or a value other than `PING + 1` | Prints `round trip FAILED: label=<label>` and suspends itself. |
| An empty reply (label `0`, length `0`) | Rejected by `read_ok` because of the length check, even though its label equals `OK`'s label `0`. |
| Server never replies / never receives | Client blocks forever; there is no timeout in seL4 IPC. Only the boot test's `TIMEOUT` catches it. |
| Value overflow (`n = Word::MAX`) | `value + 1` overflows; in the debug build this panics. Not reachable with the fixed value `41`. |
| No error code in the protocol | There is no `ERR` message. Any real protocol will need one (the Redox convention is a negative errno, see §4). |

### 1.5 Capability rights

- `master`: the client thread shares the root task's CSpace, so it holds the endpoint capability with all rights (and every other root capability).
- `feat/11-sel4-ipc-tasks`: the client runs in its own CSpace of 4 slots. It receives a minted copy of the endpoint with **write + grant-reply only** (it can `Call` but not `Recv`) at slot `client_slots::ENDPOINT = 1`, and its own TCB at `client_slots::OWN_TCB = 2`. The badge is `0`.

## 2. Root task boot interface

The root task is started by the seL4 kernel with the initial capabilities and a `BootInfo` structure. Entry point: `#[root_task] fn main(bootinfo: &sel4::BootInfoPtr) -> sel4::Result<Never>` (`sel4-root-task`).

What the code relies on:

| Input | Used by | Assumption |
| --- | --- | --- |
| `bootinfo.empty()` | `ObjectAllocator::new` | A contiguous range of free slots in the root CNode. Each allocation takes the next slot, never returned. |
| `bootinfo.untyped_list()` / `bootinfo.untyped()` | `find_largest_kernel_untyped` | At least one non-device Untyped exists; the largest one is big enough for every object the root task creates. Panics with `no non-device untyped available` otherwise. |
| `bootinfo.user_image_frames()` | `IpcBufferFrame::cap` in `thread.rs` | The frames of the root task image are listed in address order starting at `__executable_start`, so the frame cap of a static can be found by page index. |
| `init_thread::slot::CNODE`, `VSPACE`, `NULL` | `thread::spawn`, allocator | Standard initial slots. On `feat/11`, also `ASID_POOL` to assign the child VSpace. |
| Kernel debug printing | `sel4::debug_println!` | Kernel built with `KernelPrinting=ON` (ADR-0001 D1). |

Outputs: lines on the serial console (§1.3); the root task then suspends itself (`sel4::init_thread::suspend_self()`). It never exits.

Boot command (from `make emulate`):

```bash
qemu-system-x86_64 -enable-kvm -cpu Skylake-Client-v4,+pdpe1gb -m 512M \
    -nographic -serial mon:stdio \
    -kernel seL4/kernel32.elf \
    -initrd target/x86_64-unknown-none/debug/polaris-core
```

## 3. Developer interface

### 3.1 Makefile targets

| Target | Inputs | Outputs | Notes |
| --- | --- | --- | --- |
| `download` | network | `seL4/seL4-kernel.tar.gz`, `seL4/seL4-rust.tar.gz` | Skips existing files. |
| `extract` | tarballs | `seL4/seL4-kernel/`, `seL4/seL4-rust/` | Not idempotent: run twice, `mv` moves the new tree *inside* the existing `seL4/seL4-kernel/` and `seL4/seL4-rust/`. Purge first. |
| `python-setup` | network (PyPI) | `seL4/seL4-build-env/` | `setuptools==84.0.0 sel4-deps==0.9.0`. |
| `kernel-build-debug` | kernel sources, venv | `seL4/seL4-kernel-install/`, `seL4/kernel32.elf` | Also runs `rustup target add x86_64-unknown-none`. |
| `init-dev` | — | all of the above | `download extract python-setup kernel-build-debug`. |
| `build-now` | `seL4/seL4-kernel-install` (via `SEL4_PREFIX`) | `target/x86_64-unknown-none/debug/polaris-core` | Always `cargo clean` first. On `feat/25`, also `make polibc`. |
| `polibc` (`feat/25`) | `polibc/` submodule | `polibc/target/x86_64-unknown-linux-gnu/...` | `POLIBC_TARGET` overridable. |
| `emulate` | kernel + root task ELF, `/dev/kvm` | serial output on stdio | `SIM_TARGET` selects the CPU model. |
| `hello-world` | — | — | `init-dev build-now emulate`. |
| `check-cpu` | `/dev/kvm`, `/proc/cpuinfo` | `CPU config is OK` / `CPU config is BAD` | Always exits 0. |
| `purge-download`, `purge-kernel-build`, `purge-kernel-install`, `purge-kernel`, `purge` | — | removes files | `purge` deletes the whole `seL4/`. |
| `all` (default) | — | prints `Refer to the README for usage` | |

### 3.2 Boot test script

`tests/hello-world.sh`

- Environment: `TIMEOUT` (default `60` seconds), `EXPECTED` (default `Hello, World!`).
- Behaviour: fails immediately if `/dev/kvm` is missing; runs `make emulate` in its own session; polls the log once per second; stops early if QEMU exits.
- Output: the whole emulator log between `----- emulator output -----` markers, then `PASS: found "<EXPECTED>"` or `FAIL: "<EXPECTED>" not found within <TIMEOUT>s`.
- Exit code: `0` on pass, `1` on fail.

```bash
EXPECTED='round trip OK' TIMEOUT=60 ./tests/hello-world.sh; echo "exit=$?"
```

## 4. Planned: Redox syscall surface (not implemented)

Nothing in this section exists in code. It describes the interface Polaris will have to provide so that unmodified relibc-based programs run.

The inventory is in two documents on the unmerged branch `docs/redox-syscall-trace-boundary` (Swan Sarli, 2026-10-26 / 2026-11-03):

- `docs/content/redox-platform-boundary.md` — every Redox-specific entry point in relibc and redox-rt: the `Pal` trait (~100 methods: `read/write/openat/close/dup2/pipe2/lseek/fstat`, `mmap/mprotect/munmap/mremap/brk`, `fork/execve/exit/waitpid`, signals, futex), `redox_rt::sys` (`posix_read/posix_write`, `openat`, `dup`, `close`, `fcntl`, `sys_call*`, `this_proc_call*`), `FdTbl`, process startup (`_start` → `relibc_start_v1`, auxv `AT_REDOX_*_FD`).
- `docs/content/redox-syscall-trace.md` — one `write` traced from `relibc` down to the `syscall3` trap, with types and ABI at each layer.

Key fact from the trace: layers 1–4 (`write` → `Pal::write` → `Sys::write` → `redox_rt::sys::posix_write`) do not depend on the trap mechanism. Polaris must replace layer 5 and below: the `SYS_*` numbers, the `syscall3` trap stub (registers `rax/rdi/rsi/rdx`) and the error convention (`Err(e)` encoded as `-errno as usize`, decoded by `Error::demux`). The replacement is the seL4 platform backend tracked as issue #23. Its message format (labels, message-register layout, how buffers larger than the IPC buffer are passed, error encoding) is **not designed yet** and must be recorded in an ADR before implementation. `TODO(team)`: merge the two documents into `master` so this section can link to them there.
