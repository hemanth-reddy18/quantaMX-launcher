# QuantamX Privacy Policy

**Product:** QuantamX Launcher Version 4 (`v4.0.0`)  
**Effective Date:** 2026-12-28

## 1. Zero Telemetry & Zero Hidden Data Collection
QuantamX does **not** include telemetry, analytics, crash-report auto-uploads, advertising SDKs, or device fingerprinting.

- No personal names, emails, IP addresses, OS usernames, or hardware identifiers are collected or transmitted.
- All configuration, profiles, backups, and diagnostics remain stored strictly on your local machine.

## 2. Local Storage Locations
- **Windows:**
  - Settings & profiles: `%APPDATA%\quantamx\`
  - Shader/download cache & instance lock: `%LOCALAPPDATA%\quantamx\`
  - Installed application (via `QuantamX-Setup.exe`): `%LOCALAPPDATA%\QuantamX\`
- **Linux (XDG standard):**
  - Settings & profiles: `$XDG_CONFIG_HOME/quantamx/` (default `~/.config/quantamx/`)
  - Application data: `$XDG_DATA_HOME/quantamx/` (default `~/.local/share/quantamx/`)
  - Cache & instance lock: `$XDG_CACHE_HOME/quantamx/` (default `~/.cache/quantamx/`)

## 3. Network Activity
QuantamX initiates HTTPS network connections **only** when you explicitly choose to:
- Check for or install launcher updates via the public GitHub Releases API (`api.github.com` / `github.com`).
- Download missing, outdated, or corrupted runtime components inside the Setup Guide or Store (`github.com`, `objects.githubusercontent.com`, `raw.githubusercontent.com`, `api.nuget.org`).
- Download optional mods from the Mod Hub.

Plain `http://` remote URLs and untrusted hosts are blocked. Update binaries are checked for valid PE integrity (`MZ` header) and verified against SHA-256 checksums (`SHA256SUMS.txt` or GitHub asset digests). Downloads support safe resume (`curl -C -`) with bounded retries.

## 4. Diagnostics & PII Scrubbing
When you click **Copy Diagnostics** in the System tab, QuantamX automatically redacts local home paths, usernames, and any token prefixes before placing text on your clipboard. Diagnostics are never uploaded automatically.

## 5. Deleting Local Data & Uninstallation
Inside **Launcher → Privacy & Local Data**, click **Delete Local Data** to wipe QuantamX's local settings, cache, and backups (game files and game saves are untouched). Uninstalling via `QuantamX-Setup.exe --uninstall` or Windows Settings removes the launcher binaries, shortcuts, and registry entry while preserving your game files, mods, profiles, and saves.
