# Security alignment

What the code keeps of the [[security model|Security-Model]] today, what is missing, and the work that brings
theia, the ground station and colony in line with it. The gaps are published on purpose: a rule that is not kept
is listed here until a change closes it, and the line then moves to the first table.

> Read from the code on 26 December 2026 (theia, ground-station and colony at their main branches of that day).
> Nothing was run for this page. A line marked *reported* comes from a report on a running board and was not
> measured again.

## 1. What already keeps a rule

| rule | what is there | where |
|---|---|---|
| Z2 | Enrolment makes the board's key on the board and sends only a request that proves it. | colony `ansible/tasks/pki-enroll.yml` |
| A3 (part) | The signer writes a certificate's subject itself and checks the request's own signature and the key's strength. | ground-station `api/gs_api/routers/pki.py` |
| N3 | com on a deployed board serves mutual TLS or does not start; one table gives every call its role; debugging calls are off; a key service that does not answer means refusal, never plain text. | theia `services/com/impl/com_tls.hpp`, `com_authz.hpp` |
| U1 (part) | A board that colony provisions always has a key to verify updates with; a provisioning without one is refused. | colony `ansible/tasks/mender-client-common.yml` |
| Z1 | The release tools refuse a payload that carries a private key. | ground-station `tools/swp-publish.sh`, theia's release step |
| N2 | The VPN's rules: a board reaches the ground station and no other board. | colony `docs/tailscale-fleet-policy.hujson` |
| Z3 (base) | The key service knows keys by slot and can serve com a key that com never sees. | theia `services/crypto`, com's engine mode |
| U, 5th condition | A health gate and the way back after a failed update. | theia `platform/runtime/ota` |
| H2 | An operator's key is made on the operator's own machine. | ground-station `tools/operator-cert.sh` |

## 2. What is missing, most dangerous first

**Reaches every board of a fleet from the network**

| | gap | rule | where |
|---|---|---|---|
| 1 | The release key is a plain file that the publishing tool reads. There is no vault, no signer in front of the key, no person's signature behind a release, no spare. | A2, A4, A7, U1 | ground-station `tools/swp-publish.sh` |
| 2 | The web page adds the API key to every call it passes on: whoever reaches that port may deploy. One shared key stands for every caller. | N7, H1 | ground-station `web/`, `api/gs_api/auth.py` |
| 3 | The signer gives any role to any holder of that key, the ground station's own role included; with such a certificate com's provisioning call rewrites a board's identity. | A3 | ground-station `routers/pki.py`, theia com `Provision` |
| 4 | The CA lies in the API's own directory and is made at first use. There are no fleets: one CA and one release key for all boards. | A1, A2 | ground-station `routers/pki.py` |
| 5 | Colony's shell key is on every board for good, with root. | H5, H6 | colony `ansible/` |

Outside this list by decision: who may sign in to the update server and deploy from there. That access is
managed by those who operate the deployment (its firewall and its logins), not by this model (U10). What this
model owes is that a board installs only what its fleet's key signed, which is gap 1 here and the image's own
verify key.

**Reaches one board from a network it is on**

| | gap | rule | where |
|---|---|---|---|
| 6 | The firewall service is designed for default-drop and trusts everything that arrives from the VPN; on the board that was looked at it applied no rules (*reported*). com and the diagnostic server listen on every interface by default. | N1, section 7 | theia `system/services/fw`, `services/com`, `services/diag` |
| 7 | The configuration store has no login. Colony's provisioning sets it to the board only, but the task's own fallback and colony's end-to-end test open it on every interface, and the firewall's own list of open ports names it. A board provisioned before keeps the port in its stored list until it is provisioned again. Who writes there writes the firewall's rules and the place keys are read from. | N5, B6 | colony `ansible/tasks/etcd.yml`, theia fw |
| 8 | Diagnostics ask no proof: the server takes any tester, and writing a value is not gated. | N6, H4 | theia `services/diag` |
| 9 | com's provisioning call carries a private key and a VPN key over the wire. | Z2, P4 | theia com `Provision`, ground-station `enroll/` |

**Needs a foothold on the board, or the board in hand**

| | gap | rule | where |
|---|---|---|---|
| 10 | The message bus tells no caller from another, and the key service offers signing with a board's key on it. Every child of the supervisor runs as one user. A bus on a vehicle's Ethernet has no key. | Z3, B1, B3, N4 | theia `services/crypto`, the supervisor, colony `tasks/tipc-bearer.yml` |
| 11 | com reads the board's key as a file that a group can read; the mode in which com never sees the key exists and is not the one a deployed board uses. | Z3 | theia `platform/runtime/ota/theia-run.sh` |
| 12 | There is no `/security-zone`, no security engine and no platform trust interface: keys are files in several places, and the hardware provider is a stub. | section 4 | theia `services/crypto/impl` |

**No protection against time and going back**

| | gap | rule | where |
|---|---|---|---|
| 13 | No floor: an older signed release with a known hole installs. | U4 | theia `platform/runtime/ota` |
| 14 | Three roads install software: the update client's deployments, the second update manager with an unfinished signature check, and colony's packages by shell. | U3, U5 | theia `services/ucm`, colony `orchestrate.yml` |
| 15 | No trusted time: no guard was found that keeps a board from taking a clock that was set back. | I6 | theia `services/tsync` |
| 16 | People's certificates last 30 days; nobody proves who they are to the ground station. | I4, H1 | ground-station `routers/pki.py` |
| 17 | The ground station makes the key that lets a board join the VPN for one use and an hour, but its lifetime setting has no upper bound; the older enrolment client still defaults to a reusable key of 90 days; a second way to join reads a key from the configuration store. | P4, B4 | ground-station `vpn.py`, `enroll/tailscale_client.py`, theia `services/nm` |
| 18 | No lifecycle: nothing tells a manufacturing board from a production one; no release step; no register beyond the update server's list and the signer's log. A board certificate lasts 90 days and is renewed by shell. | P5, I3, P12 | all three |
| 19 | A board accepts another board's certificate as a caller of com's reading calls, and logs and traces need only that. | I2, N3 | theia `com_authz.hpp` |
| 20 | Settings that switch a check off are plain settings, and none of them asks what kind of unit it is on: an update that is not verified (`allow_unverified_ota` in colony's client setup, `--unsigned` in the publishing tool), a server that is not checked (`MENDER_INSECURE`, `--insecure` in the enrolment tools), com without its certificate check (`THEIA_COM_INSECURE`), development certificates let into a release (`--allow-dev-certs`), the health wait after an update set to nothing (`THEIA_OTA_HEALTH_WAIT_S=0`). Each is there for a bench; on a production unit each is a way round a rule. | U3, U5, N3, B4 | colony `tasks/mender-client-common.yml`; ground-station `tools/swp-publish.sh`, `mender/server/`; theia `com_tls.hpp`, `tools/theia.py`, `platform/runtime/ota/` |
| 21 | The command line carries a login for the release store as a fallback when none is given, the same in every checkout. The store's runtime plane is readable without a login by design (a board is protected by the release signature, not by the store), so who may WRITE there is what matters, and that login must not have a default. Who may sign in to a store that is deployed is outside this model, as for the update server (U10); a login written into a public source is not. | U1, U3 | theia `tools/theia.py`; ground-station `docker-compose.yml` |
| 22 | The persistence service loads a library that its caller names: `MigrateBulk` takes the path of a migration plugin and opens it inside the running service, and the service does not know who calls. Together with a bus that any local process can open, any process on the board can have code of its choice run as the persistence service, which holds the configuration of every other. By danger this stands with the open bus, not at the end of the list. | U3, U5, B1, B3 | theia `services/per/impl/PerManager_handlers.cc`, `migration_plugin.cc`; `system/services/per/package.art` |

## 3. The work, in the order to do it

Each item names its rule, what changes and how it is checked. An item is done when its check passes and its line
in section 2 has moved to section 1.

### Step 1: close what reaches every board (small changes)

| | where | change | check |
|---|---|---|---|
| G1 | ground station | The signer gives `rig` to a station only and never `gs` or `station` over the network; those two are made at the host. (A3) | A call with the API key that asks for `gs` is refused. |
| G2 | ground station | The web page stops adding a key for whoever reaches it; the people's door asks for a person's certificate. Every door binds to the fleet zone or the host. (N7, H1) | From a machine without a certificate, no call that changes anything succeeds. |
| T1 | theia | com refuses a board certificate as a caller; logs and traces need `operator`. (I2, N3) | A second board's certificate gets nothing from com. |
| T2 | theia | The provisioning call that carries a private key goes; its status read stays. (Z2) | The call is not in com's table. |
| C1 | colony, ground station | The configuration store listens on the board only, also where no value is given. The VPN key for joining is for one use and at most one day on every path; the VPN's own shell feature stays off (it is off today). (N5, P4, H7) | Nothing answers on 2379 from another machine; a used key does not join a second board; a lifetime above a day is refused. |

### Step 2: the security vault (ground station)

**State, 26 December 2026.** G3, G3a, G4, G4a, G5, G6, G8 and the log of G9 are written and accepted by both
reviews (the rules, and the code). They stand on branches and are on no public main yet, and nothing of them has
run on a ground station: the first trial is a host of its own for this purpose. Their lines in section 2 move when
that trial has passed. G7 (shell certificates) is not in this step. Two things this step does not do and says so:

- **A host with several fleets keeps some things once.** The catalog, the uploads, the distributions, the plans
  and the pins are the first fleet's, or the host's; the catalog's reads, the update server's list of deployments
  and com's views are not bound to a fleet. And who holds the host's door acts for every fleet on that host.
  **So fleets of different owners do not share a host.** Binding the rest is item G8a, below.
- **A station's run is a bearer's word for an hour.** Whoever holds a copy and comes first with a key of their own
  gets that unit's certificate; the station's own play is then refused, and that refusal is the alarm. A station's
  certificate can give any active unit of its fleet a new key, so a lost one is struck at once.

| | change | check |
|---|---|---|
| G3 | `/security-vault/<fleet>/` under a user of its own, with the signer as the one program that reads it; the CA and the release key move in; the API and the publishing tool hold no key. Fleets exist: every board belongs to one, with its own keys. (A1, A2, A8) | The API's user cannot read the vault; a release signed for fleet A is refused by a board of fleet B. |
| G4 | `people`: the fleet owner lists a person's public key and roles at the host. The signer gives a listed key a short certificate (7 days; `service` 1 day). (A9, H1, H2, I4) | A key that is not listed gets nothing; a listed one gets only its roles. |
| G3a | A fleet's CA has no end, as a board's certificate has none. A CA from before ends after ten years, and from that day every board is refused: its certificate is written anew with the far date for the same key at the host, and each board gets the copy in `trust/` by an ordinary signed update, well before. (I3, A6) | The fleet's state shows a CA's end; a board with the new copy and one with the old both pass until the old date. |
| G4a | Provisioning a board is a station's deed, not an operator's: the call that provisions an address and so gives it a board's certificate asks for the role `station` (until stations exist: the host's door). Today an operator can ask for it through the page, for any address. The page's own provisioning form goes (the product owner's decision): a browser cannot make a request that proves itself, so provisioning is a command with a station's certificate. (A3, P1, P2) | An operator's certificate provisions nothing; a station's does, and the enrolment is recorded under the worker's name. |
| G5 | A release is signed for a person with the role `release` who signs its checksum with their own key. (A4, U1, U2) | A request without that signature is refused, also from the ground station's own services. |
| G6 | The spare: made into `/security-vault-spare`, apart from the ground station; every board carries both public halves. (A7) | An update signed by the spare alone replaces the release key on a test board. |
| G7 | The shell key and shell certificates: for the listed key of a `service` person, one unit, 8 hours, logged. (H5) | A certificate for unit A opens nothing on unit B, and nothing after its end. |
| G8 | The register: unit, fleet, both public keys, the kind of zone, vehicle, lifecycle, state. The ground station and the update server serve a board only while it is active. (I3) | A revoked unit is refused at once by both. |
| G8a | What a host keeps once (the catalog, uploads, distributions, plans, pins, the update server's list of deployments, com's views) is bound to a fleet, or the guide forbids a second owner's fleet on the host and the host refuses to make one. (A2, I3) | An operator of fleet B reads and changes nothing of fleet A on the same host, by any call. |
| G9 | The vault's log of every signature; refusals from boards are received and shown. (B5) | Each check above leaves its line. |

### Step 3: the security zone and its engine (theia, colony)

| | where | change | check |
|---|---|---|---|
| T3 | theia | `/security-zone` with its layout; the platform trust interface (identity, kind of zone, lifecycle, service mode, floor, trusted time); an emulated backend on SoftHSM2 with one store per principal. (section 4, Z8, Z9) | The first scenario below runs on a board without hardware. |
| T3a | theia, the image | Named exception while the zone is emulated: the shell server's host key is a file of its own in the zone (`tokens/sshd/`, root only), not a key behind PKCS#11; it would need an agent before the first connection. (Z3) | The file is made on the board at enrolment and is readable by root only. |
| T4 | theia | The key service's software provider gives way to PKCS#11; private-key operations leave the message bus for a Unix socket that checks the caller's user; a deployed board's com never reads a key file. (Z3) | A process of another user is refused a key; no key file is readable by a group. |
| C2 | colony | Enrolment as the model's transaction: the board makes its keys in the engine, the station asks the signer as a station, the record is written, the unit is entered in the register and authorized at the update server; `trust/` comes from the fleet, not from a store at enrolment. (P1 to P4) | A board is served after enrolment with nobody accepting it by hand. |
| T5, C3 | theia, colony | Lifecycle: manufacturing, production, service mode, retired. Release to production removes colony's shell key and the debugging switches and is checked; after it a board changes by signed update only. Renewal at a service station. (P5, P12, P13, H6) | On a production board colony's key opens nothing; a renewal works only in service mode. |

### Step 4: networks, diagnostics, the bus (theia)

| | change | check |
|---|---|---|
| T6 | The firewall applies default-drop with the five zones; the VPN is a zone with its own short list; com, diagnostics and every other service bind to the zone they serve. (section 7, N1) | A scan from the public zone finds nothing; from the VPN only com. |
| T7 | The configuration store on a Unix socket of the platform's group; no secret in it; no value in it that names a program, a key, a check to skip or a public port. (N5, B4, B6) | The audit of every configuration field is written down and empty of such values. |
| T8 | Diagnostics on the cable and vehicle zones; certificate authentication (0x29) for the role `service`; anything that changes needs it and service mode. (N6, H4) | A tester without a certificate reads identification and nothing else. |
| T9 | Only the platform's users open the bus; a bearer on a network needs the bus key; the supervisor starts applications as another user. (B1, B3, N4) | A process of an application user cannot open the bus; a foreign device on the vehicle's Ethernet is not on it. |
| T9a | The persistence service loads a migration plugin only from the running release's own folder, by its name and never by a path, and only one that the release's verified list names; the call that migrates is the updater's alone. (U3, U5, B3) | A call that names a file outside the release is refused and leaves a line; a plugin that the release's list does not name is refused; a call from another program than the updater is refused. |

### Step 5: updates, time, events (theia)

| | change | check |
|---|---|---|
| T10 | One admission: every road installs only what the update client verified against `trust/release/`; the second update manager admits nothing else; no package by shell on a production board. (U3, U5) | Each road refuses an unsigned package. |
| T11 | The security version in every release and the floor in the engine. (U4) | A release below the floor is refused; a failed update still goes back. |
| T12 | Trusted time. (I6) | A board with its clock set back refuses a certificate that ran out. |
| T13 | Refusals as events that reach the ground station. (B5) | Each refusal above is seen there. |
| T14 | (theia, with colony and the ground station) No setting switches a check off on a unit whose lifecycle is `production`: each of the settings of gap 20 is read together with the lifecycle from the zone and refused there, with the refusal logged; on a `manufacturing` unit it works and says so at every start. The command line has no built-in login for the release store: without one it stops and says which variable is missing. (U3, U5, N3, B4) | On a production unit each setting of gap 20 changes nothing and leaves a line; a release with a development certificate is refused; the publishing tool refuses `--unsigned` for a fleet. |

## 4. The first scenario

It is the acceptance of steps 2 and 3 together, on a board without hardware (a Raspberry Pi or a virtual machine).

1. The board is flashed with an image of a development fleet: the emulated engine, the update client, the fleet's
   public keys in `trust/`, lifecycle `manufacturing`, no key.
2. On the cable the station starts the enrolment.
3. The board makes its `device`, `update` and `host` keys inside the engine.
4. The public halves and the certificate request go to the station; the station asks the fleet's vault; the board
   certificate comes back.
5. The station enters the unit in the register as emulated and authorizes its update client.
6. The board is released: the station's access is closed, the lifecycle is `production`.
7. The update client reaches the update server with its key in the engine and is served with nobody accepting it
   by hand.
8. A signed update installs. An unsigned one, one of another fleet and one below the floor are each refused, with
   the reason reported.
9. After the update and a restart the unit id, the keys, the certificates and the floor are what they were.

To be qualified before a step relies on it, not assumed: that the update client in use authenticates with a key
behind PKCS#11, and with which algorithm; that the shell server takes its host key from there.
