# Hostinger Deployment Guide

## Prerequisites
1. Build your React frontend: `npm run build` (creates `dist` folder)
2. Ensure your Node.js backend is running via PM2 or similar process manager

## Nginx Configuration Setup

### Step 1: Build Frontend
```bash
cd /path/to/your/project
npm run build
```

### Step 2: Update nginx.conf
Edit `nginx.conf` and replace:
- `your-domain.com` with your actual domain
- `/home/username/domains/your-domain.com/public_html/dist` with your actual Hostinger path
  - Typical Hostinger path: `/home/u123456789/domains/yourdomain.com/public_html/dist`

### Step 3: Copy Configuration to Hostinger
1. SSH into your Hostinger server
2. Copy the nginx.conf content to: `/etc/nginx/sites-available/your-domain.com`
3. Create symbolic link:
   ```bash
   sudo ln -s /etc/nginx/sites-available/your-domain.com /etc/nginx/sites-enabled/
   ```
4. Test configuration:
   ```bash
   sudo nginx -t
   ```
5. Reload nginx:
   ```bash
   sudo systemctl reload nginx
   ```

## Backend Setup (Node.js)

### Install PM2 (Process Manager)
```bash
npm install -g pm2
```

### Start Backend with PM2
```bash
cd backend
pm2 start src/server.js --name "fdsl-backend"
pm2 save
pm2 startup  # Follow instructions to enable auto-start on reboot
```

### Check Backend Status
```bash
pm2 status
pm2 logs fdsl-backend
```

## File Structure on Hostinger
```
/home/username/domains/your-domain.com/
├── public_html/
│   └── dist/              # Frontend build files (from npm run build)
├── backend/               # Backend Node.js application
│   └── src/
│       └── server.js
└── nginx.conf             # This configuration file
```

## Important Notes
1. **Backend Port**: Ensure your backend runs on port 5000 (or update the proxy_pass in nginx.conf)
2. **Environment Variables**: Set up `.env` file in backend directory with:
   - `PORT=5000`
   - Database connection strings
   - JWT secrets
   - Other required variables
3. **SSL/HTTPS**: Uncomment the HTTPS section in nginx.conf and configure SSL certificates
4. **Firewall**: Ensure port 5000 is accessible locally (not exposed publicly)

## Troubleshooting
- Check nginx error logs: `sudo tail -f /var/log/nginx/error.log`
- Check backend logs: `pm2 logs fdsl-backend`
- Verify backend is running: `curl http://localhost:5000/api/protected-test`
- Test nginx config: `sudo nginx -t`

