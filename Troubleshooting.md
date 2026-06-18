# Troubleshooting

Common issues and solutions.

## Web Application Issues

### Server Won't Start

**Error**: `npm: command not found`
**Fix**: Install Node.js egg in Pterodactyl. Go to Startup → Set `NODE_VERSION` to `18`.

**Error**: `Cannot find module 'express'`
**Fix**: Dependencies not installed. Change startup command to:
```
npm install && npm start
```

**Error**: `Port 3000 already in use`
**Fix**: Change PORT in environment variables or kill existing process.

### Database Connection Failed

**Error**: `Access denied for user`
**Fix**:
1. Check DB_USER and DB_PASSWORD in `.env`
2. Verify MySQL user has permissions:
   ```sql
   GRANT ALL PRIVILEGES ON leaderboard.* TO 'user'@'%';
   ```

**Error**: `Unknown database 'leaderboard'`
**Fix**: Import `database.sql` into MySQL first.

**Error**: `Can't connect to MySQL server`
**Fix**:
1. Check DB_HOST is correct
2. Verify MySQL is running
3. Check firewall allows connection

### Can't Login to Admin

**Error**: Invalid username/password
**Fix**:
1. Check `.env` for ADMIN_USERNAME and ADMIN_PASSWORD
2. Restart server after changing
3. Password is hashed on first run - use exact value from `.env`

### Stats Not Updating

**Fix**:
1. Check Rust plugin is loaded: `o.plugins`
2. Verify `jsstatstatus` shows "ACTIVE"
3. Check API endpoint is reachable from Rust server
4. Run `jsstatsave` to force send data

## Rust Plugin Issues

### Plugin Not Loading

**Error**: Plugin file not found
**Fix**: Upload to `oxide/plugins/JSExtendedStats.cs`

**Error**: Compilation errors
**Fix**:
1. Ensure Oxide/uMod is up to date
2. Check file isn't corrupted
3. Re-download plugin file

### Plugin Inactive

**Status**: "Plugin loaded but inactive"
**Fix**:
1. Edit `oxide/config/JSExtendedStats.json`
2. Set `ApiURL` and `SecretKey`
3. Reload: `o.reload JSExtendedStats`

### Stats Not Sending

**Check**: Run `jsstatstatus`
**Shows**: Queued Events > 0 but not sending
**Fix**:
1. Check `ApiURL` is correct
2. Verify SECRET_KEY matches web app
3. Enable Advanced Logging: `"Advanced Logging": true`
4. Check Rust server console for API errors

**Check**: Heartbeat failing
**Fix**:
1. Web app must be running
2. URL must be accessible from Rust server IP
3. Check firewall isn't blocking

### Events Tracked But Not On Leaderboard

**Fix**:
1. Check `ServerID` in plugin matches web app
2. Verify database contains data:
   ```sql
   SELECT * FROM stats ORDER BY id DESC LIMIT 10;
   ```
3. Check web app console for errors
4. Clear browser cache

## Performance Issues

### High Memory Usage

**Web App**:
1. Reduce `MAX_QUEUE_SIZE` in code (default: 10000)
2. Increase API send frequency (reduce from 60s)

**Plugin**:
1. Clear old tracking data on wipe
2. Set `"Wipe Stats Table On New Save": true`

### Slow Leaderboard Loading

**Fix**:
1. Add database indexes (done in schema)
2. Reduce tracked stats in plugin
3. Archive old data periodically

### Plugin Lag on Rust Server

**Fix**:
1. Disable `Advanced Logging`
2. Reduce API send frequency
3. Check queue isn't growing: `jsstatstatus`

## Network Issues

### Can't Access Leaderboard

**Check**:
1. Server is running in Pterodactyl
2. Port is open in firewall
3. Using correct IP:PORT
4. Try `http://` not `https://`

### API Connection Refused

**Fix**:
1. Check web app is running
2. Verify PORT matches in URL
3. Check firewall allows incoming connections
4. Test from Rust server: `curl http://ip:3000`

## Data Issues

### Stats Reset Unexpectedly

**Cause**: `Wipe Stats Table On New Save` enabled
**Fix**: Set to `false` in plugin config

### Duplicate Stats

**Cause**: Multiple plugins or servers with same ServerID
**Fix**: Ensure each Rust server has unique `ServerID`

### Missing Players

**Check**: `UntrackedPlayerIds` in plugin config
**Fix**: Remove Steam64 IDs from ignore list

## Still Having Issues?

1. Enable `Advanced Logging` in plugin
2. Check Pterodactyl console logs
3. Check Rust server console
4. Verify all configs match between web app and plugin

**Common Mistakes**:
- SECRET_KEY mismatch
- Wrong ApiURL format (must include `/api/update`)
- ServerID not unique
- Database not imported
- Wrong MySQL credentials
