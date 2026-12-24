# Deployment: Manifest Generation and Serialization

This page covers the first two stages of the Theia pipeline: the **manifest
Python layer** (a `DeploymentLayer` generated from the `.art` model) and its
**serialization to JSON** (the per-machine deployment manifests). The conceptual
AUTOSAR mapping is in **[[Manifest-Structure-and-ARA-Requirements]]**; writing a
rig is **[[Chapter 4 of the tutorial|Tutorial-4-Rig]]**; the commands in the
context of a whole workspace are in
**[[Scaffold and Generate Reference|Scaffold-and-Generate-Reference]]**.

## The pipeline, end to end

```
 system/<name>/component.art
   │  artheia gen-manifest
   ▼
 manifest/<name>/manifest.py   (DEPLOYMENT: processes, services, one application; machines left open)
 manifest/<name>/executor.py   (the supervisor tree; yours to edit)
   │  manifest/<target>/rig.py imports it and binds machines
   │  theia manifest <target>   (= artheia serialize-manifest manifest.<target>.rig)
   ▼
 dist/manifest/machines.json + dist/manifest/<machine>/*.json
   │  theia install <target>
   ▼
 install/<machine>/            (what `theia start` runs)
```

## 1. The manifest Python layer — `artheia gen-manifest`

```sh
artheia gen-manifest system/<name>/component.art manifest/<name>/manifest.py
```

It writes two files next to each other:

- **`manifest.py`** — a base `DeploymentLayer` named `DEPLOYMENT`: one process per
  member of the `.art` cluster, service instances from the provided interfaces, and
  one application that bundles every process and is named after the last segment of
  the `.art` package. Machines are left open. The module also carries each node's
  `params { … }` defaults and `config` defaults, so the later steps do not read the
  `.art` again. Regenerated on every run.
- **`executor.py`** — the supervisor tree: a `root` supervisor with one
  `<function_group>_sup` per function group, parenting the processes by name.
  It is yours to edit: once you have changed it, only `--force` overwrites it. While
  it is still as generated, `gen-manifest` refreshes it when the cluster's processes
  change; for a hand-edited one it prints a warning that names the processes missing
  from the tree (a process missing there is manifested but never started).

The **rig**, `manifest/<target>/rig.py`, is hand-written (or scaffolded by
`theia init`). It imports `DEPLOYMENT`, declares the machines and binds every
process and application to one, and exports the result (by convention as `RIG`).

## 2. Serialization to JSON — `theia manifest`

```sh
theia manifest <target> [--attr ATTR] [--out DIR] [--tipc-netid N]
```

`<target>` is the directory name under `manifest/` and is mandatory. `--attr`
selects the rig module's export (default `RIG`). The command first checks the
`.art` tree for duplicate TIPC addresses, then runs the low-level verb:

```sh
artheia serialize-manifest manifest.<target>.rig --attr RIG --rig-name <target> --out dist/manifest
```

`serialize-manifest` takes a dotted Python **import path** to the rig module. It
validates the deployment first and exits non-zero on any error; it also refuses a
rig whose machine names are not unique or whose first machine is not the master.
On success it writes:

| File | Describes |
| --- | --- |
| `machines.json` | the machine list, the rig name, each machine's role and index, and the application(s) |
| `<machine>/machine.json` | that machine: arch, OS, cores, role, index |
| `<machine>/execution.json` | its processes |
| `<machine>/service.json` | its service instances |
| `<machine>/application.json` | its applications |
| `<machine>/executor.json` | the supervisor tree, sliced to that machine |
| `<machine>/config/<fc>.json` | static params per FC |
| `<machine>/config/config-defaults.json` | the `config` defaults for the first-boot seed |

`serialize-manifest` also accepts `--arch` and `--os` to override the machines'
architecture and distro tag (one token for all machines, or a comma-list, one per
machine in name order), so one rig can be serialized for several boards.

After the low-level verb, `theia manifest` deep-merges any per-machine override
files from `deploy/config/<machine>/*.json` into the output and stages the
development certificate set into each machine's directory.

## The `theia` wrappers

In day-to-day use you drive the pipeline through the `theia` launcher:

```sh
artheia gen-manifest system/<name>/component.art manifest/<name>/manifest.py   # .art → Python manifest module
theia manifest <target>       # the rig → dist/manifest/*.json
theia install <target>        # stage the runtime layout → install/<machine>/
theia start                   # supervisor forks the processes (-d to background)
```

See also: [[Configuration and Migration|Configuration-and-Migration]] for params
and config, [[Architecture]] for the runtime.
