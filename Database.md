# Database

The application uses **PostgreSQL** as its relational database.

---

## 🧾 Schema

The schema is defined in `backend/db/init.sql`. Tables include:

- `users`, `roles`, `products`, `categories`
- `product_images`, `wishlists`, `carts`, `orders`, `reviews`, etc.

Each table uses appropriate foreign keys and cascading rules to ensure data integrity and normalization.

<img width="779" alt="Bildschirmfoto 2025-05-15 um 15 05 41" src="https://github.com/user-attachments/assets/c4098152-70be-47ae-9206-62f449b1ab3b" />



---

## 🌱 Seed Data

Also in `init.sql`, demo data for:

- roles
- users
- products
- images, reviews, carts, wishlists, and orders

---

## ⚙️ Configuration

Docker Compose uses a `postgres:16` image and provides initial setup:

```yaml
environment:
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: postgres
  POSTGRES_DB: webshop
```

Backend connects using:

```env
DATABASE_URL=postgres://postgres:postgres@db:5432/webshop
```

---

## 🧪 Testing Locally

Start the DB using:

```bash
./start.sh
```

Then connect using a GUI like DBeaver:

- **Type:** PostgreSQL
- **Host:** localhost
- **Port:** 5432
- **Database:** webshop
- **User:** postgres
- **Password:** postgres

---

## 🔄 Reset Database

To wipe the DB and re-seed data:

```bash
docker compose down -v && ./start.sh
```
