# Rust Plugin Installation

Install the JSExtendedStats Oxide plugin on your Rust server.

## Prerequisites

- Rust server with Oxide/uMod installed
- Leaderboard web app installed and running

## Installation

### Step 1: Upload Plugin

1. Locate `JSExtendedStats.cs` in project files
2. Upload to your Rust server:
   - **Path**: `oxide/plugins/`
   - **Method**: SFTP or Pterodactyl File Manager

### Step 2: Verify Load

1. Plugin loads automatically
2. Check Rust server console for:
   ```
   Loaded plugin JSExtendedStats v3.2.0 by emma_smith
   ```

3. If you see error, check Oxide is installed correctly

### Step 3: Configure

Plugin creates config at `oxide/config/JSExtendedStats.json`:

```json
{
  "ApiURL": "http://your-leaderboard-ip:3000/api/update",
  "SecretKey": "your_secret_key_here",
  "ServerID": "1",
  "Count suicide kills": false,
  "Count environment kills": false,
  "UntrackedPlayerIds": [],
  "Advanced Logging": false,
  "Wipe Stats Table On New Save": false
}
```

**Required Settings**:
- `ApiURL` - Your leaderboard API endpoint
- `SecretKey` - Must match web app SECRET_KEY
- `ServerID` - Unique number for this server

See [Configuration](Configuration) for detailed settings.

### Step 4: Reload Plugin

In Rust server console:
```
o.reload JSExtendedStats
```

You should see:
```
JSExtendedStats initialized and active
```

## Console Commands

Admin commands (requires `jsextendedstats.admin` permission):

**Check Status**:
```
jsstatstatus
```
Shows queue size, tracked entities, and plugin status.

**Force Save**:
```
jsstatsave
```
Immediately sends queued stats to API.

**Clear Queue**:
```
jsstatclear
```
Clears unsent stats (WARNING: loses data).

## Permissions

Grant admin access:
```
o.grant user <username> jsextendedstats.admin
```

## Ignoring Players

To exclude players (like admins) from stats:

1. Get their Steam64 ID
2. Add to config:
   ```json
   "UntrackedPlayerIds": [
     76561198012345678,
     76561198087654321
   ]
   ```
3. Reload plugin

## Verification

1. Join your Rust server
2. Perform actions (kill, gather, loot)
3. Check leaderboard updates
4. Use `jsstatstatus` to see queued events

## Updating Plugin

1. Replace `JSExtendedStats.cs` with new version
2. Reload: `o.reload JSExtendedStats`
3. Check version: Plugin loads with version number

## Troubleshooting

**Plugin not loading?**
- Ensure Oxide/uMod is installed
- Check file is in `oxide/plugins/`
- Check server console for errors

**Stats not tracking?**
- Run `jsstatstatus` - should show "ACTIVE"
- Check `ApiURL` and `SecretKey` are correct
- Enable `Advanced Logging` to see debug info

**Stats not appearing on leaderboard?**
- Verify web app is running
- Check `ApiURL` is accessible from Rust server
- Run `jsstatsave` to force send data

See [Troubleshooting](Troubleshooting) for more help.
