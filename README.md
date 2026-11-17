# WhisperTray releases

Installers and the update feeds for **WhisperTray**, offline voice-to-text for Windows and Linux.

- Download the latest version: [Releases](https://github.com/dobromirdikov/whispertray-releases/releases/latest)
- Product page: https://dobromirdikov.com/whispertray/

## Windows

The app checks `releases/latest/download/appcast.xml` for updates. Installers are EV code-signed by Minty Analyst Ltd., and each update in the feed carries an EdDSA signature that the app verifies before installing.

## Linux

For x86_64 and aarch64 (for example Raspberry Pi 5). Needs glibc 2.38 or newer (Debian 13, Raspberry Pi OS Trixie, Ubuntu 24.04, Fedora 39 or later), a wlroots-based Wayland desktop (labwc, sway, Hyprland, Wayfire...), PipeWire or PulseAudio and GTK 3.

- `WhisperTray-Setup-<version>-linux-<arch>.run`: installs for the current user (`sh WhisperTray-Setup-...run`). It offers to set up keyboard access for the hotkey (a udev rule, sudo once).
- `WhisperTray-Portable-<version>-linux-<arch>.tar.gz`: portable folder; run `./whispertray`, and `sh setup-keyboard-access.sh` once.

Installed copies check `releases/latest/download/appcast-linux-<arch>.xml`; each installer carries the same EdDSA signature check as on Windows. Portable copies check `appcast-linux-portable.xml`, which links to the release page.

The source code is not in this repository.
