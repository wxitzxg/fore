---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Ask **one question at a time**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Pick the next frontier question, give your recommended answer, and wait for the user to answer before asking the next one. Never batch several questions into a single message.

Format a question like so:

```
❓ **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each answer reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next question. A question whose answer depends on another question still open belongs to a _later_ moment, not now.

Finding _facts_ is your job, never the user's. When a question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the next answerable question now. The _decisions_ are the user's: put each to them and wait.

**Hold the scope boundary.** Before the first question, settle the session's scope on two axes.

The **horizontal** axis is the one module or slice the design tree may grow inside. Name it before the first question. A planning or decision session that names no module boundary says so and is exempt from the architecture baseline. The moment the session declares one, the baseline is required. Read `docs/agents/architecture.md` for the baseline's path, read order, and gate, then the module's curated entry, its allowed dependencies and entry points, and the global red lines. There is no verbal fallback: when the baseline is missing, stop and point at `/setup` for legacy documents or `/fence-wright` on a fresh repo.

When a frontier question crosses that boundary, sort it before asking:

| The question | Where it goes |
| --- | --- |
| A fact about how the other module already works | Look it up like any other fact: in the repo, the baseline, or a fresh-context sub-agent. Never ask the user. |
| A seam decision this module must make: which existing capability it consumes, what it assumes at the boundary | Ask it here. The seam must sit on a dependency the baseline allows, consume the other module through an entry point the baseline lists, and cross none of the global red lines. |
| A decision that would change or extend the other module: its internals, what it offers next | Do not grill it. Ask an immediate plain yes/no outside the question format: file an issue in the repository that owns that module? A yes files it now in the repository named by the module's `Cross-repo owner` entry in the baseline, through that repo's tracker, with a short title and enough context to triage later; when the entry is absent or `unknown`, fall back to the current repository's tracker (`docs/agents/issue-tracker.md`). A no parks it as an explicit follow-up. Either way the decision is not made here: record the assumption this design takes at the boundary and continue. |

The **vertical** axis is the development design layer. Declare that this session works there. Management decisions are settled inputs: whether the work happens, its priority, schedule, staffing and ownership, and business acceptance. Never ask one. When a management decision is genuinely unresolved, record it as a **pending precondition** with an explicit assumption, and continue the design without asking the question and without filing an issue.

The **out-of-scope list** holds what leaves the horizontal boundary: filed issues and parked follow-ups. Show it whenever it grows, and restate it when the session closes. Every item is either an issue already filed or a follow-up the user explicitly parked, never a question left hanging here. Pending preconditions stay with the design's assumptions, not on this list.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding. That confirmation covers the restated out-of-scope list too.