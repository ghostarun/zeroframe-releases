# ZeroFrame — Gaming Clipper & Clip Studio (Windows 11)

A lightweight, **zero-FPS-tax** Windows 11 clipper & Clip Studio for **Overwatch 2** and **Valorant** — built on stock **OBS Studio + Windows Graphics Capture (WGC)** so it is **100% Riot Vanguard-safe** (zero DLL injection, zero game memory hooks).

**No coding tools, no terminal commands, no `.NET`, no Node.js, and no Python required.**

---

## Download Latest (`v6.7.1` Friends Beta)

- **[Download ZeroFrame-Setup-v6.7.1.exe (224 MB — Recommended Installer)](https://github.com/ghostarun/zeroframe-releases/releases/download/v6.7.1/ZeroFrame-Setup-v6.7.1.exe)**
- **[Download ZeroFrame-Portable-v6.7.1-win-x64.zip (260 MB — Portable, No Install)](https://github.com/ghostarun/zeroframe-releases/releases/download/v6.7.1/ZeroFrame-Portable-v6.7.1-win-x64.zip)**
- **[SHA256SUMS.txt](https://github.com/ghostarun/zeroframe-releases/releases/download/v6.7.1/SHA256SUMS.txt)**
- **[All Releases](https://github.com/ghostarun/zeroframe-releases/releases/latest)**

---

## 3-Minute Setup

1. **Run `ZeroFrame-Setup-v6.7.1.exe`** *(if Windows SmartScreen shows a blue prompt on this unsigned Friends Beta build, click **More info → Run anyway**).*
2. **In OBS Studio:** open **Tools → WebSocket Server Settings** and check **Enable WebSocket server** (port `4455`).
3. **In ZeroFrame → Capture tab:** click **`Install ZeroFrame OBS Scenes`** (1 click installs `ZeroFrame-Competitive`, `ZeroFrame-OW2`, `ZeroFrame-Valorant` WGC, and `ZeroFrame-Master`), then click **Minimize to tray** before queueing!

### New in `v6.7.1`: 100% Read-Only Match Found, Phone & Discord Alerts!
Open **Capture → Match Found & Queue Alerts** to turn on:
- **Local Windows Chime** (plays even if your game is muted while watching a movie!)
- **Auto-Focus Game Window** (opt-in — brings OW2/Valorant forward when alt-tabbed)
- **Phone Push (`ntfy.sh`):** Click **`1-Click Generate Topic`**, paste into the free **ntfy** app on iOS/Android, done!
- **Discord Channel Ping + Live OW2 Inactivity Kickout Countdown:** Paste your Discord Webhook URL + type `\@yourname` in Discord to grab your `<@ID>` ping — gets live ticking Discord countdowns if OW2 shows an inactivity warning!

### Full Guide & Troubleshooting
Read [**FRIENDS-BETA-SETUP.md**](./FRIENDS-BETA-SETUP.md) for hotkeys (`F8` instant clip, `F9` record, `F10` bookmark), 2nd-monitor widget modes, 1-click **Export Diagnostics ZIP** for Discord bug reports, and clean uninstall instructions.
