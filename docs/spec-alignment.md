# Spec Alignment Checklist

## Implemented

- Product goal: low-friction local inventory capture for moving belongings to storage.
- Non-goals respected: no barcode/QR requirement, no heavy inventory workflow, no cloud dependency, no native app requirement.
- Sessions: active session stores origin room, default location, and default container.
- Capture: item/group can be saved with at least one image, title, or note/transcript; supports multiple images; inherits session defaults; supports status and importance.
- Storage: SQLite source of truth; images served from and stored under `data/uploads/`.
- Data model: sessions, items, and images tables include required fields and generated `ITEM-000001` style IDs.
- AI boundary: `MetadataExtractor` protocol plus deterministic `LocalMetadataExtractor` for tags, aliases, category, description, and `search_text`.
- Search: exact/keyword search across title, note, description, tags, aliases, image captions via search text, container, and location; filters for container, location, status, and importance; location-first result shape includes container/location, why matched, score, and images.
- API: health, sessions, active session, create/list/get/patch items, search, uploads, and root UI route.
- UI: mobile-first capture session panel, add item form with multi-image upload and transcript textarea, search panel, result cards, and recent items.
- Quality: pytest coverage for database creation, item creation, metadata/search text generation, search ranking/filters, and API basics.
- Docs: README, sample data script, and this alignment checklist.

## Future hooks / known prototype limits

- Voice recording in browser is represented as a transcript textarea; actual audio capture/STT can be added behind the same `note`/transcript field and AI boundary.
- Image caption/OCR is a placeholder based on upload filename; real vision/OCR can populate image captions and re-run metadata extraction.
- Semantic search uses deterministic local token/hash stubs, not a vector database; `HashEmbeddingAdapter` marks the swap point for Qdrant/real embeddings.
- Authentication, backups UI, migrations framework, and production hardening are intentionally out of prototype scope.
