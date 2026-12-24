<div align="center">

<img src="logo.png" width="108" alt="Lume logo">

# Lume

### Capture. Edit. Share.

A native, portable capture studio for Windows. Save the moment, make the cut, and share it on your terms.

**V2 Beta 9 · Windows 10/11 x64 · Free beta**

**Unsigned pre-release · original executables and portable ZIP each have one unresolved detection. The setup file was submitted to VirusTotal, but analysis did not complete. Review [security details](SECURITY.md) before installing. Do not disable antivirus.**

[**Download Windows installer**](Lume-V2-Beta9-Setup-x64.exe?raw=true) · [Portable ZIP](Lume-V2-Beta9-Windows-x64.zip?raw=true) · [Quick start](#quick-start) · [Release notes](RELEASE-NOTES.md) · [Privacy](PRIVACY.md)

<img src="capture.png" width="900" alt="Lume instant replay and quick capture dashboard">

</div>

## Launch film

[**Watch the Lume launch film**](Lume-Launch-Film.mp4) · 46 seconds, 1080p60, original SEVN soundtrack.

## Built for the moment

| Capture | Edit | Share |
| --- | --- | --- |
| Save recent gameplay with Instant Replay, record your screen, or grab a screenshot. | Trim, adjust sound, sharpen, crop, annotate and redact without overwriting the original. | Copy an edited clip or screenshot, export a new file, or browse your library on your phone over private Wi-Fi. |

### In this build

- **Instant Replay** with configurable buffer length, shortcuts and an opt-in capture switch.
- **Screen recording** and **Screenshot Studio**, including adjustable capture quality, markup, cropping, redaction and copy/save actions.
- **Clip editor** with playback preview, trim handles, volume, effects, sharpening, portrait-friendly export and Copy Trim.
- **Audio control** with selectable inputs/outputs, independent mic toggle and Sonar channel mode.
- **Capture presets** from native resolution to 4K UHD, 30/60/120 FPS, 8–150 Mbps targets, and NVIDIA NVENC or compatibility mode. 4K/120 is experimental and hardware-dependent.
- **Optional Discord presence** for supported native games and named GeForce NOW streams. Replay must be on; activity is opt-in.
- **Mobile library beta** with QR pairing, local browsing, playback, trim, effects and export rendered on your PC.
- Portable Rust desktop build, no account required. Extra utilities remain available from Tools.

<div align="center">
<img src="screenshot-studio.png" width="900" alt="Lume Screenshot Studio with markup tools">
<br>
<img src="mobile.png" width="900" alt="Lume mobile Library, Studio and Settings beta preview">
</div>

## Download

| File | Platform | Notes |
| --- | --- | --- |
| [Lume V2 Beta 9 — Setup](Lume-V2-Beta9-Setup-x64.exe?raw=true) | Windows 10/11 x64 | Recommended wizard; automatically downloads and verifies FFmpeg (114 MB) |
| [Lume V2 Beta 9 — ZIP](Lume-V2-Beta9-Windows-x64.zip?raw=true) | Windows 10/11 x64 | Both portable executables, quick start, third-party notices |
| [SHA-256 checksum](SHA256SUMS.txt) | Any | Verify the official ZIP with PowerShell |

The current build is unsigned pre-release software, not a signed installer. Check the release source and checksum before running. No administrator access is required for normal use. The installer obtains FFmpeg directly from its publisher, verifies pinned hashes, and places it beside Lume. The portable ZIP still requires manual FFmpeg installation.

## Release integrity

[Verify SHA-256 hashes and VirusTotal status](SECURITY.md) for the exact ZIP and both .exe files. VirusTotal results (Dec 24 UTC): Lume.exe **1/70**, Lume-Mobile.exe **1/70**, ZIP **1/67** detections; setup scan did not complete (no score verified). The findings are not yet cleared by the reporting vendors. This release is unsigned; checksums confirm identity, not safety. Do not bypass antivirus.

## Quick start

1. Close older Lume instances and download **Lume-V2-Beta9-Setup-x64.exe**.
2. Run the setup wizard, read the security notice, and allow the approximately 114 MB FFmpeg download. Setup verifies the publisher's SHA-256 values before installing anything. Allow at least 500 MB free disk space and an active internet connection.
3. Open Lume from your Start Menu, then complete the six-step in-app setup.
4. Start with Native / 60 FPS / 16 Mbps and test capture/audio before gaming.

**Portable alternative:** extract the ZIP, then manually install [FFmpeg](https://ffmpeg.org/download.html) and put ffmpeg.exe and ffprobe.exe beside Lume.exe (or on PATH).

The installer is a beta and its complete Windows runtime flow has not yet been tested on a real Windows machine. It is per-user, adds an uninstall entry, and does not delete saved clips or preferences. [Installer details](INSTALLER.md).

| Default shortcut | Action |
| --- | --- |
| `Alt + X` | Save instant replay (when enabled) |
| `Alt + F9` | Start / stop screen recording |
| `Alt + F8` | Screenshot |
| `Alt + F7` | Color picker |

Shortcuts can be customized in Keybinds.

## Lume on your phone

Keep both executables together. Open **Library → Mobile**, type `START`, then scan the QR code on a phone connected to the same trusted private Wi-Fi. Add the page to your Home Screen from Safari or Chrome. The PC must remain awake. Type `Q` to stop sharing, `D` to revoke devices, or `R` for a new QR. Never expose this local HTTP service to the public internet.

## Privacy and safety

Local capture by default. Direct microphone capture and game presence are opt-in. The mobile service is opt-in and local network only. No cloud upload or account service is connected in Beta 9. [Privacy & data details](PRIVACY.md).

## Feedback

This is a beta: live Windows capture performance, some device/GPU combinations and actual Discord display behavior still need broader testing. Please share your Windows version, GPU, capture configuration, exact steps and expected vs. actual result. Redact private information before attaching logs or screenshots.

## What's next

- Cloud library and optional automatic sync
- Accounts, unique handles, private-by-default profiles and clip publishing
- Lume+ storage options; core capture and editing remain the focus
- More hardware testing and release signing

These are planned, not active features. The initial planned free cloud quota is 5 GB, subject to deployment and cost testing.

---

Original Lume artwork and native interface. Game marks belong to their respective owners. FFmpeg is a separate dependency. Inspired by QUANT; Lume does not bundle QUANT code or artwork. This is a binary beta distribution; no open-source license for Lume is asserted here.
