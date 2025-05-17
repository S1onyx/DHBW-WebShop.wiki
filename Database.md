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

  %% --- USER MANAGEMENT ---
  roles ||--o{ users : has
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
  roles {
    int id PK
    varchar name
  }

  %% --- PRODUCT CATALOG ---
  categories ||--o{ products : categorizes
  categories ||--o{ categories : has_subcategory
  products ||--o{ product_images : has
  products ||--o{ wishlist_items : appears_in
  products ||--o{ cart_items : appears_in
  products ||--o{ order_items : appears_in
  products ||--o{ reviews : receives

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

  %% --- CUSTOMER INTERACTION ---
  users ||--o{ wishlists : has
  wishlists ||--o{ wishlist_items : contains
  users ||--|| carts : owns
  carts ||--o{ cart_items : contains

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

  %% --- ORDER SYSTEM ---
  users ||--o{ orders : places
  orders ||--o{ order_items : contains

  orders {
    int id PK
    int customer_id FK
    timestamp created_at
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

  %% --- REVIEWS ---
  users ||--o{ reviews : writes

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

Initial demo data is defined in `backend/db/init.sql`:

- `roles`: Admin, Seller, Customer
- `categories`: hierarchical (e.g. Pixel Art → Animals)
- `users`: sample customers and sellers
- `products` and `product_images`
- `reviews`, `carts`, `wishlists`, `orders`

This allows you to test the webshop locally with realistic records.

---

## ⚙️ Configuration

Docker Compose uses a `postgres:16` image with the following environment:

```yaml
environment:
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: postgres
  POSTGRES_DB: webshop
```

The backend connects via:

```env
DATABASE_URL=postgres://postgres:postgres@db:5432/webshop
```

---

## 🧪 Testing Locally

To launch the full stack:

```bash
./start.sh
```

Or, for dev mode (with live-reload of frontend/backend):

```bash
./start.sh --dev
```

You can then connect to the DB using a GUI (e.g. DBeaver):

- **Type:** PostgreSQL
- **Host:** localhost
- **Port:** 5432
- **Database:** webshop
- **User:** postgres
- **Password:** postgres

---

## 🔄 Reset Database

To wipe the DB and re-seed everything:

```bash
./start.sh --resetDB
```

Or in dev mode:

```bash
./start.sh --dev --resetDB
```

This will run the SQL in `backend/db/init.sql` to recreate the schema and demo data.