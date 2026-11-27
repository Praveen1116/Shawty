# Shawty

A full-stack URL shortener built with **FastAPI**, **Async SQLAlchemy**, **PostgreSQL**, and **React + TypeScript + Tailwind CSS**, containerized with **Docker** and automated with **GitHub Actions CI/CD**.

**Live App:** [https://delightful-sand-030d4c000.8.azurestaticapps.net](https://delightful-sand-030d4c000.8.azurestaticapps.net)

---

## Highlights

- **Cryptographically Random Short Codes** — Generates 6-character alphanumeric codes (`[A-Za-z0-9]{6}`, $62^6 \approx 56.8\text{B}$ combinations) using Python's `secrets` module, enforced at both the application layer and PostgreSQL via a `CHECK` constraint.
- **Automatic Collision Retry** — `POST /api/v1/urls` handles primary-key `IntegrityError` collisions gracefully by rolling back and retrying up to 3 times with a newly generated code.
- **Async Persistence & Migrations** — Uses async SQLAlchemy 2.0 (`AsyncSession` + `psycopg` v3 with `NullPool`) and Alembic migrations (`alembic upgrade head` runs automatically at container startup).
- **Graceful Database Failure Handling** — Catches SQLAlchemy `OperationalError` on both creation and redirection paths and responds with `503 Service Unavailable` instead of unhandled server errors.
- **Client & Server URL Validation** — Frontend normalizes missing protocols (defaulting to `https://`) and validates `http://` / `https://` URLs with a domain name before submitting; backend enforces strict validation via Pydantic's `HttpUrl`.
- **Flexible Proxy & Direct-API Routing** — Works seamlessly behind Vite's dev proxy, Nginx's production reverse proxy (in Docker Compose), or direct cross-origin requests via CORS (`VITE_API_BASE_URL`).
- **Automated CI/CD** — GitHub Actions validates backend tests (against a live PostgreSQL 16 service), frontend linting/builds, Docker Compose builds, pushes backend images to GHCR, and deploys the frontend to Azure Static Web Apps.

---

## Architecture

### System Overview

```mermaid
flowchart LR
    User["Browser / Client"]

    subgraph Frontend["Frontend (client/)"]
        SPA["React 19 + TypeScript SPA<br/>(Vite / Tailwind CSS)"]
        Proxy["Dev: Vite Proxy<br/>Prod Docker: Nginx<br/>Static Hosting: Direct CORS"]
    end

    subgraph Backend["Backend (server/)"]
        API["FastAPI Application<br/>(Uvicorn ASGI)"]
        CodeGen["Short Code Generator<br/>(secrets, 6 chars)"]
        ORM["Async SQLAlchemy + Alembic<br/>(psycopg v3, NullPool)"]
    end

    DB[("PostgreSQL 16<br/>urls table")]

    User --> SPA
    SPA --> Proxy
    Proxy -->|"POST /api/v1/urls<br/>GET /{short_code}"| API
    API --> CodeGen
    API --> ORM
    ORM --> DB
```

### Request Flow

1. **Shortening (`POST /api/v1/urls`)**:
   - The React form validates and normalizes the URL, then sends `{"original_url": "..."}` either directly to `VITE_API_BASE_URL` or via `/api/v1/urls` (proxied by Vite in dev or Nginx in Docker).
   - FastAPI validates the payload with Pydantic `HttpUrl`, generates a 6-character alphanumeric code, and persists it to PostgreSQL inside an async session.
   - If a short-code collision occurs (`IntegrityError`), the transaction rolls back and retries up to 3 attempts.
   - Returns `201 Created` with `{"original_url": "...", "short_code": "..."}`.
2. **Redirection (`GET /{short_code}`)**:
   - Requests matching `^[A-Za-z0-9]{6}$` are routed to FastAPI (directly or through Vite/Nginx proxy).
   - FastAPI queries PostgreSQL for `short_code` and responds with `302 Found` (`Location: <original_url>`) if found, `404 Not Found` if missing, or `503 Service Unavailable` if the database is unreachable.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19 (`19.3.1`), TypeScript (`~6.0`), Vite 8, Tailwind CSS v4, Lucide React, ESLint |
| **Backend** | Python 3.12, FastAPI (`0.162.0`), Uvicorn (`0.54.0`), Pydantic (`HttpUrl`), `python-dotenv` |
| **Data & Migrations** | PostgreSQL 16, SQLAlchemy 2.0 (`asyncio`, `NullPool`), Psycopg 3 (`3.3.6`), Alembic |
| **Containerization & Proxy** | Docker, Docker Compose, Nginx (`nginx:alpine`) |
| **Testing** | `pytest` (`9.2.0`), FastAPI `TestClient`, `httpx`, `unittest.mock` (`AsyncMock`) |
| **CI/CD & Cloud** | GitHub Actions, GitHub Container Registry (GHCR), Azure Container Apps (backend), Azure Static Web Apps (frontend) |

---

## Project Structure

```text
Shawty/
├── .github/workflows/
│   ├── ci.yml                                              # Backend tests, frontend lint/build, Docker & GHCR publish
│   └── azure-static-web-apps-delightful-sand-030d4c000.yml # Azure Static Web Apps deploy
├── client/                                                 # React + TypeScript frontend
│   ├── src/
│   │   ├── components/                                     # Navbar, Hero, UrlShortenerForm, FeatureCard, Footer
│   │   ├── services/api.ts                                 # URL normalization, validation, and API client
│   │   ├── types/url.ts                                    # Request/response/error TypeScript interfaces
│   │   └── App.tsx
│   ├── Dockerfile                                          # Multi-stage Node 20 build -> Nginx Alpine
│   ├── nginx.conf                                          # SPA routing + reverse proxy for /api/ & /{short_code}
│   └── vite.config.ts                                      # Dev proxy for /api and 6-char short codes
├── server/                                                 # FastAPI backend
│   ├── app/
│   │   ├── main.py                                         # FastAPI routes, CORS, retry & error handling
│   │   ├── database.py                                     # Async engine, session factory, Base, get_db_session
│   │   ├── models.py                                       # SQLAlchemy URL model & CHECK constraint
│   │   └── short_code.py                                   # Cryptographic 6-char alphanumeric generator
│   ├── migrations/                                         # Alembic environment & schema migrations
│   │   └── versions/55109ab07760_create_urls_table.py
│   ├── tests/
│   │   ├── test_api.py                                     # API integration & DB failure tests
│   │   ├── test_short_code.py                              # Short code format & length unit tests
│   │   ├── test_url_validation.py                          # Pydantic HttpUrl validation unit tests
│   │   └── collision_check.py                              # Controlled collision-retry verification script
│   ├── alembic.ini
│   ├── Dockerfile                                          # Python 3.12 slim + Alembic migrate on startup
│   ├── requirements.txt
│   └── requirements-dev.txt
├── docs/
│   └── v1_testing.md                                       # V1 unit, integration, and manual testing report
├── docker-compose.yml                                      # PostgreSQL + FastAPI backend + Nginx frontend
└── .env                                                    # Local DATABASE_URL configuration (not for production secrets)
```

---

## Database Schema

Managed by Alembic (`server/migrations/versions/55109ab07760_create_urls_table.py`):

**Table: `urls`**

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `short_code` | `VARCHAR(6)` | `PRIMARY KEY`, `CHECK (short_code ~ '^[A-Za-z0-9]{6}$')` | 6-character alphanumeric short identifier |
| `original_url` | `TEXT` | `NOT NULL` | Target URL validated and normalized by Pydantic |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` | Creation timestamp with timezone |

---

## API Reference

| Method | Endpoint | Description | Success Response | Error Responses |
| --- | --- | --- | --- | --- |
| `GET` | `/` | Service status check | `200` `{"message": "Shawty running fine"}` | — |
| `GET` | `/healthcheck` | Health check endpoint | `200` `{"message": "Health is fine!"}` | — |
| `POST` | `/api/v1/urls` | Create a shortened URL | `201` `{"original_url": "...", "short_code": "..."}` | `422` Invalid URL, `503` DB unavailable |
| `GET` | `/{short_code}` | Redirect to original URL | `302` Redirect (`Location` header) | `404` Not found, `503` DB unavailable |

### Example Request

```bash
curl -X POST http://localhost:8000/api/v1/urls \
  -H "Content-Type: application/json" \
  -d '{"original_url": "https://example.com"}'
```

Response (`201 Created`):

```json
{
  "original_url": "https://example.com/",
  "short_code": "aB3xYz"
}
```

---

## Getting Started

### Option 1: Docker Compose (Recommended)

Copy `.env.example` to `.env` in the repository root and set your PostgreSQL credentials, then run PostgreSQL 16, FastAPI (with automatic Alembic migrations), and the Nginx-served React frontend in one command:

```bash
cp .env.example .env
docker compose up --build
```

Services will be available at:
- **Frontend**: `http://localhost:3000`
- **Backend API & Swagger Docs**: `http://localhost:8000` / `http://localhost:8000/docs`
- **PostgreSQL**: `localhost:5432`

> **Note:** `docker-compose.yml` reads `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, and `DOCKER_DATABASE_URL` from `.env` (falling back to local development defaults when unset).

---

### Option 2: Local Development (Without Docker)

#### Prerequisites
- Python 3.12+
- Node.js 20+
- Running PostgreSQL 16 instance

#### 1. Backend Setup

```bash
cd server
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
```

Configure `DATABASE_URL` in the repository root `.env` file (or export it in your shell):

```env
DATABASE_URL=postgresql://<db_user>:<db_password>@localhost:5432/<db_name>
```

Run database migrations and start the FastAPI server:

```bash
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

#### 2. Frontend Setup

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

The Vite dev server starts at `http://localhost:5173` and proxies `/api` and 6-character short-code paths to `http://localhost:8000` (or the target set in `VITE_API_BASE_URL`).

---

## Environment Variables

| Scope | Variable | Description | Example |
| --- | --- | --- | --- |
| **Backend** | `DATABASE_URL` | PostgreSQL connection URI (automatically converted to `postgresql+psycopg://` for async SQLAlchemy) | `postgresql://<db_user>:<db_password>@localhost:5432/<db_name>` |
| **Frontend** | `VITE_API_BASE_URL` | Base URL for backend API requests and generated short links (falls back to same-origin `/api/v1/urls` proxy if unset) | `http://localhost:8000` |

---

## Testing & Verification

### Backend Tests

Ensure PostgreSQL is running and `DATABASE_URL` is configured, then run from `server/`:

```bash
cd server
pytest -v
```

Automated coverage includes:
- `tests/test_short_code.py` — 6-character length and alphanumeric format checks.
- `tests/test_url_validation.py` — Pydantic `HttpUrl` acceptance and `ValidationError` rejection.
- `tests/test_api.py` — `POST /api/v1/urls` (`201`, `422`), `GET /{short_code}` (`302`, `404`), and mocked `OperationalError` failure handling (`503`).

See [docs/v1_testing.md](docs/v1_testing.md) for the full V1 test report (unit, API integration, collision retry, persistence, and DB failure experiments).

### Frontend Checks

Run from `client/`:

```bash
cd client
npm run lint
npm run build
```

---

## CI/CD Pipelines

- **Shawty CI Pipeline (`.github/workflows/ci.yml`)**:
  - Runs on pushes and pull requests to `main`.
  - **`backend-tests`**: Spins up a `postgres:16-alpine` service, applies `alembic upgrade head`, and runs `pytest tests`.
  - **`frontend-checks`**: Runs `npm run lint` and `npm run build` (`tsc -b && vite build`).
  - **`docker-build`**: Verifies `docker compose build` after checks pass, and on pushes to `main` builds and publishes `ghcr.io/praveen1116/shawty-backend` (`latest` and commit SHA tags).
- **Azure Static Web Apps (`.github/workflows/azure-static-web-apps-delightful-sand-030d4c000.yml`)**:
  - Builds and deploys `/client` (`dist`) to Azure Static Web Apps on pushes and pull requests to `main`, configured via `client/.env.production` to communicate with the Azure Container Apps backend.

---

## Current Scope & Notes

- Core URL shortening, persistence, collision retry, redirection, and failure handling are implemented and tested.
- Click analytics (referenced on the UI feature card) and user accounts/custom aliases are not yet implemented in the backend.
