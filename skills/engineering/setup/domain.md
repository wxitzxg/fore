# Domain Docs

How the engineering skills consume a repo's domain documentation when exploring the codebase.

## Where to look

Read [architecture.md](./architecture.md) first. It states the architecture layout, the read order, the gate, and the maintenance rules.

For domain work, use the glossary for vocabulary, whether the single root glossary or the per-context glossary the map names. Read the ADRs that touch the area you are about to change.

If a referenced file does not exist, **proceed silently**. Don't flag its absence; don't suggest creating it upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates the glossary and ADRs lazily when terms or decisions actually get resolved.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in the glossary. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
