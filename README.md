# Photo + Voice Inventory Capture App

A lightweight, self-hosted inventory capture prototype for quickly recording item groups while cleaning/moving belongings to storage. It uses FastAPI, SQLite, local filesystem uploads, and deterministic local AI/search stubs. No cloud calls, no barcode requirement, and no high-friction HomeBox-style forms.

## Features

- Mobile-first web UI at `/`.
- Capture sessions with origin room, default location, and default container.
- Fast item/group capture with optional title, note/voice transcript text, and multiple images.
- Quick Capture tab for unstructured mobile photo/context drops that become a Hermes processing queue.
- Validated location identifiers for known homes/offices/buildings, with free-form container labels inside each location.
- SQLite source of truth; images stored under `data/uploads/`.
- Deterministic metadata extractor boundary for title/tags/aliases/search text.
- Exact, keyword, fuzzy-ish, alias/use-case, and location-first search.
- API endpoints under `/api/*`.

## Setup

```bash
cd inventory-capture-app
python3 -m venv .venv
. .venv/bin/activate
pip install -e '.[dev]'
```

## Run

```bash
uvicorn inventory_app.main:app --reload
```

Open http://127.0.0.1:8000/ on a phone or desktop browser.

## Test

```bash
pytest -q
```

## Sample data

```bash
python scripts/create_sample_data.py
```

This creates `data/inventory.sqlite3` and placeholder upload files under `data/uploads/`.

## API quick reference

- `GET /api/health`
- `POST /api/sessions`
- `GET /api/sessions/active`
- `POST /api/items` multipart form (`images`, `title`, `note`, `container`, `location`, `status`, `importance`)
- `GET /api/items`
- `GET /api/items/{id}`
- `PATCH /api/items/{id}`
- `GET /api/search?q=...&container=...&location=...&status=...`
- `GET /api/locations`
- `POST /api/quick-captures` multipart form (`photos`, `capture_type`, `location_id`, `container_label`, `context`)
- `GET /api/quick-captures?status=pending`
- `GET /api/quick-captures/{id}`
- `PATCH /api/quick-captures/{id}`
- `GET /api/stats`
- `GET /uploads/{filename}`

See `docs/api-cli.md` for curl examples and CLI commands.

## CLI quick reference

```bash
python -m inventory_app.cli session --origin-room Bedroom --location 'Basement shelf A' --container B03
python -m inventory_app.cli add --title 'HDMI adapter pouch' --note 'Cables for connecting laptop to TV' --container B03 --image /path/to/photo.jpg
python -m inventory_app.cli search 'connect laptop to TV'
python -m inventory_app.cli locations
python -m inventory_app.cli quick list --status pending
python -m inventory_app.cli quick done QC-000001 --note 'Created ITEM-000123'
python -m inventory_app.cli stats
```

After `pip install -e .`, the `inventory` console command is also available.

## AI/search swap points

- `inventory_app.ai.MetadataExtractor` is the boundary for future Hermes/vision/STT/LLM metadata.
- `inventory_app.search.HashEmbeddingAdapter` is a deterministic local embedding stub that can be replaced with real embeddings and a vector store later.
