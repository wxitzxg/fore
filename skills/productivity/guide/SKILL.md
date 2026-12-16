---
name: guide
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Guide

You don't remember every skill, so ask the guide.

Before stating what a skill does or recommending a step be skipped, read that skill's SKILL.md: the summaries here are for orientation only.

The engineering skills live in four stage buckets under `skills/engineering/`: **discover** (work out what to build), **design** (shape the answer), **build** (make it real), **ship** (land it). The **main flow** walks all four in order. A skill that serves more than one stage is listed under each of them, and every link resolves to the single directory the skill physically lives in. Everything off the flow is **standalone**, mostly under `skills/productivity/`, the home of the non-pipeline skills, including the cross-cutters that stage sections borrow.

## The main flow: discover → design → build → ship

The route most work travels. You have an idea and want it built.

### 1. Discover: work out what to build

The stage that turns an idea into something sharpened enough to design.

- **[grill-with-docs](../../engineering/discover/grill-with-docs/SKILL.md)** sharpens the idea by interview. Start here whenever you are **working in a working directory**: it's stateful, retaining what it learns in `docs/architecture/glossary.md` and ADRs. (No working directory? Use [grill-me](../grill-me/SKILL.md) instead, covered under Standalone.) It loads **fence-walker** (Design, below) alongside the interview, so a decision about what a module is meant to be lands in the architecture baseline as it settles. It also holds the session's scope boundary: the module or slice is named before the first question, a frontier question that crosses it is sorted before asking (facts looked up, seam decisions grilled against the baseline, changes to the other module filed as an issue instead of grilled), management decisions are never asked and become pending preconditions when unresolved, and the out-of-scope list is restated at the close. When the grilling frontier empties, it runs its explicit close: the agent states a closing classification with reasons, **you** choose the branch, and you can overrule the classification. The agent only recommends; it never picks `/to-spec` or `/implement` for you.
- **[wayfinder](../../engineering/discover/wayfinder/SKILL.md)** is the discover step for the effort you can't hold in one session: a greenfield project or a huge feature build. When the way from here to the destination isn't visible yet, it charts a **shared map** of **decision tickets** on the issue tracker and resolves them one at a time, producing **decisions, not deliverables**, until the fog is pushed back. It's slower and denser than the interview, so save it for exactly that, never a well-scoped feature. When the map clears, **it hands off, it doesn't build**: run **`/to-spec`** yourself (Ship, below) to collapse the map's linked decisions into a buildable plan. Looping the map straight into `/implement` skips that collapse and throws the linked detail away.

Cross-stage tools this stage keeps at hand. Each is listed under more than one stage; the link points at its single physical home.

- **[grilling](../grilling/SKILL.md)**, physically in `productivity/`, is the interview primitive itself: one question at a time, the frontier, facts are the agent's job and decisions are yours. It runs under `grill-with-docs` and `grill-me`, and `/triage`, `/wayfinder` and `/code-deepen` all run it internally. Reach for it directly only when you want the interview with no wrapper around it. It carries no mechanism of its own: scope boundaries and the baseline gate live in the wrappers, so `grill-with-docs` requires `docs/architecture/baseline.md` before the first question while bare `grilling` never stops for one.
- **[research](../research/SKILL.md)**, physically in `productivity/`, delegates reading legwork to a **background agent**: it investigates a question against **primary sources**, then leaves a cited Markdown file in the repo. Keep working while it reads. The file it produces is material to take *into* the interview, since research feeds the thinking rather than replacing it.

### 2. Design: shape the answer

The stage that decides what the thing should be, and keeps the codebase worth building in.

- **[domain-modeling](../../engineering/discover/domain-modeling/SKILL.md)**: sharpen the project's *domain* language: challenge a fuzzy term, resolve an overloaded word ("account" doing three jobs), record a hard-to-reverse decision as an ADR. It's the active discipline the interview drives to keep `docs/architecture/glossary.md` a clean glossary.
- **[codebase-design](../../engineering/design/codebase-design/SKILL.md)** is the deep-module vocabulary (module, interface, depth, seam, adapter, leverage, locality) for designing a module's *shape*: a lot of behaviour behind a small interface at a clean seam. `/tdd` and `/code-deepen` both speak it.
- **[code-deepen](../../engineering/design/code-deepen/SKILL.md)** runs whenever you have a spare moment to keep the codebase good for agents to operate in. It surfaces **deepening opportunities**; picking one _generates an idea_ you can take back into Discover. It's the survey that finds the candidates; `codebase-design` is the bench you design the chosen one on.
- **[fence-wright](../../engineering/design/fence-wright/SKILL.md)** is the **run-once or periodic maintenance** skill for the architecture baseline. Run it once after `/setup`, then again when modules or dependencies change. It scans the repo for modules, dependency edges, and entry points, replaces the machine-derived zone, reports drift, and drafts curated entries for you to confirm. A rescan never overwrites a curated entry.
- **[fence-walker](../../engineering/design/fence-walker/SKILL.md)** is a **model-invoked sidecar** loaded by the interview and by the build skills. When the conversation settles a decision about what a module is meant to be, it writes that field into the curated zone; when no decision lands, it writes nothing. It never touches the derived zone. How it sits against the rest: `/setup` migrates the layout before any of this starts, `/mr-gate` (Ship) reads the baseline and cites its entries, and `/domain-modeling` writes the sibling documents, the glossary and the ADRs, not the baseline itself.

Cross-stage tools this stage keeps at hand (each listed under more than one stage; the link points at its single physical home):

- **[grill-with-docs](../../engineering/discover/grill-with-docs/SKILL.md)**, physically in `engineering/discover/`, is where most decisions about what a module is meant to be get made and recorded: the interview is a design activity as much as a discovery one.
- **[grilling](../grilling/SKILL.md)**, physically in `productivity/`, is the engine under that interview; a design session that declares a module boundary needs the baseline, so the primitive stops without one.
- **[research](../research/SKILL.md)**, physically in `productivity/`, answers the design questions primary sources can settle before the code commits to an answer.

### 3. Build: make it real

**Branch: is this a multi-session build?**

- **Yes** → the interview's close prints two manual prompts; nothing runs automatically. Before clearing context, you type **`/to-spec`**, then **`/to-tickets`** (both physically in `ship/`, see below), then work the tickets one of two ways:
  - Work **`/implement`** per ticket, then **`/submit`** before **`/clear`ing context between each one. Each ticket is self-contained, so after submit has opened its request the context is disposable.
  - **`/implement-spec`** for the whole spec in one run, landing everything on one integration branch for a single `/submit`.
- **No** → **`/implement`** right here, in the same context window.

- **[implement](../../engineering/build/implement/SKILL.md)** builds a ticket, or a directly-grilled idea that never needed one. It drives **[tdd](../../engineering/build/tdd/SKILL.md)** (one red-green slice at a time) and closes out with **[code-review](../../engineering/ship/code-review/SKILL.md)**, a two-axis review (Standards + Spec) of the diff. It never pushes or opens a request; Ship does that.
- **[implement-spec](../../engineering/build/implement-spec/SKILL.md)** reads the tickets as a **task graph**, runs implementer subagents across the ready **frontier** in parallel, and lands everything on one **integration branch**, where you then run `/submit`. Its implementers each drive `/tdd`, and it runs one `/code-review` over the integration branch. Reach for it when you'd rather orchestrate the build than drive each ticket yourself.
- **[tdd](../../engineering/build/tdd/SKILL.md)** on its own when you just want to build a concrete behaviour test-first without a full spec.
- **[code-review](../../engineering/ship/code-review/SKILL.md)** on its own whenever you want to review a branch or PR against a fixed point.
- **[bug-diagnosis](../../engineering/build/bug-diagnosis/SKILL.md)** is the build-stage on-ramp for something broken: the bug that resists a first glance, the intermittent flake, the regression that crept in between two known-good states. It refuses to theorise until it has a **tight feedback loop** (one command that already goes red on *this* bug), then fixes with a regression test. Once the fix is in, run **`/retro`** in the same session to ask what would have prevented the bug; where the real finding is that there's no good seam to lock it down, that's a job for `/code-deepen` (Design).

### 4. Ship: land it

- **[to-spec](../../engineering/ship/to-spec/SKILL.md)** turns the conversation into a spec and publishes it to the issue tracker. The spec issue carries only the `spec` label.
- **[to-tickets](../../engineering/ship/to-tickets/SKILL.md)** breaks the spec into tickets, each labeled `ready-for-agent` and declaring its **blocking edges**. One integration acceptance ticket is blocked by every terminal ticket, read-only verifies the spec, and closes it when it passes. On a local tracker that is one file per ticket under `.scratch/<feature>/issues/`, the acceptance ticket numbered last, worked blockers-first by hand; on a real tracker the edges are native blocking links, so any ticket whose blockers are done can be grabbed.
- **[submit](../../engineering/ship/submit/SKILL.md)** ships the committed work. You invoke it yourself, in the same session and before clearing context: that session is how it knows which tickets the branch implements. It pushes the branch to origin and opens one pull request on GitHub or merge request on GitLab, asking at the gate which base to target when the repo runs a second track (`develop` exists on origin beside the default branch). It writes the body itself (a Type/Track/Repos metadata line, the smallest visual that shows the change, before/after evidence plus a reviewer check, and a one-way or two-way door call) plus closing references for the linked tickets, then sweeps the session's other ticket worktrees and branches (the request's source stays) and lands back on the base branch with a reminder that **`/retro`** ends the loop. The flow ends with **you merging the request by hand**, at which point the tracker closes the linked issues. Nothing merges automatically.
- **[mr-gate](../../engineering/ship/mr-gate/SKILL.md)** reviews a request from **another author** as an **architecture gate**: four axes (architecture and placement, design and reuse, correctness and tests, intent and scope), verified blocking findings, and one of four decisions; it refuses without `docs/architecture/baseline.md` and cites that baseline's entries in its findings. Everything non-blocking becomes a follow-up issue. A request targeting `release/*` takes the **guard** path instead: no axes, the repo's release merge tool runs the checks, and a pass ends in the merge itself. It is the counterpart to `/code-review`: that one is your own self-check, this one is the gate on work you did not write.
- **[retro](../../engineering/ship/retro/SKILL.md)** closes the loop. After a build, and especially one that went sideways, it looks back over the session and suggests changes to the agent's **environment**, not the code: navigation pointers, automated checks, the coding standards `/code-review` enforces, steering files, tooling. Mechanical mistakes become deterministic checks; judgement calls become coding standards. The next build then starts from a better environment.

### On-ramps

A starting situation that generates work, then merges onto the main flow.

- **Bugs and requests piling up** → **[triage](../../engineering/triage/SKILL.md)**, physically at the root of `engineering/`. It moves issues through triage roles and produces agent-ready issues, which **`/implement`** later picks up.

  Triage is only for issues **you didn't create**: bug reports, incoming feature requests, anything that arrives raw. Tickets that `/to-tickets` produced are already agent-ready, so **don't triage them**.

  Something already broken rather than reported → **`/bug-diagnosis`** (Build).

## Context hygiene

Keep Discover through `/to-tickets` in **one unbroken context window** (don't compact or clear until after `/to-tickets`) so the grilling, spec, and tickets all build on the same thinking. Each `/implement` then starts fresh, working from the ticket, and `/submit` runs inside that same implement session before its context is cleared. Run `/retro` in the session it's looking back on, before you clear; after clearing, point it at that session's log instead.

The limit on this is the **smart zone**: the window (~150k tokens on state-of-the-art models) within which the model still reasons sharply. If a session approaches it before `/to-tickets`, don't push on degraded; `/compact` at the nearest phase boundary and carry on (see Phase boundaries).

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the implementation, the QA. At the **boundary** between two of them you have five options, and picking between them is the fuzziest decision in this whole map:

- **Continue**: stay put. Costs nothing, loses nothing.
- **`/clear`**: empty the window, when nothing here matters to what's next.
- **[handoff](../handoff/SKILL.md)** writes a portable markdown file. Narrow: only for a **new harness**, a **new directory**, a **colleague**, or forking a side task **mid-phase**. What it buys is portability.
- **Subagent**: send a tightly-scoped task to its own window and get a report back.
- **`/compact`** compresses this context and seeds a fresh session with it. The **default**, at the bottom of the tree rather than the first reach.

Read [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) for the ordered tree: the five questions, the reasoning behind each branch, and why the primary-source cost makes **Continue** the one to rule out first. Make the decision **at** a boundary; mid-phase, continue or split the rest into subagents.

## Standalone

Off the main flow entirely, all physically under `productivity/` unless noted.

- **[grill-me](../grill-me/SKILL.md)**: the same relentless interview as `grill-with-docs`, but **stateless**: it saves nothing locally and builds no `docs/architecture/glossary.md`. Reach for it when you are **not working in a working directory** (sharpening a plan, a design, a piece of writing, anything with no repo under it). If you are in a working directory, use `/grill-with-docs` instead: it runs the same interview and leaves a paper trail, so it is strictly the better one.
- **[grilling](../grilling/SKILL.md)**: the interview primitive, cross-listed under Discover and Design above; listed again here because it is reachable on its own terms, with no wrapper.
- **[research](../research/SKILL.md)**: the background-agent reading legwork, cross-listed under Discover and Design above; listed again here because a research run is just as often its own errand, with nothing to feed into.
- **[to-questionnaire](../to-questionnaire/SKILL.md)** comes in when the thing blocking you isn't in your head or the codebase but in **someone else's**, and it writes them a questionnaire to fill in. It's the inverse of `/grill-me`: instead of interviewing you about the subject, it interviews you about the **send** (who it's going to, what you need back) and aims the questions at the gap. What comes back is material for `/grill-with-docs` or `/to-spec`.
- **[guide](./SKILL.md)**: this router. You are reading it; come back whenever you can't remember which skill fits, and it walks you to the stage your situation starts from.
- **[wait-what](../wait-what/SKILL.md)** is the corrective for a message that didn't land. Use it mid-conversation, inside any other skill, and the agent re-pitches what it just said with the context you were missing, in plain English, using the `docs/architecture/glossary.md` vocabulary. It works after the fact; `/grill-with-docs` is the upfront cure, because a shared language agreed early is what stops the jargon arriving at all.
- **[teach](../teach/SKILL.md)**: learn a concept over multiple sessions, using the current directory as a stateful workspace.
- **[writing-for-agents](../writing-for-agents/SKILL.md)** is the reference for writing documents agents consume: skills, AGENTS.md, pointed-at docs.
- **[worktree](../worktree/SKILL.md)**: open a git worktree, an isolated copy of the repo on its own branch, named from what you're about to do rather than a fixed template. Reach for it when you want a clean room for a task without touching the working checkout.
- **[handoff](../handoff/SKILL.md)**: the portable handoff document, one of the five moves at a phase boundary (see above); listed again here because it earns its keep off-flow too, handing work to a colleague or a new harness.

## Precondition

**[setup](../../engineering/ship/setup/SKILL.md)**, physically in `ship/`: run before your first engineering flow to configure the issue tracker, triage labels, and doc layout the other skills assume. Custom issue trackers also work.

Then run **[fence-wright](../../engineering/design/fence-wright/SKILL.md)** once to write `docs/architecture/baseline.md`. Every design and build skill refuses to start without it, and `/fence-wright` refuses first if `/setup` has not migrated a legacy architecture layout.
