# Frontend Hosting and Deployment Guide

This guide documents the full setup for deploying a frontend application on a VPS, including system preparation, Nginx hosting, SSL, and CI/CD deployment.

## 1. System Update & Base Packages

```bash
sudo apt update
sudo apt install -y nginx ufw
```

## 2. Install Node.js and Yarn

```bash
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

node -v
npm -v

sudo npm install -g yarn
```

## 3. Configure Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

## 4. Prepare Frontend Directory

```bash
sudo mkdir -p /var/www/frontend
sudo chown -R $USER:$USER /var/www/frontend
cd /var/www/frontend
```

## 5. Clone Project Repository

```bash
git clone <your-repo-url>
cd <project-folder>
```

## 6. Install Dependencies

```bash
yarn install
```

## 7. Setup Environment Variables

```bash
nano .env
```

## 8. Build Frontend
(React / Next.js / Vite)

```bash
yarn build
```

> If your frontend framework uses a different output folder, update the deploy steps below accordingly. Common examples are `dist`, `build`, or `.next`.

## 9. Create DNS Record for Frontend

```text
frontend.yourdomain.com -> VPS_IP
```

## 10. Create Nginx Frontend Config

```bash
sudo nano /etc/nginx/sites-available/frontend
```

```nginx
server {
		listen 80;
		listen [::]:80;

		server_name frontend.yourdomain.com;

		root /var/www/frontend/<project-folder>/dist;
		index index.html;

		location / {
				try_files $uri $uri/ /index.html;
		}

		<!-- location ~* \.(js|css|png|jpg|jpeg|gif|svg|ico|webp|woff|woff2|ttf|eot)$ {
				expires 30d;
				add_header Cache-Control "public, max-age=2592000, immutable";
				try_files $uri =404;
		} -->
}
```

## 11. Enable Frontend Config

```bash
sudo ln -s /etc/nginx/sites-available/frontend /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## 12. Install Certbot (SSL)

```bash
sudo snap install core
sudo snap refresh core
sudo apt remove certbot -y
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

## 13. Generate SSL Certificates

```bash
sudo certbot --nginx -d frontend.yourdomain.com
```

## 14. Verify Deployment

```bash
pm2 list
sudo systemctl status nginx
```


## 15. Add GitHub Repository Secrets for CI/CD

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

## 16. Create GitHub Actions Workflow

Create directory:

```bash
mkdir -p .github/workflows
```

Create workflow file:

```bash
nano .github/workflows/frontend-deploy.yml
```

```yaml
name: Deploy Frontend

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
						cd /var/www/frontend/<project-folder>
                        git pull origin main
                        yarn install
                        yarn build
                        sudo systemctl restart frontend || true
```

## 17. Test CI/CD Deployment

Push changes to GitHub:

```bash
git add .
git commit -m "setup frontend deployment pipeline"
git push origin main
```

## 18. Verify Deployment

```bash
sudo systemctl status nginx
curl -I https://frontend.yourdomain.com
```

## Deployment Flow

Developer Push Code -> GitHub
				↓
GitHub Actions Workflow
				↓
SSH Connection To VPS
				↓
deploy-frontend.sh Script Runs
				↓
Pull Latest Code
Install Dependencies
Run Frontend Build
Reload Nginx
