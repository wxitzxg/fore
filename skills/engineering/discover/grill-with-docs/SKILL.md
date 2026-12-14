---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

## Start the session

Before the first question, check that `docs/architecture/baseline.md` exists.

When it is missing, refuse the session: do not begin the interview and do not load `grilling`. Say plainly that the architecture baseline is required, and point at `/setup` when legacy architecture documents exist (`GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`), or at `/fence-wright` on a fresh repo. Read no legacy path in its place.

When it is present, call the Skill tool three times: once for "grilling", once for "domain-modeling", and once for "fence-walker". `grilling` supplies the interview, `domain-modeling` writes the glossary and the ADRs, and `fence-walker` keeps the curated zone of `docs/architecture/baseline.md` current. Then open the interview. Read `docs/agents/architecture.md` for the layout, the read order, and the gate.

## Positioning decisions

A settled decision that changes what a module is meant to be, its responsibility, what it is explicitly not responsible for, its allowed or forbidden dependencies, its seam contract, its cross-repo owner, or a global red line, lands in the curated zone of `docs/architecture/baseline.md` through `fence-walker`, at the moment the session settles it. The decision is the confirmation: do not ask a second time whether to write it down. `fence-walker` writes only the curated zone; the derived zone stays byte-identical, because `/fence-wright` owns it.

## Closing the session

When the grilling frontier is empty and the user confirms shared understanding, do not end on an open note: state how you classify the outcome, with your reasons, and close according to that classification. The user can overrule a classification; if they do, reclassify and continue.

- **Decision**: the conclusion already landed as an ADR, a `docs/architecture/glossary.md` update, or a curated `docs/architecture/baseline.md` entry during the session. Point at it, tell the user they do not need `/to-spec`, and stop.
- **Small change**: one tweak small enough to finish in the current context window. Recommend `/implement`, with reasons.
- **Multi-session build**: work sized to span several context windows. Print only these manual prompts, one step at a time: run `/to-spec`; then run `/to-tickets`. Remind the user to complete both before clearing context, because `/to-spec` synthesizes the current conversation. Do not chain into either skill yourself.

The branch between `/implement` and `/to-spec` is the user's choice. Recommend with reasons, then wait for the user's explicit choice. Never enter either path on your own.