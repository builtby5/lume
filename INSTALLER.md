# Lume setup wizard — Beta 9

The recommended setup wizard installs to `%LOCALAPPDATA%\Programs\Lume` for the current user. No administrator rights, global PATH changes, startup task, firewall modification, or antivirus exclusions are used.

## Requirements and install

- Windows 10/11 x64 with built-in curl.exe, tar.exe and Windows PowerShell.
- Internet connection: approx. 114 MB FFmpeg archive downloaded once per installation.
- At least 500 MB available disk space for the temporary archive, extracted programs and installed copies.
- Close old Lume before running setup. Choose to open Lume after installation or launch from Start Menu.

Setup first downloads a version-pinned archive directly from the publisher, verifies its SHA-256 and verifies the exact ffmpeg/ffprobe/FFmpeg license files before installing. A failed dependency download or hash mismatch stops before installation. It also checks the hashes of the installed executables. The portable ZIP remains available if the installer fails.

## Dependency provenance

[FFmpeg's download page](https://ffmpeg.org/download.html) links to Gyan's Windows builds. The selected [Gyan FFmpeg 9.1 Essentials asset](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) is used directly. These programs are separate GPLv3 software; setup installs their license and source/build reference.

| Item | SHA-256 |
| --- | --- |
| FFmpeg 9.1 Essentials ZIP | `b9bbbb3acece000cbeec994f856649354e52c773807841e78908374b24d658fd` |
| ffmpeg.exe | `ed8f66cb877087a96f5bbb40a2944f0e764f2ad8870d5cb647360d912e62bc07` |
| ffprobe.exe | `df0199f606faa88e9ad192732a7c3987acfb647663534c297772e17730611a08` |

## Verification and limitations

The installer compiled successfully with NSIS, its entire embedded archive passed integrity testing, and the extracted Lume executables match the prior release byte-for-byte. The pinned dependency archive was independently downloaded and all expected hashes verified. The actual dependency installation and full Lume launch on a real Windows device have not been tested. This is an unsigned beta.

[Installer VirusTotal report](https://www.virustotal.com/gui/file/4b80eded65b332154ccfcce2f5fe21686c7809f967561a7bfac51ef0119f2f24): analysis failed; no valid score is available. The previous Lume executable detections remain unresolved. No safety guarantee; do not bypass Windows security.

Uninstall via Windows Installed Apps or Start Menu → Lume → Uninstall Lume. It removes installed application files and shortcuts but does not delete your clips or settings in the separate Videos/Lume and LocalAppData/Lume locations.
