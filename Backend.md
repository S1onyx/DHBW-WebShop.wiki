# ⚙️ Backend

The backend is a minimalistic **Node.js server**, built without frameworks like Express. It uses the built-in `http` module and is structured around simplicity and transparency.

---

## 📁 Folder Structure

```text
backend/
├── app.js                 # Entry point (HTTP server)
├── routes/
│   └── router.js          # Main router, dispatches requests
├── apis/
│   └── products/          # Product API handlers (one file per endpoint)
│   └── users/             # User API handlers
├── models/
│   └── products/          # Database access for products
│   └── users/             # Database access for users
├── db/
│   ├── database.js        # PostgreSQL connection pool
│   └── 01_schema.sql      # SQL schema definition
├── .env                   # Environment variables (not committed)
```

---

## 🌐 Routing & APIs

Routing is handled manually in `router.js`. Each HTTP request is matched against a route string and dispatched accordingly.

Example:

```js
if (url.pathname === '/api/products' && req.method === 'GET') {
  getAllProducts(req, res, url.searchParams);
}
```

Routes are defined for:
- `/api/products` (GET, PUT, DELETE)
- `/api/users/:id` (GET)
- `/api/...` endpoints are prefixed and mapped manually

---

## 🧠 API Architecture

- Each route handler is located in `apis/<resource>/<endpoint>.js`
- Each handler imports a single `model` to access the DB
- Each model encapsulates SQL logic using parameterized queries

Example handler:

```js
// apis/products/getAllProducts.js
const getAllProductsModel = require('../../models/products/getAllProductsModel');

async function getAllProducts(req, res, params) {
  const products = await getAllProductsModel(params);
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(products));
}
```

---

## 🔌 Database Access

All DB queries are handled via `pg` in the `models/` folder.

Example model:

```js
const db = require('../../db/database');

async function getAllProductsModel(filters) {
  const result = await db.query('SELECT * FROM products');
  return result.rows;
}
```

The DB connection string is configured via `.env`:

```
DATABASE_URL=postgres://postgres:postgres@db:5432/webshop
```

---

## 🧱 Design Philosophy

- ✨ No frameworks — everything built from first principles
- 🧪 Ideal for learning HTTP, routing, and database integration
- 🔒 Security-conscious: uses parameterized SQL via `pg`
- 📂 Clean separation between routing, handlers, and DB logic

---

## 🛠️ Tips for Working with the Backend

- Use `start.sh --dev` to launch with **live reload** via `nodemon`
- Add temporary `console.log` in `router.js` or handlers for debugging
- Use tools like **Bruno** or **Postman** to test API endpoints
- Keep models small and focused per resource

---

## 📊 Visual Overview 

```mermaid
flowchart TD
  client_browser --> app_js
  app_js --> router_js

  router_js --> get_products
  get_products --> api_get_all_products
  api_get_all_products --> model_get_all_products
  model_get_all_products --> db_postgres

  router_js --> get_user
  get_user --> api_get_user
  api_get_user --> model_get_user
  model_get_user --> db_postgres

  %% Labels (als "sprechende Namen")
  client_browser["Client"]
  app_js["app.js (HTTP-Server)"]
  router_js["router.js (Routing)"]

  get_products["GET /api/products"]
  api_get_all_products["getAllProducts.js"]
  model_get_all_products["getAllProductsModel.js"]

  get_user["GET /api/users/:id"]
  api_get_user["getUserById.js"]
  model_get_user["getUserByIdModel.js"]

  db_postgres["PostgreSQL (DB)"]

  %% Farben für Kategorien
  classDef client fill:#e3f2fd,stroke:#2196f3,stroke-width:1.5px;
  classDef router fill:#fce4ec,stroke:#ec407a,stroke-width:1.5px;
  classDef api fill:#fff9c4,stroke:#fbc02d,stroke-width:1.5px;
  classDef model fill:#c8e6c9,stroke:#388e3c,stroke-width:1.5px;
  classDef db fill:#ede7f6,stroke:#673ab7,stroke-width:1.5px;

  class client_browser client;
  class app_js router;
  class router_js,get_products,get_user router;
  class api_get_all_products,api_get_user api;
  class model_get_all_products,model_get_user model;
  class db_postgres db;
```

---

## ✅ Summary

- Built with `http` and `pg` only
- Manual but transparent routing and architecture
- Great for educational purposes and full control
- All logic is modularized in `apis/` and `models/`
- Ready for Docker-based deployment and local dev