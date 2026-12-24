[[Tutorial index|Tutorial]] · [[3. Your first application|Tutorial-3-First-App]]

---

# Scaffold + generate — command reference (the `gen-fc` family)

A compact, copy-pasteable reference for the four kinds of repo `theia init`
scaffolds, and the code generators that turn their `.art` into C++. Where the
[[Tutorial|Tutorial]] walks one workspace linearly, this page puts all four
kinds side by side.

**The two-stage model:** `theia init` scaffolds a repo (name-driven, no `.art`);
the `gen-*` generators run **inside any scaffolded repo** and turn `.art` into
C++. The FC codegen is the **`gen-fc` family** — one head verb + one sub-verb:

| verb | emits | build |
|---|---|---|
| `gen-fc <component.art>` | lib + impl + **main** | Bazel app |
| `gen-fc-lib <package.art>` | lib + impl, **no main** | Bazel node `cc_library` |
| `gen-fc-lib --vendored <package.art>` | + a **vendored** runtime | standalone Bazel artifact |
| `gen-fc --composition <Name> --library <component.art>` | lib + impl + **library** (in place of main) | a shared library that a running process loads and unloads |

> The old overloaded `gen-app --kind {fc,package,lib}` is **removed** — it now
> hard-errors and points at the replacement (`--kind fc` → `gen-fc`, `--kind
> package` → `gen-fc-lib`, `--kind lib` → `gen-fc-lib --vendored`).

First activate the framework once:

```sh
source /opt/theia/setup.sh    # installed prefix — or `source <theia-checkout>/env.sh` in source mode
```

---

## Case 1 — workspace app (`--kind ws`) → `gen-fc`

A consuming workspace: an FC / composition app with a `main`, built with Bazel
against `@pero_theia`. This is the [[Tutorial|Tutorial]]'s path.

```sh
mkdir -p ~/demo/user_ws && cd ~/demo/user_ws

theia init --kind ws --name pilot                 # 1. scaffold (source .art + build wiring)

artheia gen-fc system/pilot/component.art         # 2. codegen: lib + impl + MAIN + proto
                                                  #    (--out apps --proto-out proto are the defaults)

artheia gen-manifest system/pilot/component.art \ # 3. manifest FROM the .art:
    manifest/pilot/manifest.py                    #    DeploymentLayer (manifest.py) + executor.py

bazel build //apps/...:all                        # 4. build the app binaries

theia manifest pilot                              # 5. SERIALIZE the rig → per-machine deploy JSON
theia install pilot                               # 6. stage binaries + config → install/central/
theia start                                       # 7. run under the supervisor (-d to background)
```

The three verbs before `theia start`, spelled out:

| step | verb | in → out |
|---|---|---|
| 3 | `artheia gen-manifest <component.art> manifest/pilot/manifest.py` | .art → `manifest/pilot/manifest.py` (base DeploymentLayer) + `executor.py` (supervisor tree, write-once) |
| 5 | `theia manifest pilot` | `manifest/pilot/rig.py` (imports manifest.py + binds a machine) → `dist/manifest/central/*.json`. Low-level form: `artheia serialize-manifest manifest.pilot.rig --out dist/manifest` |
| 6 | `theia install pilot` | `dist/manifest/` + the bazel binaries → `install/central/` (supervisor + `bin/*` + `config/`) |

Layout (generated `apps/` + `proto/` + `dist/` + `install/` are gitignored):

```
system/{system,pilot/package,pilot/component}.art   scaffold source
manifest/pilot/rig.py                               scaffold (deploy rig)
manifest/pilot/manifest.py + executor.py            gen-manifest (step 3)
apps/Pilot/{lib,impl,main}/…                         gen-fc  (has main/)
proto/system/pilot/pilot.{proto,options}            gen-fc
dist/manifest/central/*.json                         theia manifest (step 5)
install/central/{supervisor,releases,config}         theia install (step 6)
```

Targets: `//apps/Pilot/lib:pilot_lib`, `//apps/Pilot/impl:pilot_impl`,
`//apps/Pilot/main:apps`.

---

## Case 2 — package: node lib consumed by a workspace (`--kind package`) → `gen-fc-lib`

A ROS-style node library: no `main`, a Bazel `cc_library` a workspace imports and
links. Links the **workspace** runtime (`@pero_theia`).

```sh
mkdir -p ~/demo/package && cd ~/demo/package

theia init --kind package --name widget           # 1. scaffold (two .art pkgs: node + tester)

artheia gen-fc-lib system/widget/package.art --ns ara::widget   # 2. codegen: lib + impl + proto, NO main
                                                  #    (--out src --proto-out proto are the defaults)

bazel build //src/...:all                         # 3. build the node lib
```

Layout:

```
system/{system,widget/package,widget_tester/component}.art   two .art packages
src/{lib,impl}/…                                  gen-fc-lib  (NO main/)
proto/system/widget/{widget.proto,BUILD.bazel}    self-contained proto BUILD
test/widget.robot + widget_lib.py                 probe RF suite
manifest/rig/rig.py + deploy/                      runs the tester (below)
```

Targets: `//src/lib:widget_lib`, `//src/impl:widget_impl`,
`//proto/system/widget:widget_proto`.

### Prove the package in isolation — the in-repo tester + robot self-test

A package has no executable of its own, so its self-test is the bundled
`<name>_tester` app: it imports the package, **links** its lib, and a robot probe
drives the package's node over TIPC. This is what `manifest/` + `deploy/` are for.

```sh
# 1. generate the tester app (imports system.widget, links //src/lib:widget_lib):
artheia gen-fc system/widget_tester/component.art --out apps --proto-out proto

# 2. manifest + build the tester:
artheia gen-manifest system/widget_tester/component.art manifest/widget/manifest.py
bazel build //apps/...:all

# 3. bring it up under the supervisor + probe it over TIPC:
theia manifest rig && theia install rig && theia start -d
robot test/widget.robot                           # asserts the node serves CtlIf over TIPC
theia stop
```

> **Isolation:** if another Theia stack is already running on the host, the two
> supervisors collide on the TIPC supervisor address. Run the stack in a dedicated
> network namespace with its own TIPC netid — e.g.
> `sudo ip netns add ns; ip netns exec ns tipc node set netid <n>;
> ip netns exec ns tipc bearer enable media udp name ub localip 127.0.0.1` — then
> run `theia manifest/install/start` inside `ip netns exec ns …`, or stop the
> other stack first.

---

## Case 3 — vendored standalone lib (`--kind lib`) → `gen-fc-lib --vendored`

Self-contained: **vendors** the Theia runtime and compiles into a standalone
Bazel artifact — **no `@pero_theia` dep** — for an isolated target build. The app
that consumes it owns its `main` (see `main.example.cc`). Bazel (not CMake).

```sh
mkdir -p ~/demo/user_app && cd ~/demo/user_app

theia init --kind lib --name sensor               # 1. scaffold (vendored MODULE + .bazelrc)

artheia gen-fc-lib --vendored system/sensor/package.art --ns ara::sensor   # 2. codegen: vendored runtime/
                                                  #    (--out . --proto-out generated/ are the vendored defaults)

bazel build //:sensor_impl                        # 3. build standalone
```

Layout:

```
system/sensor/package.art                         scaffold source (single package)
lib/…, impl/…                                     node slices (no main)
runtime/{include,src}/…                            VENDORED platform/runtime
generated/…                                        nanopb-compiled protos
BUILD.bazel                                       //:platform_runtime + //:sensor_{protos,lib,impl}
main.example.cc                                   worked example to copy into a real app
```

Targets: `//:platform_runtime`, `//:sensor_protos`, `//:sensor_lib`,
`//:sensor_impl`. nanopb is a HOST dep (`-l:libprotobuf-nanopb.a` + the
`.bazelrc` `-I/usr/include/nanopb` copt) — the scaffold stamps both, plus the
framework-matched `.bazelversion`, so a fresh scaffold builds with **zero manual
config**.

---

## Case 4 — plugin (`--kind plugin`) → `gen-fc … --library`

Two nodes: `<Name>Plugin`, a process of its own, and `<Name>View`, a node in a
shared library that another, running process loads and unloads again
(`theia::runtime::NodeLibrary`). Unlike the other kinds, `theia init` here writes
the model, the handlers and the build **and runs the generator itself**, so the
scaffold builds with no edit.

```sh
mkdir -p ~/demo/radio && cd ~/demo/radio

theia init --kind plugin --name radio --id 20     # 1. scaffold + generate (runs gen-fc twice)

bazel build //apps/...                            # 2. the process and libRadioView.so
```

`--id N` (1..32766) is required the first time: the plugin's number in its system,
the TIPC instance of both its nodes. Optional:

| option | meaning |
|---|---|
| `--node-type 0x…`, `--view-type 0x…` | the two role addresses (TIPC types) of your plugin system; they must differ. Defaults `0xD0500001` / `0xD0500002` |
| `--shared FILE.art` (repeatable) | packages of your system that the plugin imports. The plugin's process gets a client port for each clientServer interface in them, a sender port for each senderReceiver interface, and the address of each node that serves one. The files stay where they are |
| `--template DIR` | files every plugin of your system has: each file in `DIR` is written to the same place in the plugin, unless a file is already there |
| `--set KEY=VALUE` (repeatable) | a placeholder of your own, `@KEY@`, for the template |

`.theia` remembers `--shared`, `--template` and `--set`.

Layout:

```
system/radio/{package,component}.art              the model: messages, the two nodes, their addresses
apps/RadioPlugin/impl/, apps/RadioView/impl/      yours: handlers, state
apps/*/{lib,main,library}/, proto/*/              generated (library/ builds libRadioView.so)
test/try_plugin.py                                tries both: a supervisor and a host
README.md                                         how to try it; the rules for the library's dependencies
```

The two generator calls behind step 1 are
`artheia gen-fc system/radio/component.art --composition RadioPlugin` and
`… --composition RadioView --library`. The library fits one build of Theia's
runtime only: build it anew with every update of Theia.

---

## Regenerating after editing `.art`

The `gen-*` verbs run in ANY scaffolded repo, independent of kind — re-run the
same codegen command after editing the `.art`. The write-once
`impl/*_handlers.cc` + `*_state.hh` are never clobbered without `--force`:

```sh
artheia gen-fc      system/pilot/component.art              # ws       (→ apps/ + proto/)
artheia gen-fc-lib  system/widget/package.art              # package  (→ src/  + proto/)
artheia gen-fc-lib --vendored system/sensor/package.art    # vendored (→ .    + generated/)
theia init --kind plugin --name radio                      # plugin: init itself regenerates lib/, main/, library/
```

## The removed verb

```
$ artheia gen-app --kind fc x.art --out apps
error: `gen-app` was removed — it split into the gen-fc family.
  --kind fc → artheia gen-fc <component.art> --out <dir> [--proto-out <dir>] [--composition <name>] [--ns <ns>] [--force]
```

---

← [[Tutorial index|Tutorial]] · [[3. Your first application|Tutorial-3-First-App]]
