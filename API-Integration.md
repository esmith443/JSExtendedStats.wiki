# 📊 API Integration

The included Rust plugin automatically POSTs stats to:
```
http://your-server:PORT/api/update
```

## Payload Format
The plugin sends data in this format:
```json
{
  "secretKey": "your_secret_key",
  "serverid": "server1",
  "steamid": "76561198012345678",
  "name": "PlayerName",
  "kills": 1,
  "deaths": 0,
  "headshots": 1,
  "wood": 100,
  "stone": 50
  // ... additional stats
}
```

## Supported Stats

### Combat
- `kills` - Total player kills
- `deaths` - Total deaths
- `kdr` - Kill/Death ratio
- `headshots` - Headshot kills
- `hits` - Total hits landed
- `accuracy` - Hit accuracy percentage
- `arrows` - Arrows fired
- `bullets` - Bullets fired

### Resources
- `wood` - Wood gathered
- `stone` - Stone gathered
- `metal` - Metal ore gathered
- `hq` - High quality metal gathered
- `sulfur` - Sulfur gathered

### NPCs & Entities
- `bradley` - Bradley APC kills
- `patrol` - Patrol helicopter kills
- `animals` - Animals killed
- `npcs` - NPCs killed
- `barrels` - Barrels destroyed
- `hackable` - Hackable crates looted
- `drops` - Airdrops looted

### Explosives
- `molotovs` - Molotov cocktails thrown
- `beancans` - Beancan grenades thrown
- `grenades` - F1 grenades thrown
- `satchels` - Satchel charges used
- `c4` - Timed explosives used
- `rockets` - Rockets fired
- `mlrs` - MLRS rockets fired

### Destruction
- `craftables` - Craftable items destroyed
- `trapsdes` - Traps destroyed
- `tcsdes` - Tool cupboards destroyed
- `buildings` - Building blocks destroyed
- `deployables` - Deployables destroyed

### Other
- `playtime` - Total playtime (seconds)
- `lastseen` - Last seen timestamp

---

## Plugin Configuration

After setting up your leaderboard, configure the included Rust plugin:

```json
{
  "ApiURL": "http://your-ip:PORT/api/update",
  "SecretKey": "your_secret_key_from_admin_panel",
  "ServerID": "server1"
}
```

For HTTPS domains (recommended):
```json
{
  "ApiURL": "https://yourdomain.com/api/update",
  "SecretKey": "your_secret_key_from_admin_panel",
  "ServerID": "server1"
}
```

---

**Related:**
- [Installation Guide](Installation)
- [Troubleshooting - Stats not updating](Troubleshooting#stats-not-updating-from-rust-server)
