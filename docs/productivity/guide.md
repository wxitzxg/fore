## What it does

`guide` is the router over the skills in this repo. You describe the situation you are in (an idea you cannot start, a pile of incoming bug reports, a session that has run long), and it names the skill or the sequence of skills that fits, plus where the human decisions in that sequence sit.

It recommends and stops. It does not grill, write a spec, open a file or fire the skill it just named; what you get back is the next thing to type, and you type it. Its map walks the four stage buckets under `skills/engineering/`, discover to design to build to ship, and a skill that serves two stages is listed under each with a link back to its one physical home. It is a hand-written map of the skills in this repo rather than a scan of what you have installed, so it will not route you over your own skills or another author's.

## When to reach for it

You invoke this by typing `/guide`; the agent won't reach for it on its own.

| Your situation | What the router gives back |
| --- | --- |
| An idea, and no idea where to start | The head of the main flow, and whether the build is small enough to skip the spec |
| Bugs and requests arriving from other people | The [triage](../engineering/triage.md) on-ramp, and why tickets you generated yourself don't belong on it |
| Two skills that look interchangeable | The line between them, and it is usually one concrete test rather than a matter of taste. [grill-me](../productivity/grill-me.md) or [grill-with-docs](../engineering/discover/grill-with-docs.md) turns on whether you are in a working directory; [grill-with-docs](../engineering/discover/grill-with-docs.md) or [wayfinder](../engineering/discover/wayfinder.md) turns on whether the effort fits one session |
| A long session and a decision about the context | The ordered tree over the five options at a phase boundary |
| A skill you have already picked | Nothing useful. Invoke that skill directly. |

## Prerequisites

The router names skills; it does not install them. Everything it points at has to be installed for the recommendation to be actionable, and it only knows the promoted skills in this repo.

The tracker-dependent routes (triage, `to-spec`, `to-tickets`, `implement`) assume [setup](../engineering/ship/setup.md) has already configured an issue tracker in the repo. The router will happily recommend them before that has happened.

The design and build routes also assume `docs/architecture/baseline.md`. [fence-wright](../engineering/design/fence-wright.md) writes it after setup, and the consumers refuse to start without it.

## Flows, not skills

The word the skill gives you to think with is **flow**: a path *through* the skills, not a single one. Naming your situation places you on a flow at a step, which is a different answer from "here is the skill that matches your keywords". Six kinds of route exist, and the skill itself carries them in full:

- **The main flow**, walking the four stage buckets under `skills/engineering/`, discover to design to build to ship: the interview that sharpens the idea (discover), the design vocabulary and baseline maintenance it drives (design), the build, either one ticket at a time or the whole task graph in parallel with [implement-spec](../engineering/build/implement-spec.md), then review and [retro](../engineering/ship/retro.md), which feeds what the build taught back into the agent's environment. One branch sits inside it: the spec-and-tickets split, which only earns its cost on a multi-session build and starts only when you type `/to-spec` and `/to-tickets` yourself.
- **On-ramps**, for a situation that generates work and then merges onto the main flow: incoming bug reports ([triage](../engineering/triage.md)), something broken ([bug-diagnosis](../engineering/build/bug-diagnosis.md)), or an effort too foggy and too large to hold in one session ([wayfinder](../engineering/discover/wayfinder.md)).
- **Codebase health**, upkeep rather than feature work: [code-deepen](../engineering/design/code-deepen.md) surveys the code for deepening opportunities, and each one it finds re-enters the main flow as an idea.
- **An architecture baseline underneath**, the boundary document the design and build skills read: [fence-wright](../engineering/design/fence-wright.md) scans and refreshes it, [fence-walker](../engineering/design/fence-walker.md) records a settled positioning decision in its curated zone as a sidecar, and [mr-gate](../engineering/ship/mr-gate.md) reads it as the gate. [setup](../engineering/ship/setup.md) migrates the layout first and writes the contract.
- **Standalones**, off every flow, reached for on their own terms: the productivity cross-cutters, grilling, grill-me, research, the questionnaire, wait-what, teach, handoff, worktree, plus the writing reference for agent-facing documents.
- **A vocabulary layer underneath**, the two references the other skills pull in when the words rather than the process are the problem; both are listed under the design stage, where their words do most of their work.

## The phase boundary

The other idea it hands you is the **phase boundary**. A phase is a chunk of work inside a session (the grilling, the implementation, the QA), and the boundary between two of them is the only place the question "what do I do with this context?" belongs. Mid-phase there is nothing to decide: continue, or split what is left into subagents.

| Option | Take it when |
| --- | --- |
| **Continue** | The next phase wants this one verbatim, or you have smart zone left. It is the only move that keeps the session as a primary source, so rule it out first |
| **`/clear`** | Everything behind you is disposable. Cheapest move on the board, and one-way if you were wrong |
| **[handoff](../productivity/handoff.md)** | Something has to travel: a new harness, a new directory, a colleague, a side task forked mid-phase |
| **Subagent** | The task is scoped tightly enough to run with you away from the keyboard |
| **`/compact`** | None of the above. The default, and it lands here often |

Two of those are routinely got wrong, which is why the router carries the order rather than the list. `/handoff` reads like the general bridge between windows and is not: portability is the whole of what it buys. `/compact` is the bottom of the tree rather than the first reach, because the four questions above it are each cheaper or more precise.

## Common questions

**Isn't there just a list of the skills in the right order?**

People keep asking for one in the README. This skill is that list: it is what it exists for. A static table would say `wayfinder → to-spec → to-tickets → implement → code-review → retro` and be wrong for most situations, because the interesting parts are the branches: is there a codebase, does the build span sessions, can this question be settled by talking. The honest cost is that the router is hand-maintained and lags the repo. `/grilling` shipped long before the router named it.

**It told me half the skills aren't installed.**

A known bug, unfixed. Most of the skills the router routes you through set `disable-model-invocation: true`, which means the harness leaves them out of the skill list it injects into the agent's context. The agent reads that list as exhaustive and reports them missing. One reported session had it declare the whole spec-and-tickets flow absent and reroute to bare `/grilling` and `/tdd`. Twenty of the plugin's twenty-nine skills carry the flag, so this is the common case rather than an edge. They are installed. Type the slash command anyway, or check `.claude-plugin/plugin.json`, which is the authority on what is present.

**It described a skill's behaviour, and the skill doesn't do that.**

Also real, also unfixed. The router answers from its own one-line summary of each skill rather than from the skill. One detailed report tracked three instances in a single session, including a recommendation to skip [to-spec](../engineering/ship/to-spec.md) on the strength of the gloss "turn the thread into a spec": `to-spec/SKILL.md` was never opened. In every case it verified only after the user pushed back, and never on its own initiative. Skipping `to-spec` there cost a real seam check, and the tickets that came out undercounted the work. When the router asserts something load-bearing about another skill, ask it to open that `SKILL.md` first. The same applies to questions the map does not cover at all, such as whether to use plan mode: that answer is the model's inference, not something written down here.

**Why is it prose instead of a numbered checklist?**

A fair complaint, filed as an open issue arguing that most of the routing is deterministic and the narrative makes it hard to scan. Nothing stops you asking for the compressed form: "just give me the sequence" gets you the sequence. What the prose is carrying is the conditional half: the branches, where a human decision is expected, and where to clear or compact between steps. A flat checklist drops exactly that.

**Can it route over my own skills, or another author's?**

No. Three separate proposals have asked for a router that reads your local `skills/` directory and recommends from whatever is installed. `guide` is not that. It is a map of one set, maintained by hand, and it knows nothing about skills you wrote or installed from elsewhere.

**It told me to edit a SKILL.md.**

That advice is often correct and rarely durable. Someone asked it how to make [implement](../engineering/build/implement.md) close tickets, got told to add a line to the skill, and immediately spotted the problem: `npx skills update` overwrites the file, and the plugin install is read-only. Put standing behaviour in your own `CLAUDE.md` or `AGENTS.md`, or say it in the invocation. Prompt-level adaptations survive updates: pointing the flow at Linear instead of GitHub, or asking it which open tickets could run in parallel, are both things people do this way.

**It named a skill I don't have, or missed one I do.**

Check the changelog for a rename before assuming it is gone. `writing-great-skills` became [writing-for-agents](../productivity/writing-for-agents.md) with no alias, `to-prd` became [to-spec](../engineering/ship/to-spec.md), and `pathfinder` became [wayfinder](../engineering/discover/wayfinder.md). The 0.3.1 restructure renamed three for retrieval: `diagnosing-bugs` became [bug-diagnosis](../engineering/build/bug-diagnosis.md), `improve-codebase-architecture` became [code-deepen](../engineering/design/code-deepen.md), and `fencewright` became [fence-wright](../engineering/design/fence-wright.md). Four skills were retired outright into the skills that absorbed them: `ubiquitous-language`, `design-an-interface`, `qa` and `request-refactor-plan`, and 0.3.1 removed `prototype` outright with no replacement. The reverse case is the router's own lag, above.

## It's working if

- It ends by naming what to type and stops there, instead of starting the work itself.
- The route it gives back mentions where to clear or compact context and where you are expected to review, not just a list of skill names.
- Where two skills are close, it says which one and why the other is wrong for you.
- Any claim it makes about another skill's behaviour shows up in the trace as it reading that skill's `SKILL.md`.
- You recognise your own situation in what it hands back, rather than the nearest generic scenario.

## Where it fits

`guide` is a **standalone router** that sits over the whole set. It is never a step in a chain; it points into every chain, and it is the node the other docs pages link back to so none of them has to redraw the graph. From here you most often land on [grill-with-docs](../engineering/discover/grill-with-docs.md), the head of the main flow, or [triage](../engineering/triage.md), the on-ramp for work that arrived rather than work you started. The boundary layer it places underneath the design and build steps is [fence-wright](../engineering/design/fence-wright.md) and [fence-walker](../engineering/design/fence-walker.md).

It is a secondary source over the skills it describes. Where the router and a `SKILL.md` disagree, the `SKILL.md` is right.
