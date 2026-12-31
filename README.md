<div align="center">

<img src="logo.png" width="108" alt="Lume logo">

# Lume

### Capture. Edit. Share.

A native Windows capture studio. Save the moment, make the cut, and share it on your terms.

**V2 Beta 12.6 · Windows 10/11 x64 · Free public beta**

[**Download Windows installer**](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6.exe) · [Online installer](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6-Online.zip) · [Website](https://builtby5.github.io/lume/) · [Release notes](RELEASE-NOTES.md) · [Privacy](PRIVACY.md)

**Unsigned pre-release. The exact new packages have no verified completed independent antivirus scan. Keep antivirus enabled; [review verification details](SECURITY.md).**

<img src="capture-beta12.webp" width="900" alt="Lume Beta 12-series capture dashboard with replay armed">

*Beta 12-series capture interface; replay armed.*

</div>

## New in Beta 12.6

- **Replay reliability:** fixed recording frame-rate handling, including tested 1080p/60 FPS, and remembers the replay on/off choice after restart.
- **Single window:** opening Lume again restores the existing window rather than running a second capture session.
- **Early Supporter:** permanent silver profile badges for existing verified recipients. Community and the new-user 30-day campaign remain disabled.

- **Instant Replay overlay:** Alt+V opens the recent clip menu without leaving the game; Alt+X saves a replay. Customizable keys, opacity, movable compact playback and expand mode.
- **Lume Player:** in-app playback, seek, trim, preview audio, file clipboard copy and save a new clip. Repaired connection-reset issue.
- **Automatic updates:** direct and shortcut launches check upon launch and every 15 minutes, prompt Update / Not right now, verify packages, restart, preserve recordings/settings and remove obsolete managed app files.
- **Capture improvements:** setup audio/video checks, automatic CPU fallback at 30 FPS if hardware encoding fails, native through 4K capture presets, configurable bitrate, independent microphone control and Sonar routing.
- **Profile/account beta:** optional email verification and recovery, browser-based Google sign-in, passkey/security settings, editable private-by-default profiles, handles, images and connections. Capture works locally without an account.
- **Screenshot and advanced clip editing:** markup, crop, trim, effects, export and file clipboard actions; optional Discord game presence.

[Complete changelog and known limitations](RELEASE-NOTES.md).

## Download

| File | Use |
| --- | --- |
| [Full setup](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6.exe) | Recommended; FFmpeg and fixes included |
| [Online setup ZIP](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6-Online.zip) | Small verified downloader |
| [Updater payload](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Update-x64.zip) | Automatic updating; not the manual installer |
| [SHA-256 checksums](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/SHA256SUMS-12.6.txt) | Verify exact packages |

## Quick start

1. Stop recording and close Lume; run the full setup on Windows x64. Allow at least 1 GB free plus room for recordings.
2. Launch the installed **Lume Beta 12** Start menu/desktop shortcut to enable update checks.
3. Enable Instant Replay and wait for Replay ready. Start with Native / 60 FPS / 16 Mbps and test audio.
4. Use Alt+X to save, Alt+V to view recent clips; use borderless/windowed mode for the overlay.

## Known limitations

Device-specific capture performance, exclusive fullscreen, Discord display, 4K/120 FPS, and live account providers need broader testing. Apple sign-in, mobile sharing, cloud clip sync/storage and Lume+ are not active. Both installed shortcuts and direct Lume.exe launch support the update monitor. The legacy uninstaller may leave updater/manifest files. The exact 12.5-to-12.6 package upgrade passed; a future public update still needs live verification.

[Installer and updates](INSTALLER.md) · [Privacy](PRIVACY.md) · [Security and checksums](SECURITY.md)

## Launch film

[**Watch For the Moment — the Beta 12.5 launch film**](https://builtby5.github.io/lume/#film) · 70 seconds, 1080p, original soundtrack and ElevenLabs narration.

[<img src="film-beta12.5.webp" width="720" alt="For the Moment launch film">](https://builtby5.github.io/lume/#film)

The updated [website](https://builtby5.github.io/lume/) includes the capture dashboard, a real Windows player test, preferences, tools and profile previews.

Report exact steps, Windows version, GPU, settings and expected vs. actual behavior. Never post personal tokens or private footage.

---

Original Lume artwork and native interface. Game marks belong to their owners. FFmpeg is separate GPLv3 software; see [installer provenance](INSTALLER.md). This is a binary beta distribution; no open-source license for Lume is asserted here.
