# VKB Spin Doctor

**Plug in a joystick, move your mouse, and your plane spins out of control?** Spin Doctor fixes that in one click.

Some games auto-bind your mouse to the same flight axes as your joystick. The result is a constant, uncontrollable roll or pitch the moment the mouse moves. Spin Doctor finds the game's bindings file, backs it up, and removes the mouse binding from the flight axes. If anything goes wrong, one button puts your original file back.

[![Support me on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/maloty)
[![Get it on Itch.io](https://img.shields.io/badge/Itch.io-Pay%20what%20you%20want-FA5C5C?logo=itch.io&logoColor=white)](https://maloty.itch.io/vkb-spin-doctor)

Spin Doctor is free. If it saved your evening, a coffee on [Ko-fi](https://ko-fi.com/maloty) or a few pounds on [Itch.io](https://maloty.itch.io/vkb-spin-doctor) keeps it going.

## What it does

| Game | Status |
|---|---|
| War Thunder | One-click mouse spin fix, with backup and restore |
| Elite Dangerous | One-click mouse spin fix, plus protection against binds resetting to default |
| Star Citizen | Detected, fix coming later |

It also has:

- **Process Conductor**: scans for common background apps and settings that fight your joystick (Steam Input, extra controllers and similar).
- **Windows Hardware Hardener**: checks Windows settings that cause USB devices to drop out.
- **Knowledge Base**: plain-English fixes for common joystick problems (device not detected, axis drift, inverted axes, bindings lost after updates).

Works with any joystick. It was built for VKB sticks but the spin bug isn't VKB-specific.

## How to run it

1. Install [Python 3](https://www.python.org/downloads/) (tick "Add Python to PATH" during install).
2. Download this project (green **Code** button, then **Download ZIP**) and unzip it.
3. Double-click `spin_doctor.py`, or run `python spin_doctor.py` in the folder.

No extra packages needed. Windows only.

## Safety

Spin Doctor always backs up a bindings file before changing it. Use **Restore Last Backup** to undo any fix. Close the game before you run a fix.

## Support

Spin Doctor is a one-person hobby project. If it helped:

- Buy me a coffee: [ko-fi.com/maloty](https://ko-fi.com/maloty)
- Pay what you want: [maloty.itch.io/vkb-spin-doctor](https://maloty.itch.io/vkb-spin-doctor)
- Star the repo on GitHub so other pilots can find it
