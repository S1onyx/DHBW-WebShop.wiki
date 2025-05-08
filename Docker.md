# Docker

This project uses **Docker Compose** to orchestrate the entire full-stack webshop.

---

## 📦 Containers

| Service   | Description                         | Role                                 |
|-----------|-------------------------------------|--------------------------------------|
| `db`      | PostgreSQL 16                       | Relational database                  |
| `backend` | Node.js server                      | Serves REST API                      |
| `frontend`| Static content                      | HTML/CSS/JS delivery (via nginx)     |
| `nginx`   | Reverse proxy                       | Exposes frontend and API             |

---

## ⚙️ Docker Compose

Compose brings everything together:

```bash
docker compose up
```

It reads `docker-compose.yml`, which defines:

- Build instructions via Dockerfiles
- Environment variables
- Volume mappings
- Service dependencies
- Exposed ports

### Example:

```yaml
services:
  db:
    image: postgres:16
    volumes: [...]
    environment: [...]
  backend:
    build:
      context: .
      dockerfile: ./docker/Dockerfile.backend
  frontend:
    build:
      context: .
      dockerfile: ./docker/Dockerfile.frontend
  nginx:
    image: nginx:latest
    volumes:
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf
```

---

## 🧹 Cleanup

To stop and remove everything:

```bash
docker compose down -v
```
