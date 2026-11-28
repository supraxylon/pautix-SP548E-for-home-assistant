# Work plan

Eight phases, in order. Each lists what to deliver and how to tell it is finished. Do not start a
phase before the one before it is finished, except where noted.

Before any commit, read [06-repository-rules.md](06-repository-rules.md).

## Planned layout of the repository

```
docs/                                the documents you are reading
tools/                               small scripts used during the investigation (scan, dump, replay)
captures/                            cleaned extracts of captures, as text (never raw capture files)
src/sp548e/                          the Python library (no Home Assistant imports)
tests/                               tests for the library; run without hardware
custom_components/sp548e/            the Home Assistant integration
hacs.json, LICENSE, README.md
```

Names may change; if they do, update this section.

## Phase 0: write down what we have

No connection to the controller.

Deliver, in `docs/05-protocol-notes.md` under "Test unit":

- the text printed on the controller and its packaging (model, brand, any version);
- the firmware version and hardware version shown in the BanlanX app;
- the BanlanX app version and the Android version;
- the strip: voltage, LED chip, number of pixels;
- a list of every screen and control in the app (this becomes the checklist for phase 2), including
  whether a custom-pattern mode exists and whether the app works without an account.

Finished when: someone who has never seen the app could list everything it can do.

## Phase 1: look without touching

Read-only. Nothing is written to the controller.

1. Scan for Bluetooth advertisements and record what the SP548E advertises: name, service UUIDs,
   manufacturer data. Record it with the phone app closed and with the controller on Wi-Fi and off
   Wi-Fi, if that is easy to arrange.
2. Connect and list every service, characteristic and descriptor with its properties (read, write,
   notify). Read every readable characteristic. Subscribe to every notifying one and record what
   arrives while the remote control is used.
3. Compare with the BanlanX models in UniLED and with the SP542E bridge.

Tools: a script in `tools/` using the Python package `bleak`, or the Android app nRF Connect for a
first look. The script is preferred because its output can be committed.

Deliver:

- `tools/scan.py` and `tools/dump_gatt.py`;
- their output in `captures/` with the hardware address replaced;
- the "Bluetooth layout" section of the protocol notes filled in;
- a short written answer to: does this match a protocol that is already decoded?

Finished when: the comparison is written down and the decision below is made.

**Decision at the end of phase 1** (owner decides, see "Open decisions"):

- Protocol matches one UniLED implements: try adding the SP548E to UniLED first. If that works, this
  repository becomes the write-up plus the upstream patch, and phases 5 and 6 shrink to that patch.
- Protocol is new or only partly matches: continue with all phases here.

## Phase 2: record the app

Follow [04-capture-guide.md](04-capture-guide.md).

Deliver:

- one cleaned extract per action in `captures/`, each with the action list that produced it;
- coverage of every control listed in phase 0.

Finished when: every control in the phase 0 list has at least one capture, and each simple control
(on, off, brightness, colour) has at least three captures with different values.

## Phase 3: decode

Work out the message format: header, command number, length, payload, checksum, any counter or
session value. Work out the connection sequence: what the app sends first, and what the controller
answers.

Order of attack: on/off, brightness, colour, effect number, effect speed, then everything else.
Change one value at a time between captures and compare.

If payloads look random and differ for the same action, suspect encryption or a rolling value. Write
that down and stop for a decision: it may end the project or change its method.

Deliver: `docs/05-protocol-notes.md` filled in, every entry marked "seen in captures".

Finished when: every byte of the simple commands is explained or explicitly marked unknown.

## Phase 4: replay

The first phase that writes to the controller.

1. `tools/send.py`: connect, send one message given as hex, print any reply.
2. Replay recorded messages exactly. Then build new ones (a brightness never captured, a colour never
   captured) and check the strip follows.
3. Settings stored in the controller (chip type, pixel count, colour order) are replayed last, one at
   a time, after writing down the current values. Do not replay anything that looks like a firmware
   update, a factory reset or Wi-Fi set-up.

Deliver: entries in the protocol notes upgraded to "confirmed by replay", with the date and firmware
version.

Finished when: every level 1 feature in [01-goal.md](01-goal.md) has been driven from our own script.

## Phase 5: library

`src/sp548e/`: pure Python, depends on `bleak` only, no Home Assistant imports.

- Encoding and decoding of messages as plain functions with no input or output, so they can be tested
  without hardware.
- A device class: connect, disconnect, reconnect after a drop, send commands, keep the last known
  state, call back on state changes.
- Tests in `tests/` built from the cleaned captures: each recorded message must decode to the action
  that produced it, and encoding that action must give the same bytes.
- A small command-line tool for manual checks.

Finished when: tests pass in continuous integration, and the command-line tool controls the real
strip.

## Phase 6: Home Assistant integration

`custom_components/sp548e/`.

- Discovery through Home Assistant's Bluetooth support, using a matcher in `manifest.json` built from
  what phase 1 found. Must work through Bluetooth proxies; use `bleak-retry-connector` and never talk
  to an adapter directly.
- Config flow: discovered device, confirm, done. Manual entry by address as a fallback.
- Level 1: one `light` entity (on/off, brightness, colour, effects).
- Level 2: `number` and `select` entities for speed, length, chip type, pixel count, colour order;
  set-up values in the "configuration" entity category.
- Availability that follows the real connection; state updated from notifications if the controller
  sends them, otherwise assumed state.
- Decide and document the connection policy: stay connected, or connect per command. Stay-connected
  is faster but blocks the phone app if the controller allows only one connection.
- Checks in continuous integration: `hassfest` and the HACS validation action.
- Diagnostics download that leaves out the hardware address.

Finished when: a fresh Home Assistant install can add the integration through HACS, find the
controller and control it, and the two checks pass.

## Phase 7: patterns (stretch)

Only if phase 2 found a custom-pattern mode or per-pixel control.

- Decode and replay it (phases 3 and 4 again, for that mode).
- Add services for sending a pattern.
- Add a page in Home Assistant for designing and saving patterns.

If the firmware has neither: build an effect browser instead (names, short descriptions, saved
presets as scenes), and say plainly in the README that custom patterns are not possible on this
controller.

## Phase 8: release

- README: what works, what does not, tested firmware versions, installation, known limits,
  "not affiliated with the vendor".
- A tagged release; submission to the HACS default list is optional.
- Post in the UniLED forum thread where SP548E support was requested, linking the protocol notes.

## Risks

| Risk | Effect | What to do |
|---|---|---|
| Payloads are encrypted or need a bonded pairing | May stop the project | Found in phases 1 to 3; stop and decide |
| The app insists on a cloud account | Capturing needs an account | Use a throwaway account; never commit its details |
| Only one Bluetooth connection allowed | App and Home Assistant exclude each other | Document; choose connect-per-command |
| Firmware versions differ | Works on one unit only | Record versions everywhere; ask for reports |
| Custom patterns do not exist | Level 3 not reachable | Effect browser instead |
| A replayed command changes stored settings badly | Strip shows wrong colours or length | Write down originals first; the phone app can set them back |

## Open decisions for the repository owner

1. **Licence.** Home Assistant integrations are commonly MIT or Apache-2.0. Nothing should be
   committed beyond these documents until a `LICENSE` file exists.
2. **Own integration or UniLED patch**, decided after phase 1.
3. **Integration domain name.** `sp548e` is used in this plan as a placeholder. A vendor-neutral name
   may age better if sibling models are added later.
4. **Which machine does the investigation.** Any Linux or Windows machine with Bluetooth within range
   will do for phases 1 and 4; it does not have to be the Home Assistant machine.
