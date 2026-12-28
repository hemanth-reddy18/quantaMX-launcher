# QuantamX Launcher (Version 4 · `v4.0.0`)

**QuantamX** is a lightweight Rust + Tauri v2 desktop game launcher with hardware-aware optimization, accurate GPU technology and Frame Generation compatibility checks, automatic existing-installation and dependency reuse, hardened mod management, zero telemetry, and clean packaging.

![QuantamX Launcher UI](docs/screenshots/quantamx-home.png)

---

## Downloads — QuantamX Version 4 (`v4.0.0`)

| Platform | Package | Direct Download Link | Status |
| :--- | :--- | :--- | :--- |
| **Windows 11 / 10 (x64)** | Installer (`QuantamX-Setup.exe`) | [**Download QuantamX-Setup.exe**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v4.0.0/QuantamX-Setup.exe) | **Verified (Win 11)** · Win 10 untested |
| **Windows 11 / 10 (x64)** | Portable ZIP (`quantamx.exe` + `WebView2Loader.dll` + docs) | [**Download QuantamX-Portable-Windows-v4.0.0.zip**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v4.0.0/QuantamX-Portable-Windows-v4.0.0.zip) | **Verified (Win 11)** · Win 10 untested |
| **Windows Self-Updater** | Standalone Binary (`quantamx.exe`) | [**quantamx.exe (Latest)**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/latest/download/quantamx.exe) | Used by in-app updater |
| **Checksums** | SHA-256 Verification File | [**SHA256SUMS.txt**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v4.0.0/SHA256SUMS.txt) | Matches all `v4.0.0` assets |

> **Linux Status (`CachyOS` / `Arch` / `Ubuntu` / `Debian` / `Fedora` / `Flatpak`):** Native `v4.0.0` Linux binaries (`AppImage`, `.deb`, `.rpm`, `Arch PKGBUILD`, `Flatpak`) were **not built on this Windows host** (no WSL/Docker available). Previous `v2.2.2` Linux archive remains available on the [v2.2.2 release](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/tag/v2.2.2). Browse all versions on the [Releases page](https://github.com/hemanth-reddy18/quantaMX-launcher/releases).

> **Code Signing Notice:** Windows binaries are **unsigned** (no commercial OV/EV signing certificate configured). Windows SmartScreen may show an "Unknown publisher" prompt. Verify integrity with `SHA256SUMS.txt` before running.

---

## Automatic Dependency Detection & Reuse
QuantamX Version 4 scans your system before downloading anything:
- Detects existing QuantamX installations, installed versions, and WebView2 Runtime version.
- Validates existing DLLs (`MZ` PE header + file size + `FileVersion`).
- **Reuses compatible existing DLLs** from detected QuantamX directories instead of downloading duplicates.
- **Never downgrades newer compatible dependencies** (`Compatible (Newer)` stays untouched).
- Downloads only **Missing**, **Outdated**, or **Corrupted** components over trusted HTTPS with resumable transfers (`curl -C -`).
- Detects active `quantamx.exe` processes during install/upgrade/repair/uninstall and backs up user configs (`*.pre-v4.0.0.bak`).

---

## What's New in Version 4 (`v4.0.0`)
- **Existing Installation & Dependency Reuse Engine:** Automatically detects prior installs, WebView2 version, config schema, profiles/backups, mod loaders (`ViceHook`, `VISE`, `Kerosene`), drivers, and Vulkan/DX12 status.
- **Upgrade & Migration Safety:** Config schema `v4` backs up `launcher-config.json` and `default-profile.json` and preserves all custom user settings, profiles, game paths, and `settings.ini`.
- **Critical Fix:** Stopped `PLAY` from resetting user `hdr`, `gamma`, `color_filter`, and reflection settings on launch.
- **Windows Installer Metadata & Modes:** `QuantamX-Setup.exe` now embeds real PE `VERSIONINFO` + icon and supports **Fresh / Upgrade / Repair / Same-Version / Downgrade-Blocked**, active-process guard, `--silent`, `--repair`, and `--uninstall`.
- **Privacy & Security Hardening:** Removed `tiny_http` (no loopback HTTP server), enforced strict `script-src 'self'` CSP, resumable HTTPS-only allowlisted downloads, zip-slip protection, PII/token scrubbing in diagnostics, and zero telemetry.

---

## Hardware Detection, GPU Compatibility & Frame Generation
- Detects CPU model/cores/threads/load/frequency, multi-GPU & hybrid graphics, VRAM total/free, RAM/swap, game-drive storage & SSD/HDD type, display resolution/refresh rate, and Vulkan summary (handling unavailable sensors honestly).
- **Never advertises unsupported technologies:**
  - **NVIDIA:** DLSS Super Resolution, DLSS Frame Generation (HAGS + Streamline verified), DLSS Multi-Frame Generation (RTX 50 native or verified runtime), Reflex, Ray Tracing.
  - **AMD:** FSR upscaling & FSR Frame Generation (universal with FidelityFX DLLs); driver-level AFMF noted as Windows Adrenalin only.
  - **Intel:** XeSS upscaling (universal with `libxess.dll`); XeSS-FG gated to Intel Arc + `libxess_fg.dll`.
  - **Conflicts:** Flags `dxgi.dll`, `d3d12.dll`, `dinput8.dll`, `reshade64.dll`, or `optiscaler.dll` in game/core folders.
- **Profiles:** `Performance`, `Balanced`, `Quality`, `Ultra Quality`, and `Custom` with preview diff before apply and one-click `Restore Original Backup`.

---

## Installation Instructions

### Windows 11 / 10 (x64)
**Option A — Installer (`QuantamX-Setup.exe`):**
1. Download [**QuantamX-Setup.exe**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v4.0.0/QuantamX-Setup.exe) and run it (installs to `%LOCALAPPDATA%\QuantamX\`, no administrator required).
2. Existing configs/profiles are backed up automatically on upgrade; fresh installs open the 4-step **First-Time Setup Wizard**.
3. CLI modes: `QuantamX-Setup.exe --silent` · `QuantamX-Setup.exe --repair` · `QuantamX-Setup.exe --uninstall` (preserves game files, mods, profiles, and saves).

**Option B — Portable ZIP:**
1. Download [**QuantamX-Portable-Windows-v4.0.0.zip**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v4.0.0/QuantamX-Portable-Windows-v4.0.0.zip) and extract to a dedicated folder.
2. Keep `WebView2Loader.dll` beside `quantamx.exe` and launch `quantamx.exe`.

### Upgrade from `v2.2.2`
- Open QuantamX → **Check Updates** → install `v4.0.0`, **or** run `QuantamX-Setup.exe` directly over your existing installation after closing QuantamX. All existing settings, profiles, game directories, and mods are preserved with automatic backups (`*.pre-v4.0.0.bak`).

---

## System Requirements
- **Windows:** Windows 10/11 x64 (`Win 11` verified; `Win 10` untested locally), Microsoft Edge WebView2 Runtime, 4 GB+ RAM recommended (8–16 GB+ for modern AAA titles).
- **Linux (previous `v2.2.2` package):** x86_64 distro with `webkit2gtk-4.1`, `gtk3`, `vulkan-icd-loader`, `curl` (optional: `umu-launcher`, `proton-cachyos`, `gamescope`, `mangohud`, `vulkan-tools`).

## SHA-256 Verification
- **Windows (PowerShell):**
  ```powershell
  Get-FileHash -Algorithm SHA256 .\QuantamX-Setup.exe
  Get-FileHash -Algorithm SHA256 .\QuantamX-Portable-Windows-v4.0.0.zip
  ```
- **Linux:**
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```

## Privacy & Security
- **Zero telemetry, zero analytics, zero automatic crash uploads.**
- HTTPS-only allowlisted downloads (`github.com`, `objects.githubusercontent.com`, `raw.githubusercontent.com`, `api.nuget.org`).
- Zip-slip directory traversal blocking on archive extraction and automatic backup + rollback on mod install/remove.
- Strict Content Security Policy (`script-src 'self'`), no `devtools` feature, no exposed loopback HTTP server (`tiny_http` removed).
- Built-in PII scrubbing on diagnostics copy and **Delete Local Data** button in **Launcher → Privacy & Local Data**.
- Documentation: [PRIVACY.md](docs/PRIVACY.md) · [COMPATIBILITY_AND_INSTALL.md](docs/COMPATIBILITY_AND_INSTALL.md) · [CHANGELOG.md](docs/CHANGELOG.md) · [THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md).

## Troubleshooting
- **Installer says QuantamX is running:** Close QuantamX (check System Tray / Task Manager) before upgrading, repairing, or uninstalling.
- **Window fails to open on Windows 10:** Install Microsoft Edge WebView2 Evergreen Runtime from Microsoft.
- **Game launch fails or black screens:** Check **System → Hook Conflicts**, verify runtimes (corrupted DLLs show a **Repair** button), and confirm `game_scarlett_master.exe` in **Library**.
- **In-game shortcuts:** `F9` toggles the QuantamX Performance HUD · `F8` opens/closes the In-Game Settings Overlay.
- **Reset local launcher state:** Use **Launcher → Privacy & Local Data → Delete Local Data** (game files and saves are untouched).

---

## Verified Test Coverage vs Untested Platforms
- **Live-tested & verified:** Windows 11 x64 (`NVIDIA RTX 3050 6 GB Laptop GPU`, `i5-12450H`, `16 GB RAM`) — unit tests (`13/13`), clean install, upgrade migration backup, active-process guard, single-instance lock, repair, uninstall, PE metadata, SHA-256 checksums, PII/secret scan.
- **Not live-tested on this build host:** Windows 10 x64, all Linux distributions (`CachyOS`, `Arch`, `Manjaro`, `EndeavourOS`, `Ubuntu`, `Linux Mint`, `Debian`, `Fedora`, `Nobara`, `openSUSE`, `Flatpak`), AMD/Intel/multi-GPU hardware, low-RAM (< 12 GB), missing-driver systems, and digital code signing.
