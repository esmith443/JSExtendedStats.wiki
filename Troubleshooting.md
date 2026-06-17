# 🛠️ Troubleshooting

## Server won't start
- Verify database credentials in `.env`
- Confirm `schema.sql` was imported (5 tables should exist)
- Check MySQL service is running
- Review Pterodactyl console for error messages

## Can't access admin panel / Forgot password
```bash
# Type in Pterodactyl console:
change-admin-password
```

## Setup wizard not appearing
- Check if `ADMIN_USERNAME` and `ADMIN_PASSWORD` exist in `.env`
- Delete those lines to trigger wizard again
- Or use `setup-admin` console command

## Stats not updating from Rust server
- Verify included plugin is installed on your Rust server
- Check plugin configuration has correct API URL
- Confirm `secretKey` in plugin matches Admin > Settings
- Ensure `serverid` in plugin is registered in Admin > Servers
- Check Pterodactyl console for incoming API requests

## Console commands not working
- Verify "CommandHandler started" in startup logs
- Type commands directly in console
- Try restarting the server

## Port already in use
- Change `PORT` in `.env`
- Or use different Pterodactyl allocation

## WebSocket/Socket.IO errors
- Enable "Websockets Support" in Nginx Proxy Manager
- Add your domain to `ALLOWED_ORIGINS` in `.env`

## Session/cookie issues behind proxy
- Set `TRUST_PROXY=true` in `.env`
- Set `NODE_ENV=production`
- Generate unique `SESSION_SECRET`

## "npm not found" in Pterodactyl
- Ensure using Node.js egg (v18+), not generic egg
- Check `package.json` exists in root directory

---

**Need more help?**
- [Environment Variables](Environment-Variables)
- [Nginx Setup](Nginx-Setup)
- Contact: [emma-tech.net](https://emma-tech.net)
