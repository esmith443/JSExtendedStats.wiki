# Installation

Install JSExtendedStats on Pterodactyl Panel.

## Prerequisites

- Pterodactyl Panel with Node.js egg
- MySQL database access
- SFTP credentials

## Step 1: Upload Files

**Using SFTP (Recommended)**:
1. Get SFTP details: **Files** → **Launch SFTP**
2. Connect with FileZilla or WinSCP
3. Upload the entire `nodejs` folder contents to your server root

**Using File Manager**:
1. Go to **Files** in Pterodactyl
2. Upload files one by one (slow for many files)

## Step 2: Create Database

In your MySQL server:

```sql
CREATE DATABASE ruststats CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'ruststats'@'%' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON ruststats.* TO 'ruststats'@'%';
FLUSH PRIVILEGES;
```

## Step 3: Import Schema

1. In Pterodactyl File Manager, open `database/schema.sql`
2. Copy all contents
3. Run in your MySQL database (phpMyAdmin or command line)

This creates all required tables.

## Step 4: Configure Environment

1. In Pterodactyl File Manager, rename `.env.example` to `.env`
2. Edit `.env` with your settings:

```env
NODE_ENV=production
PORT=3000

DB_HOST=localhost
DB_PORT=3306
DB_USER=ruststats
DB_PASSWORD=your_secure_password
DB_NAME=ruststats

ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourStrongPassword123

SESSION_SECRET=generate_random_32_char_string_here
```

**Important**: Generate a random SESSION_SECRET (32+ characters)

## Step 5: Start Server

Pterodactyl automatically installs dependencies and starts the server when you click **Restart**.

The panel runs:
1. `npm install` (installs dependencies)
2. `npm start` (starts server via `node src/server.js`)

## Step 6: Verify

Check console for:
```
✓ Database connected successfully
✓ Server running on port 3000
```

Access: `http://your-ip:3000`

## Next Steps

- [Configure](Configuration) additional settings
- [Install Rust Plugin](Rust-Plugin) to track stats
