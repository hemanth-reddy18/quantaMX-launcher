# QuantamX Launcher (v2.2.2)

**QuantamX** is a lightweight, ultra-fast Rust + Tauri v2 desktop game launcher engineered for high-demand titles (including GTA VI) on low-to-high-end Windows and Linux (CachyOS, Arch, Ubuntu/Debian, Fedora, Bazzite/SteamOS) hardware. It delivers **V-Tech Dynamic VRAM Optimization**, **DLSS 3–5 / 4x Frame Generation**, **CUDA Wave32 & Long-Session Stabilization**, **Automatic Startup Black-Screen & Title-Prompt Bypass**, **4K Color & Brightness Calibration**, and **one-click GitHub Releases auto-updates**.

![QuantamX Launcher UI](docs/screenshots/quantamx-home.png)

---

## Downloads (v2.2.2)

| Platform | Package | Direct Download Link |
| :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Full Portable Package (`quantamx.exe` + V-Tech Core + Mods + Runtimes) | [**Download QuantamX-Tester-Windows-v2.2.2.zip**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v2.2.2/QuantamX-Tester-Windows-v2.2.2.zip) |
| **Windows Self-Updater** | Standalone Binary (Used automatically by In-App Updater) | [**quantamx.exe (Latest)**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/latest/download/quantamx.exe) |
| **Linux (Universal x86_64 · CachyOS / Arch / Ubuntu / Fedora)** | Native Rust Build + `proton-cachyos` / `umu-run` Runner + Core | [**Download QuantamX-CachyOS-Linux-v2.2.2.tar.gz**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v2.2.2/QuantamX-CachyOS-Linux-v2.2.2.tar.gz) |

> Browse all assets & checksums on the [Releases Page](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/latest).

---

## What's Fixed in v2.2.2
- **Startup Black-Screen & Title-Prompt Auto-Bypass (Windows & Linux):** Automatically clears the post-startup blank Account Picker pause, preserves clean V-Tech shader table keys when **4K Color Optimizer** is active, and sets `LARP_HOST_RAM_FLOOR_MB=768` so cached pipelines preload without 85-second render-phase black screens.
- **Universal Linux Proton & Wayland Stability Fixes:** Automatically unsets conflicting `SDL_VIDEODRIVER` Wayland overrides, sets `LARP_WINE_STATIC_SAMPLER_ORDER=1`, `LARP_RT_COMPACT_PREBUILT=0`, `VKD3D_CONFIG=pipeline_library_app_cache`, auto-fetches `d3dcompiler_47.dll`, keeps `umu-run` active with `GE-Proton` fallback instead of bare `wine`, and converts all `LARP_*` paths to `Z:\...`.
- **Non-Interactive Self-Update & Multi-Distro Installer:** Supports Arch/CachyOS (`pacman`), Ubuntu/Debian/Pop!_OS (`apt`), Fedora/Nobara (`dnf`), and openSUSE (`zypper`) with automatic non-interactive updates.

---

## Performance & In-Game HUD (`F8` / `F9`)

- **Verified Benchmark:** **52–56 FPS** smooth open-world gameplay (**DLSS 4x Frame Generation**, **0** dropped pipelines, zero-spill VRAM ceiling) on an **RTX 3050 6 GB Laptop GPU** (`1920x1080`).
- **Expected Targets by V-Tech Tier:** `45–60+ FPS` on 2–4 GB GPUs · `52–110 FPS` on 6 GB GPUs · `85–160 FPS` on 8–12 GB GPUs · up to `200 FPS` on 14–24+ GB GPUs.
- **`F9`** — Toggle **QuantamX Performance HUD** (Live FPS, real FPS, frame time ms, GPU load, Draw calls, VRAM & RAM).
- **`F8`** — Open/Hide **QuantamX In-Game Settings Overlay**.

---

## Quick Setup Guide

### Windows
1. Download [**QuantamX-Tester-Windows-v2.2.2.zip**](https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v2.2.2/QuantamX-Tester-Windows-v2.2.2.zip) and extract it to a dedicated folder (e.g. `C:\Games\QuantamX`). Do not launch directly from inside the ZIP.
   *(Already on v1.1.2? Open QuantamX → click **Check Updates → Install v2.2.2** to update automatically.)*
2. Run `quantamx.exe`.
3. In the **First-Time Setup Guide** (runs once):
   - Select your GTA VI folder (auto-detects `game_scarlett_master.exe` across parent folders and drives).
   - Click **Auto-Download Missing Files** (if needed) and **Apply V-Tech Peak FPS**.
4. Click **PLAY** (`Preparing Shaders & Launch ETA` tracks warmup until live gameplay opens).

### Linux (CachyOS / Arch / Ubuntu / Fedora / Bazzite)
1. Download, extract, and run the universal installer (automatically installs dependencies, `d3dcompiler_47.dll`, desktop shortcut, and native build):
   ```bash
   curl -fLO https://github.com/hemanth-reddy18/quantaMX-launcher/releases/download/v2.2.2/QuantamX-CachyOS-Linux-v2.2.2.tar.gz
   tar -xzf QuantamX-CachyOS-Linux-v2.2.2.tar.gz
   cd QuantamX-Linux-v2.2.2
   chmod +x install-cachyos.sh linux/*.sh
   bash install-cachyos.sh
   ```
   *(CachyOS/Arch users can also install `umu-launcher proton-cachyos vulkan-icd-loader lib32-vulkan-icd-loader` or use `makepkg -si` with `PKGBUILD`.)*
2. Complete the one-time Setup Guide (select your game folder on an `ext4`/`btrfs` drive, click **Auto-Download Missing Files** & **Apply V-Tech Peak FPS**), then click **PLAY**.

### Linux Diagnostics (if needed)
```bash
bash ~/.local/share/QuantamX/app/linux/setup.sh --check
bash ~/.local/share/QuantamX/app/linux/run.sh --print-env "/path/to/Grand Theft Auto VI"
tail -n 60 ~/.cache/QuantamX/last-run.log
```
