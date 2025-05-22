# 🔐 Authentication & Authorization in DHBW WebShop

This page documents the complete authentication and authorization process used in the **DHBW WebShop** backend.

---

## 📋 Overview

The system implements a custom authentication and authorization flow using **JWT**, **HttpOnly cookies**, and **manual middleware** without using frameworks like Express.  

### Core Concepts:
- **JWT Authentication** via signed tokens stored in cookies.
- **Authorization** via custom middleware based on user roles and ownership.
- **Email Verification** required before login.
- **Password Reset** via tokenized links.
- Middleware-based protection of routes via central `router.js`.

---

## 🔄 Auth Lifecycle (Summary)

1. `POST /api/auth/register` – Register user, generate verification token.
2. `GET /api/auth/verify?token=...` – Verify email.
3. `POST /api/auth/login` – Login with email/username and password.
4. JWT token is set as **HttpOnly Cookie**.
5. Authenticated requests access protected APIs.
6. `POST /api/auth/logout` – Logs user out by expiring the cookie.
7. `POST /api/auth/request-reset` – Sends reset token (console).
8. `POST /api/auth/reset?token=...` – Set a new password.
9. `POST /api/auth/resend-verification` – Request a new verification link.

---

## 🌐 Endpoints

| Method | Endpoint                        | Description                       |
|--------|----------------------------------|-----------------------------------|
| POST   | `/api/auth/register`            | Register new user                 |
| GET    | `/api/auth/verify`              | Verify email via token            |
| POST   | `/api/auth/login`               | Log in user and set cookie        |
| POST   | `/api/auth/logout`              | Invalidate token                  |
| POST   | `/api/auth/request-reset`       | Request a password reset link     |
| POST   | `/api/auth/reset?token=...`     | Set new password via token        |
| POST   | `/api/auth/resend-verification` | Resend verification token         |

---

## 🧠 Technical Implementation

- **JWT**: Created via `jsonwebtoken` and signed using a secret from `.env`.
- **Cookies**: Tokens are sent as `HttpOnly` cookies (not accessible via JS).
- **Validation**: Email verification is required before login.
- **Password**: Must meet complexity rules (8+ chars, upper, lower, digit, symbol).
- **Middleware**:
  - `withAuth`: Validates JWT and loads user info
  - `requireRole`: Checks allowed role(s)
  - `requireValidatedUser`: Allows only verified accounts
  - `requireOwnership`: Protects resources by user ownership

---

## 🔐 Example JWT Structure

```json
{
  "userId": 123,
  "iat": 1716364732,
  "exp": 1716368332
}
```

> Role resolution is handled **server-side**, based on `userId`.

---

## 🔄 Visual Flow

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant DB

    Client->>Server: POST /api/auth/register
    Server->>DB: Create user with token
    Server-->>Client: 201 Created (token logged)

    Client->>Server: GET /api/auth/verify?token=abc
    Server->>DB: Set status=validated
    Server-->>Client: 200 Verified

    Client->>Server: POST /api/auth/login
    Server->>DB: Find user, compare password
    Server-->>Client: Set-Cookie: accessToken=...

    Client->>Server: GET /api/products
    Server->>Server: withAuth + requireValidatedUser
    Server->>DB: Fetch products
    Server-->>Client: 200 JSON

    Client->>Server: POST /api/auth/logout
    Server-->>Client: Set-Cookie: expired
```

---

## 🛡️ Access Control Strategy

- **Unprotected routes**: register, verify, login, logout, request-reset, reset
- **Protected routes**: any `/users`, `/products` PUT/DELETE require `withAuth`
- **Admin routes**: additionally require `requireRole(1)`
- **Ownership routes**: allow access to owners or admins

---

## 📎 Tips for Testing

- Use tools like **Bruno** or **Postman**
- Tokens are printed to console during register/reset
- Always use cookies in requests (HttpOnly – not visible in frontend JS)
- To simulate expired tokens, manipulate `exp` field in `.env`

---

## 🧪 Example Test Cookie

```bash
curl -X GET http://localhost:3000/api/products \
     --cookie "accessToken=eyJhbGciOiJIUzI1NiIsInR..."
```

---

Enjoy secure coding! 🛡️
