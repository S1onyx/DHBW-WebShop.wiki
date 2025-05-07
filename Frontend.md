# Frontend

The frontend of this project is built using **vanilla HTML, CSS, and JavaScript** – no frameworks or build tools are involved.

---

## 📁 Structure

- `index.html` – Entry point of the website
- `css/styles.css` – Contains all global styling
- `js/main.js` – Handles fetching data from the backend and rendering it

---

## 🧠 Features

- Simple responsive layout using flexbox and CSS shadows
- Product list dynamically fetched from backend API
- Fully decoupled: communicates with backend via REST calls

---

## 🧪 How to develop

### Edit HTML/CSS
Make changes in the `frontend/` directory and refresh your browser. No build step required.

### Edit JavaScript
In `js/main.js`, the product list is fetched using:

```js
fetch('/api/products')
```

Make sure the backend is running (Docker or manual) and the `/api/products` endpoint is accessible.

---

## 🌐 Serving the Frontend

In Docker, nginx serves the frontend via:

```nginx
location / {
  root /usr/share/nginx/html;
  index index.html;
}
```

Alternatively, use any static server:

```bash
npx serve frontend
```
