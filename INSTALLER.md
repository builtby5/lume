# Lume Beta 12.7 installer and updates

## Install or upgrade
- Windows 10/11 x64, FFmpeg included. [Download Lume-Setup-12.7.exe](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/Lume-Setup-12.7.exe).
- **Updating from 12.6?** Stop recording, close Lume and run the full installer once; do not uninstall first. The new file layout needs the full setup rather than the old updater. Existing captures/settings are preserved by managed-file migration. Back up important recordings before upgrading.
- Ordinary installation is per-user at `%LOCALAPPDATA%\Programs\Lume`. Allow at least 1 GB free plus recording and update space. Follow Microsoft's WebView2/.NET Framework prompts if needed.
- Start menu and desktop links now read **Lume**. Verify the version under Settings → About. Direct and shortcut launches start the update monitor.
- The full installer is the current manual installation choice. Historic online installers apply to their original versions only.

## Future updates
Lume checks official GitHub releases on launch and every 15 minutes. The updated helper accepts only the v2 update ZIP, validates the official SHA-256 and each managed file, asks before installation, and preserves clips/settings. Failed managed-file replacement rolls back. Sudden power-loss recovery is not guaranteed. Do not unpack [the update ZIP](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/Lume-Update-v2-x64.zip) over the app manually.

## Verification
The public candidate passed 93 native automated checks, two interactive checks skipped. Isolated Windows installer tests used guarded synthetic profiles, an authentic copy of the 12.6 app files, exact managed-file hashes, app and profile startup, rollback and preservation of synthetic user data. Actual behavior across all hardware/devices is not verified. See [Security and hashes](SECURITY.md).

Community and Mobile Beta remain disabled. Voice Clip is off by default and opt-in per session. Uninstall via Windows Settings → Apps; clips/settings are retained. Sign out first on shared PCs.

FFmpeg is a separate GPLv3 component, see its bundled LICENSE and [FFmpeg](https://ffmpeg.org/).