# 🚀 Node.js Deployment using Docker + GitHub Actions + VPS

---

# 📌 Overview

This project uses:

* Docker 🐳
* Docker Compose ⚡
* GitHub Actions 🤖
* VPS (Linux Server) 🌐

👉 Automatically deploys your app when you push to `main`

---

# 🧠 How It Works

1. You push code to GitHub
2. GitHub Actions runs
3. Connects to VPS via SSH
4. Pulls latest code
5. Rebuilds Docker containers
6. App updates automatically 🚀

---

# 📂 Project Structure

```id="v6hwd9"
project/
│
├── client/
├── server/
├── docker-compose.yml
├── .github/workflows/deploy.yml
└── .env
```

---

# ⚙️ GitHub Action File

```yaml id="fg91qz"
name: Deploy NodeJS Application to VPS

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Deploy Via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /var/www/html
            git reset --hard
            git pull origin main
            docker compose down
            docker compose up -d --build
```

---

# 🔐 GitHub Secrets Setup

Go to:

👉 Settings → Secrets → Actions

Add:

```id="sxepvc"
HOST=your_server_ip
USERNAME=your_server_user
SSH_KEY=your_private_key
```

---

# 🐳 Docker Compose Example

```yaml id="3rksz6"
services:
  server:
    build:
      context: ./server
    ports:
      - "5000:5000"

  client:
    build:
      context: ./client
    ports:
      - "4173:4173"
    depends_on:
      - server
```

---

# 🚀 Deployment Flow

## Step 1: Push code

```id="5m6r7t"
git push origin main
```

## Step 2: GitHub Actions triggers

## Step 3: Server executes

```id="98t2z7"
git pull
docker compose up -d --build
```

---

# ⚡ Commands Used

## Start containers

```id="m8rzot"
docker compose up -d
```

## Rebuild containers

```id="g6d0v7"
docker compose up -d --build
```

## Stop containers

```id="3bx1bw"
docker compose down
```

---

# 🧠 Why Use This Setup?

✅ Automatic deployment
✅ No manual SSH needed
✅ Fast updates
✅ Production-ready

---

# ⚠️ Common Issues

❌ Docker not installed on VPS
❌ Wrong SSH key
❌ Wrong folder path
❌ Port already in use

---

# 💡 Pro Tips

✔ Use `.env` for secrets
✔ Use multi-stage Docker builds
✔ Add Nginx for production
✔ Use domain + SSL (HTTPS)

---

# 🔥 Future Improvements

* Add Nginx reverse proxy
* Add SSL with Let's Encrypt
* Add monitoring (PM2 / logs)
* Add CI tests before deploy

---

# 🏁 Final Summary

👉 Push code → Auto deploy 🚀

👉 Docker handles containers
👉 GitHub Actions handles automation

