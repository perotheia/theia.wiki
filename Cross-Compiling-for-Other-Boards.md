# Cross-Compiling for Other Boards

Theia cross-compiles its C++ runtime (the supervisor) and its services to other
Linux targets — Raspberry Pi 4, Jetson Orin, BeagleBone AI-64 — and packs the
result as `.deb`s. This page lists the targets the repository ships, explains the
moving parts, and says what a new board needs.

## Targets shipped

One registry names every target: `rules/config/targets.bzl` (mirrored by
`_TARGETS` in `tools/theia.py`). A target is a **(CPU, distro) pair**, not just a
CPU: two aarch64 boards on different glibc versions need different sysroots, and
their binaries are not interchangeable.

| target | board / OS | how it is built | ABI key |
| --- | --- | --- | --- |
| `host` | the dev box (x86_64) | native | `amd64` |
| `noble` | x86_64, Ubuntu 24.04 | native, on a 24.04 box | `noble-amd64` |
| `jammy` | x86_64, Ubuntu 22.04 | native, on a 22.04 box | `jammy-amd64` |
| `rpi4` | Raspberry Pi 4, Debian 12 bookworm | cross: `setup_rpi4.sh` sysroot, `--config=rpi4` | `bookworm-arm64` |
| `jetson` | NVIDIA Jetson AGX, Ubuntu 20.04 focal | registered (`//rules/config:jetson`, `--define theia_target=jetson`); the repository has no sysroot script for it | `focal-arm64` |
| `orin` | NVIDIA Jetson Orin, Ubuntu 22.04 jammy | cross: `setup_orin.sh` sysroot, `--config=orin` | `jammy-arm64` |
| `ai64` | BeagleBone AI-64, Debian 13 trixie | cross: `setup_ai64.sh` sysroot, `--config=ai64`; needs an Ubuntu 24.04+ build host | `trixie-arm64` |

The sysroot scripts, what each one installs and why each suite was chosen are in
the repository's
[`third_party/sysroot/README.md`](https://github.com/perotheia/theia/blob/main/third_party/sysroot/README.md)
and in the header of each `setup_*.sh`.

## A note on the naming (`--config=rpi4` vs `--config=linux`)

These config names are convenient shorthands, but they conflate three
*independent* concerns. Read them as:

| Shorthand | Really means |
| --- | --- |
| `--config=linux` | **host build** — build *on* and *for* this machine (typically `host-amd64`) |
| `--config=rpi4` | **cross build** — build on the host, *for* a different target (`target-aarch64`) using an exchangeable rootfs + toolchain |

A cross-compile is the composition of **three exchangeable pieces** — the
"linux" and "rpi4" labels just bundle a particular choice of each:

| Piece | What it is | rpi4 example |
| --- | --- | --- |
| **1. Platform** | the target CPU + OS constraints Bazel selects on | `//rules/config:rpi4` = `cpu:aarch64`, `os:linux` |
| **2. Toolchain** | the cross-compiler (gcc triple) | `aarch64-linux-gnu-gcc` (apt: `gcc-aarch64-linux-gnu`) |
| **3. Sysroot (rootfs)** | the target's libraries + headers to link against | a Debian **bookworm** aarch64 rootfs at `third_party/sysroot/rpi4` |

**Same CPU family → same toolchain; only the sysroot changes.** The shipped
aarch64 targets share one toolchain (`//toolchains/aarch64_linux_gnu`); the
`--define theia_target=<name>` that `--config=orin` and `--config=ai64` set picks
the sysroot (`rpi4` is the default).

## What the debs contain

Two on-device packages per target:

- `theia-runtime` — the **supervisor** binary (`/opt/theia/bin/supervisor`) and
  `theia-migrate`: the runtime fabric an app system runs under.
- `theia-services` — the service daemons (`/opt/theia/bin/com`, `per`, `sm`, …).

Both are **headless** (no GUI), so desktop environments on the board (XFCE,
GNOME, …) are irrelevant to the build.

---

## Worked example: the BeagleBone AI-64 (Debian 13)

The **BeagleBone AI-64** (TI TDA4VM) is **aarch64** — the *same CPU family as the
Pi 4* — but it is built against its own **Debian 13 (trixie)** sysroot, not the
Pi's bookworm one.

### 1. Build the sysroot (once)

```sh
./third_party/sysroot/setup_ai64.sh
```

The sysroot lands at `third_party/sysroot/ai64`. That path may be a symlink to a
bigger disk; or set `THEIA_AI64_SYSROOT=<dir>` for both the script and the build.
The script needs `debootstrap`, `qemu-user-static` and the aarch64 cross gcc, and a
build host on **Ubuntu 24.04 or newer** (the 22.04 cross runtime is too old to link
against trixie).

### 2. Cross-compile against that sysroot

```sh
bazel build --config=ai64 //platform/supervisor/main:supervisor
file bazel-bin/platform/supervisor/main/supervisor      # → ELF ARM aarch64
```

### 3. Pack the `.deb`s

```sh
theia manifest services            # the framework's runtime rig
theia dist services --arch ai64
# → theia-runtime and theia-services arm64 debs under dist/debian/
```

`theia dist` on a runtime manifest builds both packages for each `--arch` given
(comma-separated for several). For the Pi 4 alone there is also
`./.github/scripts/build-rpi4-runtime-deb.sh`, which packs just the supervisor
into `dist/debian/theia-runtime/theia-runtime_<version>_arm64.deb`.

## Adding a board

An **aarch64** board on another distro reuses the toolchain and needs its own
sysroot and a name:

1. **Registry** — one entry in `rules/config/targets.bzl` and the same entry in
   `_TARGETS` in `tools/theia.py` (the two are kept in lockstep).
2. **Platform** — a `platform()` and a `target_<board>` setting in
   `rules/config/BUILD.bazel` (copy the `ai64` stanzas).
3. **Sysroot** — a `third_party/sysroot/setup_<board>.sh`, and a branch for it in
   `toolchains/aarch64_linux_gnu/` (`rpi4_sysroot.bzl` and the `sysroot` select in
   `BUILD.bazel`).
4. **Shorthand** — a `build:<board>` block in `.bazelrc`.

## Targeting a *different CPU family* (Pi Zero, RISC-V…)

A non-aarch64 board needs all three pieces, not just the rootfs:

1. **Platform** — add a `//rules/config:<board>` with the right `cpu:` constraint
   (copy the `rpi4` stanza in `rules/config/BUILD.bazel`).
2. **Toolchain** — add a `toolchains/<triple>/` mirroring
   `toolchains/aarch64_linux_gnu/` with that board's cross-gcc triple (e.g.
   `arm-linux-gnueabihf` for armv7, `riscv64-linux-gnu` for RISC-V), and
   `register_toolchains` it in `MODULE.bazel`.
3. **Sysroot** — a Debian rootfs for that arch, as above.

Then `bazel build … --platforms=//rules/config:<board>`.

## Status / scope

- **Not in CI.** The release pipeline ships amd64 (22.04/24.04) debs; board debs
  are a user-driven cross-compile (the rootfs is large + board-specific). This
  page is the recipe.
- **No AF_TIPC under qemu.** `qemu-aarch64-static` runs the binary but doesn't
  emulate TIPC sockets — the full supervisor↔FC smoke needs the real board.

See also: [[Deployment + Serialization|Deployment-Manifest-Generation-and-Serialization]],
[[Tutorial]].
