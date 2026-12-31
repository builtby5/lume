# Lume V2 Beta 12.6 — Windows x64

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
