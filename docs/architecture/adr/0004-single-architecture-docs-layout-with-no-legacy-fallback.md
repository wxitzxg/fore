# Move all architecture documents under `docs/architecture/`, with no legacy fallback

Architecture documents used to live in several places: a root `GLOSSARY.md` or `CONTEXT.md`, `docs/adr/`, `.agents/adr/`, and per-context `src/<context>/docs/adr/`. Each consumer picked a path, and some fell back to an older one when the new path was missing. Two copies of the same content drift, and a stack of fallbacks makes the read order differ from skill to skill.

## Decision

- `docs/architecture/` is the only place architecture documents are written. Single-context layout: `baseline.md`, `glossary.md`, and `adr/`. Multi-context layout: `glossary-map.md` plus `docs/architecture/<context>/` for each context's glossary and ADRs, while system-wide decisions stay in `docs/architecture/adr/`.
- Migration is mandatory and unconditional. `/setup` moves every legacy file with `git mv`, merges duplicates into the destination, and rewrites every pointer in `docs/agents/domain.md` and the repo's agent instruction file. It leaves no legacy copy and offers no keep-legacy option. `SCOPE.md` and non-architecture documents are not moved.
- No consumer reads a legacy path. This covers `GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`, `src/*/docs/adr/`, and the per-context `src/*/GLOSSARY.md` and `src/*/CONTEXT.md`.
- When legacy documents exist and `docs/architecture/` does not, `fence-wright` refuses and points at `/setup`. It does not migrate a layout itself. A fresh repo gets the layout from `fence-wright`.

## Alternatives considered

- **Keep a compatibility fallback**: consumers try `docs/architecture/` and then the old paths. Rejected because the fallback is what let two copies drift. The missing path stays a valid answer, so nothing forces a migration.
- **Migrate lazily**, one document at a time as a skill touches it. Rejected because the layout stays mixed indefinitely and every consumer still needs the fallback.
- **Symlink or copy** the old paths to the new ones. Rejected because some installers drop symlinks, and copies recreate the drift this decision removes.
- **Move the files but keep the old pointers.** Rejected because pointers are what consumers follow, and a stale pointer is a silent base for a wrong conclusion.

## Trade-off

Existing repos must run `/setup` once, and any consumer that still points at an old path breaks loudly until that migration is done. A document outside the new layout is treated as absent rather than stale, so a gate can fail for a repo that used to pass. In return there is exactly one write location and one read order, so a document cannot exist in two places with two versions.