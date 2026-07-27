# Company Deep Research System

Search-driven, on-demand, full-history business analysis of US public companies —
built entirely on **free** data sources.

> One company at a time. Depth over breadth. The machine assembles; you judge.

See [`docs/PRD_Company_Deep_Research_System.md`](docs/PRD_Company_Deep_Research_System.md)
for the full product spec.

## Scope: totally free, EDGAR-era only

This build is deliberately constrained to sources that cost nothing:

| Concern | Decision |
|---|---|
| Data floor | **~1993 (EDGAR start).** Pre-1993 data is dropped — it only exists in paid vendors / manual archives. |
| Structured data (2009+) | SEC XBRL `companyfacts` API — free, machine-readable. |
| Older filings (1993–2009) | EDGAR documents, parsed. Deterministic table parsing first; **local LLM (Ollama)** as fallback — $0. |
| Prices | **Stooq** (free), not Tiingo. |
| Dropped features | FR-09 (Archive Upload) and FR-10 (Commercial Vendor) — both only reached pre-1993. |
| Horizon options | `10 / 20 / 30 / Max` (Max = company's earliest EDGAR filing). No 40-year option. |

Everything else in the PRD stays. All software is free/open-source.

## Stack

- **Backend:** Python 3.12 · FastAPI · SQLAlchemy
- **Database:** SQLite in development (zero setup) → PostgreSQL 16 in production. The data
  layer is swappable, so features don't care which one is running.
- **Frontend:** Next.js (added in a later feature)
- **LLM (later, local):** Ollama — for pre-2009 document extraction only

## Status

Building feature by feature, per the PRD's release phases.

| Feature | Status |
|---|---|
| FR-01 Company Search | 🚧 in progress |

## Getting started (backend)

Requires **Python 3.12+**. From the `backend/` directory:

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# Git Bash / macOS:    source .venv/bin/activate
pip install -e .

# 1. Sync the SEC company universe into the local index (one-time / weekly)
python -m app.scripts.sync_index

# 2. Run the API
uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000/docs for the interactive API, or try:

```bash
curl "http://127.0.0.1:8000/api/search?q=apple"
```

## SEC compliance

Per SEC fair-access rules, every request declares a real `User-Agent`
(name + email) and the client caps itself at 8 requests/second with backoff.
Set your contact in `backend/.env` (see `.env.example`) before syncing.
