## What it does

`fence-walker` records a design decision that has settled in conversation into the **curated** zone of `docs/architecture/baseline.md`. It is a **sidecar**, not a process: a consumer loads it at the start of a design or build session and it stays inline.

It writes only when the conversation has actually settled a decision that changes what a module is meant to be: its responsibility, what it is not responsible for, an allowed or forbidden dependency, its seam contract, its cross-repo owner, or a global red line. When no such decision lands, it writes nothing. The settled decision is the confirmation, so there is no second "shall I write this down?" prompt. It never touches the derived zone, which [fence-wright](fence-wright.md) owns.

## When to reach for it

Type `/fence-walker`, or the agent reaches for it automatically when a session changes a module's positioning. In practice you rarely invoke it by hand: [grill-with-docs](../discover/grill-with-docs.md), [implement](../build/implement.md), and [implement-spec](../build/implement-spec.md) load it for you at session start.

| The conversation... | `fence-walker`... |
| --- | --- |
| Settles a module's responsibility, exclusion, dependency, seam, owner, or a red line | Writes that field in the curated zone, inline |
| Weighs options but settles nothing | Writes nothing |
| Notices a new import or a new module in the code | Leaves it to `/fence-wright`; the derived zone is not its job |
| Agrees a domain term or a hard-to-reverse choice | Leaves it to [domain-modeling](../discover/domain-modeling.md): a glossary entry or an ADR |

## Prerequisites

It reads `docs/agents/architecture.md` first for the layout and the paths, then reads the baseline it names. That baseline needs a valid curated zone. When the file or the `docs/architecture/` directory is missing, it writes nothing and points at `/fence-wright` on a fresh repo, or at [setup](../ship/setup.md) when legacy architecture documents exist. It never creates the layout or the file.

## A positioning decision, not a fact

The word to hold onto is **positioning**: a decision about what a module is meant to be, as opposed to what the code currently does. An implementation detail inside an existing boundary is not positioning. A fact you observe in the code, such as a new import or a new module, is not a decision either; it belongs to the next [fence-wright](fence-wright.md) scan.

A settled decision maps to exactly one curated field, and the skill edits only the field that moved. Every other field in the section keeps its value, with `unknown` standing in for one the user has not settled. When a module is already in the derived zone but has no curated section, the skill creates the section before the global red lines and fills only the settled fields. When the decision creates a module the derived zone does not list yet, it writes nothing for it and tells you to run `/fence-wright` so the scan catches up.

## Common questions

**Does it update the baseline by itself?**

No. It runs inline in a design or build session and writes only when that conversation settles a positioning decision. It never scans the code, never writes derived rows, and does nothing when no decision lands.

**Why didn't it write anything?**

Because no positioning decision settled. Weighing options, asking a question, or floating a hypothesis is not a decision, and an implementation detail inside an existing boundary is not a positioning change. A new import or a new module is a fact for the next scan, not a curated entry.

**Why is there no confirmation prompt before it writes?**

The settled decision is the confirmation. A second ritual after the user has just decided invites skipping the write. Draft wording and offer it if that helps, but once the decision is real the field changes.

**How is this different from `domain-modeling`?**

[domain-modeling](../discover/domain-modeling.md) writes the project's domain language and ADRs. This skill writes module positioning, the boundary facts, in the baseline's curated zone. The inline discipline is the same; the artifact is different.

**Can it add a module the scan has not seen?**

Not to the derived zone. It can create a curated section for a module already listed there. If the decision creates a module the scan does not list, it records nothing for that module and points at `/fence-wright`.

## It's working if

- A positioning decision you settle appears in the curated zone in the same turn, with no "shall I write this down?" question.
- Afterwards, the file header, the pointers, the other curated sections, and the entire derived zone are unchanged.
- A session that settles nothing leaves `docs/architecture/baseline.md` untouched and says so.
- A missing baseline produces no write, and the pointer names `/fence-wright` or `/setup` according to whether legacy documents exist.
- A new import or module mentioned in the conversation does not cause a hand-written derived row.

## Where it fits

`fence-walker` is a **model-invoked sidecar** under the design and build skills, not a chain step. [grill-with-docs](../discover/grill-with-docs.md) loads it for the interview, [implement](../build/implement.md) and [implement-spec](../build/implement-spec.md) load it for the build, and [mr-gate](../ship/mr-gate.md) later reads what it wrote in the curated zone. [fence-wright](fence-wright.md) owns and refreshes the derived zone; [domain-modeling](../discover/domain-modeling.md) owns the glossary and ADRs. For which skill fits a situation, [guide](../../productivity/guide.md) routes the whole set.