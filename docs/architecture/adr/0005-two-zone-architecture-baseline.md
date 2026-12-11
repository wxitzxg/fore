# Split the architecture baseline into a derived zone and a curated zone, and keep code conventions out

Consumers need two kinds of fact. One is what the repository is now: its modules, dependency edges, and entry points. The other is what the modules are meant to be: responsibility, non-responsibility, allowed and forbidden dependencies, seam contract, cross-repo ownership, and global red lines. A hand-written file for the first kind goes stale on the next commit. A machine scan for the second kind cannot state intent and would overwrite human decisions. Code conventions are a third subject: they apply to code inside a module, while the baseline answers boundary questions, not style questions.

## Decision

- `docs/architecture/baseline.md` holds two zones in one file, each wrapped in HTML comment markers that appear once on their own lines.
- The derived zone holds three tables: modules (module, directory, coordinates), module dependency edges (from, to, evidence), and external entry points (module, entry package, basis). `fence-wright` replaces the whole block on every scan, reports structural drift, and never touches the curated zone. The scan stays at module and package level.
- The curated zone holds one section per module with six fixed fields in this order (responsibility, not responsible for, allowed dependencies, forbidden dependencies, seam contract, cross-repo owner), then global red lines. People confirm it. `fence-wright` drafts entries for confirmation, and `fence-walker` records a decision that has settled in conversation. A rescan never overwrites it, and a derived module with no curated section is reported as missing, not blocking.
- Code-level conventions stay outside the baseline, in `CONVENTIONS.md`, `CODING_STANDARDS.md`, or `CONTRIBUTING.md`. The baseline records boundaries, not style. A module with no curated entry is labelled `inferred` by consumers rather than guessed.
- Consumers read the curated zone first, then the derived zone.

## Alternatives considered

- **One hand-maintained baseline.** Rejected because the structural facts rot and every reader gets a different freshness.
- **A fully generated baseline from code.** Rejected because a scan can report imports but cannot say what a module is for or what it must not do, so the boundary judgement is lost.
- **Separate files for the two zones**, `baseline.md` plus a generated `derived.md`. Rejected because consumers must read two files and keep their order, and the maintenance header and pointers would duplicate. One file with markers keeps one read order and one artifact to move and review.
- **Put code conventions in the baseline.** Rejected because conventions apply inside every module and are enforced by a different surface. Mixing them turns a boundary review into a style review and makes the baseline change whenever a lint rule changes.
- **Have the scan fill unknown curated fields.** Rejected because that fabricates intent and overwrites the only human-owned input.

## Trade-off

The schema is more complex than a free-form document, and it has two owners, so each skill must know which zone it may write. The curated zone can lag the derived zone, and a new module is usable before its curated entry exists; consumers must carry the `inferred` label instead of a confident boundary. In return, the machine facts stay current without a review, the human intent stays authoritative without a scan overwriting it, and the markers keep the two kinds of fact from colliding.