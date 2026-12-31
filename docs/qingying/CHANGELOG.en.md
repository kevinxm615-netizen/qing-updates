[English](CHANGELOG.en.md) · [简体中文](CHANGELOG.md) · [Back to QingYing Guide](README.en.md) · [Releases Hub](../../README.en.md)

# QingYing · Version History & Changelog

Complete release history for **QingYing (轻影)** from `v1.6.4` to the latest version.

---

## v1.7.10 (2026-12-31) · [GitHub Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.10)

- **Important note for Windows users**: Builds prior to `v1.7.10` ship the legacy updater whose "Restart & Update" button may not respond. Please manually download and extract `QingYing-1.7.10-win-x64.zip` over your existing folder once; all future updates will then patch and restart automatically in-app.
- **Fixed Windows in-app update restart**: Switched physical `app.asar` checks and staging to `original-fs` (preventing false `EACCES` / unnecessary UAC prompts on portable folders), upgraded `apply-update.ps1` to UTF-8 BOM + JSON config with child-process waiting, 20×250ms copy retries, `.bak` rollback, and logging, and ensured fast teardown of tray & windows with an `app.exit(0)` watchdog.
- **Fixed update alert drag-region click swallowing & Settings button**: Scoped `-webkit-app-region: drag` strictly to the header bar, surfaced all install errors to the UI, and changed the Settings page action to trigger restart directly when ready.
- **Includes all `v1.7.9` Windows fixes**: Pinned image drag no longer auto-enlarges, video capture no longer intermittently turns black, and taskbar Calendar/menus stay open on capture.

## v1.7.9 (2026-12-31) · [GitHub Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.9)

- **Fixed Windows pinned desktop image auto-enlarging on drag**: Upgraded the native Win32 helper with Per-Monitor-V2 DPI awareness and `SetWindowPos(SWP_NOSIZE)` dragging to eliminate cumulative DPI rounding growth (125% / 150% / 175%); locked canonical dimensions, ignored accidental wheel ticks while dragging, and bundled the versioned script inside `app.asar` so incremental in-app updates deliver it automatically.
- **Fixed intermittent black video frames on Windows capture**: Disabled `WDA_EXCLUDEFROMCAPTURE` on the Windows capture overlay to avoid DWM/MPO conflicts over hardware-accelerated video playback, and added a 16×16 black-frame detection retry guard.
- **Fixed Windows taskbar Calendar, Start Menu & context menus collapsing on capture**: Switched Windows frozen screenshot and OCR translate modes to capture-before-reveal with post-paint presentation, and ensured fullscreen capture only hides the workbench when focused.

## v1.7.8 (2026-12-31) · [GitHub Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.8)

- **Hardened cross-platform update delivery**: Added domestic mirror manifest fallback, raised per-mirror timeout to 8s with automatic retries, fixed Windows transparent update window reveal stalls (and only records cooldown once actually shown), added stale checks on reopen/wake/unlock, and added a compact update pill in the main workbench header.
- **Fixed screenshot text drift, resize math & universal double-click**: Added capture-phase `mouseup`/`blur` guards and drag deadzones so clicking text never sticks to the cursor; eliminated first-pixel padding jumps and 45° scaling jumps, added 4 corner inline resize handles, and enabled double-clicking blank area to finish captures under any active tool.
- **Interactive mouse resizing for Zoom Callout**: Magnified popup frames now resize smoothly via all 8 handles (up to `5.0×`, anchoring the opposite edge/corner), and source rectangles resize via all 4 corners.
- **Fixed post-unlock desktop pin drag lag**: Switched pin dragging to 120Hz main-process OS-cursor polling (immune to Chromium `rAF` occlusion throttling) and refreshed visible pins after wake, unlock, or display changes without stealing focus.
- **Fixed Step Stitch caption truncation & Chinese IME input**: Removed the 2-line cap and ellipsis truncation so wrapped and explicit multi-line captions render in full across vertical and horizontal layouts; switched to IME-safe controlled fields and activated macOS focus binding so Chinese input works reliably.

## v1.7.7 (2026-12-26) · [GitHub Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.7)

- **Added cross-platform Launch at Login setting & tray toggle**: Available under Settings → General and the menu bar / system tray menu. Launches silently to the background on sign-in without popping the workbench; on Windows, uses per-user registry run entry (no UAC needed) and auto-updates the path if a portable folder is moved.
- **Fixed screenshot text re-editing & partial selection on macOS & Windows**: Stopped click/drag event bubbling inside the inline text editor from accidentally committing/closing the box, removed repeated forced `select()` calls, added exact CJK/ASCII & multiline click-to-caret placement, enabled native drag selection, and synced the editor's font metrics with the edited annotation.

## v1.7.6 (2026-12-24) · [GitHub Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.6)

- **Customizable first-level outer capture toolbar**: Drag-and-drop to reorder primary screenshot tools and quick actions, and insert custom `|` dividers to organize groups. The right-side completion/confirm controls and all secondary menus remain fixed for consistent muscle memory.
- **Fixed tray "Check for Updates…" silent feedback bug**: Manually clicking Check for Updates from the macOS menu bar or Windows system tray now displays a clear native dialog when already up-to-date or when an error occurs (instead of relying on OS notifications that can be silently suppressed), with a direct shortcut to GitHub Releases.

## v1.7.5 (2026-12-24) · [GitHub Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.5)

- **In-app progress-bar downloads with SHA-256 verification**: Queries multiple CDN mirrors in parallel for the freshest release manifest, downloads updates with streaming progress, verifies SHA-256, and automatically restarts after applying the update.
- **macOS incremental hot-patching**: Routine updates download only an ~15.7 MB `app.asar.gz` patch and preserve Screen Recording and Accessibility permissions.
- **Unified GitHub Releases distribution**: All releases moved cleanly to GitHub Releases with zero telemetry and no external vendor links.

## v1.7.4 (2026-12-23)

- Rebuilt scrolling long-capture stitching algorithm to eliminate duplicate frames and ghosted floating buttons.
- Added shortcut-triggered selected-text translation in Quick Translate without polluting clipboard history.
- Fixed pin window `Esc`/close and scrolling capture completion unexpectedly bouncing back to the main workbench.
- Fixed Chinese filename encoding issues inside the Windows `.zip` archive (UTF-8 flag enabled).

## v1.7.3 (2026-12-21)

- Rebuilt cross-platform double-click clipboard paste focus restoration (native in-process activation on macOS with Accessibility guide; hidden-window filtering on Windows).
- Fixed annotation rectangle border color changes failing to persist across captures.
- Fixed double-clicking to finish a screenshot failing when annotations already existed in the selection.
- Fixed macOS `F2` / `F3` shortcut recording for screen/GIF capture and added an `F1–F12` quick-picker bar.

## v1.7.2 (2026-12-21)

- **Added Quick Translate & Offline OCR floating window**: `⌥⇧S` / `Alt⇧S` captures a region for instant offline OCR + multi-engine translation; `⌥⇧T` / `Alt⇧T` opens a blank frosted input translator. Includes hover tooltips, `Esc`/blur dismiss, and pin-on-top.
- **Major desktop pin upgrade**: Added adjustable default corner radius (0–20px), vivid emerald default border, frosted hover quick-menu (opacity, re-annotate, copy, reset zoom, OCR translate), 60fps cursor-anchored wheel zoom, zero-blank capture-to-pin reveal, and fixed the Windows top white-bar artifact.
- **Recording / GIF live annotation & countdown**: Added 3s/5s countdown, live keystroke HUD, click effects, and `Shift`-drag live rectangle/arrow/pen drawing during recording, with seamless zero-blank countdown transition and instant post-stop preview card.
- **Step Stitch & cross-platform polish**: Added mouse-wheel zoom inside Step Stitch preview, upgraded the underlying runtime engine, and polished Windows light/dark workbench styling.

## v1.7.1 (2026-12-19)

- **Full light/dark theme support in Step Stitch preview**: Fixed right-hand tool panel and bottom toolbar styling to follow the active theme cleanly.
- **Added Storage & Cache Manager**: Inspect per-module cache usage, safely clear caches in one click, and configure retention limits for recordings, clipboard images, stitch originals, and pin history.
- **Refined Settings UI & compact workbench**: Upgraded Settings with minimal vector sidebar icons and balanced fluid spacing; adjusted default workbench window size to `1080×700`.

## v1.7.0 (2026-12-19)

- **Re-editing for all annotations & single-`Esc` exit**: Every annotation element can now be reselected, moved, resized, and double-clicked to edit; text boxes auto-fit width, callouts support crisp white outlines, and a single `Esc` exits capture immediately.
- **Text-only OCR & 5 graphic mosaic styles**: Mosaic now supports `All / Text Only` scope and Pixel, Blur, Dot, Heart, and Flag styles; secondary menus switched to clear visual icons including an updated Spotlight icon.
- **Drag-first frosted recording bar & feature labels**: Video and GIF recording now show a crosshair immediately so you drag-select first, then display a frosted control bar. All floating menus share a unified frosted glass finish while unique features (Redact, Auto-Redact, Step Stitch) keep concise labels.
- **Custom single-key tool shortcuts & Step Stitch guidance**: All 16 outer tools and quick actions support customizable single-letter shortcuts; Step Stitch gained clearer onboarding prompts and a prominent finish button; mockup beautification moved under `More` with live preview.
- **Native clipboard typography**: Bundled offline Open Sans + PingFang font stack with refined sizing, line height, multiline wrapping, and crisp antialiasing.

## v1.6.9 (2026-12-19)

- Upgraded instant capture launch & recording card: zero-blackout crosshair overlay, light-theme magnifier/color picker, bottom-left shortcut legend, centered frosted Video/GIF setup card, and clean `Esc` return to the previous app.
- Rebuilt inline text annotation and offline capture toolkit: WYSIWYG text box (fonts, plain/solid/outline styles, color swatches/RGB/eyedropper, size slider & live resize), callout bubbles, emoji stickers, offline OCR, watermark, corner-radius slider, and direct capture-to-recording switch.
- Refined frosted clipboard history with real source app icons, 16px rounded blur panel, locked border thickness on pin zoom, streamlined top navigation, and stronger Windows focus restoration.

## v1.6.8 (2026-12-18)

- Streamlined the outer capture toolbar into a compact icon-first bar with hover labels and shortcut hints.
- Fixed file drag-and-drop on Converter and Stitch tabs being hijacked to the Capture tab on both platforms.

## v1.6.7 (2026-12-18)

- Fixed Windows offline OCR auto-redaction compatibility with WinRT runtimes and surfaced clear error hints.
- Improved ID card and Chinese label recognition tolerance, including spaced characters and 15/18-digit ID formats.

## v1.6.6 (2026-12-18)

- Added adaptive large typography for Step Stitch with 4 live size presets (Compact / Standard / Large / XL).
- Upgraded pin windows with soft, unclipped drop shadows and 4 shadow/radius presets via context menu or `S`.

## v1.6.5 (2026-12-18)

- Significantly accelerated app wakeup, overlay launch, and dragging across macOS and Windows.
- Added smart hover window-snapping, one-key fullscreen selection, fixed direct text typing, and added single-key `D` pinning.
- Introduced outer Step Stitch & Plain Mobile Stitch (`⌘⇧6` / `Ctrl⇧6`) with multi-select history import and send-to-annotate flow.
- Refined borderless pin styling, automatic reveal of exported recording folders, and a categorized left sidebar in Settings.

## v1.6.4 (2026-12-18)

- Improved native Windows experience with crisp app icons, single-instance activation, tray wakeup, and automatic software-rendering fallback for incompatible GPUs.
