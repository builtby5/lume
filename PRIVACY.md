# Lume Beta 9 — Privacy

- Captures are stored locally in the user's Videos/Lume directory by default. Settings are in LocalAppData/Lume.
- Replay requires explicit activation. Direct microphone recording starts off each session. Audible mic monitoring in system playback may still be captured when direct microphone recording is off.
- Optional game detection uses known executable basenames and supported game/window titles, and delivers recognized game/provider, artwork reference and elapsed activity to the local Discord client. No Discord credentials are requested. Disable detection or stop replay to clear activity.
- Mobile sharing starts only on request. It uses local HTTP and a short-lived, single-use QR pairing flow. Trusted-device hashes are stored on the PC. Use only trusted private Wi-Fi, do not expose ports, and revoke paired devices when necessary. Clips remain on the PC; copies can be downloaded or exported.
- No hosted account, cloud storage, public profiles or automatic cloud uploads operate in this beta. No app analytics or telemetry system is included. User-selected network tools may open a browser with the chosen text after confirmation.
- Review and redact footage, screenshots and logs before sharing. Do not post secrets or private information in public issues.

These notes describe the current beta rather than future cloud service terms.

- The optional setup wizard makes a direct HTTPS request to GitHub for the pinned FFmpeg dependency archive. It does not upload your media, collect credentials, enable startup tasks, change firewall or antivirus settings, or add global PATH entries.
