# rds — Raw Data Stream

← back to **[[AUTOSAR]]**

## What ARA defines

`ara::rds` is the platform's **zero-copy bulk data plane** — a binary stream API
for large, high-rate payloads (camera frames, lidar/radar point clouds) that would
be wasteful to push through the normal serialized service communication. It's the
"don't copy the 8 MB frame" path.

## Our adaptation

Theia runs **two planes**, and rds is the second one:

| | Theia TIPC (control) | RDS / iceoryx (data) |
| --- | --- | --- |
| carries | casts/calls, the firehose, "frame N ready" | the bulk payload itself |
| size | small messages | 8 MB camera frames, etc. |
| copies? | yes (encode→kernel→decode) — fine for small | **none** — written once to shared memory, every reader gets a pointer |

- `services/rds` is the `ara::rds` library; **RouDi** (the iceoryx daemon) runs as
  a supervised child (via the `.art` `node prebuilt` primitive for 3rd-party
  binaries). `requires_rds` is a gen-fc codegen flag.
- The control plane only ever casts a small **`RdsFrameReady`** ("frame N is in
  shared memory") notification over TIPC; the consumer pulls the frame from
  iceoryx by pointer — never over TIPC.
- The GPU DMA-BUF path is defined but **Orin-deferred** (iceoryx is a heavy dep,
  gated to the boards that need it).

We keep ARA's "separate bulk plane, zero-copy" intent and realize it with iceoryx +
a TIPC ready-notification, which cleanly separates "the frame is ready" (our
control plane) from "here is the frame" (shared memory) — practical and Orin-gated.

## Using it

### What a node declares

```scala
node atomic Camera {
    tipc type=0xD0010002 instance=0
    requires_rds
    rds {
        stream frames { role=writer chunk_size=1048576 history=4 }
    }
}

node atomic Pilot {
    tipc type=0xD0010003 instance=0
    requires_rds
    rds {
        stream left  { role=reader from=cam_left.frames  chunk_size=1048576 history=4 }
        stream right { role=reader from=cam_right.frames chunk_size=1048576 history=4 }
    }
}

composition Cameras {
    prototype Camera cam_left
    prototype Camera cam_right
}
composition PilotApp { prototype Pilot pilot }
```

The grammar of the block is in the artheia wiki's
[Grammar](https://github.com/perotheia/artheia/wiki/Grammar) page. What the
words do:

- **`requires_rds`.** `artheia gen-fc` adds `//services/rds/transport:rds` to
  the process's `lib`, `main` and `impl` targets, and `main` calls
  `ara::rds::Runtime::Init()` once, with the composition's name in lower case,
  before a node opens a stream. A node with an `rds` block and no
  `requires_rds` gets a warning from `artheia parse`: its process would abort
  at the first stream it opens.
- **A stream belongs to its writer.** Its name is `/<Writer>/<stream>`, where
  `<Writer>` is the writer's *prototype* name, first letter upper case and the
  rest lower case: prototype `cam_left` and stream `frames` give
  `/Cam_left/frames`. Two prototypes of one writer node are two streams. For
  iceoryx that is service `Cam_left`, instance `frames`, event `frame`.
- **A reader names its writer** with `from=<writer prototype>[.<stream>]`.
  Leave `.<stream>` out when the writer's stream has the reader's stream name.
  `from=` on a writer is a parse error. A reader without `from=` opens
  `/<Reader>/<stream>`, which no writer publishes.
- **`history`** is how many chunks the writer keeps for readers that join late,
  and the length of a reader's queue (4 when it is 0 or left out).
- **`chunk_size`** is stored in the stream's `StreamSpec` (`max_chunk`). The
  iceoryx transport does not read it: what the broker's pools must hold is the
  size a writer passes to `Loan()`.

### The handles in C++

For each stream a `requires_rds` node has two generated members:
`make_<stream>_writer()` or `make_<stream>_reader()`, and `<stream>_spec()`.
They use the node's runtime name (`node_name()`: `main` sets it to the prototype
name), so each prototype of a writer opens its own stream. The write-once
`impl/<Node>_state.hh` starts with the include and, as a comment, the handle to
keep per stream.

```cpp
// writer, in init():
s.frames = std::make_unique<::ara::rds::StreamWriter>(make_frames_writer());
if (s.frames->Connect() != ::ara::rds::RdsError::OK) { /* no broker */ }

// writer, per frame: the chunk is pool memory, fill it in place
auto loaned = s.frames->Loan(sizeof(::ara::rds::FrameDescriptor) + payload_bytes);
if (loaned.ok()) {
    ::ara::rds::Chunk c = loaned.value;
    // ... write the FrameDescriptor and the payload at c.data ...
    s.frames->Publish(std::move(c));
}

// reader: take until there is nothing, release each chunk
for (;;) {
    auto taken = s.left->Take();
    if (!taken.ok()) break;                  // NO_DATA
    ::ara::rds::Chunk c = taken.value;       // c.data, c.size: the writer's memory
    // ... read ...
    s.left->Release(std::move(c));
}
```

A reader need not poll. `StreamReader::OnData(cb)`, called after `Connect()`,
runs `cb` each time chunks arrive, on one iceoryx listener thread that all
readers of the process share. Keep `cb` short: post an info to the node and
`Take()` there. The comment at `OnData` in
`services/rds/include/ara/rds/stream.h` shows how to post once per burst.

`lib/RdsStreams.hh` also has free functions of the same names, in namespace
`rds_streams`. Their stream names are fixed when the code is generated, one per
stream name; they remain for code that already calls them. Use the members.

A complete pair is in the framework: the model in `system/services/rdsdemo/`
(one writer node prototyped twice, one reader of both) and the handlers in
`services/rds/demo/`. `services/rds/test/rds_roundtrip` is the smallest check
of a host: with a broker up it prints `rds-roundtrip: OK` and both pointers,
without one `rds-roundtrip: SKIP`.

```sh
bazel build //services/rds/demo/... //services/rds/test:rds_roundtrip
bazel-bin/services/rds/test/rds_roundtrip
```

### The broker and its pools

RouDi is not a system service here. It is the `roudi` node of the `rds` FC (a
`node prebuilt` with `path = "/usr/bin/iox-roudi"`): the `rds` process starts
`iox-roudi`, passes its output to the node's log and stops it with SIGTERM. In
a `--with-services` workspace it therefore runs as the user who ran
`theia start`.

Its arguments default to `-c /etc/iceoryx/roudi_config.toml`. To give it
another pool configuration, keep the file in your workspace and override the
`args` param for the machine, in `deploy/config/<machine>/rds.json`:

```json
{"nodes": {"roudi": {"args": "-c ${THEIA_WORKSPACE}/deploy/iceoryx/roudi_config.toml"}}}
```

`theia install <target>` merges that file into the staged `config/rds.json` and
replaces `${THEIA_WORKSPACE}` by the workspace's path. The pool file is
iceoryx's own TOML:

```toml
[general]
version = 1

[[segment]]

[[segment.mempool]]
size = 1024          # payload bytes of one chunk
count = 5000         # chunks of that size

[[segment.mempool]]
size = 1049600       # a 1 MiB frame and its descriptor
count = 64
```

`Loan(size)` returns `LOAN_FAILED` when no chunk of that size is free or no
pool has chunks that large, so the pools follow from what the writers loan and
how many chunks are in flight.

RouDi is one per host, and every stack on the host attaches to it. Where a
broker already runs (another stack's, or one started by hand), switch this
stack's off:

```json
{"nodes": {"roudi": {"enabled": false}}}
```

The node then starts nothing and says so in its log. `theia call RdsCtl
GetStatus --data '{}'` answers `roudi_up` from a real probe of the broker,
whoever started it; `n_streams` is not counted yet and is always 0.

A stack started with `theia start --instance N` (N not 0) registers with the
shared broker as `<process>@N` and opens every stream under the iceoryx service
`<Writer>@N`, so two stacks of the same composition do not see each other's
streams. The names in `.art`, in code and in `theia tap` stay the same.

iceoryx limits a runtime name and each of service, instance and event to 100
characters.

### Measuring the latency

`rds_latency_bench` measures the RDS path alone. N writer threads publish one
frame each at the same instant; one reader in another process takes all N. It
needs a running broker with pools for the frame size, and prints one JSON line
of percentiles in microseconds: `loan`, `fill`, `publish`, `deliver` (publish
to take), `w_spread`, `r_spread` and `total` (frame start to last take).

```sh
bazel build -c opt //services/rds/test:rds_latency_bench
bazel-bin/services/rds/test/rds_latency_bench --writers 8 --bytes 1048576 --poll-ms 2 --frames 200
```

`--poll-ms 0` spins, `--wake 1` uses `OnData` and no poll, `--period-ms` is the
frame period, `--fill none` skips the copy into the chunk, `--prefix` names the
streams (`/<prefix>/s0` ...).

On a running stack, set `THEIA_RDS_TRACE=<dir>` in the environment of every
process (export it before `theia start`; the directory must exist). Each
process then writes `<dir>/rds-trace-<pid>.csv`, one line per chunk:

```
ev,stream,frame_id,t0_ns,t1_ns
pub,<stream>,<id>,<Loan returned>,<Publish called>      # a writer
take,<stream>,<id>,<Take returned>,<Release called>     # a reader
```

Times are `CLOCK_REALTIME` nanoseconds; `frame_id` is the chunk's
`FrameDescriptor.frame_id`. Unset, the trace costs one branch per chunk.

```sh
python3 $THEIA_ROOT/tools/rds_trace.py <dir> --streams /Cam_left/frames,/Cam_right/frames
```

prints p50, p99 and max, in milliseconds, of `fill` (loan to publish: the
writer's work), `rds` (publish to take), `hold` (take to release: the reader's
work), and per frame `loan_spread` and `take_spread` (first to last loan or
take of the frame's chunks). `--streams` says which streams make one frame.
