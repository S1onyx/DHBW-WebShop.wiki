# Database

The application uses **PostgreSQL** as its relational database.

---

## 🧾 Schema

The schema is defined in `backend/db/init.sql`. Tables include:

- `users`, `roles`, `products`, `categories`
- `product_images`, `wishlists`, `carts`, `orders`, `reviews`, etc.

Each table uses appropriate foreign keys and cascading rules to ensure data integrity and normalization.

```mermaid

erDiagram

  roles ||--o{ users : "has"
  users ||--o{ products : "sells"
  users ||--o{ wishlists : "has"
  users ||--|| carts : "owns"
  users ||--o{ orders : "places"
  users ||--o{ reviews : "writes"

  categories ||--o{ products : "categorizes"
  categories ||--o{ categories : "has subcategory"

  products ||--o{ product_images : "has"
  products ||--o{ wishlist_items : "can be"
  products ||--o{ cart_items : "can be"
  products ||--o{ order_items : "can be"
  products ||--o{ reviews : "receives"

  wishlists ||--o{ wishlist_items : "contains"
  carts ||--o{ cart_items : "contains"
  orders ||--o{ order_items : "contains"

  roles {
    int id PK
    varchar name
  }

  users {
    int id PK
    varchar first_name
    varchar last_name
    varchar username
    varchar email
    text password_hash
    int role_id FK
    varchar street
    varchar house_number
    varchar postal_code
    varchar city
    varchar country
    timestamp created_at
  }

  categories {
    int id PK
    varchar name
    int parent_id FK
  }

  products {
    int id PK
    int seller_id FK
    varchar name
    text description
    int category_id FK
    numeric price
    int stock
    timestamp created_at
  }

  product_images {
    int id PK
    int product_id FK
    text url
    varchar alt_text
    boolean is_primary
  }

  wishlists {
    int id PK
    varchar name
    int customer_id FK
  }

  wishlist_items {
    int id PK
    int wishlist_id FK
    int product_id FK
    int quantity
  }

  carts {
    int id PK
    int customer_id FK
  }

  cart_items {
    int id PK
    int cart_id FK
    int product_id FK
    int quantity
  }

  orders {
    int id PK
    int customer_id FK
    timestamp order_date
    numeric total_price
    varchar status
  }

  order_items {
    int id PK
    int order_id FK
    int product_id FK
    int quantity
    numeric unit_price
  }

  reviews {
    int id PK
    int customer_id FK
    int product_id FK
    numeric rating
    text comment
    timestamp created_at
  }
```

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
