# Backend

The backend is a lightweight **Node.js** server using the built-in `http` module – no frameworks like Express are used.

---

## 📁 Structure

- `app.js` – Entry point, HTTP server setup
- `routes/router.js` – Route matching and dispatch
- `controllers/` – Request handlers
- `models/` – Data access logic using PostgreSQL
- `.env` – Environment configuration (e.g., DB connection)

---

## 🌐 API Routing

Example route:

```js
if (req.url === '/api/products' && req.method === 'GET') {
  productController.getAllProducts(req, res);
}
```

You can add new routes by modifying `router.js` and creating appropriate controller functions.

---

## 🧑‍💻 Controller Example

```js
async function getAllProducts(req, res) {
  const products = await productModel.getAll();
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(products));
}
```

---

## 🧱 Design Philosophy

- No abstractions, pure JS for learning and control
- No dependencies beyond `pg` for PostgreSQL

---

## 🛠️ Tips

- Add logging or middleware in `app.js` manually if needed
- Use `dotenv` to manage configs (`.env` file)
