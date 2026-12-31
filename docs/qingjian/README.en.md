[English](README.en.md) · [简体中文](README.md) · [Changelog](CHANGELOG.en.md) · [Releases Hub](../../README.en.md) · [GitHub Releases](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingjian-v2.2.0)

# QingJian (轻键) · v2.2.0 Product Guide

A native desktop utility built for heavy bilingual typists and keyboard-first power users — **native on macOS & Windows · direct `Space + 1/2/3` IME switching · per-app input-method memory · 100% offline & zero telemetry**.

---

## Direct Downloads (v2.2.0)

- **macOS (Apple Silicon)**: [QingJian-2.2.0-macOS-arm64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-macOS-arm64.zip) (1.6 MB · **frozen thin host + dynamic runtime**, future updates are only ~0.8 MB and permanently preserve Accessibility TCC)
- **Windows (x64 Installer · Recommended)**: [QingJian-2.2.0-win-x64-Setup.exe](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Setup.exe) (self-contained, no .NET install required; supports silent in-app upgrade)
- **Windows (x64 Portable)**: [QingJian-2.2.0-win-x64-Portable.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Portable.zip)
- **All Releases & Checksums**: [GitHub Release v2.2.0](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingjian-v2.2.0) · [Full Changelog](CHANGELOG.en.md)

---

## 1. Product Showcase Video (1080p)

Click the thumbnail below to watch the full 1080p showcase video:

[![QingJian Product Showcase](../media/qingjian/video-cover.png)](https://github.com/kevinxm615-netizen/qing-updates/releases/download/media-assets/QingJian-Product-Showcase.mp4)

![End input-method toggle guesswork](../media/qingjian/showcase-pain-point.png)

---

## 2. Quick Installation

### macOS (~1 min)

1. Download [QingJian-2.2.0-macOS-arm64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-macOS-arm64.zip), unzip, and drag `轻键.app` into `Applications`.
2. On first launch, right-click → **Open** (or approve in **System Settings → Privacy & Security**).
3. Grant **Accessibility** permission when prompted so global `Space` chords and CJK sync work cleanly.
4. Starting from `v2.2.0`, the frozen-host + dynamic runtime architecture downloads only ~0.8 MB per update, verifies SHA-256, hot-swaps atomically, and **permanently preserves macOS Accessibility permissions** (with automatic fallback rollback if a launch fails twice).

### Windows (~1 min)

1. **Recommended**: Run [QingJian-2.2.0-win-x64-Setup.exe](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Setup.exe). Subsequent updates run silently in-app.
2. **Portable**: Extract [QingJian-2.2.0-win-x64-Portable.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Portable.zip) to a local folder and launch `轻键.exe`.
3. If SmartScreen appears on first launch, click **More info → Run anyway**.
4. **Best practice**: In Windows **Settings → Time & language → Typing → Advanced keyboard settings**, uncheck *"Let me use a different input method for each app window"* so Windows doesn't fight QingJian's bindings.

---

## 3. Core Features

### 3.1 Direct `Space + 1 / 2 / 3` IME & Sub-Mode Targeting

Instead of blind-toggling with `CapsLock` or `Shift`, assign deterministic slots:

![Direct Space + 1/2/3 IME slots](../media/qingjian/showcase-ime-direct.png)

- **`Space + 1`** → Pure English keyboard (`ABC` / English layout) for terminals, code editors, and passwords.
- **`Space + 2`** → Chinese input mode for chat and writing.
- **`Space + 3`** → Backup slot bound to any IME or English sub-mode, with a live **Try it** button.
- **Toggleable bottom HUD**: Subtle non-focus-stealing capsule fades after `0.9s`. Manual switch HUD and window-switch HUD can be toggled independently in Settings or the tray menu.

### 3.2 Per-App Fixed Bindings & Auto-Memory

Clear three-tier precedence: **Fixed App Rule > Ignored Whitelist > Auto-Memory**.

- **Fixed rules**: Lock terminals/IDEs to English and messaging/doc apps to Chinese.
- **Auto-memory**: Unbound apps automatically remember and restore their last used IME mode whenever you return.
- **1-click tray binding**: Bind the active frontmost app directly from the menu bar or system tray without hunting for bundle IDs or `.exe` names.
- **Single-tap `Shift` tracking & anti-desync**: Keeps your muscle memory for tapping `Shift` to flip Chinese/English; macOS includes CJK sync safeguards to prevent "icon changed, typing didn't" glitches.

### 3.3 `Space + Letter` App Launcher & Zero-Misfire Typing Guard

- **0.10s fast-typing guard**: Tapping `Space` within `0.10s` of a letter outputs a plain space with zero latency.
- **Smart key-release ordering**: If `Space` lifts before the overlapping letter, QingJian emits `space + letter` cleanly; holding `Space` and releasing the target key first fires the shortcut.
- **Launch apps & 0.5s cheatsheet HUD**: Bind `Space + Letter` to launch/focus apps, send hotkeys, or run scripts. Hold `Space ≥ 0.5s` to display a translucent keymap overlay.
- **Exclusion list**: Add design tools (Photoshop, Figma), video editors, and games so `Space` passes through 100% natively.

### 3.4 Cross-Platform Parity, Animated Onboarding & JSON Sync

- **Native Windows TSF + IMM32 engine**: Reads and sets exact IME sub-modes directly with a live tray badge (`EN` / `中` / `英`) and `.exe`-level rules.
- **6-step animated spotlight onboarding**: Clear visual walkthroughs, skippable and replayable anytime.
- **JSON backup & migration**: Export versioned configs and restore with **Overwrite** or **Merge** mode.

---

## 4. macOS & Windows Parity Matrix

| Feature | macOS (Swift) | Windows (.NET 8) | Notes |
| --- | --- | --- | --- |
| `Space + 1 / 2 / 3` | Direct IME + CN/EN sub-mode | TSF + IMM32 direct IME & sub-mode | Recommended: 1=EN, 2=CN, 3=Alt |
| Per-app fixed bindings | Bundle ID | Process name (`.exe`) | 1-click bind from tray |
| Auto-memory on switch | Yes | Yes | Restores last state per window |
| Single-tap `Shift` tracking | Yes | IMM32 live read + Shift tracking | Keeps existing habit |
| Fast-typing guard | 0.10s + release order | 0.10s + release order | Zero swallowed spaces |
| `Space + Letter` launcher | App / hotkey / script | EXE / SendInput / script | Legacy config migration |
| Hold cheatsheet HUD | Hold `Space ≥ 0.5s` | Hold `Space ≥ 0.5s` | Non-focus-stealing |
| Exclusion list | By app | By `.exe` | Ideal for design tools & games |
| Window-switch HUD toggle | Yes | Yes | Independent of manual HUD |
| 6-step animated onboarding | Yes | Yes | Replay anytime |
| JSON export / import | Overwrite / Merge | Overwrite / Merge | Easy cross-machine sync |
| In-app hot-update | Frozen host + ~0.8 MB runtime | Silent installer / portable overwrite | SHA-256 verified |

---

## 5. FAQ

**Q1: Shortcuts stopped responding after a manual macOS reinstall.**
Starting in `v2.2.0`, in-app updates preserve Accessibility permissions automatically. After upgrading manually from an older build, open **System Settings → Privacy & Security → Accessibility**, remove **轻键**, and re-enable it.

**Q2: Shift-toggled sub-mode occasionally looks out of sync on macOS.**
Use **Calibrate Current Sub-Mode: Chinese / English** from the menu bar or Settings header to resync immediately.

**Q3: `Space` shortcuts don't fire inside elevated (Admin) Windows windows.**
Due to Windows UIPI isolation, enable **Launch at Startup** in General settings (registers a high-privilege scheduled task) or run QingJian as Administrator.

**Q4: Does QingJian log keystrokes or upload anything?**
Never. It runs 100% locally and pauses automatically in macOS password fields. Update checks only read the public [`updates.json`](../../updates.json) manifest. Config paths:
- macOS: `~/Library/Application Support/SpaceLauncherPro/config.json`
- Windows: `%APPDATA%\SpaceLauncherPro\config.json`

---

## 6. Companion Tool

- **QingYing (轻影) v1.7.10**: Window-snap capture with customizable toolbar, offline OCR auto-redaction, 20 device mockups, auto-zoom recording / GIF, anti-duplicate scrolling capture, frosted clipboard history, pins & quick translate — [Explore QingYing](../qingying/README.en.md) · [Changelog](../qingying/CHANGELOG.en.md)
