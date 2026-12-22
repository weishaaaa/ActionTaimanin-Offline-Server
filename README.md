# Action Taimanin 本地离线服务端与双语启动器

[简体中文](#简体中文) | [English](README_EN.md)

> **免费声明**：此项目完全免费，如果你付费获取此项目，请立即退款并举报卖家！  
> 官方唯一发布地址：https://github.com/weishaaaa/ActionTaimanin-Offline-Server

---

## 简体中文

### 项目简介
本项目为 Steam 版《Action Taimanin（对魔忍动作版）》的本地离线服务端与独立桌面启动器。**本项目已完成修复，可正常游玩**，存档独立保存在本地，关闭启动器后自动恢复官服网络，不影响正常连接官服。

### 下载文件（Releases）
请前往 [Releases 页面](https://github.com/weishaaaa/ActionTaimanin-Offline-Server/releases/latest) 下载以下两个压缩包：
1. **`ActionTaimanin-Offline-Server-v1.2.10.zip`** — 本地服务端完整包（零初始账号，附带通用单文件 `旧存档提取器.exe`）
2. **`ActionTaimanin-Launcher-v1.2.8.zip`** — 独立桌面启动器（内置简体中文 / English 界面实时切换与独立 `saves/` 存档目录）

### 使用步骤
1. 将上述两个压缩包解压到电脑**任意磁盘目录**（无需强制放在同一路径或固定目录名）。
2. 双击运行启动器目录中的 `ActionTaimanin启动器.exe`（需要管理员权限以配置本机网络引导，关闭后自动还原）。启动器会自动全盘扫描并定位本地服务端。
3. 如需英文界面，点击启动器右上角的语言切换按钮即可实时切换为 English。
4. 在启动器中点击「启动本地私服」，再从 Steam 启动游戏即可新建账号开始游玩。
5. 游玩结束后点击「停止本地私服」或直接关闭启动器，本机网络将自动恢复至官服直连。

### 独立存档与旧档迁移
- 玩家存档与自动备份均独立保存在启动器目录的 **`saves\`** 文件夹内（`saves\private_server.db`）。
- 手动更换新版服务端时，直接替换服务端目录即可，存档自动继承；手动更换新版启动器时，将旧启动器中的 `saves` 文件夹复制到新启动器目录即可，或在启动器内点击「导入旧存档」。
- 如果你此前使用的是 `v1.2.0`~`v1.2.3` 或更早版本的旧存档，可以直接运行服务端包内附带的 **`旧存档提取器.exe`**（可放到桌面或电脑任意位置运行），自动全盘扫描旧存档并一键无损迁移至启动器的 `saves/` 目录。

### 启动器内置功能
- **服务端控制**：自动全盘扫描定位服务端、一键启停、查看运行状态、打开/导入独立存档，停服自动恢复官服连接。
- **账号管理**：查看与切换本地存档账号。
- **资源与装备编辑**：编辑货币、仓库道具、角色（等级/突破/技能点/亲密度/服装）、武器、辅助（支持已有辅助一键满配，快速开启辅助阵型）、勾玉（支持水遁之力/风遁之力一键极品满配）、纹章，以及发送游戏内补给邮件。
- **自动检查更新**：支持手动或开机自动检查 GitHub 新版本并更新，多镜像源自动兜底，更新全程保护 `saves/` 本地存档。

---

## English

> **Free Notice**: This project is completely free. If you paid for it, request a refund immediately and report the seller!  
> Official Repository: https://github.com/weishaaaa/ActionTaimanin-Offline-Server

### Overview
An offline local server and standalone bilingual desktop launcher for the Steam version of *Action Taimanin*. **This project has been fully fixed and is ready to play.** All save data is stored locally in a portable `saves/` folder inside the launcher directory, and official server connectivity is automatically restored once the launcher is closed.

### Downloads (Releases)
Download the two packages from the [Latest Release](https://github.com/weishaaaa/ActionTaimanin-Offline-Server/releases/latest):
1. **`ActionTaimanin-Offline-Server-v1.2.10.zip`** — Complete Offline Server package (clean 0-account setup, includes portable save extractor tool)
2. **`ActionTaimanin-Launcher-v1.2.8.zip`** — Standalone Desktop Launcher (live Chinese / English UI switch + portable `saves/` folder)

### Quick Start
1. Extract both archives anywhere on your PC (no fixed path or adjacent folder layout required).
2. Run `ActionTaimanin启动器.exe` inside the launcher folder (administrator privileges are required to route local traffic and restore it automatically on exit). The launcher automatically scans your PC to locate the server folder.
3. Click the language toggle button in the top-right corner of the launcher at any time to switch between English and Chinese.
4. Click **Start Local Server**, then launch the game via Steam to create a new account and play.
5. Click **Stop Local Server** or close the launcher when finished — your network settings automatically revert to the official servers.

### Portable Saves & Legacy Migration
- Your save database and automatic backups live inside the launcher's **`saves/`** folder (`saves/private_server.db`).
- Replacing the server folder leaves your saves untouched. When replacing the launcher manually, simply copy your `saves/` folder into the new launcher directory or click **Import Save** in the launcher.
- To migrate legacy saves from `v1.2.0`–`v1.2.3` or earlier versions, run the standalone `旧存档提取器.exe` included in the server package from anywhere on your PC to automatically find and migrate your save into the launcher's `saves/` folder.

### Launcher Features
- **Server Control**: Auto-scan server discovery, one-click start/stop, portable save folder controls, and automatic official server restoration.
- **Account Switcher**: Manage and switch between local accounts.
- **Save Editor & Mail**: Edit currencies, warehouse items, characters (level, awakening, skill points, affinity, costumes), weapons, supporters (including one-click Max All Owned Supporters for Supporter Formations), magatamas (Water Art / Wind Art one-click maxed presets), crests/badges, and send in-game supply mail.
- **Auto Updater**: Check and apply server/launcher updates from GitHub with multi-mirror fallback while strictly preserving `saves/`.
