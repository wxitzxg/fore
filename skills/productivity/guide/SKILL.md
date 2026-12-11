---
name: guide
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Guide

You don't remember every skill, so ask the guide.

Before stating what a skill does or recommending a step be skipped, read that skill's SKILL.md: the summaries here are for orientation only.

A **flow** is a path through the skills. Most paths run along one **main flow**, and two **on-ramps** merge onto it. Everything else is standalone, a vocabulary layer that runs underneath, or the architecture baseline that bounds the work.

## The main flow: idea → ship

The route most work travels. You have an idea and want it built.

1. **`/grill-with-docs`** sharpens the idea by interview. Start here whenever you are **working in a working directory**: it's stateful, retaining what it learns in `docs/architecture/glossary.md` and ADRs. (No working directory? Use `/grill-me` instead, covered under Standalone. Both run the same `/grilling` primitive; `grill-with-docs` is the one that leaves a paper trail, which makes it the better of the two whenever a repo is there to leave it in.) It loads `/fence-walker` alongside the interview, so a decision about what a module is meant to be lands in the architecture baseline as it settles. When the grilling frontier empties, `/grill-with-docs` runs its explicit close. The agent states a closing classification with reasons, **you** choose the branch, and you can overrule the classification. The agent only recommends; it never picks `/implement` or `/to-spec` for you.
2. **Branch: can you settle every question in conversation?** If a question needs a runnable answer (state, business logic, a UI you have to see), detour through a prototype, bridged by **`/handoff`** in both directions (a prototype lives in its own directory, which is exactly what `/handoff` is for; see Phase boundaries):
   - **`/handoff`** out, then open a fresh session against that file,
   - **`/prototype`** to answer the question with throwaway code,
   - **`/handoff`** back what you learned, and reference it from the original idea thread.
3. **Branch: is this a multi-session build?**
   - **Yes** → the grill-with-docs close prints two manual prompts; nothing runs automatically. Before clearing context, you type **`/to-spec`**, then **`/to-tickets`**:
     - The spec issue carries only the `spec` label.
     - Every task ticket is a sub-issue of the spec issue, labeled `ready-for-agent`, declaring its **blocking edges**.
     - One integration acceptance ticket is blocked by every terminal ticket, read-only verifies the spec, and closes it when it passes.
     - On a local tracker that is one file per ticket under `.scratch/<feature>/issues/`, the acceptance ticket numbered last, worked blockers-first by hand. On a real tracker the edges are native blocking links, so any ticket whose blockers are done can be grabbed.

     Then work the tickets one of two ways:
     - Work **`/implement`** per ticket, then **`/submit`** before **`/clear`ing context between each one. Each ticket is self-contained, so after submit has opened its request the context is disposable.
     - **`/implement-spec`** for the whole spec in one run. It reads the tickets as a **task graph**, runs implementer subagents across the ready **frontier** in parallel, and lands everything on one **integration branch**, where you then run `/submit` (step 4) to push it and open the request. Reach for it when you'd rather orchestrate the build than drive each ticket yourself.
   - **No** → **`/implement`** right here, in the same context window.

   Either way, the code gets built by driving **`/tdd`** (one red-green slice at a time) and closes out with **`/code-review`**, a two-axis review (Standards + Spec) of the diff. `/implement` runs both per ticket; `/implement-spec`'s implementers each drive `/tdd`, and it runs one `/code-review` over the integration branch. Reach for **`/tdd`** on its own when you just want to build a concrete behaviour test-first without a full spec, and **`/code-review`** on its own whenever you want to review a branch or PR against a fixed point.

4. **`/submit`** ships the committed work. You invoke it yourself, in the same session and before clearing context: that session is how it knows which tickets the branch implements. It pushes the branch to origin and opens one pull request on GitHub or merge request on GitLab, writing the body itself (the smallest visual that shows the change, before/after evidence that it works, and a one-way or two-way door call) plus closing references for the linked tickets. The flow ends with **you merging the request by hand**, at which point the tracker closes the linked issues. Nothing merges automatically, and implement itself never pushes or opens a request.

5. **`/retro`** closes the loop. After a build, and especially one that went sideways, it looks back over the session and suggests changes to the agent's **environment**, not the code: navigation pointers, automated checks, the coding standards `/code-review` enforces, steering files, tooling. Mechanical mistakes become deterministic checks; judgement calls become coding standards. The next build then starts from a better environment.

### Context hygiene

Keep steps 1–3 in **one unbroken context window** (don't compact or clear until after `/to-tickets`) so the grilling, spec, and tickets all build on the same thinking. Each `/implement` then starts fresh, working from the ticket, and `/submit` runs inside that same implement session before its context is cleared. Run `/retro` in the session it's looking back on, before you clear; after clearing, point it at that session's log instead.

The limit on this is the **smart zone**: the window (~150k tokens on state-of-the-art models) within which the model still reasons sharply. If a session approaches it before `/to-tickets`, don't push on degraded; `/compact` at the nearest phase boundary and carry on (see Phase boundaries).

## On-ramps

A starting situation that generates work, then merges onto the main flow.

- **Bugs and requests piling up** → **`/triage`**. It moves issues through triage roles and produces agent-ready issues, which **`/implement`** later picks up.

  Triage is only for issues **you didn't create**: bug reports, incoming feature requests, anything that arrives raw. Tickets that `/to-tickets` produced are already agent-ready, so **don't triage them**.

- **Something's broken** → **`/diagnosing-bugs`**. For the hard ones: the bug that resists a first glance, the intermittent flake, the regression that crept in between two known-good states. It refuses to theorise until it has a **tight feedback loop** (one command that already goes red on *this* bug), then fixes with a regression test. Once the fix is in, run **`/retro`** in the same session to ask what would have prevented the bug; where the real finding is that there's no good seam to lock it down, that's a job for **`/improve-codebase-architecture`**.

- **A huge, foggy effort: a greenfield project or a huge feature build, too big for one session** → **`/wayfinder`**, the most cognitively demanding flow here. When the way from here to the destination isn't visible yet, it charts a **shared map** of **decision tickets** on the issue tracker and resolves them one at a time, producing **decisions, not deliverables**, until the fog is pushed back and the way is clear. Where **`/grill-with-docs`** sharpens an idea you can hold in one session, wayfinder is for the idea you can't, and it's slower and denser, so save it for exactly that, never a well-scoped feature.

  When the map clears, **it hands off, it doesn't build**: it stops and tells you to run **`/to-spec`** yourself, which collapses the map's linked decisions into a buildable plan, followed by `/to-tickets`, `/implement`, and `/submit` as usual. Looping the map straight into `/implement` skips that collapse and throws the linked detail away, so going straight to `/implement` is your call and only when the effort turned out genuinely small.

## Codebase health

Not feature work, just upkeep.

- **`/improve-codebase-architecture`** runs whenever you have a spare moment to keep the codebase good for agents to operate in. It surfaces **deepening opportunities**; picking one _generates an idea_ you can take into the main flow at `/grill-with-docs`. It's the survey that finds the candidates; **`/codebase-design`** (below) is the bench you design the chosen one on.

## Architecture baseline

Every design and build skill reads one boundary document, `docs/architecture/baseline.md`. Two skills maintain it, and they split the file by who owns each zone:

- **`/fence-wright`** is the **run-once or periodic maintenance** skill. Run it once after `/setup`, then again when modules or dependencies change. It scans the repo for modules, dependency edges, and entry points, replaces the machine-derived zone, reports drift, and drafts curated entries for you to confirm. A rescan never overwrites a curated entry.
- **`/fence-walker`** is a **model-invoked sidecar** loaded by `/grill-with-docs`, `/implement`, and `/implement-spec`. When the conversation settles a decision about what a module is meant to be, it writes that field into the curated zone; when no decision lands, it writes nothing. It never touches the derived zone.

How they sit against the rest:

- **`/setup`** runs before either. It migrates legacy architecture documents into `docs/architecture/` and writes `docs/agents/architecture.md`, the consumer contract. `/fence-wright` refuses while an unmigrated legacy layout still exists.
- **`/mr-gate`** consumes the baseline and refuses to review without it. It reads the curated zone first, then the derived zone, and cites entries in its decision. It never writes the baseline.
- **`/domain-modeling`** writes the sibling documents, the glossary and the ADRs. `fence-walker` writes the baseline's curated zone, not those files.
- **`/grilling`** needs the baseline only once a session declares a module boundary. A pure planning or decision session is exempt.
- **`/grill-with-docs`** is the main-flow step that loads the sidecar. `/implement` and `/implement-spec` load it too, so a decision made during a build still lands.

## Vocabulary underneath

Two model-invoked references that run *beneath* the other skills, each the single source of truth for its vocabulary. Reach for them directly when the **words**, not the process, are the problem; or let the skills above pull them in.

- **`/domain-modeling`**: sharpen the project's *domain* language: challenge a fuzzy term, resolve an overloaded word ("account" doing three jobs), record a hard-to-reverse decision as an ADR. It's the active discipline `/grill-with-docs` drives to keep `docs/architecture/glossary.md` a clean glossary.
- **`/codebase-design`** is the deep-module vocabulary (module, interface, depth, seam, adapter, leverage, locality) for designing a module's *shape*: a lot of behaviour behind a small interface at a clean seam. `/tdd` and `/improve-codebase-architecture` both speak it.

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the implementation, the QA. At the **boundary** between two of them you have five options, and picking between them is the fuzziest decision in this whole map:

- **Continue**: stay put. Costs nothing, loses nothing.
- **`/clear`**: empty the window, when nothing here matters to what's next.
- **`/handoff`** writes a portable markdown file. Narrow: only for a **new harness**, a **new directory**, a **colleague**, or forking a side task **mid-phase**. What it buys is portability.
- **Subagent**: send a tightly-scoped task to its own window and get a report back.
- **`/compact`** compresses this context and seeds a fresh session with it. The **default**, at the bottom of the tree rather than the first reach.

Read [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) for the ordered tree: the five questions, the reasoning behind each branch, and why the primary-source cost makes **Continue** the one to rule out first. Make the decision **at** a boundary; mid-phase, continue or split the rest into subagents.

## Standalone

Off the main flow entirely.

- **`/grill-me`**: the same relentless interview as `/grill-with-docs`, but **stateless**: it saves nothing locally and builds no `docs/architecture/glossary.md`. Reach for it when you are **not working in a working directory** (sharpening a plan, a design, a piece of writing, anything with no repo under it). If you are in a working directory, use `/grill-with-docs` instead: it runs the same interview and leaves a paper trail, so it is strictly the better one.
- **`/grilling`** is the interview primitive itself: one question at a time, the frontier, facts are the agent's job and decisions are yours. `/grill-me` and `/grill-with-docs` are the two named ways in, and `/triage`, `/wayfinder` and `/improve-codebase-architecture` all run it internally. Reach for it directly only when you want the interview with no wrapper around it. A pure planning session needs no baseline; the moment the session declares a module boundary, it needs `docs/architecture/baseline.md` and stops without one.
- **`/prototype`** is a small, throwaway program that answers one design question: does this state model feel right, or what should this UI look like. Throwaway is a constraint on how the code is written, not a promise to destroy it: the answer folds into the real code, and the prototype itself is kept as a **primary source** on a `prototype/<name>` branch out of main, pointed at from the implementation issue. It's the detour in step 2 of the main flow, but reach for it any time a design question is hard to settle on paper.
- **`/research`**: delegate reading legwork to a **background agent**: it investigates a question against **primary sources**, then leaves a cited Markdown file in the repo. Keep working while it reads. The file it produces is something to take *into* the main flow at `/grill-with-docs`, since research feeds the thinking rather than replacing it.
- **`/to-questionnaire`** comes in when the thing blocking you isn't in your head or the codebase but in **someone else's**, and it writes them a questionnaire to fill in. It's the inverse of `/grill-me`: instead of interviewing you about the subject, it interviews you about the **send** (who it's going to, what you need back) and aims the questions at the gap. What comes back is material for `/grill-with-docs` or `/to-spec`.
- **`/wizard`** is for the steps only a **human** can take: provisioning infrastructure, setting up credentials or CI secrets, clicking through an unfamiliar third-party dashboard, running a one-off migration or cutover. It generates an interactive bash script that opens each URL, captures each value, and writes it into `.env` and GitHub secrets, so the procedure stops being something you re-explain to an agent every time. Model-invoked, so the agent reaches for it the moment it hits a wall only you can pass. If the agent could just do it itself, it should; this is for where a human is genuinely in the loop.
- **`/wait-what`** is the corrective for a message that didn't land. Use it mid-conversation, inside any other skill, and the agent re-pitches what it just said with the context you were missing, in plain English, using the `docs/architecture/glossary.md` vocabulary. It works after the fact; `/grill-with-docs` is the upfront cure, because a shared language agreed early is what stops the jargon arriving at all.
- **`/teach`**: learn a concept over multiple sessions, using the current directory as a stateful workspace.
- **`/writing-for-agents`** is the reference for writing documents agents consume: skills, AGENTS.md, pointed-at docs.
- **`/worktree`**: open a git worktree, an isolated copy of the repo on its own branch, named from what you're about to do rather than a fixed template. Reach for it when you want a clean room for a task without touching the working checkout.
- **`/mr-gate`** reviews a merge request from **another author** as an **architecture gate**: four axes (architecture and placement, design and reuse, correctness and tests, intent and scope), verified blocking findings, and one of four decisions; it refuses without `docs/architecture/baseline.md` and cites that baseline's entries in its findings. It is the counterpart to `/code-review`: that one is your own self-check, this one is the gate on work you did not write. Everything non-blocking becomes a follow-up issue. A request targeting `release/*` takes the **guard** path instead: no axes, the repo's release merge tool runs the checks, and a pass ends in the merge itself.

## Precondition

**`/setup`**: run before your first engineering flow to configure the issue tracker, triage labels, and doc layout the other skills assume. Custom issue trackers also work.

Then run **`/fence-wright`** once to write `docs/architecture/baseline.md`. Every design and build skill below refuses to start without it, and `/fence-wright` refuses first if `/setup` has not migrated a legacy architecture layout.
