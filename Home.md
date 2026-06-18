# JSExtendedStats Wiki

> **A modern, feature-rich leaderboard system for Rust game servers**

Built specifically for Pterodactyl Panel deployment with full theme customization, multi-server support, and real-time statistics tracking.

---

## 📦 What's Included

- **Node.js Leaderboard Application** - Complete web interface with admin panel
- **Rust Server Plugin (v3.0.2)** - High-performance stats tracking with failure recovery
- **Database Schema** - Pre-configured MySQL tables
- **Console Management Tools** - Built-in commands for server administration
- **Real-time Monitoring** - WebSocket support for live updates

---

## ✨ Key Features

### Web Application
- **Multi-server Support** - Track stats across unlimited Rust servers
- **Admin Panel** - Dashboard, server management, theme customization
- **Full Theme Control** - 29 customizable colors, export/import themes
- **Custom Branding** - Upload logos, favicons, background images
- **Real-time Updates** - WebSocket integration for live data
- **Security** - bcrypt password hashing, rate limiting, CSRF protection
- **Responsive Design** - Works on desktop and mobile

---

## 📊 Tracked Statistics

### Combat
- Kills, Deaths, K/D Ratio
- Headshots, Hits
- Bullets Fired, Arrows Fired

### Resources
- Wood, Stone, Metal Ore/Fragments
- Sulfur Ore, High Quality Metal

### Entities
- Barrels Destroyed
- Animals Killed
- NPCs Killed (Scientists, Zombies, etc.)
- Bradley APC Kills
- Patrol Helicopter Kills

### Explosives & Raiding
- Satchel Charges, C4, Grenades
- Molotovs, Beancans
- Rockets, MLRS

### Looting
- Supply Drops Looted
- Hackable Crates Looted

### Other
- Playtime (seconds connected)

---

## 📋 Requirements

- **Pterodactyl Panel** with Node.js egg (v18.0.0+)
- **MySQL** 5.7+ or **MariaDB** 10.3+
- **Rust Server** with Oxide/uMod installed
- **512MB RAM minimum** (1GB recommended for web app)

---

## 🚀 Quick Start

1. **[Installation Guide](Installation)** - Set up the web application
2. **[Rust Plugin Setup](Rust-Plugin)** - Install and configure the plugin
3. **[Environment Variables](Environment-Variables)** - Configure your .env file
4. **[Nginx Setup](Nginx-Setup)** - (Optional) Set up reverse proxy with custom domain
5. **[API Integration](API-Integration)** - Connect your Rust servers
6. **[Troubleshooting](Troubleshooting)** - Common issues and solutions

---

## 🔗 Quick Links

- **Admin Panel**: `http://your-ip:3000/admin/login`
- **API Endpoint**: `http://your-ip:3000/api/update`
- **Documentation**: You're reading it!

---

## 📖 Wiki Pages

### Getting Started
- **[Installation](Installation)** - Complete setup guide
- **[Environment Variables](Environment-Variables)** - Configuration reference
- **[Nginx Setup](Nginx-Setup)** - Reverse proxy configuration

### Rust Plugin
- **[Rust Plugin Setup](Rust-Plugin)** - Complete plugin documentation
- **[API Integration](API-Integration)** - Server connection guide

### Help
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Console Commands](Console-Commands)** - Command reference

---

## 💡 Support

For issues or questions:
1. Check **[Troubleshooting](Troubleshooting)** page
2. Review your configuration against **[Environment Variables](Environment-Variables)**
3. Enable "Advanced Logging" in plugin config for debugging
4. Check Pterodactyl console for error messages

---

## 📄 License

JSExtendedStats v3.0.2
Created by Emma Smith
Website: https://emma-tech.net

This software is provided as-is for use with Rust game servers.
