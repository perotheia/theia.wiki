← [[1. Install the dev environment|Tutorial-1-Install]] · [[Tutorial index|Tutorial]] · [[3. Your first application|Tutorial-3-First-App]] →

---

# Chapter 2 — Start a new workspace

You never edit Theia's own source tree. Instead you scaffold a **consuming
workspace** — your own git repo, bound to the installed framework, where you author
`.art`, write C++, and deploy. This is the catkin / `colcon` analogue.

## 2.1 Create and bind the workspace

```sh
mkdir ~/my_ws && cd ~/my_ws
source /opt/theia/setup.sh        # if not already in your shell profile
theia init --name apps            # scaffold THIS dir as a Theia workspace
```

`--name` is the name of your application package. It becomes three things at once: the
source folder `system/<name>/`, the manifest target `manifest/<name>/`, and the word you
pass to `theia manifest`, `theia install` and `theia dist`. Without `--name` the folder's
own name is taken (`my_ws` here). This tutorial uses `apps`.

`theia init` scaffolds a **bare** workspace: the supervisor + your own apps, no ARA
services. If your app will use the ARA services (com / log / per / sm / ucm / shwa and
the others), add them up front:

```sh
theia init --name apps --with-services
```

`theia init` is **idempotent** — re-run it any time (e.g. to add `--with-services`
later). It never overwrites your files.

## 2.2 What `theia init` creates

In your workspace directory:

```
my_ws/
  system/
    system.art               the workspace aggregator (resolves everything)
    apps/
      package.art            YOUR app package — system.apps (a placeholder to start)
      component.art          YOUR compositions + cluster (a placeholder to start)
    platform/runtime, supervisor, services, platform/msgs
                             only with --with-services: relative SYMLINKS into $THEIA_ROOT
  apps/                      home for the generated C++ (gen-fc --out apps)
  proto/                     home for the generated proto (gen-fc --proto-out proto)
  manifest/
    apps/rig.py              a one-machine rig: the target `apps`
  deploy/registry, deploy/config   homes for a rig's data (empty)
  MODULE.bazel               a stripped Theia bazel module (binds @pero_theia)
  .bazelrc  .bazelversion
  setup_local.sh             activates THIS workspace from anywhere
  .mcp.json                  the MCP servers for an agent working here
  .gitignore  README.md
  .theia                     records the bound THEIA_ROOT and the name
```

Two things to understand:

- **`system/apps/` is YOUR canonical app source.** Package `system.apps`. You author
  here. It maps 1:1 from the fully-qualified name — there is no `apps/system/apps`
  indirection.
- **Theia is not vendored.** A bare workspace holds nothing of the framework: the
  supervisor is staged from `$THEIA_ROOT` when you install. With `--with-services`
  the framework's `.art` that your system imports is linked in by *relative symlinks*
  into `$THEIA_ROOT`. Upgrading Theia is a re-source, not a re-copy.

## 2.3 How `theia` resolves "yours" vs "the framework"

When you run `theia`/`bazel` in the workspace, the toolchain splits the work:

- **WORKSPACE** = where you ran the command (your repo).
- **THEIA_ROOT** = the installed framework (`/opt/theia`).
- Bazel labels under `//platform/…` and `//services/…` build in **THEIA_ROOT**; your
  `//apps/…` build in your **WORKSPACE** against `@pero_theia` (wired via
  `local_path_override` + alias shims in `MODULE.bazel`).

You don't manage any of this by hand — it's set up by `theia init`. Just know that
`//apps/...` is *yours* and `//services/...` / `//platform/...` are *the framework's*.

## 2.4 The smoke test (optional, recommended)

The scaffold holds a placeholder application and a one-machine rig,
`manifest/apps/rig.py`, so you can prove the toolchain end to end on your box before
you have written any code:

```sh
artheia gen-fc system/apps/component.art          # C++ into apps/, proto into proto/
artheia gen-manifest system/apps/component.art manifest/apps/manifest.py
theia manifest apps                               # the rig → dist/manifest/
theia install apps                                # build, then stage into install/
theia start
```

`theia manifest` and `theia install` take the same `<target>`: the folder name under
`manifest/` (`apps` here). Neither has a default.

`theia start` brings up the supervisor (and the services, if you initialized
`--with-services`) on your local machine. In another terminal:

```sh
tdb apps          # the supervised process tree
tdb ps            # the flat Linux-ps view (PID/TID/name)
```

`theia start` runs in the **foreground** by default — its output streams to this
terminal and it blocks until you stop it. Stop it with `Ctrl-C` (a single batch
shutdown of all workers). To run it in the **background** instead (so the shell
returns), pass `-d` / `--detach` and bring it down later with `theia stop`.

The full list of what each verb reads and writes is in
[[Scaffold and Generate Reference|Scaffold-and-Generate-Reference]].

---

**You now have:** your own workspace, bound to the framework, with an empty
`system.apps` package and a working one-machine rig.

**Next:** [[Chapter 3 — Write your first application|Tutorial-3-First-App]], where
you fill `system/apps/` with a real Functional Cluster.

---

← [[1. Install the dev environment|Tutorial-1-Install]] · [[Tutorial index|Tutorial]] · [[3. Your first application|Tutorial-3-First-App]] →
