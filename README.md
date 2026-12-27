# KS Client downloads and updates

## KS Client 1.1.10

[Download KS Client 1.1.10 for Windows x64](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.10/KS-Client-1.1.10-Setup.exe) · [SHA-256 checksums](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.10/SHA256SUMS.txt)

**Windows x64** · Windows 10 version 1809 or later and Windows 11. This installer is unsigned. Use the same installer for a new installation or an upgrade. If prompted, keep your existing installation scope and folder. Windows may ask for confirmation.

### What changed since 1.1.9

- Improved frame pacing during high-FPS play with anti-aliasing, including the 1000 FPS limit.
- Reduced TAA processing on flat surfaces and during camera rotation. At native resolution the renderer now recovers sooner after a brief GPU slowdown.
- Restored Kirka’s in-game menu and weapon selection sizing. The Settings close button stays accessible when scaling the game view.
- Weapon Studio now applies selected pose presets with the main Apply button and restores the saved manual calibration for each weapon.
- Workshop keeps market and friend searches separate. Saved items can be sorted by price, and empty inventory views clear stale entries.
- Unsaved item and player notes are preserved when a required name is missing.

[All changes in 1.1.10](RELEASE_1110_EN.md) · [Windows release and installer](https://github.com/epicjatekosok/KS-Client-Updates/releases/tag/v1.1.10)

### Experimental downloads for 1.1.0 only

**Linux** · [x64](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.0/KS-Client-1.1.0-Experimental-Linux-x64.deb) · [ARM64](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.0/KS-Client-1.1.0-Experimental-Linux-arm64.deb)

Use the .deb matching your CPU. From the download directory, run `sudo apt install ./KS-Client-1.1.0-Experimental-Linux-x64.deb`, replacing `x64` with `arm64` on ARM. Launch KS Client from the application menu. The packages are unsigned.

**macOS** · [Apple silicon](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.0/KS-Client-1.1.0-Experimental-macOS-Apple-Silicon.dmg) · [Intel](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.0/KS-Client-1.1.0-Experimental-macOS-Intel.dmg)

Open the DMG and drag KS Client to Applications. The app has an ad hoc signature and has not been notarized by Apple. Gatekeeper may block it. Keep your system protections enabled.

All four experimental builds use manual installation. [Native checks](https://github.com/epicjatekosok/KS-Client-Updates/actions/runs/50661917760) covered installation, offline startup, Settings, version history and license files on Ubuntu 24.04 and macOS 15. Online matches, physical GPUs and first launch after a browser download were not tested.

## Updates

Windows users can upgrade from 1.1.9 using the built-in updater. Follow the installer prompts if shown. Your automatic update preferences are preserved. You can also use the Windows installer linked above.

In the app, open **KS Settings → Updates → Update History** for patch notes. [Read the 1.1.10 notes](RELEASE_1110_EN.md) or [browse all releases](https://github.com/epicjatekosok/KS-Client-Updates/releases). Desktop shortcuts and taskbar pinning are separate Windows options. Windows may require manual pinning.

Setup and the client let you review the terms before accepting. Your acceptance is stored locally for that license version.

## Licensing

Copyright © 2026 – Remzső Dániel. All Rights Reserved. Developer accounts: epicjatekosok and not_(T_T).

The KS Client EULA covers proprietary components, including the original KS logos, lobby backdrop and No Texture image. These components are not open source. Unauthorized reuse of protected components in another client or application is prohibited. Historical MIT permissions and the terms of third-party components remain in effect.

- [KS Client license and EULA 1.1](https://github.com/epicjatekosok/KS-Client-Updates/blob/v1.1.10/LICENSE)
- [Historical MIT notice](LICENSE.MIT)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

The license documents shipped with each release apply to that distribution. Earlier releases remain available with their original licensing records.

[License shipped with 1.1.9](https://github.com/epicjatekosok/KS-Client-Updates/blob/v1.1.9/LICENSE) · [Third-party notices for 1.1.9](https://github.com/epicjatekosok/KS-Client-Updates/blob/v1.1.9/THIRD_PARTY_NOTICES.md)
