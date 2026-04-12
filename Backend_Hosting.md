# VPS Hosting and Deployment Guide

This guide documents the full setup for deploying the backend on a VPS, including system preparation, services, SSL, and CI/CD.

## 1. System Update & Base Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg lsb-release git nginx ufw
```

## 2. Install Docker & Docker Compose

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker

docker --version
docker compose version
```

## 3. Configure Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

## 4. Install Node.js, Yarn, PM2

```bash
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

sudo npm install -g yarn
sudo npm install -g pm2
```

## 5. Install PostgreSQL

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```

## 6. Configure PostgreSQL Password

```bash
sudo -i -u postgres
psql
ALTER USER postgres PASSWORD 'root';
\q
exit
```

## 7. Enable PostgreSQL Remote Access

```bash
sudo nano /etc/postgresql/17/main/postgresql.conf
# listen_addresses = '*'
sudo nano /etc/postgresql/17/main/pg_hba.conf
# host    all             all             0.0.0.0/0               md5
sudo ufw allow 5432/tcp
sudo systemctl restart postgresql
```

## 8. Prepare Backend Directory

```bash
sudo mkdir -p /var/www/backend
sudo chown -R $USER:$USER /var/www/backend
cd /var/www/backend
```

## 9. Clone Project Repository

```bash
git clone <your-repo-url>
cd <project-folder>
```

## 10. Install Dependencies

```bash
yarn install
```

## 11. Setup Environment Variables

```bash
nano .env
```

## 12. Run Database Migration

```bash
npx prisma migrate deploy
```

## 13. Build Backend

```bash
yarn build
```

## 14. Start Backend Using PM2

```bash
pm2 start dist/src/main.js --name backend
pm2 save
pm2 startup
```

## 15. Setup Docker Services (Redis + MinIO)

```bash
nano /var/www/docker-compose.yml
```

## Past it

```bash
version: "3.9"

services:

  redis:
    image: redis:7
    container_name: redis
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  minio:
    image: minio/minio
    container_name: minio
    restart: always
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    command: server /data --console-address ":9001"
    volumes:
      - minio_data:/data

volumes:
  redis_data:
  minio_data:
```

## 16. Start Docker Services

```bash
cd /var/www
docker compose up -d

docker ps
```

## 17. Create DNS Record for backend

```text
backend.yourdomain.com → VPS_IP
```

## 18. Create Nginx Backend Config

```bash
sudo nano /etc/nginx/sites-available/backend
```

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name backend.yourdomain.com;

    location / {
        proxy_pass http://localhost:4000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## 19. Enable Backend Config

```bash
sudo ln -s /etc/nginx/sites-available/backend /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## 20. Install Certbot (SSL)

```bash
sudo snap install core
sudo snap refresh core
sudo apt remove certbot -y
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

## 21. Generate SSL Certificates

```bash
sudo certbot --nginx -d backend.yourdomain.com
```

## 22. Create DNS Record for Storage

```text
storage.yourdomain.com → VPS_IP
```

## 23. Create Nginx Config for MinIO Storage

```bash
sudo nano /etc/nginx/sites-available/storage
```

```nginx
server {
    listen 80;

    server_name storage.yourdomain.com;

    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:9000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 24. Enable Storage Config

```bash
sudo ln -s /etc/nginx/sites-available/storage /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## 25. Generate SSL for Storage

```bash
sudo certbot --nginx -d storage.yourdomain.com
```

## 26. Restart MinIO Container

```bash
docker restart minio
```

## 27. Install MinIO Client

```bash
curl https://dl.min.io/client/mc/release/linux-amd64/mc -o mc
chmod +x mc
sudo mv mc /usr/local/bin/
```

## 28. Connect MinIO CLI

```bash
mc alias set local http://127.0.0.1:9000 minioadmin minioadmin
```

## 29. Create Storage Bucket

```bash
mc mb local/public
```

## 30. Make Bucket Public

```bash
mc anonymous set download local/public
```

## 31. Verify Bucket

```bash
mc ls local
mc anonymous get local/public
```

## 32. Restart Backend

```bash
pm2 restart backend
```

<!-- ## 33. Verify Services

```bash
pm2 list
docker ps
sudo systemctl status nginx
``` -->

## 33. Setup SSH Key For Deployment

Generate SSH key locally:

```bash
ssh-keygen -t ed25519 -C "deploy"
```

Copy public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the key to VPS:

```bash
nano ~/.ssh/authorized_keys
```

Paste the public key and save.

## 34. Create Deployment Script On VPS

```bash
nano /var/www/deploy.sh
```

```bash
#!/bin/bash

cd /var/www/backend/<project-folder>

git pull origin main

yarn install

npx prisma migrate deploy

yarn build

pm2 restart backend
```

Make executable:

```bash
chmod +x /var/www/deploy.sh
```

## 35. Add GitHub Repository Secrets

Add the following secrets in:

GitHub -> Repository -> Settings -> Secrets -> Actions

```text
VPS_HOST
VPS_USER
VPS_SSH_KEY
VPS_PORT
```

Example values:

```text
VPS_HOST=123.45.67.89
VPS_USER=root
VPS_PORT=22
VPS_SSH_KEY=<private ssh key>
```

## 36. Create GitHub Actions Workflow

Create directory:

```bash
mkdir -p .github/workflows
```

Create workflow file:

```bash
nano .github/workflows/deploy.yml
```

```yaml
name: Deploy Backend

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: yarn install

      - name: Build project
        run: yarn build

      - name: Deploy to VPS
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          port: ${{ secrets.VPS_PORT }}
          script: |
            /var/www/deploy.sh
```

## 37. Test CI/CD Deployment

Push changes to GitHub:

```bash
git add .
git commit -m "setup deployment pipeline"
git push origin main
```

## 38. Verify Deployment

```bash
pm2 list

docker ps
sudo systemctl status nginx
```

## Deployment Flow

Developer Push Code → GitHub
        ↓
GitHub Actions Workflow
        ↓
SSH Connection To VPS
        ↓
deploy.sh Script Runs
        ↓
Pull Latest Code
Install Dependencies
Run Prisma Migration
Build Backend
Restart PM2
