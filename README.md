# FOXD Tool Inventory

Tracks plant and equipment across project sites — what tools exist, which
project each is allocated to, and a full history of every move.

Django 5 + DRF backend, React + Vite frontend, Microsoft Entra ID for auth.

## ⚠️ Read this before relying on it

This is a **working prototype, not a running system.** It builds, its checks
pass and its migrations apply — but as it stands:

| | |
|---|---|
| **Never deployed** | There is no Dockerfile, no `netlify.toml`, no Procfile — no deploy configuration of any kind. Every URL in `.env.example` points at `localhost`. It has only ever run on a developer machine. |
| **SQLite on local disk** | `backend/config/settings.py` uses `BASE_DIR / 'db.sqlite3'`. On any container host that file is wiped on every restart or deploy. Fine for development; **it would silently lose your tool register in production.** |
| **No tests** | `manage.py test` runs zero tests. Nothing verifies the allocation logic, which is the part that matters most. |

If the tool inventory is business-critical, those are the three things
between here and something you can depend on. See **Making this real** below.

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

## Making this real

Roughly in order of how much they matter:

1. **Move off file-based SQLite.** Postgres, with the connection from an
   environment variable — the pattern `mckjesse/CRM-backend` already uses.
   Until this changes, deploying it anywhere loses data.
2. **Write tests for the allocation path.** Moving a tool between projects
   and having `AllocationHistory` record it correctly is the core promise;
   nothing currently checks it.
3. **Add a deployment.** The CRM backend's `Dockerfile` + `entrypoint.sh` are
   a close template — same stack, same host.
4. **Point the Entra redirect URI** at the deployed origin rather than
   `localhost:5173`.

## `legacy/tool-inventory.html`

A 1,179-line single-file version of this app, `localStorage`-backed, from
before the rebuild (`fc2f4c1` → `3dfd9f4`). Kept deliberately: it is
self-contained and actually runs by opening it, so if anyone has been using
the tool inventory at all, it is probably this. Its data lives in one
browser and is not backed up.

It is not maintained. Treat it as the thing to migrate *off*, and check
whether anyone has data in it before assuming otherwise.

## History

Extracted August 2026 from `mckjesse/Claude`, where this was one branch
(`claude/tool-inventory-app-7qfn6`) among fourteen unrelated applications.
Full history came across, so the commits above resolve. Two other attempts at
this same app remain archived there — see that repo's `REPO-MAP.md`.
