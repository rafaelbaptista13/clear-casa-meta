# ClearCasa Meta

This folder contains optional documentation for the ClearCasa project.

## Architecture (high level)

```
                (Next.js, Tailwind)
          ┌──────────────────────────┐
          │  frontend/              │
          │  - Dashboard           │
          │  - Listing details     │
          └───────────┬────────────┘
                      │ HTTP
                      ▼
                (FastAPI REST API)
          ┌──────────────────────────┐
          │  backend/ (private)     │
          │  - /master-listings      │
          │  - /listings             │
          │  - CORS for local dev    │
          │                          │
          │  Internals (future):      │
          │  - connectors/ingestion    │
          │  - pipeline/deduplicate.py │
          │  - models/db_models.py     │
          │  - OpenAI embeddings stub  │
          └───────────┬────────────┘
                      │
                      ▼
                (SQLAlchemy models)
          ┌──────────────────────────┐
          │ Database (placeholder)    │
          └──────────────────────────┘
```

## Setup

Manual setup:
- Clone `frontend/` (public) to your local machine.
- Clone `backend/` (private, requires access) to your local machine.
- Follow each repository README for install and run instructions.

## Development flow (MVP)

1. Start the backend: `uvicorn main:app --reload --port 8000`
2. Start the frontend: `npm run dev`
3. The MVP pages use dummy data for rapid iteration, but the structure is ready to switch to real calls to:
   - `GET /master-listings`
   - `GET /listings`

