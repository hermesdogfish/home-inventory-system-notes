# Photo + Voice Inventory Capture App Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Build a self-hosted, low-friction photo+voice inventory capture prototype aligned with `docs/spec.md`.

**Architecture:** Python FastAPI backend with SQLite source of truth, local filesystem image storage, deterministic AI/embedding stubs, and a mobile-first static web UI. The app is intentionally thin and capture-first; semantic search is represented by a swappable adapter boundary and hybrid keyword/alias ranking in the MVP.

**Tech Stack:** Python 3.11, FastAPI, SQLite, pytest, vanilla HTML/CSS/JS.

---

## Task 1: Project skeleton and dependencies

**Objective:** Create a runnable Python project with app package, tests, and dependency metadata.

**Files:**
- Create: `pyproject.toml`
- Create: `inventory_app/__init__.py`
- Create: `tests/__init__.py`
- Create: `.gitignore`

**Steps:**
1. Define dependencies: `fastapi`, `uvicorn`, `python-multipart`, `pydantic`.
2. Define dev dependency: `pytest`, `httpx`.
3. Add package skeleton.
4. Verify import works with `python -c "import inventory_app"`.

## Task 2: SQLite database and models

**Objective:** Implement schema creation and repository helpers for sessions, items, and images.

**Files:**
- Create: `inventory_app/database.py`
- Create: `inventory_app/models.py`
- Test: `tests/test_database.py`

**Steps:**
1. Write failing tests for schema initialization and creating/fetching item records.
2. Implement SQLite connection, migrations, and row mapping.
3. Verify tests pass.

## Task 3: Metadata extraction and search document generation

**Objective:** Implement deterministic AI-boundary stubs that extract title/tags/aliases/search text from user inputs.

**Files:**
- Create: `inventory_app/ai.py`
- Test: `tests/test_ai.py`

**Steps:**
1. Write failing tests for alias generation such as HDMI -> “connect laptop to TV”.
2. Implement `MetadataExtractor` and deterministic local extractor.
3. Verify tests pass.

## Task 4: Search service

**Objective:** Implement hybrid-stub search combining keyword/token matches, aliases, location/container scoring, and filters.

**Files:**
- Create: `inventory_app/search.py`
- Test: `tests/test_search.py`

**Steps:**
1. Write failing tests for exact search, alias/use-case search, and metadata filters.
2. Implement search ranking and explanation strings.
3. Verify tests pass.

## Task 5: FastAPI backend

**Objective:** Implement API endpoints for health, sessions, item creation/listing/update, uploads, and search.

**Files:**
- Create: `inventory_app/main.py`
- Test: `tests/test_api.py`

**Steps:**
1. Write failing API tests using `TestClient` and a temp data directory.
2. Implement app factory, routes, multipart uploads, static uploads serving.
3. Verify tests pass.

## Task 6: Mobile-first UI

**Objective:** Implement a simple capture/search web UI served by FastAPI.

**Files:**
- Create: `inventory_app/static/index.html`
- Create: `inventory_app/static/app.js`
- Create: `inventory_app/static/styles.css`
- Modify: `inventory_app/main.py`

**Steps:**
1. Add static serving route for `/`.
2. Build capture session panel, add-item form, recent items, and search results.
3. Verify the app can be manually loaded and API calls are wired.

## Task 7: README, sample data, and final verification

**Objective:** Document setup/usage, provide a sample data helper, run all tests, and perform spec alignment review.

**Files:**
- Create: `README.md`
- Create: `scripts/create_sample_data.py`
- Create: `docs/spec-alignment.md`

**Steps:**
1. Document install/run/test commands.
2. Add sample data script using the app services.
3. Run full test suite.
4. Fill spec alignment checklist with implemented and future-hook notes.
