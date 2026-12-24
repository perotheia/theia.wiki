# vucm — Vehicle Update and Configuration Management

← back to **[[AUTOSAR]]**

## What ARA defines

`ara::vucm` is the **fleet/vehicle-level** counterpart to UCM: campaign
management, rollout policies, dependency resolution, and approval workflows that
orchestrate updates across many ECUs/vehicles. Where UCM is "update this machine,"
VUCM is "roll out this version to this group, in phases, with sign-off."

## Our adaptation

Theia's `vucm` is an **on-device, fleet-facing campaign orchestrator**: `vucm`
decides *what* to install, `ucm` decides *how*.

- **Two nodes**, the shape `ucm` and `sm` use: `VucmCampaign`, the campaign state
  machine, and `VucmGate`, its only ingress — it serves `VucmCtlIf` and receives the
  SM state, the network state and the PHM health.
- **A campaign** runs `IDLE → PLANNING → AUTHORIZING → INSTALLING → CONFIRMING →
  AWAITING_COMMIT → VALIDATING → DONE`, or `ROLLBACK` when a step fails. It is
  gated on the vehicle state (SM) and on health (PHM), then drives the boards' `ucm`
  (`RequestUpdate`). `CONFIRMING` is the vehicle half of a two-phase commit: `vucm`
  waits until every board's `ucm` is `PROVISIONAL`, so that all boards are confirmed
  together or all are cancelled.
- **Mender server** = the OTA transport + campaign engine on the fleet side:
  deployment groups, phased rollout, status.
- **Ansible controller** = the provisioning campaign surface (agentless SSH push;
  no on-rig convergence agent); see [[Fleet Deployment|Fleet-Deployment-Colony]].

We keep ARA's "fleet campaign vs. device agent" split; the fleet side is
off-the-shelf Mender + Ansible instead of a bespoke VUCM stack — deliberately
pragmatic, and not a certified VUCM.
