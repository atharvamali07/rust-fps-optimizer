# Security Policy & Anti-Cheat Compliance

## 🛡️ Easy Anti-Cheat (EAC) Compliance
**RustTools** is strictly a client-side configuration utility. By design:
* It **does not** inject DLLs or code into `RustClient.exe`.
* It **does not** read or write to active game memory.
* It **does not** modify protected game binaries or `.bundle` assets.
* It **does not** render in-game overlays or automate player inputs.

All modifications are limited to standard user configuration files (`client.cfg`), Steam launch options, and native Windows performance settings.

## 🔍 Verifying Release Integrity
Only download **RustTools** from the official [GitHub Releases](https://github.com/atharvamali07/rust-fps-optimizer/releases/download/1.0.0/RustTools.zip) page. Before running any executable, verify its SHA-256 hash against the checksum listed in the release notes.

## 🚨 Reporting a Security Issue or False Positive
If you discover a vulnerability, unexpected behavior, or an antivirus false positive:
1. **Do not** post sensitive exploit details in public Issues.
2. Open a private report via the **Security → Advisories → Report a vulnerability** button in this repository, or open a general discussion in Issues for false-positive reporting.
