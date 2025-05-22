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

# 🔐 Auth API Reference

---

## `POST /api/auth/register`

** Beschreibung **
Registriert einen neuen Benutzer. Sendet einen Verifizierungslink per Konsole.

** Body (JSON) **

```json
{
  "first_name": "Max",
  "last_name": "Muster",
  "username": "maxmuster",
  "email": "max@example.com",
  "password": "Passwort123!",
  "street": "Straße",
  "house_number": "12",
  "postal_code": "12345",
  "city": "Musterstadt",
  "country": "Deutschland"
}
```

** Erfolgreiche Antwort **

```json
{
  "success": true,
  "message": "User registered. Please verify your email.",
  "data": { "verificationToken": "abc123..." }
}
```

** Fehlerfälle **

| Code | Beschreibung                        |
|------|-------------------------------------|
| 400  | Ungültiges Format, Felder fehlen    |
| 400  | Unsicheres Passwort oder Email      |
| 500  | Datenbankfehler                     |

---

### `POST /api/auth/login`

** Beschreibung **
Meldet den Benutzer mit E-Mail oder Username + Passwort an. Setzt HttpOnly-Cookie.

** Body (JSON) **

```json
{
  "email": "max@example.com",
  "password": "Passwort123!"
}
```

** Erfolgreiche Antwort **

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "id": 1,
    "username": "maxmuster",
    "role_id": 3
  }
}
```

** Fehlerfälle **

| Code | Beschreibung                          |
|------|---------------------------------------|
| 400  | Body fehlt oder JSON ungültig         |
| 401  | Falsche Zugangsdaten                  |
| 403  | Account nicht validiert               |
| 500  | Serverfehler bei Verarbeitung         |

---

### `POST /api/auth/logout`

### Beschreibung
Löscht den Access-Token-Cookie.

### Erfolgreiche Antwort

```json
{
  "success": true,
  "message": "Logged out"
}
```

---

## `GET /api/auth/verify?token=...`

### Beschreibung
Verifiziert den Account über Token.

### Erfolgreiche Antwort

```json
{
  "success": true,
  "message": "Account verified successfully"
}
```

### Fehlerfälle

| Code | Beschreibung                    |
|------|---------------------------------|
| 400  | Kein Token übergeben            |
| 409  | Token ungültig oder bereits genutzt |
| 500  | Serverfehler                    |

---

## `POST /api/auth/resend-verification`

### Body (JSON)

```json
{
  "email": "max@example.com"
}
```

### Erfolgreiche Antwort

```json
{
  "success": true,
  "message": "Verification link sent again",
  "data": { "token": "abc123..." }
}
```

### Fehlerfälle

| Code | Beschreibung                     |
|------|----------------------------------|
| 400  | Ungültige oder fehlende E-Mail   |
| 404  | Benutzer nicht gefunden          |
| 409  | Benutzer bereits validiert       |
| 500  | Serverfehler                     |

---

## `POST /api/auth/request-reset`

### Body (JSON)

```json
{
  "email": "max@example.com"
}
```

### Erfolgreiche Antwort

```json
{
  "success": true,
  "message": "Reset link sent (simuliert)",
  "data": { "token": "abc123..." }
}
```

### Fehlerfälle

| Code | Beschreibung                     |
|------|----------------------------------|
| 400  | Ungültige E-Mail                 |
| 403  | Account nicht validiert          |
| 404  | Benutzer nicht gefunden          |
| 500  | Serverfehler                     |

---

## `POST /api/auth/reset?token=...`

### Body (JSON)

```json
{
  "newPassword": "NeuesPasswort123!"
}
```

### Erfolgreiche Antwort

```json
{
  "success": true,
  "message": "Password reset successful"
}
```

### Fehlerfälle

| Code | Beschreibung                          |
|------|---------------------------------------|
| 400  | Kein Token, leeres oder unsicheres Passwort |
| 409  | Token ungültig oder abgelaufen        |
| 500  | Serverfehler                          |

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

## 📊 Exampel Data Flow Diagram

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


