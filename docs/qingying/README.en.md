[English](README.en.md) · [简体中文](README.md) · [Changelog](CHANGELOG.en.md) · [Releases Hub](../../README.en.md) · [GitHub Releases](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.10)

# QingYing (轻影) · v1.7.10 Product Guide

A fast, free desktop utility for screenshots, offline privacy redaction, smart auto-zoom recording, desktop pins, clipboard history, quick translate, and local media conversion — **native on macOS & Windows · 100% offline · zero telemetry**.

---

## Direct Downloads (v1.7.10)

- **macOS (Apple Silicon)**: [QingYing-1.7.10-macOS-arm64.dmg](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingying-v1.7.10/QingYing-1.7.10-macOS-arm64.dmg) (drag into `Applications`; future updates install via an ~16 MB in-app incremental patch that preserves macOS permissions)
- **Windows (x64 Portable)**: [QingYing-1.7.10-win-x64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingying-v1.7.10/QingYing-1.7.10-win-x64.zip) (extract to a local drive folder and launch `轻影.exe`; future updates apply in-app with live progress)
- **All Releases & Checksums**: [GitHub Release v1.7.10](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.10) · [Full Changelog](CHANGELOG.en.md)

> **Important note for v1.7.10**: Completely fixed the Windows "Restart & Update" button failing to restart (uses `original-fs` to avoid unnecessary UAC prompts, scopes the frameless drag handle strictly to the header, waits for child processes with 20× copy retries, tears down the tray on quit, and adds direct restart in Settings). Includes all `v1.7.9` Windows fixes (pin drag no longer grows, video capture no longer intermittently blacks out, taskbar Calendar stays open). **Pre-`v1.7.10` Windows users: please manually download and extract the full portable zip once so future automatic updates work seamlessly.**

---

## 1. Product Showcase Video (Bright Theme · 1080p)

Click the thumbnail below to watch the full 1080p showcase video:

[![QingYing Product Showcase](../media/qingying/video-cover.png)](https://github.com/kevinxm615-netizen/qing-updates/releases/download/media-assets/QingYing-Product-Showcase.mp4)

---

## 2. Quick Installation

### macOS (~1 min)

1. Download [QingYing-1.7.10-macOS-arm64.dmg](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingying-v1.7.10/QingYing-1.7.10-macOS-arm64.dmg).
2. Open the DMG and drag **轻影** into `Applications`.
3. On first launch, if Gatekeeper warns about an unverified developer, right-click the app in `Applications` → **Open** (or allow it under **System Settings → Privacy & Security**).
4. Grant **Screen Recording** and **Accessibility** permissions when prompted (Accessibility enables click-driven auto-zoom recording and double-click clipboard pasting).

### Windows (~30 sec, Portable)

1. Download [QingYing-1.7.10-win-x64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingying-v1.7.10/QingYing-1.7.10-win-x64.zip).
2. Right-click → **Extract All** to a fixed local folder (e.g., `C:\QingYing\` or `D:\Tools\QingYing\`). Avoid launching directly from inside a zip preview, UNC network share, or VM shared desktop path.
3. Run `轻影.exe` (supports single-instance wakeup, tray icon, and automatic software-rendering fallback). Pin it to your taskbar for quick access.

---

## 3. Core Features

### 3.1 Window-Snap Capture, Customizable Toolbar & Offline Auto-Redaction

Press `⌘ + Shift + 1` (`Ctrl + Shift + 1` on Windows) for an instant, zero-blackout crosshair overlay with automatic window snapping (`Tab` cycles layers, `Space` / `F` selects fullscreen):

![QingYing Capture and Auto-Redaction](../media/qingying/showcase-capture.png)

- **Customizable first-level outer toolbar (v1.7.6)**: Drag to reorder primary tools/actions and insert custom `|` dividers in Settings. The right-hand confirm/cancel controls and all secondary menus stay fixed.
- **Full re-editing & single-`Esc` exit**: Reselect, drag, resize, and double-click any annotation (box, arrow, text, callout, pen, spotlight, loupe, step badge, mosaic). Mosaic supports `All / Text Only` scope and 5 graphic styles (Pixel, Blur, Dot, Heart, Flag). One press of `Esc` exits cleanly back to your previous app.
- **100% offline OCR auto-redaction**: Powered natively by Apple Vision on macOS and WinRT on Windows. Automatically detects 11 sensitive categories (phone numbers, order IDs, account IDs, 15/18-digit ID cards, emails, messaging IDs, internal IPs, bank cards, API keys, etc.) and seamlessly fills them using sampled background colors (or Gaussian blur). Toggle any item individually from the top pill.
- **Loupe (`Z`), inline text (`T`), single-key pin (`D`)**: Quick quality presets (Original / 1440p / 1080p), PNG / JPG / WebP export, and a subtle `1px` light border option so white screenshots stand out on white pages.

### 3.2 20 Real Device Mockups & Default Templates

Turn everyday screenshots into polished presentation visuals right inside the editor:

![QingYing Device Mockups](../media/qingying/showcase-mockup.png)

- **20 transparent-screen hardware frames**: MacBook Pro 16", ThinkPad / Dell / HP laptops, iPhone 16 Pro / Pro Max / SE, Galaxy S24 Ultra, Pixel 9 Pro, foldables, and multiple finish options.
- **Independent inner & outer corner radius**: Quick presets for `0 / 8 / 16 / 28 / 32px`.
- **Save as default template**: Star any preset ⭐ to apply it automatically to future captures and recordings.

### 3.3 Smart Auto-Zoom Video & Click-Focus Knowledge GIF

Full single-monitor and multi-monitor region locking:

![QingYing Smart Auto-Zoom Recording](../media/qingying/showcase-record.png)

- **Auto-Zoom Recording (`⌘⇧3` / `Ctrl⇧3`)**: Tracks clicks and cursor paths to produce smooth spring-animated zoom-ins and zoom-outs automatically.
- **Knowledge GIF (`⌘⇧4` / `Ctrl⇧4`)**: Adds crisp click ripples, a slim bottom loop progress bar, and a 1.5s end-frame pause so readers always see the final result.
- **Drag-first frosted bar & live annotation**: Drag to select first, then configure `3s / 5s` countdown, live keystroke HUD, click effects, and `Shift`-drag live rectangle/arrow/pen drawing during recording. Instant post-stop preview card pops up in the bottom-right corner.

### 3.4 Frosted Clipboard History

Press `⌘ + Shift + V` (`Ctrl + Shift + V` on Windows) to open clipboard history right beside your cursor:

![QingYing Clipboard History](../media/qingying/showcase-clipboard.png)

- **Instant search & real app icons**: Auto-focused borderless search bar, real source-app icons, preserved filenames, and inline image thumbnails (1,000 items by default, adjustable up to 3,000).
- **Double-click paste, Quick Look & multi-select merge**: Double-click returns focus and pastes automatically; press `Space` for full-size preview (pin, annotate, or local OCR); hold `⌘ / Ctrl` to multi-select and hit `Enter` to paste merged in order. Pin 📌 keeps the popover floating.

### 3.5 Always-on-Top Pins & Anti-Duplicate Scrolling Capture

![QingYing Pin Windows and Scrolling Capture](../media/qingying/showcase-pin-scroll.png)

- **Instant pin & hover quick-menu**: Press `D` (`F3` / `⌘T` / `Ctrl+T`) during capture for zero-blank pinning. Completely uncluttered when idle; hovering reveals frosted quick actions (opacity, re-annotate, copy, reset zoom `100%`, and OCR translate).
- **60fps cursor-anchored zoom & styling**: Scroll to zoom smoothly, `Alt + Scroll` adjusts opacity, and right-click tunes corner radius (`0–20px`), border color/thickness, and 4 soft shadow presets (`B` border, `S` shadow).
- **Crash-proof restore & clean close**: Closing with `Esc` or `×` returns straight to your previous app (never bouncing to the workbench) and logs the item in Pin History. Pins left open automatically restore after an unexpected restart.
- **Vertical & horizontal scrolling capture**: Manual or automatic scrolling with anti-duplicate stitching and floating-button ghost removal; returns to your previous app right after copying.

### 3.6 Outer Step Stitch & Plain Mobile Stitch

- **Multi-step capture (`⌘⇧6` / `Ctrl⇧6`)**: Capture multiple regions directly across windows without opening the workbench. Switch between **Step Mode** (large ①→②→③ badges, 4 text-size presets) and **Plain Stitch** (keeps vertical phone screenshots sharp up to 1280px, ready to send to annotation in one click).
- **Wheel zoom & history picker**: Zoom freely with the mouse wheel in full light/dark theme fidelity. Batch-import from recent captures, clipboard images, pins, or local files.

### 3.7 Quick Translate, Offline OCR & Local Media Converter

![QingYing Translate and Media Converter](../media/qingying/showcase-translate-convert.png)

- **Capture OCR & Translate (`⌥⇧S` / `Alt⇧S`)**: Extract unselectable text anywhere on screen via offline OCR and view free multi-engine translations immediately.
- **Selected-text or blank Quick Translate (`⌥⇧T` / `Alt⇧T`)**: Translates currently selected text without touching your clipboard history, or opens a clean frosted input window. Dismiss with `Esc` / blur or pin 📌 on top.
- **Local image & video conversion**: Batch convert and compress PNG / JPG / WebP / AVIF / BMP / ICO, plus MP4 (H.264 / H.265) / WebM / MOV / GIF / MP3 / WAV — 100% locally.

---

## 4. Default Shortcuts (Customizable with Conflict Detection)

| Action | macOS | Windows | Notes |
| --- | --- | --- | --- |
| Region Screenshot (annotate / pin / auto-redact) | `⌘ + Shift + 1` | `Ctrl + Shift + 1` | Most frequent everyday capture |
| Fullscreen Capture | `⌘ + Shift + 2` | `Ctrl + Shift + 2` | Opens directly in the workbench |
| Smart Auto-Zoom Recording (MP4) | `⌘ + Shift + 3` | `Ctrl + Shift + 3` | Click-driven smooth zoom |
| Knowledge GIF Recording | `⌘ + Shift + 4` | `Ctrl + Shift + 4` | Click ripples + end hold |
| Outer Step Stitch / Plain Stitch | `⌘ + Shift + 6` | `Ctrl + Shift + 6` | Combine multi-step captures |
| Frosted Clipboard History | `⌘ + Shift + V` | `Ctrl + Shift + V` | Pops up at cursor |
| Pin Image from Clipboard | `⌘ + Shift + P` | `Ctrl + Shift + P` | Instant floating reference |
| Hide / Show All Pins | `⌘ + Shift + H` | `Ctrl + Shift + H` | Clean screen for sharing |
| Pin / Cancel Inside Capture | `D` / `F3` / `⌘T` / `Esc` | `D` / `F3` / `Ctrl+T` / `Esc` | Single-key pin, single `Esc` exit |
| Region OCR & Translate | `⌥ + Shift + S` | `Alt + Shift + S` | Copy unselectable text + translate |
| Quick Translate (Selection / Input) | `⌥ + Shift + T` | `Alt + Shift + T` | Clipboard-safe selection translate |

---

## 5. FAQ

**Q1: macOS says the developer cannot be verified on first launch.**
Right-click **轻影** in `Applications` → **Open** → confirm **Open** once (or approve it in **System Settings → Privacy & Security**).

**Q2: Click ripples / auto-zoom or clipboard double-click paste aren't working on macOS.**
Enable **Accessibility** for **轻影** in **System Settings → Privacy & Security → Accessibility**. Routine ~16 MB in-app incremental updates preserve this permission automatically; after a manual reinstall, toggle the switch off and back on once.

**Q3: Does anything leave my computer?**
No. OCR, auto-redaction, clipboard history, pins, and media conversion run 100% locally. Update checks only read the public [`updates.json`](../../updates.json) manifest and verify SHA-256 checksums.

**Q4: How do I share my setup across machines or teammates?**
Open **Settings** and use **Export Team Config** to save a tiny JSON file containing annotation styles, toolbar order, redaction rules, and mockup templates.

---

## 6. Companion Tool

- **QingJian (轻键) v2.2.0**: Direct `Space + 1/2/3` IME & sub-mode switching, per-app bindings with auto-memory, and `Space + Letter` app launcher — [Explore QingJian](../qingjian/README.en.md) · [Changelog](../qingjian/CHANGELOG.en.md)
