# ucm — Update and Configuration Management

← back to **[[AUTOSAR]]**

## What ARA defines

`ara::ucm` is the platform's OTA/update agent — the "app-store manager." It
installs/updates/removes **Software Clusters** (executables + config + manifests,
treated as one atomic unit) and runs each update through a defined state machine
(transfer → verify → activate → confirm or roll back), coordinating with
Persistency and State Management.

## Our adaptation

Theia's `ucm` is an on-device update agent built around **release directories +
symlink switching — NOT A/B partitions**.

- The on-device FSM: `IDLE → DOWNLOADED → VALIDATED → STAGED → INSTALLING →
  RESTARTING → VERIFYING → ACTIVE → ROLLBACK` (split across a control front
  `UcmDaemon`, the executor `UcmGate`, and the FSM `UcmFsm`). When an update needs a
  confirmation, `VERIFYING` goes to `PROVISIONAL` first: installed and running but
  unconfirmed, until a remote Confirm makes it `ACTIVE`, or a Cancel or the confirm
  deadline rolls it back.
- **Release-dir model**: `/opt/theia/releases/<ver>/` + `current` / `previous`
  symlinks, atomic `rename(2)` switch. FULL = re-aim `current`; PARTIAL = swap one
  FC's binary + restart just it. **PHM-health-gated rollback** in seconds.
- **An update that Mender brings does not pass through UCM.** The bytes arrive via
  **Mender**, whose modules (`theia-swp`, `theia-release`) call `theia-update` of the
  runtime: it judges the payload, lays the release, switches `current`, restarts the
  supervisor, checks, and goes back by itself (`platform/runtime/ota/README.md`). The
  state script that handed an install to UCM (`RequestUpdate`) is gone. UCM's own
  lifecycle on this page is used only when a vehicle campaign asks for it; it is being
  replaced by a UCM that coordinates several boards and installs nothing itself.

We keep ARA's atomic-Software-Cluster + state-machine + rollback model and drop the
A/B-image assumption for a release-dir+symlink scheme that fits a POSIX/systemd box
and a stock Mender client.
