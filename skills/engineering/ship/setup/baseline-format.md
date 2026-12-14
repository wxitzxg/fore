# Baseline format

`docs/architecture/baseline.md` is the file `/fence-wright` writes. This reference is the schema every consumer parses against. `fence-wright` owns it; no other skill changes the markers, the table headers, or the curated field labels.

## Zones

The file has two zones, each wrapped in HTML comment markers that sit on their own lines:

| Zone | Markers | Owner |
| --- | --- | --- |
| Derived | `<!-- derived:start -->` and `<!-- derived:end -->` | the `fence-wright` scan |
| Curated | `<!-- curated:start -->` and `<!-- curated:end -->` | people, through `fence-wright` drafts and `fence-walker` decisions |

Rules:

- Each marker appears exactly once, on its own line.
- A rescan replaces the whole derived zone and reports drift. It never rewrites the curated zone.
- Everything outside the derived markers is preserved byte-for-byte.
- A missing, duplicated, or nested marker is a broken file: stop and ask the user to repair or regenerate it.

## File order

Curated comes first because every consumer reads it first. Derived comes second, as the current machine-scanned shape. The maintenance header and the pointers sit above both zones. The first line is the format marker; bump its number only for an incompatible schema change.

```markdown
<!-- fence-wright:format 1 -->
# Architecture baseline

<!-- maintenance:start -->
...
<!-- maintenance:end -->

<!-- pointers:start -->
...
<!-- pointers:end -->

<!-- curated:start -->
...
<!-- curated:end -->

<!-- derived:start -->
...
<!-- derived:end -->
```

## Maintenance header

Fixed prose. Write it once, and keep it when the derived zone is refreshed.

```markdown
<!-- maintenance:start -->
**Maintenance.** The derived zone is machine-written by `/fence-wright`; never edit it by hand. The curated zone is human-confirmed: `/fence-wright` drafts entries for confirmation, and `/fence-walker` records a design decision once it has settled. Read curated first, then derived. A rescan refreshes only the derived zone and reports drift.
<!-- maintenance:end -->
```

## Pointers

The pointer section names the sibling architecture documents and the consumer contract. Keep the relative links; the baseline lives at `docs/architecture/baseline.md`.

```markdown
<!-- pointers:start -->
## Pointers

- Domain language: [glossary.md](../../../../docs/architecture/glossary.md)
- Decisions: [adr/](../../../../docs/architecture/adr/)
- Consumer contract: [../../../../docs/agents/architecture.md](../../../../docs/agents/architecture.md)
<!-- pointers:end -->
```

## Curated zone

One section per module, then one global red lines section.

```markdown
<!-- curated:start -->
## Curated

Each module has one section, with the six fields in this order. Use `unknown` for a field that is not settled; never drop the field.

<!-- module: order-core -->
### order-core

- **Responsibility**: Prices an order and owns the order state machine.
- **Not responsible for**: Customer identity, payment capture, delivery scheduling.
- **Allowed dependencies**: none.
- **Forbidden dependencies**: order-app, order-api.
- **Seam contract**: Consumers use `com.example.order.core` and the published events; internals under `.internal` are private.
- **Cross-repo owner**: wxitzxg/fore (tracker: GitHub)

### Global red lines

- No module imports another module's `.internal` package.
- A module never reaches across a sibling to a third module's data.
<!-- curated:end -->
```

Rules:

- The module key is the Maven `artifactId`. The `<!-- module: <artifactId> -->` anchor and the `### <artifactId>` heading carry the same value.
- The six bold field labels are exact: `Responsibility`, `Not responsible for`, `Allowed dependencies`, `Forbidden dependencies`, `Seam contract`, `Cross-repo owner`.
- Dependency fields name modules by their key. Allow `none`.
- `Cross-repo owner` is `<owner>/<repo>` plus the tracker name, so a boundary issue can be filed in the owning repo. When the module directory is inside this repo, default it to the current repo; otherwise use `unknown` until the user confirms the owner.
- `Seam contract` names the entry packages consumers may use and what they must not rely on.
- Global red lines are rules every module obeys. Write `none` when the user confirms there are none.

## Derived zone

Three tables, in this order: modules, module dependency edges, external entry points.

```markdown
<!-- derived:start -->
## Derived

_Scanned by `/fence-wright` on 2026-12-03T10:00:00Z from the repository root. Machine-written; edit the curated zone instead._

### Modules

| Module | Directory | Coordinates |
| --- | --- | --- |
| order-core | order-core/ | com.example:order-core |
| order-api | order-api/ | com.example:order-api |

### Module dependencies

| From | To | Evidence |
| --- | --- | --- |
| order-api | order-core | 2 importing files; declared in order-api/pom.xml |

### External entry points

| Module | Entry package | Basis |
| --- | --- | --- |
| order-core | com.example.order.core | inferred |
<!-- derived:end -->
```

Rules:

- Table headers and separators are exact. A table with no rows keeps its header and separator and nothing else.
- Cell values are plain text: no backticks, no pipes.
- `Module` (in both tables), `From`, and `To` use the curated module key.
- `Directory` is the module directory relative to the repo root, with a trailing slash.
- `Coordinates` is `groupId:artifactId`.
- `Evidence` names the count of importing files and whether the build file declares the dependency. Keep the `;` separator when both appear.
- `Entry package` is a package name. `Basis` is always `inferred`.
- The provenance line under `## Derived` records the scan timestamp and the scan root. It changes on every rescan and is not drift.

## Drift

Drift compares the old derived zone with the new scan, by structure only:

- module keys added or removed
- `From`/`To` pairs added or removed
- `Entry package` values added or removed per module
- curated module anchors whose module no longer exists

Evidence-cell changes, the provenance timestamp, and row order are not drift. A first scan reports `Initial scan`, not drift.

## Fresh and legacy repos

On a fresh repo, create `docs/architecture/` and the baseline skeleton defined above, then fill it through the scan and confirmation steps. Do not create `glossary.md` or `adr/`; `domain-modeling` creates those lazily.

When the legacy layout exists and `docs/architecture/` does not, do not write `docs/architecture/baseline.md`. `/fence-wright` refuses and points at `/setup`.

## Consumers

Consumer skills read the curated zone first, then the derived zone. A module with no curated section is labelled `inferred` by the consumer; the scan's absence of a curated entry is not itself a boundary statement.