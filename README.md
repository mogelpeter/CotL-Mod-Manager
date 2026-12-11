# CotL Mod Manager

[![License: MIT](https://img.shields.io/badge/license-MIT-718096?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows-4a5568?style=flat-square)](#)
[![Status](https://img.shields.io/badge/status-stable-b7791f?style=flat-square)](#)
[![Written in](https://img.shields.io/badge/written%20in-C%23-b7791f?style=flat-square)](#)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20server-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/Vb48qwrg9B)
[![Discord user](https://img.shields.io/badge/Discord-%40mogelpeter-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/Vb48qwrg9B)

Small Windows (.NET 8 WinForms) mod manager for Cult of the Lamb BepInEx plugins.

- Lists installed plugins with their BepInPlugin / BepInDependency metadata (read via System.Reflection.Metadata, no loading)
- Enable / disable mods (disabled mods move to `BepInEx\plugins_disabled\`)
- Installs mods from archives (extracted with Windows `tar.exe`)
- Game path is stored in `%APPDATA%\CotLModManager\settings.json`

## Build
```bat
build.bat
```
Produces `CotLModManager.exe` in the project folder (requires the .NET 8 SDK; the exe needs the .NET 8 Desktop Runtime).

Headless test: `CotLModManager.exe --test <gameDir> <report.txt> [sources...]`

## Workflow
Edit here, commit, then `.\deploy.ps1` to build and mirror into `%USERPROFILE%\source\CotLModManager`.
