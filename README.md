# Klean Timer

A compact countdown widget for KDE Plasma 6. I made it because I couldn't find a timer that was small enough for my panel, quick to set, and usable from the keyboard. The remaining time stays visible on the panel, so I can check it at a glance. When time runs out, a sound plays.

<p align="center">
  <img src="screenshots/popup-editing-vector.svg" width="200" />
  &nbsp;&nbsp;
  <img src="screenshots/popup-running-vector.svg" width="200" />
</p>

<p align="center">
  <img src="screenshots/panel-running.png" />
</p>

## USE

Click the widget to open the timer. Type a duration and press **Enter** to start.

### Keyboard (in popup)

| Key | Action |
| --- | --- |
| **Left / Right** | Switch unit |
| **Up / Down** | +/- 1 |
| **Shift + Up / Down** | +/- 5 (+/- 10 for seconds) |
| **Space** | Pause / resume |
| **R** | Reset |
| **Escape** | Close |

### Mouse (on widget)

| Action | Result |
| --- | --- |
| **Scroll** | +/- 1 min (5 min with Shift) |
| **Ctrl + Scroll** | +/- 1 sec (10 sec with Shift) |
| **Middle-click** | Pause / resume |
| **Left-click** | Toggle popup |

## Install

### Option A: Development (Live Symlink)

```sh
git clone https://github.com/Paladin-Tier-2/klean-timer.git
cd klean-timer
mkdir -p ~/.local/share/plasma/plasmoids
ln -sfn "$(pwd)" ~/.local/share/plasma/plasmoids/com.eko.kleantimer
./reload.sh
```

> [!WARNING]
> **Never** run `kpackagetool6 --upgrade .` if the applet is installed as a symlink. `kpackagetool6` follows directory symlinks during package uninstallation/upgrade and will nuke the repo. When developing with a symlink, use `./reload.sh`- it just restarts the plasmashell.

### Option B: Static

To install as an isolated package copy:

```sh
git clone https://github.com/Paladin-Tier-2/klean-timer.git
cd klean-timer
kpackagetool6 --type Plasma/Applet --install .
```
### Option C: Install from KDE Store

[Download from KDE store](https://store.kde.org/p/2383691/)

---

### Add to Panel

After installing with either option:

1. Right click your panel, and click **Add or Manage Widgets** 
2. Search for **Klean Timer** and add it to wherever you want.

Don't forget to bind the "activate widget" to a global shortcut so you can trigger popup anytime you want. The best way to use it.

## Finish cue

The alert sound is bundled in the repository at `contents/sounds/alarm-clock-elapsed.oga` and played using `pw-play` or `paplay`. You can customize or replace this file with any audio file of your choice. If playback of the bundled file fails, the player tries the system sound at `/usr/share/sounds/freedesktop/stereo/alarm-clock-elapsed.oga`.
