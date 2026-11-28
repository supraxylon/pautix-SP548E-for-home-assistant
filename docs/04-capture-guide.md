# Capture guide: recording the phone app

This is phase 2 of the [work plan](03-work-plan.md). It needs an Android phone with the BanlanX app,
a computer with Wireshark, and the controller powered with its strip attached.

Android can record everything its Bluetooth radio sends and receives into a file. We record while
pressing one control at a time in the app, then pick the relevant messages out of the file.

**The raw file is private.** It holds the traffic of every Bluetooth device the phone talked to in
that time (headphones, watch, car), and the hardware addresses of all of them. It is never committed.
See [06-repository-rules.md](06-repository-rules.md).

## Before recording

1. Switch off or disconnect other Bluetooth devices on the phone, to keep the file small and clean.
2. Make sure the app talks to the controller over **Bluetooth**, not over Wi-Fi or the cloud. If the
   controller has been joined to Wi-Fi, the app may prefer that route; putting the phone in flight
   mode with only Bluetooth switched on forces the Bluetooth route.
3. Do not record the controller's Wi-Fi set-up. That exchange contains the Wi-Fi name and password.

## Recording

1. On the phone: Settings, About phone, tap "Build number" seven times to enable developer options.
2. Settings, Developer options, switch on "Enable Bluetooth HCI snoop log". Then switch Bluetooth
   off and on again; the setting only takes effect after that.
3. Start a note with the clock time. For every action write one line: time to the second, what was
   pressed, the value. Example:

   ```
   14:02:10  open app, connect to controller
   14:02:40  power off
   14:02:50  power on
   14:03:05  brightness slider to 50 %
   14:03:20  brightness slider to 100 %
   14:03:40  colour: pure red
   ```

4. Leave about ten seconds between actions. Move sliders by tapping a position rather than dragging:
   a drag sends dozens of messages.
5. Keep each session short and about one subject (power and brightness; colours; effects; set-up).
6. When finished, switch the snoop log off again.

## Getting the file off the phone

The location differs between phone makers. The method that works on most:

1. Enable "USB debugging" in developer options and connect the phone to the computer.
2. Run `adb bugreport report.zip`.
3. Inside the zip, look for `FS/data/misc/bluetooth/logs/btsnoop_hci.log` (some phones use
   `btsnoop_hci.cfa` or a different folder).

Keep the file outside the repository folder.

## Picking out the messages

1. Open the file in Wireshark.
2. Find the controller's address: filter on `bthci_evt.bd_addr` or look at the connection made at
   the time of the first line of the note.
3. Filter to the attribute protocol for that connection: `btatt`.
4. The app's commands are "Write Request" or "Write Command" packets; the controller's replies and
   state reports are "Handle Value Notification" packets.
5. Match packets to the note by time.

## What goes into the repository

One text file per session in `captures/`, named for its subject, for example
`captures/power-and-brightness.md`. It contains:

- firmware version, app version, date;
- for each action: the note line, then each message as direction, characteristic UUID and bytes in
  hex.

Example of the form (the bytes here are made up):

```
14:02:40  power off
  app -> controller   char 0000xxxx-...   53 50 01 00 00 01
  controller -> app   char 0000yyyy-...   53 50 81 00 00 01 00
```

Replace every hardware address with `AA:BB:CC:DD:EE:FF`. Leave out packets that are not part of the
conversation with the controller. If a payload contains readable text, look at what it says before
committing it: device names can contain a person's name.

## Checklist of actions to record

Fill this from the phase 0 list of app controls. At least:

- [ ] connect and disconnect, with nothing else pressed (shows the handshake and any state report)
- [ ] power on, power off (three times each)
- [ ] brightness at 1 %, 25 %, 50 %, 75 %, 100 %
- [ ] colours: red, green, blue, white, black, and two mixed colours with known values
- [ ] effects: the first five, the last one, and one from the middle, by number
- [ ] effect speed at lowest, middle, highest
- [ ] effect length or density, if present
- [ ] music mode on, off, sensitivity, if present
- [ ] strip set-up: each chip type, pixel count at three values, each colour order
- [ ] custom-pattern mode, if present: the simplest possible pattern, then one change at a time
- [ ] timers or schedules, if present
- [ ] the remote control and the buttons on the controller, pressed while the app is connected
      (shows whether the controller reports its state)
