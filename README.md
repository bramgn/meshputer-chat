# meshputer-chat

A ncurses MeshCore chat for the M5 CardputerZero (works on any Linux terminal). One Python file.
It does not drive a radio itself: it talks to a MeshCore companion over TCP, normally the
[meshputer-radio](https://github.com/bramgn/meshputer-radio) daemon on the same machine.

## Install

```bash
git clone https://github.com/bramgn/meshputer-chat.git ~/git/meshputer-chat
~/git/meshputer-chat/meshputer-chat install
meshputer-chat
```

`install` makes a venv with the `meshcore` library (needs `python3-venv`), links `meshputer-chat` into
`~/.local/bin` and adds bash completion. History and settings of `cardputer-mc`, if present, are copied.
The radio must be running: `systemctl --user start meshputer-radio`.

## Use

```
meshputer-chat                        # the chat, with the radio on this machine
meshputer-chat --host HOST[:PORT]     # radio on another machine (there: meshputer-radio network up)
meshputer-chat --remote [USER@]HOST   # the same, through an ssh tunnel (no network access needed)

meshputer-chat send TARGET TEXT...    # also: read, contacts, addcontact, channels, info, advert,
                                      # ping, noise, listen
meshputer-chat update [--check]
meshputer-chat uninstall [--purge]    # --purge also removes history, settings and saved passwords
```

Press F4 (or F1) in the chat for all keys and `/commands`. On the CardputerZero the bar at the bottom sits
above the keys 4 to 8, and `z c f x` act as left, right, up and down.

**Actions** (F6) on a repeater has **Manage...** (asks the admin password if you are not logged in): name, location, TX power, owner info, clock,
advert, firmware version, password and reboot, without typing commands. The answers appear in the repeater's chat.

**Options** is a short menu: settings are under **Radio**, **Display** and **Keys 4-8** (Enter opens, Esc goes back).
Under **Keys 4-8** you choose what each of those five keys does (Help, Actions, Advert, Theme, ...) and how wide
the list on the left is. Options itself always stays on one of the keys; everything else is also reachable there.

**Screensaver** (Options > Display, or `/screensaver` to look now): a little mesh of your contacts and repeaters with
floods running through it. It shows the time and the number of unread messages; any key ends it. To see it, set
Screen off longer than the screensaver.

**Wake on message** (Options > Display): which messages switch a dark screen (or the screensaver) back to the chat
for 10 seconds: off, private (default), private + mentions, all.

**Screen off** (Options) darkens the CardputerZero's screen after a while without a key; any key brings it back,
and so can a message (see Wake on message). **Lock** (Options, `/lock`, or one of the five keys) ignores all keys until you
press Tab and then Enter. It guards against pressing keys by accident; it is not a password. Both work while the
chat is running.

**Alt+A** jumps to the next conversation with unread messages, private ones and mentions first, and back again when
there are none left.

With the radio on the Cardputer itself, the title bar says `no LoRa Cap` when the radio does not find the Cap
(needs a `meshputer-radio` that reports it).

**GPS** (Options, `/gps`, or one of the five keys) shows what the receiver on the Cap-LoRa sees. With a fix,
contacts and repeaters that advertise a position get a distance and direction. Your position stays in the app:
it is not given to the radio. Needs `enable_uart=1` in `/boot/firmware/config.txt`.

Sound, Bluetooth and network access are settings of the radio: see `meshputer-radio`.

Chat history and settings live in `~/.config/meshputer-chat`.

## License

MIT, see `LICENSE`.
