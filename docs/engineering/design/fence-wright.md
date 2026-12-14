## What it does

`fence-wright` scans a Maven multi-module repository and writes or refreshes `docs/architecture/baseline.md`, the boundary document every design and build skill reads. The baseline has two zones: the **derived** zone, which is the machine-scanned current shape (modules, dependency edges, entry points), and the **curated** zone, which is the human-confirmed intent (responsibility, non-responsibility, allowed and forbidden dependencies, seam contract, cross-repo owner, global red lines). The scan owns the first; people confirm the second.

It records the architecture that exists, never a target architecture. The scan reads build files, module directories, package declarations, cross-module imports, and module READMEs. It does not read method bodies, measure code style, or detect duplicate code. A rescan replaces only the derived zone and reports drift; a curated entry it cannot confirm is prompted for, not invented.

## When to reach for it

You invoke this by typing `/fence-wright`; the agent won't reach for it on its own.

Reach for it on a repo that has no `docs/architecture/baseline.md`, and again whenever module structure changes (a module added or removed, a dependency edge appearing or disappearing, an entry package moving). It is the scan that keeps the derived facts current; it is not the writer for a decision made in conversation.

| Situation | Reach for |
| --- | --- |
| A repo with no baseline, and design or build work about to start | `fence-wright`: scan, then confirm the curated entries |
| Module structure changed since the last scan | `fence-wright`: refresh the derived zone and read the drift report |
| A design session settled what a module is meant to be | [fence-walker](fence-walker.md), which writes the curated zone inline |
| Legacy architecture documents still sit at the old paths | [setup](../ship/setup.md), which migrates the layout first |
| A merge request needs review against an existing baseline | [mr-gate](../ship/mr-gate.md) |

## Prerequisites

Run [setup](../ship/setup.md) first: it writes `docs/agents/architecture.md` and `docs/agents/baseline-format.md`, the consumer contract and the schema every consumer parses against. Then run it from the repository root. It writes `docs/architecture/baseline.md`, and creates `docs/architecture/` on a fresh repo; it does not create `glossary.md` or `adr/`, which [domain-modeling](../discover/domain-modeling.md) creates lazily.

An unmigrated legacy layout blocks it. When root `GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`, or a per-context `src/*/GLOSSARY.md`, `src/*/CONTEXT.md`, or `src/*/docs/adr/` exists and `docs/architecture/` does not, it writes nothing and points at `/setup`.

This version scans Maven. A repo with no `pom.xml` still gets the layout and the three table headers, with no rows and a report saying no modules were found.

## Derived, curated, and drift

The two zones are the skill's leading idea, and the split is what keeps the file trustworthy.

| Zone | Holds | Who writes it |
| --- | --- | --- |
| Derived | Three tables: modules, module dependency edges, external entry points. Each entry point row is marked `inferred` | The scan, replacing the whole zone between its markers |
| Curated | One section per module with six fixed fields, then global red lines | People, through the scan's drafts and [fence-walker](fence-walker.md) decisions |

Drift compares the old derived zone with the new scan by structure only: module keys added or removed, `From`/`To` pairs added or removed, entry packages added or removed per module, and curated sections whose module no longer exists. An import count changing is not drift. A module with no curated section is a prompt to draft and confirm, never a reason to block the refresh.

On a first run the scan drafts each field from narrow evidence, shows one module's six drafts, and waits for the user's wording before writing the section. On a rescan, every existing curated section stays exactly as it was, though you can ask it to fill the missing entries in the same run.

## Common questions

**Why does it refuse instead of migrating my old documents?**

Migration is [setup](../ship/setup.md)'s job, because it is a one-way move that also rewrites pointers and leaves no legacy copy. If `fence-wright` migrated too, two skills would own the same irreversible layout change. Run `/setup`, then run `/fence-wright` again.

**Will a re-run overwrite curated entries I confirmed?**

No. A rescan replaces only the derived zone. The curated zone is human-owned, and a module the scan no longer sees is reported rather than deleted.

**Does a rescan give every module a fresh curated entry?**

No. A first run confirms every code module. A later run leaves existing sections untouched and only prompts for a derived module that has no section, so that prompt does not delay the refresh. If you ask to fill those entries now, it drafts and confirms them in the same run.

**Why Maven only?**

This version scans `pom.xml` for project coordinates, package roots, and cross-module imports. Gradle and pnpm workspaces are out of scope for now, so a repo without Maven modules gets the layout but no derived rows.

**Does it read class implementations?**

No. The scan stops at module and package level: build coordinates, package roots, cross-module imports, and the opening sentence of each module README. Method bodies, style, and duplicate-code detection are outside it.

## It's working if

- `docs/architecture/baseline.md` exists with the curated zone first, the derived zone second, and each of the four zone markers appearing once.
- The derived zone carries the three tables, and every entry point row says `inferred`.
- A rescan changes the derived zone and lists structural drift line by line, while the curated zone reads exactly as it did before.
- Every code module on a first run has a curated section with all six fields, plus a global red lines section or `none`.
- A new module with no curated section produces a prompt, the scan still completes, and it fills the entry in the same run only when you ask.
- An unmigrated legacy layout stops the run before any write, and the message names `/setup`.
- A repo with no `pom.xml` gets the layout and a report that says zero modules, not an error.

## Where it fits

`fence-wright` is a **run-once or periodic maintenance** skill, not a step in the build chain. Run it after [setup](../ship/setup.md), then again when module structure changes. It writes the baseline that [grill-with-docs](../discover/grill-with-docs.md), [implement](../build/implement.md), [implement-spec](../build/implement-spec.md), and [mr-gate](../ship/mr-gate.md) read, while [fence-walker](fence-walker.md) keeps the curated zone current between scans. [domain-modeling](../discover/domain-modeling.md) writes the sibling glossary and ADRs, not the baseline. For which skill fits a situation, [guide](../../productivity/guide.md) routes the whole set.