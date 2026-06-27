# Design Decisions

## Why not HomeBox-style full inventory forms?

Heavy inventory systems are too slow during a cleanup session. If the user has to fill out many fields per object, capture will fail. The MVP intentionally uses minimum viable records: photo/title/note plus location/container.

## Why item groups?

Real cleanup includes piles, bags, bins, and mixed boxes. Forcing atomic item records creates friction. Item-group records let the user capture “electronics pouch” or “cosmetics bag” now and refine later.

## Why local-first SQLite?

The system should work without cloud dependency, should be easy to back up as a project folder, and should not require infrastructure before the capture habit exists.

## Why location-first search results?

The practical question is usually: “Where is the thing?” Results should show container and location immediately, with photos and the reason it matched.

## Why explicit AI boundaries?

The prototype should be useful before AI is connected, but ready for upgrades. `MetadataExtractor` and search adapter boundaries allow later Hermes/vision/STT/LLM integration without rewriting the product model.

## Why Quick Capture?

Sometimes the fastest input is a dump: photos plus rough context. Quick Capture creates a queue that can be processed later by Hermes or by the user, keeping the cleaning flow uninterrupted.
