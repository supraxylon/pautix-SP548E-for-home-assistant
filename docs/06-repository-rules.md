# Repository rules

This repository is public. Whatever is pushed can be copied and cannot be taken back.

## Never commit

- **Raw capture files** (`btsnoop_hci.log`, `.cfa`, `.pcap`, `.pcapng`, Android bug reports). They
  hold the traffic and hardware addresses of every Bluetooth device near the phone.
- **Hardware addresses** of real devices. Write `AA:BB:CC:DD:EE:FF`.
- **Wi-Fi names and passwords**, and any capture of the controller's Wi-Fi set-up.
- **Account details**: e-mail addresses, vendor-app logins, tokens, cloud device IDs.
- **Anything about a particular home**: IP addresses, host names, room names, device names that
  contain a person's name, Home Assistant URLs, screenshots that show any of these.
- **Vendor material**: the app's package, decompiled sources, firmware images, logos, manual pages.
  Link to them instead.
- **Secrets of any kind**, including in tests and examples.

`.gitignore` blocks the usual capture file types, but it is a safety net, not the rule. Look at
`git status` and at the diff before every commit.

## Always

- Cleaned captures are text, reduced to the messages between app and controller
  ([04-capture-guide.md](04-capture-guide.md)).
- Examples use made-up values: `AA:BB:CC:DD:EE:FF`, `192.0.2.10`, `example.local`.
- State how sure each protocol claim is ([05-protocol-notes.md](05-protocol-notes.md)).
- Credit other projects whose published findings were used, with a link.
- Keep investigation scripts in `tools/` free of machine-specific paths and addresses; take them as
  command-line arguments.

## If something private was pushed

Removing it in a later commit is not enough: it stays in the history. Tell the repository owner at
once. A leaked password or token must be changed, whatever else is done.

## Naming and affiliation

This is an independent project. It is not affiliated with or endorsed by the makers or sellers of the
controller or the app. Product names are used only to say what the code works with.
