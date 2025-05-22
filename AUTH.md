# 🔐 Authentication & Authorization in DHBW WebShop

This page documents the full authentication and authorization process used in the **DHBW WebShop** backend, including JWT handling, middleware, and route access logic.

---

## 📋 Overview

The backend uses **manual HTTP handling** (no Express) to authenticate and authorize users via **JWT tokens stored in HttpOnly cookies**.  
Middleware modules ensure only verified and authorized users can access protected resources.

---

## 🔄 Auth Lifecycle (Summary)

1. `POST /api/auth/register`: Registers a new user and generates a verification token.
2. `GET /api/auth/verify?token=...`: Confirms the email address using the token.
3. `POST /api/auth/login`: Logs in a verified user and sets a `HttpOnly` JWT cookie.
4. Authenticated requests include the cookie and pass through `withAuth` middleware.
5. `POST /api/auth/logout`: Expires the JWT cookie to end the session.
6. `POST /api/auth/request-reset`: Generates and logs a password reset token.
7. `POST /api/auth/reset?token=...`: Updates the password if the token is valid.
8. `POST /api/auth/resend-verification`: Sends a new verification token if needed.

---

## 🌐 Endpoints

| Method | Endpoint                        | Description                          |
|--------|----------------------------------|--------------------------------------|
| POST   | `/api/auth/register`            | Register new user                    |
| GET    | `/api/auth/verify`              | Verify email via token               |
| POST   | `/api/auth/login`               | Log in and set HttpOnly cookie       |
| POST   | `/api/auth/logout`              | Expire JWT cookie                    |
| POST   | `/api/auth/request-reset`       | Generate password reset token        |
| POST   | `/api/auth/reset?token=...`     | Reset password                       |
| POST   | `/api/auth/resend-verification` | Resend verification email (console)  |

---

## 🔐 JWT Authentication

### Token Structure

JWT tokens contain the `userId` only. The user's role and status are resolved **on the server** from the database when needed.

```json
{
  "userId": 123,
  "iat": 1716364732,
  "exp": 1716368332
}
```

### Creation

```js
const jwt = require('jsonwebtoken');
const JWT_ACCESS_SECRET = process.env.JWT_ACCESS_SECRET;
const JWT_ACCESS_EXPIRATION = parseInt(process.env.JWT_ACCESS_EXPIRATION); // in minutes

function signAccessToken(user) {
  return jwt.sign(
    { userId: user.id },
    JWT_ACCESS_SECRET,
    { expiresIn: `${JWT_ACCESS_EXPIRATION}m` }
  );
}
```

### Verification

```js
function verifyAccessToken(token) {
  try {
    return jwt.verify(token, JWT_ACCESS_SECRET);
  } catch (err) {
    return null;
  }
}
```

### Delivery via Cookie

JWTs are returned as `Set-Cookie` headers and **stored in HttpOnly cookies**, which are not accessible by JavaScript on the client side.

```http
Set-Cookie: accessToken=...; HttpOnly; Path=/; Max-Age=3600
```

---

## 🧱 Middleware

### `withAuth`

- Extracts the token from the cookie.
- Verifies it and loads the user's `role_id` from DB.
- Attaches `req.user = { userId, roleId }`.

### `requireRole(roleId...)`

- Fetches the user's role from DB.
- Compares with allowed roles.

### `requireValidatedUser`

- Ensures the `status_id = 1` (`validated`) in DB.

### `requireOwnership(getOwnerIdFn)`

- Compares `req.user.userId` to the owner of a resource.

---

## 🧠 Password Policies

Password complexity rules:

- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

Validation is done before hashing using `bcrypt`.

---

## 🔄 Visual Flow

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant DB

    Client->>Server: POST /api/auth/register
    Server->>DB: INSERT user + token
    Server-->>Client: 201 Created (token printed)

    Client->>Server: GET /api/auth/verify?token=abc
    Server->>DB: UPDATE status_id = 1
    Server-->>Client: 200 OK

    Client->>Server: POST /api/auth/login
    Server->>DB: Find + check password
    Server-->>Client: Set-Cookie: accessToken=...

    Client->>Server: GET /api/products
    Server->>Server: withAuth + requireValidatedUser
    Server->>DB: SELECT ...
    Server-->>Client: 200 OK

    Client->>Server: POST /api/auth/logout
    Server-->>Client: Set-Cookie: accessToken expired
```

---

## 🛡️ Access Control Matrix

| Route                            | Auth | Verified | Owner/Admin | Role Check |
|----------------------------------|------|----------|-------------|------------|
| `/api/products` (GET)           | No   | No       | No          | -          |
| `/api/products/:id` (PUT)       | Yes  | Yes      | Yes         | ✔          |
| `/api/users/:id` (PUT)          | Yes  | Yes      | Yes         | ✔          |
| `/api/admin/users/:id` (PUT)    | Yes  | Yes      | No          | Admin only |
| `/api/products/:id/images` (POST) | Yes| Yes      | Yes         | ✔          |

---

## 🧪 Example cURL

```bash
curl -X GET http://localhost:3000/api/users/123 \
     --cookie "accessToken=eyJhbGciOiJIUzI1NiIs..."
```

---

## 🧩 Notes

- All verification/reset tokens are logged to console (no mail provider).
- JWT token expiration is configured via `.env` → `JWT_ACCESS_EXPIRATION`.
- The backend **does not store refresh tokens**.
- Revoking a token = logout (invalidate cookie).

---

Securely engineered with ❤️ for learning and practice.