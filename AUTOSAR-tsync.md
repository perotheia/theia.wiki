# tsync — Time Synchronization

← back to **[[AUTOSAR]]**

## What ARA defines

`ara::tsync` provides a common, synchronized notion of time across the platform —
time bases disciplined from a grandmaster (PTP/gPTP over automotive Ethernet, or
GNSS) so that distributed ECUs agree on timestamps for fusion, logging, and
scheduling. Applications read a time base; the FC owns the disciplining.

## Our adaptation

Theia's `tsync` is a **thin control plane over Linux PTP** — it owns time and
nothing else, and no time source is compiled in.

- **No gpsd / chronyd / NTP, and no in-process GNSS driver.** A time source
  **registers** at startup (`TimeSourceRegistryIf`) and casts `TimeObservation`
  records; `TsyncCtl` selects the best live one. A GNSS receiver's driver, or a
  simulated clock, is such a source: a service of its own, outside `tsync`.
- **PTP** distributes the time: `ptp4l` and `phc2sys` (linuxptp) run as
  supervisor-owned `prebuilt` nodes (`Ptp4lProvider`, `Phc2sysProvider`). Stepping
  the system clock from a registered source (`clock_settime`) is gated by the
  config field `discipline_clock`, off by default.
- `TimeSource` enum is SYSTEM / PTP / EXTERNAL (a registered source) — **NTP was
  dropped** as a non-fit for the embedded target.

Practicality over spec: ARA assumes a richer time-base hierarchy; we ship PTP and a
registration seam for whatever source a board has. With no source registered and no
`ptp4l`, `tsync` falls back to the system clock and reports `UNAVAILABLE`.
