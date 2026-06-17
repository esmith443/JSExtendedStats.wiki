# 🚀 Installation Guide

## Pterodactyl Panel (Recommended)

### 1. Create Pterodactyl Server
- Create a new server using the **Node.js egg**
- Allocate at least **512MB RAM** (1GB recommended)
- Assign a **port allocation** (e.g., 25565, 3000, etc.)
- **Note the port number** - you'll need it for step 3

### 2. Upload Files
- Upload the entire `nodejs` folder to your Pterodactyl server
- Ensure `package.json` is in the root directory

### 3. Configure Database & Environment
Create a MySQL database named `ruststats`:

```sql
CREATE DATABASE ruststats CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Import the database schema:
```bash
mysql -u username -p ruststats < database/schema.sql
```

This creates 5 tables:
- `ruststats_primary` - Player statistics
- `ruststats_config` - Site configuration
- `ruststats_servers` - Server registry
- `ruststats_branding` - Logos and images
- `ruststats_theme` - Color customization

Copy and configure `.env`:
```bash
cp .env.example .env
```

Edit `.env` with your configuration:
```env
PORT=3000                    # IMPORTANT: Match your Pterodactyl allocation
DB_HOST=your_mysql_host
DB_PORT=3306
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=ruststats
NODE_ENV=development         # Change to production when using reverse proxy
```

### 4. First Start
1. Start the server from Pterodactyl console
2. **Interactive Setup Wizard** will run automatically
3. Enter admin username (minimum 3 characters)
4. Enter admin password (minimum 8 characters)
5. Password is automatically hashed and saved to `.env`
6. Wizard only runs once on first startup

### 5. Access Your Site
- **Website**: `http://your-ip:PORT`
- **Admin Panel**: `http://your-ip:PORT/admin/login`

---

## 🔧 Post-Installation Setup

### 1. Login to Admin Panel
Use the credentials you created during first-run setup.

### 2. Configure Site Settings
- Navigate to **Admin > Settings**
- Set your site name
- Generate and save a **secret key** for API authentication
- Copy the secret key for your Rust plugin configuration

### 3. Register Rust Servers
- Navigate to **Admin > Servers**
- Click "Add Server"
- Enter unique Server ID (e.g., `server1`, `main`, `vanilla`)
- Enter display name (e.g., "Main 5x Server")

### 4. Install & Configure Included Rust Plugin
JSExtendedStats includes a Rust plugin for your game server.

Upload the plugin to your Rust server and configure:
```json
{
  "ApiURL": "http://your-ip:PORT/api/update",
  "SecretKey": "your_secret_key_from_admin_panel",
  "ServerID": "server1"
}
```

### 5. Optional: Customize Theme
- Navigate to **Admin > Theme**
- Customize any of the 29 color options
- Export theme to save or share your configuration

### 6. Optional: Add Branding
- Navigate to **Admin > Branding**
- Upload server logo, favicon, background image
- Configure "Back to Site" button

---

**Next Steps:**
- [Configure Environment Variables](Environment-Variables)
- [Setup Nginx Reverse Proxy](Nginx-Setup)
- [Connect Your Rust Server](API-Integration)
