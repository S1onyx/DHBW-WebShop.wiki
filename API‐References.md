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
| PUT     | `/api/products/:id`                       | Produkt bearbeiten                    | ✅ (Seller/Admin) |
| DELETE  | `/api/products/:id`                       | Produkt löschen                       | ✅ (Owner/Admin)  |
| POST    | `/api/products/:id/images`                | Bild zum Produkt hinzufügen           | ✅ (Owner/Admin)  |
| PUT     | `/api/products/images/:imageId`           | Produktbild bearbeiten                | ✅ (Owner/Admin)  |
| DELETE  | `/api/products/images/:imageId`           | Produktbild löschen                   | ✅ (Owner/Admin)  |
| GET     | `/api/users/:id`                          | Benutzerinfo abrufen                  | ✅ (Owner/Admin)  |
| PUT     | `/api/users/:id`                          | Benutzerinfo bearbeiten               | ✅ (Owner/Admin)  |
| PUT     | `/api/admin/users/:id`                    | Benutzerinfo bearbeiten (Admin)       | ✅ (Admin)        |
| DELETE  | `/api/users/:id`                          | Benutzer löschen                      | ✅ (Owner/Admin)  |
| GET     | `/api/users`                              | Alle Benutzer abrufen                 | ✅ (Admin)        |

---

## 🧪 Testing the API with Bruno

Tests are located in [`/test/bruno`](../test/bruno/).  
To run them:

1. Install [Bruno](https://www.usebruno.com/)
2. Import project:  
   `test/bruno/...`
3. Run the tests

The API runs locally at `http://localhost:3000/`.

---

## 📦 Product APIs

---

### `GET /api/products`

**Description:**  
Returns a list of all products. Optional filters and sorting can be applied.

**Query Parameters (optional):**

| Parameter  | Description                         | Options / Example         |
|------------|-------------------------------------|---------------------------|
| `minPrice` | Minimum price                       | `minPrice=10`             |
| `maxPrice` | Maximum price                       | `maxPrice=100`            |
| `name`     | Filter by product or category name  | `name=pixel`              |
| `inStock`  | Only return products in stock       | `inStock=true`            |
| `sort`     | Sort field                          | `price`, `name`           |
| `order`    | Sort direction                      | `asc`, `desc`             |

**Example Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "product_name": "PixelNFT #1",
      "category_name": "Animals",
      "price": 129.99,
      "image_url": "/img/pixel1.png"
    }
  ]
}
```

**Error Handling:**
- Server error → 500

---

### `GET /api/products/:id`

**Description:**  
Returns full details for a product.

**Example Response:**
```json
{
  "success": true,
  "data": {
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
}
```

**Error Handling:**
- Product not found → 404
- Server error → 500

---

### `PUT /api/products/:id`

**Description:**  
Update a product’s data. Only certain fields are allowed.

**Allowed Fields in JSON Body:**  
- `name` (string)
- `description` (string)
- `price` (number, ≥ 0)
- `stock` (integer, ≥ 0)

**Example Request Body:**
```json
{
  "name": "New Product Name",
  "description": "Short description",
  "price": 99.99,
  "stock": 12
}
```

**Example Success Response:**
```json
{
  "success": true,
  "message": "Product updated successfully.",
  "updatedFields": ["name", "price"],
  "ignoredFields": ["unexpectedField"]
}
```

**Error Handling:**
- Empty body → 400
- Invalid JSON → 400
- All fields invalid → 400
- `price` or `stock` < 0 → 400
- Product not found → 404
- Server error → 500

---

### `DELETE /api/products/:id`

**Description:**  
Deletes a product by its ID.

**Example Response:**
```json
{
  "success": true,
  "deletedId": 1
}
```

**Error Handling:**
- Invalid ID (non-numeric) → 400
- Product not found → 404
- Server error → 500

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


