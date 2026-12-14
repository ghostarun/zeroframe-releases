# ZeroFrame — Gaming Clipper & Clip Studio (Windows 11)

A lightweight, **zero-FPS-tax** Windows 11 clipper & Clip Studio for **Overwatch 2** and **Valorant** — built on stock **OBS Studio + Windows Graphics Capture (WGC)** so it is **100% Riot Vanguard-safe** (zero DLL injection, zero game memory hooks).

**No coding tools, no terminal commands, no `.NET`, no Node.js, and no Python required.**

---

## Download Latest (`v6.8.0` Friends Beta)

- **[Download ZeroFrame-Setup-v6.8.0.exe (224 MB — Recommended Installer)](https://github.com/ghostarun/zeroframe-releases/releases/download/v6.8.0/ZeroFrame-Setup-v6.8.0.exe)**
- **[Download ZeroFrame-Portable-v6.8.0-win-x64.zip (260 MB — Portable, No Install)](https://github.com/ghostarun/zeroframe-releases/releases/download/v6.8.0/ZeroFrame-Portable-v6.8.0-win-x64.zip)**
- **[SHA256SUMS.txt](https://github.com/ghostarun/zeroframe-releases/releases/download/v6.8.0/SHA256SUMS.txt)**
- **[All Releases](https://github.com/ghostarun/zeroframe-releases/releases/latest)**

---

## 3-Minute Guided Setup

1. **Run `ZeroFrame-Setup-v6.8.0.exe`** *(if Windows SmartScreen shows a blue prompt on this unsigned Friends Beta build, click **More info → Run anyway**).*
2. **Open ZeroFrame → Capture → Guided OBS & RTSS Setup Wizard:**
   - Launch OBS in 1 click, enable WebSocket v5 (`Tools → WebSocket Server Settings → Enable`, Port `4455`), and click **`Connect OBS`**.
   - Click **`1-Click Install OBS Profile & Scenes`** — ZeroFrame auto-detects **NVIDIA (NVENC)**, **AMD Radeon (AMF)**, or **Intel (QuickSync)** and installs `ZeroFrame-OW2`, Vanguard-safe `ZeroFrame-Valorant` (WGC), and `ZeroFrame-Master`.
   - *(Optional)* Launch or install **RTSS** for live 1% low FPS & drop autopsy.
3. **Click `1-Click Apply Safe Fixes` in the Auto PC FPS Optimizer** (zero LLM, 100% reversible with **`Undo All`**) — automatically checks GameDVR, Game Mode, Desktop Power Plan, Mouse Acceleration, competing overlays (Overwolf/NVIDIA Overlay/Discord Clips), and optional OW2/Valorant INI tweaks.

### Plus: 100% Read-Only Match Found, Phone & Discord Alerts + Auto-Updater!
- **Local Windows Chime**, **Opt-in Auto-Focus**, **1-Click `ntfy.sh` Phone Push**, and **Discord Webhook Ping + Live OW2 Inactivity Kickout Countdown**.
- **1-Click `Check Updates`** verifies SHA-256 automatically and installs future updates cleanly.

Read [**FRIENDS-BETA-SETUP.md**](./FRIENDS-BETA-SETUP.md) for the complete walkthrough, hotkeys (`F8`/`F9`/`F10`), 1-click Diagnostics ZIP, and clean uninstall instructions.
