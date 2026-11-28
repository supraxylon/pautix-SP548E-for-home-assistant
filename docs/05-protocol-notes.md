# Protocol notes

**Empty template.** Nothing has been decoded yet. Fill each section as the work plan reaches it.

Mark every statement with how sure it is:

- **confirmed**: sent from our own code, and the strip did the expected thing (give date and firmware)
- **seen**: observed in captures, not yet replayed
- **guess**: inferred, not observed

## Test unit

| Item | Value |
|---|---|
| Model text on the controller | |
| Brand on the packaging | |
| Firmware version (from the app) | |
| Hardware version (from the app) | |
| BanlanX app version | |
| Android version | |
| Strip: voltage, LED chip, pixels | |

## What the app can do

List of screens and controls (from phase 0).

## Bluetooth layout

### Advertisement

| Field | Value | Sure? |
|---|---|---|
| Local name | | |
| Service UUIDs | | |
| Manufacturer data (company ID, bytes, meaning) | | |

### Services and characteristics

| Service UUID | Characteristic UUID | Properties | Used for | Sure? |
|---|---|---|---|---|
| | | | | |

### Connection

- Pairing or bonding needed:
- Number of simultaneous connections allowed:
- Handshake (what the app sends first, what comes back):
- Keep-alive, if any:

## Comparison with known protocols

Which already-decoded sibling protocol this matches, and where it differs.

## Message format

```
offset  size  field       notes
```

- Byte order:
- Checksum:
- Counter or session value:
- Longest message; how longer data is split:

## Commands (app to controller)

| Command | Bytes | Parameters and ranges | Sure? |
|---|---|---|---|
| Power on | | | |
| Power off | | | |
| Brightness | | | |
| Colour | | | |
| Effect number | | | |
| Effect speed | | | |

## State reports (controller to app)

| Report | Bytes | Fields | When it is sent | Sure? |
|---|---|---|---|---|
| | | | | |

## Effect list

| Number | Name in the app | Has colour? | Has speed? | Has length? |
|---|---|---|---|---|
| | | | | |

## Strip set-up values

Chip types, colour orders and pixel-count limits, with the numbers the protocol uses for them.

## Custom patterns

Whether the mode exists, and its format.

## Not understood

Bytes and messages that are seen but not explained. Keep this list; do not delete entries until they
are explained.

## Differences between firmware versions
