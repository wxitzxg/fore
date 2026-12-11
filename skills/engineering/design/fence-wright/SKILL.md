---
name: fence-wright
description: "Scan a Maven multi-module repo and write or refresh docs/architecture/baseline.md: machine-derived structure plus human-confirmed module boundaries."
disable-model-invocation: true
---

# Fence Wright

A baseline has two zones. The **derived** zone is what the repo *is*: its modules, module-to-module dependency edges, and external entry points, scanned at module and package level. The **curated** zone is what the modules are *meant* to be: responsibility, non-responsibility, allowed and forbidden dependencies, seam contract, cross-repo ownership, and global red lines. The scan owns the derived zone. People confirm the curated zone, one section at a time.

Read `docs/agents/baseline-format.md` before writing. It fixes the zone markers, table columns, curated field labels, and drift definition; this skill owns that schema. When that file is missing, stop and tell the user to run `/setup` first; this skill does not bootstrap the shared schema.

The scan reads build files, module directories, package declarations, cross-module imports, and module READMEs. It does not read method bodies, measure code style, or detect duplicate code. It records the architecture that exists, never a target architecture.

This version scans Maven. A repo with no `pom.xml` still gets the layout: the derived tables stay empty, and the report says no Maven modules were found.

## 1. Gate the layout

Run from the repository root.

```bash
legacy=""
for p in GLOSSARY.md CONTEXT.md GLOSSARY-MAP.md CONTEXT-MAP.md docs/adr .agents/adr docs/decisions; do
  [ -e "$p" ] && legacy="$legacy $p"
done
for f in src/*/GLOSSARY.md src/*/CONTEXT.md src/*/docs/adr; do
  [ -e "$f" ] && legacy="$legacy $f"
done
[ -d docs/architecture ] && new=yes || new=no
```

When legacy documents exist and `docs/architecture/` does not, stop and say:

> Legacy architecture documents are present (`<paths>`), and `docs/architecture/` does not exist. Run `/setup` to migrate them. `fence-wright` does not migrate a layout.

Write nothing in this case. When both layouts exist, continue, scan normally, and add one line to the final report: the legacy copies are still on disk and `/setup` removes them. When neither exists, this is a fresh repo: `mkdir -p docs/architecture`. Within an existing `docs/architecture/`, a missing `baseline.md` is also a fresh baseline; leave `glossary.md` and `adr/` alone, they are created lazily by `domain-modeling`.

**Done when** the layout verdict is recorded, and a refused run has exited before any write.

## 2. Scan the derived facts

The scan is module and package level, nothing deeper.

**Modules.** List every build file:

```bash
find . -name pom.xml -not -path '*/target/*' -not -path './.git/*' | sort
```

For each `pom.xml`, read the project coordinates, not the `<parent>` block: the project `<groupId>`, falling back to the parent's `groupId`, and the project `<artifactId>`. The module directory is the pom's directory. A `<packaging>pom</packaging>` aggregator with no `src/main/java` is the build root, not a code module: leave it out of the table and name it in the run summary. Read `<modules>` to confirm the reactor covers every code module you found. When the list is empty, the three tables keep their headers and no rows, and the report says zero modules.

**Package roots.** For each module, collect every `package` declaration under `src/main/java`:

```bash
grep -rhE '^[[:space:]]*package[[:space:]]+[A-Za-z0-9_.]+;' --include='*.java' --exclude-dir=target <module>/src/main/java \
  | sed -E 's/^[[:space:]]*package[[:space:]]+//; s/;$//' | sort -u
```

The module's base package is the longest package prefix its source files share. When it shares none, each top-level package is a root of its own.

**Module dependency edges.** Collect every cross-module import with its file:

```bash
find . -path '*/src/main/java/*' -name '*.java' -not -path '*/target/*' \
  -exec grep -HE '^[[:space:]]*import[[:space:]]+(static[[:space:]]+)?[A-Za-z0-9_.]+;' {} + \
  | sed -E 's#:[[:space:]]*import[[:space:]]+(static[[:space:]]+)?# :: #; s/;$//'
```

Map each importing file to its module and each imported name to the module whose base package prefixes it. A match is an edge from the importing module to the owning module. Evidence is the number of importing files, plus whether the importing module's pom declares the dependency. Imports that stay inside one module are not edges.

**External entry points.** For each module, the entry packages are the packages other modules import from it, plus any packages under `<base>.api`, `<base>.spi`, `<base>.client`, or `<base>.contract`. Every row's basis is `inferred`: a scan sees what is consumed, not what is meant to be public.

**Module READMEs.** Read each code module's top-level `README.md`. Its first heading and opening sentence seed the responsibility draft later. Do not read further into the file looking for intent.

**Done when** every code module has coordinates and a package root, every cross-module import maps to an edge, and every module's entry packages are listed with an `inferred` basis.

## 3. Refresh the derived zone

Read the existing `baseline.md` first. Its curated zone is human-owned; nothing in this step may change it. When `baseline.md` does not exist, create it from the skeleton in `docs/agents/baseline-format.md`: maintenance header, pointers, an empty curated zone, and an empty derived zone. Then replace the derived zone as below.

Build the new derived block per `docs/agents/baseline-format.md`: a provenance line and the three tables. Compare it with the old derived zone before writing, and report structural drift:

- modules added or removed
- dependency edges added or removed
- entry packages added or removed per module
- curated sections whose module no longer exists (report, do not delete)

Evidence-cell changes such as an import count are not structural drift and are refreshed silently. With no prior derived zone, report `Initial scan` instead of drift.

Replace only the derived zone. Everything outside its markers stays byte-for-byte identical:

```bash
new_block=<path to the block without the markers>
tmp=$(mktemp)
awk -v block="$new_block" '
  /<!-- derived:start -->/ { print; while ((getline line < block) > 0) print line; inside = 1; next }
  /<!-- derived:end -->/ { inside = 0 }
  !inside { print }
' docs/architecture/baseline.md > "$tmp" && mv "$tmp" docs/architecture/baseline.md
```

If either marker is missing, duplicated, or nested, stop and ask the user to repair or regenerate the file. Never guess a splice around a broken marker.

**Done when** the derived zone is current, the curated zone is unchanged, and the drift report names every structural change.

## 4. Draft and confirm the curated zone

On a first baseline, every code module needs a curated section; on a rescan, only report what is missing unless the user asks to fill it now. The scan drafts, the user confirms.

Draft each field from the narrow evidence the scan already holds:

| Field | Draft source |
| --- | --- |
| Responsibility | the module README's opening sentence, else `unknown` |
| Not responsible for | `unknown`; the scan cannot invent an exclusion |
| Allowed dependencies | the module's current outgoing edges, proposed for confirmation |
| Forbidden dependencies | `unknown` |
| Seam contract | the module's entry packages, described as what consumers may use |
| Cross-repo owner | the current repo from `git remote get-url origin`, with its tracker from `docs/agents/issue-tracker.md` when that file names one, when the module directory is inside this repo; otherwise `unknown`; the user confirms or corrects it |

Take one module at a time: show its six drafts, wait for the user's wording, and write the confirmed section before moving on. Keep the field labels and order from the schema, and write `unknown` for a field the user leaves unsettled. Never silently fill a curated field from code.

After the modules, confirm the global red lines: ask which boundaries no module may cross, and draft from the forbidden dependencies when any exist.

On a rescan, leave every existing curated section untouched. List each derived module that has no `<!-- module: -->` anchor. If the user asks to fill the missing entries now, draft and confirm them in this same run; otherwise finish with:

> Curated entry missing: `<module>`. The derived facts are recorded; run `/fence-wright` again and confirm the missing entries.

That list is a prompt, never a reason to block or delay the refresh.

**Done when** a first run has a confirmed section for every code module and the red lines, or a rescan has an untouched curated zone and either a missing-entry list or the entries the user asked for in that run.

## 5. Report

Report:

- mode: `Initial scan` or rescan
- counts: modules, dependency edges, entry points
- drift, line by line, or `No drift`
- curated: confirmed sections on a first run, or the missing-entry prompt on a rescan, or the entries confirmed in that run when the user asked to fill them
- the legacy-leftovers reminder, when both layouts existed

**Done when** `docs/architecture/baseline.md` exists, its derived zone is current, the curated zone is either confirmed (first run), preserved (rescan), or filled in on request, and the report covers drift and missing curated entries.