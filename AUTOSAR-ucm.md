# ucm — Update and Configuration Management

← back to **[[AUTOSAR]]**

## What ARA defines

`ara::ucm` installs, updates and removes **Software Clusters** on one machine, and
`ara::vucm` (the UCM Master) coordinates the update of a vehicle with several
machines: all of them take the new software, or none does.

## Our adaptation

Theia has **one** service, `ucm`, and it does only the second half. It installs
nothing.

- **A board's update is Mender's.** Mender brings the package; its modules
  (`theia-swp`, `theia-release`) call `theia-update` of the runtime, which judges
  the package, lays the release, switches `current`, restarts the supervisor,
  checks, commits or goes back by itself, and writes what it did to the vehicle's
  shared store, key `update/<machine>-<number>` (`master-0`, `zonal-1`). See
  `platform/runtime/ota/README.md`. One board alone needs no `ucm`.
- **`ucm` keeps one record**, key `update/campaign`: the name, the try (the
  vehicle's running number), the state, and the release of each board. It runs
  once per vehicle, on the board that has the store. All it knows is in the store,
  so it may be restarted at any time, also by the update it coordinates.
- **A package that is one of several** is made with `theia release-swp … --together`:
  its signed `app.json` says `"together": true`. A board lays such a package only
  when `ucm` has a campaign open in which this board stands with this release;
  otherwise, and also when the store does not answer, it refuses it and nothing is
  changed. After its check the board **holds**: Mender asks `theia-update hold`
  before the commit until `ucm`'s word is there.

```
open ── every board runs its release and has checked it ──► go ── every board kept it ──► done
 └── one refused or went back · the time is over · a person said so ──► back
                                                             go ── one did not keep it ──► broken
```

| state | what it means |
|---|---|
| `open` | the packages are on their way, laid and checked |
| `go` | every board holds a checked release: they commit. It stands until every board has itself written how it ended |
| `done` | all of them kept it |
| `back` | all of them go back, or went: the reason names the board |
| `broken` | some kept it and one did not; the board is named, nothing is undone, a person decides |

- **Who says go.** `ucm` itself, as soon as every board holds. With
  `require_user_confirm` a person says it (`Go`).
- **Times.** A campaign that gets no `go` within 20 minutes of its opening goes
  `back`, naming the boards that did not come to the end of their check
  (`open_budget_s`). A board that hears no word goes back by itself after 30
  minutes, after a power cut at once. After a `go`, a board not heard of for 35
  minutes makes the campaign `broken` (`go_budget_s`).
- **The one window left.** Power that goes between a board's `go` and its commit:
  Mender takes that board back while the others have kept the release. The campaign
  ends as `broken`.
- **Whether the vehicle may be updated now** is asked at the start only:
  `enforce_sm`, `enforce_nm`, `enforce_phm` and the time window
  (`window_start_min`, `window_end_min`).
- **Calls** (`UcmCtlIf`; from outside through `com`'s `UcmView`): `Start`, `Go`,
  `Back` need the role `gs`; `GetCampaign` and `GetBoard` the role `operator`.
- **Who may write the key.** Whatever reaches `per` inside the vehicle's TIPC
  cluster: the vehicle is one trust. From outside only `com` leads there.

The former on-device lifecycle of `ucm` (`IDLE … ACTIVE`, `UcmGate`, `UcmFsm`) and
the separate service `vucm` are gone: their work is `theia-update`'s and this
record's.
