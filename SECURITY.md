# Security Policy — MA Stream

## Protected Release Architecture
- **Source Isolation:** Application source code is maintained privately and is not exposed in this public distribution repository.
- **Native ReadyToRun Single-File Build:** Releases are compiled for `win-x64` using .NET ReadyToRun native compilation with compressed single-file packaging and stripped debug symbols.
- **Cryptographic Verification:** Every official release publishes `SHA256SUMS.txt` covering both the `.zip` archive and `MA-Stream.exe`.
- **Local Data Encryption:** User preferences, watch progress, and trading notes are encrypted at rest using **AES-256-GCM** with atomic file writes. Portable backups use **PBKDF2-SHA256 (120,000 iterations) + AES-256-GCM**.
- **Network Hardening:** The embedded loopback stream proxy enforces per-session constant-time bearer tokens, blocks private/loopback/CGNAT/link-local SSRF targets across every redirect hop, and blocks known ad/tracker domains.

## Reporting a Vulnerability
If you discover a security issue in a published MA Stream release, please report it responsibly via GitHub Security Advisories on this repository rather than opening a public issue.
