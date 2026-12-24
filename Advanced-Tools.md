# Advanced Tools

Theia ships three observe-and-control tools. All three speak to the **same
control surface** (the supervisor's `gen_server` node) — they differ only in
transport. `tdb` goes local over TIPC; `rtdb` and the GUI go remote over
`com`'s gRPC on `:7700`. See **[[Architecture]]** for the control surface and
**[[Tutorial]]** for bringing the stack up.

| Tool | Where | Transport | Language |
| --- | --- | --- | --- |
| **tdb** | `tools/tdb/` | local probe over TIPC | Python |
| **rtdb** | `tools/rtdb/` | gRPC → `com` → supervisor (`:7700`) | Python |
| **supervisor GUI** | `tools/supervisor-gui/` | gRPC → `com` (`:7700`) | C++ / wxWidgets |

## tdb — the Theia Debug Bridge (adb for Theia)

`tdb` is a `.art`-driven Python debug CLI. All its transport is **probe-backed**
(`system/tools/tdb/tdb.art` via `artheia.gen_server.probe`) — never raw TIPC. It works
two ways, like `adb`: a one-shot command from argv (`tdb ps`), or an interactive
`prompt_toolkit` REPL (bare `tdb`). `-i <n>[,<n>...]` targets a specific
supervisor by TIPC instance (`central=0`, `compute=1`).

Verbs (from `tools/tdb/tdb.py` / `tdb_commands.py`):

| verb | what it does |
| --- | --- |
| `apps [<machine>] [<name>]` | the supervisor **tree** (the GUI's Applications view); with a name, one process's metrics |
| `ps [<machine>] [<name>]` | the flat process list: PID / TID / name / cpu / rss (the GUI's Processes view) |
| `machines` | the cluster's machines: instance, name, role, present, host (answered over `com`, so an `rtdb` verb) |
| `supervisor` | supervisor host facts (`GetSystemInfo`) |
| `info` | host facts + running build (git sha/ts) + start time |
| `trace` | list every node with an active trace and its kinds |
| `trace <node> <KIND> [off]` | add (or remove) one trace kind on a node: `CAST_OUT`, `CAST_IN`, `CALL_OUT`, `CALL_IN`, `STATEM`, `OTHER` |
| `trace off` | stop **all** active traces |
| `trace-config` | show the stored trace config (`GetTraceConfig`) |
| `loglevel [<node> [lvl]]` | show all / one node's log level; with `lvl`, set it live |
| `tracecat` | follow the **trace** firehose (Subscribe to `log[trace]`); `--json` = NDJSON |
| `logcat [<tag-glob>:<lvl> ...]` | follow the **log** firehose (node log lines), filtered adb-style; `--json` = NDJSON |
| `restart <name>` | `RestartChild` |
| `terminate <name>` | `TerminateChild` (stop-and-hold: `no_restart=true`) |
| `wifi …`, `vpn on\|off` | the `nm` service's wifi profiles and VPN policy |
| `get-snapshot <label>` | trigger a `per` Snapshot and decode the `.persnap` into JSON (tdb-only — the per path is TIPC/artheia, no gRPC surface) |
| `clusterid` | this host's TIPC netid (tdb-only) |

```sh
tdb apps
tdb trace sm CAST_OUT
tdb logcat --json
tdb -i 0,1 ps              # run against both supervisors with a per-instance header
```

> `tracecat` follows **traces** (the `Tracer` records from `log[trace]`); `logcat`
> follows **logs** (the nodes' log lines). They are two streams.

## rtdb — Remote Theia Debug Bridge (tdb over gRPC)

`rtdb` is `tdb`'s twin for **remote** operation. It shares the exact command +
render layer (`tools/tdb/tdb_commands`), so `rtdb ps` and `tdb ps` print
identically — only the transport client differs. Instead of local
TIPC it drives **gRPC** to `services/com`'s `SupervisorView`, so an operator
outside the DMZ can observe and control the system over IP.

```
+--------+  gRPC :7700     +---------------+   AF_TIPC      +------------+
|  rtdb  | ──────────────▶ │  services/com │ ─────────────▶ │ supervisor │
| python │                 │  (C++ proxy)  │   localhost    │  (C++)     │
+--------+                 +---------------+                +------------+
```

```sh
rtdb apps                        # live tree against 127.0.0.1:7700
rtdb --target <board-address>:7700 ps   # a remote machine's com
rtdb apps --follow               # poll the tree on an interval
rtdb loglevel sm debug
rtdb trace sm CAST_OUT
rtdb restart p3
```

It exposes the same verbs as `tdb` **minus `get-snapshot`**.
`--target host:port` selects the `com` endpoint (default `127.0.0.1:7700`).

Notes:
- The live tree (`apps --follow`) is a **poll**, not a push — the supervisor's
  event firehose is in-process only, so `com`'s `Subscribe` polls `GetTree` and
  streams each `TreeSnapshot`.
- `tracecat` follows `com`'s `TraceStream` gRPC (default `:7710`); `logcat` follows
  its `LogStream` gRPC (default `:7711`).
- Stubs are generated once with `./tools/rtdb/gen_protos.sh`; re-run after any
  `.proto` change.

## supervisor GUI — the wxWidgets observer

`tools/supervisor-gui/` is a **wxWidgets** desktop application (C++17, built
with CMake) that speaks `com`'s gRPC. It is the operator's live dashboard: it
connects to `services/com` and, by default, runs unconfigured against
`127.0.0.1:7700`. The `SupervisorView` stream is on `:7700`; the trace stream
(`com`'s `TraceForwarder`) is on `:7710`.

It is a machines list beside a tabbed notebook (`src/panels/`):

| panel | shows |
| --- | --- |
| `machines_panel` | the left-hand list: per-machine endpoints (from `machines.json`) |
| `system_panel` | tab **System**: supervisor host facts |
| `load_charts_panel` | tab **Load Charts**: CPU and memory per FC |
| `applications_panel` | tab **Applications**: the live supervisor tree, with the control actions on its right-click menu |
| `processes_panel` | tab **Processes**: the flat process list |
| `etcd_panel` + `persistency_panel` | tab **Table Viewer**: `per`'s config store, read over `com`'s `PerView` gRPC (not a direct etcd client) |
| `trace_panel` | tab **Trace**: the live trace stream (decoded via the trace-decoder lib) |
| `health_panel`, `diag_panel`, `log_panel` | tab **Diagnostic**: a rig health card, a UDS request form, the log stream |

Build it standalone with CMake (it needs `wxWidgets core/base/aui`, `grpc++`,
`protobuf`, and the vendored `nlohmann/json`):

```sh
cd tools/supervisor-gui && cmake -S . -B build && cmake --build build -j
```

Because all three tools talk to `com` (or the supervisor directly), they are
interchangeable for observation; reach for `tdb` locally, `rtdb` for scripted
remote control, and the GUI for live operator visibility.

## theia tap — record and replay interfaces and streams

`theia tap` (`tools/tap/tap.py`) records any senderReceiver interface (a process
group on TIPC) and any RDS stream into one directory, and plays that directory
back on the same names, with one clock for both. A recording of a run becomes
the input of a component test: replay it into a stack that has no live producer
of those names.

The RDS half is a small C++ program. Build it once, in the framework checkout:

```sh
bazel build //tools/tap:tap_rds
```

```sh
# record two interfaces and two camera streams for 60 s
theia tap record ~/rec/run1 --tipc PilotStateFeed,SteerCmdFeed \
    --rds /Cam_left/frames,/Cam_right/frames --seconds 60
theia tap info   ~/rec/run1
# replay at twice the speed, one interface only
theia tap replay ~/rec/run1 --speed 2 --only PilotStateFeed
```

- **Names.** `--tipc` takes an interface (`PilotStateFeed`), a message
  (`PilotState`) or the wire type (`system_pilot_PilotState`). When two packages
  declare an interface of one name, give `<package>.<Interface>`. An interface
  with two data elements is two groups and two files. Names resolve against the
  `system/` tree of `$THEIA_WORKSPACE` (or `--ws DIR`) and the framework's.
  `--rds` takes stream names, `/<Writer>/<stream>` (see [[rds|AUTOSAR-rds]]).
- **record** runs until Ctrl-C or `--seconds`. It joins each group as a member
  and keeps trying for `--join-timeout` seconds (120 by default); a group it
  never joined is named under `not_joined` in the summary it prints at the end.
- **The directory.** `meta.yaml` (what was recorded; also the host's name and
  the workspace's path); one `<wire_type>.jsonl` per group, one line per message:
  `{"rx_wall_ns", "tx_ns", "msg": {the decoded fields, enums by name}, "pb": "<the wire bytes, base64>"}`;
  for the streams `streams.txt` (lines of `<file> <stream>`) and one
  `<Writer>_<stream>.bin` each, the raw chunks, each after a 16-byte header
  (`uint64 rx_wall_ns`, `uint32 bytes`, `uint32 0`). Recording again into the
  same directory appends.
- **replay** sends every message to its group and every chunk to its stream at
  start + (its `rx_wall_ns` − the first one) / `--speed`. The start is
  `--start-delay-ms` from now (1000 by default), so that readers connect first.
  A message goes out as its recorded bytes (`pb`); a line that has only `msg`
  is encoded from it, so a hand-written `.jsonl` is a synthetic input. Time
  stamps inside messages and chunks are the recorded ones. Nothing else may
  publish the replayed names meanwhile. `--only` picks names (an interface, a
  message, a wire type, or a `/stream`).
- **info** prints, per interface, the messages and the seconds they span, and
  per stream the chunks, bytes and seconds.
- **`--instance N`** (record and replay; default `$THEIA_PG_SUPERVISOR_INSTANCE`,
  else 0) is the stack whose supervisor has the groups, and whose streams are
  meant ("Several stacks on one host" in `contrib/skills/theia/SKILL.md`).

The interfaces need a running supervisor (it allocates the groups); the streams
need a running RouDi.
