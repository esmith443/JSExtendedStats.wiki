# Installation

Step-by-step guide for installing JSExtendedStats on Pterodactyl Panel.

## Prerequisites

- Pterodactyl Panel with Node.js egg installed
- MySQL database created
- SFTP access to your server

## Step 1: Upload Files

### Option A: File Manager (Small Files)
1. Go to your Pterodactyl server
2. Click **Files** → **Upload**
3. Upload all files from the project

### Option B: SFTP (Recommended)
1. Get SFTP details from Pterodactyl (Files → SFTP Details)
2. Connect using FileZilla or WinSCP
3. Upload entire project folder

## Step 2: Install Dependencies

1. In Pterodactyl, go to **Startup** tab
2. Set **Startup Command**:
   ```
   npm install && npm start
   ```
3. Click **Restart Server**

The server will automatically install dependencies and start.

## Step 3: Configure Environment

1. Go to **Startup** tab
2. Set these environment variables:

| Variable | Value |
|----------|-------|
| `NODE_VERSION` | `18` or higher |
| `PORT` | `3000` (or your preferred port) |

## Step 4: Database Setup

1. Import the database schema:
   - In Pterodactyl File Manager, find `database.sql`
   - Copy contents
   - Run in your MySQL database (via phpMyAdmin or command line)

2. Create database user:
   ```sql
   CREATE DATABASE leaderboard;
   CREATE USER 'leaderboard'@'%' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON leaderboard.* TO 'leaderboard'@'%';
   FLUSH PRIVILEGES;
   ```

## Step 5: Verify Installation

1. Start the server in Pterodactyl
2. Check console for:
   ```
   Server running on port 3000
   Database connected successfully
   ```
3. Access your leaderboard at `http://your-ip:3000`

## Next Steps

- [Configure](Configuration) your settings
- [Install Rust Plugin](Rust-Plugin) to start tracking stats

## Troubleshooting

If installation fails, see [Troubleshooting](Troubleshooting).
