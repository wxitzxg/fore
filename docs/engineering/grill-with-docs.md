## What it does

`grill-with-docs` interviews you about a plan or design until you and the agent share one understanding of it, and writes the vocabulary and the hard decisions into your repo while it does. It is the same interview [grill-me](../productivity/grill-me.md) runs (one question at a time, then wait, then the next question), pointed at a codebase.

It is **stateful**. Every other grilling skill leaves the session in your head; this one leaves files on disk. A term gets resolved and it lands in `docs/architecture/glossary.md` the moment it resolves, not batched at the end. A decision passes three gates and it lands as an ADR. That is the whole difference, and it is also the source of most of the trouble people have with the skill: the artifacts are real files in a real repo, so they can be absent when you expected them, and they can drift when more than one person is writing them.

The session is also bounded by the repo's architecture baseline. It refuses to open the interview at all without `docs/architecture/baseline.md`, because that file is what fixes the module, its dependencies, its entry points and its red lines.

## When to reach for it

You invoke this by typing `/grill-with-docs`; the agent will not reach for it on its own.

Reach for it at the start of a change, in a repo, when the plan is still fuzzy and the words for the thing are not settled yet. It is the single-session tool. Which grilling skill you want depends on what is in front of you:

| What you have | Reach for |
| --- | --- |
| You aren't working in a working directory at all | [grill-me](../productivity/grill-me.md) |
| A repo, and a change you can settle in one session | `grill-with-docs` |
| An effort too big to hold in one session (a greenfield build, a large feature) | [wayfinder](./wayfinder.md) |
| A repo with no domain docs at all, and no particular feature in mind | `grill-with-docs`, aimed at the repo rather than a change |
| A decision blocked on knowledge in someone else's head | [to-questionnaire](../productivity/to-questionnaire.md) |

The wayfinder split comes down to session count: `/grill-with-docs` for single-session planning, `/wayfinder` for multi-session planning.

## Prerequisites

The skill writes into your repo, so you need to be somewhere it is safe to write. Resolved terms go to `docs/architecture/glossary.md`, or to the relevant context's glossary under `docs/architecture/<context>/` if `docs/architecture/glossary-map.md` marks the repo as multi-context. Decisions go to `docs/architecture/adr/`. Both are created lazily; nothing exists until the first term or decision crystallises, so there is nothing to scaffold up front.

It needs the architecture baseline already in place at `docs/architecture/baseline.md`. Without it the session refuses before the first question. On a fresh repo, run `/fencewright` to create the baseline and its layout; when legacy architecture documents exist (`GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`), run `/setup` to migrate them into `docs/architecture/`. The gate has no verbal fallback: naming a module in conversation is not a substitute for the file.

It also needs three other skills present, because its own `SKILL.md` delegates to them: [grilling](../productivity/grilling.md) supplies the interview, [domain-modeling](./domain-modeling.md) supplies the glossary and ADR writing, and [fence-walker](../../skills/engineering/fence-walker/SKILL.md) records a positioning decision in the baseline's curated zone. Installing `grill-with-docs` alone gets you a skill that does not work.

## The paper trail

Four things come out of a session, and they are not equal.

| What resolved | Where it lands |
| --- | --- |
| A term: the project's own word for a thing | `docs/architecture/glossary.md`, inline, the moment it resolves |
| A positioning decision: what a module is meant to be, is explicitly not responsible for, may depend on, offers at its seam, or which repo owns it | The curated zone of `docs/architecture/baseline.md`, inline, through `fence-walker` |
| A decision that is hard to reverse, surprising without context, and a real trade-off | An ADR under `docs/architecture/adr/` |
| Everything else you decided | The conversation, and nowhere else |

The last row is the one that catches people out. `docs/architecture/glossary.md` is a glossary and is deliberately kept as one: no implementation details, no spec, no scratch notes. ADRs are gated on all three conditions at once, so most decisions do not qualify and most sessions produce none. A session that yields a sharper glossary and zero ADRs is working as designed, but it means the bulk of what you agreed exists only in the context window you agreed it in. Hand that same conversation to [to-spec](./to-spec.md) rather than clearing it.

A positioning decision is different from an ADR and from an incidental implementation choice. It is recorded the moment the conversation settles it, through `fence-walker`, with no second confirmation prompt. Only the curated zone changes; the derived zone is machine-written by `/fencewright` and stays untouched.

The glossary is the point. Domain language is the thing this skill is actually building: the project's own words, agreed once, so you, the agent and your colleagues stop paying to re-derive them. It is worth saying that not everyone agrees this buys you agent performance: the sharpest public pushback is that a term and its plain-English expansion get the same result from the model, and that the vocabulary really compresses communication between the humans who share it. That reading still leaves the glossary valuable; it just moves the value.

## How the session closes

When the frontier empties, the close is explicit: the agent states which of three shapes the outcome has, with its reasons, and you can overrule the classification.

| Outcome | What the close does |
| --- | --- |
| A decision already landed as an ADR, a `docs/architecture/glossary.md` update, or a curated baseline entry | Points at it and says you do not need `/to-spec` |
| A small change that fits the current context window | Recommends `/implement`, with reasons |
| A multi-session build | Prints two prompts only: run `/to-spec`, then run `/to-tickets`, before clearing context |

Nothing chains automatically. The choice between implement and spec is yours: the agent recommends and waits, and it never enters either path on its own.

## Common questions

**Should I use this or `/wayfinder`?**
Scope decides it. Use this for anything you can settle in one session; use [wayfinder](./wayfinder.md) when the effort is too big to hold in one, and it charts the work as a map of decision tickets first. Wayfinder is slower and denser, and reaching for it on a well-scoped feature is the common mistake. It does not replace this skill: it can drop into a grilling session for the parts of the map that suit one.

**It ran, but no `docs/architecture/glossary.md` and no ADRs appeared.**
Two known causes. The mundane one: nothing qualified. ADRs need all three gates, and a session about a change with no new vocabulary genuinely has nothing to write. The real bug: when the skill runs inside another orchestration layer (a spec-driven-development wrapper, a multi-agent framework, a rule that invokes it as a step in someone else's pipeline), the file-writing half is reported to silently not happen, while the interview still runs. This is filed and unfixed. If you are in that setup, check the working directory before you trust the session's output.

**It asked everything at once, with no recommendations, and never mentioned `docs/architecture/glossary.md`.**
That is the skill failing to load its three dependencies. `SKILL.md` delegates the work, so an agent that does not pick up [grilling](../productivity/grilling.md), [domain-modeling](./domain-modeling.md), and [fence-walker](../../skills/engineering/fence-walker/SKILL.md) guesses at what grilling means, and you get an undifferentiated question dump. Partial loading is the more confusing case: `grilling` loads and `domain-modeling` does not, and you get a good interview with no paper trail; `fence-walker` missing is quieter still, because a positioning decision then stays in the conversation instead of reaching the baseline. It correlates with model and effort level, and it is the most reported problem with this skill. If you suspect it, ask the agent directly which skills it loaded.

**It refused to start and said the baseline is missing.**
That is the hard gate, not a bug. The session does not interview without `docs/architecture/baseline.md`, because the baseline is what bounds which modules and which decisions the session may settle. Run `/fencewright` on a fresh repo; when legacy architecture documents exist (`GLOSSARY.md`, `CONTEXT.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`), run `/setup` to migrate them into `docs/architecture/`. Naming a module in the conversation does not bypass the gate.

**Where did all my other decisions go?**
Into the conversation only. This is the most substantive open complaint about the skill: the glossary is not a spec, most answers do not earn an ADR, and there is no ledger tying each resolved answer through to a spec, a ticket and a test. Precise answers (ordering guarantees, negative requirements, numeric defaults) get softened into weaker prose downstream, and the result can look complete while missing the thing you actually decided. The mitigation available today is to keep the session and feed it straight to [to-spec](./to-spec.md), and to re-read the spec against your own answers rather than assuming it captured them.

**Can I point it at an existing repo that has no docs at all?**
Yes. This is the right skill for a codebase with no ADRs, no domain language and no design principles: invoke it and say "help me document my repo". The community pattern pairs it with [improve-codebase-architecture](./improve-codebase-architecture.md) for building or repairing a `docs/architecture/glossary.md`. Expect to steer it: it will read code and ask you about what it finds, and you are the one who says which of the words already in the codebase are the right ones.

**What should I do when the session ends?**
Follow the close described above: the agent's classification names the one next step. A recorded decision ends there; a small change goes to [implement](./implement.md); a multi-session build means you type `/to-spec` and then `/to-tickets` yourself, before clearing context.

**Why is it called that?**
Nobody is happy with the name. There is an open suggestion to rename it `grill-domain-model`, which describes the behaviour more honestly. Nothing has moved on it. If a rename ever lands, the docs page moves with it and the URL changes.

## It's working if

- It refuses to start when `docs/architecture/baseline.md` is missing, and names `/fencewright` or `/setup` according to whether legacy documents exist.
- A positioning decision you settle lands in the curated zone of `docs/architecture/baseline.md` in the same turn, with no "shall I write this down?" prompt, and the derived zone reads the same afterwards.
- `docs/architecture/glossary.md` changes *during* the session, term by term, rather than appearing in one lump at the end.
- The glossary reads as pure vocabulary (your project's words with tight definitions) and contains no implementation detail or spec-like prose.
- Questions the codebase can answer get answered by reading the codebase, not asked of you.
- You get few or no ADRs, and the ones you get are decisions you would be annoyed to have to re-litigate.
- It challenges a word you used because your existing glossary defines it differently.
- The close names a classification with reasons and one concrete next step, instead of leaving you to guess the command.
- The agent waits for your branch choice rather than starting `/implement` or `/to-spec` itself.

## Where it fits

`grill-with-docs` is the head of the main build chain. The chain only runs as drawn for a multi-session build; decision closes end at the recorded ADR, glossary update, or curated baseline entry, and small changes go straight to implement:

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

It comes before anything is written down as a spec: it produces the shared understanding and settled vocabulary that [to-spec](./to-spec.md) then synthesises without interviewing you again. Its close neighbours are [grill-me](../productivity/grill-me.md), the same interview with no repo and no files, [domain-modeling](./domain-modeling.md), the glossary-and-ADR discipline it drives, and [fence-walker](../../skills/engineering/fence-walker/SKILL.md), the sidecar that keeps the baseline's curated zone current while the interview runs; the first two sit on the [grilling](../productivity/grilling.md) primitive. Upstream of it, [wayfinder](./wayfinder.md) charts efforts too large for one session and can hand parts of the map back down to it. When you're unsure which skill or flow fits, [guide](./guide.md) routes you.
