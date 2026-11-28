# Goal and target result

## The problem

The SP548E is a low-cost Wi-Fi and Bluetooth controller for addressable LED strips. It is sold under
several brand names (Pautix among them) and is operated with the vendor's phone app, BanlanX. There is
no published way to control it from Home Assistant without the vendor's cloud.

## The goal

Control an SP548E from Home Assistant **locally, over Bluetooth, with no cloud account and no change
to the controller's hardware or firmware**, and publish the protocol and the code so that others with
the same controller can use them.

The method is to record what the phone app sends to the controller over Bluetooth, work out what each
message means, and reproduce it.

## What "done" looks like

Three levels. Each is a usable result by itself; later levels build on earlier ones.

### Level 1: minimum (the project is a success at this point)

- A written description of the Bluetooth protocol, complete enough that someone else could
  implement it in another language ([05-protocol-notes.md](05-protocol-notes.md)).
- A small Python library that connects to the controller and can: turn it on and off, set
  brightness, set a single colour, choose one of the built-in effects, set effect speed.
- A Home Assistant custom integration, installable through HACS, that:
  - finds the controller by itself through Home Assistant's Bluetooth support (including
    Bluetooth proxies);
  - is added through the user interface, with no YAML;
  - provides one `light` entity with on/off, brightness, colour and an effect list;
  - shows the controller's real state, including changes made with the remote control or the
    buttons, if the controller reports them.
- Tests for the library that run without any hardware.

### Level 2: target

Everything the phone app can set in normal use, as Home Assistant entities:

- Strip set-up: LED chip type, number of pixels, colour order.
- Effect speed, effect length or density, and any per-effect colour choices.
- Music-reactive mode and its sensitivity, if the controller has it.
- Timers or schedules held in the controller, if it has them.

### Level 3: stretch (depends on what the firmware can do)

- If the app has a mode for building custom patterns ("DIY" or similar): decode it, and add a
  web page inside Home Assistant for designing, saving and sending patterns.
- If the controller accepts live per-pixel data: expose that as well.

Whether level 3 is possible is not known. It is decided by what the firmware accepts, which phase 2
will show. If the firmware only offers built-in effects, the web page becomes an effect browser with
previews and saved presets, and that is an acceptable outcome.

## Out of scope

- The controller's Wi-Fi and cloud connection. It is not local and is expected to be encrypted.
- Replacing the controller's firmware.
- Wi-Fi set-up of the controller through this project. (Recording that step would also capture a
  Wi-Fi password; see [06-repository-rules.md](06-repository-rules.md).)
- Other controller models. Their owners are welcome to contribute, but the SP548E comes first.

## Principles

- **Proven on hardware.** A command counts as decoded only when it has been sent from our own code
  and the strip visibly did the expected thing.
- **Say what is not known.** Every claim in the protocol notes carries one of: confirmed by replay,
  seen in captures only, guessed.
- **Read-only before write.** Nothing is sent to the controller until phase 4. Commands that could
  change stored settings (pixel count, chip type, anything that looks like a firmware update) are
  replayed last, one at a time, with the original values written down first.
- **Interoperability only.** The work is based on observing our own device. No vendor code, no
  decompiled app sources and no vendor artwork go into this repository.
