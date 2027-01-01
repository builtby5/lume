# Lume V2 Beta 12.7 — Windows x64

[Official release](https://github.com/builtby5/lume/releases/tag/v2.0.0-beta.12.7) | [Website](https://builtby5.github.io/lume/)

**Desktop release. Community and Mobile Beta will ship together after production and device validation.**

## What's new
- **Instant Replay menu:** improved foreground-game and monitor selection, recent-clip playback, focus restoration and capture exclusion. Borderless/windowed fullscreen is recommended; exclusive fullscreen is not verified.
- **Voice Clip (Beta):** opt-in, session-only local voice commands such as “Lume, clip that” and “clip that.” Includes guided voice setup, local encrypted voice features and optional microphone noise cleanup. No setup recording or transcript is sent online; physical microphone accuracy varies and has not been established. Direct mic recording remains a separate setting.
- **Discord and Roblox:** redesigned local presence and better Roblox experience/launcher detection. Actual third-party presence across devices is not yet broadly verified.
- **New Year for one day:** a seasonal loading accent and gold display-name shimmer on January 1, 2027 local time, automatically reverting January 2.
- **Installer and updater:** Start menu/desktop shortcut is now Lume; version in About. Clean setup and copied 12.6 upgrade passed; existing clips/settings are retained. 12.6 requires the full installer once because the managed file layout changed.
- **Community and Mobile:** still disabled in this desktop release. The private Community flow passed synthetic upload, approval, hashtag search, playback and withdrawal checks; public moderation and real-device validation are pending.

## Download and upgrade
- [Full installer](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/Lume-Setup-12.7.exe) — recommended. Close Lume, stop recording and run Setup. Do not uninstall first.
- [Update package](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/Lume-Update-v2-x64.zip) — for the new updater, not manual installation.
- [SHA-256 checksums](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/SHA256SUMS-12.7.txt).

12.6 users should use the full setup once. It upgrades the old managed file layout while preserving local data. The old updater does not read the v2 updater asset. Start menu and Desktop shortcut are now **Lume**; see Settings → About for the version.

## Verification and limitations
- Public candidate: 93 automated native checks passed (two interactive checks skipped). The guarded Windows clean/12.6 migration tests use copied authentic app files, synthetic clips/settings, pinned package hashes, app/profile smoke and updater rollback checks. Native full-screen gameplay, actual microphones, physical mobile devices and Discord/Roblox presence need broader testing. No claims of independent malware scanning or code signing.
- Voice Clip is local, off by default and requires per-session consent. Near-by speech can trigger a replay and intended commands may be missed. Microphone recording into clips is separately controlled.
- Public Community, Mobile, automatic cloud uploads and in-app feedback are disabled. Local capture works without signing in.
- Unsigned Windows x64 beta; do not disable Windows security. Back up important recordings before any upgrade.

---

## Previous Beta 12.6 release


**Public pre-release · December 31, 2026 · Free beta · Windows 10/11 x64**

[Official release](https://github.com/builtby5/lume/releases/tag/v2.0.0-beta.12.6) | [Website](https://builtby5.github.io/lume/)

## What's new and improved

- **Beta 12.6 replay fixes:** 1080p/60 FPS frame-rate handling on compatible hardware; replay remembers enabled/disabled after restart. Reopening Lume restores the existing window instead of creating a second capture session.
- **Early Supporter:** existing verified recipients have permanent silver profile badges. Community and the 30-day new-user campaign remain disabled.
- **Installer verification:** corrected verifier tested on Windows; full setup and clean reinstall via the exact adjacent-package bootstrap passed, all 35 payload hashes match, native app/profile smoke and single instance passed.

- **Instant Replay overlay:** Alt+V to open or close the compact recent-clip menu; Alt+X to save a replay once replay is enabled. Both binds are customizable. Up to eight recent videos, keyboard navigation, adjustable opacity, repositionable compact 16:9 playback, fading controls, expand/pause/mute.
- **Lume Player:** click a clip in Library for original playback; seek, trim, adjust preview volume, copy to clipboard (Ctrl+C), paste (Ctrl+V), or save a new video (Ctrl+S). The advanced editor remains available. Dropped-frame counter measures playback, not recording quality. A private WebView2 fallback fixes the local server connection-reset failure.
- **Capture reliability:** setup checks audio/video; CPU fallback at 30 FPS when hardware encoding fails, retaining the user's saved preferences. Native/1080p/1440p/4K options and customizable bitrate/FPS; hardware-dependent. Continue using the screenshot and advanced edit tools, independent microphone toggle, Sonar routing and optional game presence.
- **Profile/account beta:** integrated sign-in and editable display name, unique handle, profile image/banner, social links, discovery and follows. Email signup and recovery codes, Google via browser, passkey/security options and improved logout. Default profile visibility is private; no account required for local capture; no clips uploaded.
- **Automatic updater:** direct app and installed shortcuts; checks at launch and every 15 minutes while running. Update or Not right now, official GitHub SHA-256 verification, graceful close/reopen, rollback on handled install failures, removes obsolete managed app files only.
- **Fixed installers:** full setup contains FFmpeg 9.1 Essentials and the repaired player/updater. Online setup downloads and verifies the exact full setup. Install/reinstall, corruption rejection, app/profile startup, playback, seek, trim, file clipboard and a simulated update/restart passed Windows validation. Real gameplay playback and overlay tested on the founder's PC.

## Download

- [Full setup (~60 MiB)](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6.exe) — recommended.
- [Online setup ZIP (~45 KiB)](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6-Online.zip) — extract and run.
- [Updater payload](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Update-x64.zip) — used by updater, not the manual installer.
- [SHA-256 checksums](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/SHA256SUMS-12.6.txt).

Finish capture and close Lume before upgrading. Launch the installed **Lume Beta 12** shortcut from Start or Desktop. Allow at least 1 GB free plus space for recordings and updates.

## Known limitations

- Borderless/windowed mode is recommended for the overlay; exclusive fullscreen and game-only Discord sharing can omit it. 4K/120 FPS, Sonar/device audio, game detection and capture performance vary. Synthetic tests aren't hardware benchmarks.
- Real account-provider tests across systems are still pending. Google, email and passkeys are included; Apple sign-in and mobile companion sharing are excluded in Beta 12.6. Cloud clip sync/storage and Lume+ are not active.
- Direct launch and installed shortcuts enable the update monitor. Exact 12.5-to-12.6 package upgrade passed; a future public update still needs live verification. The legacy uninstaller may leave Lume-Updater.exe and lume-update-manifest.json; your clips/settings are intentionally retained. Rollback covers handled failures, not guaranteed recovery after sudden power loss.
- Unsigned beta. No completed independent antivirus result is verified for these exact packages. Beta 9 had unresolved detections; do not mistake them for current scan results. Keep antivirus enabled. [Verification details](SECURITY.md).

Report Windows version, GPU and capture settings, reproducible steps, expected and actual results. Redact credentials and personal footage.

---

## Previous releases

[Beta 12.5](https://github.com/builtby5/lume/releases/tag/v2.0.0-beta.12.5) introduced the repaired replay player, integrated profiles and consent-based updates.

[Beta 9 archive](https://github.com/builtby5/lume/releases/tag/v2.0.0-beta.9) included a local mobile library. That feature is not shipped in Beta 12.6.
