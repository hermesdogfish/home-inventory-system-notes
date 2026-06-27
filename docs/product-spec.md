# Photo + Voice Inventory Capture App Specification

## Product Goal

Build a low-friction, self-hosted inventory capture app for cleaning a room and moving belongings to basement/storage. The app optimizes for fast bulk capture: each item or item-group can have one or more images, optional voice-note/transcript text, a container/location, AI-friendly metadata, and strong search.

## Non-Goals

- No barcode/QR requirement per item.
- No heavy HomeBox-style inventory workflows.
- No manual field-heavy forms as the primary capture mode.
- No cloud dependency required for the core app.
- No native mobile app in the prototype; use a mobile-friendly web/PWA interface.

## Primary User Workflow

1. User starts a capture session with defaults:
   - origin room, e.g. `Bedroom`
   - destination location, e.g. `Basement shelf A`
   - optional default container, e.g. `B03`
2. User creates an item/group quickly:
   - upload or capture one or more images
   - optionally add a voice-note transcript or typed note
   - optionally override container/location
3. App stores the record locally.
4. App generates a search document from title, note, image captions, aliases, tags, container, and location.
5. User searches later using natural language or exact terms.
6. Search results answer location-first:
   - item title
   - container/location
   - why it matched
   - photos
   - confidence score

## Capture Requirements

- Capture an item/group with minimal required fields.
- Required fields for saving:
  - at least one image OR text/voice note OR title
- Support multiple images per item.
- Support fast session defaults inherited by new items.
- Support item/group granularity instead of forcing every tiny object to be separate.
- Support editing AI-generated or manually entered metadata later.

## Search Requirements

The app must support hybrid search:

1. Exact/keyword search over:
   - title
   - description
   - note/transcript
   - tags
   - aliases
   - image captions/OCR placeholders
   - container and location
2. Semantic-ready search documents:
   - generate and persist a rich `search_text` field for each item
   - provide an embedding adapter interface; prototype may use deterministic local hash embeddings as a stub, with clear swap point for real embeddings/Qdrant
3. Metadata filters:
   - status
   - container
   - location
   - importance
4. Location-first result formatting.

## Data Model

### Items

- `id`: stable generated ID, e.g. `ITEM-000001`
- `title`: short item/group name
- `description`: longer description
- `note`: typed or voice transcript text
- `category`: free text category
- `tags`: JSON list
- `aliases`: JSON list, including use-case aliases
- `container`: e.g. `B03`
- `location`: e.g. `Basement shelf A`
- `origin_room`: e.g. `Bedroom`
- `status`: `keep`, `donate`, `trash`, `unsure`
- `importance`: `high`, `medium`, `low`
- `search_text`: generated text blob
- `created_at`, `updated_at`

### Images

- `id`
- `item_id`
- `file_path`
- `caption`: user/AI caption placeholder
- `ocr_text`: OCR placeholder
- `created_at`

### Sessions

- `id`
- `name`
- `origin_room`
- `default_location`
- `default_container`
- `created_at`
- `active`

## AI Pipeline Requirements

Prototype must include an explicit AI pipeline boundary even if local stubs are used:

- `MetadataExtractor` interface:
  - input: title, note/transcript, image captions/OCR, location/container context
  - output: title, description, category, tags, aliases, search_text
- Initial implementation may be deterministic/rule-based to stay local and testable.
- Future implementation can call Hermes/vision/STT/LLM.

## API Requirements

- `GET /api/health`
- `POST /api/sessions`
- `GET /api/sessions/active`
- `POST /api/items` multipart form with images and fields
- `GET /api/items/{id}`
- `PATCH /api/items/{id}`
- `GET /api/items`
- `GET /api/search?q=...&container=...&location=...&status=...`
- `GET /uploads/{filename}` for local image serving

## UI Requirements

Mobile-first web UI:

- Capture session panel
- Add item form:
  - images input
  - title optional
  - note/transcript text area
  - container/location fields defaulted from active session
  - status/importance fields
  - save button
- Search panel:
  - natural-language search box
  - filters optional
  - result cards with title, location, why matched, score, images
- Item list/recent items

## Storage Requirements

- Use SQLite as source of truth.
- Store images on local filesystem under `data/uploads/`.
- Keep app runnable locally with one command after dependency install.
- Include backup-friendly layout under one project directory.

## Quality Requirements

- Tests for database creation, item creation, search document generation, search ranking, and API basics.
- Clear README with setup and run commands.
- Spec alignment checklist before declaring complete.

## Phased Implementation

### Phase 1: Local core

- SQLite schema
- repository/service layer
- deterministic metadata/search text generator
- keyword/hybrid-stub search
- tests

### Phase 2: API

- FastAPI app
- item/session/search endpoints
- local file upload serving
- tests

### Phase 3: Mobile web UI

- single-page HTML/CSS/JS UI
- capture session
- add item with multi-image upload
- search and result cards

### Phase 4: Alignment polish

- README
- sample data script
- spec alignment review
- full test pass

## Definition of Done

The app is done when:

- User can run the server locally.
- User can create a session with defaults.
- User can add an item/group with multiple images and optional note.
- App generates searchable metadata and search text.
- User can search exact terms and fuzzy/use-case-ish terms from generated aliases/search text.
- Results show item location/container and images.
- Tests pass.
- README documents usage and next-step hooks for real AI embeddings/Hermes integration.
