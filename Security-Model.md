# Security model

This page is the one place where Perotheia's security rules are stated: what is protected, from whom, who trusts
whom and by which key. It covers the three parts of a fleet: the software on a board (theia), the fleet tools
(colony) and the ground station. The other pages describe mechanisms ([[Updates over the air|Updates-Over-The-Air]],
[[Fleet Deploy|Fleet-Deployment-Colony]], the [Fleet VPN](https://github.com/perotheia/colony/wiki/Fleet-VPN), the
[ground station's setup](https://github.com/perotheia/ground-station/wiki/Setup)). Where one of them disagrees with
this page, this page is the rule and the other page is to be mended.

> Version 0.8, 26 December 2026. This page states what must hold. It does not claim that the code keeps every
> rule today: what the code keeps and what is missing is on the page [[Security alignment|Security-Alignment]],
> and a rule that is not yet kept is work to do, not a reason to change the rule.

A product built on Perotheia adds its own people and data: who owns the vehicle, which personal data is kept. It
does so in its own document, by reference to this one. It may add rules; it may not remove one.

The rules are numbered (A = authorities, Z = security zone, I = identities, P = provisioning, N = networks,
U = updates, B = on the board, H = people) so that a review can name the rule a mechanism keeps or breaks.

Words used here: a **board** is one computer (a "rig" in the fleet tools). A **vehicle** is one board, or several
that share a bus. A **fleet** is a group of vehicles under one set of keys. The **ground station** manages one
fleet or several. A **station** is a machine that works on boards over a cable: the provisioning station gives a
new board its identity, a service station renews it.

Two places hold keys, and they have names:

| | where | holds |
|---|---|---|
| the **security vault** | on the ground station, `/security-vault` | each fleet's own private keys |
| the **spare vault** | apart from the ground station, `/security-vault-spare` | each fleet's spare key |
| the **security zone** | on every board, `/security-zone` | that board's own private keys and the fleet's public ones |

## 1. What is protected, and from whom

| protected | losing it means |
|---|---|
| what the vehicle does at software's command | someone else moves, heats, unlocks or stops something |
| the software a board runs | the board does what an attacker wrote |
| a board's keys | someone else is that board to the fleet |
| a fleet's keys | someone else is the fleet to every board of it |
| what a board stores (configuration, logs, a product's personal data) | it is read or changed by the wrong party |
| the board's ability to work and to be updated | a bad update or a lock-out takes the vehicle out of use |

Who is assumed to try:

| | attacker | reach |
|---|---|---|
| T1 | someone on a public network the board joins (Wi-Fi, mobile data) | packets to and from the board |
| T2 | someone with a cable for a short time (service port, the vehicle's own Ethernet) | a port inside the vehicle |
| T3 | someone who holds the board or its storage | every byte on it, at leisure |
| T4 | an application on the board that has been taken over | whatever that process may do |
| T5 | another board of the fleet that has been taken over | that board's keys and network place |
| T6 | whoever takes over a service of the ground station (its web page, its API, the update server) or its network | every online function of the fleet |
| T7 | whoever takes over a build machine | the content of a build |
| T8 | a person with a rightful access that leaked or is misused (operator, technician, factory worker) | that person's credentials |
| T9 | the provider of the VPN | who is a member of the VPN |
| T10 | whoever becomes root on the ground station's host | the vault |

Not promised: an emulated zone does not keep a board's keys from T3, and an emulated vault does not keep a
fleet's keys from T10 (sections 3 and 4 say what holds instead, and what hardware adds). Jamming and other denial
of the radio are outside this model.

## 2. Five principles

1. **Authorities are separate.** Who says that software is genuine, who says which vehicle gets it, who says that
   a board is genuine and who lets a person in are four decisions, taken by four parties with four keys.
2. **One key, one purpose, one holder.** A private key is made where it is used and never leaves that place.
3. **A network is never an identity.** Nothing is allowed because of where it came from. A VPN, a cable or the
   loopback interface decide what can be reached, never what may be done.
4. **Closed when in doubt.** A missing key, certificate or rule refuses; it never opens. No development path
   exists in a production board.
5. **One part will fall.** Each part is built so that its fall costs that part, not the fleet (section 11).

## 3. Fleets, the security vault and a fleet's keys

The ground station groups boards into **fleets**. Each fleet has its own keys, and a board belongs to exactly one
fleet. A fleet's private keys live in the ground station's **security vault**.

```
/security-vault/                    owned by the vault's own user; no other service of the ground station reads it
  <fleet>/ca                        the fleet's certificate authority
  <fleet>/release                   the fleet's signing key for updates
  <fleet>/shell                     the key that signs shell certificates
  <fleet>/people                    the people of the fleet: name, roles, each one's own public key (their shell key)
  <fleet>/log                       every signature the vault gave: what, for whom, when
```

| key | signs | a board holds its public half as | if it is stolen |
|---|---|---|---|
| **fleet CA** | certificates: boards, stations, the ground station's services, people | `trust/fleet-ca.crt` | false boards, false people; struck and replaced by an update (A6) |
| **release key** | every update a board installs, whole images and parts alike | `trust/release/` | what it signs a board runs; the spare removes it (A7) |
| **shell key** | the rare certificate that opens a shell on one board (H5) | `trust/shell-ca.pub` | a shell on any board the thief can reach, until an update removes the key |
| **spare release key** | the update that replaces any of the three | `trust/release/`, beside the working key | it is not in the vault (A7) |

The vault is one program, the **signer**, and its files. Nothing else on the ground station holds a key: the web
page, the API, the update server and the fleet tools ask the signer, and the signer decides by who asks.

| who asks the signer | proves itself by | may receive |
|---|---|---|
| a provisioning or service station | its `station` certificate | a board certificate, for a unit on the production list (P3) or one in the register (P12), role `rig` only |
| a person of the fleet | the key listed for them in `people` | their own short certificate for ONE role that is listed for them; a person with two roles holds two certificates |
| a person with the role `release` | their own signature over the artifact's checksum, made with the key listed for them (the role gives no certificate) | the release key's signature on that artifact |
| a person with the role `service` | their certificate, a maintenance request naming one unit | a shell certificate for that unit (H5) |
| the fleet owner, at the host itself | being at the host | a new fleet; the ground station's and the stations' certificates; a change to `people` |

- **A1.** A fleet's keys are its own. What one fleet's keys sign, a board of another fleet refuses. A development
  fleet and a production fleet are two fleets.
- **A2.** A fleet's private keys exist in the vault and nowhere else: not in the ground station's other services,
  not on a build machine, not on a station, not on a board. The spare is the one exception (A7).
- **A3.** The signer gives each caller its own kind and nothing else (the table above). It decides by what
  the caller itself proves, never by which service carried the request; a service or a station may renew its
  own certificate with the one it holds, while that one is not struck. A station cannot obtain a
  person's certificate; a service of the ground station cannot obtain a release signature; nobody obtains a
  certificate for a role that `people` does not list for them.
- **A4.** A release is signed because a person with the role `release` signed for it with their own key. The
  ground station's services decide which vehicle gets which release; they cannot make one (U1).
- **A5.** A board pins the fleet CA, never a single server's certificate. The update server's and the ground
  station's TLS certificates come from the CA and are replaced without touching a board.
- **A6.** A key or a certificate that has fallen is struck by an update that a release key signs: it replaces
  the file in `trust/` or adds a serial to `trust/revoked`, and a board refuses what is struck. No service of the
  ground station strikes or restores anything on a board by itself.
- **A7.** **The spare.** Every board trusts two release keys: the working one in the vault, and a spare. The
  spare's private half is made and kept in the **spare vault**, `/security-vault-spare`: a store apart from the
  ground station, on a medium that the fleet owner attaches only for the recovery and keeps locked away
  otherwise. If the vault falls, the spare signs the update that replaces the CA, the release key and the shell
  key on every board. It is the one key of a fleet that is not in the vault, and the reason a fallen vault does
  not end the fleet. A spare that lies beside the vault on the same running host falls with it.
- **A8.** The vault is **emulated by a directory** until the ground station has the hardware (a hardware
  security module): the same signer, the same rules, a weaker promise. Whoever is root on the ground station's
  host (T10) has an emulated vault's keys; with hardware they could sign while they hold the host, and not take
  a key away. A production fleet's vault is not on a machine that developers use.
- **A9.** **The fleet owner keeps the vault.** Each fleet has an owner: a rental company for its cars, for
  example, or the representative who maintains a person's own car. The owner makes the fleet, lists its people
  and their keys, and holds the spare. Nobody else changes `people`, and the ground station's services cannot.

## 4. The security zone of a board and its engine

The **security zone** is the place on a board that holds its private keys, the fleet's public keys that it
trusts, and its security state. It is reached through one interface, the **security engine**, whatever stands
behind it. On a board with the hardware (a secure element, a TPM, a keystore in a trusted execution environment)
the zone is that hardware. On a board without it, such as a Raspberry Pi, the zone is **emulated by a directory,
`/security-zone`**: the same engine, the same keys, the same policies, a weaker promise.

```
/security-zone/                its own partition where the board has partitions; no update carries it
  id/unit                      the board's unit id                              public
  id/lifecycle                 manufacturing | production | retired             changed through the engine only
  tokens/<principal>/          the emulated engine's key store, one per user that may hold keys
  certs/<key>.crt              the certificates that go with the keys           public
  trust/fleet-ca.crt           the fleet's CA                                   root-owned, read-only
  trust/release/*.pem          the release key and the spare (public halves)    root-owned, read-only
  trust/shell-ca.pub           the key that signs shell certificates (public)   root-owned, read-only
  trust/revoked                serials of certificates to refuse                root-owned, read-only
  state/                       the engine's counters and its trusted time       changed through the engine only
```

### 4.1 The engine's interface

Programs use standard interfaces for keys and cryptography. Perotheia defines only what those standards do not
cover.

| group | what a caller can do | interface |
|---|---|---|
| keys | make a key inside the zone, read its public half and its policy, list, destroy; no call returns a private key | PKCS#11 |
| operations | sign, verify, encrypt, decrypt, agree on a secret, compute a MAC, draw random numbers | PKCS#11, and OpenSSL through its provider |
| protected storage | keep a small secret that is not a key (a token, a passphrase) for one principal; read it back as that principal; delete it | PKCS#11 data objects |
| identity | the unit id, what the zone can do and of which kind it is (hardware or emulated), the lifecycle state, the certificate chain | the platform trust interface |
| integrity | whether the start was verified, the measurements of it, a signed answer to a challenge (attestation), the security version | the platform trust interface |
| no way down | read a counter that only rises; read and raise the lowest security version an update may have | the platform trust interface |
| lifecycle | begin and end provisioning, enter and leave service mode, retire | the platform trust interface |

- **Z8.** The platform trust interface is small and the same on every backend. Its calls that change something
  (lifecycle, raising a floor, destroying a key) are for root's named programs only, and each transition out of
  `production` needs an authorization signed in the vault: an ordinary program cannot ask for it at all.
- **Z9.** The zone says of which kind it is, and the register records it (I3). A fleet decides which kinds it
  admits; a production fleet admits no emulated zone. An emulated zone answers an attestation truthfully: "emulated".

### 4.2 The keys and their policies

A key is more than its bits: its policy says who may do what with it, and the engine enforces the policy.

| key | algorithm | made | may leave | operation | the one principal that may use it |
|---|---|---|---|---|---|
| `device` | EC P-256 | in the zone, at enrolment | never | sign | the key service, for com's TLS |
| `update` | EC P-256, as far as the update client supports it | in the zone, at enrolment | never | sign | the update client |
| `host` | as the shell server supports | in the zone, at enrolment | never | sign | the shell server |
| `vpn` | the VPN's own | by the VPN client, when the board joins | never | the VPN's own | the VPN client |
| `bus` | the kernel's (only with more than one board) | at vehicle assembly, brought sealed for this board | never again | encrypt the bus | the kernel's TIPC encryption |
| product keys and secrets | as declared | by the product's procedure | per its policy | per its policy | the one user the product names |

- **Z1.** Nothing of the zone is ever in an image, an update, a backup, a log, a trace or the configuration store.
  A build and a release tool refuse a payload that carries a private key.
- **Z2.** A private key is made inside the zone, by the board. No interface gives one back. The exception for a
  board that cannot be reached at enrolment is P6.
- **Z3.** That a program may use one key never means that it may use another. The engine tells callers apart by
  their operating system user. Platform services reach their keys through the **key service** (the crypto
  cluster: its slots are the engine's keys); root's own programs (the update client, the shell server) reach
  theirs through PKCS#11 directly. Operations with a private key are not offered on the message bus, where one
  caller cannot be told from another.
- **Z4.** The public keys in `trust/` need no secrecy. They need to be the right ones: only root writes them, and
  after manufacturing only an update signed by a release key replaces them.
- **Z5.** The zone outlives every update and every way back from one. A reset to factory state keeps `id/`,
  the platform's keys and `trust/`, and destroys the product's keys and secrets. Retiring a board destroys every
  key.
- **Z6.** No secret on a board is shared with another board: no common private key, password, API key, reusable
  VPN key or token-signing key. What is in the image is on every board, so no secret is in the image.
- **Z7.** The emulation is honest about its limit. Whoever is root on the board, or reads its storage with the
  board switched off, has its keys and can set its counters back. Such a board loses its own identity to T3 and
  is struck from the register (I3). Because of Z6 it loses nothing of another board's or the fleet's.

### 4.3 What stands behind the engine

| backend | keys and operations | counters, attestation, lifecycle | what it proves |
|---|---|---|---|
| **emulated** (a board without the hardware, a virtual machine) | a software PKCS#11 token (SoftHSM2) with its store under `tokens/`, one store per principal, readable by that user only | files under `state/` and `id/`; a software TPM when attestation and the counters are tested for real | that provisioning, the key lifecycle, the update client's authentication, renewal and the services' authorization work; not that a key resists someone who holds the board |
| **hardware** | the board's secure element, TPM or trusted execution environment, through its PKCS#11 module | the hardware's own counters, measurements and lifecycle | all of the above, and that a key cannot be taken, a counter cannot go back and a start cannot be faked |

A program does not know which backend serves it. Moving a board's software from the emulated backend to
hardware changes the PKCS#11 module and the platform trust interface's driver, and nothing in a caller. Secure
boot and a verified root filesystem come with the hardware backend; they are what makes `trust/` and the
programs that read it tamper-proof against T3, which a directory cannot do.

## 5. Identities

No key or certificate serves two purposes. A board has an identity; its processes, its update client and the
people who work on it have their own.

| identity | what it is | issued by | lives for | withdrawn by |
|---|---|---|---|---|
| **unit** (the hardware) | the unit id: the hardware's own where it has one, else made at first start; never reused, not a secret | the engine, recorded at enrolment | the board's life | retiring the board |
| **vehicle** | the vehicle id (a VIN in a road vehicle), given at provisioning; an entry in the register that names the units of the vehicle | the provisioning station, at assembly | the vehicle's life | the replacement procedure (P9) |
| **board certificate** | role `rig`, common name = unit id, for the `device` key | the fleet CA, asked by a station | the board's life; renewable at a service station (P12) | the register (I3) |
| **update client** | the unit id with the `update` key, authorized at the update server before the first contact | the provisioning station's record | the board's life | the register (I3) |
| **release** | a signature by a release key | the vault, for a person with the role `release` | the release's life | the floor (U4), or removing the key (A6) |
| **service on the board** | an operating system user (section 9) | the image | the image's life | an update |
| **person** | a key of their own, listed in the vault with their roles: `operator`, `service`, `release` | the fleet owner | until the owner removes it | removing it from `people` |
| **a person's certificate** | the person's name and roles, for that key | the vault | at most 7 days; `service` at most 1 day | running out |
| **shell** | a shell certificate for one person and one unit | the vault, on a maintenance request | at most 8 hours | running out |
| **ground station's services**, **stations** | certificates with the roles `gs` and `station` | the fleet owner, at the host | 90 days, renewed at the host | replacing them |
| **owner or user of the vehicle** | defined by the product | the product | the product's rule | the product's rule |

- **I1.** The vehicle id is an entry in a list, not a proof. Nothing is allowed because a caller names a vehicle
  id or a unit id; the proof is the key.
- **I2.** Being authorized at the update server gives a board updates and nothing else. Holding a board
  certificate gives a board its place at the ground station and nothing on another board: a board accepts no
  board certificate as a caller.
- **I3.** **The register decides who is in the fleet today.** The ground station keeps, for every unit: unit id,
  fleet, the public halves of its `device` and `update` keys, the kind of its zone, vehicle, hardware revision,
  lifecycle and state (active, suspended, revoked, retired). The ground station and the update server serve a
  board only while the register says active. A board certificate therefore lasts the board's life, a parked
  vehicle is never locked out by a date, and revoking a board is one entry, effective at once: the ground
  station is the only party a board ever proves itself to.
- **I4.** People's certificates are not in a register on the boards, so they are short: a person's access to a
  board ends by running out. The lives in the table are the longest allowed; a fleet may shorten them.
- **I5.** A person's key and certificate name one person. No certificate and no key is shared by a team. In a
  production fleet a person's key is on a hardware token.
- **I6.** A certificate is judged against a time the board can trust. A board never takes a time earlier than
  the engine's trusted time or than the build time of its release as the present, so setting a clock back does
  not revive a certificate that ran out.

## 6. Provisioning: the life of a board

```
 blank ──flash──▶ manufacturing ──enrol, test, release──▶ production ◀──▶ service mode
                        ▲                                     │
                        │                                     └──retire──▶ retired
                        └──── re-flash (a new enrolment, the old entry revoked)
```

| | manufacturing | production | service mode |
|---|---|---|---|
| reachable on | the provisioning cable only | the zones of section 7 | as production, with the cable's service door |
| enrolment | open to the provisioning station | closed | renewal only (P12) |
| the station's shell key | accepted, on the cable only | removed | removed |
| a shell | the station's | none | with a shell certificate (H5) |
| diagnostics that change something | allowed | refused | allowed to the role `service` |
| debugging calls, plain-text com | allowed | not in the image's configuration | as production |
| updates | from the station | signed releases only | signed releases only |

**The enrolment, one transaction:**

1. The board starts in `manufacturing` on the provisioning cable. The provisioning begins through the engine,
   and the board makes its keys in the zone (Z2).
2. The board sends its unit id, the public halves of its keys, the kind of its zone and a certificate request
   signed with the `device` key. The request proves that the board holds the key; a hardware zone adds its
   attestation.
3. The station checks the board against the production list: a unit that is expected and not yet enrolled.
4. The station asks the vault's signer, which signs the board certificate. The station sends it back; nothing
   secret is in the answer.
5. The station writes the manufacturing record: unit id, serial, hardware revision, the kind of zone, both
   public keys, the certificate's serial, the image, the time, the station and the worker.
6. The station enters the unit in the register under its fleet and authorizes its update client at the update
   server, so that nobody accepts a board by hand later.
7. The board is tested, then released: the manufacturing access is closed, the temporary credentials are removed,
   provisioning is finalized through the engine and the lifecycle becomes `production`. From here the board takes
   nothing that is not signed by a release key.

- **P1.** A board is genuine because the fleet's factory enrolled it: on a board without attestation that means
  "it was on the provisioning cable, on the production list, under a worker's name". The provisioning cable is a
  closed network for this reason alone, and it carries nothing else.
- **P2.** A station is known to the board and to the vault: its shell key is in the manufacturing image, its
  certificate has the role `station`. A worker operates the station and never holds a key of the fleet; the
  station holds none either, it asks the signer (A2, A3).
- **P3.** The trust anchors (`trust/`) come with the image, which a release key signed. They are not fetched at
  enrolment from a server. An image is therefore built for one fleet.
- **P4.** Every secret that must travel to a board at enrolment is for one board, for one use, and short-lived.
  The VPN key that lets a board join is the example, in a fleet that has a VPN: one board, one use, gone
  within a day.
- **P5.** Release to production is one step with a check behind it, and it is recorded. A board that fails the
  check stays in manufacturing. Going back from production to manufacturing is a re-flash and a new enrolment.
- **P6.** **A board that cannot be reached at enrolment** (one that is flashed by a card and first starts far from
  the station) may be given its keys: the station makes them, writes them to that board's medium, records the
  public halves and destroys its copies in the same step. The medium is a secret until the board has started and
  imported the keys into its zone. The station keeps no private key of any board afterwards and can make none
  again.
- **P7.** **Vehicle assembly.** Provisioning gives the vehicle its vehicle id: the units of a vehicle are entered
  under it, a vehicle of several boards gets its bus key, and the software each unit runs is recorded as built.
  Who owns the vehicle is no part of provisioning and no entry of the register.
- **P8.** In the field a board reaches the ground station, reports to the update server and is served, with no
  hand needed. Where the ground station cannot be reached otherwise (remote boards), the board joins the
  fleet's VPN for that; a fleet whose boards reach it on a network of their own needs none.
- **P9.** **Replacement.** A new board is enrolled as a new unit and entered under the vehicle by an operator;
  the old unit is revoked in the same step. Nothing of the old board's zone moves to the new one.
- **P10.** **A new owner.** The product destroys its keys and secrets and erases its data (Z5); the board's
  identity stays.
- **P11.** **Retiring.** The unit is revoked in the register, its VPN membership is removed, and the engine
  destroys every key on an authorization from the vault.
- **P12.** **Renewal at a service station.** A board's certificate, and its keys if wanted, can be renewed on the
  cable by a station, in service mode: the board makes the new key in its zone, the station asks the signer for
  the certificate of a unit that the register knows, the register takes the new public halves and the former
  certificate is struck. This is the only way a board's keys change, and it happens where a person stands
  beside the vehicle.
- **P13.** **Service mode** is entered on the cable by a person with the role `service`, whose certificate the
  board checks; it ends by itself at a set time, at the next start, or when the person ends it. It is recorded on
  the board and at the ground station.

## 7. Networks and zones

A board's interfaces fall into five network zones. The firewall on the board enforces the table; the default for
anything arriving is to drop it. A service listens on the interface of the zone it serves, not on all of them.

| zone | what it is | may arrive | may leave |
|---|---|---|---|
| **board** | loopback and Unix sockets | whatever the board's own services offer each other | - |
| **vehicle** | the Ethernet between the boards of one vehicle, the vehicle's buses | the message bus (TIPC) with the bus key; diagnostics | the same |
| **cable** | the service port: the provisioning cable in manufacturing, a technician's cable in production | manufacturing: the station's shell and enrolment. Production: diagnostics, com. Service mode: also renewal and a shell with a certificate | answers |
| **public** | Wi-Fi, mobile data, anything towards the internet | nothing | the VPN's own traffic, time, and what a product names |
| **fleet** | the road to the ground station: a VPN when the fleet serves remote boards, otherwise the network the board reaches it on | from the ground station only: com (7700, 7710, 7711) | to the ground station only: the update server and the fleet's API (443) |

- **N1.** The VPN is access, not authority: a zone, not a proof (principle 3). A fleet adds it when it serves
  boards it cannot reach otherwise, and a fleet without one is no less safe. What arrives from it meets the same firewall, the same
  mutual TLS and the same roles as on a cable. A stranger who becomes a member of the VPN (T9) reaches closed
  doors.
- **N2.** In the VPN a board reaches the ground station and no other board; the VPN's own rules and the board's
  firewall both say so.
- **N3.** com serves mutual TLS only: a caller without a certificate of the fleet is not heard, and each call
  needs the role its line in com's table names. Reading logs and traces needs the role `operator`. No call of
  com starts a program that did not come with a release, and none writes a file that is later run.
- **N4.** The message bus (TIPC) leaves a board only on the vehicle zone and only with the bus key. A device
  that is plugged into the vehicle's Ethernet (T2) without the key is not on the bus.
- **N5.** The configuration store is reached on the board through a Unix socket of the platform's group, not
  through a TCP port. Between boards it travels the vehicle zone only, with TLS and board certificates.
- **N6.** Diagnostics (DoIP) are offered on the cable and vehicle zones, never on the public zone. Without a
  certificate of the role `service` a tester may read what identifies the board and nothing else (H4).
- **N7.** The ground station offers three doors, each for one kind of caller with its own certificate: boards
  (the update server), stations, and people. It listens on the fleet zone and on its own host, never on every
  interface. No door adds a right to a caller that has not proven who it is, and no door leads into the vault:
  the signer is asked, and answers by A3.

## 8. Updates

```
 build ──▶ a person with the role release signs for it ──▶ the vault signs ──▶ the ground station chooses
 vehicles and delivers ──▶ the board checks, installs, proves healthy, reports
```

A board installs an update only when **all** of these hold, and it checks them itself:

1. it is signed by a release key in `trust/release/`;
2. it is for this kind of board and fits what is installed (hardware, runtime and dependency versions);
3. its security version is not below the engine's floor;
4. the vehicle is in a state that allows installing;
5. after installing, the board proves healthy within the time given; otherwise it goes back by itself.

- **U1.** Only the vault signs, and only for a person with the role `release` (A4). A build machine, the update
  server and the ground station's other services can each be taken over without a board installing anything
  that no such person signed for (T6, T7).
- **U2.** Signing is a person's decision on a tested build. The build machine does not hold the person's key.
- **U3.** There is one admission for everything a production board installs: a whole image, a runtime, a package
  set, an application, a plugin, a configuration. No second road (a direct install, a copy by shell, a fetch
  from a store) leads around it.
- **U4.** **No way down.** Every release carries a security version: a number that rises when a release closes a
  hole. The engine keeps the highest one the board has committed as its floor, in a counter that only rises, and
  the board refuses anything below. Going back to the former release after a failed installation stays possible:
  the floor rises only at commit. Putting an old copy of the storage back does not lower the floor on a hardware
  zone.
- **U5.** The programs that install (the update client and its modules) run as root and are part of what must be
  trusted. They come only with the image or a signed update, and each refuses on a production board what the
  update client has not verified.
- **U6.** An update never touches the zone except `trust/` and the floor, each by one named step.
- **U7.** A fallen release key is removed by an update the spare signs (A7).
- **U8.** What the ground station's services can do if they are taken over (T6): choose among genuine releases at
  or above the floor that fit a board, or hold updates back. They cannot install their own code. A second
  signature per vehicle (the director of Uptane) would close the rest; it is the next step when a regulation
  asks for it, and nothing here stands in its way.
- **U9.** Every installation, refused or done, is reported with its reason and kept in the register: what each
  unit runs is known, not assumed.
- **U10.** Who may sign in to the update server is outside this model. The access to that server (its
  firewall, its managed logins, the perimeter of the deployment it runs in) is the task of those who operate
  the deployment. This model's own answer does not depend on it: a board installs only what a release key
  signed (U1), whichever road it came by.

## 9. On the board

| user | runs | may |
|---|---|---|
| root | the update client and its modules, the firewall's apply step, the shell server, the VPN client, the provisioning program | everything; kept small for that reason |
| the platform's user | the supervisor and the platform services | the message bus, the configuration store |
| the key service's user | the key service | the platform services' keys in the engine |
| application users (at least one, never the platform's) | what a product adds: applications, plugins | what the product grants; not the bus unless they are platform applications of a signed release |

- **B1.** The message bus is **one** trust domain. A process on it can ask anything of any service on it, and a
  service cannot tell callers apart. So only the platform's users may open it, and nothing is offered on it that
  a platform process must not be able to cause (Z3).
- **B2.** A service that needs root for one act (to apply firewall rules, to install, to change a network) has a
  narrow helper for that act. The service tree does not run as root.
- **B3.** What is less trusted than the platform (an application from elsewhere, anything that reads content from
  outside) runs as another user, without the bus, and reaches the platform through a door that names what it may
  ask.
- **B4.** No secret is written to a log, a trace or the configuration store. A VPN key, a token or a password
  that a service needs is kept by the engine.
- **B5.** Refusals are events: a refused certificate, a refused update, a dropped connection, a call without the
  role. They are recorded on the board and reach the ground station, so an attack that fails is still seen.
- **B6.** The configuration store holds settings, never authority. No value in it names a program to start, a
  key to trust, a check to skip or a port to open on the public zone.

## 10. People

- **H1.** A person is known to a fleet by a key of their own, which the fleet owner lists in the vault with the
  person's roles (A9). Being on the VPN proves nothing (N1), and there is no password that opens the ground station.
- **H2.** A listed person receives a short certificate for that key and those roles (A3, I4). The key was made on
  the person's machine or token and never leaves it. The vault's log says who received what, and when.
- **H3.** **Maintenance is diagnostics, not a shell.** What a technician needs is offered as diagnostic services
  and com calls with a role.
- **H4.** Diagnostics that change something (writing a value, a routine, a reset) need the role `service`, proven
  on the diagnostic connection itself by certificate (the authentication service of ISO 14229, 0x29), and
  service mode (P13).
- **H5.** **A shell is the exception.** A production board accepts no password and holds no installed shell key.
  In service mode it accepts a shell certificate that names this unit, signed by the key in `trust/shell-ca.pub`,
  at most 8 hours long, on the cable zone. The vault issues each one on a maintenance request, for the public
  key that it lists for a person with the role `service`, and logs it; no second person's consent is needed. No
  installed key opens every board.
- **H6.** The fleet tools' shell access (colony's) is a manufacturing and development tool. On a production board
  its key is gone (P5): a production board changes by signed update only (U3).
- **H7.** There is no other remote hand. The update system's remote terminal, file transfer and port forwarding,
  and the VPN's own shell feature, are not in a production image.

| | development fleet | production fleet |
|---|---|---|
| zone and vault | may be emulated | hardware for the zone (Z9); the vault on a machine of its own (A8) |
| shell | developers' keys | a certificate per request, in service mode (H5) |
| root password | none | none |
| serial console, JTAG | open | closed or with a credential |
| com | may be plain on a developer's own machine | mutual TLS |
| debugging calls | on request | absent |
| updates | signed by the development fleet's release key | signed by the production fleet's release key |

## 11. If one part falls

| what falls | what the attacker gets | why it stops there |
|---|---|---|
| one board (T3, T5) | that board's identity until it is revoked | Z6, I2, I3, N2 |
| an application on a board (T4) | that application's rights | B1, B3, Z3 |
| a service of the ground station, or the update server (T6) | choice among genuine releases; operation of boards through com, within com's table; no signature, no shell, no code of its own | A2, A3, A4, U1, U4, U8, H7, B6 |
| a build machine (T7) | a bad build that nobody signed for | U1, U2 |
| a person's key (T8) | that person's roles until the fleet owner removes the key and the last certificate runs out | I4, H2, H5 |
| a station (T8) | certificates for false boards, which the register must still admit | A3, I3, P2 |
| the VPN's membership (T9) | closed doors | N1, N3 |
| the vault (T10) | the fleet, until the spare's update replaces its keys on every board | A7; and with hardware, no key to carry away (A8) |

## 12. Standards this follows

| standard | what is taken from it |
|---|---|
| UN R155, ISO/SAE 21434 | the threats, the separation of roles, the lifecycle from manufacture to retiring |
| UN R156, ISO 24089 | one controlled road for updates, a record of what each vehicle runs |
| Uptane | the split between who makes a release and who assigns it; its second signature is left as the next step (U8) |
| IEEE 802.1AR | a stable identity per device, bound to a key made in the device |
| ISO 14229 (UDS) | certificate authentication for diagnostics (0x29) |
| PKCS#11 | the engine's interface for keys and operations, on every backend |
| GlobalPlatform TEE, TPM 2.0, PSA Crypto | what a hardware backend is built from: protected keys, sealed storage, measurements, attestation, counters |
| AUTOSAR Adaptive | key slots behind a provider (crypto), roles per call (com), intrusion events (idsm) |

R155 and R156 ask for an organization's process and its evidence. This page gives the technical rules such a
process stands on; it is not that process.
