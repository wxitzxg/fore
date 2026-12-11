---
"fore": minor
---

Add `fence-wright` and `fence-walker`, and wire the architecture baseline into the design and build skills. `fence-wright` scans a Maven repo and writes or refreshes `docs/architecture/baseline.md`; `fence-walker` records settled positioning decisions in its curated zone. `grilling`, `grill-with-docs`, `mr-gate`, `implement`, and `implement-spec` now read the baseline through `docs/agents/architecture.md`, and `setup` migrates the old layout into `docs/architecture/`.