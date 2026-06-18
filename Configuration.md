# Configuration

Configure JSExtendedStats for your server.

## Web Application Config

Edit `.env` file in Pterodactyl File Manager:

```env
# Database
DB_HOST=localhost
DB_USER=leaderboard
DB_PASSWORD=your_password
DB_NAME=leaderboard

# Server
PORT=3000
SECRET_KEY=generate_random_string_here

# Admin (First-time setup)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=changeme123

# Server Info
SERVER_NAME=My Rust Server
SERVER_ID=1
```

### Important Settings

**DB_HOST**: Your MySQL server IP (usually `localhost`)
**DB_USER**: Database username
**DB_PASSWORD**: Database password
**DB_NAME**: Database name

**SECRET_KEY**: Random string for security (min 32 characters)
**PORT**: Web server port (default: 3000)

**ADMIN_USERNAME/PASSWORD**: Login credentials (change after first login!)

## Rust Plugin Config

After installing the plugin, edit `oxide/config/JSExtendedStats.json`:

```json
{
  "ApiURL": "http://your-leaderboard-ip:3000/api/update",
  "SecretKey": "same_as_web_app_secret_key",
  "ServerID": "1",
  "Count suicide kills": false,
  "Count environment kills": false,
  "UntrackedPlayerIds": [],
  "Advanced Logging": false,
  "Wipe Stats Table On New Save": false
}
```

### Plugin Settings

**ApiURL**: Your leaderboard API endpoint
**SecretKey**: Must match web app SECRET_KEY
**ServerID**: Unique ID for this Rust server (1, 2, 3...)

**Count suicide kills**: Track suicide deaths
**Count environment kills**: Track environmental deaths (fall damage, etc.)
**UntrackedPlayerIds**: List of Steam64 IDs to ignore (admins)

**Advanced Logging**: Enable debug logging
**Wipe Stats Table On New Save**: Auto-clear stats on server wipe

## Multi-Server Setup

To track multiple Rust servers:

1. Each server needs unique **ServerID** in plugin config
2. Use same **ApiURL** and **SecretKey** for all
3. Web app automatically handles multiple servers

Example:
- Server 1: `"ServerID": "1"`
- Server 2: `"ServerID": "2"`
- Server 3: `"ServerID": "3"`

## Security

1. **Change admin password** after first login
2. **Generate random SECRET_KEY** (use password generator)
3. **Don't expose database** to internet
4. **Use strong database password**

## Applying Changes

**Web App**: Restart server in Pterodactyl
**Rust Plugin**: Type `o.reload JSExtendedStats` in Rust console

## Next Steps

- [Install Rust Plugin](Rust-Plugin) if not done
- Access admin panel at `http://your-ip:3000/admin`
