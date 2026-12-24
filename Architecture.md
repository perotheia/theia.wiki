# Architecture

Theia is **Functional Clusters on a C++ actor runtime, supervised by a
fork/exec orchestrator**. This page covers the three layers: the runtime, the
supervisor, and the FC catalog. For the conceptual AUTOSAR mapping see
**[[Manifest-Structure-and-ARA-Requirements]]**; for how the `.art` model
becomes running software see
**[[Deployment-Manifest-Generation-and-Serialization]]**.

## The Theia C++ runtime

`platform/runtime/include/` is an OTP-faithful actor runtime. There is **one
thread per node**. The `.art` node shape picks one of three base classes:

| Base class | Shape | Callbacks |
| --- | --- | --- |
| **`GenServer`** | sync-first mailbox actor | `handle_call` (request → reply), `handle_cast` (fire-and-forget), `handle_info` (internal signal: a timer tick, a note the node posts to itself) |
| **`GenStateM`** | finite state machine (Erlang `gen_statem` shape) | per-state event handlers + timeouts |
| **`GenRunnable`** | free worker thread | `do_start` / `do_loop` / `do_stop` |

`handle_info` is local only and its default is a no-op. A frame from the wire that
no handler claims never reaches it: `TipcMux` logs it as **CRITICAL** and drops it —
an unrouted frame means the netgraph drifted from the wire, which is treated as a bug.

### Transport and codecs

- **TIPC** is the transport. `TipcMux` is the per-process listener; it carries
  **nanopb** wire bytes (not full libprotobuf — that is confined to the gRPC
  edge in `com`).
- **`RemoteRef` / `NodeRef`** do correlated request/reply over TIPC.
- **`RemoteCodec`** hashes a stable 16-bit `service_id` per message type, so the
  receiver can route a frame to the right handler.
- **`Tracer`** emits `[header][proto-wire]` records when a node is selectively
  enabled, feeding the `log[trace]` hub (see the catalog below).

Generated code (`lib/`, `main/`, `BUILD`) is never hand-edited; the app-owned,
write-once files are `impl/<Node>_handlers.cc` (handler bodies) and
`impl/<Node>_state.hh` (the node's state struct). To change generated output you
change the `.art` and re-run `gen-fc`.

## The supervisor

`platform/supervisor/` is a fork/exec orchestrator — one OS process per FC
binary (and per vendor app) — that owns Function-Group state. It is Theia's
realization of AUTOSAR **Execution Management** (there is no separate `exec`
process).

- **OTP-style lifecycle**: forks and execs each child, supervises it, and reaps
  it; `theia stop` sends the supervisor a SIGTERM, on which it stops its children
  one after another and exits.
- **Control surface**: exposed as a `gen_server` node on the standard Theia
  transport (nanopb). Each operation is its own typed call, with no common request
  envelope. Operations include `StartChild`, `RestartChild`, `TerminateChild`,
  `Reload`, `ListFragments`, `ConfigureTrace`, and `ConfigureLogLevel`. The supervisor starts
  only what the board's own files declare: `StartChild` takes a child's name and
  refuses one that is not declared; no command is taken from a message.
- **The tree is made of files**: the base tree is `executor.json`; beside it, each file
  `/usr/lib/theia/tree.d/NAME.json` is one group of workers, called like the file (a plugin).
  The supervisor reads the folder when it starts and at `Reload`: a new file starts its group,
  a changed one is stopped and started anew, one that is gone is stopped and leaves the tree.
  A file that clashes with the base tree or with an earlier file is refused alone, and
  `ListFragments` (`theia-tree list`) says why. Only root may write the folder.
- **Heartbeat watchdog**: each reporting node beats the supervisor; a missed
  beat marks the child degraded / for restart.

External tools never speak TIPC to the supervisor directly. The **`com` FC**
bridges Theia ↔ gRPC, so operator tools (`rtdb`, the supervisor GUI, `rf-theia`)
reach the control surface over an IP connection on **`:7700`**. See
**[[Advanced-Tools]]**.

## The Functional Cluster catalog

The platform's Functional Clusters are the members of `cluster Services` in
`system/services/cluster.art`. Sixteen ship a daemon.
Two AUTOSAR names have none: `exec` is realized by the supervisor, and `core` is a
placeholder.

| short | Functional Cluster | Role in Theia | Daemon? |
| --- | --- | --- | --- |
| `com` | Communication Management | the gRPC bridge (supervisor ↔ external tools); a two-codec proxy (nanopb on the Theia side, libprotobuf/gRPC on the wire) | ✅ |
| `crypto` | Cryptography | a broker node in front of the crypto providers (OpenSSL today); callers name key slots and never see key material | ✅ |
| `diag` | Diagnostics | the tester-facing gateway: DoIP over TCP, UDS requests routed to the FCs over TIPC | ✅ |
| `fw` | Firewall | generates and applies an nftables ruleset for the IP boundary | ✅ |
| `idsm` | Intrusion Detection System Manager | manages an eBPF detector and feeds its events into the trace firehose | ✅ |
| `log` | Log & Trace | logs go **direct to the sink**; `log[trace]` is a logcat-style ring-buffer **trace hub** that observers `Subscribe` to over TIPC | ✅ |
| `nm` | Network Management | a network-readiness state machine over Linux networking, reported to `sm` | ✅ |
| `osi` | OS Interface | cgroup v2 CPU and memory limits per FC, and their accounting | ✅ |
| `per` | Persistency | the config gatekeeper & sole etcd client (etcd at `127.0.0.1:2379`); stores per-node `config <Msg>` as digest-versioned proto bytes (NOT params — see [[Configuration-and-Migration]]) | ✅ |
| `phm` | Platform Health Management | a fault state machine per entity over the supervisor's signals; escalates to `sm` | ✅ |
| `rds` | Raw Data Stream | the iceoryx broker (`iox-roudi`) and a status node | ✅ |
| `sm` | State Management | a `GenStateM` FSM | ✅ |
| `tsync` | Time Synchronization | selects the best registered time source and distributes time with linuxptp | ✅ |
| `ucm` | Update & Config Management | the on-device update agent: release directories, health-gated rollback | ✅ |
| `shwa` | Safe Hardware Accelerator | hardware telemetry and the platform power mode | ✅ |
| `vucm` | Vehicle Update & Config Management | the on-device campaign orchestrator that drives `ucm` | ✅ |
| `exec` | Execution Management | **realized BY the supervisor**, not a separate process | ⛔ |
| `core` | Core | placeholder, no process | ⛔ |

Each FC's spec is `system/services/<fc>/{package,component}.art`; its C++ is
`services/<fc>/{lib,main,impl}/` (generated + hand-owned). The daemons build
independently of any rig, e.g.:

```sh
bazel build --config=linux //services/com/main:com //services/sm/main:sm \
  //services/log/main:log //services/per/main:per //services/ucm/main:ucm \
  //services/shwa/main:shwa
```
