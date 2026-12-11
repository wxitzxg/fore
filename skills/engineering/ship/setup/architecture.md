# Architecture Docs

How every skill consumes this repo's architecture documentation. This file is the single source of truth for the layout, the read order, the gate, and the maintenance rules.

## Layout

```
docs/architecture/
├── baseline.md        # module boundaries, responsibilities, dependencies, entry points, red lines
├── glossary.md        # the project's domain language
└── adr/               # architecture decisions, numbered
    ├── 0001-...
    └── 0002-...
```

`baseline.md` is the architecture baseline. `fence-wright` owns it and its schema; the schema every consumer parses against is [baseline-format.md](./baseline-format.md). Do not create `baseline.md` by hand.

In a multi-context repo, `docs/architecture/glossary-map.md` points at one glossary per context. Each context keeps its glossary and its ADRs under `docs/architecture/<context>/`, while system-wide decisions stay in `docs/architecture/adr/`.

## Read order

1. `docs/architecture/baseline.md`: the curated zone first, then the derived zone.
2. `docs/architecture/glossary.md`, or the glossary the map names.
3. The ADRs under `docs/architecture/adr/` that touch the area you are working in.
4. The project conventions: `CONVENTIONS.md`, `CODING_STANDARDS.md`, or `CONTRIBUTING.md`.

Read curated before derived because curated states what the module is meant to be: responsibility, non-responsibility, allowed and forbidden dependencies, seam contract, and red lines. Read derived second because it states the machine-scanned current shape: modules, dependency edges, and entry points. When a module has no curated entry, its conclusions are labelled `inferred`.

## Hard gate

The skills that depend on the baseline refuse to run when `docs/architecture/baseline.md` is missing: `grill-with-docs`, `mr-gate`, `implement`, and `implement-spec`. On refusal, point the user at `/setup` when legacy documents exist, or at `/fence-wright` on a fresh repo.

Bare `grilling` is exempt for a planning or decision session with no module boundary. It requires the baseline as soon as the session declares one.

No consumer falls back to `GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, or `docs/decisions/`. `/setup` migrates the legacy layout into `docs/architecture/` and keeps no copy.

## Maintenance

Only a settled human decision writes a curated entry. An agent may propose a draft or record a decision the user has already made, but no scan, diff, or inference writes the curated zone on its own.

`fence-wright` owns the derived zone: it refreshes that zone mechanically and reports drift. No consumer edits the derived zone by hand.

`fence-wright` writes `baseline.md`; `domain-modeling` writes the glossary and the ADRs; `fence-walker` writes a curated entry only when a design decision has settled in conversation, and writes nothing otherwise. No consumer updates either file silently, and no merge request updates the baseline automatically.
