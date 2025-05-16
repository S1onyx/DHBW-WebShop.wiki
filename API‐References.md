# API Reference

This section documents all available REST API endpoints.

[<img src="https://fetch.usebruno.com/button.svg" alt="Fetch in Bruno" style="width: 130px; height: 30px;" width="128" height="32">](https://fetch.usebruno.com?url=git%40github.com%3AS1onyx%2FDHBW-WebShop.git "target=_blank rel=noopener noreferrer")

---

## 🛒 Products

| Method | Route             | Description                  | Access |
|--------|-------------------|------------------------------|--------|
| GET    | `/api/products`   | List all products            | Public |

---

## 🚧 Upcoming APIs (Planned)

| Method | Route                | Description                     |
|--------|----------------------|---------------------------------|
| POST   | `/api/products`      | Create new product              |
| GET    | `/api/products/:id`  | Get product by ID               |
| PUT    | `/api/products/:id`  | Update product info             |
| DELETE | `/api/products/:id`  | Delete a product                |
| GET    | `/api/categories`    | List all categories             |
| POST   | `/api/orders`        | Create a new order              |
| GET    | `/api/orders`        | List all orders for user/admin  |
