# Security model

This page is the one place where Perotheia's security rules are stated: what is protected, from whom, who trusts
whom and by which key. It covers the three parts of a fleet: the software on a board (theia), the fleet tools
(colony) and the ground station. The other pages describe mechanisms ([[Updates over the air|Updates-Over-The-Air]],
[[Fleet Deploy|Fleet-Deployment-Colony]], the [Fleet VPN](https://github.com/perotheia/colony/wiki/Fleet-VPN), the
[ground station's setup](https://github.com/perotheia/ground-station/wiki/Setup)). Where one of them disagrees with
this page, this page is the rule and the other page is to be mended.

> Version 0.1, 26 December 2026. This page states what must hold. It does not claim that the code keeps every
> rule today: the review of the code against these rules is kept in the project's records, and a rule that is
> not yet kept is work to do, not a reason to change the rule.

A product built on Perotheia adds its own people and data: who owns the vehicle, which personal data is kept. It
does so in its own document, by reference to this one. It may add rules; it may not remove one.

The rules are numbered (A = authorities, Z = security zone, I = identities, P = provisioning, N = networks,
U = updates, B = on the board, H = people) so that a review can name the rule a mechanism keeps or breaks.

Words used here: a **board** is one computer (a "rig" in the fleet tools). A **vehicle** is one board, or several
that share a bus. A **fleet** is every vehicle under one root key. The **ground station** manages a fleet. The
**provisioning station** gives a new board its identity. The **release station** signs software.

## 1. What is protected, and from whom

| protected | losing it means |
|---|---|
| what the vehicle does at software's command | someone else moves, heats, unlocks or stops something |
| the software a board runs | the board does what an attacker wrote |
| a board's keys | someone else is that board to the fleet |
| the fleet's keys and its ground station | someone else is the fleet to every board |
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
| T6 | whoever takes over the ground station or its network | every online function of the fleet |
| T7 | whoever takes over a build machine | the content of a build |
| T8 | a person with a rightful access that leaked or is misused (operator, technician, factory worker) | that person's credentials |
| T9 | the provider of the VPN | who is a member of the VPN |

Not promised: a board without a hardware root of trust does not keep its keys from T3 (section 4 says what it
keeps instead). Jamming and other denial of the radio are outside this model.

## 2. Five principles

1. **Authorities are separate.** Who says that software is genuine, who says which vehicle gets it, who says that
   a board is genuine and who lets a person in are four different keys in four different places.
2. **One key, one purpose, one holder.** A private key is made where it is used and never leaves that place.
3. **A network is never an identity.** Nothing is allowed because of where it came from. A VPN, a cable or the
   loopback interface decide what can be reached, never what may be done.
4. **Closed when in doubt.** A missing key, certificate or rule refuses; it never opens. No development path
   exists in a production board.
5. **One part will fall.** Each part is built so that its fall costs that part, not the fleet (section 11).

## 3. The fleet's authorities and their keys

```
 fleet root (offline) ───────┬── device issuer (provisioning station) ── board certificates
                             └── operations issuer (ground station) ──── ground station, stations, people

 release key + its spare (release station, offline) ── every update a board installs
 shell key (release station, offline) ──────────────── the rare certificate that opens a shell on one board
```

| authority | its private key lives | it signs | relied on by | if it is stolen |
|---|---|---|---|---|
| **fleet root** | offline, in no machine that is on a network | the two issuers' certificates | every board and every tool of the fleet | the fleet is rebuilt; this is why it is offline |
| **device issuer** | on the provisioning station | board certificates, nothing else | the ground station | false boards can be made; they still need a place in the fleet's register to be served (I3), and they sign no software and open no board |
| **operations issuer** | on the ground station | the ground station's and the stations' certificates, people's certificates | every board | boards can be operated through com, within com's table, until the issuer is struck (A6); no shell opens (H5) and no software of the attacker's is installed (U1) |
| **release key** and its spare | on the release station; the spare in a safe | update artifacts, whole images and parts alike | every board | the worst case, with the root: what it signs a board runs. The spare signs the update that removes it (U7) |
| **shell key** | on the release station, never on the ground station | shell certificates (H5) | every board | a shell on any board the thief can reach, until an update removes the key |

- **A1.** A fleet has exactly one root. A board belongs to one fleet. A development fleet and a production fleet
  are two fleets: two roots, two release keys. What one signs, the other refuses.
- **A2.** The root key, the release keys and the shell key are never on the ground station, on a build machine
  or on a provisioning station. In a small fleet the two issuers may share a host; these may not.
- **A3.** An issuer signs only its own kind. The device issuer signs the role `rig` and no other. The operations
  issuer never signs the role `rig`. A relying party checks the issuer as well as the role: a board certificate
  that comes from the operations issuer, or a person's certificate from the device issuer, is refused.
- **A4.** The ground station decides which vehicle gets which release. It cannot make a release (U1).
- **A5.** A board pins the fleet root, never a single server's certificate. The update server's and the ground
  station's TLS certificates come from the operations issuer and can be replaced without touching a board.
- **A6.** An issuer or a certificate that has fallen is struck by an update that a release key signs: it adds
  the serial to `trust/revoked`, and a board refuses what is listed there. The ground station cannot strike or
  restore anything on a board by itself.

## 4. The security zone of a board

The **security zone** is the place on a board that holds its private keys, the fleet's public keys that it
trusts, and its security state; and the one piece of code that may touch the private keys. On a board with the
hardware for it (a TPM, a secure element, a keystore in a trusted execution environment) the zone is that
hardware. On a board without it, the zone is **emulated by a directory, `/security-zone`**: the same slots, the
same interface, a weaker promise.

```
/security-zone/                its own partition where the board has partitions; no update carries it
  id/unit                      the board's unit id                              public
  id/lifecycle                 manufacturing | production | retired             written by root only
  keys/<slot>.key              private keys, one file per slot                  owner per the table below, mode 0600
  certs/<slot>.crt             the certificates that go with them               public
  trust/fleet-root.crt         the fleet root                                   root-owned, read-only
  trust/release/*.pem          the release key and its spare (public halves)    root-owned, read-only
  trust/shell-ca.pub           the key that signs shell certificates (public)   root-owned, read-only
  trust/revoked                serials of issuers and certificates to refuse    root-owned, read-only
  state/floor                  the lowest security version an update may have   written by the update client only
  state/time                   the latest time the board has known to be true   written by the time service only
```

| slot | key | made | used by, and by nobody else |
|---|---|---|---|
| `device` | the board's own key (EC P-256) | at enrolment, on the board | the key service, for com's TLS |
| `update` | the update client's key | at enrolment, on the board | the update client |
| `host` | the shell server's host key | at enrolment, on the board | the shell server |
| `vpn` | the VPN client's node key | when the board joins the VPN | the VPN client |
| `bus` | the vehicle's bus key (only with more than one board) | at vehicle assembly | the kernel's TIPC encryption |
| product slots | whatever a product declares, such as an owner's credentials | by the product's procedure | the key service, for the one user the product names |

- **Z1.** Nothing of the zone is ever in an image, an update, a backup, a log, a trace or the configuration store.
  A build and a release tool refuse a payload that carries a private key.
- **Z2.** A private key is made inside the zone, by the board. No interface gives one back. The exception for a
  board that cannot be reached at enrolment is P6.
- **Z3.** A key is used through the key service, by slot. The key service decides from the caller's operating
  system user (the peer credentials of a Unix socket) which slot the caller may use and for what. Operations with
  a private key are not offered on the message bus, where a caller cannot be told from another.
- **Z4.** The public keys in `trust/` need no secrecy. They need to be the right ones: only root writes them, and
  after manufacturing only an update signed by a release key replaces them.
- **Z5.** The zone outlives every update and every way back from one. A reset to factory state keeps `id/`,
  the platform's slots and `trust/`, and erases the product slots. Retiring a board erases every key.
- **Z6.** No secret on a board is shared with another board: no common private key, password, API key, reusable
  VPN key or token-signing key. What is in the image is on every board, so no secret is in the image.
- **Z7.** The emulation is honest about its limit. Whoever is root on the board, or reads its storage with the
  board switched off, has its keys. Such a board loses its own identity to T3 and is struck from the register
  (I3). Because of Z6 it loses nothing of another board's or the fleet's.

With hardware the slots stay and the promise grows: the key service's software provider gives way to a hardware
provider, the update client uses the same key through PKCS#11, and callers do not change. Secure boot and a
verified root filesystem then make `trust/` and the programs that read it tamper-proof against T3, which a
directory cannot do.

## 5. Identities

No key or certificate serves two purposes. A board has an identity; its processes, its update client and the
people who work on it have their own.

| identity | what it is | issued by | lives for | withdrawn by |
|---|---|---|---|---|
| **unit** (the hardware) | the unit id: the chip's serial where it has one, else made at first start; never reused, not a secret | the board, recorded at enrolment | the board's life | retiring the board |
| **vehicle** | the vehicle id (a VIN in a road vehicle); an entry in the register that names the units of the vehicle | the ground station, at assembly | the vehicle's life | the replacement procedure (P9) |
| **board certificate** | role `rig`, common name = unit id, for the `device` key | the device issuer | the board's life | the register (I3) |
| **update client** | the unit id with the `update` key, authorized at the update server before the first contact | the provisioning station's record | the board's life | the register (I3) |
| **release** | a signature by a release key | the release station | the release's life | the floor (U4), or removing the key (U7) |
| **service on the board** | an operating system user (section 9) | the image | the image's life | an update |
| **operator** | a person's certificate, role `operator`, the person's name in it | the operations issuer, after the person logs in | at most 7 days | running out |
| **service technician** | a person's certificate, role `service`, for diagnostics | the same | at most 1 day | running out |
| **shell** | a shell certificate for one person and one unit | the release station, with the shell key, on a maintenance request | at most 8 hours | running out |
| **ground station**, **station** | certificates with the roles `gs` and `station` | the operations issuer, on the ground station's own host, never through its network interface | 90 days, renewed by itself | replacing them |
| **owner or user of the vehicle** | defined by the product | the product | the product's rule | the product's rule |

- **I1.** The vehicle id is an entry in a list, not a proof. Nothing is allowed because a caller names a vehicle
  id or a unit id; the proof is the key.
- **I2.** Being authorized at the update server gives a board updates and nothing else. Holding a board
  certificate gives a board its place at the ground station and nothing on another board: a board accepts no
  board certificate as a caller.
- **I3.** **The register decides who is in the fleet today.** The ground station keeps, for every unit: unit id,
  the public halves of its `device` and `update` keys, vehicle, hardware revision, lifecycle and state (active,
  suspended, revoked, retired). The ground station and the update server serve a board only while the register
  says active. A board certificate therefore needs no short life and a parked vehicle is never locked out by a
  date; revoking a board is one entry, effective at once, because the ground station is the only party a board
  ever proves itself to.
- **I4.** People's certificates are not in a register on the boards, so they are short: a person's access ends by
  running out. The lives in the table are the longest allowed; a fleet may shorten them.
- **I5.** A person's certificate names the person. No certificate and no key is shared by a team.
- **I6.** A certificate is judged against a time the board can trust. A board never takes a time earlier than
  `state/time` or than the build time of its release as the present, so setting a clock back does not revive a
  certificate that ran out.

## 6. Provisioning: the life of a board

```
 blank ──flash──▶ manufacturing ──enrol, test, release──▶ production ──retire──▶ retired
                        ▲                                     │
                        └──────────── re-flash (a new enrolment, the old entry revoked) ───┘
```

| | manufacturing | production |
|---|---|---|
| reachable on | the provisioning cable only | the zones of section 7 |
| enrolment | open to the provisioning station | closed |
| the station's shell key | accepted, on the cable only | removed |
| debugging calls, plain-text com | allowed | not in the image's configuration |
| updates | from the station | signed releases only |

**The enrolment, one transaction:**

1. The board starts in `manufacturing` on the provisioning cable and makes its keys in the zone (Z2).
2. The board sends its unit id, the public halves of its keys and a certificate request signed with the `device`
   key. The request proves that the board holds the key.
3. The station checks the board against the production list (a serial that is expected, not yet enrolled) and,
   where the hardware can, its attestation.
4. The device issuer signs the board certificate. The station sends it back with nothing secret in the answer.
5. The station writes the manufacturing record: unit id, serial, hardware revision, both public keys, the
   certificate's serial, the image, the time, the station and the worker.
6. The station enters the unit in the register and authorizes its update client at the update server, so that
   nobody accepts a board by hand later.
7. The board is tested, then released: the manufacturing access is closed, the temporary credentials are removed,
   `id/lifecycle` becomes `production`. From here the board takes nothing that is not signed by a release key.

- **P1.** A board is genuine because the fleet's factory enrolled it: on a board without attestation that means
  "it was on the provisioning cable, on the production list, under a worker's name". The provisioning cable is a
  closed network for this reason alone, and it carries nothing else.
- **P2.** The station is known to the board and to the ground station: its shell key is in the manufacturing
  image, its certificate has the role `station`. A worker operates the station and never holds a key of an
  issuer; the station holds the device issuer's key and no other signing key.
- **P3.** The trust anchors (`trust/`) come with the image, which the release station signed. They are not
  fetched at enrolment from a server.
- **P4.** Every secret that must travel to a board at enrolment is for one board, for one use, and short-lived.
  The VPN key that lets a board join is the example: one board, one use, gone within a day.
- **P5.** Release to production is one step with a check behind it, and it is recorded. A board that fails the
  check stays in manufacturing. Going back from production to manufacturing is a re-flash and a new enrolment.
- **P6.** **A board that cannot be reached at enrolment** (one that is flashed by a card and first starts far from
  the station) may be given its keys: the station makes them, writes them to that board's medium, records the
  public halves and destroys its copies in the same step. The medium is a secret until the board has started and
  moved the keys into its zone. The station keeps no private key of any board afterwards and can make none again.
- **P7.** At vehicle assembly the units of a vehicle are entered under its vehicle id, a vehicle of several boards
  gets its bus key, and the software each unit runs is recorded as built.
- **P8.** In the field a board joins the VPN, reports to the update server and is served, with no hand needed.
- **P9.** **Replacement.** A new board is enrolled as a new unit and entered under the vehicle by an operator;
  the old unit is revoked in the same step. Nothing of the old board's zone moves to the new one.
- **P10.** **A new owner.** The product erases its slots and its data (Z5); the board's identity stays.
- **P11.** **Retiring.** The unit is revoked in the register, its VPN membership is removed, its zone is erased.

## 7. Networks and zones

A board's interfaces fall into five network zones. The firewall on the board enforces the table; the default for
anything arriving is to drop it. A service listens on the interface of the zone it serves, not on all of them.

| zone | what it is | may arrive | may leave |
|---|---|---|---|
| **board** | loopback and Unix sockets | whatever the board's own services offer each other | - |
| **vehicle** | the Ethernet between the boards of one vehicle, the vehicle's buses | the message bus (TIPC) with the bus key; diagnostics | the same |
| **cable** | the service port: the provisioning cable in manufacturing, a technician's cable in production | manufacturing: the station's shell and enrolment. Production: diagnostics, com, a shell with a certificate | answers |
| **public** | Wi-Fi, mobile data, anything towards the internet | nothing | the VPN's own traffic, time, and what a product names |
| **fleet** | the VPN to the ground station | from the ground station only: com (7700, 7710, 7711), a shell with a certificate | to the ground station only: the update server and the fleet's API (443) |

- **N1.** The VPN is a zone, not a proof (principle 3). What arrives from it meets the same firewall, the same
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
  interface. No door adds a right to a caller that has not proven who it is.

## 8. Updates

```
 build ──▶ release station: approve, sign ──▶ ground station: choose vehicles, deliver ──▶ board: check, install,
                                                                                         prove healthy, report
```

A board installs an update only when **all** of these hold, and it checks them itself:

1. it is signed by a release key in `trust/release/`;
2. it is for this kind of board and fits what is installed (hardware, runtime and dependency versions);
3. its security version is not below `state/floor`;
4. the vehicle is in a state that allows installing;
5. after installing, the board proves healthy within the time given; otherwise it goes back by itself.

- **U1.** Only the release station signs. A build machine, the ground station and the update server can each be
  taken over without a board installing anything the release station did not sign (T6, T7).
- **U2.** Signing is a person's decision on a tested build, at a station that builds nothing itself.
- **U3.** There is one admission for everything a production board installs: a whole image, a runtime, a package
  set, an application, a plugin, a configuration. No second road (a direct install, a copy by shell, a fetch
  from a store) leads around it.
- **U4.** **No way down.** Every release carries a security version: a number that rises when a release closes a
  hole. A board stores the highest one it has committed as its floor and refuses anything below. Going back to
  the former release after a failed installation stays possible: the floor rises only at commit.
- **U5.** The programs that install (the update client and its modules) run as root and are part of what must be
  trusted. They come only with the image or a signed update, and each refuses on a production board what the
  update client has not verified.
- **U6.** An update never touches the zone except `trust/` and `state/`, each by one named step.
- **U7.** **Changing the release key.** Every board holds the working key and a spare whose private half is in a
  safe. An update signed by either may replace the list. A lost or stolen working key is removed by an update the
  spare signs.
- **U8.** What the ground station can do if it is taken over: choose among genuine releases at or above the
  floor that fit a board, or hold updates back. It cannot install its own code. A second signature per vehicle
  (the director of Uptane) would close the rest; it is the next step when a regulation asks for it, and nothing
  here stands in its way.
- **U9.** Every installation, refused or done, is reported with its reason and kept in the register: what each
  unit runs is known, not assumed.

## 9. On the board

| user | runs | may |
|---|---|---|
| root | the update client and its modules, the firewall's apply step, the shell server, the VPN client | everything; kept small for that reason |
| the platform's user | the supervisor and the platform services | the message bus, the configuration store |
| the key service's user | the key service | read `keys/` of its slots |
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
  that a service needs is a zone slot.
- **B5.** Refusals are events: a refused certificate, a refused update, a dropped connection, a call without the
  role. They are recorded on the board and reach the ground station, so an attack that fails is still seen.
- **B6.** The configuration store holds settings, never authority. No value in it names a program to start, a
  key to trust, a check to skip or a port to open on the public zone.

## 10. People

- **H1.** A person proves who they are to the ground station before anything else: a login of their own, with a
  second factor in a production fleet. Being on the VPN proves nothing (N1).
- **H2.** A logged-in person receives a certificate for their role (I4), made for a key that was made on their
  own machine. The ground station records who received what, and when.
- **H3.** **Maintenance is diagnostics, not a shell.** What a technician needs is offered as diagnostic services
  and com calls with a role.
- **H4.** Diagnostics that change something (writing a value, a routine, a reset) need the role `service`, proven
  on the diagnostic connection itself by certificate (the authentication service of ISO 14229, 0x29).
- **H5.** **A shell is the exception.** A production board accepts no password and holds no installed shell key.
  It accepts only a shell certificate that names this unit, signed by the key in `trust/shell-ca.pub`, at most 8
  hours long, and only on the cable and fleet zones. Each one is issued at the release station on a maintenance
  request, to a named person, and recorded. The shell key is not on the ground station: taking the ground
  station opens no shell. No installed key opens every board.
- **H6.** The fleet tools' shell access (colony's) is a manufacturing and development tool. On a production board
  its key is gone (P5) and its work is done by updates (U3).

- **H7.** There is no other remote hand. The update system's remote terminal, file transfer and port forwarding,
  and the VPN's own shell feature, are not in a production image.

| | development fleet | production fleet |
|---|---|---|
| shell | developers' keys | a certificate per request (H5) |
| root password | none | none |
| serial console, JTAG | open | closed or with a credential |
| com | may be plain on a developer's own machine | mutual TLS |
| debugging calls | on request | absent |
| updates | signed by the development release key | signed by the production release key |

## 11. If one part falls

| what falls | what the attacker gets | why it stops there |
|---|---|---|
| one board (T3, T5) | that board's identity until it is revoked | Z6, I2, I3, N2 |
| an application on a board (T4) | that application's rights | B1, B3, Z3 |
| the update server or the ground station (T6) | choice among genuine releases; operation of boards through com until the issuer is struck; no shell, no code of its own | A2, A6, U1, U4, U8, H5, H7, B6 |
| a build machine (T7) | a bad build that nobody signed | U1, U2 |
| an operator's or technician's credential (T8) | that role until the certificate runs out | I4, H2, H5 |
| a provisioning station (T8) | false boards, which the register must still admit | A3, I3, P2 |
| the VPN's membership (T9) | closed doors | N1, N3 |
| the working release key | signed software, until the spare removes the key | U7; the reason it is offline |

## 12. Standards this follows

| standard | what is taken from it |
|---|---|
| UN R155, ISO/SAE 21434 | the threats, the separation of roles, the lifecycle from manufacture to retiring |
| UN R156, ISO 24089 | one controlled road for updates, a record of what each vehicle runs |
| Uptane | the split between who makes a release and who assigns it; its second signature is left as the next step (U8) |
| IEEE 802.1AR | a stable identity per device, bound to a key made in the device |
| ISO 14229 (UDS) | certificate authentication for diagnostics (0x29) |
| AUTOSAR Adaptive | key slots behind a provider (crypto), roles per call (com), intrusion events (idsm) |

R155 and R156 ask for an organization's process and its evidence. This page gives the technical rules such a
process stands on; it is not that process.
