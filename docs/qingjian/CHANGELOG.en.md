[English](CHANGELOG.en.md) · [简体中文](CHANGELOG.md) · [Back to QingJian Guide](README.en.md) · [Releases Hub](../../README.en.md)

# QingJian · Version History & Changelog

Complete release history for **QingJian (轻键)** from `v2.0.0` to the latest version.

---

## v2.2.0 (2026-12-24) · [GitHub Release](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingjian-v2.2.0)

- **macOS Frozen-Host + Dynamic Runtime Hot-Update Architecture**: Separates the thin launcher host from the dynamic runtime library so future updates download only ~0.8 MB and apply cleanly on restart — **permanently preserving macOS Accessibility permissions** (includes automatic fallback to the bundled runtime after consecutive launch failures).
- **In-app progress-bar downloads with SHA-256 verification**: Both macOS and Windows query multiple mirrors in parallel, show live download progress, enforce SHA-256 verification before overwriting, and automatically handle Windows Installer (silent upgrade) vs Portable (in-place overwrite) flows.
- **Unified GitHub Releases distribution**: Removed external vendor identifiers from built-in presets and configs; strictly read-only with zero telemetry.

## v2.1.0 (2026-12-19)

- **Independent toggle for window-switch IME HUD**: Separate control for showing the input-method toast when switching into bound apps versus manual hotkey switches, accessible in both Settings and the menu bar / system tray.
- **6-step animated spotlight onboarding**: Visual demonstrations covering `Space + 1/2/3` direct switching, per-app binding & HUD toggles, tap-for-space vs hold-for-app-launch, and JSON config backup/migration. Skippable and replayable anytime.
- **One-click JSON config export / import**: Export versioned JSON backups and restore in either **Overwrite** or **Merge** mode (compatible with legacy `config.json`) for effortless machine migration and sharing.

## v2.0.0 (2026-12-18)

- **First cross-platform native release**: Native macOS (Swift) and Windows (.NET 8 / TSF + IMM32) editions sharing one consistent workflow.
- **Complete core feature set**: `Space + 1/2/3` direct IME & sub-mode targeting, per-app fixed bindings + auto-memory for unbound apps, single-tap `Shift` tracking, macOS CJK anti-desync engine, 0.10s fast-typing guard with key-release order detection, `Space + Letter` app launching, `0.5s` hold cheatsheet HUD, and app exclusion list.
