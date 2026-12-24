[[Tutorial index|Tutorial]] · [[2. Scaffold a workspace|Tutorial-2-Workspace]] →

---

# Chapter 1 — Install the dev environment from `.deb` packages

Theia ships as a set of **independent Debian packages** under `/opt/theia`, the way
ROS 2 ships under `/opt/ros/<distro>`. You install it on a fresh machine, source one
script, and then work in your **own** workspace — without vendoring any of Theia
into your repo.

## 1.1 The package set

There are four audiences; you pick the packages for the role you're playing. The cut
follows one rule: **a machine that only RUNS Theia gets binaries and nothing else**;
everything build-time lives in a matching `-dev` package.

| Audience | Install | Gets |
| --- | --- | --- |
| **Run-only target** (a board) | `theia-runtime` `theia-services` | supervisor + service binaries + libs. **Zero build files.** |
| **App developer** (you, now) | + `theia-framework` `theia-runtime-dev` `theia-services-dev` `theia-system-dev` | the above + the `artheia` CLI, runtime headers, protos, the `.art` tree, the Python manifest |
| **Test author** | + `theia-rf` | the `rf_theia` Robot Framework harness |
| **Operator** | + `theia-tools` *(Ubuntu 24.04)* | the supervisor-GUI + `rtdb` |

The dependency DAG is clean and acyclic — `theia-framework` is the root, the `-dev`
packages `Depends:` their run-only counterpart:

```
theia-framework  (artheia wheel + bazel rules + setup.sh; Architecture: all)
   ├─► theia-runtime         supervisor binary                  ← run
   │      └─► theia-runtime-dev   runtime src/hdrs + proto + .art    ← build
   ├─► theia-services        the service binaries                ← run
   │      └─► theia-services-dev  service protos + .art + py manifest ← build
   ├─► theia-tools           GUI + rtdb (need com's gRPC; 24.04) ← operate
   └─► theia-rf              rf_theia harness (Architecture: all) ← test
```

## 1.2 Where to get the `.deb`s

If you have the Theia source checkout, you build the package set yourself with one
verb (this is what a release engineer runs):

```sh
# from the theia checkout, with the workspace venv on PATH
PATH="$PWD/.venv/bin:$PATH" theia build-debs         # → dist/debian/*.deb
```

`theia build-debs` builds the whole package set (framework, runtime, services, test
harness) and drops the `.deb`s under `dist/debian/`. It takes no target and pushes
nothing. Cross-arch builds:

```sh
theia build-debs --arch host,rpi4    # several platforms in one go (default: host)
theia build-debs --distro ubuntu24   # on a 24.04 box
```

> Three verbs, three jobs. `theia build-debs` builds the development packages you
> install here. `theia dist <target>` builds what one rig gets, from a serialized
> manifest. `theia release <target>` builds the runtime plane for a target and pushes
> it to S3; without a target it refuses and names `build-debs`. See Chapter 5 for the
> deploy chain.

Otherwise your team publishes the `.deb`s to an apt repo or a shared drive — get
them from there.

## 1.3 Install — the app-developer set

You're the app developer, so install the framework + runtime + services + their
`-dev` packages. `dpkg`/`apt` handle the ordering from the `Depends:` DAG. The
`.deb`s land under `dist/debian/<pkg>/` (one subdir per package), so `cd` there
and reference each by its subdir:

```sh
cd dist/debian        # or wherever your .deb files are
sudo apt install \
       ./theia-framework/theia-framework_*_all.deb \
       ./theia-runtime/theia-runtime_*_amd64.deb \
       ./theia-runtime-dev/theia-runtime-dev_*_amd64.deb \
       ./theia-services/theia-services_*_amd64.deb \
       ./theia-services-dev/theia-services-dev_*_amd64.deb \
       ./theia-system-dev/theia-system-dev_*_amd64.deb
```

The debs stage the framework under `/opt/theia`: the `theia` launcher +
service/supervisor binaries in `/opt/theia/bin`, the bazel rules, and the
`artheia` **wheels** under `/opt/theia/wheels` (Theia does not own your Python —
it ships artheia as a wheel for you to install into your *own* venv, next).

## 1.4 Activate Theia — `source setup.sh`

Just like ROS 2's `setup.bash`, sourcing Theia's `setup.sh` puts the toolchain on
your `PATH` and exports the environment your workspace needs. It is a single
POSIX file — the same `source` line works from bash, zsh, or a plain `sh`:

```sh
source /opt/theia/setup.sh
```

This:

- prepends `/opt/theia/bin` (the `theia` launcher + the staged
  service/supervisor binaries) to `PATH`,
- exports `THEIA_ROOT=/opt/theia` (the framework prefix the toolchain resolves
  against).

It does **not** touch `PYTHONPATH`: `artheia` lives in your venv (next step),
and the framework's services manifest is loaded by path from `$THEIA_ROOT/
manifest/` — so nothing generic lands on your global import path.

Add the `source` line to your `~/.bashrc` (or `~/.zshrc`) so every new shell has
Theia ready.

> **Working from a source checkout instead of the deb?** The source tree ships the
> equivalent `env.sh`. From your workspace, `source ../theia/env.sh` does the same
> thing the deb's `setup.sh` does — plus it exports `THEIA_TRACE_DECODER_PATH`
> from the in-tree decoders. (The deb sets that per-workspace once you build your
> app's trace decoder; see Chapter 7.) Everywhere this tutorial says
> `source /opt/theia/setup.sh`, a source-checkout user reads `source
> ../theia/env.sh`.

## 1.5 Install `artheia` into your venv

Theia does **not** own your Python — the deb ships `artheia` (and the `rf_theia`
harness) as **wheels** under `/opt/theia/wheels`. Create a venv in your workspace
and install them from there:

```sh
python3 -m venv .venv && source .venv/bin/activate
pip install --find-links /opt/theia/wheels artheia rf-theia
```

`--find-links /opt/theia/wheels` resolves artheia + all its deps **offline** from
the bundled wheels (no PyPI needed). Re-`source /opt/theia/setup.sh` if you
opened this venv in a fresh shell. Keep this venv active whenever you run
`artheia`/`theia` in the chapters that follow.

## 1.6 Verify the install

```sh
theia --help                 # the launcher resolves; lists the verbs
artheia --version            # the .art toolchain is in your venv
ls /opt/theia/bin            # theia + supervisor + com per sm ucm log shwa …
```

If `theia --help` prints a verb list and `artheia --version` prints a version,
you're ready.

## 1.7 From a source checkout: what the machine needs

The debs carry built binaries. A source checkout (the note in 1.4) builds them
with Bazel on your machine and runs them there, so the machine needs three
things the debs would otherwise bring or hide.

**Build packages.** This is the set CI installs before it builds the services
(`.github/workflows/selftest.yml`):

```sh
sudo apt-get install -y --no-install-recommends \
    build-essential cmake pkg-config \
    libboost-system-dev libboost-thread-dev libboost-random-dev \
    libssl-dev libprotobuf-dev protobuf-compiler \
    libgrpc++-dev protobuf-compiler-grpc libabsl-dev \
    libcpprest-dev libnftables-dev \
    libmnl-dev libnl-3-dev libnl-route-3-dev
```

`bazel build //services/...:all` builds every target under `services/`, which is
more than CI builds, and needs on top of that set:

| Package | For |
| --- | --- |
| `libacl1-dev` | the `ara::rds` library links `-lacl` (`services/rds/transport/BUILD.bazel`) |
| `libiceoryx-binding-c-dev`, `libiceoryx-posh-dev` and the iceoryx base library (`utils` in iceoryx 1.x, `hoofs` in 2.x) | the `ara::rds` transport |
| `libbpf-dev`, the system `clang`, `bpftool` | the eBPF program of `idsm` (`services/idsm/bpf/BUILD.bazel`); the `idsm` service itself builds without them unless you pass `--define theia_ebpf=on` |

This build needs no nanopb package: it has its own.

**The TIPC kernel module.** Every node talks over TIPC, so load the module
before `theia start`:

```sh
sudo modprobe tipc     # where the module is missing: sudo apt-get install linux-modules-extra-$(uname -r)
```

**etcd, for `per`.** `per` keeps configuration in etcd and connects to
`127.0.0.1:2379` (the default of its `etcd_endpoint` param). `theia start`
does not start an etcd. On a development machine run one yourself; your own
user is enough:

```sh
etcd --data-dir ~/etcd-data \
     --listen-client-urls http://127.0.0.1:2379 \
     --advertise-client-urls http://127.0.0.1:2379
```

Without an etcd `per` stays up, logs that etcd is not answering and retries;
until it answers, reads and writes of configuration are refused as unavailable.
To leave `per` out of a local stack instead, see
[[Chapter 9, section 9.13|Tutorial-9-Advanced]].

The `rds` service starts the iceoryx broker, `/usr/bin/iox-roudi`, and so needs
the iceoryx runtime package and a pool configuration: see [[rds|AUTOSAR-rds]].

---

**You now have:** the Theia dev environment installed from `.deb`, `setup.sh`
sourced, `artheia` installed into your venv, `theia`/`artheia` on your `PATH`.

**Next:** [[Chapter 2 — Start a new workspace|Tutorial-2-Workspace]], where you
scaffold *your own* repo against this installed framework.

---

[[Tutorial index|Tutorial]] · [[2. Scaffold a workspace|Tutorial-2-Workspace]] →
