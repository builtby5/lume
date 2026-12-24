# Lume V2 · Beta 9

**Tag:** v2.0.0-beta.9  
**Platform:** Windows 10/11 x64  
**Status:** Pre-release, unsigned portable ZIP

## Highlights
- Local mobile clip library and editor. Scan a one-time QR, pair a trusted device, browse and export on the connected PC.
- Native capture and screenshot tools, quality and bitrate controls, Sonar routing, opt-in mic capture.
- Clip editor with playable trim, adjustable volume and effects, export copies, copy trim.
- Optional Discord activity, standard supported-game artwork and GFN display preference.
- Recently deleted folder with restore and confirmed individual permanent deletion.

## Install / update
Extract the ZIP to a permanent folder and close previous Lume before launching. Keep Lume.exe and Lume-Mobile.exe together. Install FFmpeg and ffprobe separately from https://ffmpeg.org/download.html. Existing local settings and library are retained; back up important media before testing beta software.

## Known limitations
- Windows runtime, Sonar hardware, 4K/120 FPS, exclusive fullscreen overlay and Discord card display vary by device and client. Do not treat synthetic software encode tests as live gameplay benchmarks.
- Phone access uses trusted LAN HTTP; awake PC required. Not a native mobile store app. No port forwarding.
- Cloud sync, hosted accounts, public profiles and Lume+ are not enabled.
- Sharpening and upscaling use standard local filters, not AI reconstruction.
- Unsigned beta; verify the SHA-256 checksum.

For a report, include Windows version, GPU, mode, exact steps and expected/actual outcome. Never include personal tokens or unredacted footage.

## Release integrity
VirusTotal scan on December 24, 2026 UTC: Lume.exe 1/70 (CrowdStrike Falcon); Lume-Mobile.exe 1/70 (Bkav Pro); ZIP 1/67 (Bkav Pro). See [SECURITY.md](SECURITY.md) for exact hashes and report links. Detections remain unresolved; no safety guarantee.

## Setup wizard addition
Recommended download: `Lume-V2-Beta9-Setup-x64.exe`. Automatically retrieves FFmpeg 9.1 Essentials from its publisher over HTTPS, verifies the exact archive and extracted hashes, then installs the two original Lume executables and dependency binaries locally. Includes per-user Start Menu shortcut and uninstaller. The portable ZIP remains unchanged. Full Windows runtime installation testing is pending; the setup VirusTotal report says File analysis failed, so no valid detection count is available.
