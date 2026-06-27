# Home Inventory System — Brainstorming Notes

## Core idea

Build a **low-friction home inventory capture system** for cleaning, organizing, and moving belongings into storage without requiring perfect cataloging upfront.

The important product insight: the system should optimize for **capture speed first**, then retrieval/search later. During cleaning, the user should not be forced into a heavy HomeBox-style form or barcode workflow.

## User context captured from prior notes

- The system is for personal home/room organization and storage movement.
- It needs to work during messy, real-world cleanup sessions where the user may be moving fast.
- Items can be captured individually or as **item groups**: e.g. “HDMI adapter pouch”, “electronics bin”, “books and papers”, “cosmetics bag”.
- Known location model should support multiple homes/offices/buildings while allowing free-form container labels inside each location.
- Containers should be clear, stackable, and not too large for heavy items.

## Container sizing notes from prior shopping guidance

Use **3 bin sizes**, not many sizes:

- **Small: 6–12 L**
  - Good for cosmetics, cables, chargers, small electronics, medicine/toiletries, little toy/random junk.
  - Suggested count: 3–4.
- **Medium: 25–40 L**
  - Good for books, electronics, bags, paperwork, toys, kitchen/food overflow.
  - Main workhorse size.
  - Suggested count: 3–4.
- **Large: 55–70 L**
  - Good for bulky light stuff: clothes, bedding, bags, large toys, seasonal items.
  - Suggested count: 1–2.

Avoid putting books or heavy electronics in huge bins; they become too heavy to move.

## Capture workflow

1. Start a capture session.
2. Set defaults:
   - origin room
   - destination location
   - default container label
3. Add an item/group quickly:
   - photos
   - optional title
   - optional voice-note transcript or typed note
   - status: keep / donate / trash / unsure
   - importance: high / medium / low
4. The system generates searchable metadata.
5. Later, search natural language or exact terms and get location-first results.

## Product principles

- **Fast capture beats perfect structure.**
- **Photo + note beats manual form fields.**
- **Location-first search** matters more than fancy item taxonomy.
- **Groups are allowed** because item-by-item cataloging is too slow.
- **No barcode/QR requirement** for MVP.
- **No cloud dependency** for core use.
- AI should be swappable: deterministic local stubs now, Hermes/vision/STT/LLM later.

## Future AI ideas

- Use vision/OCR to caption item photos.
- Use speech-to-text for voice notes during cleanup.
- Extract tags, aliases, categories, and search text automatically.
- Add embeddings/vector search so queries like “thing to connect laptop to TV” can find “HDMI adapter pouch”.
- Use Hermes hourly processor for pending Quick Captures.

## Operational notes

- Existing prototype path during original build: `inventory-capture-app`.
- Existing stack: FastAPI + SQLite + static web UI + CLI.
- Existing surfaces:
  - mobile-first web UI
  - API endpoints under `/api/*`
  - CLI for session/add/search/stats
  - Quick Capture queue for unstructured drops

## Known prototype limits

- Browser voice recording is not implemented yet; transcript textarea is the placeholder.
- Image captions/OCR use placeholder behavior until real vision/OCR is added.
- Semantic search is represented by deterministic stubs, not Qdrant/real embeddings yet.
- Production hardening, authentication, backup UI, and migrations are not in MVP scope.
