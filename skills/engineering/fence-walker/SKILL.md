---
name: fence-walker
description: Record settled design decisions in a project's architecture baseline. Use when a design or implementation session changes what a module is meant to be: its responsibility, what it is not responsible for, its allowed or forbidden dependencies, its seam contract, its cross-repo owner, or a global red line. Writes the curated zone of docs/architecture/baseline.md inline, and writes nothing when no positioning decision lands.
---

# Fence Walker

A **sidecar**, not a process. This skill is loaded at the start of a design or implementation session and stays inline. When the conversation settles a decision that changes what a module is meant to be, record it in the curated zone of `docs/architecture/baseline.md` at that moment. When no such decision lands, write nothing.

There is no separate confirmation ritual. The settled design decision is the confirmation: do not ask "shall I write this down?" after the user has decided. Write the change into the baseline, then report the field you changed.

The baseline has two zones. The **derived** zone is machine-scanned current shape; `fencewright` owns it. The **curated** zone is human-confirmed intent; this skill writes only there.

## 1. Load the baseline

Read `docs/agents/architecture.md` first. It is the single source for the layout and the paths, including the multi-context glossary map. Then read the baseline it names: curated zone first, then derived. Note every module anchor, the values of its six fields, and the global red lines. That is the before state.

When the file or the `docs/architecture/` directory is missing, write nothing and tell the user to run `/fencewright` on a fresh repo, or `/setup` when legacy architecture documents are present. This skill never creates the layout or the file.

The curated zone is delimited by `<!-- curated:start -->` and `<!-- curated:end -->`, each on its own line and each appearing exactly once. A missing, duplicated, or nested marker pair is a broken file: stop and ask the user to repair or regenerate it. Do not guess a splice.

**Done when** the curated zone and every module section are in context.

## 2. Recognize a decision that moves a boundary

A positioning decision is one that changes what a module is meant to be. It settles into exactly one of the curated fields:

| Field | A decision that changes it |
| --- | --- |
| Responsibility | the module takes on, drops, or reshapes a job |
| Not responsible for | the module is explicitly ruled out of a job |
| Allowed dependencies | a module it may now depend on |
| Forbidden dependencies | a module it may no longer depend on |
| Seam contract | what consumers may use, and what they must not rely on |
| Cross-repo owner | the owning repo or tracker for a module |
| Global red lines | a boundary rule every module obeys |

Only record a decision the conversation has actually settled. Wording that is still weighing options, asking a question, or floating a hypothesis is not a decision; wait for the session to land it. You may draft the wording of an entry and offer it, but you do not invent a responsibility, an exclusion, a seam, or a red line the user has not settled.

Write nothing when the session settles none of the fields above. An implementation detail inside an existing boundary is not a positioning decision. A fact you observe in the code, such as a new import or a new module, is not a decision either: it belongs to the next `/fencewright` scan, not to this zone.

**Done when** each settled positioning decision is matched to its field, and unsettled talk is left alone.

## 3. Write the curated zone

The curated zone holds one section per module, then one global red lines section. A module section uses this exact shape:

```markdown
<!-- module: order-core -->
### order-core

- **Responsibility**: Prices an order and owns the order state machine.
- **Not responsible for**: Customer identity, payment capture, delivery scheduling.
- **Allowed dependencies**: none.
- **Forbidden dependencies**: order-app, order-api.
- **Seam contract**: Consumers use `com.example.order.core` and the published events; internals under `.internal` are private.
- **Cross-repo owner**: wxitzxg/fore (tracker: GitHub)
```

The module anchor carries the Maven `artifactId`, and so does the `###` heading; they always match. The six bold labels are exact and stay in this order. Keep a field the decision did not touch exactly as it was, and write `unknown` for a field the user has not settled instead of dropping it. Dependencies name modules by their anchor key, or `none`.

Update an existing section by finding its anchor and changing only the fields the decision touched. When a module is already in the derived zone but has no curated section, create one inside the curated zone, before the global red lines section, and fill the settled field or fields while the rest read `unknown`. When the decision creates a module that the derived zone does not list yet, do not hand-write a derived row: record nothing for it here, and tell the user to run `/fencewright` so the scan and the curated draft catch up.

For a red line, edit the `### Global red lines` section, adding, changing, or removing a bullet. Write `none` when the user confirms there are no global red lines.

Replace only the curated zone's affected text. Preserve everything else in the file byte for byte: the file header, the maintenance header, the pointers, every other curated section, and the entire derived zone with its markers. Edit the specific lines rather than regenerating or reformatting the file.

**Done when** the settled change is in the curated zone, every other byte of the file is unchanged, and the derived zone is byte-identical.

## 4. Report

Name the module, the field, and the change in one line, for example:

> Baseline updated: `order-core` **Responsibility**, now prices an order and owns the order state machine.

When no positioning decision landed, report `Baseline unchanged: no positioning decision settled.`

**Done when** the report names what changed, or says plainly that nothing did.