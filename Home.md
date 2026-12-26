# Theia

**Theia** is an Adaptive-AUTOSAR-Platform-style framework: a set of
**Functional Clusters (FCs)** running as supervised POSIX processes on a custom
C++ **actor runtime** ("the Theia runtime"), with the whole system modeled in
the **artheia** `.art` DSL and built with Bazel.

It is a standalone git repository carrying `artheia/`, `rf-theia/` and
`third_party/etcd-cpp-apiv3/` as git submodules. You do **not** edit Theia's own
tree to build an application — you scaffold a separate **consuming workspace**
with `theia init`, bound to an installed `/opt/theia` prefix (the
`/opt/ros/<distro>` analogue). Theia's own `ci/` harness runs that same flow, from
a fresh scaffold, on every push to main.

## What Theia gives you

- A **C++ actor runtime** (`GenServer` / `GenStateM` / `GenRunnable`) with one
  thread per node, TIPC transport carrying nanopb wire bytes, and correlated
  request/reply via `RemoteRef` / `RemoteCodec`.
- A **supervisor** that fork/exec's the FC daemons, owns their lifecycle and
  Function-Group state, runs a heartbeat watchdog, and exposes a control
  surface — Theia's realization of AUTOSAR **Execution Management**.
- Fifteen service FCs, each a daemon of its own (`com`, `crypto`, `diag`, `fw`,
  `idsm`, `log`, `nm`, `osi`, `per`, `phm`, `rds`, `sm`, `tsync`, `ucm`, `shwa`),
  all declared in `.art`.
- A code-generation pipeline that turns the `.art` model into C++ daemons and
  into the four AUTOSAR deployment manifests (machine / application / service /
  execution) as JSON.

## The abstraction ladder

Everything in `.art` rests on three primitives: a **node** is a thread, a
**composition** is a process (one executable), a **cluster** is the distribution
bundle. The table is on the [[AUTOSAR]] page, under "How a Functional Cluster is
realized".

## Install

Theia ships as Debian packages that install under `/opt/theia`; the Python tooling
(`artheia`, `rf-theia`) comes as wheels inside the framework package, for your own
venv. The package set and the install steps are in
[[Chapter 1 of the tutorial|Tutorial-1-Install]].

## Wiki pages

| Page | What's in it |
| --- | --- |
| **[[Tutorial]]** | Primary getting-started, nine chapters: install the debs, scaffold a workspace, write an app, deploy it, test it, observe it |
| **[[Scaffold-and-Generate-Reference]]** | `theia init` for each kind of repository and the `gen-fc` generators, side by side |
| **[[Architecture]]** | The runtime, the supervisor, and the FC catalog |
| **[[Security-Model]]** | What is protected and from whom, the fleet's keys, a board's security zone, identities, provisioning, network zones, updates, people's access |
| **[[Security-Alignment]]** | What the code keeps of the security model today, what is missing in order of danger, and the work that closes it |
| **[[Deployment-Manifest-Generation-and-Serialization]]** | The `.art` → manifest → JSON pipeline and its commands |
| **[[Fleet-Deployment-Colony]]** | The two planes, the roles, colony and the Ground Station flow |
| **[[Cross-Compiling-for-Other-Boards]]** | The board targets that ship (rpi4, jetson, orin, ai64, …) and how to add one |
| **[[AUTOSAR]]** | Theia's position on AUTOSAR and its Functional Clusters, with a page per adapted FC |
| **[[AUTOSAR-Communication-Matrix]]** | Which FC talks to which, cast or call |
| **[[Manifest-Structure-and-ARA-Requirements]]** | Adaptive-AUTOSAR doctrine and how Theia realizes it |
| **[[Configuration-and-Migration]]** | params (static RO JSON) vs config (etcd proto), and the config-schema migration tooling |
| **[[Updates-Over-The-Air]]** | how a package reaches a board: who does which part, the steps, the check, the way back, several boards, plugins |
| **[[Environment-Variables]]** | every `THEIA_*` variable the code reads: who reads it, its default, what it does |
| **[[Advanced-Tools]]** | `tdb`, `rtdb`, and the supervisor GUI |
| **[[MCP-and-Skills]]** | The theia, artheia and rf-theia MCP servers and the Claude Code skills |

## Related wikis

- **artheia** — the `.art` DSL, parser, generators, and manifest model:
  <https://github.com/perotheia/artheia/wiki>
- **rf-theia** — the Robot Framework + TPT testing harness:
  <https://github.com/perotheia/rf-theia/wiki>
