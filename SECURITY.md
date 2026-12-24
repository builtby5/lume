# Release verification — Lume V2 Beta 9

Verify the exact downloaded files before running them. SHA-256 identifies a file's contents and helps detect unexpected changes; it does **not** prove an application is malware-free.

| File | SHA-256 | VirusTotal |
| --- | --- | --- |
| `Lume-V2-Beta9-Setup-x64.exe` | `4b80eded65b332154ccfcce2f5fe21686c7809f967561a7bfac51ef0119f2f24` | [Check report by hash](https://www.virustotal.com/gui/file/4b80eded65b332154ccfcce2f5fe21686c7809f967561a7bfac51ef0119f2f24) — file analysis failed; no valid detection count |
| `Lume-V2-Beta9-Windows-x64.zip` | `84d23a2e0fe29ab12c092874741e78024590b531c0f357995f19afa0483d228a` | [Check report by hash](https://www.virustotal.com/gui/file/84d23a2e0fe29ab12c092874741e78024590b531c0f357995f19afa0483d228a) — 1/67 — Bkav Pro: W32.Malware.CBB963CF |
| `Lume.exe` | `34a4166ed5b64afc8e916300f10d3712a2e4e01908f907294c61f0535fd36bad` | [Check report by hash](https://www.virustotal.com/gui/file/34a4166ed5b64afc8e916300f10d3712a2e4e01908f907294c61f0535fd36bad) — 1/70 — CrowdStrike Falcon: Win/malicious_confidence_60% (D) |
| `Lume-Mobile.exe` | `8c57b7502cdd3d4611d441795183afc8068d496e78bb7772df627913727acc4c` | [Check report by hash](https://www.virustotal.com/gui/file/8c57b7502cdd3d4611d441795183afc8068d496e78bb7772df627913727acc4c) — 1/70 — Bkav Pro: W32.Malware.CBB963CF |

Scan date: December 24, 2026 UTC. Results are detections, not proof of infection or safety. The detections have not been cleared by the reporting vendors. Both binaries match the original Beta 9 package byte-for-byte. A limited source and import review found capture/hotkey APIs, FFmpeg process launches, local Discord IPC and opt-in LAN networking, consistent with documented features; this is not an independent audit or a reproducible-build attestation. Do not disable antivirus to run Lume.

The setup file was scanned separately, but VirusTotal reports **File analysis failed**. Do not interpret the empty detection list as a clean scan. The two embedded Lume executables were extracted from the installer and match the previously scanned files byte for byte.

Both included executables are currently **unsigned** (no Authenticode certificate table). Code signing is planned for a later release. VirusTotal is a multi-engine scan, not a guarantee of safety; its results can change. Some automated engines may flag legitimate capture software heuristically. Review any detections instead of bypassing them.

### Verify on Windows

After downloading the ZIP, compute its file hash in PowerShell:

```powershell
Get-FileHash .\Lume-V2-Beta9-Setup-x64.exe -Algorithm SHA256
Get-FileHash .\Lume-V2-Beta9-Windows-x64.zip -Algorithm SHA256
```

After extracting, compare both executable hashes:

```powershell
Get-FileHash .\Lume.exe -Algorithm SHA256
Get-FileHash .\Lume-Mobile.exe -Algorithm SHA256
Get-AuthenticodeSignature .\Lume.exe
Get-AuthenticodeSignature .\Lume-Mobile.exe
```

The expected values are in [SHA256SUMS.txt](SHA256SUMS.txt). Do not run a mismatched file. The current release's signature status should be NotSigned. Use your own security software as well.

See [INSTALLER.md](INSTALLER.md) for pinned prerequisite checksums and verification process.
