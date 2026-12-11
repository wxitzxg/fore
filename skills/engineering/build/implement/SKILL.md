---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

## Baseline gate

`docs/architecture/baseline.md` is a hard gate. When it is missing, refuse to run before reading the ticket: name the baseline as the missing gate, and point at `/setup` when legacy architecture documents exist (`GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`), or at `/fence-wright` on a fresh repo.

Call the Skill tool with "fence-walker" at the start, so a positioning decision that settles during the build lands in the curated zone as it happens.

Before building, read the baseline slice for every module the work touches: the curated zone first, then the derived zone, in the order `docs/agents/architecture.md` fixes. A module with no curated entry is `inferred`. Keep the change inside the module's responsibility, allowed dependencies, seam contract, and the global red lines.

## Branch gate

Resolve the current branch before building:

```bash
git rev-parse --abbrev-ref HEAD
```

If it is the default branch (`main` or `master`), branch off it first so the
work never lands on the default branch. Ask one `AskUserQuestion` to name it:
`Auto: <proposal>` (default) or `Type my own`. The proposal is a short
kebab-case slug from the ticket, the spec title, or the latest commit subject,
whichever is nearest. Then `git switch -c <name>`.

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, call the Skill tool with "code-review" to review the work.

Commit your work to the current branch.
