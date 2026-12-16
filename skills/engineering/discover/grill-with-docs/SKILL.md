---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

## Start the session

Before the first question, check that `docs/architecture/baseline.md` exists.

When it is missing, refuse the session: do not begin the interview and do not load `grilling`. Say plainly that the architecture baseline is required, and point at `/setup` when legacy architecture documents exist (`GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`), or at `/fence-wright` on a fresh repo. Read no legacy path in its place.

When it is present, call the Skill tool three times: once for "grilling", once for "domain-modeling", and once for "fence-walker". `grilling` supplies the interview, `domain-modeling` writes the glossary and the ADRs, and `fence-walker` keeps the curated zone of `docs/architecture/baseline.md` current. Then open the interview. Read `docs/agents/architecture.md` for the layout, the read order, and the gate.

## Hold the scope boundary

Before the first question, name the one module or slice the design tree may grow inside. Read that module's curated entry in `docs/architecture/baseline.md`, its allowed dependencies and entry points, and the global red lines, then keep every frontier question inside that boundary.

When a frontier question crosses it, sort it before asking:

| The question | Where it goes |
| --- | --- |
| A fact about how the other module already works | Look it up like any other fact: in the repo, the baseline, or a fresh-context sub-agent. Never ask the user. |
| A seam decision this module must make: which existing capability it consumes, what it assumes at the boundary | Ask it here. The seam must sit on a dependency the baseline allows, consume the other module through an entry point the baseline lists, and cross none of the global red lines. A seam that changes what either module is meant to be is a positioning decision: it lands in the curated zone through `fence-walker` the moment it settles. |
| A decision that would change or extend the other module: its internals, what it offers next | Do not grill it. Ask an immediate plain yes/no outside the question format: file an issue in the repository that owns that module? A yes files it now in the repository named by the module's `Cross-repo owner` entry in the baseline, through that repo's tracker, with a short title and enough context to triage later; when the entry is absent or `unknown`, fall back to the current repository's tracker (`docs/agents/issue-tracker.md`). A no parks it as an explicit follow-up. Either way the decision is not made here: record the assumption this design takes at the boundary and continue. |

The session works at the development design layer, and stays there. Management decisions are settled inputs: whether the work happens, its priority, schedule, staffing and ownership, and business acceptance. Never ask one. When a management decision is genuinely unresolved, record it as a **pending precondition** with an explicit assumption, and continue the design without asking the question and without filing an issue.

The **out-of-scope list** holds what leaves the boundary: filed issues and parked follow-ups. Show it whenever it grows, and restate it when the session closes. Every item is either an issue already filed or a follow-up the user explicitly parked, never a question left hanging here. Pending preconditions stay with the design's assumptions, not on this list.

## Positioning decisions

A settled decision that changes what a module is meant to be, its responsibility, what it is explicitly not responsible for, its allowed or forbidden dependencies, its seam contract, its cross-repo owner, or a global red line, lands in the curated zone of `docs/architecture/baseline.md` through `fence-walker`, at the moment the session settles it. The decision is the confirmation: do not ask a second time whether to write it down. `fence-walker` writes only the curated zone; the derived zone stays byte-identical, because `/fence-wright` owns it.

## Closing the session

When the grilling frontier is empty and the user confirms shared understanding, restate the out-of-scope list first: the confirmation covers it. Then do not end on an open note: state how you classify the outcome, with your reasons, and close according to that classification. The user can overrule a classification; if they do, reclassify and continue.

- **Decision**: the conclusion already landed as an ADR, a `docs/architecture/glossary.md` update, or a curated `docs/architecture/baseline.md` entry during the session. Point at it, tell the user they do not need `/to-spec`, and stop.
- **Small change**: one tweak small enough to finish in the current context window. Recommend `/implement`, with reasons.
- **Multi-session build**: work sized to span several context windows. Print only these manual prompts, one step at a time: run `/to-spec`; then run `/to-tickets`. Remind the user to complete both before clearing context, because `/to-spec` synthesizes the current conversation. Do not chain into either skill yourself.

The branch between `/implement` and `/to-spec` is the user's choice. Recommend with reasons, then wait for the user's explicit choice. Never enter either path on your own.