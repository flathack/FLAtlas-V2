# FLAtlas

![Windows](https://img.shields.io/badge/Windows-Desktop-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Omarchy%20%2F%20Arch-1793D1?style=for-the-badge&logo=linux&logoColor=white)
![Freelancer](https://img.shields.io/badge/Freelancer-Modding-00A3FF?style=for-the-badge)
![2D and 3D](https://img.shields.io/badge/2D%20%2B%203D-System%20Editor-7B61FF?style=for-the-badge)
![Community](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)

[Deutsch lesen](README.de.md) | [Читать по-русски](README.ru.md)

**FLAtlas** is a Windows and Linux desktop tool for the Freelancer modding community.

It helps you inspect, edit, and understand Freelancer data with practical editors, 2D/3D system views, modding utilities, and safer workflows for everyday mod work.

![FLAtlas universe editor (v0.8.5)](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/PREVIEW.png)

## Download

**Current release: [FLAtlas v0.13.0 Beta](https://github.com/flathack/FLAtlas-V2/releases/tag/v0.13.0)**

- [Windows x64 ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-win-x64.zip)
- [SHA-256 for the Windows ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-win-x64.zip.sha256)
- [Omarchy / Arch Linux x64 ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-linux-x64.zip)
- [SHA-256 for the Linux ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-linux-x64.zip.sha256)

FLAtlas v0.13.0 lets you generate planets, rings and skies, compare six system layouts and check routes before placing a system. The mod manager now supports Git checkpoints and side-by-side comparisons. The INI editor explains keys as you type.

New in v0.12.1: new systems are created in the right folder on Linux and textures of distant models no longer flicker there. Fixes in selection fields, the 3D view, the Base Builder and the patrol zones.

New in v0.12.0: the 3D system view is a full system editor and shows star spheres, nebulae, asteroid fields and effects. REM mods get a planet editor for buildings and terrain, and there is an editor for THN scenes. Many errors in the system and base editors are fixed, and large systems open much faster.

v0.11.1 fixes `FLAtlas_resources.dll` growing to 4 GB on Windows in v0.9.0 to v0.11.0. A file that has grown shrinks again with the next name or infocard written to it.

New in v0.11.0: an editor for ALE particle effects, and unsaved changes that appear at once in the Freelancer Open Skies live view (Open Skies 0.17.0 or newer). A review of all tools fixed data loss, crashes, and many smaller errors.


The easiest way to get FLAtlas is the latest GitHub release.

[![Download latest release](https://img.shields.io/badge/Download-Latest%20Release-2EA44F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/flathack/FLAtlas-V2/releases/latest)
[![View on ModDB](https://img.shields.io/badge/View%20on-ModDB-F28C28?style=for-the-badge)](https://www.moddb.com/games/freelancer/downloads/flatlas-v2-windows-2d3d-system-editor-idseditor-trade-data-npc)
[![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/fY9qweRWGn)

You can also browse all published versions, checksums, and release notes here:

[All GitHub releases](https://github.com/flathack/FLAtlas-V2/releases)

## What You Can Do With It

FLAtlas is built for modders who want to work directly with Freelancer data without jumping between too many small tools.

- Edit systems, bases, universe data, INI files, IDS entries, infocards, trade data, NPC data, and mod resources.
- Use interactive 2D and 3D previews for systems, objects, zones, bases, docking rings, tradelanes, and connections.
- Inspect and adjust game data while keeping a clearer overview of how files relate to each other.
- Use helper tools for patching, path finding, screenshots, updates, and launching your modded setup.

## Included Tools

- **Mod Manager** - Manage Freelancer installations, mods, and the active editing context.
- **Universe Editor** - Inspect and edit universe-level system data and connections.
- **System Editor** - Work visually with system objects, zones, bases, lanes, fields, rings, and related system data.
- **File Editor** - Browse and edit Freelancer INI files directly inside FLAtlas.
- **Trade Routes** - Analyze commodity routes, base prices, and trading opportunities.
- **IDS Editor** - Edit IDS names and infocards used by Freelancer resources.
- **NPC Editor** - Edit mbases NPCs, bribes, rumors, outfits, voices, and related base population data.
- **Faction Editor** - Edit factions and relationship data.
- **News Editor** - Edit news and rumor text assignments.
- **3D Model Viewer** - Browse and preview Freelancer models.
- **Equipment Visualizer** - Inspect weapon models, projectiles, effects, and firing values.
- **Audio Manager** - Inspect, export, replace, and convert Freelancer audio assets.
- **WAV Converter** - Batch-convert PCM WAV files to a verified Freelancer-compatible profile.
- **BINI Converter** - Convert BINI-coded INI files into editable text INI files.
- **Translator Tool** - Scan IDS entries and optionally translate selected text after explicit opt-in.
- **Plugin Catalog** - Browse external Freelancer tools with provider links and license notes.
- **Field Creator** - Create asteroid and nebula field templates with placed assets.

## Getting Started

1. Download the Windows or Linux ZIP from the release page.
2. Extract the ZIP to a folder of your choice.
3. Start `FLAtlas.exe` on Windows or `./run-flatlas.sh` on Linux.
4. Select your Freelancer installation or mod installation.
5. Open the editor or tool you need and start exploring your data.

FLAtlas does not replace your Freelancer installation. It works with an existing game or mod folder.

## System Requirements

- **Operating system:** Windows 10 or newer, or Omarchy/Arch Linux
- **Architecture:** x64
- **Game data:** An existing Freelancer installation or mod installation
- **Runtime:** The Windows ZIP includes Qt 6.8.3 and MinGW; the Linux ZIP uses system Qt packages (`qt6-base`, `qt6-3d`, `qt6-multimedia`, `qt6-multimedia-ffmpeg`)
- **Backups:** Keep backups of important mod files before large edits

Windows 7, Windows 8/8.1, and 32-bit Windows are not supported. Windows 10 version 1809 or newer is recommended for Qt 6.8.3. On Linux, install `wine` to launch Freelancer and Windows tools, and `unzip` for ZIP updates. The Linux ZIP is built for Omarchy/Arch and is not a self-contained package for other distributions.

## Help And Community

Questions, bug reports, ideas, feedback, and development talk are welcome on Discord:

[![Join the FLAtlas Discord](https://img.shields.io/badge/FLAtlas-Discord%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/fY9qweRWGn)

If something does not work as expected, please include what you were editing, what you clicked, and which Freelancer or mod folder you used. That makes problems much easier to reproduce.

## Notes

This GitHub repository is the public download and release hub for FLAtlas users.

Freelancer is a game by Digital Anvil and Microsoft. FLAtlas is a community modding tool and is not affiliated with or endorsed by Microsoft.
