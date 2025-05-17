# 🌐 Frontend

The frontend of this webshop is built using **vanilla HTML, CSS, and JavaScript** – meaning no frameworks or build tools are involved. It's lightweight, fully static, and easy to modify.

---

## 📁 Folder Structure

```text
frontend/
├── index.html         # Homepage with product list
├── product.html       # Product detail view
├── header.html        # Shared header (partial)
├── footer.html        # Shared footer (partial)
├── css/
│   ├── styles.css     # Global styles
│   └── product.css    # Product detail styles
├── js/
│   ├── main.js        # Loads product list
│   └── product.js     # Loads product detail + reviews
└── vite.config.js     # Used for local dev mode (Vite proxy)
```

---

## 🧠 Features

- ✅ Fully decoupled static frontend
- 🎯 REST-based communication with backend API
- 📱 Responsive layout using flexbox and CSS utility classes
- 🧩 HTML Partials for reusability (`header.html`, `footer.html`)
- ⭐ Product details include reviews, ratings and multiple images

---

## 🔌 JavaScript Logic Overview

### `main.js`
- Loads product list on `index.html`
- Makes GET request to `/api/products`
- Renders product links with name, price, and availability

### `product.js`
- Parses product ID from URL
- Fetches product details from `/api/products/:id`
- Displays title, description, seller, stock, price, images, and reviews

---

## 🧪 Development Workflow

### 1. Edit HTML/CSS
Just open and edit files inside `frontend/` — no bundling or compiling required.

### 2. Edit JavaScript
Make edits to `main.js` or `product.js` depending on the page. To see data, make sure the backend is accessible.

### 3. Live Preview (recommended for dev mode)

Start dev mode using:

```bash
./start.sh --dev
```

This uses **Vite** to enable hot-reloading of the frontend via `vite.config.js`.

---

## 🌐 How It's Served

### In Docker (Production Mode)

Static files are served via `nginx`:

```nginx
location / {
  root /usr/share/nginx/html;
  index index.html;
}
```

### In Dev Mode (with Vite)

Requests to `/api/*` are proxied to the backend:

```js
// vite.config.js
export default {
  server: {
    proxy: {
      '/api': 'http://localhost:3000'
    }
  }
}
```

---

## 📊 Visual Overview

```mermaid
flowchart TD
  index_html --> main_js
  main_js --> api_products

  product_html --> product_js
  product_js --> api_product_id
  product_js --> render_output

  %% Beschriftungen via click-freundlichen Labels
  index_html["index.html"]
  main_js["main.js - lädt Produktliste"]
  api_products["GET /api/products"]

  product_html["product.html"]
  product_js["product.js - lädt Details"]
  api_product_id["GET /api/products/:id"]
  render_output["Darstellung: Bilder, Bewertungen, Lagerbestand"]

  classDef html fill:#e3f2fd,stroke:#2196f3,stroke-width:2px;
  classDef js fill:#fce4ec,stroke:#ec407a,stroke-width:2px;
  classDef api fill:#c8e6c9,stroke:#388e3c,stroke-width:2px;
  classDef logic fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;

  class index_html,product_html html;
  class main_js,product_js js;
  class api_products,api_product_id api;
  class render_output logic;
```

---

## ✅ Summary

- Lightweight static frontend (no framework)
- Easy to extend and style
- Communicates via REST APIs to backend
- Runs in Docker or standalone (with `serve`)
- Hot-reload available via `start.sh --dev`