# FOXD Tool Inventory

Tracks plant and equipment across project sites — what tools exist, which
project each is allocated to, and a full history of every move.

Django 5 + DRF backend, React + Vite frontend, Microsoft Entra ID for auth.

## What this repo does and does not contain

Verified against the code on 21 Aug 2026:

- `manage.py check` — clean. `makemigrations --check` — no drift. `migrate`
  applies cleanly. `npm ci && npm run build` — succeeds, 185 modules.
- **`manage.py test` runs zero tests.** There is no test suite, so CI here can
  only tell you the backend starts and the frontend compiles.
- `backend/config/settings.py` sets the database to
  `BASE_DIR / 'db.sqlite3'`, and both `.env.example` files carry `localhost`
  values as their defaults.
- **No deployment configuration lives in this repo** — no Dockerfile, no
  `netlify.toml`, no Procfile. That says nothing about whether the app is
  deployed: hosting config commonly lives in the host's own dashboard rather
  than the repository, as it does for `mckjesse/CRM-backend`. Check the host
  for the real answer; do not infer it from this repo.

## What it does

**Data model** (`backend/inventory/models.py`)

- `Project` — a site tools can be allocated to.
- `Tool` — name, type, and the project it is currently on.
- `AllocationHistory` — an append-only audit trail: which tool, what action,
  `from_location` → `to_location`, who did it, when. This is the reason to
  build on this version rather than either earlier attempt; neither of them
  recorded tool movement at all.

**API** — `getTools`, `createTool`, `deleteTool`, `allocateTool`,
`bulkImportTools`, `getProjects`, `createProject`, `deleteProject`,
`getDashboard`, `getHistory`, `getMe`.

**Frontend** — Dashboard, Projects, Tool Registry (including CSV bulk import
with duplicate detection) and Allocations.

**Auth** — `backend/inventory/auth_backend.py` validates Entra ID bearer
tokens against Microsoft's JWKS endpoint, checking audience and issuer, and
maps the token to a Django user. The frontend uses MSAL. This matches the
Microsoft 365 tenant already in use, so there is no separate login to run.

## Running it locally

Backend:

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # set DJANGO_SECRET_KEY, ENTRA_* values
python manage.py migrate
python manage.py runserver
```

Frontend, in a second terminal:

```bash
cd frontend
npm install
cp .env.example .env          # set VITE_ENTRA_* values
npm run dev                   # http://localhost:5173, /api proxied to Django
```

Both `.env` files need real Entra ID client and tenant IDs from the Azure
portal, or sign-in will fail.

## `legacy/tool-inventory.html`

A 1,179-line single-file version of this app, `localStorage`-backed, from
before the rebuild (`fc2f4c1` → `3dfd9f4`). Kept rather than deleted so the
earlier implementation stays reachable; its data, if any, lives in whichever
browser it was used in. Not maintained.

## History

Extracted August 2026 from `mckjesse/Claude`, where this was one branch
(`claude/tool-inventory-app-7qfn6`) among fourteen unrelated applications.
Full history came across, so the commits above resolve. Two other attempts at
this same app remain archived there — see that repo's `REPO-MAP.md`.
