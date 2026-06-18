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
2. Upload files (slow for many files)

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

1. Rename `.env.example` to `.env`
2. Edit `.env` with database settings:

```env
NODE_ENV=production
PORT=3000

DB_HOST=localhost
DB_PORT=3306
DB_USER=ruststats
DB_PASSWORD=your_secure_password
DB_NAME=ruststats

SESSION_SECRET=generate_random_32_char_string_here
```

**Important**:
- Generate a random SESSION_SECRET (32+ characters)
- Do NOT set ADMIN_USERNAME or ADMIN_PASSWORD yet (first-time setup handles this)

## Step 5: Start Server

Click **Restart** in Pterodactyl.

The server will:
1. Install dependencies automatically
2. Detect no admin credentials
3. Prompt you to create admin account

## Step 6: First-Time Admin Setup

In Pterodactyl console, you'll see:

```
╔════════════════════════════════════════════════════════════╗
║          JSExtendedStats - First Time Setup               ║
║                  by Emma Smith                             ║
╚════════════════════════════════════════════════════════════╝

Welcome! It looks like this is your first time running
JSExtendedStats. Let's set up your admin credentials.
```

Type in console:
1. **Enter admin username** (min 3 characters)
2. **Enter admin password** (min 8 characters)
3. **Confirm password**

The password is automatically hashed with bcrypt and saved to `.env`.

## Step 7: Verify

After setup, console shows:
```
✅ Setup Complete!
✅ Database connected successfully
✅ Server running on port 3000
```

Access: `http://your-ip:3000`

Login at: `http://your-ip:3000/admin/login`

## Next Steps

- [Configuration](Configuration) for advanced settings
- [Install Rust Plugin](Rust-Plugin) to track stats
- [Console Commands](Console-Commands) for management
