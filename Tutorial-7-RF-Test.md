← [[6. Provision a board + deploy from the Ground Station|Tutorial-6-Provision-Deploy]] · [[Tutorial index|Tutorial]] · [[8. Observe in the supervisor GUI|Tutorial-8-Operator-GUI]] →

---

# Chapter 7 — Write a Robot Framework test

Theia ships a **Robot Framework** harness, `rf-theia`, that drives a live system the
way an external tool does — over the `com` gRPC bridge and the artheia **probe** (a
Python client that speaks a node's TIPC `gen_server` wire). You write tests in
`.robot` files that *cast/call* your nodes and *assert* on replies and trace records.

Back to the **developer** hat for this chapter.

## 7.1 What you can drive

There are two surfaces:

- **cast / call a node** — `theia cast` and `theia call` send a typed message (the
  same `Inc`/`Get` you defined in `.art`) to a live node over the probe. They are
  command-line verbs, not library keywords; a test wraps them in a few lines of
  Python (§7.3).
- **the keyword library**, `Library  rf_theia.TheiaTestLibrary`:
  - **drive an FSM** — generic hybrid-automata keywords (`Start Statem Stack`,
    `Emit Statem Event`, `Wait For Statem State`, `Assert Statem Data`) for
    `GenStateM` nodes (§7.6).
  - **assert on traces** — `Open Trace`, then `Assert Eventually` / `Assert Always` /
    `Assert Never` over the trace records.
  - **supervision** — `Crash Child`, `Assert Restart Order`, `Assert Healthy`.

> **Never test over raw TIPC.** Always go through the probe — it's built from your
> `.art`, so it speaks the exact wire your node expects.

## 7.2 The harness layout

Tests live in your workspace under `tests/`. A scenario is a `.robot` file,
optionally with a small Python helper library (`*_lib.py`) for anything Robot
keywords can't express directly. The Theia repository holds worked examples:

```
ci/test/
  s2_demo.robot                       call the counter of the four-process demo
  user_flow_lib.py                    its helper: the `Theia Call` keyword
testing/scenarios/services/sm/
  sm_fsm.robot                        drive a gen_statem, wait for its states
```

## 7.3 Write a test for the counter

The test casts `Inc` at the **live** `CounterNode`, calls `Get`, and asserts the
accumulated delta. Two files.

First the helper, `tests/counter_lib.py`: two keywords over `theia cast` and
`theia call` (the same shape as `ci/test/user_flow_lib.py` in the Theia repository):

```python
"""Robot keywords over `theia cast` / `theia call`."""
import json
import subprocess

from robot.api.deco import keyword, library


def _theia(*args):
    p = subprocess.run(["theia", *args], capture_output=True, text=True, timeout=30)
    if p.returncode != 0:
        raise AssertionError(f"theia {' '.join(args)} failed:\n{p.stdout}\n{p.stderr}")
    return p.stdout


@library(scope="SUITE")
class counter_lib:

    @keyword("Theia Cast")
    def theia_cast(self, node, msg, data="{}"):
        """`theia cast <node> <msg> --data <json>` — fire-and-forget."""
        _theia("cast", node, msg, "--data", data)

    @keyword("Theia Call")
    def theia_call(self, node, op, data="{}"):
        """`theia call <node> <op> --data <json>`; returns the reply as a dict."""
        lines = _theia("call", node, op, "--data", data).strip().splitlines()
        for i, line in enumerate(lines):
            if line.strip().startswith("{"):
                return json.loads("\n".join(lines[i:]))
        raise AssertionError("no JSON reply from theia call")
```

Then the scenario, `tests/counter.robot`:

```robotframework
*** Settings ***
Documentation    CounterNode — cast Inc, call Get, assert the accumulated value.
...              Runs against a LIVE counter, so start it first (§7.4).

Library          ${CURDIR}/counter_lib.py
Force Tags       counter    live


*** Test Cases ***
Counter Accumulates Increments
    [Documentation]    cast Inc{n=5} twice, then call Get → delta +10.

    # read the starting value (so the test is idempotent across re-runs).
    ${before}=     Theia Call    CounterNode    Get

    # cast Inc — fire-and-forget (drives handle_cast).
    Theia Cast     CounterNode    Inc    {"n": 5}
    Theia Cast     CounterNode    Inc    {"n": 5}

    # call Get — request/reply (drives handle_call), assert the delta.
    ${after}=      Theia Call    CounterNode    Get
    ${delta}=      Evaluate    ${after}[value] - ${before}[value]
    Should Be Equal As Integers    ${delta}    10
```

The node name (`CounterNode`), the message names (`Inc`, `Get`) and the fields (`n`,
`value`) are exactly what you declared in `package.art`: `theia cast`/`call` resolve
them from the workspace's `.art`. The mapping is 1:1 — that's the payoff of modelling
in `.art`. `Theia Call` returns the reply as a dict, so `${after}[value]` reads a field.

> **The library's own probe surfaces.** For a `GenStateM` node the library has the
> statem keywords of §7.6. For richer scenarios (co-located drivers, loop transports)
> it also has `Load Rig` + `Run Component`/`Component Call` with a Python *prober*
> from its component registry (`Echo`, `Sink`, `SmProber`, `SmStub`) — see
> `testing/scenarios/_selftest/components/` in the Theia repository.

## 7.4 Bring up the stack the test probes

`theia cast`/`call` reach a **live** node, so the counter must be running. Build,
stage, and start it (the Chapter 5 loop):

```sh
bazel build //apps/...
theia install single
theia start -d                # CounterNode now live on its TIPC address
```

## 7.5 Run the test

With the `rf-theia` wheel installed in your venv (Chapter 1, §1.5) and the stack up:

```sh
# from your workspace root (`theia` takes the current directory as the workspace)
robot tests/counter.robot
```

Robot runs your cases against the live node and writes
`log.html` / `report.html` with pass/fail + the captured trace. A green report means
your live FC behaves as specified.

## 7.6 Assert on traces (the deeper test)

For nodes that emit `Tracer` records (state machines, periodic loops), you don't poke
and read — you **wait for a trace**:

```robotframework
# attach to the running rig, then drive a gen_statem node and wait for its states
# (the machine-state FSM of the `sm` service):
Start Statem Stack        node=sm_daemon    gate=SmGate    tester=SmTester
...                       art=system/services/sm/package.art
Emit Statem Event         SystemBoot
Wait For Statem State     STARTING    within=4s
Emit Statem Event         StartupComplete
Wait For Statem State     RUNNING     within=4s
```

`Assert Statem Data  <field>=<value>` then checks the data of the last transition
observed. This is how you test *internal* behaviour without a request/reply port — the
node self-describes via traces, the harness decodes and asserts. The trace arrives
through the `log` service, so the rig must run the services (these lines are from
`testing/scenarios/services/sm/sm_fsm.robot` in the Theia repository, which runs
against the `services` rig).

---

**You now have:** a Robot Framework test that drives your FC over the probe and
asserts on its behaviour — runnable in CI.

**Next:** [[Chapter 8 — The operator GUI|Tutorial-8-Operator-GUI]], to watch the whole
thing live.

---

← [[6. Provision a board + deploy from the Ground Station|Tutorial-6-Provision-Deploy]] · [[Tutorial index|Tutorial]] · [[8. Observe in the supervisor GUI|Tutorial-8-Operator-GUI]] →
