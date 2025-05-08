# Project Setup & Configuration

This wiki explains how to get started, configure, and run the DHBW WebShop.

---

## 🔧 Requirements

- Docker & Docker Compose
- Unix-based shell (Linux/macOS or WSL)
- Git (optional for cloning)
- (for dev mode) Node.js and npm

---

## 🚀 Starting the Project

### macOS/Linux

```bash
git clone https://github.com/your-username/DHBW-WebShop.git
cd DHBW-WebShop
./start.sh
```

### Windows

```cmd
git clone https://github.com/your-username/DHBW-WebShop.git
cd DHBW-WebShop
start.bat
```

Docker Compose will:
- Start PostgreSQL
- Start the Node.js backend
- Serve the frontend via nginx

---

## ⚙️ Environment Variables

Backend reads environment variables from `.env`:

```env
DATABASE_URL=postgres://postgres:postgres@db:5432/webshop
PORT=3000
```

In Docker, these are set directly in `docker-compose.yml`.

---

## 🐳 Docker Architecture

| Service   | Description                  | Port |
|-----------|------------------------------|------|
| `db`      | PostgreSQL database          | 5432 |
| `backend` | Node.js API server           | 3000 |
| `frontend`| Static HTML/CSS/JS site      | 1337 |
| `nginx`   | Reverse proxy and frontend   | 80   |

---

## 📁 File Overview

- `frontend/` – HTML/CSS/JS
- `backend/` – API and database logic
- `docker/` – Dockerfiles and nginx config
- `start.sh` / `start.bat` – Startup scripts

---

## 🔄 Reset Project

To remove all containers and volumes:

```bash
docker compose down -v
```

Then re-run:

```bash
./start.sh
# or on Windows
start.bat
```
