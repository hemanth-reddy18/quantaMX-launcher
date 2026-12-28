# QuantamX Launcher Changelog

## v4.0.0 — QuantamX Version 4
### Added
- **Existing Installation & Dependency Reuse Engine (`environment.rs`):** Detects existing QuantamX installs (Registry + local folders), installed version, WebView2 runtime version, config schema version, profiles/backups, mod loaders (`ViceHook`, `VISE`, `Kerosene`), drivers/Vulkan/DX12, and Linux tools (`umu-run`, `wine`, `gamescope`, `mangohud`, `vulkaninfo`, `xdotool`).
- **Safe Runtime Reuse & Integrity Checks:** Validates PE `MZ` headers, reads Windows `FileVersion` metadata (cached), preserves **Compatible (Newer)** DLLs (never downgrades!), reuses **Compatible (Existing)** DLLs locally across detected QuantamX directories before downloading, flags **Corrupted** or **Outdated** files, and verifies `dlss-unlocked` DLL integrity.
- **Resumable HTTPS Downloads:** Added `download_file_resumable` (`curl -C -` + bounded retries + `.part` atomic rename) and deterministic download cache.
- **Multi-Mode Windows Installer (`QuantamX-Setup.exe` v4.0.0):** Added `build.rs` PE `VERSIONINFO` + embedded icon metadata via `windres`, existing-install & version detection, active-process guard (blocks overwriting a running launcher), **Fresh / Upgrade / Repair / Same-Version / Downgrade-Blocked** modes, WebView2 version display, verified atomic file writes, and user-data backups (`*.pre-v4.0.0.bak`).
- **Configuration Schema Migration (`config_version: 4`):** Safely migrates v0/v2 configs with backup while preserving all custom settings, profiles, game directories, and `settings.ini`.
- **New UI Panel:** Added **Existing Installations & Dependency Reuse** card in `System` and install mode display in Setup Guide; updated Store/System runtime cards to show exact version, reuse notes, and `Repair` action for corrupted files.
- **Environment Unit Tests:** Added tests for version comparison, PE header validation, runtime reuse/corruption detection, and v4 config migration.

### Fixed
- **Critical Upgrade Bug:** Stopped `config.rs` from running `apply_vtech_to_config()` unconditionally on existing upgraded configs (which previously overwrote custom user settings).
- **Critical Launch Bug:** Stopped `process_runner.rs` from force-resetting user `hdr`, `gamma`, `color_filter`, and reflection settings every time **PLAY** was clicked.
- **Dead Dependency Removed:** Removed unused `tiny_http` crate and dead loopback HTTP server code from `Cargo.toml` and `update_api.rs`; added `QuantamX-Setup.exe` / `.AppImage` asset matching and SHA-256 fallback lookup against `SHA256SUMS.txt`.
- **Lock Atomicity:** Upgraded single-instance lock creation to `OpenOptions::create_new(true)` with stale-PID recovery.
- **Windows Installer Metadata:** Embedded real PE `FileVersion`, `ProductName`, `CompanyName`, `LegalCopyright`, and icon into `QuantamX-Setup.exe`.

### Changed
- Standardized release version `4.0.0` across Cargo manifests, Tauri config, installer, updater, UI, Linux packaging scripts, and CI workflow (`.github/workflows/ci.yml`).
- Aligned Linux build output filenames (`QuantamX-Linux-v4.0.0.AppImage`, `QuantamX-v4.0.0.deb`, `QuantamX-v4.0.0.rpm`).

## v2.2.2 — Production Hardening & First-Time Setup Wizard
- Introduced 4-step Setup Wizard, extended hardware detection, GPU tech & safe Frame Gen compatibility engine, zero telemetry, PII/secret scrubbing, strict CSP, externalized overlay scripts, and parked `Modded World`.
