# Complete Guide: DigitalOcean Deployment with Nginx, PM2, and GitHub Actions CI/CD

> A step-by-step walkthrough for deploying Node.js applications to DigitalOcean with automated CI/CD pipeline

## 📖 Introduction

Setting up a production-ready deployment pipeline can be challenging when working with multiple technologies. This guide walks through creating a robust deployment setup that automatically deploys your Node.js application to a DigitalOcean server.

**By the end of this guide, you'll have:**
- A properly configured Nginx reverse proxy with SSL
- A Node.js application managed by PM2
- An automated GitHub Actions CI/CD pipeline

## Part 1: DigitalOcean Droplet Setup

### Step 1: Create DigitalOcean Droplet

1. **Login to DigitalOcean** and click "Create Droplet"
2. **Choose Ubuntu 20.04 LTS** or later
3. **Select your preferred plan** (Basic $5/month is sufficient for small apps)
4. **Choose a datacenter region** closest to your users
5. **Add SSH key** or use password authentication
6. **Create the droplet** and note the IP address

### Step 2: Initial Server Setup

Connect to your droplet via SSH:
```bash
ssh root@[YOUR_DROPLET_IP]
```

Update the system packages:
```bash
apt update && apt upgrade -y
```

### Step 3: Install Required Software

**Install Node.js:**
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
apt install nodejs -y
```

**Install Nginx:**
```bash
apt install nginx -y
```

**Install Certbot for SSL certificates:**
```bash
apt install certbot python3-certbot-nginx -y
```

**Install Git:**
```bash
apt install git -y
```

### Step 4: Domain Configuration

#### Point Your Domain to Droplet

In your domain provider's DNS settings (Cloudflare, Namecheap, etc.):

1. **Go to DNS management** for voultrex.com
2. **Create an A record:**
   - **Name/Host:** api
   - **Type:** A
   - **Value:** [YOUR_DROPLET_IP]
   - **TTL:** 300 (5 minutes)

Wait 5-15 minutes for DNS propagation to complete.

#### Verify DNS Setup

Test if your domain points to your server:
```bash
dig api.voultrex.com
# Should show your droplet IP
```

### Step 5: Basic Firewall Setup

Enable UFW firewall:
```bash
ufw enable
ufw allow ssh
ufw allow 'Nginx Full'
ufw status
```

## ⚙️ Part 2: Nginx Configuration

### Understanding the Setup

Our configuration routes traffic from your domain through Nginx to your Node.js application:
```
Internet → Domain (api.voultrex.com) → Nginx → Node.js App (localhost:3002)
```

### Step 1: Edit Nginx Configuration

Edit your default Nginx site configuration:

```bash
sudo nano /etc/nginx/sites-enabled/default
```

### Step 2: Nginx Configuration File

Replace the content with this configuration:

```nginx
server {
    server_name api.voultrex.com;
    
    location / {
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_pass http://localhost:3002;
    }
    
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/api.voultrex.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/api.voultrex.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = api.voultrex.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot
    
    server_name api.voultrex.com;
    listen 80;
    return 404; # managed by Certbot
}
```

### Step 3: Test and Reload Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Step 4: Verify DNS Setup

Your domain should already be pointing to your droplet from Part 1. Verify it's working:
```bash
dig api.voultrex.com
# Should return your droplet IP
```

### Step 5: Enable HTTPS with Let's Encrypt

Once DNS is pointing correctly:

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d api.voultrex.com
```

Certbot will automatically:
- Install an SSL certificate
- Update your Nginx config with SSL settings

**After this setup:**
- `https://api.voultrex.com/api/v1/health-check` will proxy to
- `http://localhost:3002/api/v1/health-check` on your server

## Part 3: PM2 Process Management

### Step 1: Install PM2

```bash
sudo npm install -g pm2
```

### Step 2: Start Your Node.js Application

**If your app runs from a built file:**
```bash
pm2 start dist/index.js --name your-app-name
```

**If your app runs with npm start:**
```bash
pm2 start npm --name your-app-name -- run start
```

### Step 3: Save PM2 Process List

```bash
pm2 save
pm2 startup
```

Follow the command PM2 prints after `pm2 startup` to enable auto-start on boot.

### Step 4: Common PM2 Commands

```bash
pm2 list                    # Show all apps
pm2 logs your-app-name      # View logs
pm2 restart your-app-name   # Restart
pm2 stop your-app-name      # Stop
pm2 delete your-app-name    # Remove from PM2
```

## 🤖 Part 4: GitHub Actions CI/CD Pipeline

### Step 1: Generate SSH Key for GitHub

On your local machine:
```bash
ssh-keygen -t ed25519 -C "github-deploy" -f ~/.ssh/github_deploy_key
```

This creates:
- `github_deploy_key` (private key)
- `github_deploy_key.pub` (public key)

Add the **public key** (`.pub`) to your server's `~/.ssh/authorized_keys`.

### Step 2: GitHub Repository Secrets

In your GitHub repository, go to: **Settings → Secrets and variables → Actions → Repository secrets**

Add these secrets:

| **Secret Name** | **Value** |
|-----------------|-----------|
| `DO_SSH_KEY` | Contents of `github_deploy_key` (private key) |
| `DO_HOST` | [YOUR_SERVER_IP] |
| `DO_USER` | root (or your deploy username) |
| `APP_DIR` | /path/to/your/app (app directory on server) |

### Step 3: GitHub Actions Workflow

Create `.github/workflows/deploy.yml` in your repository:

```yaml
name: Deploy to DigitalOcean

on:
  push:
    branches:
      - master

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup SSH
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.DO_SSH_KEY }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H ${{ secrets.DO_HOST }} >> ~/.ssh/known_hosts

      - name: Deploy to server
        run: |
          ssh ${{ secrets.DO_USER }}@${{ secrets.DO_HOST }} << 'EOF'
            cd ${{ secrets.APP_DIR }}
            git pull origin master
            npm install
            NODE_OPTIONS="--max-old-space-size=4096" npm run build

            npm run migrate-up:all

            npm i -g pm2
            pm2 restart your-app-name || pm2 start dist/index.js --name your-app-name
            pm2 save
          EOF
```

## 🔧 How It Works

### Deployment Flow

1. **Push to master branch** triggers GitHub Actions
2. **GitHub Actions connects** to your server via SSH
3. **Pulls latest code** from the repository
4. **Installs dependencies** with `npm install`
5. **Builds the application** with increased memory allocation
6. **Runs database migrations** (if applicable)
7. **Restarts PM2 process** or starts it if not running
8. **Saves PM2 configuration** for persistence

### Key Features

- **Automatic deployment** on every push to master
- **Memory optimization** with `NODE_OPTIONS="--max-old-space-size=4096"`
- **Database migrations** included in deployment process
- **PM2 process management** with automatic restart/start
- **SSL termination** at Nginx level
- **Zero-downtime deployment** with PM2 restart

### Memory Management

The `NODE_OPTIONS="--max-old-space-size=4096"` flag increases Node.js heap memory to 4GB during the build process, preventing out-of-memory errors during compilation.

## ✨ Conclusion

This setup provides:

**Nginx reverse proxy** routing traffic to your Node.js app  
**SSL/HTTPS** with automatic certificate management  
**PM2 process management** for reliability and auto-restart  
**Automated CI/CD** with GitHub Actions  
**Database migrations** included in deployment process  
**Memory optimization** for build processes  

Your application is now automatically deployed to `https://api.voultrex.com` whenever you push code to the master branch.

---

## 📋 Quick Reference

### File Structure
```
your-project/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── dist/           # Built files
├── src/            # Source code
├── package.json
└── README.md
```

### Important Commands
```bash
# Server management
pm2 list
pm2 logs your-app-name
pm2 restart your-app-name

# Nginx management
sudo nginx -t
sudo systemctl reload nginx

# SSL certificate renewal
sudo certbot renew --dry-run
```

---

**🎉 This guide provides a production-ready deployment pipeline for Node.js applications on DigitalOcean.**
