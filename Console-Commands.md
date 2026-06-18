# Console Commands

> Complete reference for JSExtendedStats console commands

All commands require the `jsextendedstats.admin` permission when used by players. Server console has unrestricted access.

---

## 🔐 Permission Setup

### Grant Permission

**To a specific player:**
```
oxide.grant user <player_name> jsextendedstats.admin
```

**To an admin group:**
```
oxide.grant group admin jsextendedstats.admin
```

**Example:**
```
oxide.grant user EmmaSmith jsextendedstats.admin
oxide.grant group moderator jsextendedstats.admin
```

---

### Check Permissions

**View player's permissions:**
```
oxide.show user <player_name>
```

**View group's permissions:**
```
oxide.show group admin
```

---

### Revoke Permission

**From a player:**
```
oxide.revoke user <player_name> jsextendedstats.admin
```

**From a group:**
```
oxide.revoke group admin jsextendedstats.admin
```

---

## 📋 Available Commands

### jsstatsave

**Force immediate API request with all queued events**

#### Usage

```
jsstatsave
```

#### Description

Sends all queued statistics to the API endpoint immediately, bypassing the normal 60-second timer.

#### Use Cases

- **Before server restart** - Ensure all stats are saved
- **Testing API connection** - Verify plugin can reach web app
- **After configuration change** - Test new settings
- **Queue too large** - Manually flush queue

#### Output

**Success:**
```
Forcing API request with 247 events...
```

**If queue is empty:**
```
No events in queue to send
```

**If configuration invalid:**
```
Cannot send - plugin configuration is invalid
```

#### Example Workflow

```
jsstatstatus           # Check queue size (247 events)
jsstatsave            # Force send
jsstatstatus           # Verify queue cleared (0 events)
```

---

### jsstatclear

**Clear the event queue without sending to API**

#### Usage

```
jsstatclear
```

#### Description

Removes all queued events from memory without sending them to the API. Events are permanently lost.

#### Warning

⚠️ **This command deletes data permanently!** Use only when:
- Testing and need to clear test data
- Queue corrupted and causing issues
- Need to reset after configuration error

#### Output

**Success:**
```
Event queue cleared (247 events removed)
```

**If queue already empty:**
```
Queue is already empty (0 events)
```

#### Use Cases

- **Clear test data** - Remove events from testing
- **After API endpoint change** - Start fresh with new endpoint
- **Queue corruption** - Clear corrupted queue
- **Development/testing** - Reset between tests

#### Example

```
jsstatstatus           # Shows: Queue Size: 1523 events
jsstatclear           # Clear all events
jsstatstatus           # Shows: Queue Size: 0 events
```

---

### jsstatstatus

**Display plugin status and queue information**

#### Usage

```
jsstatstatus
```

#### Description

Shows current plugin status, configuration validity, and queue size.

#### Output

**When plugin is active and configured:**
```
JSExtendedStats v3.0.2 Status:
- Configuration: Valid
- Queue Size: 247 events
- Status: Active
- API URL: http://your-ip:3000/api/update
- Server ID: 1
```

**When configuration is invalid:**
```
JSExtendedStats v3.0.2 Status:
- Configuration: Invalid
- Queue Size: 0 events
- Status: Inactive (Configuration Required)
- Error: ApiURL or SecretKey is missing
```

**When queue is near limit:**
```
JSExtendedStats v3.0.2 Status:
- Configuration: Valid
- Queue Size: 9856 events (⚠️ Near limit: 10000)
- Status: Active
- Warning: Consider running 'jsstatsave' to flush queue
```

#### Information Provided

| Field | Description |
|-------|-------------|
| **Configuration** | Valid or Invalid (checks ApiURL and SecretKey) |
| **Queue Size** | Number of events waiting to be sent |
| **Status** | Active (tracking stats) or Inactive (not configured) |
| **API URL** | Configured API endpoint (if valid) |
| **Server ID** | Configured server identifier (if valid) |

#### Use Cases

- **Check if plugin is working** - Verify configuration is valid
- **Monitor queue size** - Ensure events are being sent
- **Troubleshooting** - Diagnose configuration issues
- **Regular monitoring** - Check plugin health

---

## 🎯 Command Examples

### Example 1: Before Server Restart

**Scenario:** Server needs to restart for update

```bash
# Check current queue
jsstatstatus
# Output: Queue Size: 342 events

# Force send all events
jsstatsave
# Output: Forcing API request with 342 events...

# Verify queue cleared
jsstatstatus
# Output: Queue Size: 0 events

# Now safe to restart server
server.save
server.quit
```

---

### Example 2: Testing New Configuration

**Scenario:** Just configured plugin for first time

```bash
# Check configuration is valid
jsstatstatus
# Output: Configuration: Valid, Status: Active

# Generate some test events (kill a barrel, gather wood, etc.)
# ...

# Check events are being queued
jsstatstatus
# Output: Queue Size: 5 events

# Force send to test API connection
jsstatsave
# Output: Forcing API request with 5 events...

# Check web application leaderboard to verify data arrived
```

---

### Example 3: Troubleshooting API Issues

**Scenario:** Events not appearing on leaderboard

```bash
# Enable advanced logging in config first
# Then reload: oxide.reload JSExtendedStats

# Check status
jsstatstatus
# Output: Queue Size: 1523 events (⚠️ Queue growing)

# This means API requests are failing
# Check web app is running and SECRET_KEY matches

# After fixing issue, force send
jsstatsave

# Verify it worked
jsstatstatus
# Output: Queue Size: 0 events
```

---

### Example 4: Clearing Test Data

**Scenario:** Finished testing, want to clear test events

```bash
# Check queue
jsstatstatus
# Output: Queue Size: 89 events

# Clear without sending (data will be lost)
jsstatclear
# Output: Event queue cleared (89 events removed)

# Verify cleared
jsstatstatus
# Output: Queue Size: 0 events
```

---

## 🔒 Permission Error Handling

### Player Without Permission

**Command:**
```
jsstatsave
```

**Output:**
```
You don't have permission to use this command
```

**Solution:**

Admin grants permission:
```
oxide.grant user PlayerName jsextendedstats.admin
```

Now player can use command.

---

### Server Console

**Server console has no restrictions:**

```
server.command jsstatsave
```

Always works, regardless of permissions.

---

## 📊 Queue Management

### Understanding Queue Size

**Normal Queue Sizes:**

| Queue Size | Status | Action |
|------------|--------|--------|
| 0-500 | ✅ Normal | No action needed |
| 500-1000 | ⚠️ Moderate | Monitor API connection |
| 1000-5000 | ⚠️ High | Check API, consider `jsstatsave` |
| 5000-10000 | ❌ Critical | API likely failing, troubleshoot immediately |
| 10000+ | ❌ At Limit | Oldest events being dropped, fix API urgently |

---

### Queue Protection

The plugin has a **10,000 event limit** to prevent memory overflow.

**When limit reached:**
```
Queue size (10247) exceeded maximum (10000). Removing 247 oldest events.
```

**This means:**
- Oldest 247 events were dropped (lost)
- Queue reset to 10,000 events
- New events still being queued
- **Fix API connection immediately to prevent more data loss**

---

## 🔧 Advanced Usage

### Scheduled Queue Flush

**Use cron or scheduled tasks:**

```bash
# Every 30 minutes, force flush queue
*/30 * * * * rcon jsstatsave
```

**Benefits:**
- Ensures regular data synchronization
- Reduces queue size
- Faster recovery if API goes down

---

### Monitoring Script

**Create monitoring script:**

```bash
#!/bin/bash
# check_queue.sh

QUEUE_SIZE=$(rcon jsstatstatus | grep "Queue Size" | awk '{print $3}')

if [ "$QUEUE_SIZE" -gt 1000 ]; then
  echo "WARNING: Queue size is $QUEUE_SIZE"
  # Send alert, trigger flush, etc.
fi
```

---

### Pre-Restart Hook

**In server management script:**

```bash
#!/bin/bash
# restart_server.sh

echo "Flushing stats queue..."
rcon jsstatsave
sleep 5

echo "Saving server..."
rcon server.save

echo "Restarting..."
rcon server.quit
```

---

## 📖 Command Reference Table

| Command | Permission Required | Description | Data Loss Risk |
|---------|-------------------|-------------|----------------|
| `jsstatsave` | jsextendedstats.admin | Send queued events to API | ❌ No (saves data) |
| `jsstatclear` | jsextendedstats.admin | Clear queue without sending | ⚠️ Yes (deletes all queued events) |
| `jsstatstatus` | jsextendedstats.admin | Show plugin status | ❌ No (read-only) |

---

## 🔗 Related Documentation

- **[Rust Plugin Setup](Rust-Plugin)** - Plugin configuration
- **[API Integration](API-Integration)** - API endpoint details
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Environment Variables](Environment-Variables)** - Web app configuration

---

## 💡 Best Practices

### Regular Monitoring

**Check status daily:**
```
jsstatstatus
```

If queue growing consistently, investigate API connection.

---

### Before Maintenance

**Always flush before:**
- Server restarts
- Plugin reloads
- Configuration changes
- Updates/patches

```bash
jsstatsave          # Flush queue
oxide.reload JSExtendedStats  # Then reload
```

---

### Testing Changes

**Safe testing workflow:**
```bash
jsstatstatus        # Note current state
# Make configuration change
oxide.reload JSExtendedStats
jsstatstatus        # Verify still valid
jsstatsave          # Test API connection
```

---

### Avoid Data Loss

**Never use `jsstatclear` on production unless:**
- Queue is corrupted and preventing plugin operation
- You're certain the data is worthless
- You've investigated and confirmed data is duplicate/invalid

**Always prefer `jsstatsave` to preserve data.**

---

## 🆘 Emergency Commands

### Plugin Not Responding

```
oxide.reload JSExtendedStats
jsstatstatus
```

---

### Queue at Limit

```
jsstatsave    # Try to send
# If fails, check API
# Fix API, then:
jsstatsave    # Try again
```

---

### Configuration Invalid

```
# Check config file
cat oxide/config/JSExtendedStats.json

# Fix ApiURL and SecretKey
# Then:
oxide.reload JSExtendedStats
jsstatstatus  # Verify now valid
```

---

## 📝 Notes

- All commands are case-sensitive
- Commands can be run from:
  - F1 console (in-game)
  - Server console
  - RCON
  - Remote admin tools
- Server console bypasses permission checks
- Players need `jsextendedstats.admin` permission
- No aliases or shortened versions available
