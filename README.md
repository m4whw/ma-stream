# MA Stream

**MA Stream** is a lightweight, ad-free, locally encrypted Windows desktop platform combining:
- **Global Live TV** (7 core languages, dead/geo-blocked channel pruning, Multi-View Split Screen, Always-On-Top Mini Window)
- **Customizable Learning Academy** (create, rename, and organize your own sections & categories for any discipline — Trading, Coding, Languages, Design — with up to 400 videos per playlist, progress tracking, and an encrypted Learning Playbook with Markdown export)
- **Islamic Media Hub** (verified Live Quran & Islamic TV channels + ordered historical & Islamic series with resume timestamps)

🌐 **Website:** https://m4whw.github.io/ma-stream/  
📦 **Latest Protected Release:** https://github.com/m4whw/ma-stream/releases/latest

---

## Security & Protection Highlights
- **Closed-Source Protected Distribution:** Source code remains in a private repository; public releases ship as **ReadyToRun Native Single-File** Windows x64 binaries with debug symbols stripped (`DebugType=none`).
- **SHA-256 Integrity Verification:** Every release includes `SHA256SUMS.txt` so you can verify archive and executable integrity before running.
- **AES-256-GCM Local Vault:** All favorites, watch history, resume timestamps, custom playlists, and trading notes are encrypted locally on disk.
- **PBKDF2-SHA256 Portable Backups:** Export/import password-protected `.mastream` backups.
- **Zero Telemetry:** No analytics, no ads, no background tracking, no third-party data collection.

## Installation (Windows 10 / 11 x64)
- **Recommended — Official Windows Installer (`MA-Stream-Setup.exe`):**  
  Download [MA-Stream-Setup.exe](https://github.com/m4whw/ma-stream/releases/latest/download/MA-Stream-Setup.exe) (bilingual Arabic/English setup wizard, creates Desktop & Start Menu shortcuts, clean Add/Remove Programs uninstaller).
- **Alternative — Portable Standalone (`MA-Stream.exe`):**  
  Download [MA-Stream.exe](https://github.com/m4whw/ma-stream/releases/latest/download/MA-Stream.exe) to run directly without installation.
- *(Optional)* Verify SHA-256 checksum in PowerShell:
  ```powershell
  Get-FileHash .\MA-Stream-Setup.exe -Algorithm SHA256
  ```
  No `.NET` runtime installation is required.

---
## Legal Disclaimer
MA Stream is strictly a local media player and personal learning organizer. It does **not** host, store, own, or broadcast any streams or third-party content. Educational content is for skill development only and is not financial advice. Provided "AS IS" with zero legal or financial liability on the developer. See [DISCLAIMER.md](DISCLAIMER.md), [PRIVACY.md](PRIVACY.md), and [SECURITY.md](SECURITY.md).
