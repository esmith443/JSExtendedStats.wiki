# 🌐 Nginx Proxy Manager Setup

For custom domains with HTTPS:

## 1. Configure `.env`
```env
PORT=3000
HOST=0.0.0.0
NODE_ENV=production
TRUST_PROXY=true
SESSION_SECRET=<generate_random_32_chars>
```

Generate SESSION_SECRET:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## 2. Create Proxy Host in Nginx Proxy Manager
- **Domain Names**: `yourdomain.com`
- **Scheme**: `http`
- **Forward Hostname/IP**: Your server IP or `localhost`
- **Forward Port**: `3000`
- **Block Common Exploits**: ON
- **Websockets Support**: ON *(required for real-time features)*

## 3. SSL Certificate
- Enable "Force SSL"
- Request Let's Encrypt certificate
- Enable "HTTP/2 Support"

## 4. Custom Nginx Configuration
Add to Advanced tab:
```nginx
location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## 5. Update Included Rust Plugin Configuration
```json
{
  "ApiURL": "https://yourdomain.com/api/update"
}
```

---

**Troubleshooting:**
- [WebSocket/Socket.IO errors](Troubleshooting#websocketsocketio-errors)
- [Session/cookie issues behind proxy](Troubleshooting#sessioncookie-issues-behind-proxy)
