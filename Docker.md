# 🐳 Docker

This project uses **Docker Compose** to orchestrate the full-stack webshop — including backend, frontend, database, and reverse proxy.

---

## 📦 Containers Overview

```mermaid
flowchart TD
  subgraph "🛒 DHBW WebShop Stack"
    direction LR

    DB[(🗄️ PostgreSQL 16<br/>Relationale Datenbank)]
    BACKEND([⚙️ Node.js Backend<br/>REST API Server])
    FRONTEND([🌐 Statisches Frontend<br/>HTML / CSS / JS])
    NGINX([🔁 Nginx Proxy<br/>Reverse Proxy + Port 1337])
  end

  DB -- "verbindet sich über<br/>DATABASE_URL" --> BACKEND
  BACKEND -- "/api/* Endpunkte" --> NGINX
  FRONTEND -- "Statische Seiten<br/>(index.html, JS etc.)" --> NGINX

  classDef db fill:#fdf6e3,stroke:#657b83,stroke-width:2px,color:#586e75;
  classDef backend fill:#e0f7fa,stroke:#00796b,stroke-width:2px,color:#004d40;
  classDef frontend fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#bf360c;
  classDef proxy fill:#ede7f6,stroke:#673ab7,stroke-width:2px,color:#311b92;

  class DB db;
  class BACKEND backend;
  class FRONTEND frontend;
  class NGINX proxy;
```


| Service    | Description                        | Role                                  | Port(s)          |
|------------|------------------------------------|---------------------------------------|------------------|
| `db`       | PostgreSQL 16                      | Relational database                   | `5432`           |
| `backend`  | Node.js server                     | REST API for product/user endpoints   | `3000`           |
| `frontend` | Static content served via nginx    | HTML/CSS/JS delivery                  | -                |
| `nginx`    | Reverse proxy                      | Exposes frontend and proxies API      | `1337` (localhost) |

---

## ⚙️ Docker Compose

All services are managed via `docker-compose.yml`.

### Starting the Stack

```bash
docker compose up --build
```

This:

- Builds services (`frontend`, `backend`) using their respective `Dockerfile`s
- Pulls required images (e.g. PostgreSQL, nginx)
- Connects services via shared network (`webshop-net`)
- Mounts initial SQL files
- Injects environment variables
- Maps ports for external access

### Service Details

```yaml
services:
  db:
    image: postgres:16
    container_name: webshop_db
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: webshop
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./backend/db/:/docker-entrypoint-initdb.d/
    ports:
      - "5432:5432"
    networks:
      - webshop-net

  backend:
    build:
      context: .
      dockerfile: ./docker/Dockerfile.backend
    container_name: webshop_backend
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/webshop
    depends_on:
      - db
    networks:
      - webshop-net

  frontend:
    build:
      context: .
      dockerfile: ./docker/Dockerfile.frontend
    container_name: webshop_frontend
    networks:
      - webshop-net
    depends_on:
      - backend

  nginx:
    image: nginx:latest
    container_name: webshop_nginx
    ports:
      - "1337:80"
    volumes:
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf
      - ./frontend:/usr/share/nginx/html:ro
    depends_on:
      - frontend
    networks:
      - webshop-net

volumes:
  db_data:

networks:
  webshop-net:
    driver: bridge
```

---

## 🧪 Dev Mode vs Prod

The `start.sh` script allows flexible launch modes:

- **Dev mode** (`--dev`):  
  Launches DB in Docker, backend with `nodemon`, frontend with `vite` for live reload.

- **Prod mode** (default):  
  All services in Docker (no live reload), exposed via nginx.

---

## 🧹 Cleanup and Reset

### Stop and remove all containers

```bash
docker compose down
```

### Remove volumes and orphans (reset database)

```bash
docker compose down -v --remove-orphans
```

### Remove all old images manually (used in `start.sh`)

```bash
docker rmi webshop_backend webshop_frontend
```

---

## 📁 Dockerfile Overview

### `Dockerfile.backend`

```Dockerfile
FROM node:20
WORKDIR /app
COPY backend/package*.json ./
RUN npm install
COPY backend .
CMD ["node", "app.js"]
```

### `Dockerfile.frontend`

```Dockerfile
FROM nginx:latest
COPY ../frontend /usr/share/nginx/html
```

### `nginx.conf`

```nginx
server {
  listen 80;
  server_name localhost;

  location / {
    root /usr/share/nginx/html;
    index index.html;
  }

  location /api/ {
    proxy_pass http://webshop_backend:3000/api/;
  }
}
```

---

## ✅ Summary

- Dockerized: PostgreSQL, Node.js, and nginx in one stack
- Dev + Prod setup via `start.sh`
- Proxy routing `/api` → backend via nginx
- Persistent database via Docker volume
- Easy cleanup and reset