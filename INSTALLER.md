# Lume Beta 12.6 installer and updates

## Installation
- Windows 10/11 x64. Recommended full setup: [Lume-Setup-12.6.exe](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6.exe), approximately 60 MiB. Includes FFmpeg 9.1 Essentials and the exact tested player and updater.
- Optional [online setup ZIP](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6-Online.zip) downloads the identical full package and checks SHA-256 before running. Extract first. No admin rights required for ordinary per-user installation; follow Microsoft's prompts if WebView2/.NET Framework 4.8 are needed.
- Stop an active recording, close Lume and player, then run setup. Uses %LOCALAPPDATA%\Programs\Lume; saved clips and local settings remain separate. Allow at least 1 GB free plus room for capture and updates.
- Use the installed Start menu or desktop **Lume Beta 12** shortcut. Both the shortcut and direct Lume.exe launch enable update checks. Reopening Lume restores the existing window.

## Future updates
The helper checks official Lume GitHub releases at launch and every 15 minutes while Lume runs. It offers Update / Not right now, verifies the official archive hash and each managed file, gracefully closes and restarts Lume, backs up previous managed files, removes only obsolete managed files, and preserves clips/settings. The exact 12.5-to-12.6 package upgrade passed; a future public update will require live verification. Do not unpack the automatic update ZIP over the app manually; use the installer. Interrupted power-loss recovery is not guaranteed.

## Dependencies
FFmpeg 9.1 Essentials (Gyan), GNU GPLv3: [release/build information](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) and [FFmpeg source](https://github.com/FFmpeg/FFmpeg/tree/74e4393595). The installed LICENSE and THIRD-PARTY notices are included. FFmpeg.exe SHA-256 `ed8f66cb877087a96f5bbb40a2944f0e764f2ad8870d5cb647360d912e62bc07`; ffprobe.exe SHA-256 `df0199f606faa88e9ad192732a7c3987acfb647663534c297772e17730611a08`.

## Verification
The final full installer and the exact online bootstrap with an adjacent full installer passed on Windows, including clean app reinstall, all 35 manifest hashes, app/profile smoke and one-window behavior. Earlier playback, seek, trim, clipboard, updater and upgrade checks also passed. User confirmed actual gameplay playback and overlay. This is unsigned beta software; no independent scan result for exact new packages is verified. [Security and hashes](SECURITY.md).

Uninstall via Windows Settings > Apps. Clips and settings remain; sign out first on a shared PC. The legacy uninstaller may leave Lume-Updater.exe and lume-update-manifest.json in the installation folder.
