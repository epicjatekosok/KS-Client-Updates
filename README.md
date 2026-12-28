# KS Client downloads and updates

## KS Client 1.1.12

[Download KS Client 1.1.12 for Windows x64](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.12/KS-Client-1.1.12-Setup.exe) · [SHA-256 checksums](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.12/SHA256SUMS.txt)

**Windows x64** · Windows 10 version 1809 or later and Windows 11. This installer is unsigned. Use the same installer for a new installation or an upgrade. If prompted, keep your existing installation scope and folder. Windows may ask for confirmation.

### What changed since 1.1.11

- Added experimental Linux installers for x64 and ARM64, and experimental macOS installers for Apple silicon and Intel.
- Added an X11 launch option on Linux for desktops with Wayland display or mouse issues.
- Improved Unlimited FPS pacing on macOS when the GPU falls behind.
- Fixed a startup failure when the Workshop folder is unavailable. Linux and macOS now save new Workshop settings in the system’s app data folder.
- Brought the latest graphics settings, effects, themes and Weapon Studio updates to Linux and macOS. The Updates screen now opens the matching release.

[All changes in 1.1.12](RELEASE_1112_EN.md) · [All installers](https://github.com/epicjatekosok/KS-Client-Updates/releases/tag/v1.1.12)

### Experimental downloads for 1.1.12 only

**Linux** · [x64](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.12/KS-Client-1.1.12-Experimental-Linux-x64.deb) · [ARM64](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.12/KS-Client-1.1.12-Experimental-Linux-arm64.deb)

Use the .deb matching your CPU. From the download directory, run `sudo apt install ./KS-Client-1.1.12-Experimental-Linux-x64.deb`, replacing `x64` with `arm64` on ARM. Launch KS Client from the application menu. If the display or mouse misbehaves on Wayland, right-click KS Client in the application menu and choose **Launch KS Client with X11**. This option requires X11 or XWayland. The packages are unsigned.

**macOS** · [Apple silicon](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.12/KS-Client-1.1.12-Experimental-macOS-Apple-Silicon.dmg) · [Intel](https://github.com/epicjatekosok/KS-Client-Updates/releases/download/v1.1.12/KS-Client-1.1.12-Experimental-macOS-Intel.dmg)

Open the DMG and drag KS Client to Applications. The app has an ad hoc signature and has not been notarized by Apple. Gatekeeper may block it. Keep your system protections enabled.

These packages are available for this release only and require manual installation. [Earlier experimental downloads for 1.1.0](https://github.com/epicjatekosok/KS-Client-Updates/releases/tag/v1.1.0)

## Updates

Windows users can upgrade from 1.1.11 using the built-in updater. Follow the installer prompts if shown. Your automatic update preferences are preserved. You can also use the Windows installer linked above.

In the app, open **KS Settings → Updates → Update History** for patch notes. [Read the 1.1.12 notes](RELEASE_1112_EN.md) or [browse all releases](https://github.com/epicjatekosok/KS-Client-Updates/releases). Desktop shortcuts and taskbar pinning are separate Windows options. Windows may require manual pinning.

Setup and the client let you review the terms before accepting. Your acceptance is stored locally for that license version.

## Licensing

Copyright © 2026 – Remzső Dániel. All Rights Reserved. Developer accounts: epicjatekosok and not_(T_T).

The KS Client EULA covers proprietary components, including the original KS logos, lobby backdrop and No Texture image. These components are not open source. Unauthorized reuse of protected components in another client or application is prohibited. Historical MIT permissions and the terms of third-party components remain in effect.

- [KS Client license and EULA 1.1](https://github.com/epicjatekosok/KS-Client-Updates/blob/v1.1.12/LICENSE)
- [Historical MIT notice](LICENSE.MIT)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

The license documents shipped with each release apply to that distribution. Earlier releases remain available with their original licensing records.

[License shipped with 1.1.11](https://github.com/epicjatekosok/KS-Client-Updates/blob/v1.1.11/LICENSE) · [Third-party notices for 1.1.11](https://github.com/epicjatekosok/KS-Client-Updates/blob/v1.1.11/THIRD_PARTY_NOTICES.md)
