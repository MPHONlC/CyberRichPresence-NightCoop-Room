# CyberRichPresence NightCoop Room

Shows your NightCoop room code on a Discord button while you play Cyberpunk 2077 co-op. Friends see `NightCoop Room: <code>` on your profile and type it into the co-op menu. Linux only, for the Steam version of the game running through Proton.

It works with [CyberRichPresence](https://github.com/Alaxouche/CyberRichPresence), which puts your game status on Discord, and [NightCoop](https://nightcoop.net), the co-op mod. Neither is included here.

> [!NOTE]
> Anyone who can see your Discord activity can read the code while a session is up.

## Key features

- A small Python script that runs as a systemd user service and starts again at every login.
- When you host or join a session, it sets `Button2Label` in `CyberRichPresence.ini` to the room code, and CyberRichPresence picks up the change on its own.
- When the session ends, the game closes or the service stops, the button goes back to the label you had.
- Takes a `Button2Label` you change by hand as your new normal label, unless `CRP_IDLE_LABEL` is set.
- Finds the game folder through Steam's `libraryfolders.vdf`, unless `CP2077_DIR` is set.
- Looks for `Cyberpunk2077.exe` in `/proc`: every 3 seconds while the game runs, every 10 otherwise.
- Reads only new lines from `nightcoop.log`, and starts over when NightCoop begins a fresh log.
- Writes the ini to a temporary file and renames it into place, keeping its line endings and file permissions.

## Requirements

- Linux with systemd and Python 3
- Cyberpunk 2077 on Steam, running through Proton-CachyOS or GE-Proton
- CyberRichPresence and NightCoop
- Discord desktop app

## Files

- `cyberrichpresence-nightcoop-room.py`: the watcher
- `cyberrichpresence-nightcoop-room.service`: starts it when you log in

## Install

### 1. Let the game reach Discord

CyberRichPresence is a Windows mod, so it looks for Discord on a Windows pipe. Under Proton that pipe only exists while Proton's Discord bridge runs, and the bridge stays off until you set `PROTON_DISCORD_BRIDGE=1`.

Right-click the game in Steam, then Properties, General, Launch Options, and put it first:
```
PROTON_DISCORD_BRIDGE=1 %command%
```
If you already have launch options, such as the `WINEDLLOVERRIDES` line for RED4ext, keep them and add the variable in front:
```
PROTON_DISCORD_BRIDGE=1 WINEDLLOVERRIDES="winmm,version=n,b" %command%
```
Under Compatibility, pick Proton-CachyOS or GE-Proton.

Start the game and open the newest `red4ext/logs/cyberrichpresence-*.log` in the game folder:

- `Connected to Discord as ...`: it works, and your profile shows the CyberRichPresence card.
- `Discord is not reachable, retrying in the background`: the bridge isn't running. Check the launch option, the Proton version, and that Discord is open.

### 2. Check the second button

In the game folder, `red4ext/plugins/CyberRichPresence/CyberRichPresence.ini` needs a `Button2Label` and a `Button2Url` under `[Buttons]`, for example:
```ini
[Buttons]
Button1Label = Cyberpunk 2077
Button1Url = https://www.cyberpunk.net
Button2Label = Cyberpunk 2077 - NightCoop
Button2Url = https://nightcoop.net/index.html
```
The watcher only changes the `Button2Label` value. Whatever label you set there is the one it puts back after every session.

### 3. Install the watcher

In the folder you downloaded:
```sh
mkdir -p ~/.local/bin ~/.config/systemd/user
cp cyberrichpresence-nightcoop-room.py ~/.local/bin/
cp cyberrichpresence-nightcoop-room.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now cyberrichpresence-nightcoop-room.service
```
It runs from now on and starts again at every login. With the game closed it only checks every 10 seconds whether the game has started.

Then check what it found:
```sh
python3 ~/.local/bin/cyberrichpresence-nightcoop-room.py --check
```
It prints the game folder, the ini, whether the `Button2Label` line is there, NightCoop's log, and whether the game is running. It exits with 1 when the ini or the button line is missing.

### 4. If it can't find the game

It looks through the Steam libraries listed in `libraryfolders.vdf`, for native and Flatpak Steam. For a game anywhere else, test the folder first:
```sh
CP2077_DIR="/full/path/to/Cyberpunk 2077" python3 ~/.local/bin/cyberrichpresence-nightcoop-room.py --check
```
Then give the service the same folder:
```sh
systemctl --user edit cyberrichpresence-nightcoop-room.service
```
Add these lines where the editor tells you to, save, and restart the service:
```ini
[Service]
Environment="CP2077_DIR=/full/path/to/Cyberpunk 2077"
```
```sh
systemctl --user restart cyberrichpresence-nightcoop-room.service
```

## Using it

Start the game, load a save, then host a session or join one from NightCoop's co-op menu. The button changes a few seconds later. Loading a save without a session keeps your normal label.

## Uninstall

```sh
systemctl --user disable --now cyberrichpresence-nightcoop-room.service
rm ~/.local/bin/cyberrichpresence-nightcoop-room.py ~/.config/systemd/user/cyberrichpresence-nightcoop-room.service
rm -rf ~/.config/systemd/user/cyberrichpresence-nightcoop-room.service.d
systemctl --user daemon-reload
```
Stopping the service puts your normal label back first. The `rm -rf` line removes the settings from step 4, if you made any.

## Settings

All optional. Set them with `systemctl --user edit` as in step 4, one `Environment=` line each.

| Variable | Default | What it sets |
|---|---|---|
| `CP2077_DIR` | Found in your Steam libraries | The game folder |
| `CRP_INI` | `<game>/red4ext/plugins/CyberRichPresence/CyberRichPresence.ini` | The ini it edits |
| `NC_LOG` | `<game>/red4ext/plugins/NightCoop/nightcoop.log` | The log it reads |
| `CRP_ROOM_LABEL` | `NightCoop Room: {code}` | The label during a session; `{code}` becomes the room code |
| `CRP_IDLE_LABEL` | Your `Button2Label` | The label with no session up |

## Compatibility

- Made for NightCoop 0.2.1-beta-2.5.
- Tested on CachyOS with native Steam, Proton-CachyOS and Python 3.14. Not tested with Flatpak Steam or on Steam Deck.

## Known issues

- Clicking the button still opens its `Button2Url`. It doesn't join anyone.
- The code comes from NightCoop's log lines, so a NightCoop update that wont log them can stop the button from changing.

## Troubleshooting

```sh
journalctl --user -u cyberrichpresence-nightcoop-room.service
```
It only writes something when it can't find the ini, the ini has no `Button2Label` line, a write fails, or `CRP_ROOM_LABEL` has no `{code}`.

## Credits

- [CyberRichPresence](https://github.com/Alaxouche/CyberRichPresence) by Alaxouche, which puts your game status on Discord.
- [NightCoop](https://nightcoop.net), the co-op mod.
- Proton-CachyOS and GE-Proton, for the Discord bridge.

## Support

If you'd like to support my work, you can buy me a coffee.

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-aph0nlc-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/aph0nlc)
