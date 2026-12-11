## What it does

`grilling` is the interview loop that stress-tests a plan, a decision, or an idea before anyone acts on it. It maps the subject as a **design tree**: every decision branches into the decisions that hang off it, and interviews you branch by branch until nothing is left silently assumed.

It asks **one question at a time**, and it does not ask everything at once. The **frontier** is every decision whose prerequisites are already settled: the questions you can honestly ask now without guessing at answers you have not heard yet, and the agent picks them off one at a time. A question that hinges on an answer still open waits until that answer lands. Your answer settles a decision, the frontier moves outward, and the agent asks the next question that unblocked.

The session also has a fence. Before the first question it names the one module or slice it owns, and it works in the development design layer rather than the management layer. A fact about another module is looked up; a seam this module owns is asked here; anything that would change the other module turns into one immediate yes/no about filing an issue in the repository named by the baseline's `Cross-repo owner` entry for that module. Management decisions such as priority, schedule, staffing, and acceptance are settled inputs; an unresolved one becomes a pending precondition with an explicit assumption rather than a question.

## When to reach for it

Type `/grilling`, or the agent reaches for it on its own when a task fits. It is the only skill in the grilling family that is model-invoked, which is why you rarely type it: usually a skill you *did* type is running it for you.

Typing `/grilling` directly gets you the plain interview and nothing else. Where you want something more than that:

| What you have | Reach for |
| --- | --- |
| You aren't working in a working directory | [grill-me](./grill-me.md): the same session, under a name the agent will never fire by itself |
| You are in a working directory | [grill-with-docs](../engineering/discover/grill-with-docs.md): the same session, and it writes `docs/architecture/glossary.md` and ADRs as it goes |
| An effort too big to hold in one session | [wayfinder](../engineering/discover/wayfinder.md): it charts a map and runs grilling inside the decision tickets |
| A question that talking cannot settle: how something should look or feel | spell out the options and pick one in the interview; there is no throwaway-build escape hatch any more |
| A skill of your own that needs an interview | Invoke `/grilling` from it, rather than writing another interview |

## Prerequisites

A planning or decision session needs nothing. A session that names a module boundary needs `docs/architecture/baseline.md`, read through the consumer contract at `docs/agents/architecture.md`. Without it, the skill stops rather than accepting a verbal boundary: run `/setup` to migrate legacy architecture documents, or `/fence-wright` on a fresh repo.

## The frontier, one question at a time, and who decides

Three ideas carry the whole skill.

The **design tree** is the model of the subject: decisions with decisions hanging off them. The **frontier** is the set of decisions whose prerequisites are all settled: the only questions that can honestly be asked yet. The agent asks them **one at a time**: a single question, your answer, then the next.

Every question arrives in a fixed shape: titled behind a `❓`, then the body, then the agent's recommended answer alone on a `➡️` line. The recommendation sometimes argues *against* the question as it was worded, so agreeing with the recommendation means answering "no" to the question. When that happens, answer the recommendation and say so.

The other half of the design is the split between facts and decisions. Facts are the skill's own job: when a question needs something the environment can settle, it dispatches a sub-agent to go and find out rather than asking you. It does not block on that; only the questions downstream of a running exploration wait. Decisions are yours, and it must wait for them. An agent running `grilling` that answers its own decisions has broken the skill, not interpreted it liberally. The session ends when the frontier is empty, and it will not act on what you agreed until you confirm you have reached a shared understanding.

The honest limit: the frontier is the agent's judgement, not a computed graph. It can ask a question and only afterwards discover that an earlier answer should have changed it. There is no guard against that beyond telling it, which reopens the affected branch.

## The scope boundary

Two axes fence the design tree.

**Horizontal** is the module or slice the session owns. When a frontier question reaches across a module boundary, it is sorted before it is asked:

| The question | Where it goes |
| --- | --- |
| A fact about how the other module already works | Looked up by the agent, like any other fact; never asked |
| The seam this module owns: which existing capability it consumes, what it assumes at the boundary | Asked in this session, judged against the baseline's allowed dependency, the other module's entry points, and the global red lines |
| A change or extension to the other module: its internals, what it offers next | One immediate plain yes/no: file an issue in the repository that owns it? Filed in the repo named by the baseline's `Cross-repo owner` entry, or in the current repo when that entry is absent or `unknown`, parked as a follow-up if no |

The issue question is asked outside the `❓` format because it is not a design decision and does not wait behind the frontier. A filed issue can stay rough: it is a candidate for its own session with that module's owners, and [triage](../engineering/triage.md) can sharpen it later. Either answer leaves the boundary assumption in this design; neither answer is decided here.

**Vertical** is the development design layer. Management decisions are settled inputs: whether the work happens, priority, schedule, staffing and ownership, and business acceptance. The skill never puts one to you. When one is unresolved, it states a pending precondition with an explicit assumption and keeps designing, without asking the question and without filing an issue.

The out-of-scope list holds the horizontal items. It is shown whenever it grows and restated at close, and every item on it is either a filed issue or an explicitly parked follow-up. A pending precondition is not an out-of-scope item; it lives in the design's assumptions.

A planning or decision session that declares no module boundary is exempt from the architecture baseline. Declaring one makes the baseline required, with no verbal substitute.

## What lives here and what lives in the wrappers

This page covers the mechanism. The things people most often want are documented one level up.

| Question | Where it is answered |
| --- | --- |
| The tree, the frontier, the one-question rhythm, facts vs decisions, the two scope axes | Here |
| How long a session should run, what to do with a question you can't answer by talking, how to avoid nodding along | [grill-me](./grill-me.md) |
| What gets written to `docs/architecture/glossary.md`, what becomes an ADR | [grill-with-docs](../engineering/discover/grill-with-docs.md) |

## Common questions

**Why one question at a time rather than a batch of questions?**
The one-question rhythm is the default because a batch of questions is more than most people want to answer in one go, and answers to earlier questions often change what the later ones should have asked. Nothing is lost by asking one at a time: the agent still tracks the frontier, so it never asks a question that depends on an answer it has not heard.

**It interrupted the interview to ask whether to file an issue. Why not just grill the question here?**
The question was over the module boundary: it would change or extend a module this session does not own. One user reported a session drifting into how callers authenticate when authentication belonged to another module, which is the case the fence exists for. The skill asks one plain yes/no about it because that decision belongs to the repository that owns the module, named by the module's baseline `Cross-repo owner` entry. A yes files the issue there; when the entry is absent or `unknown`, it falls back to the current repo's tracker. A no parks it as a follow-up, and the design continues on the assumption it recorded at the boundary. Either way the question is a candidate for its own session with that module's owners.

**It started asking about priorities, deadlines, or who owns the work.**
That is a vertical breach. Those are management decisions, settled inputs to a design session, and the skill is meant to treat them that way. An unresolved one becomes a pending precondition with an explicit assumption, not a question and not an issue. Steering it in plain language works: "that is a management decision, assume it and move on."

**I only wanted to talk through an idea, and it refused because there was no architecture baseline.**
The gate only applies once the session declares a module boundary. A pure planning or decision session has no boundary to test against and is exempt. If you do want the session to own a module, the baseline is required: run `/setup` for legacy architecture documents or `/fence-wright` on a fresh repo.

**Where did the batch style go?**
This skill once asked a whole **round** of the frontier at once, and shipped briefly as a separate `batch-grill-me` skill before being folded into `grilling`. That batch default has since been dropped in favour of one question at a time, so everything built on the primitive (`grill-me`, `grill-with-docs`, `triage`, `wayfinder`) got the one-at-a-time rhythm at once. There is no `batch-grill-me` to install.

**It ran out of questions and started building.**
A confirmation gate exists precisely for this: the skill is not finished when the frontier empties, it is finished when you say the understanding is shared. Weaker and faster models still break it; this is reported most often on lower-effort or non-frontier models, which collapse "interview until shared understanding" into a couple of questions and an outline. If yours does it, the reliable fix is a line in your own `AGENTS.md` or `CLAUDE.md` telling the agent not to implement without permission.

**It answered its own questions instead of asking me.**
That is a bug in the run, not the intended behaviour, and it was the reason facts and decisions were separated in the skill's text. It shows up most when another skill runs `grilling` inside a resolve-this-ticket frame, where the surrounding task reads as licence to keep moving. The same constraint is why there is no async mode: people have asked for a variant that reads a GitHub issue and posts one consolidated decision memo, and that is a different skill, because a grilling session that nobody answers has produced the agent's opinion rather than yours.

**Can I cap the number of questions?**
No, and a cap is deliberately out of scope. Some plans need three questions and some need fifty; a fixed ceiling either truncates the hard case or feels arbitrary on the easy one. Steering in plain language is the intended control: tell it to wrap up, or stop and accept the plan where it stands. If a session is running very long, the cause is usually that the scope was too big; break the work up and grill the pieces.

**I installed `grill-me` on its own and nothing happens.**
`grill-me` is a one-line skill whose whole body is "run a `/grilling` session", so it needs this skill installed too. The same is true of `grill-with-docs`, which additionally needs [domain-modeling](../engineering/discover/domain-modeling.md). Installing the whole set avoids the problem; installing selectively means installing the primitives as well.

**`grill-with-docs` ran, but it never loaded `grilling`.**
A real and unfixed rough edge, reported across harnesses and models: a skill that names another skill does not reliably cause that skill to load, and `grill-with-docs` names two. The tell is a session that asks everything at once with no recommendations attached: that is the model improvising an interview rather than running this one. Asking the agent directly whether it loaded `grilling` and `domain-modeling` usually recovers it.

## It's working if

- A single question arrives, titled behind a `❓`, with its recommendation on a separate `➡️` line, and the agent waits for your answer before the next.
- The next question is one the previous answer just unblocked, never one it could have asked before.
- Later questions ask things the earlier ones could not have.
- It goes and looks facts up (reading files, dispatching a sub-agent) rather than asking you something it could have found out.
- Before the first question, it names the module or slice the session owns, or says the session is pure planning and exempt from the baseline.
- A question about another module's internals never lands as a design question; you get one immediate "file an issue?" yes/no, and the item ends up filed or parked.
- Priority, schedule, staffing, and acceptance never arrive as questions; an unresolved one appears as an assumption.
- The session closes by restating the out-of-scope list, each item a filed issue or an explicitly parked follow-up.
- Research running in the background does not stall the interview; only the questions that depend on it wait.
- It stops at the end and asks you to confirm the understanding is shared, instead of starting work.
- Questions arrive one at a time rather than as a numbered list.

## Where it fits

`grilling` is a **primitive**, not a step you schedule: the single source of truth for the interview technique, kept in one place so every skill that needs an interview reaches for it instead of inventing one. [grill-me](./grill-me.md) and [grill-with-docs](../engineering/discover/grill-with-docs.md) are its two user-invoked front doors, and `grill-with-docs` is where the main build chain begins, ahead of [to-spec](../engineering/ship/to-spec.md). [wayfinder](../engineering/discover/wayfinder.md) runs it to resolve decision tickets, [triage](../engineering/triage.md) to grill a vague report into a workable one, and [code-deepen](../engineering/design/code-deepen.md) to walk the tree once you have picked a candidate to deepen. When you are unsure which entry point fits, [guide](guide.md) routes you.