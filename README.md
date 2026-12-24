# Ziting Liang

Founder of **Whitent (白企)** and the **Azen** project. I design and build a
complete Linux desktop stack: the NVazen Linux distribution, its installer and
updater, the **NVDE** desktop environment, KDE Plasma components, and a suite
of first-party applications.


<img width="2560" height="1600" alt="Screenshot_20261128_212040" src="https://github.com/user-attachments/assets/652e6ae5-20ef-43ef-9425-de36c5721378" />  

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)  
[![Website](https://img.shields.io/badge/Website-azen.dev-darkblue)](https://azen.dev)  
[![GitHub](https://img.shields.io/badge/GitHub-AzenDev2026-black)](https://github.com/AzenDev2026)  
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-ISO%20download-yellow)](https://huggingface.co/datasets/kotlinazen/nvazen-iso)  

---

## The Azen Project

Azen is developed under **Whitent (白企)** and organized into three product lines.

| Product line | Description |
| --- | --- |
| **NVazen Linux** | An Arch-based Linux distribution (rolling and LTSC editions) with a Windows 11-inspired KDE Plasma desktop. |
| **NVDE** | A Wayland-only, Windows 11-style desktop environment built on KWin and Quickshell, with its own Task Panel, desktop layer, side panel and lock screen. |
| **AzenDynamic** | The software ecosystem that powers and extends NVazen: App Nap technology, terminal, settings shell, system tools and related applications. |

Main repository: [AzenDev](https://github.com/AzenDev2026/AzenDev) ·
AzenDynamic archive: [AzenDev/AzenDynamic](https://github.com/AzenDev2026/AzenDev/tree/main/AzenDynamic)

---

## NVDE 0.5.0

**NVDE** is a Wayland-only desktop environment that runs KWin directly and draws
its own QML shell with Quickshell. Version 0.5.0 adds a desktop layer with icons
and right-click file actions, a resizable Task Menu, a Phone/System side panel
powered by KDE Connect and live system info, and fixes icon and colour theme
inheritance for real logins.

[Source](https://github.com/AzenDev2026/NVDE) ·
[Website](https://azen.dev/nvde.html) ·
[0.5.0 release](https://github.com/AzenDev2026/NVDE/releases/tag/v0.5.0)

<img src="https://raw.githubusercontent.com/AzenDev2026/NVDE/main/docs/screenshots/01-desktop.png" alt="NVDE 0.5.0 desktop" width="760" />


---

## NVazen Linux

Current releases: **nvkzen 1 — 2026.12.22** (terminal live installer, 1.3 GB)
and **NVazen Linux LTSC 1 — 2026.12.12** (online installer edition).

The highlights below describe the LTSC 1 edition. nvkzen 1 is the lighter
terminal installer: Linux + Btrfs, a numbered Wi-Fi picker, and a full KDE
desktop after installation.

- Arch Linux base with **KDE Plasma 6.8** and the **Linux LTS kernel**
- **Complete KDE base desktop** out of the box — Dolphin, Konsole, Kate, Ark,
  Gwenview, Okular, kcalc, kio-extras and Firefox — plus the Azen app suite
- **Plasma Login** as the login manager (SDDM is no longer used)
- **NAAP** (New Architecture App Nap) engine for background power savings
- Privacy-first: no telemetry and no data collection
- First boot already has **desktop shortcuts, taskbar pins and start-menu
  favorites**, filtered to the apps that are actually installed
- Customized Plasma layout, themes, plasmoids and first-party applications
- UEFI-only installer; LTSC installs online (~2.4 GB ISO, ~5 GB installed).
  The rolling **2026.11.27** offline edition is still available

Links: [Website](https://azen.dev) ·
[Downloads](https://azen.dev/downloads) ·
[ISO on Hugging Face](https://huggingface.co/datasets/kotlinazen/nvazen-iso) ·
[Wiki](https://github.com/AzenDev2026/nvazen-wiki)

---

## Products

### Operating System and Core

| Product | Description | Repository |
| --- | --- | --- |
| **NVazen Linux** | Arch-based desktop distribution (rolling + LTSC long-term servicing editions) with a Windows 11-inspired experience | [AzenDev](https://github.com/AzenDev2026/AzenDev) |
| **NVazen Installer** | UEFI installer with a Bash core and a PyQt6 OOBE-style wizard. Rolling edition deploys the bundled payload offline; the LTSC edition installs a full KDE base desktop online | [nvazen-install_script](https://github.com/AzenDev2026/nvazen-install_script) |
| **NVazen Update** | System updater (CLI and GUI) that installs update packages distributed through GitHub Releases | [nvazen-update](https://github.com/AzenDev2026/nvazen-update) |
| **NVazen Settings** | Windows 11-style settings center for NVazen Linux (QML + C++) | [NVazenSettings](https://github.com/AzenDev2026/NVazenSettings) |

### Desktop Experience

| Component | Description | Repository |
| --- | --- | --- |
| **NAAP** | App Nap engine that freezes inactive applications through cgroup v2, with crash recovery and safety filtering | [NAAP](https://github.com/AzenDev2026/NAAP) |
| **NVDE** | Wayland-only desktop environment built on KWin and Quickshell: desktop layer, resizable Task Menu, Phone/System side panel, Task View, snap layouts and NVDE lock screen | [NVDE](https://github.com/AzenDev2026/NVDE) |
| **NVazenMenu** | Windows 11-style start menu for KDE Plasma, based on Fenestra Menu 11 | [NVazenMenu](https://github.com/AzenDev2026/NVazenMenu) |
| **Azen Search** | Windows 11-style search widget for the KDE Plasma panel (Plasma 6 plasmoid) | [azen-search](https://github.com/AzenDev2026/azen-search) |
| **Azen Notch** | iPhone Dynamic Island-style notch for the KDE Plasma top panel | [azen-notch](https://github.com/AzenDev2026/azen-notch) |
| **AzenView** | Windows-style virtual desktop task view for KDE Plasma | [AzenView](https://github.com/AzenDev2026/AzenView) |
| **Azen Sandbox** | Toy Windows Sandbox-style nested desktop with Wine support | [AzenSandbox](https://github.com/AzenDev2026/AzenSandbox) |

### Applications

| Application | Description | Repository |
| --- | --- | --- |
| **Azenium** | Lightweight QtWebEngine-based web browser with tabs, themes and a minimal new tab page | [azenium](https://github.com/AzenDev2026/azenium) |
| **DeepTerminal** | Native Qt terminal with PTY backend, tabs, split view, scrollback, search, IME input and styled prompts | [DeepTerminal](https://github.com/AzenDev2026/DeepTerminal) |
| **ArchiveManager** | Windows 11 Explorer-style file manager built on the Dolphin engine | [ArchiveManager](https://github.com/AzenDev2026/ArchiveManager) |
| **ProcManager** | Windows 11 Task Manager-style process and system monitor | [ProcManager](https://github.com/AzenDev2026/ProcManager) |
| **R4NS0M** | Fake ransomware simulator inspired by the Ransom entity from Roblox DOORS | [R4NS0M](https://github.com/AzenDev2026/R4NS0M) |
| **sysfetch** | System information tool with image output and customizable configuration | [sysfetch](https://github.com/AzenDev2026/sysfetch) |
| **GitPulse** | Git activity dashboard for the desktop (in development) | — |

### Web and Resources

| Resource | Description | Link |
| --- | --- | --- |
| **azen.dev** | Official NVazen / Azen website: downloads, news, documentation and community pages | [azen.dev](https://azen.dev) |
| **NVazen Wiki** | Project documentation, plans and fun facts | [nvazen-wiki](https://github.com/AzenDev2026/nvazen-wiki) |
| **Distro List** | Community-maintained distro list used on azen.dev | [distro-list](https://github.com/AzenDev2026/distro-list) |
| **Azen System Resources** | Build resources and data used to assemble the NVazen ISO | [Azen_sys.resource](https://github.com/AzenDev2026/Azen_sys.resource) |
| **NVazen ISO** | Release pointer and download information for current ISO images | [nvazen-iso](https://github.com/AzenDev2026/nvazen-iso) |

### Legacy Releases

- **Azen 11 LTS** (`11-lts.1H2609`) — end of life
- **Azen 7** (`R.1bsH2608`) — archived
- **Azen 5** (`rc-bs.1H2608`) — early release

---

## Technologies

- **Languages**: Python, C++, C, Bash, QML
- **GUI**: PyQt6 / Qt6, KDE Plasma widgets (plasmoids)
- **Systems**: Linux, systemd, D-Bus, cgroups v2
- **Build**: CMake, Make, archiso
- **Distribution**: Arch Linux / NVazen Linux

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=AzenDev2026&show_icons=true&theme=dark&title_color=6a5cff&icon_color=6a5cff&hide_border=true" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AzenDev2026&layout=compact&theme=dark&title_color=6a5cff&hide_border=true" alt="Top languages" />
</p>

---

## Links

- Whitent (白企): [github.com/Whitent2026](https://github.com/Whitent2026)
- Website: [azen.dev](https://azen.dev)
- NVDE: [azen.dev/nvde.html](https://azen.dev/nvde.html)
- Downloads: [azen.dev/downloads](https://azen.dev/downloads)
- ISO on Hugging Face: [kotlinazen/nvazen-iso](https://huggingface.co/datasets/kotlinazen/nvazen-iso)
- Wiki: [nvazen-wiki](https://github.com/AzenDev2026/nvazen-wiki)
- Email: zitingliang18@gmail.com

---

© 2026 Azen Project · Whitent
