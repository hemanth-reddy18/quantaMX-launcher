# QuantamX Version 4 (`v4.0.0`) — Installation, Reuse & Compatibility Report

## 1. Windows Installation, Upgrade & Repair
### Option A: `QuantamX-Setup.exe` (Recommended)
1. Run `QuantamX-Setup.exe` (no administrator privileges required; installs to `%LOCALAPPDATA%\QuantamX\`).
2. Setup automatically detects:
   - Existing QuantamX installations and installed version (prevents silent downgrades).
   - Active `quantamx.exe` processes (blocks overwriting a running launcher).
   - Existing Microsoft Edge WebView2 Runtime version (reuses it without redownloading).
3. Before upgrading, Setup backs up `launcher-config.json` and `default-profile.json` (`*.pre-v4.0.0.bak`), preserving all user settings, profiles, game directories, and mods.
4. **CLI Modes:**
   - Fresh / Upgrade interactive: `QuantamX-Setup.exe`
   - Silent install/upgrade: `QuantamX-Setup.exe --silent`
   - Repair existing install: `QuantamX-Setup.exe --repair`
   - Uninstall cleanly: `QuantamX-Setup.exe --uninstall` (or Windows Settings → Apps → QuantamX → Uninstall)

### Option B: Portable Build (`QuantamX-Portable-Windows-v4.0.0.zip`)
1. Extract the ZIP to any folder (keep `WebView2Loader.dll` beside `quantamx.exe`).
2. Run `quantamx.exe`.

> **Code Signing Notice:** Windows artifacts in this build are **unsigned** (no commercial OV/EV code-signing certificate is configured). Windows SmartScreen may show an "Unknown publisher" warning. Verify integrity against `release/SHA256SUMS.txt` before running.

## 2. Linux Packaging Recipes (`x86_64`)
Linux build scripts and manifests are included in `linux/` and automated in `.github/workflows/ci.yml`. Because this build host runs Windows 11 without WSL or Docker installed, Linux packages were **not** compiled or live-tested locally:
- **CachyOS / Arch Linux (`PKGBUILD`):** `makepkg -si` in `linux/` (or `bash linux/install-cachyos.sh`)
- **AppImage:** `bash linux/build-appimage.sh` → `release/QuantamX-Linux-v4.0.0.AppImage`
- **Debian / Ubuntu / Linux Mint:** `bash linux/build-deb.sh` → `release/QuantamX-v4.0.0.deb`
- **Fedora / Nobara / openSUSE:** `bash linux/build-rpm.sh` → `release/QuantamX-v4.0.0.rpm`
- **Flatpak:** `flatpak-builder --user --install --force-clean build-dir linux/flatpak/com.quantamx.launcher.yml`

## 3. Compatibility & Verification Matrix (Truthful Status)

| Platform / Hardware | Artifact Status | Live Verification |
|---|---|---|
| Windows 11 x64 (`RTX 3050 6 GB Laptop GPU`, `i5-12450H`, `16 GB RAM`) | **Built & Packaged** (`QuantamX-Setup.exe`, portable ZIP) | Verified locally: unit tests, clean install, upgrade migration, duplicate-process guard, single-instance lock, launch RAM check, uninstall |
| Windows 10 x64 | Supported target (Win32 / WebView2) | **Not tested live** |
| CachyOS / Arch / Manjaro / EndeavourOS | Build scripts & `PKGBUILD` provided | **Not built / not tested live** on Windows host |
| Ubuntu / Linux Mint / Debian | `build-deb.sh` + CI workflow provided | **Not built / not tested live** on Windows host |
| Fedora / Nobara / openSUSE | `build-rpm.sh` + CI workflow provided | **Not built / not tested live** on Windows host |
| Flatpak | Manifest provided | **Not built / not tested live** on Windows host |
| AMD Radeon GPUs (FSR / FSR FG / AFMF) | Compatibility matrix implemented | **Not tested live** (unit-tested with synthetic profiles only) |
| Intel Arc / Integrated GPUs (XeSS / XeSS-FG) | Compatibility matrix implemented | **Not tested live** (unit-tested with synthetic profiles only) |
| Hybrid / Multi-GPU / Low-RAM / Missing drivers | Detection + fallback logic implemented | **Not tested live** (unit-tested with synthetic profiles only) |
| Digital Code Signing | **Unsigned** | No certificate configured |

## 4. Automatic Dependency Detection & Reuse
- **Existing Installations & WebView2:** Detects prior QuantamX installs (Registry + common folders) and exact WebView2 version.
- **Compatible Runtime Reuse:** Validates existing DLLs (`MZ` PE header + size + `FileVersion`), keeps **Verified** and **Compatible (Newer)** DLLs untouched, reuses **Compatible (Existing)** DLLs across detected QuantamX directories before downloading anything, and downloads only **Missing**, **Outdated**, or **Corrupted** packages.
- **Resumable Downloads:** Interrupted HTTPS downloads resume automatically via `curl -C -` with bounded retries and strict host allowlisting.
