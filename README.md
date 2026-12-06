# 🚗 BMW SpareHub — Automotive Spare Parts & Fulfillment Platform

A full-stack, role-based e-commerce platform for genuine BMW spare parts. Customers register their BMW, browse **parts that fit their vehicle**, order them for pickup / home delivery / technician installation, and track the order. Admins, technicians and delivery executives each get their own portal.

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, Axios |
| Backend API | Java 21, Spring Boot 3.2, Spring Security + JWT, Spring Data JPA, springdoc-openapi (Swagger) |
| Recommendation service | Python, FastAPI, scikit-learn, pandas, NumPy |
| Database | PostgreSQL 16 |
| DevOps | Docker, Docker Compose, Nginx (serves the SPA and proxies `/api`) |

---

## 📑 Table of contents

1. [Features](#-features)
2. [Architecture](#-architecture)
3. [Project structure](#-project-structure)
4. [Screenshots](#-screenshots)
5. [Quick start (Docker)](#-quick-start-docker--recommended)
6. [Run each service manually (no Docker)](#-run-each-service-manually-no-docker)
7. [Demo accounts & OTP](#-demo-accounts--otp)
8. [API documentation](#-api-documentation)
9. [How to build a full-stack project like this — step by step](#-how-to-build-a-full-stack-project-like-this--step-by-step)
10. [Troubleshooting](#-troubleshooting)
11. [License](#-license)

---

## ✨ Features

**Customer portal**
- Register / login with **OTP verification**, forgot-password flow
- Manage BMW vehicles (model, VIN, registration number) — the *active vehicle* filters the catalog to compatible parts
- Product catalog with search, sorting, filters, stock badges (In Stock / Low Stock)
- Cart, checkout (Store Pickup, Home Delivery or Installation Service, UPI / Card / Cash on Pickup)
- Order history with a live order-progress tracker and cancellation
- Dashboard with promo carousel and **ML-powered trending / similar part recommendations**

**Admin portal** — dashboard KPIs, products, categories, vehicle models, part-to-vehicle compatibility, inventory, low-stock alerts, orders, users and audit logs

**Technician portal** — assigned installation jobs and status updates

**Delivery portal** — assigned deliveries and status updates

---

## 🏗 Architecture

```
                    ┌────────────────────────┐
   Browser ───────▶ │  Nginx  (port 80)      │  serves the built React SPA
                    │  /api/*  ─ proxy ─┐    │
                    └───────────────────┼────┘
                                        ▼
                    ┌────────────────────────────┐        ┌───────────────────────────┐
                    │ Spring Boot backend (8080) │ ─────▶ │ FastAPI recommendation    │
                    │ REST + JWT + Swagger       │  HTTP  │ service (8000)            │
                    └──────────────┬─────────────┘        └─────────────┬─────────────┘
                                   │ JDBC                               │ psycopg2
                                   ▼                                    ▼
                              ┌─────────────────────────────────────────────┐
                              │ PostgreSQL 16  (schema + seed on first run) │
                              └─────────────────────────────────────────────┘
```

### Ports used by Docker Compose

| Service | Container port | Host port |
|---|---|---|
| Frontend (Nginx) | 80 | **80** |
| Backend (Spring Boot) | 8080 | **8081** |
| Recommendation (FastAPI) | 8000 | **8002** |
| PostgreSQL | 5432 | **5433** |

---

## 📂 Project structure

```
.
├── backend/                 # Spring Boot API (auth, product, cart, order, inventory, vehicle, admin, ...)
│   └── src/main/java/com/bmw/sparehub/...
├── frontend/                # React + TypeScript SPA
│   └── src/ (pages, layouts, routes, services, store, types)
├── recommendation-service/  # FastAPI + scikit-learn (similar / trending parts)
├── database/
│   ├── schema/01_schema.sql # tables, constraints
│   └── seed/*.sql           # users, vehicle models, categories, products, compatibility, inventory, technicians
├── docker/                  # Dockerfiles for each service + nginx.conf
├── docs/screenshots/        # images used in this README
├── docker-compose.yml
└── .env.example
```

---

## 📸 Screenshots

### Authentication

| Login | Register |
|---|---|
| ![Login](docs/screenshots/01-login.png) | ![Register](docs/screenshots/02-register.png) |

**OTP verification** (after login, a 6-digit code is required)

![OTP verification](docs/screenshots/03-otp-verification.png)

### Customer portal

**Dashboard**

![Customer dashboard](docs/screenshots/04-dashboard.png)

**Add a BMW vehicle → My Vehicles**

| Add vehicle | My vehicles (active vehicle) |
|---|---|
| ![Add vehicle](docs/screenshots/05-add-vehicle.png) | ![My vehicles](docs/screenshots/06-my-vehicles.png) |

**Browse parts** — filtered to the active vehicle (BMW X3), with search, sorting and filters

![Catalog](docs/screenshots/07-catalog.png)

![Catalog filters](docs/screenshots/08-catalog-filters.png)

**Cart → Checkout**

| Cart | Checkout |
|---|---|
| ![Cart](docs/screenshots/09-cart.png) | ![Checkout](docs/screenshots/10-checkout.png) |

**Orders → Order details & progress tracker**

| My orders | Order details |
|---|---|
| ![My orders](docs/screenshots/12-my-orders.png) | ![Order details](docs/screenshots/13-order-details.png) |

### Admin portal (`/admin/login`)

| Login | Dashboard |
|---|---|
| ![Admin login](docs/screenshots/14-admin-login.png) | ![Admin dashboard](docs/screenshots/15-admin-dashboard.png) |

| Products | Inventory |
|---|---|
| ![Admin products](docs/screenshots/16-admin-products.png) | ![Admin inventory](docs/screenshots/17-admin-inventory.png) |

| Orders | Low-stock alerts |
|---|---|
| ![Admin orders](docs/screenshots/18-admin-orders.png) | ![Low stock](docs/screenshots/20-admin-low-stock.png) |

### Technician & Delivery portals

| Technician (`/technician/login`) | Delivery (`/delivery/login`) |
|---|---|
| ![Technician dashboard](docs/screenshots/21-technician-dashboard.png) | ![Delivery dashboard](docs/screenshots/22-delivery-dashboard.png) |

---

## 🚀 Quick start (Docker — recommended)

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (on Windows it needs WSL 2 — Docker Desktop sets this up for you)
- Git

### Steps

```bash
# 1. Clone
git clone https://github.com/SathishKumar7904/BMWSpareHub.git
cd BMWSpareHub

# 2. (Optional) create your own env file – defaults in docker-compose.yml already work
cp .env.example .env

# 3. Build and start PostgreSQL + recommendation service + backend + frontend
docker compose up -d --build

# 4. Watch the backend come up (takes ~30-60 s the first time)
docker compose logs -f backend
```

Open:

| What | URL |
|---|---|
| **Web app** | http://localhost |
| Swagger UI (API docs) | http://localhost:8081/swagger-ui/index.html |
| Recommendation service docs | http://localhost:8002/docs |
| Recommendation health | http://localhost:8002/health |

Stop / reset:

```bash
docker compose down        # stop, keep data
docker compose down -v     # stop and DELETE the database volume (re-seeds on next start)
```

---

## 🧑‍💻 Run each service manually (no Docker)

**Requirements:** JDK 21, Maven 3.9+, Node.js 18+, Python 3.11+, PostgreSQL 16

### 1. Database
```bash
createdb sparehub_db
# create the user/password you will pass to the backend, then load schema + seeds in order:
psql -d sparehub_db -f database/schema/01_schema.sql
psql -d sparehub_db -f database/seed/01_users.sql
psql -d sparehub_db -f database/seed/02_vehicle_models.sql
psql -d sparehub_db -f database/seed/03_categories.sql
psql -d sparehub_db -f database/seed/04_products.sql
psql -d sparehub_db -f database/seed/05_compatibility.sql
psql -d sparehub_db -f database/seed/06_inventory.sql
psql -d sparehub_db -f database/seed/07_technicians.sql
```

### 2. Recommendation service (port 8000)
```bash
cd recommendation-service
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# env: POSTGRES_HOST, POSTGRES_PORT, POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD
uvicorn main:app --port 8000 --reload
```

### 3. Backend (port 8080)
```bash
cd backend
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/sparehub_db
export SPRING_DATASOURCE_USERNAME=<db user>
export SPRING_DATASOURCE_PASSWORD=<db password>
export JWT_SECRET=<64-char hex secret>
export DEV_MODE_OTP_ENABLED=true
export DEV_MODE_OTP=123456
export RECOMMENDATION_SERVICE_URL=http://localhost:8000
mvn spring-boot:run
```
(PowerShell: use `$env:NAME="value"` instead of `export`.)

### 4. Frontend (port 3000)
```bash
cd frontend
npm install
npm run dev          # Vite proxies /api and /uploads to http://localhost:8080
```
Open http://localhost:3000.

---

## 🔑 Demo accounts & OTP

Seeded accounts (created from [`database/seed`](database/seed) and re-hashed by the backend on start-up):

| Portal | URL | Email | Password |
|---|---|---|---|
| Admin | `/admin/login` | `admin@sparehub.local` | `Admin@123` |
| Customer | `/login` | `customer1@sparehub.local` | `Customer@123` |
| Technician | `/technician/login` | `tech1001@sparehub.local` | `Tech@123` |
| Delivery | `/delivery/login` | `del1001@sparehub.local` | `Delivery@123` |

You can also create your own customer at `/register`.

> **OTP:** customer login asks for a 6-digit OTP. With `DEV_MODE_OTP_ENABLED=true` (the default in `docker-compose.yml`) the OTP is always **`123456`**. The real generated OTP is also printed in the backend log (`docker compose logs backend`) because SMTP is not configured locally.
>
> ⚠️ These are development credentials. Change all passwords, the `JWT_SECRET` and disable the dev OTP before any real deployment.

---

## 📖 API documentation

The backend exposes a documented REST API under `/api/v1` (Swagger UI: `/swagger-ui/index.html`). Main areas:

`/auth` (register, login, verify-otp, forgot/reset password) · `/products` · `/categories` · `/vehicles` · `/cart` · `/orders` · `/admin/**` · `/technician/**` · `/delivery/**` · recommendations (proxied to the FastAPI service)

Authenticated endpoints expect `Authorization: Bearer <JWT>`; role checks (`CUSTOMER`, `ADMIN`, `TECHNICIAN`, `DELIVERY_EXECUTIVE`) are enforced by Spring Security.

---

## 🛠 How to build a full-stack project like this — step by step

This is the process used to structure BMW SpareHub; you can follow the same roadmap for any full-stack app.

### Step 1 — Define the problem, roles and features
Write down *who* uses the system (customer, admin, technician, delivery) and the user stories for each. Decide the MVP: auth → catalog → cart → order → fulfilment.

### Step 2 — Design the architecture and the database
- Pick a 3-tier layout: **SPA frontend ↔ REST API ↔ relational DB**, plus any extra microservice (here: ML recommendations).
- Draw an ER diagram (users, vehicle_models, categories, products, part_compatibility, inventory, carts, orders, order_items, technicians, ...).
- Turn it into `database/schema/01_schema.sql` and write repeatable seed scripts in `database/seed/`.

### Step 3 — Build the backend (Spring Boot)
1. Generate the project with [start.spring.io](https://start.spring.io) (Web, Data JPA, Security, Validation, Mail, PostgreSQL, Lombok).
2. Organise code **by feature** (`auth`, `product`, `cart`, `order`, `inventory`, ...), each with `controller → service → repository → entity/dto`.
3. Add **JWT authentication** and role-based authorization in Spring Security; add OTP verification for login.
4. Add global exception handling and request validation.
5. Document the API with springdoc-openapi (Swagger) and test each endpoint.

### Step 4 — Build the recommendation microservice (FastAPI)
Read orders / cart activity from PostgreSQL, compute *trending* and *similar* products with scikit-learn / pandas, expose them as small REST endpoints and call them from the Spring Boot backend.

### Step 5 — Build the frontend (React + TypeScript)
1. `npm create vite@latest` → React + TS, then add Tailwind CSS, React Router and Axios.
2. Create **layouts** per role (customer / admin / technician / delivery) and **protected routes** that check the JWT and role.
3. Put all HTTP calls in a `services/` folder (one Axios instance with the JWT interceptor) and shared state in `store/`.
4. Build pages: auth → dashboard → catalog → cart → checkout → orders, then the admin/technician/delivery pages.
5. In dev, proxy `/api` to the backend in `vite.config.ts` to avoid CORS problems.

### Step 6 — Containerise everything
- One `Dockerfile` per service (multi-stage builds: Maven → JRE image, Node build → Nginx image, Python slim image).
- `docker-compose.yml` wires PostgreSQL (with the schema/seed mounted into `/docker-entrypoint-initdb.d`), the recommendation service, the backend and the frontend, with health checks and `depends_on`.
- Nginx serves the static SPA and reverse-proxies `/api` to the backend.

### Step 7 — Test, document, publish
- Verify every flow in the browser (register → OTP → add vehicle → add to cart → checkout → track order → admin processes the order).
- Capture screenshots, write the README, add a `.gitignore`, `.env.example` and a license.
- `git init`, commit, create the GitHub repository and `git push`.

---

## 🩹 Troubleshooting

| Problem | Fix |
|---|---|
| `error during connect … dockerDesktopLinuxEngine` | Docker Desktop is not running — start it and wait until the engine says *Running*. |
| Docker Desktop says WSL is missing (Windows) | Run `wsl --install` in an admin PowerShell, reboot, then start Docker Desktop. |
| Port already in use (80 / 8081 / 8002 / 5433) | Change the host port in `docker-compose.yml` or stop the other program. |
| Catalog shows *0 parts available* | The seed did not load. Run `docker compose down -v && docker compose up -d --build` so PostgreSQL re-runs the seed scripts, then check `docker compose logs postgres` for `ERROR`. |
| Changed seed/schema SQL but nothing happens | Init scripts only run on an **empty** volume — use `docker compose down -v`. |
| OTP not received | Use `123456` (dev mode) or read the code from `docker compose logs backend`. |

---

## 📄 License

Released under the [MIT License](LICENSE).
