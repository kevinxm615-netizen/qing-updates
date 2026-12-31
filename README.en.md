[简体中文](README.md) · [English](README.en.md)

# QingYing & QingJian · Official Releases & Docs Hub

Two free, focused desktop productivity utilities — **native on macOS (Apple Silicon) & Windows (x64)**, **100% local & offline, zero telemetry**.

---

## Overview

| App | Latest Version | Summary | Product Guide | Changelog | Promo Video | Download |
| --- | --- | --- | --- | --- | --- | --- |
| **QingYing (轻影)** | `v1.7.10` | Screenshot & annotation, scrolling capture, offline OCR auto-redaction, auto-zoom screen recording / GIF, desktop pins, clipboard history, quick translate & media converter | [English](docs/qingying/README.en.md) · [中文](docs/qingying/README.md) | [Changelog](docs/qingying/CHANGELOG.en.md) · [中文](docs/qingying/CHANGELOG.md) | [Watch 1080p](https://github.com/kevinxm615-netizen/qing-updates/releases/download/media-assets/QingYing-Product-Showcase.mp4) | [v1.7.10 Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingying-v1.7.10) |
| **QingJian (轻键)** | `v2.2.0` | Direct `Space + 1/2/3` IME & sub-mode switching, per-app bindings with auto-memory, and `Space + Letter` app launcher | [English](docs/qingjian/README.en.md) · [中文](docs/qingjian/README.md) | [Changelog](docs/qingjian/CHANGELOG.en.md) · [中文](docs/qingjian/CHANGELOG.md) | [Watch 1080p](https://github.com/kevinxm615-netizen/qing-updates/releases/download/media-assets/QingJian-Product-Showcase.mp4) | [v2.2.0 Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingjian-v2.2.0) |

---

## Quick Downloads

### QingYing (轻影) v1.7.10

- **macOS (Apple Silicon)**: [QingYing-1.7.10-macOS-arm64.dmg](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingying-v1.7.10/QingYing-1.7.10-macOS-arm64.dmg) (subsequent updates download an ~4.5 MB in-app incremental patch and keep macOS permissions intact)
- **Windows (x64 Portable)**: [QingYing-1.7.10-win-x64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingying-v1.7.10/QingYing-1.7.10-win-x64.zip) (**Pre-`v1.7.10` Windows users: please manually download and overwrite once**; future updates will then patch and restart automatically in-app)

### QingJian (轻键) v2.2.0

- **macOS (Apple Silicon)**: [QingJian-2.2.0-macOS-arm64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-macOS-arm64.zip) (frozen thin host + dynamic runtime architecture — future updates are ~0.8 MB and permanently preserve Accessibility TCC)
- **Windows (x64 Installer · Recommended)**: [QingJian-2.2.0-win-x64-Setup.exe](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Setup.exe) (self-contained, no .NET install required; supports silent in-app upgrade)
- **Windows (x64 Portable)**: [QingJian-2.2.0-win-x64-Portable.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Portable.zip)

---

## Showcase Videos

| QingYing Showcase (Bright Theme · 1080p) | QingJian Showcase (1080p) |
| --- | --- |
| [![QingYing Product Showcase](docs/media/qingying/video-cover.png)](https://github.com/kevinxm615-netizen/qing-updates/releases/download/media-assets/QingYing-Product-Showcase.mp4) | [![QingJian Product Showcase](docs/media/qingjian/video-cover.png)](https://github.com/kevinxm615-netizen/qing-updates/releases/download/media-assets/QingJian-Product-Showcase.mp4) |

---

## Repository & Privacy

- Hosts only the read-only release manifest ([`updates.json`](updates.json)), bilingual documentation, split version changelogs, and official GitHub Release binaries.
- Clients perform read-only manifest checks across CDN mirrors with GitHub Raw fallback and enforce strict **SHA-256 verification** before installing any update.
- **Zero telemetry, zero cookies, zero uploaded user data.** All captures, OCR, redaction rules, clipboard history, pins, IME states, and configurations stay strictly on your local device.
