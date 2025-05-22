# 📘 API Reference

This page documents all available REST API endpoints of the DHBW WebShop project.  
The backend is a lightweight **Node.js server without Express**, meaning all routing and request parsing is handled manually using the built-in `http` module.

---

## 🔎 Overview of all Endpoints

| Methode | Pfad                                      | Beschreibung                          | Authentifizierung |
|---------|-------------------------------------------|---------------------------------------|-------------------|
| POST    | `/api/auth/login`                         | Login mit E-Mail/Benutzername & Passwort | ❌                |
| POST    | `/api/auth/logout`                        | Logout durch Löschen des Tokens       | ✅                |
| POST    | `/api/auth/register`                      | Neues Benutzerkonto registrieren      | ❌                |
| GET     | `/api/auth/verify?token=...`              | Konto durch Token verifizieren        | ❌                |
| POST    | `/api/auth/request-reset`                 | Passwort-Zurücksetzen anfordern       | ❌                |
| POST    | `/api/auth/reset?token=...`               | Passwort mit Token ändern             | ❌                |
| POST    | `/api/auth/resend-verification`           | Bestätigungslink erneut senden        | ❌                |
| GET     | `/api/products`                           | Alle Produkte abrufen                 | ❌                |
| GET     | `/api/products/:id`                       | Einzelnes Produkt abrufen             | ❌                |
| PUT     | `/api/products/:id`                       | Produkt bearbeiten (Seller/Admin)     | ✅                |
| DELETE  | `/api/products/:id`                       | Produkt löschen (Seller/Admin)        | ✅                |
| POST    | `/api/products/:id/images`                | Bild zum Produkt hinzufügen           | ✅                |
| PUT     | `/api/products/images/:imageId`           | Produktbild bearbeiten                | ✅                |
| DELETE  | `/api/products/images/:imageId`           | Produktbild löschen                   | ✅                |
| GET     | `/api/users/:id`                          | Benutzerinfo abrufen                  | ✅ (Owner/Admin)  |
| PUT     | `/api/users/:id`                          | Benutzerinfo bearbeiten               | ✅ (Owner/Admin)  |
| PUT     | `/api/admin/users/:id`                    | Benutzerinfo bearbeiten (Admin)       | ✅ (Admin)        |
| DELETE  | `/api/users/:id`                          | Benutzer löschen                      | ✅ (Owner/Admin)  |
| GET     | `/api/users`                              | Alle Benutzer abrufen (Admin)         | ✅ (Admin)        |

---

## 🧪 Testing the API with Bruno

Tests are located in [`/test/bruno`](../test/bruno/).  
To run them:

1. Install [Bruno](https://www.usebruno.com/)
2. Import project:  
   `test/bruno/...`
3. Run the tests

> The API runs locally at `http://localhost:3000/`.

---

## 📦 Product API (`/api/products`)

### `GET /api/products`

**Description:** Returns a list of all products.  
**Query parameters (optional):**

| Parameter  | Description                         | Example          |
|------------|-------------------------------------|------------------|
| `minPrice` | Minimum price                       | `minPrice=10`    |
| `maxPrice` | Maximum price                       | `maxPrice=100`   |
| `name`     | Filter by name (LIKE)               | `name=pixel`     |
| `inStock`  | Only products in stock              | `inStock=true`   |
| `sort`     | Sort field (`price`, `name`)        | `sort=price`     |
| `order`    | Sort direction (`asc` or `desc`)    | `order=asc`      |

**Example response:**

```json
[
  {
    "id": 1,
    "product_name": "PixelNFT #1",
    "category_name": "Animals",
    "price": 129.99,
    "image_url": "/img/pixel1.png"
  }
]
```

---

### `GET /api/products/:id`

**Description:** Returns details for a single product.

**Example response:**

```json
{
  "name": "PixelNFT #1",
  "seller_name": "simon",
  "description": "...",
  "price": 100.0,
  "stock": 8,
  "averageRating": 4.5,
  "images": [{ "url": "/img/pixel1.png" }],
  "reviews": [
    { "rating": 4.5, "comment": "Cool!", "name": "tester" }
  ]
}
```

---

### `PUT /api/products/:id`

**Description:** Updates a product.  
**Request body (`application/json`)**

Only these fields are allowed: `name`, `description`, `price`, `stock`

You can put in the body at least 1 up to 4 of the fields

**Example Body (full):**

```json
{
  "name": "New Product Name",
  "desciption": "littel product description"
  "price": 99.99,
  "stock": 12
}
```

**Error cases:**
- Empty body → 400
- Invalid JSON → 400
- Price or stock < 0 → 400
- Product not found → 404

---

### `DELETE /api/products/:id`

**Description:** Deletes a product by its ID.

**Response:**

```json
{ "deletedId": 6 }
```

---

## 👤 User API (`/api/users/:id`)

### `GET /api/users/:id`

**Description:** Returns the basic information of a user.

**Response:**

```json
{
  "first_name": "Alisha",
  "last_name": "Daniels",
  "username": "user1",
  "email": "user1@example.com",
  "street": "Mcdowell Harbor",
  "house_number": "3",
  "postal_code": "05783",
  "city": "Michellefurt",
  "country": "Nigeria",
  "role": "Customer",
  "status": "validated"
}
```

---

## 🧠 Technical Note: No Express

This backend does not use Express or any framework.  
Request handling is done manually using the native Node.js `http` module.

```js
const url = new URL(req.url, `http://${req.headers.host}`);
url.searchParams.get('minPrice');
```

Body parsing is handled manually:

```js
let body = '';
req.on('data', chunk => (body += chunk));
req.on('end', () => {
  const data = JSON.parse(body);
});
```

---

## 📊 Exempel Data Flow Diagram

```mermaid
graph TD
  A[Client] --> B[Router]
  B --> C[getAllProducts]
  B --> D[getProductById]
  B --> E[putProduct]
  B --> F[deleteProduct]
  B --> G[getUserById]
  C --> H[(Database)]
  D --> H
  E --> H
  F --> H
  G --> H
```

---


