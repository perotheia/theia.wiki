← back to **[[AUTOSAR]]**

# Service communication matrix

Which Functional Cluster (FC) talks to which, by design. The ports that exist are
declared in the `.art` files, `system/services/*/package.art`; this page does not
track which links are wired.

## Two kinds of link

The matrix distinguishes the AUTOSAR communication patterns, which map directly
onto the two `.art` port idioms:

| Kind | `.art` idiom | Semantics | Use for |
| --- | --- | --- | --- |
| **cast** | `interface senderReceiver` + `sender`/`receiver` ports | fire-and-forget **notification** pushed to a consumer; no reply; N subscribers | events, streams, status broadcasts, health/mode escalations, "frame ready" |
| **call** | `interface clientServer` + `server`/`client` ports | request→reply **service call**; the caller blocks for a value | queries ("get status"), commands that confirm, sign/verify, snapshot ops |

Rule of thumb: **a producer that informs many consumers casts; a consumer that
needs an answer from one provider calls.** A status *stream* is a cast; a
*GetStatus* is a call. They often coexist on one FC (e.g. `fw` provides BOTH
`FwStatusStream` (cast) and `FwCtlIf.GetFirewallStatus` (call)).

## Matrix

| Producer → Consumer | What | Kind | Message / Interface |
| --- | --- | --- | --- |
| **com → crypto** | fetch server cert + sign TLS handshake (key never leaves crypto) | call | `CryptoOneShotIf` (GetCert/Sign) |
| **com → per** | proxy ListSchemas / Snapshot to GUI/rtdb | call | `PerManagerIf` (gRPC `PerView`) |
| **com ← per** | per client API | call | `PerClientIf` |
| **com ← sm** | enable/disable network bindings on machine-state change | cast | `SmStateStream` |
| **com ↔ supervisor** | discovery / event proxy to GUI | call+cast | `SupervisorControlIf` / `SupervisorEventIf` |
| **log[trace] → com** | trace records → gRPC `TraceStream` for remote viewers | cast | `TraceRecordStream` |
| **log[logging] → com** | log records → gRPC `LogStream` | cast | `LogRecordStream` |
| **log → tdb/observer** | logcat / tracecat over TIPC | cast | `LogRecordStream` / `TraceRecordStream` |
| **ucm → crypto** | verify software-cluster signature before install | call | `CryptoProviderIf` (VERIFIER ctx) |
| **ucm → sm** | request "Update Mode" / reboot | call | `StateMgmtCtl` (RequestMode) |
| **ucm ← sm** | observe machine state | cast | `SmStateStream` |
| **ucm → per** | check UpdateStrategy / migrate on update | call | `PerManagerIf` |
| **dm → ucm** | TransferData (0x36) / Activate (0x31) | call | `UpdateCtl` (or new DmToUcmIf) |
| **dm → sm** | request "Update" Function-Group state | call | `StateMgmtCtl` |
| **apps → dm** | DiagnosticEvent (failure) | cast | `DiagnosticEvent` |
| **idsm → log[trace]** | every Detection → SECURITY TraceRecord | cast | `TraceRecord` (TraceKind.SECURITY) |
| **idsm → phm** | critical detection → health event | cast | `IdsmHealthEvent` |
| **idsm → sm** | critical detection → mode input | cast | `IdsmModeInput` |
| **osi → idsm** | ResourceStatus broadcast (Cat I resource rule) | cast | `OsiStatusStream` (ResourceStatus) |
| **fw → idsm** | nft egress-drop counters (Cat B) | cast | `FwStatusStream` (or counter) |
| **ucm → idsm** | per-binary SHA256 digests at install (Cat H) | cast | `IdsmDigestUpdate` |
| **crypto → idsm** | code-signature verify (Cat H) | call | `CryptoOneShotIf` (Verify/GetCert) |
| **shwa → com** | AccelTelemetry → GUI hardware panel | cast | `AccelTelemetry` |
| **shwa ← per** | ShwaConfig (power_mode) from etcd | cast | `ConfigUpdated` |
| **shwa → phm/sm** | thermal/power excursion → health/mode event | cast | `ShwaExcursionEvent` |
| **rds producer → consumer** | "frame N ready" notification (bulk over iceoryx) | cast | `RdsFrameReady` |
| **rds → monitor** | GetStatus → {roudi_up, n_streams} | call | `RdsCtl_If` |
| **any reporting node → supervisor** | HeartbeatReport (alive supervision) | cast | `HeartbeatReport` (NodeReportIf) |
| **supervisor → sm/phm** | HealthBeacon / SupervisionEvent firehose | cast | `HealthBeacon`/`SupervisionEvent` |
| **phm → sm** | escalate OK→WARNING→DEGRADED→FAILED → drop system mode | cast | `PhmHealthStatus` |
| **sm → supervisor (EM)** | desired Function-Group state push (SM decides, EM executes) | call | (planned SM→EM API) |
| **{sup,ucm,phm,exec,ctl} → sm** | lifecycle triggers (SystemBoot/StartupComplete/…) | cast | `LifecycleIn` (via SmGate) |

Some links are deliberately NOT ports: the trace/log firehose is hand-encoded for
zero-copy fan-out, the per/com `PerView` is the gRPC DMZ edge, fw↔idsm counters
are read in-process, rds bulk is the iceoryx plane. Adding `.art` ports there
would misrepresent the transport.
