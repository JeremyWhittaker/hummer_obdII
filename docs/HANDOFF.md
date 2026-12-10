# Future maintainer handoff

This is the durable starting point for the next human or coding agent. Read
[Safety](SAFETY.md) first, then check this file against the live node before
making a change.

**Current state, 2026-12-10.** Both Bluetooth bonds are restored and recording
resumed. Until today the node had recorded nothing since the 2026-10-22 bond
loss described below: every session file between those dates is a 778-byte
header. The radar detector had lost its bond as well. BlueZ did not know it at
all, and the collector logged `no bonded R-series detector` every minute. The
watchdog reported `nothing to do (controller=up obd=? radar=?)` throughout,
because a device BlueZ no longer lists reads as unknown, not down. Both were
re-paired with the owner at the vehicle. The R8 was paired with the
unidenr8 project's own `uniden_r8.cli pair --confirm --seconds 25 --then-read`
while held in `BT Pairing` mode; it needed two attempts, and the collector
connected after a restart. The OBDLink was paired after its button was pressed:
a `KeyboardDisplay` agent answered `yes` to the six-digit confirmation, then
trusted it, with `hummer-drive` stopped for the attempt. That gave
`Paired`/`Bonded`/`Trusted: yes`. The existing `rfcomm0` bind then connected,
and the first new session logged state of charge, speed, wheel speeds and pack
power within 15 s. **Neither pairing needed sudo.** The system D-Bus policy
lets any user call `org.bluez`, so the ordinary account can pair, and only the
recorder stop/start needed root, which is already passwordless. The cause of
the October loss is still unproven. No package was installed between
2026-09-04 and 2026-12-10. `/var/lib/bluetooth` still carries its 2026-10-22
11:57 mtime and holds two subdirectories, but listing them needs root. The
journal is now persistent, so a recurrence will be recorded.

**State on 2026-10-22.** The node's last complete recording ended cleanly
at 09:51 MST with a whole final row, at the hour the previous evening's drain
predicted the 10% reserve — the automatic reserve shutdown's first apparent
occurrence, and still unproven, because the journal that holds its only two
records is volatile. The owner then powered the node directly; the board reads
4.197 V, 100%, external present, restore armed, no undervoltage.

Since that boot the **Bluetooth bond is gone** — paired and trusted lists both
empty, pairing store rewritten at 11:57 MST — so the recorder cannot open a
link. The binding and `/etc/default/hummer-rfcomm` are intact and the adapter
answers a direct page, so the repair is a re-pair of a known address, not a
setup. `scripts/recover-node-link.sh` drives both that and the journal fix from
a workstation; with no argument it only reports. The watchdog correctly declined
to treat an absent peer as a controller fault.

**Post-drive follow-up, 2026-10-21.** The node booted at 12:06 MST without the staged
Bluetooth repair and recorded two drives normally — 902 and 411 rows, 33.0 km,
mode-3 GPS in every row — so the October 20 controller hang did not survive a
power cycle. The owner then ran `scripts/repair-bluetooth-controller.sh` at
15:46 MST; the active watchdog source now matches the staged candidate, and the
recorder, radar collector and watchdog timer came back. Fresh-row acceptance is
met: 29 of 64 signals fresh, state of charge, 12 V rail, cell spread, the
26-position array and GPS mode 3 with 11 satellites. `/api/r8` carries
`telemetry_age_s`. The full suite is green (1,623 passed, 1 skipped, 4,195
subtests) and `scripts/restart-node-services.sh --check` now passes against the
live node, which it had never been run against before.

Three things are still open. The **radar detector has not connected at any
point this boot**, before or after the repair, and the reason is not
established. The node is **running on UPS battery right now** (3.949 V, 91%,
`external=False`), which is the state that ends in an automatic reserve
shutdown. And that shutdown would leave no trace, because the journal is
volatile: `/etc/systemd/journald.conf` has said `Storage=persistent` since
2026-09-03 and never took effect, since Raspberry Pi OS ships a later drop-in
setting `Storage=volatile`. Until an owner runs
`scripts/enable-persistent-journal.sh` on the Pi, the deferred UPS acceptance
cannot be confirmed after the fact no matter how often the cycle happens. See
the [drive audit](DRIVE_AUDIT_2026-10-20.md) and
[runbook](RUNBOOK.md#making-the-reserve-lifecycle-provable-a-journal-that-survives-power-loss).

**Post-drive follow-up, 2026-10-20:** access returned after the owner found a
possibly unplugged power cable. UPS input and restore both read enabled;
reserve monitor and recorder started normally after the 90-second GPS boot
wait. Root-owned UPS helper/hook hashes match source. The manual-button report
does not establish a restore failure when the input cable may have been absent;
a controlled cutoff/restoration test remains deferred.

The [drive audit](DRIVE_AUDIT_2026-10-20.md) found two recorded drives totaling
20.94 miles, with 3D GPS on all 762 rows, plus two radar-confirmed drives that
OBD logging missed. Raw wake probes inherited enhanced priority `ATCP14`;
the corrected probe establishes the already-approved standard address first.
Regression tests reproduce both wrong-address detection and the missed second
session. Radar cached-reading freshness was also fixed in `2fa69a6`.
The owner restarted both services at 11:46 MST. The dashboard's new packet-age
field and stale-value suppression are operationally verified. Subsequent
verification caught a Bluetooth controller hang: HCI timeouts, the recorder
blocked in `tty_wait_until_sent`, and stale radar packets, while cached
connected flags kept the existing watchdog from escalating.

A conservative watchdog fix requires both streams to be positively stale
alongside kernel-error evidence before overriding cached flags. It is staged
outside the active root import path and needs the owner-run
`scripts/repair-bluetooth-controller.sh` activation/recovery described in the
[runbook](RUNBOOK.md#controller-timeouts-with-cached-connected-flags).
**That step was completed by the owner on 2026-10-21; see the current-state
block at the top of this file for what it did and did not establish.**
At the 13:28 MST drive check, the reserve monitor remained active with its
original PID, the UPS reported 100% charge with external power and restore
enabled, and the USB GPS had a mode-3 position fix through the stable alias.
The Bluetooth recovery had not yet been applied: the old watchdog source
remained active and both OBD and radar readings were stale. Prior boot journals
were volatile, so yesterday's exact reserve cutoff is unavailable.

**For "what can this thing actually read?", go to
[the access matrix](ACCESS_MATRIX.md) rather than to any prose in this file.**
It is generated from the code, it covers what is *not* reachable as carefully as
what is, and every row carries a command that verifies it. This file describes
how to operate the node; that one describes what the node can see, and the two
have drifted from each other before.

## Mission

Maintain a small, read-only Hummer EV telemetry node without expanding vehicle
control authority. The current release proves standard OBD-II transport,
logging, decoding, storage, Bluetooth recovery, and e-paper status.

Since 2026-09-02 it also proves **supervised** enhanced reads: an exact,
enumerated identifier set behind its own narrower gate, and a drive/charge
session recorder that runs unattended (`hummer-drive.service`). The *unattended
collector* is a separate thing and is still disabled pending the power test; do
not conflate them.

**Since 2026-09-15 the mission has expanded to going deeper into the vehicle.**
With the owner's explicit authorization, the project now runs a bounded,
supervised scan of the service-22 identifier space to discover the identifiers
sourcing could not find (motor, inverter, body). It is read-only and
person-started, on a gate no unattended path can reach. `docs/DEEP_SCAN.md` is
the spec. Read-only-to-the-vehicle is unchanged; no write/control capability was
added.

## Non-negotiable invariants

1. Never send Mode 04 or any DTC-clear command.
2. Never send Mode 08 or a UDS write/control/security/reset/routine command.
3. Keep Mode 22 rejected **in `validate_command`**, the gate every unattended
   path uses, permanently. Services 02 and 06 were added on 2026-09-01 because
   they are standard and need no guessed identifier; that reasoning does not
   extend to Mode 22, and Mode 22 was *not* added to `ALLOWED_OBD_MODES` -- an
   import-time assertion fails the build if anyone adds it.
   On 2026-09-02 a separate, narrower gate `validate_enhanced_command()` was
   added for supervised reads of an exact enumerated identifier set
   (`ENHANCED_READ_DIDS`). For the recorded set, identifiers are never guessed,
   incremented or swept; each needs a fetchable source or a cross-validated scan
   result. **Do not write the count here** -- three hand-kept inventories in
   this project have gone stale, and `docs/GM_ENHANCED_CANDIDATES.md` now
   renders the list, each identifier's confidence level and where it answers
   directly from the gate.

   **On 2026-09-15 the project changed direction: it is now going deeper.** The
   vehicle's owner authorized a bounded, supervised scan of the service-22
   identifier space on their own truck, on a *third* gate
   (`validate_scan_command`) that no unattended path reaches. Sourcing is
   exhausted; a scan is the only route left to motor/inverter/body identifiers.
   This does not touch invariants 1, 2 or 4, and `validate_command` still
   refuses service 22. Read `docs/DEEP_SCAN.md` — it is the binding spec for the
   scan, its safeguards (parked, paced, DTC-bracketed, person-started), and the
   build checklist. This is the current front of the project.

   On 2026-09-03 two further gates were added for passive capture:
   `validate_monitor_setup_command` (the production gate plus `STCMM0`) and
   `validate_monitor_stream_command` (`STMA` alone). `_ALLOWED_AT_EXACT` was
   **not** widened, deliberately: it feeds `validate_command`, which is the
   unattended collector's gate. `hasattr(SerialTransport, "capture")` must stay
   `False`.
4. Every command must pass `safety.validate_command()` immediately before
   serial I/O; do not add a bypass.
5. Preserve raw TX/RX bytes append-only before parsing.
6. Never commit credentials, private network identifiers, adapter addresses,
   an unmasked VIN, JSONL transcripts, SQLite databases, or provisioning
   captures.
7. Treat a sleeping vehicle as a wait condition. Do not increase traffic to
   wake it. While asleep the recorder sends **only `ATRV`**, which reaches no
   module. If you change `WAKE_VOLTS`, read its comment first: it has been wrong
   twice, and each measured state now has a test asserting how it is classified.
8. Keep the continuous collector disabled until the physical power gate is
   satisfied. Overnight stability **is** now observed — 6.8 hours asleep with
   the hardware attached, rail at 12.80 V, and a second 2.5-hour sleep the same
   day whose settled slope was flat at +0.0 mV/hour. What remains is the half that
   matters most: whether the vehicle still sleeps while the collector is
   *actively polling*. Every sleep observation so far had polling stopped,
   which is the correct control and is not the condition being gated.

## Last verified deployment state

| Component | State |
|---|---|
| Pi | Raspberry Pi Zero 2 W, Debian 13, headless multi-user target |
| Network | mobile 2.4 GHz profile preferred; stationary profile retained as fallback; SSH key login works |
| Display | Waveshare 2.13-inch V4; service enabled and active; shows host/network/uptime/temperature/OBD state |
| Adapter | OBDLink MX+ paired, bonded, trusted |
| Transport | one SDP-confirmed Serial Port channel; `/dev/rfcomm0`; persistent service enabled |
| Protocol | AUTO, ISO 15765-4 (CAN 29-bit / 500 kbit/s) |
| Probe | completed and reviewed; raw transcript remains private on the Pi |
| Collector | one-shot proven; continuous unit disabled and config flag false |
| Recorder | `hummer-drive.service` enabled and active — the thing that actually collects. Writes one CSV per wake period to `evidence/sessions/` |
| Passive capture | `hummer-obd-passive` exists and was run once, 2026-09-04: **zero bytes in 30 s**. There is no passive data stream at this connector; see `docs/VALIDATION.md` |
| Battery | **PiSugar3** at 0x57 on I2C bus 1; root-owned reserve monitor enabled and active since 2026-10-19. Three low readings 30 s apart trigger graceful shutdown at 10% or 3.40 V, only without external input. Restore bit set; late output-cut hook installed. Physical cutoff/restoration test deferred |
| Upload | disabled, endpoint empty |
| Tests | run the suite rather than reading a number here; it has gone stale in this table before |

**Power follow-up, 2026-10-19:** the current boot reads PiSugar3 correctly and
the API serves `array_2b43`; Claude's prior service-restart handoff is resolved.
The board reports restore enabled. A standalone 10% reserve monitor, root-owned
service installation and late UPS output-cut hook were installed manually
using `scripts/install-pisugar3-power.sh`. Fresh runtime logs and matching
root-owned file hashes verified activation; the recorder was not restarted.
**Physical power-cycle acceptance is deferred at the owner's request to keep
the Pi online.** The operator also installed the GPS repair using
`scripts/install-gps-hotplug.sh`. At 14:12 MST, gpsd served a live SiRF 3D fix
through `/dev/hummer_gps`, now resolving to `ttyUSB0`; the recorder's GPS reader
subsequently confirmed a 3D fix using eight satellites. The matched udev rule,
device alias and stock hotplug unit are active; both recorders stayed running.
Physical unplug/replug acceptance remains pending. See
[USB GPS setup](RUNBOOK.md#usb-gps-naming-and-hotplug). Do not
call automatic return verified until the complete shutdown/input-restoration
sequence passes. See the
[power installation](RUNBOOK.md#pisugar3-reserve-shutdown-installation) and
[audit](POWER_AUDIT_2026-10-19.md).

The final controlled reboot was also accepted: both SSH paths returned in about
36 seconds, all required infrastructure/display/RFCOMM services were active,
the bond and channel survived, transcript hashes were unchanged, the collector
remained off, and the full on-Pi suite passed.

The public repository intentionally omits the Pi's address, tailnet name,
adapter MAC, SSIDs, and VIN. Discover live values locally rather than adding
them to this file.

## Reading the vehicle's state before you touch anything

Three adapter readings distinguish the states that otherwise look identical:

| Reading | Meaning |
|---|---|
| positive data from 5-8 ECUs | vehicle serving diagnostics |
| `7F <service> 22` from ECU `28` alone | `BSCM-BrakeSystem` alive, refusing (`conditionsNotCorrect`). Not the gateway; that is `45` |
| `NO DATA` **and** `ATCS T:00 R:00` | protocol right, request sent, bus silent: vehicle asleep |
| `SEARCHING... / UNABLE TO CONNECT` | auto-detect found nothing: vehicle asleep |

`ATCS T:00 R:00` is what makes "asleep" distinguishable from "adapter or wiring
fault". If you must check the bus state, force `ATSP7` rather than repeating
`ATSP0`: the protocol is known, and auto-search walks initialisation sequences
this vehicle has no use for.

## Start-of-work checklist

From a trusted checkout:

```bash
git status -sb
git pull --ff-only
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest -q
```

On the Pi, using a private SSH target:

```bash
hostname
uptime
systemctl --failed --no-pager
systemctl is-enabled hummer-display hummer-rfcomm hummer-btdiscover hummer-collector
systemctl is-active hummer-display hummer-rfcomm hummer-btdiscover hummer-collector
rfcomm
ls -l /dev/rfcomm0
```

Do not run a probe simply to discover state. First inspect existing private
logs, SQLite sessions, and journals. `hummer-obd-live` and `hummer-obd-analyze`
read what the recorder already wrote and open no serial device, so they are safe
to run at any time, including while the vehicle is being driven.

**Only one process may own `/dev/rfcomm0`.** Anything that transmits needs
`hummer-drive` stopped first, and the sessions pulled to a workstation before
that. Data first.

## Safe next milestone

The next meaningful milestone is a power/sleep experiment, not a new decoder:

1. ~~confirm whether the Pi supply is ignition-switched or always live~~ —
   **answered on 2026-09-01: the OBD-II port is always live.** The adapter's
   own `STDIX` counters showed a continuous multi-hour power-on session
   spanning periods when the vehicle was off, and the owner independently
   observed the port still powered after the truck shut itself down. Treat the
   Pi and adapter as a permanent parasitic load;
2. ~~measure baseline 12 V with the vehicle asleep~~ — **done 2026-09-02**: a
   6.8-hour sleep with the hardware attached, rail settling at 12.80 V, zero
   CAN traffic throughout (`ATCS T:00 R:00` on all 127 samples). A parasitic
   *current* figure is still missing and needs either a much longer window or a
   meter in series; a 6.8-hour voltage trace cannot separate drain from
   surface-charge relaxation;
3. observe a complete vehicle sleep/wake cycle with the Pi and OBDLink attached
   while the continuous collector remains off. **Partly answered 2026-09-01**:
   with polling stopped, the vehicle reached sleep about five minutes after
   parking (13.9 V to 12.7 V), observed by `hummer-obd-voltage` with zero CAN
   traffic. Still open: whether the rail holds at rest over hours, and whether
   the vehicle still sleeps while the collector is actively polling;
4. if safe, run a time-bounded polling trial and verify the vehicle still
   sleeps; and
5. record measurements, duration, service state, and rollback criteria.

Only a successful physical result permits changing both
`collector.enabled = true` and the systemd enable state. If the result is
uncertain, leave both off.

One encouraging observation, which is **not** sufficient on its own: the
vehicle powered itself off normally with the adapter connected, shortly after
diagnostic traffic. Adapter presence did not hold it awake. That says nothing
yet about a two-second polling loop.

`hummer-collector-trial.service` is installed and reports `static`: it cannot
be enabled at boot, only started deliberately for one bounded run. Use it, or
`scripts/run_trial.sh` when there is no stable link for `sudo`.

Step 4 now has real tooling. `hummer-obd-collector --duration-s S
--poll-interval-s S --force` runs a bounded trial that stops itself, and
`hummer-obd-capabilities` reports node state without ever opening
`/dev/rfcomm0`, so it is safe to run at any point during a sleep observation.

## Change procedure

For any code change:

1. state which safety invariant and data path are affected;
2. add focused tests before live deployment;
3. run the full hardware-free suite;
4. deploy without restarting the collector;
5. run `scripts/pi_smoke.sh` (it sends no vehicle commands);
6. verify the relevant systemd unit loaded the new bytes; and
7. update README and the applicable document in `docs/`.

For a command-set change, also follow the five-part change-control process in
[Safety](SAFETY.md). The first live request must be supervised and preserved in
a byte-exact transcript.

## Private state locations

```text
/home/jeremy/hummer-obd/config/hummer.toml
/home/jeremy/hummer-obd/logs/raw/
/home/jeremy/hummer-obd/data/hummer_obd.sqlite3
/home/jeremy/hummer-obd/evidence/
/etc/default/hummer-rfcomm
```

These paths are operational state, not source. Back them up privately and do
not solve a missing-source problem by copying them into Git.

## Known pitfalls

- The Pi Zero 2 W is 2.4 GHz-only. A saved 5 GHz hotspot SSID never associates.
- NetworkManager priority does not preempt an already healthy connection; use
  the guarded switch script for a deliberate move.
- The validated OBDLink requires interactive six-digit pairing confirmation;
  a headless BlueZ agent fails.
- A bonded adapter may no longer be discoverable. Recovery must inspect known
  BlueZ devices, not assume a fresh scan will find it.
- The adapter exposes a non-SPP service as well as Serial Port. Bind only the
  channel under the Serial Port / `STN-SPP` record.
- 29-bit CAN replies have a four-byte identifier before the ISO-TP PCI byte and
  must be reassembled independently per ECU.
- Large package purges can make a Zero 2 W appear offline for a long time due
  to SD-card I/O and thermal throttling. Never interrupt `apt`/`dpkg` blindly.
- An unchanged e-paper screen may be intentional; identical frames are skipped.
- **Never run mutation testing in the shared working tree.** A review agent
  mutated `safety.py` to check whether a test would catch it, added
  `"ATMA",  # MUTANT` to the read-only allowlist, and left it there. `ATMA` is
  the passive-CAN monitor command, so the mutation had quietly opened the one
  boundary this project exists to hold. It was caught by the routine
  `git diff -- src/hummer_obd/safety.py` check and never reached a commit, but
  a second agent committed from the same tree minutes later and the only reason
  nothing bad landed was timing. Mutation testing belongs in a `git worktree`,
  and `git diff -- src/hummer_obd/safety.py` must be empty before every commit
  regardless.

- **Pi-only code in `display/status.py` runs for real on the dev host.**
  `_read_wifi()` shells out to `nmcli`, and its `_run()` guard only checks
  `shutil.which`, which is not a test for "am I the Pi" — `nmcli` exists on
  every dev box. Running the status renderer or its tests off-Pi triggers a
  real Wi-Fi scan on the workstation, which prompts Jeremy for a password on
  his RDP desktop ("System policy prevents Wi-Fi scans"). Open item with
  evidence and the requested fix:
  [AGENT-TODO-wifi-scan.md](AGENT-TODO-wifi-scan.md).

## Definition of done

A future change is complete only when tests pass, the deployed process has
loaded the changed code, private/runtime files remain untracked, documentation
matches reality, the commit is pushed, and any intentionally disabled safety
gate remains disabled unless its exact prerequisite was proven.
