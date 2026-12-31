# Release verification — Lume V2 Beta 12.6

Current public beta (Windows x64) is **unsigned**. Verify the exact download before running. SHA-256 confirms file identity and integrity; it does not prove malware-free status. No completed independent antivirus result has been verified for these exact 12.6 packages. Do not disable or bypass Windows security.

| Asset | SHA-256 |
| --- | --- |
| [Lume-Setup-12.6.exe](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6.exe) | `53cf408b3cb95d4d62997163321890d668fffb56e98270b89b8c41cf75bd6ddc` |
| [Lume-Setup-12.6-Online.zip](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Setup-12.6-Online.zip) | `8d9803c19e5edefb365f8fa3722a2da2917beea7a9ecccecaa76e749669bd781` |
| [Lume-Update-x64.zip](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/Lume-Update-x64.zip) | `92501739cec247e532fc77dfa839e070b9b7e59ad92c68924228d710cb814106` |

[Current checksums](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.6/SHA256SUMS-12.6.txt).

Use PowerShell: `Get-FileHash .\Lume-Setup-12.6.exe -Algorithm SHA256`. Do not run unexpected hashes. Installer and updater use official GitHub HTTPS asset verification; per-update action requires consent. This is not an independent signature or security audit. Code signing is planned.

Previous **Beta 9** reports (December 24 UTC) had unresolved detections (Lume.exe 1/70, Lume-Mobile.exe 1/70, ZIP 1/67; installer analysis failed). Those are historical reports for different exact files, not results for Beta 12.6. [Historical release](https://github.com/builtby5/lume/releases/tag/v2.0.0-beta.9).
