# Environment variables

This page lists every environment variable whose name starts with `THEIA_` that the code of the
theia repository reads, at run time or when a tool runs. Each row names one line of code that reads
the variable. Paths are relative to the repository root, and the line numbers are those of commit
`0f6199e` of `main` (two rows were brought up to `5528c71`): in a later commit the file is the same and the line may have moved, so search
the file for the name.

How to read the table:

- **Read by** names the program and one reading site (`file:line`). Where a helper function does the
  actual `getenv`, the line given is the call that names the variable.
- **Default** is what the code uses when the variable is not set. "none: required" means the program
  stops without it. "unset means off" means the feature is not used.
- A path such as `/opt/theia` in the Default column is the literal in the code: a location on a
  board, not on a developer's machine.

Not covered: the two submodules `artheia` and `rf-theia` are separate repositories and were not
read for this page.

## On a board: the supervisor and the launcher

The launcher is `platform/runtime/ota/theia-run.sh` (installed as `theia-run`). It exports the
environment and then starts the supervisor. The supervisor passes its environment on to every
process it starts, and adds a few variables of its own for each of them.

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_ROOT_DIR` | launcher, `platform/runtime/ota/theia-run.sh:15`; supervisor, `platform/supervisor/impl/core/runtime.cpp:2635` | `/opt/theia` (both) | The installation root: the launcher looks for `bin/supervisor`, `current/` and `config/` under it, and the supervisor reads the link `current` under it to report the version of the installed release. |
| `THEIA_INSTALL_DIR` | supervisor, `platform/supervisor/impl/supervisor_env_check.cc:21` and `platform/supervisor/impl/SupervisorWorker_handlers.cc:66`; launcher, `platform/runtime/ota/theia-run.sh:40` | supervisor: none: required (it exits before `main` runs); launcher: `$THEIA_ROOT_DIR/current` | A colon-separated list of folders in which the supervisor looks for a child's program when the tree names it by a relative path. |
| `THEIA_SUPERVISOR_MANIFEST` | supervisor, `platform/supervisor/impl/SupervisorWorker_handlers.cc:44` | none: required (the supervisor refuses to start) | The path of `executor.json`, the tree of processes the supervisor starts. The launcher always sets it to `$THEIA_ROOT_DIR/current/config/executor.json`; `theia start` sets it too. |
| `THEIA_MACHINE_INSTANCE` | runtime library (supervisor), `platform/runtime/src/MachineInstance.cc:93`; launcher, `platform/runtime/ota/theia-run.sh:83`; `platform/supervisor/tree/link.h:24` | `0`; the launcher takes the number kept in `$THEIA_ROOT_DIR/config/machine_instance` when the variable is not set | The number of this machine in a system of several: the supervisor adds it to the TIPC instance of every node it starts, and to its own. The launcher writes a given value to the file, so that a later start has the same number. |
| `THEIA_PG_SUPERVISOR_INSTANCE` | runtime library, `platform/runtime/include/PgClient.hh:83`; supervisor, `platform/supervisor/impl/core/runtime.h:726`; Go runtime, `go/ref.go:53` (also `platform/runtime/src/Logger.cc:203`, `services/per/impl/etcd_store.hpp:48`, `services/rds/transport/deployment_resolver.cc:53`, `tools/tap/tap.py:218`) | `0` (unset means the one default stack) | Marks a second, separate stack on one host (`theia start --instance N` exports it): processes join the process groups of supervisor N, peers' addresses are shifted by N, and log files, stored settings and data-stream names get their own place so that two stacks do not mix. |
| `THEIA_TREE_DIR` | supervisor, `platform/supervisor/impl/core/fragments.cpp:175` | `/usr/lib/theia/tree.d` | The folder with the extra tree files that are added after the base tree. When it is set, files owned by the supervisor's own user are accepted too, and the log says so; it is meant for a test. Documented in `contrib/skills/theia/references/manifest-py-syntax.md`. |
| `THEIA_PROCESS_NAME` | runtime library, `platform/runtime/include/ParamsConfig.hh:236`; Go runtime, `go/process.go:64` | unset: the name compiled into the program | The name of the process in the tree. The supervisor sets it for every child (`platform/supervisor/impl/core/runtime.cpp:1037`); the process uses it to pick its own settings file and its own data folder. |
| `THEIA_CONFIG` | runtime library, `platform/runtime/include/ParamsConfig.hh:232`; Go runtime, `go/config.go:18` | none (then `THEIA_CONFIG_DIR` decides) | The full path of the process's settings file (JSON), used as given; meant for tests. |
| `THEIA_CONFIG_DIR` | runtime library, `platform/runtime/include/ParamsConfig.hh:239`; Go runtime, `go/config.go:20` | `config` (relative to the working directory) | The folder in which a process looks for its settings file `<process name>.json`. A missing file is not an error. |
| `THEIA_SHARE_DIR` | runtime library, `platform/runtime/include/ParamsConfig.hh:263`; `theia models pull` and `theia models gc`, `tools/theia.py:7827` | runtime library: `share` (relative to the working directory); `theia models`: `/opt/theia/share` | The root of the data folders: a process finds its data files in `<root>/<process>/data`, and `theia models` puts the models there. `theia-update` sets it to the new release's `share` folder before it fetches models. |
| `THEIA_NODE_CFG` | every generated `main.cc`, for example `platform/supervisor/main/main.cc:345` | unset means off | CPU pinning and scheduler settings for single nodes (threads) of a process. The supervisor writes it for a child from the tree (`platform/supervisor/impl/core/runtime.cpp:1074`); the format is described in `platform/runtime/include/NodeAffinity.hh`. |

## On a board: updates (theia-update, Mender modules)

`theia-update` (`platform/runtime/ota/update/theia_update.cc`) does the work for the two Mender
update modules `platform/runtime/ota/modules/theia-swp` and `theia-release`. See
`platform/runtime/ota/README.md`. The modules and `theia-update` also read `THEIA_ROOT`; it is
listed under "The developer's machine".

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_UPDATE_DIR` | theia-update, `platform/runtime/ota/update/theia_update.cc:172` | `/var/lib/theia/update` | The folder in which `theia-update` keeps the record of the running update (`record.json`). |
| `THEIA_OTA_HEALTH_WAIT_S` | theia-update, `platform/runtime/ota/update/theia_update.cc:578` | `60`, or the package's `gate.wait_s` (at most 300) | How many seconds the check after an update may take. A value set here is not capped; `0` switches the check off, with a warning. Only digits are accepted. Documented in `platform/runtime/ota/README.md`. |
| `THEIA_OTA_APP_STABLE_S` | theia-update, `platform/runtime/ota/update/theia_update.cc:579` | `10`, or the package's `gate.stable_s` (at most 60) | How many seconds every process of the new release must keep running without a restart for the check to pass. Documented in `platform/runtime/ota/README.md`. |
| `THEIA_OTA_HOOK_TIMEOUT_S` | theia-update, `platform/runtime/ota/update/theia_update.cc:580` | `10`, or the package's `gate.hook_timeout_s` (at most 60); never less than 1 | How many seconds the release's own `health` program may run. Documented in `platform/runtime/ota/README.md`. |
| `THEIA_SWP_RUNTIME_WAIT_S` | theia-update, `platform/runtime/ota/update/theia_update.cc:363` | `0` | How many seconds to wait for a runtime that fits the package before the package is refused; with `0` it is refused at once. Documented in `platform/runtime/ota/README.md`. |
| `THEIA_SWP_RETAIN` | theia-update, `platform/runtime/ota/update/theia_update.cc:959` | `3` | How many old releases the cleanup keeps, besides the current one, the previous one and the runtime releases. Documented in `platform/runtime/ota/README.md`. |
| `THEIA_MACHINE` | theia-update, `platform/runtime/ota/update/theia_update.cc:330`; com, `services/com/impl/ComGrpcProxy_handlers.cc:1226`; ucm, `services/ucm/impl/UcmDaemon_handlers.cc:264` (also the theia CLI, `tools/theia.py:411`) | theia-update: the machine named in the running tree; com: `central`; ucm: `master`; theia CLI: the one staged machine, else `central` | The name of this machine: `theia-update` takes the part of a package that is for it, com writes provisioning files under it, ucm builds the board's name from it, and `theia start` and `theia install` take it when no machine is named on the command line. |

## On a board: communication (com, TLS, TIPC)

com is the gRPC service of a board (`services/com`). The client tools `rtdb` and `supervisor-gui`
read some of the same variables for their side of the connection.

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_COM_LISTEN` | com, `services/com/impl/ComGrpcProxy_handlers.cc:103` | the setting `grpc_listen` of com, else `0.0.0.0:7700` | The address and port on which com's main gRPC server listens. |
| `THEIA_COM_TRACE_LISTEN` | com, `services/com/impl/TraceForwarder_handlers.cc:45`; supervisor-gui, `tools/supervisor-gui/src/grpc_client.cpp:113` | com: `0.0.0.0:7710`; supervisor-gui: the host of its target with port 7710 | The address on which com serves the trace stream; in the GUI, the address it connects to for that stream. |
| `THEIA_COM_LOG_LISTEN` | com, `services/com/impl/LogForwarder_handlers.cc:45`; supervisor-gui, `tools/supervisor-gui/src/grpc_client.cpp:152` | com: `0.0.0.0:7711`; supervisor-gui: the host of its target with port 7711 | The address on which com serves the log stream; in the GUI, the address it connects to for that stream. |
| `THEIA_COM_POLL_MS` | com, `services/com/impl/ComGrpcProxy_handlers.cc:486` | `1000` | The interval, in milliseconds, at which com asks the supervisor for the process tree while a client is subscribed. Values below 50 are ignored. |
| `THEIA_COM_TLS_REQUIRED` | com, `services/com/impl/com_tls.hpp:226` | unset means off (also off when `0`) | When on, com serves mutual TLS or does not start, and every call is checked against the role in the caller's certificate. The launcher sets it on a board. Documented in `services/com/README.md`. |
| `THEIA_COM_INSECURE` | launcher, `platform/runtime/ota/theia-run.sh:55` | `0` | With `1` the launcher removes `THEIA_COM_TLS_REQUIRED`, so com serves without TLS; it prints a warning and leaves a marker file `config/com-insecure`. For debugging only. Documented in `platform/runtime/ota/README.md`. |
| `THEIA_PKI_DIR` | launcher, `platform/runtime/ota/theia-run.sh:53` | `/etc/theia/pki` | The folder in which the launcher looks for the board's certificate, key and CA (`device.crt`, `device.key`, `ca.crt`); when all three are there it points com at them. |
| `THEIA_COM_TLS_CERT` | com, `services/com/impl/com_tls.hpp:321` | unset means off (no TLS, unless a slot is set) | The path of the server certificate (PEM) that com presents. The launcher and `theia start` set it when certificates are found. |
| `THEIA_COM_TLS_KEY` | com, `services/com/impl/com_tls.hpp:327` | none; without a readable key com serves without TLS, or stops when TLS is required | The path of the private key file (PEM) that belongs to the server certificate. |
| `THEIA_COM_TLS_CA` | com, `services/com/impl/com_tls.hpp:258`; supervisor-gui, `tools/supervisor-gui/src/grpc_client.cpp:49`; rtdb, `tools/rtdb/rtdb_client.py:58` | com: none (client certificates are then not verified; with TLS required com stops); supervisor-gui: unset means no TLS; rtdb: `dist/manifest/<machine>/certs/ca.crt` when it exists, else no TLS | The path of the CA certificate. com verifies client certificates against it; the client tools trust the server through it and switch TLS on when it is there. |
| `THEIA_COM_TLS_SLOT` | com, `services/com/impl/com_tls.hpp:281` | unset means off (certificate and key come from files) | The name of a key slot of the crypto service: com asks that service for the certificate and lets it do the private-key operations, so the key never enters com. |
| `THEIA_COM_TLS_CLIENT_CERT` | supervisor-gui, `tools/supervisor-gui/src/grpc_client.cpp:53`; rtdb, `tools/rtdb/rtdb_client.py:65` | supervisor-gui: none; rtdb: `dist/manifest/<machine>/certs/client.crt` when it exists | The path of the client certificate the tool presents to com for mutual TLS. `theia observer` sets it for the GUI. |
| `THEIA_COM_TLS_CLIENT_KEY` | supervisor-gui, `tools/supervisor-gui/src/grpc_client.cpp:54`; rtdb, `tools/rtdb/rtdb_client.py:67` | supervisor-gui: none; rtdb: `dist/manifest/<machine>/certs/client.key` when it exists | The path of the private key file that belongs to the client certificate. |
| `THEIA_COM_TLS_NAME` | supervisor-gui, `tools/supervisor-gui/src/grpc_client.cpp:63`; rtdb, `tools/rtdb/rtdb_client.py:79` | unset: the host part of the target is verified | The name to verify in the server's certificate when the tool connects by IP address. |
| `THEIA_COM_DEBUG_RPCS` | com, `services/com/impl/com_authz.hpp:217` | unset means off (only `1` switches it on) | Allows the debug calls of com, which are refused for every role otherwise. Documented in `services/com/README.md`. |
| `THEIA_COM_PROVISION_CN` | com, `services/com/impl/com_authz.hpp:205` | `fleet-gs` | A comma-separated list of certificate common names that may call Provision, the call that writes a board's identity and key files. Documented in `services/com/README.md`. |
| `THEIA_MACHINE_MANIFEST` | com, `services/com/impl/machine_manifest.cc:44` and `services/com/impl/ComGrpcProxy_handlers.cc:1230`; launcher, `platform/runtime/ota/theia-run.sh:45` | machine names: unset means machines are labelled `m<N>`; provisioning files: `/etc/theia/manifest`; launcher: `$THEIA_ROOT_DIR/current/config` when `machines.json` is there | The folder that holds `machines.json`, from which com takes the name of each machine number; com also writes and reads the provisioning files of a machine under this folder. |
| `THEIA_TIPC_SCOPE` | runtime library, `platform/runtime/src/TipcMux.cc:63`; Go runtime, `go/tipc.go:26` | node scope (visible on this machine only) | A value that starts with `c` (as in `cluster`) publishes the TIPC addresses of the nodes to the whole TIPC cluster, so that another machine can reach them. |
| `THEIA_TIPC_NETID` | launcher, `platform/runtime/ota/theia-run.sh:108`; `theia start`, `tools/theia.py:632`; `theia manifest`, `tools/theia.py:1902` | launcher: the number kept in `$THEIA_ROOT_DIR/config/tipc_netid`, else `tipc_netid` of `machines.json`, else the network id is left as it is; theia CLI: unset means off | The TIPC network id, which keeps two systems on one network apart. The launcher and `theia start` set it with the `tipc` tool before the supervisor starts; `theia manifest` writes it into the manifest. |

## Logging, tracing and diagnostics

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_LOGGER` | every process, in its generated `lib/Log.hh`, for example `platform/supervisor/lib/Log.hh:51`; Go runtime, `go/log.go:121` | `stdio` (the console) | Where a process writes its log: `stdio`, `null`, `file:<path>` or `syslog`. An unknown value falls back to `stdio` with a note. The supervisor sets it for each child from the tree's `logger` field. |
| `THEIA_LOG_LEVEL` | every process, in its generated `main.cc`, for example `platform/supervisor/main/main.cc:73`; Go runtime, `go/log.go:120`; launcher, `platform/runtime/ota/theia-run.sh:91` | `info` | The log level a process starts with: `trace`, `debug`, `info`, `warn` or `error`. An unknown value means `info`. |
| `THEIA_LOGGER_POLICY` | supervisor, `platform/supervisor/impl/core/runtime.cpp:429` | `file:/tmp/theia` | The log destination of the machine as a whole, as the supervisor reports it when asked for the logger policy; in that report a child that has no `THEIA_LOGGER` of its own is shown with this destination. |
| `THEIA_TRACE` | runtime library, `platform/runtime/include/Tracer.hh:474` | unset means off (also off when empty or starting with `0`) | Switches the tracer of every node on from the start of the process, without waiting for the supervisor to do it. |
| `THEIA_TRACE_CPU` | supervisor, `platform/supervisor/impl/core/runtime.h:664` | unset means off (any value, even an empty one, switches it on) | Makes the supervisor log the raw CPU figures it reads for each process, to explain a CPU reading of zero. |
| `THEIA_RDS_TRACE` | data-stream transport, `services/rds/transport/iceoryx_transport.cc:54` | unset means off | A folder: each process writes a CSV file `rds-trace-<pid>.csv` there with the times of every data chunk it publishes or takes. `tools/rds_trace.py` summarizes the files. |
| `THEIA_TOMBSTONE_DIR` | every process, in its generated `main.cc`, for example `platform/supervisor/main/main.cc:62` | unset means off | The folder into which a crashing process writes a crash report (backtrace and memory map). The supervisor sets it for a child when the tree names such a folder (`platform/supervisor/impl/core/runtime.cpp:1040`). |
| `THEIA_TRACE_DECODER_PATH` | supervisor-gui, `tools/supervisor-gui/src/trace_decoder_lib.cpp:127`; `env.sh:82` | none in the GUI (it then tries a few known build folders); `env.sh` puts the build folders of the trace decoders in front of any value already set | A colon-separated list of folders in which the GUI looks for trace decoder plugins (`libtrace_decoder_*.so`). |
| `THEIA_TRACE_DECODER` | supervisor-gui, `tools/supervisor-gui/src/trace_decoder_lib.cpp:132` | unset means off | The path of one trace decoder plugin to load; the older form of `THEIA_TRACE_DECODER_PATH`. |

## Persistence and crypto

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_PER_BACKEND` | per, `services/per/impl/PerClient_handlers.cc:220` | unset: etcd (the address comes from per's setting `etcd_endpoint`) | With the value `mem`, per keeps the settings in memory instead of etcd; for tests and for a machine without etcd. Named in `contrib/skills/theia/references/migration.md`. |
| `THEIA_NETGRAPH` | per, `services/per/impl/PerClient_handlers.cc:83` | `netgraph.json` (relative to the working directory) | The path of the file from which per takes the TIPC address of each node it sends changed settings to. |
| `THEIA_CRYPTO_SLOT_DIR` | crypto, `services/crypto/impl/CryptoProvider_handlers.cc:45`; crypto engine for OpenSSL, `services/crypto/engine/theia_crypto_engine.cc:210` | crypto: its setting `slot_dir`, else `/etc/theia/crypto`; engine: `/etc/theia/crypto` | The folder that holds the key slots of the crypto service; the engine reads a slot's certificate `<slot>.crt` there. |
| `THEIA_CRYPTO_HSM` | crypto, `services/crypto/impl/CryptoProvider_handlers.cc:47` | crypto's setting `hsm_device`, else empty (no device) | The device name given to the hardware provider of the crypto service. |
| `THEIA_CRYPTO_SLOT_PROVIDERS` | crypto, `services/crypto/impl/CryptoProvider_handlers.cc:49` | crypto's setting `slot_providers`, else empty (every slot is served in software) | Which provider serves which slot, as a comma-separated list `slot=hw` or `slot=sw`. |
| `THEIA_CRYPTO_ENGINE` | com, `services/com/impl/com_tls.hpp:177` | `theia_crypto_engine.so` | The path of the OpenSSL engine library that com loads when `THEIA_COM_TLS_SLOT` is set. |

## The developer's machine: the theia CLI, workspaces and releases

The theia CLI is `tools/theia.py`, started by the script `theia` in the repository root.

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_ROOT` | theia CLI, `tools/theia.py:40`; theia-update, `platform/runtime/ota/update/theia_update.cc:171`; Mender modules, `platform/runtime/ota/modules/theia-swp:3` (also `packaging/theia/framework/setup.sh:19`, `tools/rtdb/rtdb_client.py:35`, `tools/tap/tap.py:52`) | theia CLI, rtdb, tap: the checkout the tool itself lies in; theia-update, the Mender modules and `setup.sh`: `/opt/theia`; `theia init`: none: required | Where the framework is: the tools find the framework's files under it. On a board it is the installation root under which `theia-update` finds the releases. `env.sh` and `setup.sh` export it. |
| `THEIA_WORKSPACE` | theia CLI, `tools/theia.py:51`; tap, `tools/tap/tap.py:267`; `env.sh:76` | theia CLI: `THEIA_INVOCATION_CWD`, else the working directory; tap: the working directory | The workspace that uses the framework: the CLI reads the manifest, the staged installation and the deploy data from there. `env.sh` sets it to the folder it was sourced from when that is not the framework itself; the generated `setup_local.sh` sets it to the workspace. |
| `THEIA_INVOCATION_CWD` | theia CLI, `tools/theia.py:52` and `tools/theia.py:5122`; MCP server, `tools/theia_mcp.py:70`; `tools/run_mcp.sh:23` | the working directory (`run_mcp.sh`: the repository root) | The folder from which `theia` was started; the CLI sets it itself before it changes folder, and `theia init` makes the new workspace there. |
| `THEIA_SIGNING_DIR` | theia CLI, `tools/theia.py:72` | `<workspace>/deploy/signing` | The folder in which `theia cert generate` writes, and `theia release-swp` looks for, the key pair that signs software packages. |
| `THEIA_SWP_SIGN_KEY` | `theia release-swp`, `tools/theia.py:4121` | the private key in the signing folder, when it exists; else the package is not signed | The path of the private key file with which the package is signed. The option `--sign-key` comes first. |
| `THEIA_RUNTIME_BUCKET` | `theia release`, `tools/theia.py:2801`; `theia cert copy`, `tools/theia.py:4469` | `theia-runtime` | The name of the storage bucket for runtime packages and for the public verification key. The option `--bucket` comes first. |
| `THEIA_SWP_BUCKET` | theia CLI (publishing and looking up software packages), `tools/theia.py:4806` | `theia-swp` | The name of the storage bucket for software packages. |
| `THEIA_MODELS_BUCKET` | `theia models`, `tools/theia.py:7654`; `theia release-swp`, `tools/theia.py:3968` | `theia-models` | The name of the storage bucket for models. In `theia models` the option `--bucket` comes first. |
| `THEIA_S3` | `theia models`, `tools/theia.py:7649`; `theia release-swp`, `tools/theia.py:3960` | none: required when `--s3` is not given (in `release-swp` only for a package that needs models) | The address of the S3 store that holds the models. `theia cert copy` takes it too, for the store of the verification key, when `THEIA_S3_URL` is not set. |
| `THEIA_S3_URL` | `theia cert copy`, `tools/theia.py` | none; `THEIA_S3` is taken when this one is not set, and one of the two or `--s3` is required | The address of the S3 store to which the public verification key is uploaded. The older name for `THEIA_S3` in this one command; since commit `5528c71` either works. |
| `THEIA_GS_URL` | theia CLI, the commands that talk to the ground station (provision, deploy, rollout, enroll, fleet, releases, distributions, target), `tools/theia.py:7168` | `http://localhost:8088` | The base address of the ground station's API. Documented in `contrib/skills/theia/references/fleet-deploy-cli.md`. |
| `THEIA_GS_KEY` | theia CLI, the same commands, `tools/theia.py:7169` | empty (no key is sent) | A secret: the API key of the ground station, sent as a header with every call. Documented in `contrib/skills/theia/references/fleet-deploy-cli.md`. |
| `THEIA_DEV_CERT_SANS` | `tools/gen_dev_certs.sh:24` | empty | Extra names for the development server certificate, as a comma-separated list of `DNS:<name>` and `IP:<address>` entries. The third argument of the script comes first. |
| `THEIA_PROTO_PATH` | tdb, `tools/tdb/tdb.py:263` | empty | A colon-separated list of extra folders with message definitions. tdb adds the folder of its option `--proto` to it; the code that then uses the list is outside this repository (see the note at the top). |

## Building and cross-compiling

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_RPI4_SYSROOT` | Bazel repository rule, `toolchains/aarch64_linux_gnu/rpi4_sysroot.bzl:23`; CMake toolchain file, `cmake/toolchain-rpi4.cmake:36`; `.github/scripts/build-rpi4-runtime-deb.sh:13` | `third_party/sysroot/rpi4` in the framework checkout | The path of the Raspberry Pi 4 sysroot for cross-compiling. In CMake, `-DRPI4_SYSROOT=` comes first. |
| `THEIA_ORIN_SYSROOT` | Bazel repository rule, `toolchains/aarch64_linux_gnu/rpi4_sysroot.bzl:39` | `third_party/sysroot/orin` in the framework checkout | The path of the Jetson Orin sysroot for cross-compiling. |
| `THEIA_AI64_SYSROOT` | Bazel repository rule, `toolchains/aarch64_linux_gnu/rpi4_sysroot.bzl:49`; `third_party/sysroot/setup_ai64.sh:29` | `third_party/sysroot/ai64` in the framework checkout | The path of the BeagleBone AI-64 sysroot: where the setup script builds it and where the Bazel build looks for it. Named in `third_party/sysroot/README.md`. |
| `THEIA_CODEGEN_DIR` | Bazel repository rule, `toolchains/codegen/theia_codegen.bzl:28` | `third_party/codegen-bookworm-x86` in the workspace | The folder with the prepared code generators (`bin/` and `lib/`: protoc and the gRPC plugin) that the build uses. |
| `THEIA_NANOPB_GEN_DIR` | Bazel repository rule, `toolchains/codegen/theia_codegen.bzl:53` | the nanopb generator found in the workspace's `.venv`, else none | The folder of the nanopb generator, taken into the build so that a change of the generator rebuilds the generated code. |
| `THEIA_TARGET_SYSROOT` | CMake toolchain file, `cmake/toolchain-cross.cmake:24` | none: unset means a native build | The path of the target's sysroot for a CMake cross-build. A CMake variable of the same name, given with `-D`, comes first. |
| `THEIA_TARGET_GCC_PREFIX` | CMake toolchain file, `cmake/toolchain-cross.cmake:27` | empty (the native `gcc` and `g++`) | The prefix of the cross-compiler's name, for example `aarch64-linux-gnu-`. |
| `THEIA_TARGET_CPU` | CMake toolchain file, `cmake/toolchain-cross.cmake:30` | `aarch64` | The processor of the target. |
| `THEIA_TARGET_LIB_TRIPLE` | CMake toolchain file, `cmake/toolchain-cross.cmake:33` | `<THEIA_TARGET_CPU>-linux-gnu` | The name of the library folder of the target inside the sysroot. |
| `THEIA_VERSION` | packaging scripts, `.github/scripts/build-rpi4-runtime-deb.sh:12` and `.github/scripts/build-tools-deb.sh:15` | `0.1.0` | The version number given to the Debian packages these scripts build. |

## Tests only

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_REQUIRE_TIPC` | C++ tests, `platform/runtime/test/own_net.hh:23`; Go tests, `go/internal/tipctest/tipctest.go:54` and `go/interop/interop_test.go:66` | unset means off | Makes a test fail, instead of being skipped, on a machine where TIPC cannot be used, so that a CI job cannot pass by skipping. Set in `.github/workflows/selftest.yml`. Documented in `contrib/skills/theia/references/go.md`. |
| `THEIA_TIPCTEST_INSIDE` | Go tests, `go/internal/tipctest/tipctest.go:21` (the name is the constant at line 15) | unset | An internal marker: the test program sets it for the copy of itself that it starts in a network namespace of its own. Not meant to be set by hand. |
| `THEIA_UPDATE_CUT_AT` | theia-update, `platform/runtime/ota/update/theia_update.cc:209` | empty (off) | Names a step of an update at which `theia-update` kills itself, to test a power cut. It has no effect with the default `THEIA_UPDATE_DIR`, that is, on a real board. |
| `THEIA_COM_ENDPOINT` | scenario tests, `testing/scenarios/services/log/trace_egress_lib.py:64`, `testing/scenarios/_selftest/sm_gate/sm_gate_lib.py:55`, `testing/scenarios/_selftest/robot_node/robot_node_selftest.robot:26` | `localhost:7700` | The address of com that the scenario tests connect to. |
| `THEIA_COLLECTOR_ENDPOINT` | scenario test, `testing/scenarios/services/log/trace_egress_lib.py:63` | `127.0.0.1:7710` | The address of the trace stream that the trace test connects to. |
| `THEIA_MIGRATE` | scenario test, `testing/scenarios/services/config_migration/config_migration_lib.py:42` | `theia-migrate` (found on `PATH`) | The path of the `theia-migrate` program that the migration test runs. Named in `contrib/skills/theia/references/migration.md`. |

## Set by the code, with no reader in this repository

These are real environment variables, but no program in this repository reads them. They are set
for a program that comes from somewhere else.

| Name | Set by | Meant for |
|---|---|---|
| `THEIA_RELEASE` | theia-update, `platform/runtime/ota/update/theia_update.cc:670` | The release's own `health` program: the folder of the release being checked. Documented in `platform/runtime/ota/README.md`. |
| `THEIA_ARTIFACT` | theia-update, `platform/runtime/ota/update/theia_update.cc:671` | The release's own `health` program: the name of the release. Documented in `platform/runtime/ota/README.md`. The only reader in the repository is a test's stand-in `health` script (`platform/runtime/ota/test/test_theia_update.py:636`). |

## Named in documentation only

No code reads or sets these names; they appear only in comments.

| Name | Where it is named |
|---|---|
| `THEIA_GW_CAPTURE_IFACE` | a comment in `tools/theia.py:3849`, as an example of a variable an application reads |
| `THEIA_GW_PSP_ROOT` | a comment in `tools/theia.py:3850`, as an example of a variable an application reads |
| `THEIA_NODE_TIPC` | a comment in `tools/theia.py:495`; nodes get their address from the argument `--tipc`, not from a variable |

## Names that are not environment variables

A search for `THEIA_` in the sources also turns up these. None of them is read from the environment.

| Name | What it is |
|---|---|
| `THEIA_CODEC_*`, `THEIA_DECLARE_REMOTE_CODEC`, `THEIA_NODE_LIBRARY_NOTE` | C++ macro |
| `THEIA_COMPILER_`, `THEIA_CXXLIB_`, `THEIA_STR_`, `THEIA_STR2_` | C++ macro |
| `THEIA_RUNTIME_ID`, `THEIA_RUNTIME_HEADERS_ID`, `THEIA_GIT_SHA`, `THEIA_BUILD_TIMESTAMP` | C++ macro of a generated header |
| `THEIA_CONSUMER_ID`, `THEIA_HAVE_LIBBPF` | C++ compile definition |
| `THEIA_TRACE_DECODER_APPS_VER`, `THEIA_TRACE_DECODER_SYSTEM_VER` | C++ macro |
| `THEIA_REL` | template placeholder (`@THEIA_REL@`) |
| `${THEIA_WORKSPACE}`, `${THEIA_ROOT}` in settings overrides | text placeholder, filled in by `theia install` |
| `THEIA_ROOT=` in a workspace's `.theia` file | key in a file |
