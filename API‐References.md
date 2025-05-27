# 📘 API Reference

This page documents all available REST API endpoints of the DHBW WebShop project.  
The backend is a lightweight **Node.js server without Express**, meaning all routing and request parsing is handled manually using the built-in `http` module.

---

## 🔎 Overview of all Endpoints

| Methode | Pfad                                      | Beschreibung                          | Authentifizierung |
|---------|-------------------------------------------|---------------------------------------|-------------------|
| POST    | /api/auth/login                           | Login mit E-Mail/Benutzername & Passwort | ❌                |
| POST    | /api/auth/logout                          | Logout durch Löschen des Tokens       | ✅                |
| POST    | /api/auth/register                        | Neues Benutzerkonto registrieren      | ❌                |
| POST    | /api/auth/verify?token=...                | Konto durch Token verifizieren        | ❌                |
| POST    | /api/auth/request-reset                   | Passwort-Zurücksetzen anfordern       | ❌                |
| POST    | /api/auth/reset?token=...                 | Passwort mit Token ändern             | ❌                |
| POST    | /api/auth/resend-verification             | Bestätigungslink erneut senden        | ❌                |
| GET     | /api/products                             | Alle Produkte abrufen                 | ❌                |
| GET     | /api/products/:id                         | Einzelnes Produkt abrufen             | ❌                |
| POST    | /api/products                             | Neues Produkt hinzufügen              | ✅ (Seller/Admin) |
| PUT     | /api/products/:id                         | Produkt bearbeiten                    | ✅ (Seller/Admin) |
| DELETE  | /api/products/:id                         | Produkt löschen                       | ✅ (Owner/Admin)  |
| POST    | /api/products/:id/images                  | Bild zum Produkt hinzufügen           | ✅ (Owner/Admin)  |
| PUT     | /api/products/images/:imageId             | Produktbild bearbeiten                | ✅ (Owner/Admin)  |
| DELETE  | /api/products/images/:imageId             | Produktbild löschen                   | ✅ (Owner/Admin)  |
| GET     | /api/users/:id                            | Benutzerinfo abrufen                  | ✅ (Owner/Admin)  |
| PUT     | /api/users/:id                            | Benutzerinfo bearbeiten               | ✅ (Owner/Admin)  |
| PUT     | /api/admin/users/:id                      | Benutzerinfo bearbeiten (Admin)       | ✅ (Admin)        |
| DELETE  | /api/users/:id                            | Benutzer löschen                      | ✅ (Owner/Admin)  |
| GET     | /api/users                                 | Alle Benutzer abrufen                 | ✅ (Admin)        |
| GET     | /api/carts                                | Aktuellen Warenkorb anzeigen          | ✅ (Customer)     |
| POST    | /api/carts                                | Neuen Warenkorb erstellen             | ✅ (Customer)     |
| DELETE  | /api/carts                                | Warenkorb löschen                     | ✅ (Customer)     |
| POST    | /api/carts/items                          | Produkt zum Warenkorb hinzufügen      | ✅ (Customer)     |
| PUT     | /api/carts/items                          | Produktmenge im Warenkorb ändern      | ✅ (Customer)     |
| DELETE  | /api/carts/items                          | Produkt aus Warenkorb entfernen       | ✅ (Customer)     |
| GET     | /api/products/:id/reviews                 | Alle Reviews eines Produkts anzeigen  | ❌                |
| POST     | /api/products/:id/reviews                | Review für Produkt posten             | ❌|
| PUT     | /api/products/reviews/:id                 | Review bearbeiten                     | ✅ (Owner/Admin)  |
| DELETE     | /api/products/reviews/:id              | Review löschen                        | ✅ (Owner/Involved Seller)  |
| GET     | /api/orders                               | Bestellungen auflisten                | ❌                |
| POST     | /api/orders                              | Bestellung aufgeben                   | ✅ (Customer)     |
| PUT     | /api/orders/:id                           | Bestellungsstatus ändern              | ✅ (Admin/Involved Seller)  |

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

**Beschreibung**  
Gibt eine Liste aller Produkte zurück. Optional kann gefiltert und sortiert werden. Wenn eine `category` angegeben wird, werden alle Produkte dieser Kategorie **und ihrer Unterkategorien** zurückgegeben. Zusätzlich enthält die Antwort Informationen zur ausgewählten Kategorie.

**Query Parameters (optional):**

| Parameter   | Beschreibung                                   | Optionen / Beispiel           |
|-------------|-------------------------------------------------|-------------------------------|
| `minPrice`  | Minimaler Preis                                 | `minPrice=10`                 |
| `maxPrice`  | Maximaler Preis                                 | `maxPrice=100`                |
| `name`      | Filter nach Produkt- oder Kategoriename         | `name=pixel`                  |
| `inStock`   | Nur Produkte mit Lagerbestand                   | `inStock=true`                |
| `sort`      | Sortierfeld                                     | `price`, `name`               |
| `order`     | Sortierrichtung                                 | `asc`, `desc`                 |
| `category`  | Kategorie-ID (inkl. aller Unterkategorien)      | `category=3`                  |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "product_name": "Pixel Art #1",
      "category_name": "Kunst",
      "price": 25.00,
      "image_url": "/uploads/products/abc.png"
    }
  ],
  "category": {
    "id": 3,
    "name": "Kunst",
    "children": [
      { "id": 4, "name": "Pixel Art", "children": [] },
      { "id": 5, "name": "3D-Kunst", "children": [] }
    ]
  }
}
```

**Fehlerfälle**

| Code | Beschreibung                            |
|------|-----------------------------------------|
| 400  | Ungültige Kategorie-ID (kein Integer)   |
| 404  | Kategorie nicht gefunden                |
| 500  | Serverfehler beim Abruf                 |


### `GET /api/products/:id`

**Beschreibung**  
Gibt alle Details eines bestimmten Produkts zurück (inkl. Bilder und Bewertungen).

**Pfadparameter:**

| Parameter | Beschreibung            | Beispiel |
|-----------|-------------------------|----------|
| `:id`     | Produkt-ID              | `2`      |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": {
    "name": "Pixel Art #1",
    "seller_name": "maxmuster",
    "description": "Limitierte Pixelkunst",
    "stock": 5,
    "price": 25.00,
    "averageRating": 4.5,
    "images": [{ "url": "/uploads/products/abc.png" }],
    "reviews": [
      {
        "rating": 5,
        "comment": "Tolle Qualität!",
        "name": "kunde1"
      }
    ]
  }
}
```

**Fehlerfälle**

| Code | Beschreibung             |
|------|--------------------------|
| 404  | Produkt nicht gefunden   |
| 500  | Serverfehler             |

---

### `POST /api/products`

**Beschreibung**  
Legt ein neues Produkt an. Nur Admins oder Verkäufer dürfen Produkte erstellen. Admins müssen zusätzlich den `seller_id` angeben.

**Formulardaten (multipart/form-data):**

| Feld         | Beschreibung                                         | Beispielwert         |
|--------------|------------------------------------------------------|----------------------|
| `name`       | Name des Produkts (erforderlich)                     | `Pixel Art #5`       |
| `description`| Beschreibung des Produkts (erforderlich)             | `Limitierte Kunst`   |
| `price`      | Preis des Produkts in EUR ≥ 0 (erforderlich)         | `19.99`              |
| `stock`      | Lagerbestand (Ganzzahl ≥ 0, erforderlich)            | `10`                 |
| `category_id`| ID der Kategorie (optional)                          | `3`                  |
| `image`      | Hauptbild des Produkts (JPEG/PNG, erforderlich)      | Datei-Upload         |
| `seller_id`  | ID des Verkäufers (nur bei Admins erforderlich)      | `5`                  |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Product created",
  "data": {
    "id": 42,
    "name": "Pixel Art #5",
    "description": "Limitierte Kunst",
    "price": 19.99,
    "stock": 10,
    "category_id": 3,
    "imageUrl": "/uploads/products/1716815803-789456123.png"
  }
}
```

**Fehlerfälle**

| Code | Beschreibung                                       |
|------|----------------------------------------------------|
| 400  | Fehlende Felder, ungültige Werte, kein Bild        |
| 403  | Unzurecht versucht, Produkt zu erstellen           |
| 404  | Kategorie oder Verkäufer nicht gefunden            |
| 500  | Serverfehler beim Erstellen                        |

---

### `PUT /api/products/:id`

**Beschreibung**  
Aktualisiert Felder eines Produkts (nur `name`, `description`, `price`, `stock` erlaubt).

**Pfadparameter:** `:id` = Produkt-ID

**Body (JSON)**

```json
{
  "name": "Neuer Titel",
  "price": 199.99
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Product updated successfully.",
  "updatedFields": ["name", "price"],
  "ignoredFields": []
}
```

**Fehlerfälle**

| Code | Beschreibung                              |
|------|-------------------------------------------|
| 400  | Kein gültiges Feld / Preis < 0            |
| 404  | Produkt nicht gefunden                    |
| 500  | Serverfehler                              |

---

### `DELETE /api/products/:id`

**Beschreibung**  
Löscht ein Produkt anhand seiner ID.

**Pfadparameter:** `:id` = Produkt-ID

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "deletedId": 2
}
```

**Fehlerfälle**

| Code | Beschreibung             |
|------|--------------------------|
| 404  | Produkt nicht gefunden   |
| 500  | Serverfehler             |

---

### `POST /api/products/:id/images`

**Beschreibung**  
Lädt ein neues Bild zu einem Produkt hoch (JPEG oder PNG). Optional: `alt_text`, `is_primary`.

**Pfadparameter:** `:id` = Produkt-ID

**Body (Multipart Form)**

| Feld        | Beschreibung                  | Beispiel                |
|-------------|-------------------------------|-------------------------|
| `image`     | Bilddatei (JPEG/PNG)          | Datei hochladen         |
| `alt_text`  | Alternativtext (optional)     | `"Pixelkunst"`          |
| `is_primary`| Ob das Hauptbild gesetzt wird | `true` / `false`        |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "product_id": 2,
    "url": "/uploads/products/123.png",
    "alt_text": "Pixelkunst",
    "is_primary": true
  }
}
```

**Fehlerfälle**

| Code | Beschreibung                     |
|------|----------------------------------|
| 400  | Kein Bild / falscher Typ         |
| 404  | Produkt nicht gefunden           |
| 500  | Serverfehler beim Upload         |

---

### `PUT /api/products/images/:id`

**Beschreibung**  
Aktualisiert Metadaten eines Bildes (z. B. `alt_text` oder `is_primary`).

**Pfadparameter:** `:id` = Bild-ID

**Body (JSON)**

```json
{
  "alt_text": "Detailansicht",
  "is_primary": true
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Image updated",
  "data": {
    "id": 4,
    "alt_text": "Detailansicht",
    "is_primary": true
  }
}
```

**Fehlerfälle**

| Code | Beschreibung                |
|------|-----------------------------|
| 400  | Kein gültiges Feld          |
| 404  | Bild nicht gefunden         |
| 500  | Serverfehler                |

---

### `DELETE /api/products/images/:id`

**Beschreibung**  
Löscht ein Bild zu einem Produkt. Setzt ggf. automatisch ein anderes Bild als `is_primary`.

**Pfadparameter:** `:id` = Bild-ID

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "deletedId": 4
}
```

**Fehlerfälle**

| Code | Beschreibung         |
|------|----------------------|
| 404  | Bild nicht gefunden  |
| 500  | Serverfehler         |

---

## 👤 User APIs

---

### `GET /api/users/:id`

**Beschreibung**  
Gibt Basisinformationen eines bestimmten Benutzers zurück.

**Pfadparameter:**

| Parameter | Beschreibung  | Beispiel |
|-----------|---------------|----------|
| `:id`     | Benutzer-ID   | `42`     |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": {
    "first_name": "Max",
    "last_name": "Muster",
    "username": "maxmuster",
    "email": "max@example.com",
    "street": "Hauptstr",
    "house_number": "1",
    "postal_code": "70173",
    "city": "Stuttgart",
    "country": "Deutschland",
    "role": "Customer",
    "status": "validated"
  }
}
```

**Fehlerfälle**

| Code | Beschreibung            |
|------|-------------------------|
| 401  | Nicht authentifiziert  |
| 403  | Zugriff verweigert     |
| 404  | Benutzer nicht gefunden |
| 500  | Serverfehler            |

---

### `PUT /api/users/:id`

**Beschreibung**  
Aktualisiert Adresse und persönliche Felder eines Benutzers (nur bestimmte Felder erlaubt).

**Pfadparameter:** `:id` = Benutzer-ID

**Body (JSON)**

```json
{
  "first_name": "Max",
  "last_name": "Muster",
  "street": "Hauptstr",
  "house_number": "12",
  "postal_code": "12345",
  "city": "Musterstadt",
  "country": "Deutschland"
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "User updated",
  "updatedFields": ["first_name", "last_name", "city"],
  "ignoredFields": []
}
```

**Fehlerfälle**

| Code | Beschreibung                       |
|------|------------------------------------|
| 400  | Kein gültiges Feld oder leerer Wert |
| 403  | Kein Zugriff                       |
| 404  | Benutzer nicht gefunden           |
| 500  | Serverfehler                      |

---

### `PUT /api/admin/users/:id`

**Beschreibung**  
Aktualisiert alle Benutzerdaten als Admin (inkl. Passwort und Rolle). Nur Admins erlaubt.

**Pfadparameter:** `:id` = Benutzer-ID

**Body (JSON)**

```json
{
  "first_name": "Admin",
  "last_name": "Editiert",
  "username": "adminuser",
  "email": "admin@example.com",
  "password": "NeuesAdminPasswort123!",
  "role_id": 1,
  "status_id": 1,
  "street": "Adminweg",
  "house_number": "99",
  "postal_code": "99999",
  "city": "Adminstadt",
  "country": "Adminland"
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "User updated",
  "updatedFields": ["email", "role_id"],
  "ignoredFields": ["created_at", "reset_token"]
}
```

**Fehlerfälle**

| Code | Beschreibung                   |
|------|--------------------------------|
| 400  | Kein gültiges Feld             |
| 403  | Kein Zugriff (nur Admin)       |
| 404  | Benutzer nicht gefunden        |
| 500  | Fehler beim Hashen / Update    |

---

### `DELETE /api/users/:id`

**Beschreibung**  
Löscht einen Benutzer anhand seiner ID.

**Pfadparameter:** `:id` = Benutzer-ID

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "User deleted",
  "data": {
    "deletedId": 99
  }
}
```

**Fehlerfälle**

| Code | Beschreibung              |
|------|---------------------------|
| 403  | Kein Zugriff              |
| 404  | Benutzer nicht gefunden   |
| 500  | Fehler beim Löschen       |

---

### `GET /api/users`

**Beschreibung**  
Gibt eine Liste aller Benutzer zurück. Nur für Admins sichtbar.

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "first_name": "Max",
      "last_name": "Muster",
      "username": "maxmuster",
      "email": "max@example.com",
      "street": "Hauptstr",
      "house_number": "1",
      "postal_code": "70173",
      "city": "Stuttgart",
      "country": "Deutschland",
      "role": "Customer"
    }
  ]
}
```

**Fehlerfälle**

| Code | Beschreibung         |
|------|----------------------|
| 401  | Nicht authentifiziert |
| 403  | Kein Zugriff         |
| 500  | Serverfehler         |

---

## 🔐 Auth APIs

---

### `POST /api/auth/register`

**Beschreibung**  
Registriert einen neuen Benutzer. Sendet einen Verifizierungslink per Konsole.

**Body (JSON)**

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

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "User registered. Please verify your email.",
  "data": { "verificationToken": "abc123..." }
}
```

**Fehlerfälle**

| Code | Beschreibung                        |
|------|-------------------------------------|
| 400  | Ungültiges Format, Felder fehlen    |
| 400  | Unsicheres Passwort oder Email      |
| 500  | Datenbankfehler                     |

---

### `POST /api/auth/login`

**Beschreibung**  
Loggt einen Benutzer mit Email oder Username + Passwort ein.

**Body (JSON)**

```json
{
  "email": "max@example.com",
  "password": "Passwort123!"
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "id": 42,
    "username": "maxmuster",
    "role_id": 3
  }
}
```

**Fehlerfälle**

| Code | Beschreibung                       |
|------|------------------------------------|
| 400  | Fehlende Felder                    |
| 401  | Falsche Zugangsdaten               |
| 403  | Account nicht validiert            |
| 500  | Serverfehler beim Login            |

---

### `POST /api/auth/logout`

**Beschreibung**  
Loggt den Benutzer aus und löscht das Auth-Cookie.

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Logged out"
}
```

**Fehlerfälle**

| Code | Beschreibung              |
|------|---------------------------|
| 500  | Serverfehler beim Logout  |

---

### `GET /api/auth/verify?token=...`

**Beschreibung**  
Bestätigt die E-Mail-Adresse eines Benutzers über den Verifizierungslink.

**Query-Parameter:** `token` = Token aus Verifizierungslink

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Account verified successfully"
}
```

**Fehlerfälle**

| Code | Beschreibung                         |
|------|--------------------------------------|
| 400  | Token fehlt                          |
| 409  | Ungültiger oder bereits verwendeter Token |
| 500  | Serverfehler                          |

---

### `POST /api/auth/request-reset`

**Beschreibung**  
Sendet (simuliert) einen Passwort-Reset-Link per Konsole.

**Body (JSON)**

```json
{
  "email": "max@example.com"
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Reset link sent (simuliert)",
  "data": {
    "token": "abc123..."
  }
}
```

**Fehlerfälle**

| Code | Beschreibung                  |
|------|-------------------------------|
| 400  | Ungültige oder fehlende Email |
| 403  | Account nicht validiert       |
| 404  | Nutzer nicht gefunden         |
| 500  | Serverfehler                  |

---

### `POST /api/auth/reset?token=...`

**Beschreibung**  
Setzt das Passwort mit einem gültigen Reset-Token zurück.

**Query-Parameter:** `token` = gültiger Reset-Token

**Body (JSON)**

```json
{
  "newPassword": "Neues123!"
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Password reset successful"
}
```

**Fehlerfälle**

| Code | Beschreibung                        |
|------|-------------------------------------|
| 400  | Token fehlt oder Passwort unsicher  |
| 409  | Token ungültig oder abgelaufen      |
| 500  | Serverfehler beim Zurücksetzen      |

---

### `POST /api/auth/resend-verification`

**Beschreibung**  
Sendet einen neuen Verifizierungslink für nicht validierte Benutzer.

**Body (JSON)**

```json
{
  "email": "max@example.com"
}
```

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Verification link sent again",
  "data": {
    "token": "abc123..."
  }
}
```

**Fehlerfälle**

| Code | Beschreibung                        |
|------|-------------------------------------|
| 400  | Ungültige Email                     |
| 404  | Nutzer nicht gefunden               |
| 409  | Nutzer ist bereits verifiziert      |
| 500  | Serverfehler beim Senden            |

---

## 🛒 Cart APIs

---

### `GET /api/carts`

**Beschreibung**  
Gibt den aktuellen Warenkorb des eingeloggten Benutzers zurück.

**Erfolgreiche Antwort**

```json
{
  "cartDetails": {
    "id": 1,
    "customer_name": "Max Mustermann"
  },
  "items": [
    {
      "id": 10,
      "product_id": 5,
      "name": "Produkt A",
      "price": 20.5,
      "quantity": 2
    }
  ],
  "totalPrice": 41.0
}
```

**Fehlerfälle**

| Code | Beschreibung                      |
|------|-----------------------------------|
| 401  | Nicht authentifiziert             |
| 403  | Benutzer nicht validiert          |
| 404  | Kein Warenkorb für diesen Nutzer  |
| 500  | Serverfehler                      |

---

### `POST /api/carts`

**Beschreibung**  
Erstellt einen neuen Warenkorb für den eingeloggten Benutzer.

**Erfolgreiche Antwort**

```json
{
  "message": "Cart created successfully",
  "cartId": 1
}
```

**Fehlerfälle**

| Code | Beschreibung                      |
|------|-----------------------------------|
| 401  | Nicht authentifiziert             |
| 403  | Benutzer nicht validiert          |
| 404  | Benutzer nicht gefunden           |
| 409  | Warenkorb existiert bereits       |
| 500  | Serverfehler                      |

---

### `DELETE /api/carts`

**Beschreibung**  
Löscht den aktuellen Warenkorb samt aller Artikel.

**Erfolgreiche Antwort**

```json
{
  "message": "Cart deleted successfully"
}
```

**Fehlerfälle**

| Code | Beschreibung                      |
|------|-----------------------------------|
| 401  | Nicht authentifiziert             |
| 403  | Benutzer nicht validiert          |
| 404  | Warenkorb nicht gefunden          |
| 500  | Serverfehler                      |

---

### `POST /api/carts/items`

**Beschreibung**  
Fügt ein Produkt zum Warenkorb hinzu (oder erhöht die Menge).

**Request Body**

```json
{
  "productId": 5,
  "quantity": 2
}
```

**Erfolgreiche Antwort**

```json
{
  "message": "Item added to cart successfully",
  "itemId": 12,
  "newQuantity": 2
}
```

**Fehlerfälle**

| Code | Beschreibung                      |
|------|-----------------------------------|
| 400  | Ungültiger Body / fehlende Daten  |
| 401  | Nicht authentifiziert             |
| 403  | Benutzer nicht validiert          |
| 404  | Warenkorb oder Produkt nicht gefunden |
| 500  | Serverfehler                      |

---

### `PUT /api/carts/items`

**Beschreibung**  
Ändert die Menge eines Produkts im Warenkorb.

**Request Body**

```json
{
  "itemId": 12,
  "quantity": 5
}
```

**Erfolgreiche Antwort**

```json
{
  "message": "Quantity updated successfully",
  "itemId": 12,
  "newQuantity": 5
}
```

**Fehlerfälle**

| Code | Beschreibung                      |
|------|-----------------------------------|
| 400  | Ungültiger Body / Menge ≤ 0       |
| 401  | Nicht authentifiziert             |
| 403  | Benutzer nicht validiert          |
| 404  | Artikel nicht gefunden            |
| 500  | Serverfehler                      |

---

### `DELETE /api/carts/items`

**Beschreibung**  
Entfernt ein Produkt vollständig aus dem Warenkorb.

**Request Body**

```json
{
  "itemId": 12
}
```

**Erfolgreiche Antwort**

```json
{
  "message": "Item deleted successfully",
  "itemId": 12
}
```

**Fehlerfälle**

| Code | Beschreibung                      |
|------|-----------------------------------|
| 400  | Ungültiger Body                   |
| 401  | Nicht authentifiziert             |
| 403  | Benutzer nicht validiert          |
| 404  | Artikel nicht gefunden            |
| 500  | Serverfehler                      |

---

## 🗣️ Review APIs

---

### `GET /api/products/:id/reviews`

**Beschreibung**  
Gibt alle Bewertungen zu einem bestimmten Produkt zurück. Wenn das Produkt nicht existiert, wird ein Fehler zurückgegeben. Wenn es existiert, aber noch keine Bewertungen hat, ist `data: []` enthalten und ein Hinweis, dass keine Reviews vorhanden sind.

**Pfadparameter:**

| Parameter | Beschreibung               | Beispiel |
|-----------|----------------------------|----------|
| `id`      | ID des Produkts            | `42`     |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": [
    {
      "id": 3,
      "customer_id": 7,
      "product_id": 42,
      "rating": 4.5,
      "comment": "Sehr schönes Produkt",
      "created_at": "2025-05-25T13:00:00Z"
    }
  ]
}
```

**Fehlerfälle**

| Code | Fehler                       | Beschreibung                              |
|------|------------------------------|-------------------------------------------|
| 404  | Product not found            | Produkt mit angegebener ID existiert nicht |
| 200  | success: true, data: []      | Produkt hat noch keine Reviews             |

---

### `POST /api/products/:id/reviews`

**Beschreibung**  
Fügt eine Bewertung für ein Produkt hinzu. Nur eingeloggte Nutzer können eine Bewertung schreiben. Ein Nutzer darf ein Produkt nur einmal bewerten.

**Pfadparameter:**

| Parameter | Beschreibung               | Beispiel |
|-----------|----------------------------|----------|
| `id`      | ID des Produkts            | `42`     |

**Request-Body:**

| Feld     | Typ     | Beschreibung               |
|----------|---------|----------------------------|
| `rating` | float   | Bewertung (0–5 in 0.5er-Schritten) |
| `comment`| string  | Kommentar (erforderlich)    |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": {
    "id": 5,
    "customer_id": 3,
    "product_id": 42,
    "rating": 4.0,
    "comment": "Solide",
    "created_at": "2025-05-27T12:00:00Z"
  }
}
```

**Fehlerfälle**

| Code | Fehler                     | Beschreibung                                  |
|------|----------------------------|-----------------------------------------------|
| 400  | Invalid rating             | Bewertung liegt außerhalb 0–5 oder kein 0.5er |
| 400  | Missing comment            | Kommentar ist erforderlich                    |
| 404  | Product not found          | Produkt existiert nicht                       |
| 409  | Review already exists      | Nutzer hat dieses Produkt bereits bewertet    |

---

### `PUT /api/reviews/:id`

**Beschreibung**  
Ermöglicht dem Ersteller oder einem Admin, eine Bewertung zu ändern (`rating`, `comment`). Nur diese Felder sind erlaubt.

**Pfadparameter:**

| Parameter | Beschreibung        | Beispiel |
|-----------|---------------------|----------|
| `id`      | ID der Bewertung    | `5`      |

**Request-Body:**

| Feld     | Typ     | Beschreibung                         |
|----------|---------|--------------------------------------|
| `rating` | float   | Neue Bewertung (optional)            |
| `comment`| string  | Neuer Kommentar (optional)           |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": {
    "id": 5,
    "rating": 5,
    "comment": "Super!",
    "updated_at": "2025-05-27T13:00:00Z"
  }
}
```

**Fehlerfälle**

| Code | Fehler               | Beschreibung                                |
|------|----------------------|---------------------------------------------|
| 400  | Invalid rating       | Bewertung liegt außerhalb gültiger Werte    |
| 403  | Not authorized       | Nicht der Ersteller/Admin                   |
| 404  | Review not found     | Bewertung mit ID nicht gefunden             |

---

### `DELETE /api/reviews/:id`

**Beschreibung**  
Löscht eine Bewertung. Nur erlaubt für Ersteller, Admin oder Produktbesitzer.

**Pfadparameter:**

| Parameter | Beschreibung        | Beispiel |
|-----------|---------------------|----------|
| `id`      | ID der Bewertung    | `5`      |

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "message": "Review deleted"
}
```

**Fehlerfälle**

| Code | Fehler               | Beschreibung                                |
|------|----------------------|---------------------------------------------|
| 403  | Not authorized       | Kein Zugriff                                |
| 404  | Review not found     | Bewertung mit ID nicht gefunden             |

---

## 📦 Order APIs

---

### `GET /api/orders`

**Beschreibung**  
Gibt eine Liste von Bestellungen zurück. Welche Daten einsehbar sind, hängt von der Rolle des Nutzers ab:

- **Kunden (roleId 3):** sehen ihre eigenen Bestellungen.
- **Verkäufer (roleId 2):** sehen Verkäufe ihrer Produkte.
- **Admins (roleId 1):** müssen `product_id` angeben, um Verkäufe zu einem Produkt einzusehen.

Optional kann ein `status`-Filter übergeben werden.

**Query-Parameter:**

| Parameter     | Typ     | Beschreibung                                      | Beispiel |
|---------------|---------|---------------------------------------------------|----------|
| `product_id`  | int     | Erforderlich für Admins, sonst ignoriert          | `5`      |
| `status`      | int     | Optionaler Status-Filter                          | `2`      |

**Erfolgreiche Antwort (Beispiel Kunde)**

```json
{
  "success": true,
  "data": [
    {
      "order_id": 182,
      "order_date": "2025-05-27T10:14:11.953Z",
      "total_price": "663.07",
      "status": "Pending",
      "items": [
        {
          "product_id": 5,
          "name": "PixelNFT #5",
          "unit_price": 252.19,
          "quantity": 1
        },
        {
          "product_id": 1,
          "name": "PixelNFT #1",
          "unit_price": 102.72,
          "quantity": 4
        }
      ]
    }
  ]
}
```

**Fehlerfälle**

| Code | Fehler                             | Beschreibung                                                      |
|------|------------------------------------|-------------------------------------------------------------------|
| 400  | Invalid status ID                  | Ungültiger `status`-Wert                                          |
| 400  | Missing product_id for admin       | Admin-Request ohne `product_id`                                   |
| 404  | Keine Bestellungen mit Status      | Status angegeben, aber keine passende Bestellung vorhanden        |
| 500  | Server error                       | Interner Fehler beim Abrufen der Bestellungen                     |

---

### `POST /api/orders`

**Beschreibung**  
Erstellt eine neue Bestellung aus dem aktuellen Warenkorb des Nutzers. Prüft, ob genügend Lagerbestand vorhanden ist.

**Body:** _(nicht erforderlich)_

Nur eingeloggte Kunden können Bestellungen aufgeben.

**Erfolgreiche Antwort**

```json
{
  "success": true,
  "data": {
    "order_id": 183,
    "order_date": "2025-05-27T10:45:24.149Z",
    "total_price": 102.72,
    "status": "Pending",
    "items": [
      {
        "product_id": 1,
        "name": "PixelNFT #1",
        "unit_price": 102.72,
        "quantity": 1
      }
    ]
  }
}
```

**Fehlerfälle**

| Code | Fehler                            | Beschreibung                                                       |
|------|-----------------------------------|--------------------------------------------------------------------|
| 400  | Cart is empty                     | Warenkorb ist leer                                                 |
| 409  | Insufficient stock                | Lagerbestand reicht für ein oder mehrere Produkte nicht aus        |
| 500  | Server error during order creation| Interner Fehler bei der Auftragserstellung                         |

---

### `PUT /api/orders/:orderId`

**Beschreibung**
Aktualisiert den Status einer Bestellung. Nur **Admins (roleId 1)** oder der **zuständige Verkäufer (roleId 2)** dürfen den Status einer Bestellung ändern. Kunden (roleId 3) haben keinen Zugriff.

---

**Pfadparameter:**

| Parameter | Typ | Beschreibung              | Beispiel |
|-----------|-----|---------------------------|----------|
| orderId   | int | Die ID der Bestellung     | 183      |

---

**Request Body:**

| Feld      | Typ | Beschreibung                           | Beispiel |
|-----------|-----|----------------------------------------|----------|
| status_id | int | Neuer Status (muss gültig sein)        | 2        |

---

**Erfolgreiche Antwort**

**Statuscode:** 200 OK

```
{
  "success": true,
  "message": "Order status updated successfully",
  "data": {
    "order_id": 183,
    "new_status_id": 2
  }
}
```

---

**Fehlerfälle**

| Code | Fehler                                 | Beschreibung                                                                 |
|------|----------------------------------------|------------------------------------------------------------------------------|
| 400  | Invalid order ID                       | Ungültige oder fehlende orderId im Pfad                                      |
| 400  | Invalid JSON format                    | Body konnte nicht als JSON geparst werden                                   |
| 400  | Missing or invalid status_id           | status_id fehlt oder ist ungültig                                           |
| 400  | Invalid status_id – does not exist     | Angegebener Status existiert nicht in der order_status-Tabelle              |
| 404  | Order not found                        | Es existiert keine Bestellung mit der übergebenen ID                        |
| 413  | Payload too large                      | Body ist zu groß                                                            |
| 500  | Server error during status update      | Interner Fehler beim Aktualisieren der Bestellung    
---

## 🧠 Technical Note: No Express – Custom Middleware & Routing

This backend does not use Express or any framework.  
Instead, it relies entirely on Node.js's native `http` module and a custom middleware architecture using a central `router.js`.

### 🛣️ Routing

All routes are defined using regular expressions in a central routing list inside `router.js`. URL parameters are extracted manually:

```js
const url = new URL(req.url, `http://${req.headers.host}`);
req.query = url.searchParams;
req.params = url.pathname.match(/^\/api\/products\/(\d+)$/)?.slice(1) || [];
```

### 📦 Body Parsing

The body is parsed manually without helper libraries. Example:

```js
let body = '';
let bodySize = 0;
const MAX_BODY_SIZE = 1e6;

req.on('data', chunk => {
  bodySize += chunk.length;
  if (bodySize > MAX_BODY_SIZE) {
    // Payload too large
  }
  body += chunk;
});

req.on('end', () => {
  const data = JSON.parse(body);
});
```

### 🔐 Authentication & Authorization

- Authentication is handled via JWT stored in cookies using the `withAuth.js` middleware.
- Authorization (e.g., role checks or ownership) is enforced with composable middlewares like `requireRole`, `requireOwnership`, and `requireValidatedUser`.
- Middleware composition is managed via wrapper functions like `and()` and `or()` from `combine.js`.

Example:

```js
handler: withAuth(
  or(
    and(requireRole(1), requireValidatedUser),
    and(requireOwnership(...), requireValidatedUser)
  )(actualHandler)
)
```

### ✅ Objective

- Full control over the request lifecycle
- Zero overhead from external frameworks
- Ideal for educational projects or full transparency
---

## 📊 Exampel Data Flow Diagram

```mermaid
graph TD
    A[Client Request: /api/products/:id] -->|HTTP GET| B[Node.js http server]
    B --> C[router.js]

    C --> D{Path matches?}
    D -->|Yes| E[getProductById handler]
    D -->|No| Z[Return 404]

    E --> F[withAuth middleware]
    F --> G[requireRole / requireOwnership]
    G -->|Authorized| H[getProductByIdModel]

    H --> I[(PostgreSQL)]
    I --> H
    H --> J[Return product JSON]
    J --> K[Send Response to Client]

    G -->|Not authorized| Y[Return 403]
    F -->|Not authenticated| X[Return 401]
```