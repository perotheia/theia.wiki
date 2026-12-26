# Updates over the air

How new software reaches a board that is already in the field, who does which part, and what happens
when it goes wrong. This page is the overview; the full text is in the repository,
`platform/runtime/ota/README.md`, and that file is right where the two differ.

Who may sign an update, what a board checks before it installs one and why there is no way down are rules of
the [[security model|Security-Model]] (section 8); this page describes the mechanism that keeps them.

## Who does what

| Part | What it does | What it does not do |
|---|---|---|
| **Mender** (server and the client on the board) | brings a package to a board, calls the steps of the update in order, reports the result to the server | it knows nothing of releases, trees or processes |
| **`theia-update`** (C++, part of `theia-runtime`) | everything that happens on the board: judges the package, lays the release, switches, restarts the supervisor, checks, keeps it or goes back; writes a record of each step | it never talks to a server |
| **`per` and the vehicle's store (etcd)** | hold each board's record under `update/<machine>-<number>`, so that others can follow an update | the update never waits for the store and never fails because of it |
| **`ucm`** | only for a vehicle with several boards: lets all of them keep a release, or takes all of them back | it installs nothing ([[AUTOSAR-ucm]]) |
| **The supervisor** | starts what the board's own files declare: the release's `executor.json`, then the extra tree files under `/usr/lib/theia/tree.d` | it fetches nothing and decides nothing about versions |
| **The ground station** | the operator's page: makes the Mender deployments, and for a vehicle opens the update with `ucm` first | see the ground-station repository and its wiki |

Mender's two update modules, `theia-swp` and `theia-release`, are a few lines of shell that call
`theia-update` with their own name. `theia release --s3` ships them with the launcher `theia-run.sh`, and
colony puts them on every board ([[Fleet-Deployment-Colony]]).

## What is updated

There are no A/B partitions. A release is a folder `/opt/theia/releases/<version>/`, and the link `current`
names the one that runs; `theia-update` is the only writer of `current` and `previous`.

| Type of package | What it is | Made by |
|---|---|---|
| `theia-swp` | a software package: its own programs, its tree and `app.json`, laid over the runtime's services | `theia release-swp` |
| `theia-release` | a whole release: `bin/`, `lib/`, `config/` | `mender/artifact/build-artifact.sh` of the ground-station repository |

The board's own runtime becomes its first release once, when colony installs it (`theia-update first`).
A package says which runtime it needs (`requires_runtime`, major and minor), and a board whose runtime
does not fit refuses it at once: the runtime comes first.

## The steps on a board

| Mender's step | `theia-update` |
|---|---|
| `ArtifactInstall` | judge the package, lay the release beside the running one, switch `current`, restart the supervisor, **check** |
| `ArtifactCommit` | write down that it stays. Nothing is checked here |
| `ArtifactRollback` | back to the former release, and the same check on that one |
| `Cleanup` | old releases go, except `current`, `previous`, the runtime's and the three newest of the others |

Before each step the record `/var/lib/theia/update/record.json` is written: the package, where the board
came from, the step (`judging`, `laying`, `switching`, `checking`, `checked`, `done`), the result and the
reason. After a power cut the record decides what the way back has to do.

| Result | Meaning |
|---|---|
| `good` | kept |
| `refused` | nothing was changed on the board, no service noticed |
| `back` | it failed; the former release runs and was checked |
| `back failed` | the former release is not well either: a person is needed |

## What is refused before anything is switched

- a name that is not one plain path component; the release that runs now; a package called `runtime-*`;
- an archive that holds anything but plain files and folders, an absolute path or a `..`, or is damaged;
- a runtime that does not fit;
- a tree that cannot be read, that starts a program which is not in the release, or that is for another
  machine.

No package that theia builds carries a private key: one scanner (`tools/no_keys_gate.py`) fails every
packaging command that would put one in.

## The check after the switch

Within `wait_s` the board's supervisor answers, and every permanent process the release starts keeps its
process id for `stable_s`. Then the release's own `health` program runs, if it has one; `0` means healthy.
What fails is named in Mender's log and in the record, and the board goes back.

The times are 60, 10 and 10 seconds. A package may ask for more in its `gate` (up to 300, 60 and 60), and
a lab may set them by variables ([[Environment-Variables]]); `THEIA_OTA_HEALTH_WAIT_S=0` switches the check
off and is never for a board of a fleet.

A package with a `migration/` folder has the settings migrated before the switch and restored on the way
back ([[Configuration-and-Migration]]).

## Several boards that keep a release together

A package made with `theia release-swp … --together` is laid only while `ucm` has an update open in which
this board stands with this release. After its check the board **holds** and asks every five seconds;
it commits on `ucm`'s `go` and goes back on `back`, or by itself after 30 minutes without a word. `ucm`
says `go` when every board holds a checked release, or a person does where the vehicle is set to wait for
one. One window is left: power that goes between a board's `go` and its commit leaves that board on the
former release while the others kept the new one; the update ends as `broken`, naming the board, and a
person decides. The whole of it is on [[AUTOSAR-ucm]].

## Plugins and updates

A plugin does not change the release's tree. What it runs is one file,
`/usr/lib/theia/tree.d/<name>.json`: a group of workers that the supervisor starts after the base tree.
`theia-tree reload` makes the running supervisor look again: a new file starts its group, a changed one
is restarted, one that is gone is stopped. `theia-tree reload --check <name>` answers whether the group's
processes then ran for ten seconds without a restart. A supervisor that starts anew reads the same folder,
so the plugins of a board come back with it.

A plugin's file lies outside the release, so it outlives an update: the supervisor that starts with the
new release, or with the former one on the way back, reads the folder again and starts the group. A test
holds that (`plugins_stay` in `platform/runtime/ota/test/test_theia_update.py`). Two things to know:

- The check after an update looks at the release's own programs only. A plugin that does not run with the
  new release does **not** send the update back: look with `theia-tree list`.
- A name or a TIPC address that the new release has itself is taken: the plugin's file is then refused,
  with the reason in the supervisor's log and in `theia-tree list`.

A program that stood in the former release's own `executor.json` and is not in the new one is gone; the
update names it (`WARNING: runs with …`).

**Not built yet:** an update that *brings* a plugin. `theia-update` lays no file in that folder.

## Trying it by hand

On a board: `mender-update install X.mender`, then `mender-update commit` or `mender-update rollback`.
`theia-update record` prints what the store has for this board. The test that runs real supervisors in
temporary folders is `platform/runtime/ota/test/test_theia_update.py`.
