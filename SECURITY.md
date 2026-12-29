# Release verification — Lume V2 Beta 12.5

Current public beta (Windows x64) is **unsigned**. Verify the exact download before running. SHA-256 confirms file identity and integrity; it does not prove malware-free status. No completed independent antivirus result has been verified for these exact 12.5 packages. Do not disable or bypass Windows security.

| Asset | SHA-256 |
| --- | --- |
| [Lume-Setup-12.5.exe](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.5/Lume-Setup-12.5.exe) | `09ea5d8a1dd3a3343c52bf83f7591be9a30309038967c73cfe72dfe9a9266549` |
| [Lume-Setup-12.5-Online.zip](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.5/Lume-Setup-12.5-Online.zip) | `d0ac3efc3c295125c568094f754fbc2717e376112e4c351a407348af3b253f62` |
| [Lume-Update-x64.zip](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.5/Lume-Update-x64.zip) | `2025b023c31568e284aefb9d90fdcf48ea879c8f5d1cb6a31e94b523f982738e` |

[Current checksums](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.5/SHA256SUMS-12.5.txt).

Use PowerShell: `Get-FileHash .\Lume-Setup-12.5.exe -Algorithm SHA256`. Do not run unexpected hashes. Installer and updater use official GitHub HTTPS asset verification; per-update action requires consent. This is not an independent signature or security audit. Code signing is planned.

Previous **Beta 9** reports (December 24 UTC) had unresolved detections (Lume.exe 1/70, Lume-Mobile.exe 1/70, ZIP 1/67; installer analysis failed). Those are historical reports for different exact files, not results for Beta 12.5. [Historical release](https://github.com/builtby5/lume/releases/tag/v2.0.0-beta.9).
