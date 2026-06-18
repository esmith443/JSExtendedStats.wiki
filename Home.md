# JSExtendedStats

Modern leaderboard system for Rust servers with real-time statistics tracking.

## What It Does

Tracks player statistics from your Rust server and displays them on a web-based leaderboard with live updates.

## Components

- **Web Application** - Node.js leaderboard interface
- **Rust Plugin** - Oxide/uMod plugin for stat tracking
- **Database** - MySQL for data storage

## Tracked Stats

**Combat**: Kills, Deaths, Hits, Headshots, Arrows, Bullets
**Resources**: Wood, Stone, Metal, Sulfur, HQ Metal
**Entities**: Barrels, Animals, NPCs, Bradley, Patrol Heli
**Explosives**: Satchels, C4, Rockets, Grenades, Molotovs, Beancans, MLRS
**Looting**: Supply Drops, Locked Crates
**Time**: Playtime

## Requirements

- **Pterodactyl Panel** with Node.js egg
- **Node.js** v18.0.0 or higher
- **MySQL** 5.7 or higher
- **Rust Server** with Oxide/uMod
- **RAM**: 512MB-1GB

## Quick Start

1. [Installation](Installation) - Set up the web app in Pterodactyl
2. [Configuration](Configuration) - Configure database and settings
3. [Rust Plugin](Rust-Plugin) - Install the Oxide plugin
4. [Troubleshooting](Troubleshooting) - Fix common issues

## Features

✓ Multi-server support
✓ Real-time WebSocket updates
✓ Admin dashboard with management tools
✓ 29 customizable theme colors
✓ Responsive mobile design
✓ Secure bcrypt authentication
