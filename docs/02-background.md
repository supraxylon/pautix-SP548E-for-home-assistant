# Background

## The controller

Taken from sellers' listings and the manual filed with the FCC. **None of this has been checked on
our own unit yet.**

| Property | Value | Source |
|---|---|---|
| Type | SPI controller for addressable RGB strips, one data output | manual |
| Supported strips | WS2811, WS2812B, WS2815, SK6812 and similar | listings |
| Supply | 5 to 24 V DC | manual |
| Pixels | up to 1200 | listings |
| Radio | Bluetooth and 2.4 GHz Wi-Fi in one chip; separate 2.4 GHz RF remote | manual |
| Chip | Beken BK7238 | one forum report |
| Phone app | BanlanX (Android and iOS) | manual |
| Connector | 3-pin (data, V+, ground) | listings |
| FCC ID | 2ATV8SP54XE | FCC filing |

## What is not known

These are the questions phase 1 and phase 2 answer.

1. Which Bluetooth services and characteristics the controller offers, and what it advertises.
2. Whether the Bluetooth link needs pairing, a handshake, or encrypted payloads.
3. Whether its protocol matches one already decoded for a sibling model.
4. Whether the controller reports its state (on connect, or when the remote is used).
5. Whether the app offers custom patterns, and how they are sent.
6. Whether it allows more than one Bluetooth connection at a time. If not, the phone app and Home
   Assistant cannot be connected together, which affects both capturing and daily use.
7. Whether the app works over Bluetooth without a vendor account.
8. Whether behaviour differs between firmware versions.

## Related work: read before starting

Sibling controllers from the same vendor have been decoded. The SP548E may use the same protocol or a
close variant, which would shorten the project a great deal.

- **UniLED** (`monty68/uniled` on GitHub): a Home Assistant custom integration covering many BanlanX
  controllers over Bluetooth. On its forum thread a user has asked for SP548E support; no reply
  confirming support was found. Read its BanlanX model definitions first.
- **sp542e-ha-bridge** (`xydac/sp542e-ha-bridge` on GitHub): controls a Pautix SP542E through a
  Bluetooth-to-MQTT bridge and refers to a "BanlanX 6xx" protocol. Same brand, neighbouring model.
- **Elektroda forum thread on the SP548E**: identifies the BK7238 chip. Relevant only as hardware
  background; replacing the firmware is out of scope here.

If phase 1 shows the SP548E speaks a protocol UniLED already implements, the right contribution may
be a patch to UniLED rather than a separate integration. That decision is made at the end of phase 1
(see [03-work-plan.md](03-work-plan.md)).

Respect the licences of those projects: learn the protocol from them and credit them, but do not copy
code unless its licence allows it and the copy is marked.

## Links

- Manual (FCC filing): https://fcc.report/FCC-ID/2ATV8SP54XE/7204654.pdf
- UniLED: https://github.com/monty68/uniled
- UniLED forum thread: https://community.home-assistant.io/t/custom-component-uniled-support-for-banlanx-led-hue-led-chord-type-controllers/490399
- Elektroda thread: https://www.elektroda.com/rtvforum/topic4064640.html
- Home Assistant, Bluetooth for integration authors: https://developers.home-assistant.io/docs/core/bluetooth/api/
