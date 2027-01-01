# Release verification — Lume V2 Beta 12.7

The desktop-only Windows x64 beta is **unsigned**. SHA-256 verifies identity and integrity, not malware-free status. No independent antivirus result has been verified for the exact 12.7 packages. Keep Windows security enabled.

| File | SHA-256 |
| --- | --- |
| [Lume-Setup-12.7.exe](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/Lume-Setup-12.7.exe) | `a54991d5edacbd5475dfef0d2d4af492ba214d88ae74cd3789f2c37266cd307f` |
| [Lume-Update-v2-x64.zip](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/Lume-Update-v2-x64.zip) | `0c2853232ea0c6eb66771d22de1a34b5beff0c3bb041e0536c333c537bc5d3be` |

[Download SHA-256 checksums](https://github.com/builtby5/lume/releases/download/v2.0.0-beta.12.7/SHA256SUMS-12.7.txt).

PowerShell: `Get-FileHash .\Lume-Setup-12.7.exe -Algorithm SHA256`. Do not run unexpected hashes. The installer validates managed file checksums, the updater verifies official GitHub HTTPS assets and requires user consent. No code signing or independent security audit is asserted.

Community/Mobile and automatic cloud clip uploads are disabled. Voice Clip requires explicit per-session consent and uses on-device processing. [Privacy](PRIVACY.md).

Previous **Beta 9** reports had unresolved detections for different historical files; they do not establish anything about Beta 12.7. [Historical release](https://github.com/builtby5/lume/releases/tag/v2.0.0-beta.9).
