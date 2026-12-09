# MiningStats

A client-side Fabric and NeoForge mod that tracks mined ores, calculates Fortune bonuses, and displays live stats in a configurable HUD overlay.

![Minecraft](https://img.shields.io/badge/Minecraft-1.21%20--%2026.4-green)
![Mod Loader](https://img.shields.io/badge/Mod%20Loader-Fabric%20%7C%20NeoForge-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Version](https://img.shields.io/badge/Version-1.5.1-orange)

## Features

### Ore Tracking
- Automatically counts ores broken with a pickaxe
- Tracks 10 vanilla ore types: Coal, Iron, Gold, Diamond, Emerald, Lapis, Redstone, Copper, Quartz, Ancient Debris
- Supports deepslate variants (optionally merged with normal ores)
- Only counts player-mined ores (ignores TNT, pistons, commands, etc.)
- Support for modded ores via configuration

### Fortune Bonus Calculation
- Detects Fortune enchantment level on your pickaxe
- Calculates actual drops vs. base drops per ore type
- Tracks cumulative fortune bonus per ore and total
- Automatically detects Silk Touch (no bonus counted)

### HUD Overlay
- Non-intrusive on-screen statistics panel with ore icons
- Freely placeable: **Edit HUD Position…** in the config screen opens an editor where
  you drag the HUD anywhere on screen and save named position presets
- Toggle between full and compact mode with **H**
- Adjustable background opacity
- Shows only when holding a pickaxe (or always, if configured)
- Session timer (HH:MM:SS)

### Session Management
- Per-session tracking that starts when entering a world
- Session summary in chat when leaving a world
- Manual reset with **K**
- Milestone announcements (e.g. "100 Diamonds mined!")

### Visual Effects
- Golden flash effect when mining Diamonds or Ancient Debris
- Sound and chat feedback on session reset

## Compatibility

There is a separate download for every Minecraft version – pick the file that matches your game version and mod loader.

| Minecraft | Fabric | NeoForge | Java |
|---|:---:|:---:|:---:|
| 26.4 | ✅ | ✅¹ | 25+ |
| 26.3 | ✅ | ✅ | 25+ |
| 26.2 | ✅ | ✅ | 25+ |
| 26.1 – 26.1.2 | ✅ | 26.1.2 only | 25+ |
| 1.21.9 – 1.21.11 | ✅ | ✅ | 21+ |
| 1.21.6 – 1.21.8 | ✅ | ✅ | 21+ |
| 1.21 – 1.21.5 | ✅ | ✅ | 21+ |

¹ Requires NeoForge 26.4.0.0-beta or newer.

- **Fabric API** – required on Fabric
- **Architectury API** – required on Minecraft 1.21.x (both loaders), not needed on 26.x
- **YACL** (YetAnotherConfigLib) – optional, adds the in-game config screen
- **Mod Menu** – optional, Fabric only: opens the config screen from the mod list
- **Server** – client-side only, not needed on the server

## Installation

### Steps
1. Install either Fabric (plus Fabric API) or NeoForge
2. Download the latest `miningstats-fabric-<version>+mc<minecraft>.jar` (or `miningstats-neoforge-…`) matching your Minecraft version from [Releases](../../releases)
3. Place the JAR in your `.minecraft/mods/` folder
4. Launch Minecraft

## Configuration

Configuration is stored in `.minecraft/config/miningstats.json` and can be edited in-game via Mod Menu + YACL.

| Setting | Default | Description |
|---------|---------|-------------|
| HUD Position | Bottom-Left | Starting point; use **Edit HUD Position…** to place it freely |
| Always Visible | Off | Show HUD even without holding a pickaxe |
| HUD Opacity | 0.6 | Background transparency (0.0 - 1.0) |
| Session Summary | On | Show stats summary in chat when leaving a world |
| Merge Deepslate | On | Count deepslate and normal ore variants together |
| Custom Tracked Ores | — | Additional block IDs for modded ores (e.g. `create:zinc_ore`) |
| Milestones | Diamond: 100, Emerald: 50, Ancient Debris: 25 | Chat announcements at ore count thresholds |

## Keybinds

| Key | Action |
|-----|--------|
| **J** | Start / Pause session |
| **H** | Toggle compact / full HUD mode |
| **K** | Reset current session |

## Building from Source

```bash
git clone https://github.com/DennisTheGamer/MiningStats.git
cd MiningStats
./gradlew build
```

The built JAR will be in `build/libs/`.

## License

This project is licensed under the [MIT License](LICENSE).
