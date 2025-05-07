# Database

The application uses **PostgreSQL** as its relational database.

---

## 🧾 Schema

Defined in `backend/db/init.sql`:

```sql
CREATE TABLE IF NOT EXISTS products (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  price NUMERIC(10, 2) NOT NULL
);
```

---

## 🌱 Seed Data

Also in `init.sql`:

```sql
INSERT INTO products (name, price) VALUES
('Produkt A', 9.99),
('Produkt B', 19.99);
```

---

## ⚙️ Configuration

Docker Compose provides a `postgres:16` image. Configuration is handled via environment variables:

```yaml
environment:
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: postgres
  POSTGRES_DB: webshop
```

The backend connects via:

```
DATABASE_URL=postgres://postgres:postgres@db:5432/webshop
```

---

## 🧪 Testing Locally

You can use a GUI like DBeaver...

```bash
./start.sh
```

start the docker-compose normally, you can reach the database now with:

	•	Datenbanktyp: PostgreSQL
	•	Host: localhost
	•	Port: 5432
	•	Datenbank: webshop
	•	Benutzer: postgres
	•	Passwort: postgres

---

## 🔄 Reset Database

```bash
docker compose down -v && ./start.sh
```
This resets the volume and re-runs the `init.sql` script.
