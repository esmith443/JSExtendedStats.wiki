# Rust Plugin Setup

> **JSExtendedStats v3.0.2** - High-performance statistics tracking plugin for Rust servers with Oxide/uMod

This plugin tracks 40+ player statistics and sends them to your JSExtendedStats web application via API.

---

## 📋 Requirements

- **Rust Server** with Oxide/uMod installed
- **JSExtendedStats Web Application** running (see [Installation](Installation))
- **MySQL Database** configured and accessible
- **Server API access** to your web application

---

## 📥 Installation

### 1. Download the Plugin

Download `JSExtendedStats.cs` from the releases or repository.

### 2. Install to Server

Upload the plugin file to your Rust server:

```
/oxide/plugins/JSExtendedStats.cs
```

**Via FTP/SFTP:**
- Connect to your server
- Navigate to `oxide/plugins/`
- Upload `JSExtendedStats.cs`

**Via Pterodactyl File Manager:**
- Navigate to `oxide/plugins/`
- Click "Upload" and select `JSExtendedStats.cs`

### 3. Load the Plugin

The plugin will auto-load when placed in the plugins folder. To manually reload:

```
oxide.reload JSExtendedStats
```

Or via RCON/Console:

```
oxide.reload JSExtendedStats
```

---

## ⚙️ Configuration

After first load, the plugin creates a configuration file at:

```
/oxide/config/JSExtendedStats.json
```

### Configuration File Structure

```json
{
  "ApiURL": "https://your-domain.com/api/update",
  "SecretKey": "your-secret-key-here",
  "ServerID": "1",
  "Count suicide kills": false,
  "Count environment kills": false,
  "UntrackedPlayerIds": [],
  "Advanced Logging": false,
  "Wipe Stats Table On New Save": true
}
```

### Configuration Options

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| **ApiURL** | String | Full URL to your web application's API endpoint | `""` (required) |
| **SecretKey** | String | Secret key matching your .env `SECRET_KEY` | `""` (required) |
| **ServerID** | String | Unique identifier for this server | `"1"` |
| **Count suicide kills** | Boolean | Track kills when player kills themselves | `false` |
| **Count environment kills** | Boolean | Track environmental deaths (fall damage, etc.) | `false` |
| **UntrackedPlayerIds** | Array | List of SteamID64s to exclude from tracking | `[]` |
| **Advanced Logging** | Boolean | Enable detailed debug logging | `false` |
| **Wipe Stats Table On New Save** | Boolean | Reset database stats on server wipe | `true` |

### Required Settings

**You MUST configure these two settings or the plugin will not activate:**

1. **ApiURL** - Full URL including protocol
   ```
   http://your-ip:3000/api/update
   https://your-domain.com/api/update
   ```

2. **SecretKey** - Must match your .env file's `SECRET_KEY`
   ```json
   "SecretKey": "your-secret-key-here"
   ```

### Configuration Validation

If you see this error on plugin load:

```
╔════════════════════════════════════════╗
║  JSExtendedStats - CONFIGURATION REQUIRED ║
╟────────────────────────────────────────╢
║  Plugin loaded but NOT ACTIVE - configuration is incomplete   ║
╚════════════════════════════════════════╝
```

**This means:**
- `ApiURL` is empty or missing
- `SecretKey` is empty or missing

The plugin will load but **will not track any statistics** until properly configured.

### Example Configuration

```json
{
  "ApiURL": "https://rr.emma-tech.net/api/update",
  "SecretKey": "mysecretkey123",
  "ServerID": "1",
  "Count suicide kills": false,
  "Count environment kills": false,
  "UntrackedPlayerIds": [
    76561198012345678,
    76561198087654321
  ],
  "Advanced Logging": false,
  "Wipe Stats Table On New Save": true
}
```

---

## 🔐 Permissions

The plugin uses a permission system for console commands:

### Permission Node

```
jsextendedstats.admin
```

### Grant Permission

**To a player:**
```
oxide.grant user <player_name> jsextendedstats.admin
```

**To a group:**
```
oxide.grant group admin jsextendedstats.admin
```

**Example:**
```
oxide.grant user EmmaSmith jsextendedstats.admin
oxide.grant group admin jsextendedstats.admin
```

---

## 🎮 Console Commands

All commands require `jsextendedstats.admin` permission (except for server console which has no restrictions).

### jsstatsave

**Force immediate API request with queued events**

```
jsstatsave
```

- Sends all queued statistics to the API immediately
- Bypasses the 60-second timer
- Useful for testing or before server restart

**Output:**
```
Forcing API request with X events...
```

---

### jsstatclear

**Clear the event queue without sending**

```
jsstatclear
```

- Removes all queued events from memory
- Does NOT send them to the API
- Useful for clearing bad data or after testing

**Output:**
```
Event queue cleared (X events removed)
```

---

### jsstatstatus

**Display plugin status and queue information**

```
jsstatstatus
```

- Shows configuration status
- Displays current queue size
- Shows if plugin is active

**Output Example:**
```
JSExtendedStats v3.0.2 Status:
- Configuration: Valid
- Queue Size: 247 events
- Status: Active
```

---

## 📊 Tracked Statistics

### Combat (8 stats)
- **Kills** - Player kills
- **Deaths** - Player deaths
- **Headshots** - Headshot kills
- **Hits** - Total hits on other players
- **Bullets Fired** - Gunfire projectiles
- **Arrows Fired** - Bow/crossbow projectiles

### Resources (7 stats)
- **Wood** - Wood gathered
- **Stone** - Stone gathered
- **Metal Ore** - Metal ore gathered
- **Metal Fragments** - Metal fragments gathered
- **Sulfur Ore** - Sulfur ore gathered
- **High Quality Metal** - HQM gathered

### Entities (6 stats)
- **Barrels Destroyed** - Barrels broken
- **Animals Killed** - Wildlife kills (chicken, boar, stag, wolf, bear, polar bear)
- **NPCs Killed** - Scientists, zombies, tunnel dwellers
- **Bradley APC Kills** - Bradley APC destroyed
- **Patrol Helicopter Kills** - Patrol heli destroyed

### Explosives (7 stats)
- **Satchel Charges** - Satchels thrown
- **C4** - Timed explosives placed
- **Grenades** - F1/Beancan grenades thrown
- **Molotovs** - Molotov cocktails thrown
- **Rockets** - Rocket launcher rockets fired
- **MLRS** - MLRS rockets fired

### Looting (2 stats)
- **Supply Drops Looted** - Airdrops looted (event: `drops`)
- **Hackable Crates Looted** - Hackable crates opened (event: `hackable`)

### Other (1 stat)
- **Playtime** - Total seconds connected to server

**Total: 40+ statistics tracked**

---

## 🚀 How It Works

### Event Queuing System

The plugin uses a **batched queuing system** for optimal performance:

1. **Events are captured** when players perform actions (kill, gather, etc.)
2. **Events are queued** in memory (up to 10,000 events)
3. **Events are sent** every 60 seconds via API request
4. **On failure**, events are re-queued and retried

This system provides:
- **Low overhead** - One API request per minute instead of per event
- **Zero data loss** - Events re-queued on API failure
- **Memory protection** - 10,000 event queue limit prevents overflow

### Heartbeat System

The plugin sends a heartbeat every 60 seconds to:
- Verify API connectivity
- Update server status
- Keep server record active in database

---

## 🔧 Troubleshooting

### Plugin says "CONFIGURATION REQUIRED"

**Problem:** ApiURL or SecretKey is empty/missing

**Solution:**
1. Check `/oxide/config/JSExtendedStats.json`
2. Set `ApiURL` to your web application URL + `/api/update`
3. Set `SecretKey` to match your .env `SECRET_KEY`
4. Reload plugin: `oxide.reload JSExtendedStats`

---

### Events not appearing in leaderboard

**Problem:** Data not reaching web application

**Solution:**
1. Enable `Advanced Logging` in config
2. Check oxide logs for errors: `/oxide/logs/`
3. Verify API URL is correct (include `/api/update`)
4. Verify SecretKey matches .env file
5. Test connectivity: `jsstatsave` command
6. Check web application console for incoming requests

---

### "Web request produced exception"

**Problem:** API endpoint unreachable or invalid URL

**Solution:**
1. Verify web application is running
2. Check ApiURL format: `http://ip:port/api/update`
3. Test URL in browser (should return "Unauthorized" or similar)
4. Check firewall rules allow outbound connections
5. Verify port is open and not blocked

---

### Queue size keeps growing

**Problem:** API requests failing repeatedly

**Solution:**
1. Check web application is running and accessible
2. Verify database is online and writable
3. Check `.env` `SECRET_KEY` matches plugin `SecretKey`
4. Review web application logs for errors
5. Run `jsstatclear` to clear queue and start fresh

---

### Permission denied on console commands

**Problem:** Player doesn't have admin permission

**Solution:**
```
oxide.grant user <player_name> jsextendedstats.admin
```

Or grant to admin group:
```
oxide.grant group admin jsextendedstats.admin
```

---

### Stats reset after server wipe

**Behavior:** This is by design when `Wipe Stats Table On New Save: true`

**To preserve stats across wipes:**
1. Set `"Wipe Stats Table On New Save": false` in config
2. Reload plugin

---

## 📖 Additional Resources

- **[Installation Guide](Installation)** - Web application setup
- **[Environment Variables](Environment-Variables)** - .env configuration
- **[API Integration](API-Integration)** - API endpoint details
- **[Troubleshooting](Troubleshooting)** - Common issues

---

## 📄 Plugin Information

- **Name:** JSExtendedStats
- **Version:** 3.0.2
- **Author:** Emma Smith
- **Website:** https://emma-tech.net
- **Compatibility:** Oxide/uMod on Rust servers
