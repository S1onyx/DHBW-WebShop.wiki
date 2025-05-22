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


