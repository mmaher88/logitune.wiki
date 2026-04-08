# Getting Started

## Installation

### Ubuntu 24.04 (OBS repo)

```bash
echo 'deb http://download.opensuse.org/repositories/home:/mmaher88:/logitune/xUbuntu_24.04/ /' \
  | sudo tee /etc/apt/sources.list.d/logitune.list
curl -fsSL https://download.opensuse.org/repositories/home:mmaher88:logitune/xUbuntu_24.04/Release.key \
  | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/logitune.gpg > /dev/null
sudo apt update && sudo apt install logitune
```

### Fedora 42 (OBS repo)

```bash
sudo dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/home:mmaher88:logitune/Fedora_42/home:mmaher88:logitune.repo
sudo dnf install logitune
```

### Arch Linux (AUR)

```bash
yay -S logitune
```

Or build from source:

```bash
bash scripts/package-arch.sh
sudo pacman -U logitune-*.pkg.tar.zst
```

### Manual package install

Download from the [Releases](https://github.com/mmaher88/logitune/releases) page:

```bash
# Ubuntu/Debian
sudo apt install ./logitune-VERSION_amd64.deb

# Fedora
sudo dnf install logitune-VERSION.rpm
```

Native packages automatically install udev rules and set device permissions — no manual `udevadm` steps needed. On GNOME, the Shell extension for focus tracking is also installed automatically.

### From Source

See [Building](Building) for full instructions. The short version:

```bash
git clone https://github.com/mmaher88/logitune.git
cd logitune
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build
sudo cmake --install build
logitune
```

## First Run

### udev Rules

Logitune needs read/write access to hidraw devices and uinput for keystroke injection. The udev rules file (`data/71-logitune.rules`) contains:

```
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="046d", TAG+="uaccess"
KERNEL=="uinput", SUBSYSTEM=="misc", TAG+="uaccess"
```

**If you installed a native package** (`.deb`, `.rpm`, or AUR), the rules are installed and activated automatically — no manual steps needed.

**If you installed from source** (`make install`), the rules are also installed automatically.

**If you built without installing**, install the rules manually:

```bash
sudo cp data/71-logitune.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

The `uaccess` tag grants access to the currently logged-in user without requiring `root` or group membership. After installing the rules, unplug and replug your device (or reboot).

### Permissions Check

If Logitune starts but shows "No device connected":

1. **Check hidraw access**: `ls -la /dev/hidraw*` — your user should have `rw` access to Logitech devices
2. **Check uinput access**: `ls -la /dev/uinput` — needed for keystroke injection
3. **Check the device is detected**: Run with `--debug` flag to see device scanning logs

```bash
logitune --debug
# or, if running from the build directory:
./build/src/app/logitune --debug
```

### GNOME-Specific Setup

On GNOME Wayland, Logitune uses a Shell extension for focus tracking (per-app profile switching). On first run:

1. The app detects your GNOME Shell version and installs the correct extension variant (v42 for GNOME 42-44, v45 for GNOME 45+) to `~/.local/share/gnome-shell/extensions/logitune-focus@logitune.com/`
2. The extension is enabled automatically via D-Bus
3. A **Shell restart may be required** for the extension to take effect — log out and back in, or press Alt+F2 and type `r` (X11 only)

You can verify the extension is active:

```bash
gnome-extensions list --enabled | grep logitune
```

All device configuration (buttons, DPI, scroll, gestures, thumb wheel) works without the extension. The extension is only needed for automatic per-app profile switching on focus change.

### Single-Instance Guard

Logitune uses a lock file at `$TMPDIR/logitune.lock` to prevent two instances from fighting over the device. If a previous instance crashed without cleanup, delete the lock file manually:

```bash
rm /tmp/logitune.lock
```

## UI Overview

The application window is organized into four main areas:

### Sidebar Navigation

A vertical navigation bar on the left with icons for each page:

| Icon | Page | Description |
|------|------|-------------|
| Mouse | **Point & Scroll** | DPI slider, SmartShift toggle/threshold, hi-res scroll, natural scrolling |
| Grid | **Buttons** | Interactive device render with hotspot callouts for each button, plus action picker panel |
| Switch | **Easy-Switch** | View paired hosts, active slot |
| Gear | **Settings** | Debug logging toggle, bug report button, about info |

### Device Render

The Buttons page shows a rendered image of the device (front view by default, side view available). Interactive hotspots are overlaid at positions defined by the device descriptor — clicking a hotspot opens the action picker for that button.

### Profile Bar

A horizontal tab bar at the bottom of the window:

- **Default** tab is always present — this profile is used for applications without a specific binding
- **App profiles** appear as additional tabs with the application's icon
- The **hardware-active** profile (the one currently applied to the device) is indicated with a highlight
- The **display** profile (the one you're currently viewing/editing) may differ from the hardware-active profile
- Click the **+** button to add a new app profile from the list of installed applications

### Settings Storage

Profiles are stored per-device under:

```
~/.config/Logitune/devices/<device-serial>/profiles/
```

Each profile is a `.conf` file (QSettings INI format). App bindings are stored in `app-bindings.conf` in the same directory.

## Tray Icon

Logitune runs as a tray application — closing the window hides it to the tray rather than quitting. The tray menu shows:

- **Battery level** — e.g., "Battery: 85%"
- **Show** — brings the window back
- **Quit** — exits the application

The application sets `quitOnLastWindowClosed(false)` so the tray icon keeps the event loop alive.

## Command-Line Options

| Flag | Description |
|------|-------------|
| `--debug` | Enable debug logging to file and console at startup |

Debug logging can also be toggled at runtime from the Settings page.

## What Happens at Startup

1. **Single-instance check** — attempts to acquire `logitune.lock`
2. **Log manager init** — sets up Qt logging categories, optional file output
3. **Crash recovery** — checks for previous unclean shutdown, offers to file a bug report
4. **AppController init** — creates DeviceManager, ProfileEngine, models, wires signals
5. **QML engine load** — registers model singletons, loads `Main.qml`
6. **Start monitoring** — DeviceManager begins udev scanning; desktop integration detects DE (KDE/GNOME/Generic) and starts focus tracking
7. **Device connect** — on first hidraw match, enumerates HID++ features, reads state, creates command queue
8. **Profile load** — loads or seeds the default profile, applies settings to hardware
9. **Tray icon** — system tray icon appears with battery info
