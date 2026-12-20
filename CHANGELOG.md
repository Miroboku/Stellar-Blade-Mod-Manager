# Changelog

## v1.0.0 (2026-12-20)

Initial public release of **Stellar Blade Mod Manager**.

### Highlights
- **Mod Management:** Automatic classification & deployment for `~mods`, `LogicMods`, `CNS`, and `UE4SS` (Lua / C++) mods.
- **Archives & Batch Install:** Native `.zip` / `.7z` (`7za.exe`) and `.rar` (`node-unrar-js`) extraction, multi-select & drag-and-drop batch installs, `.pak/.ucas/.utoc` companion grouping, and SHA-256 duplicate detection.
- **Variant Selector (FOMOD-lite):** Detects conflicting variant subfolders in archives and lets you pick the variant to install.
- **Conflicts & Load Order:** Priority reordering (`↑ / ↓`), conflict winner/loser indicators, and automatic file restoration on disable/delete/reorder.
- **Deployment Modes:** `Copy` (safe default) and `Hardlink` (zero extra disk space).
- **Nexus Mods Integration:** In-app GraphQL v2 browser with sorting, filters, pagination, grouped file modal, batched update checks, encrypted API key storage (`safeStorage`), download progress bar, and `nxm://` support.
- **RE-UE4SS 3.1.0-6 Tools:** One-click GitHub installer, Stellar Blade Safe Preset (`FText_Constructor.lua` fix, `dx11`, no hot-reload, dev mods disabled), log viewer, and safe uninstall keeping `ue4ss/Mods`.
- **Modern UI & UX:**
  - Strict 1-to-1 Eve portrait app icon & tray emblem.
  - **Stellar Blade HUD** and **Material You (Pixel)** themes with Dark/Light mode and dynamic seed color (Zero-FOUC).
  - **Bento Grid** Home dashboard, right-side **Inspector Drawer**, **List / Grid** switcher, **Stellar Blade category filters**, **Command Palette (`Ctrl+K`)**, skeleton loaders, and **System Tray** controls.
  - Full **English** and **Ukrainian** localization.
- **Safety & Backups:** Steam/game running detection, save/settings/snapshot backups with auto pre-restore backup, Zip Slip protection, and diagnostics/error logs inside Settings.
