# Troubleshooting

Common issues and fixes.

## Web Application Issues

### Server Won't Start

**Console**: `Error: Cannot find module 'express'`
**Fix**: Pterodactyl auto-installs dependencies. Restart server.

**Console**: `Port 3000 already in use`
**Fix**: Change PORT in `.env` file, then restart.

**Console**: `SESSION_SECRET must be at least 32 characters`
**Fix**: Edit `.env`, set SESSION_SECRET to 32+ random characters.

### Database Connection Failed

**Error**: `Access denied for user 'ruststats'@'...'`
**Fix**:
1. Check DB_USER and DB_PASSWORD in `.env`
2. Verify MySQL grants:
```sql
GRANT ALL PRIVILEGES ON ruststats.* TO 'ruststats'@'%';
FLUSH PRIVILEGES;
```

**Error**: `Unknown database 'ruststats'`
**Fix**: Import `database/schema.sql` into MySQL.

**Error**: `connect ECONNREFUSED`
**Fix**:
- Check MySQL is running
- Verify DB_HOST (usually `localhost`)
- Check DB_PORT (default: 3306)

### Can't Login

**Error**: Invalid credentials
**Fix**:
1. Check ADMIN_USERNAME and ADMIN_PASSWORD in `.env`
2. Restart Pterodactyl server
3. Password is set on first startup

**Reset admin password**:
```sql
UPDATE ruststats_config SET admin_password_hash = 'new_hash';
```
Or run `npm run hash-password` locally.

### Stats Not Updating

**Check**: Plugin status on Rust server
```
jsstatstatus
```

**Fix**:
1. Verify plugin shows "ACTIVE"
2. Check `ApiURL` in plugin config
3. Run `jsstatsave` to force send
4. Check web app console for errors

## Rust Plugin Issues

### Plugin Not Loading

**Console**: No message about JSExtendedStats
**Fix**:
- Check file is in `oxide/plugins/JSExtendedStats.cs`
- Verify Oxide is installed: `o.version`
- Check for compile errors in console

### Plugin Inactive

**Console**: "loaded but inactive - configure..."
**Fix**:
1. Edit `oxide/config/JSExtendedStats.json`
2. Set correct `ApiURL` and `SecretKey`
3. Reload: `o.reload JSExtendedStats`

**Verify config**:
```
jsstatstatus
```

### Stats Not Sending

**Check**: `jsstatstatus` shows queued events > 0
**Fix**:
1. Verify `ApiURL` is correct (must end with `/api/update`)
2. Check `SecretKey` matches database
3. Test connection from Rust server:
```
curl http://your-ip:3000/api/update
```
4. Check firewall isn't blocking

**Enable debug**:
```json
"Advanced Logging": true
```
Reload plugin, check console for API errors.

### Heartbeat Failed

**Console**: `Heartbeat failed. Error Code: XXX`
**Fix**:
- Web app must be running
- URL must be accessible from Rust server
- Check PORT matches (default: 3000)
- Verify firewall allows incoming

**Test manually**:
```
curl -X POST http://your-ip:3000/api/heartbeat?secret=YOUR_SECRET&server=1
```

## Configuration Issues

### Wrong Database Name

**Error**: Schema creates `ruststats` but .env uses different name
**Fix**: Use `DB_NAME=ruststats` in `.env` file.

### Secret Key Mismatch

**Error**: Plugin sends data but web app rejects
**Fix**:
1. Get key from database:
```sql
SELECT secretkey FROM ruststats_config;
```
2. Use EXACT same key in plugin config
3. Keys are case-sensitive

### Multiple Servers Same ServerID

**Issue**: Duplicate stats
**Fix**: Each Rust server needs unique `ServerID`:
- Server 1: `"ServerID": "1"`
- Server 2: `"ServerID": "2"`

## Performance Issues

### High Memory Usage

**Web App**:
- Normal for Node.js
- 512MB-1GB is expected

**Plugin**:
- Disable Advanced Logging
- Check queue: `jsstatstatus`
- If queue > 1000, check API connection

### Slow Leaderboard

**Fix**:
- Database has indexes (check schema)
- Archive old player data
- Increase server resources

## Network Issues

### Can't Access Leaderboard

**Fix**:
1. Check Pterodactyl server is running
2. Verify PORT in `.env`
3. Open firewall for PORT (default: 3000)
4. Access: `http://server-ip:3000`

### API Connection Refused

**From Rust Server**:
```
curl http://your-web-ip:3000
```

**Fix**:
- Web app must be running
- Check firewall allows connections
- Verify PORT is correct
- Test from Rust server's network

## Data Issues

### Stats Reset on Wipe

**Cause**: `"Wipe Stats Table On New Save": true`
**Fix**: Set to `false` in plugin config.

### Missing Players

**Cause**: In UntrackedPlayerIds list
**Fix**: Remove Steam64 ID from:
```json
"UntrackedPlayerIds": []
```

### Duplicate Stats

**Cause**: Multiple servers with same ServerID
**Fix**: Use unique ServerID per server.

## Still Need Help?

1. Enable `"Advanced Logging": true` in plugin
2. Check Pterodactyl console
3. Check Rust server console
4. Run `jsstatstatus` on Rust server
5. Check database has data:
```sql
SELECT * FROM ruststats_primary LIMIT 10;
```

## Common Mistakes

- ❌ Wrong database name (must be `ruststats`)
- ❌ ApiURL missing `/api/update`
- ❌ SecretKey doesn't match database
- ❌ ServerID not unique
- ❌ SESSION_SECRET too short (need 32+ chars)
- ❌ Firewall blocking PORT
