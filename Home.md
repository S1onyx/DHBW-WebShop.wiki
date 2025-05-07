# Project Setup & Configuration

This wiki explains how to get started, configure, and run the DHBW WebShop.

---

## 🔧 Requirements

- Docker & Docker Compose
- Unix-based shell (Linux/macOS or WSL)
- Git (optional for cloning)

---

## 🚀 Starting the Project

Clone and run the start script:

```bash
git clone https://github.com/your-username/DHBW-WebShop.git
cd DHBW-WebShop
./start.sh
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
| `frontend`| Static HTML/CSS/JS site      | —    |
| `nginx`   | Reverse proxy and frontend   | 80   |

---

## 📁 File Overview

- `frontend/` – HTML/CSS/JS
- `backend/` – API and database logic
- `docker/` – Dockerfiles and nginx config
- `start.sh` – Startup script

---

## 🔄 Reset Project

To remove all containers and volumes:

```bash
docker compose down -v
```

Then re-run:

```bash
./start.sh
```
