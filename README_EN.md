# Action Taimanin Offline Server & Bilingual Launcher

[English](#overview) | [简体中文](README.md)

> **Free Notice**: This project is completely free. If you paid for it, request a refund immediately and report the seller!  
> Official Repository: https://github.com/weishaaaa/ActionTaimanin-Offline-Server

---

## Overview
An offline local server and standalone bilingual desktop launcher for the Steam version of *Action Taimanin*. **This project has been fully fixed and is ready to play.** All save data is stored locally inside the launcher's portable `saves/` directory, and closing the launcher automatically restores direct access to the official servers.

## Downloads (Releases)
Go to the [Latest Release](https://github.com/weishaaaa/ActionTaimanin-Offline-Server/releases/latest) and download both archives:
1. **`ActionTaimanin-Offline-Server-v1.2.10.zip`** — Complete Offline Server package (clean 0-account setup, includes standalone save extractor)
2. **`ActionTaimanin-Launcher-v1.2.8.zip`** — Standalone Desktop Launcher (live English / Chinese UI switching + portable `saves/` folder)

## Quick Start
1. Extract both archives anywhere on your PC — fixed folder paths are no longer required.
2. Launch `ActionTaimanin启动器.exe` from the launcher folder (administrator permission is requested only to route local traffic while running and restore it upon exit). The launcher automatically scans your drives and locates the server folder.
3. Click the language toggle in the top-right corner of the launcher to switch the interface to English at any time.
4. Click **Start Local Server**, then start *Action Taimanin* from Steam to create a new account and play.
5. When done, click **Stop Local Server** or close the launcher to automatically return to the official servers.

## Portable Saves & Legacy Save Extractor
- Player saves and backups are stored in **`saves/private_server.db`** inside the launcher folder, completely separated from the server folder.
- You can freely replace the server folder without touching your saves, or copy the `saves/` folder into any new launcher installation (or use **Import Save** in the launcher).
- For legacy saves from `v1.2.0`–`v1.2.3` or earlier builds, run the included standalone `旧存档提取器.exe` from any folder on your PC to scan and migrate your old save into the launcher's `saves/` folder without data loss.

## Launcher Features
- **Server Control**: Auto-scan server locator, one-click start/stop, save import/folder shortcuts, and automatic network restoration on exit.
- **Account Management**: Create, view, and switch local save accounts.
- **Save Editor & In-Game Mail**: Edit currencies, warehouse items, characters (level, awakening, skill points, affinity, costumes), weapons, supporters (including one-click Max All Owned Supporters for Supporter Formations), magatamas (Water Art & Wind Art one-click maxed presets), crests/badges, and deliver custom in-game mail.
- **Built-in Updater**: Check for new GitHub releases with multi-mirror fallback while safely preserving your `saves/` directory.
