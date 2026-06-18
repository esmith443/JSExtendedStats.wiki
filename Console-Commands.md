# Console Commands

JSExtendedStats supports console commands directly in Pterodactyl panel.

## How to Use

1. Go to your Pterodactyl panel
2. Click **Console** tab
3. Type commands directly into the console input
4. Press Enter

## Available Commands

### help
Show all available commands.

```
help
```

Output:
```
=== Available Commands ===
  help                           - Show available commands
  setup-admin                    - Reconfigure admin username and password
  change-admin-password          - Change admin password only (keeps username)
  hash-password <password>       - Generate a bcrypt hash for a password
  wipe <serverid>                - Wipe all stats for a specific server
  list-servers                   - List all registered servers
  stop                           - Stop the server gracefully
```

---

### setup-admin
Reconfigure admin credentials (username and password).

```
setup-admin
```

**Interactive wizard**:
1. Enter new username (min 3 chars)
2. Enter new password (min 8 chars)
3. Confirm password

**Warning**: Overwrites existing admin credentials!

---

### change-admin-password
Change admin password only (keeps current username).

```
change-admin-password
```

**Interactive wizard**:
1. Enter new password (min 8 chars)
2. Confirm password

Updates password in `.env` file automatically.

---

### hash-password
Generate bcrypt hash for a password (useful for manual .env editing).

```
hash-password YourPassword123
```

Output:
```
=== Generated Hash ===
$2b$12$abcdefghijklmnopqrstuvwxyz...

Add this to your .env file:
ADMIN_PASSWORD=$2b$12$abcdefghijklmnopqrstuvwxyz...
```

---

### list-servers
Show all registered Rust servers and their status.

```
list-servers
```

Output:
```
=== Registered Servers ===
  1               - RustyRats Main          🟢 Online (Last heartbeat: 12/1/2024 3:45:12 PM (45s ago))
  2               - RustyRats 2x            🔴 Offline (Last heartbeat: Never)
```

Shows:
- Server ID
- Server name
- Online/offline status
- Last heartbeat time

---

### wipe
Permanently delete all stats for a specific server.

```
wipe <serverid>
```

Example:
```
wipe 1
```

**Warning**:
- This action CANNOT be undone!
- 3-second delay before execution
- Deletes all player records for that server

---

### stop
Gracefully shut down the server.

```
stop
```

Stops the application (Pterodactyl will show server as stopped).

---

## Common Use Cases

### Reset Admin Password
If you forgot your admin password:

```
change-admin-password
```

Follow prompts to set new password.

---

### Create New Admin Account
To completely change admin credentials:

```
setup-admin
```

Enter new username and password.

---

### Check Server Status
See which Rust servers are sending heartbeats:

```
list-servers
```

If server shows offline, check:
- Rust plugin is loaded
- ApiURL is correct
- SecretKey matches

---

### Clear Server Stats
Before a new wipe, clear old stats:

```
list-servers
```
(Note the server ID)

```
wipe 1
```
(Replace 1 with your server ID)

---

## Notes

- Commands work in **Pterodactyl console** (not SSH/terminal)
- Interactive commands (setup-admin, change-admin-password) wait for your input
- All password hashing is automatic (bcrypt, 12 rounds)
- Changes to `.env` are applied immediately (no restart needed)

## Troubleshooting

**Command not working?**
- Ensure server is running
- Check you typed command correctly
- Type `help` to see all commands

**Setup wizard not responding?**
- Check Pterodactyl console shows the prompts
- Type your response and press Enter
- Wait for password hashing (takes a few seconds)

**Can't login after password change?**
- Verify change was successful (check console output)
- Try typing password carefully (case-sensitive)
- Use `change-admin-password` again if needed
