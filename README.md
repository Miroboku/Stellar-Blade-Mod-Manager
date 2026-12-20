<p align="center">
  <img src="./assets/banner.png" alt="Stellar Blade Mod Manager Banner" width="100%" />
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.uk.md">Українська</a>
</p>

<p align="center">
  <a href="https://github.com/Miroboku/Stellar-Blade-Mod-Manager/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.0.0%20Portable%20(.exe)-38BDF8?style=for-the-badge&logo=windows" alt="Download v1.0.0" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A?style=for-the-badge" alt="Platform" />
  <img src="https://img.shields.io/badge/Game-Stellar%20Blade%20(Steam)-F5C451?style=for-the-badge" alt="Game" />
  <img src="https://img.shields.io/badge/License-Proprietary%20Freeware-64748B?style=for-the-badge" alt="License" />
</p>

A sleek, modern desktop mod manager built specifically for **Stellar Blade** (Steam AppID `3489700`).  
Manage `~mods`, `LogicMods`, `CNS` nanosuits, and `UE4SS` (Lua / C++) mods safely with automatic conflict resolution, variant selection, Nexus Mods integration, save backups, and dual UI themes.

---

## ✨ Key Features

- **Smart Archive & Batch Installer** — Drag & drop one or multiple `.zip`, `.7z`, `.rar`, `.pak`, `.ucas`, `.utoc` files or folders. Automatically classifies `~mods`, `LogicMods`, `CNS`, `UE4SS Lua/C++`, filters junk docs/images, groups `.pak/.ucas/.utoc` companions, and skips duplicates via SHA-256 fingerprinting.
- **Variant Selector (FOMOD-lite)** — Automatically detects conflicting variant subfolders inside archives and prompts you to choose which version to install.
- **Load Order & Conflict Resolution** — Priority-based ordering (`↑ / ↓`) where the top mod wins conflicts. Toggling, reordering, or deleting a winning mod cleanly restores the next active mod's files.
- **Copy & Hardlink Deployment** — Switch between safe `Copy` mode and zero-extra-space `Hardlink` mode in Settings.
- **In-App Nexus Mods Browser** — Browse mods via Nexus GraphQL v2 with sort presets (**Most Downloaded**, **Most Endorsed**, **New**, **Updated**), advanced filters (author, downloads, endorsements, SFW/18+), grouped file selector, batched **Check Updates** alerts, and encrypted API key storage (`safeStorage`) with `nxm://` support.
- **RE-UE4SS 3.1.0-6 One-Click Setup & Safe Preset** — Install UE4SS straight from GitHub, apply the **Stellar Blade Safe Preset** (`FText_Constructor.lua` crash fix, `dx11`, hot-reload disabled, noisy dev mods turned off), view logs, and safely uninstall while keeping your `ue4ss/Mods`.
- **Inspector Drawer, Grid / List Views & Categories** — Right-side drawer with cover art, editable metadata (name, author, version, category, tags, notes), conflict breakdown, and full file list. Filter by Stellar Blade categories (`Nanosuits`, `Hairstyles`, `Accessories`, `Face / Body`, `Weapons`, `Gameplay`, `UI`, `UE4SS`, `Other`).
- **Dual Themes (Zero-FOUC)** — Switch instantly between **Stellar Blade HUD** and **Material You (Pixel)** with Dark/Light modes and dynamic palette generation from any seed color.
- **Power-User Extras** — **Bento Grid** Home dashboard, **Command Palette (`Ctrl+K`)**, **Mod Sets (Presets)**, **Test Without Mods** mode, **Save Backups** (with auto pre-restore safety backup), **System Tray** controls, and full **English / Ukrainian** localization.

---

## 📸 Screenshots

| Home — Bento Grid Dashboard | Mods — Management & Load Order |
| :---: | :---: |
| ![Home Dashboard](./assets/screenshots/home.png) | ![Mods Manager](./assets/screenshots/mods.png) |

| Settings — Material You (Coral Red) & System Tray |
| :---: |
| ![Settings & Theme](./assets/screenshots/settings.png) |



---

## 🔑 How to Connect Nexus Mods & Download Directly

You can browse all **Stellar Blade** mods right inside the **Nexus Mods** tab and download them straight into your manager using your **Personal API Key**.

1. Sign in to [Nexus Mods](https://www.nexusmods.com/stellarblade) in your browser.
2. Open your **API Keys** settings:
   - Classic page: [nexusmods.com/users/myaccount?tab=api](https://www.nexusmods.com/users/myaccount?tab=api) *(same link as the **Get API Key** button inside the app)*
   - New page: [next.nexusmods.com/settings/api-keys](https://next.nexusmods.com/settings/api-keys)
3. Scroll down to **Personal API Key** and click **Request an API Key** (if you don't have one yet), then **Copy** your key.
4. Open **Stellar Blade Mod Manager → Nexus Mods**, paste the key into the **Paste Nexus Personal API Key to download...** field, and click **Connect**.
5. Pick any mod and click **Install** to choose a file (`MAIN`, `UPDATE`, `OPTIONAL`, `OLD_VERSION`):
   - **Nexus Premium account:** downloads and installs directly in **1 click** inside the manager with a live progress bar.
   - **Free Nexus account:** clicking **Install** opens the file page in your browser — click **Slow Download** and the manager automatically catches the `nxm://` link, downloads, and installs the mod.

> **Security:** Your API key is stored locally using **OS-level encryption** (Electron `safeStorage` / Windows DPAPI) and is never shared with any third-party server. Never post or share your Personal API Key publicly.

---

## 🧩 Supported Mod Types

| Type | Typical files | Notes |
| :--- | :--- | :--- |
| **`~mods`** | `.pak` + `.ucas` + `.utoc` | IoStore replacer mods (outfits, hair, textures). Companions are grouped automatically. |
| **`LogicMods`** | `.pak` (+ `.ucas` / `.utoc`) | Blueprint mods loaded by UE4SS. |
| **`CNS`** | Nanosuit `.json` presets | Custom Nanosuit System outfits by DekitaRPG. |
| **`UE4SS Lua / C++`** | `Scripts/main.lua`, `.dll` | Script and native mods for RE-UE4SS. |

## 🖥️ Requirements

- Windows 10 / 11 (x64)
- **Stellar Blade** (Steam version)
- Optional: a free or Premium **Nexus Mods** account for in-app downloads
- Optional: **RE-UE4SS** for `LogicMods` and Lua / C++ mods (can be installed from the app)

---

## ⬇️ Download & Installation

1. Go to the [**Releases**](https://github.com/Miroboku/Stellar-Blade-Mod-Manager/releases/latest) page.
2. Download **`Stellar.Blade.Mod.Manager.1.0.0.exe`** (Windows 10/11 x64 portable — no installation required).
3. Run the executable. Your Steam installation of **Stellar Blade** is detected automatically (or pick your folder manually in **Home / Settings**).
4. Optional: Open **Nexus Mods** tab and paste your Personal API Key to enable downloads (`nxm://` or 1-click Premium).

> **Note on Windows SmartScreen:** Because this independent community release is currently unsigned, Windows Defender SmartScreen may display an *"Unknown publisher"* prompt on first run. Click **More info → Run anyway** if you downloaded the file directly from this official GitHub Releases page.

---

## 🛠️ Troubleshooting

- **Game crashes after installing mods?** Use **Test Without Mods** to check if a mod is the cause, then re-enable mods one by one.
- **A mod doesn't seem to apply?** Open the **Inspector Drawer** and check the conflict breakdown: a higher-priority mod may be overriding its files.
- **UE4SS mods crash on startup?** Apply the **Stellar Blade Safe Preset** from the UE4SS tools.
- **Changes not taking effect?** Close the game before installing, toggling, or reordering mods. The manager detects when Steam or the game is running.
- **Need to report a bug?** Diagnostics and error logs are available in **Settings**.

---

## 🔗 Inspiration, Tools & Credits

This repository distributes **only the compiled release and public documentation**. The software was built using and inspired by the following projects:

- **UI & Workflow Inspiration:** [KintaroModding/uemodmanager](https://github.com/KintaroModding/uemodmanager)
- **Interface Reference:** [Phantom Blade Zero Mod Manager (Nexus Mods)](https://www.nexusmods.com/phantombladezero/mods/2)
- **UE4SS for Stellar Blade:** [Chrisr0/RE-UE4SS (v3.1.0-6)](https://github.com/Chrisr0/RE-UE4SS/releases/tag/3.1.0-6)
- **CNS — Custom Nanosuit System:** [DekitaRPG — Nexus Mods #1496](https://www.nexusmods.com/stellarblade/mods/1496?tab=description)
- **Nexus Mods API:** [Nexus Mods](https://www.nexusmods.com/stellarblade) (GraphQL v2 & REST v1)
- **Core Technologies:** Electron, React, TypeScript, Tailwind CSS, Lucide Icons, 7-Zip (`7zip-bin`), `node-unrar-js`
- **AI Assistance:** Claude (Anthropic) and Gemini

Full third-party license notices are listed in [NOTICE.md](./NOTICE.md).

---

## ⚖️ License & Usage Terms

**© 2026 Miroboku — All Rights Reserved.**  
Distributed as **Closed-Source Freeware** for personal, non-commercial use.

- ✅ **Allowed:** Download, install, and use the official binary personally for free.
- ❌ **Not allowed:** Copying, redistributing modified or unofficial builds, claiming authorship, impersonating the original author, reverse engineering, or selling this software.

See [LICENSE](./LICENSE) and [NOTICE.md](./NOTICE.md) for full legal terms.

---

## ⚠️ Disclaimer

**Stellar Blade** is a registered trademark of **SHIFT UP Corporation** and **Sony Interactive Entertainment**.  
This is an independent, unofficial community tool and is not affiliated with or endorsed by SHIFT UP, Sony, Valve (Steam), or Nexus Mods.  
The software is provided **"AS IS"** without warranty of any kind. Always keep backups of your save files before modifying your game.

---

<p align="center">
  Made by <strong>Miroboku</strong> · AI assistance: Claude and Gemini · <a href="./CHANGELOG.md">Changelog</a> · <a href="./NOTICE.md">Third-Party Notices</a>
</p>
