# XMRiGUI

XMRiGUI is a free and open-source crypto miner for Linux. It provides a modern, high-performance GUI for [XMRig](https://github.com/xmrig/xmrig).

Built with **Python 3** and **PyQt6**. D-Bus integration uses **QtDBus**, which is included in PyQt6 (no separate `dbus-python` package is needed).

![Preview of XMRiGUI](preview.png)

## This Repo is sponsored by

[![Sponsor](https://readme.cash/i/9s3hhz665u.svg)](https://readme.cash/c/9s3hhz665u)

## Features

### Supported Miners

- **XMRig**: For Monero, Ravencoin, and most CPU-based coins.

### Key Capabilities

- **Multi-Profile Support**: Manage up to 3 different mining configurations simultaneously.
- **Intelligent Auto-Switching**: Automatically selects the best miner binary based on the selected coin.
- **Real-time Stats**: Live tracking of Hashrate (H/s) and Shares (Accepted/Rejected).
- **System Tray Integration**: Run the miner in the background with quick-access controls.
- **Pre-start validation**: Field-level errors for pool addresses, empty users, thread/donation ranges and malformed argument quoting. Threads `0` means automatic selection; donation mining time accepts `0–100`.
- **Donation mining time**: For Monero profiles without custom arguments or default-config mode, the percentage sets how much of each one-hour cycle mines to the project donation address on the selected pool. At `5%`, the miner runs for your profile for 57 minutes, then restarts for a 3-minute donation phase. Stopping or restarting a profile resets the cycle. This is a process-runtime split, not a share of payouts, and is separate from XMRig's built-in developer donation. Existing developer donation percentages are not carried over into this field.
- **Session statistics**: A bounded, time-based hashrate chart, runtime, sample-average hashrate and rejected-share percentage. A manual start begins a fresh session; automatic retries keep its history. Values come from XMRig output, not a profitability estimate.
- **Controlled restart**: Optional per-profile automatic restart after unexpected process exit, with delays of 2, 4, 8, 16 and 32 seconds. After five retries it stops. Manual stop cancels pending retries; connection errors while XMRig is alive are left to its own reconnect logic. Disabled by default.
- **Diagnostics and log export**: Displays the binary path and version, Huge Pages, MSR and permission messages when reported by XMRig. Export masks configured credentials, pools, additional arguments and common credential patterns. Redaction is best-effort: review exported logs before sharing. Only the latest 500 log blocks are retained.
- **Named profiles**: Rename profiles and copy settings into another of the three slots, with confirmation before overwriting. The destination miner is stopped and never starts automatically after copying.
- **Cross-Platform**: Native look and feel on both Linux.

## Installation

### Linux

#### Debian / Ubuntu (APT)

Download the `.deb` file or use the APT Repository:

```bash
curl -fSLo freetime-repository.gpg https://repo.free-time.me/public.gpg
gpg --show-keys --with-fingerprint freetime-repository.gpg
```

after that do:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -m 0644 freetime-repository.gpg /etc/apt/keyrings/freetime-repository.gpg
```

then do:

```bash
sudo nano /etc/apt/sources.list.d/freetime-repository.list
```

paste this:

```text
deb [arch=amd64 signed-by=/etc/apt/keyrings/freetime-repository.gpg] https://repo.free-time.me/apt/ stable main
```

then run:

```bash
sudo apt update
sudo apt install xmrigui
```

#### Fedora / Red Hat (RPM)

Download the `.rpm` file or use the YUM Repository:

```bash
curl -fSLo freetime-repository.asc https://repo.free-time.me/yum/x86_64/public.asc
gpg --show-keys --with-fingerprint freetime-repository.asc
```

then do:

```bash
sudo nano /etc/yum.repos.d/freetime-repository.repo
```

then add:

```text
[freetime-repository]
name=Freetime Repository
baseurl=https://repo.free-time.me/yum/x86_64/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://repo.free-time.me/yum/x86_64/public.asc

```

then run:

```bash
sudo dnf --refresh makecache
sudo dnf install xmrigui
```

Open **XMRiGUI** from the application menu or run `xmrigui`.

To remove a packaged installation, run `sudo apt remove xmrigui` or `sudo dnf remove xmrigui`.

## Running from Source

Run these commands from the repository root using Python 3.10 or newer:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python xmrigui.py
```

On Debian / Ubuntu, install `python3-venv` to create the virtual environment. Alternatively, use the system packages without a virtual environment:

```bash
sudo apt install python3 python3-pyqt6 python3-requests
python3 xmrigui.py
```

`PyQt6.QtDBus` is included in PyQt6 / `python3-pyqt6`; GTK, PyGObject, AppIndicator bindings and `dbus-python` are not required by the migrated app.

**Migration status:** These dependencies and instructions target the PyQt6 app. If your checkout's `xmrigui.py` still imports `gi` or `dbus`, its app-code migration must be completed before it can run with these dependencies.

Each mining start checks the official XMRig GitHub repository for the latest stable Linux x86-64 release. The app verifies the download size and SHA-256 digest and installs missing versions under `$XDG_DATA_HOME/xmrigui/miner/releases/` (default: `~/.local/share/xmrigui/miner/releases/`), without administrator privileges. A cached version is reused without downloading it again, and existing binaries and running miners are left untouched.

If the check or download fails, XMRiGUI reports it in **Diagnostics** and uses the newest cached executable, or an existing executable in `/opt/xmrigui/xmrig`, next to the application, in its `miner/` subdirectory, or at `$XDG_DATA_HOME/xmrigui/miner/xmrig`. If no executable is available, mining does not start.

Opening the app does not start mining, even if profiles were running when it last closed. Review the pool and wallet, then start a profile manually or pass `start` explicitly.

## WSL 2 (Windows)

Run the Linux app inside a WSL 2 distribution with WSLg, as your normal user (not with `sudo`). If no window opens, check `wsl --list --verbose` in PowerShell and update WSL with `wsl --update` if needed. If Qt reports that the `xcb` platform plugin cannot load when using the pip install on Ubuntu, install `libxcb-cursor0`.

XMRiGUI needs a session D-Bus to forward launches to an existing instance. If it reports that it cannot connect, install `dbus` in Ubuntu and start the app with `dbus-run-session -- xmrigui` (or `dbus-run-session -- python xmrigui.py` from source). Launches in separate private D-Bus sessions do not share the single-instance check; run the app only once when using this fallback. The built-in XMRig download is for x86-64 Linux.

## Desktop appearance

XMRiGUI defaults to Qt's Fusion widget style on both Ubuntu and Fedora KDE. System colors, fonts, scaling, and window decorations can still differ. Set `QT_STYLE_OVERRIDE` or pass Qt's `-style` option to choose a different widget style.

## Makefile Commands

The Makefile installs the Python application directly; PyInstaller is not required.

Before `make install`, `make deb` or `make rpm`, the required dependencies are installed automatically using APT (Debian / Ubuntu) or DNF (Fedora / Red Hat). This includes Python, PyQt6, libuv and the packaging tool needed by the selected build target (`dpkg-deb` or `rpmbuild`). Dependency installation requires network access and uses `sudo` unless already running as root.

To skip dependency installation in an already prepared environment, use `make deb SKIP_DEPS=1` or `make rpm SKIP_DEPS=1`. Other distributions must install the dependencies manually and use `SKIP_DEPS=1`.

Install:

`sudo make install`

or if you want a deb package:

`make deb`

The Debian package declares `python3-pyqt6` as a runtime dependency, including QtDBus.

Build an RPM package:

`make rpm`
<br>
<br>

## Command Line Options

- `start`: Start mining all active profiles immediately.
- `stop`: Stop all active mining processes.

## Contribute

### Support the Project

If you find this tool useful, consider supporting development:

- **Monero (XMR)**: `49szz88CqMWGgyDxp7VqvBS62pGLQcV4YPSBHcLwtxAXLz1Wngf8vW6is4w13Au7C2RovrTiJQaGDV5VBhFnyMBsM44Pn2P`

### Development

Run the headless GUI and D-Bus tests with the development environment activated:

```bash
dbus-run-session -- python -m unittest discover -s tests -v
```

The tests use temporary configurations and fake miners; no real mining is started.

Pull requests and bug reports are welcome on [GitHub](https://github.com/FreetimeMaker/XMRiGUI-Linux).

---

**Disclaimer**: Mining can be intensive for your hardware. Ensure proper cooling. Use at your own risk.
