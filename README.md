# fore

Spec-driven development skills for coding agents. Forethought first, then move fore.

fore is a fork of [mattpocock/skills](https://github.com/mattpocock/skills) (MIT License). It keeps the same small, composable skills and rebrands the bundle as its own plugin, shipped through the `wxitzxg` marketplace.

Developing real applications is hard. Approaches like GSD, BMAD, and Spec-Kit try to help by owning the process. But while doing so, they take away your control and make bugs in the process hard to resolve.

These skills are designed to be small, easy to adapt, and composable. They work with any model. Hack around with them. Make them your own.

## Installation (30-second setup)

Two ways in, two philosophies. The **Claude Code plugin** installs your pick of two bundles as a managed, read-only set that updates when the marketplace updates, so you subscribe rather than fork. **skills.sh** copies editable skill files into your project, so you can hack on them and make them your own. Pick one: installing both leaves you with every skill twice.

### 1. Get the skills

<details>
<summary><strong>Claude Code</strong></summary>

Add the marketplace once:

```
/plugin marketplace add wxitzxg/fore
```

Then install one of the two plugins. The core set, exactly four skills (grilling, guide, research, wait-what):

```
/plugin install fore-core@wxitzxg
```

Or the full set, the core plus the whole spec-driven engineering pipeline:

```
/plugin install fore@wxitzxg
```

The two overlap: installing both gives you the core skills twice. Pick one.

Or from the shell:

```bash
claude plugin marketplace add wxitzxg/fore
claude plugin install fore-core@wxitzxg
```

```bash
claude plugin marketplace add wxitzxg/fore
claude plugin install fore@wxitzxg
```

</details>

<details>
<summary><strong>Codex, and other agents</strong></summary>

```bash
npx skills@latest add wxitzxg/fore
```

Pick the skills you want, and which coding agents to install them on. **The installer lets you choose which skills to take, so make sure `setup` is one of them.**

</details>

<details>
<summary><strong>For tinkerers</strong></summary>

Use the same installer, on any agent, including Claude Code:

```bash
npx skills@latest add wxitzxg/fore
```

It writes the skills into your repo as ordinary files you own and can edit. Nothing updates behind your back; pull the latest changes when you want them with `npx skills update`.

</details>

### 2. Run `/setup`

In your agent, run it once per repo. It will:

- Ask you which issue tracker you want to use (GitHub, GitLab, local files, or anything else you describe)
- Ask you what labels you apply to tickets when you triage them (`/triage` uses labels)
- Ask you where you want to save any docs we create

### 3. You are ready to go.

## Why These Skills Exist

They target common failure modes when building software with coding agents.

### #1: The Agent Didn't Do What I Want

> "No-one knows exactly what they want"
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem**. The most common failure mode in software development is misalignment. You think the dev knows what you want. Then you see what they built, and you realize it did not understand you at all.

This is just the same in the AI age. There is a communication gap between you and the agent. The fix for this is a **grilling session**: getting the agent to ask you detailed questions about what you are building.

**The Fix** is to use:

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md): for non-code uses
- [`/grill-with-docs`](./skills/engineering/discover/grill-with-docs/SKILL.md): same as [`/grill-me`](./skills/productivity/grill-me/SKILL.md), but adds more goodies (see below)

They help you align with the agent before you get started, and think deeply about the change you are making. Use them every time you want to make a change.

### #2: The Agent Is Way Too Verbose

> With a ubiquitous language, conversations among developers and expressions of the code are all derived from the same domain model.
>
> Eric Evans, [Domain-Driven-Design](https://www.amazon.com/dp/0321125215)

**The Problem**: At the start of a project, devs and the people they are building the software for (the domain experts) are usually speaking different languages.

The same tension appears with agents. Agents are usually dropped into a project and asked to figure out the jargon as they go. So they use 20 words where 1 will do.

**The Fix** for this is a shared language. It is a document that helps agents decode the jargon used in the project.

<details>
<summary>
Example
</summary>

Here is an example [glossary](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md) (still named `CONTEXT.md` at that pinned commit, from before the upstream rename of the convention), from the upstream author's `course-video-manager` repo. Which one is easier to read?

- **BEFORE**: "There's a problem when a lesson inside a section of a course is made 'real' (i.e. given a spot in the file system)"
- **AFTER**: "There's a problem with the materialization cascade"

This concision pays off session after session.

</details>

This is built into [`/grill-with-docs`](./skills/engineering/discover/grill-with-docs/SKILL.md). It is a grilling session, but it also helps you build a shared language with the AI, and document hard-to-explain decisions in ADRs.

> [!TIP]
> A shared language has many other benefits than reducing verbosity:
>
> - **Variables, functions and files are named consistently**, using the shared language
> - As a result, the **codebase is easier to navigate** for the agent
> - The agent also **spends fewer tokens on thinking**, because it has access to a more concise language

### #3: The Code Doesn't Work

> "Always take small, deliberate steps. The rate of feedback is your speed limit. Never take on a task that is too big."
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem**: You and the agent are aligned on what to build, but the code it produces still does not work.

Without feedback on how the code it produces actually runs, the agent is flying blind.

**The Fix**: You need the usual tranche of feedback loops: static types, browser access, and automated tests.

For automated tests, a red-green-refactor loop is critical. The agent writes a failing test first, then makes it pass. This gives a consistent level of feedback that results in far better code.

The **[`/tdd`](./skills/engineering/build/tdd/SKILL.md)** skill slots into any project. It encourages red-green-refactor and gives the agent plenty of guidance on what makes good and bad tests.

For debugging, **[`/bug-diagnosis`](./skills/engineering/build/bug-diagnosis/SKILL.md)** wraps best debugging practices into a disciplined loop, gated phase by phase.

### #4: We Built A Ball Of Mud

> "Invest in the design of the system every day."
>
> Kent Beck, [Extreme Programming Explained](https://www.amazon.com/dp/0321278658)

> "The best modules are deep. They allow a lot of functionality to be accessed through a simple interface."
>
> John Ousterhout, [A Philosophy Of Software Design](https://www.amazon.com/dp/173210221X)

**The Problem**: Most apps built with agents are complex and hard to change. Because agents can radically speed up coding, they also accelerate software entropy. Codebases get more complex at an unprecedented rate.

**The Fix** is caring about the design of the code.

This is built in to every layer of these skills:

- [`/to-spec`](./skills/engineering/ship/to-spec/SKILL.md) quizzes you about which modules you are touching before creating a spec

And crucially, [`/code-deepen`](./skills/engineering/design/code-deepen/SKILL.md) surveys a codebase for deepening opportunities and hands you the candidates. It is a survey, not a rescue: on a genuinely old codebase it will find real candidates, but it will not untangle the mud for you.

### Summary

Software engineering fundamentals matter more than ever. These skills condense those fundamentals into repeatable practices for spec-driven development with an agent.

## Reference

The skills split two ways. **Domain** first: the engineering pipeline versus the non-code daily tools in productivity. Then, inside engineering, **workflow stage**: discover (work out what to build), design (shape the answer), build (make it real), ship (land it), with [triage](./skills/engineering/triage/SKILL.md) at the bucket root as the on-ramp for work that arrived rather than work you started. Within each group they split again on who can invoke them: **User-invoked** skills are reachable only when you type them (e.g. `/grill-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you or reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

Skills that span stages appear under more than one stage with a link to their single physical home: the grill family and `research` live in `productivity/`, and `grill-with-docs` lives in `discover/`.

### Engineering

Skills for code work, walked end to end by the [guide](./skills/productivity/guide/SKILL.md) router.

#### Discover

**User-invoked**

- **[grill-with-docs](./skills/engineering/discover/grill-with-docs/SKILL.md)**: Grilling session that builds your project's domain model, sharpening terminology and updating `docs/architecture/glossary.md` and ADRs inline.
- **[wayfinder](./skills/engineering/discover/wayfinder/SKILL.md)**: Plan a huge chunk of work, more than one agent session can hold, as a shared map of decision tickets on the issue tracker, and resolve them one at a time until the way to the destination is clear.

**Model-invoked**

- **[domain-modeling](./skills/engineering/discover/domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model: challenge terms against the glossary, stress-test with edge-case scenarios, and update `docs/architecture/glossary.md` and ADRs inline.

Cross-stage tools this stage keeps at hand, physically in [productivity](./skills/productivity/README.md): [grilling](./skills/productivity/grilling/SKILL.md), the interview primitive under both grills, and [research](./skills/productivity/research/SKILL.md), background-agent reading legwork.

#### Design

**User-invoked**

- **[code-deepen](./skills/engineering/design/code-deepen/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[fence-wright](./skills/engineering/design/fence-wright/SKILL.md)**: Scan a Maven multi-module repo and write or refresh `docs/architecture/baseline.md`: machine-derived structure plus human-confirmed module boundaries. Run once, then again after module structure changes.

**Model-invoked**

- **[codebase-design](./skills/engineering/design/codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface.
- **[fence-walker](./skills/engineering/design/fence-walker/SKILL.md)**: Record a positioning decision the conversation has settled into the curated zone of `docs/architecture/baseline.md`, and write nothing when no decision lands. Loaded as a sidecar by the design and build skills.

Cross-stage tools this stage keeps at hand: [grill-with-docs](./skills/engineering/discover/grill-with-docs/SKILL.md), physically in `discover/`, where most decisions about what a module is meant to be get made, plus [grilling](./skills/productivity/grilling/SKILL.md) and [research](./skills/productivity/research/SKILL.md) as above.

#### Build

**User-invoked**

- **[implement](./skills/engineering/build/implement/SKILL.md)**: Build the work described by a spec or set of tickets, driving `/tdd` at pre-agreed seams and closing out with `/code-review` before committing.
- **[implement-spec](./skills/engineering/build/implement-spec/SKILL.md)**: Implement a whole spec on one integration branch. Works the tickets as a task graph, running implementer subagents across the ready frontier for maximum concurrency, then closes out with `/code-review`.

**Model-invoked**

- **[tdd](./skills/engineering/build/tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[bug-diagnosis](./skills/engineering/build/bug-diagnosis/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug, then minimise, hypothesise, instrument, fix, and regression-test.

#### Ship

**User-invoked**

- **[setup](./skills/engineering/ship/setup/SKILL.md)**: Configure this repo for the engineering skills (issue tracker, triage labels, architecture doc layout). Run once per repo before using the other engineering skills.
- **[to-spec](./skills/engineering/ship/to-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker. No interview, just synthesizes what you have already discussed.
- **[to-tickets](./skills/engineering/ship/to-tickets/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, written as text in a local file, or as native blocking links on a real tracker.
- **[submit](./skills/engineering/ship/submit/SKILL.md)**: Push the current branch and open a pull request or merge request whose body closes the linked issues; on a dual-track repo (a `develop` on origin) the gate asks main or develop, and after the link it sweeps leftover ticket worktrees. Run by hand after implement, in the same session.
- **[mr-gate](./skills/engineering/ship/mr-gate/SKILL.md)**: Merge-request gate in two modes: a four-axis architecture review for another author's request (verified blocking findings, decision, follow-up issues), and a release guard that runs the repo's merge tool over a `release/*` target and merges on a pass.
- **[retro](./skills/engineering/ship/retro/SKILL.md)**: Suggest improvements to the coding agent's environment (navigation, automated checks, coding standards, steering files, tooling) after a session, most severe first.

**Model-invoked**

- **[code-review](./skills/engineering/ship/code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents so neither pollutes the other.

**Bucket root**

- **[triage](./skills/engineering/triage/SKILL.md)** (User-invoked): Move issues through a state machine of triage roles.

### Productivity

General workflow tools, not code-specific, including the four skills the `fore-core` plugin ships: `grilling`, `guide`, `research`, `wait-what`.

**User-invoked**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[guide](./skills/productivity/guide/SKILL.md)**: Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[handoff](./skills/productivity/handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[teach](./skills/productivity/teach/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**: Turn a decision you cannot answer alone into a Markdown questionnaire for the one person who can, filled in async, or together over a meeting. It grills you about the send (who it is for, what you need back), not the subject.
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**: Fire this the moment a message does not land. The agent re-pitches it with the context you are missing, in plain English, using your `docs/architecture/glossary.md` vocabulary.
- **[worktree](./skills/productivity/worktree/SKILL.md)**: Open a git worktree, naming it from what you are about to do.

**Model-invoked**

- **[grilling](./skills/productivity/grilling/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved. The reusable interview primitive behind `grill-me`, `grill-with-docs`, `triage`, `wayfinder` and `code-deepen`.
- **[research](./skills/productivity/research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.

## Attribution

fore is derived from [mattpocock/skills](https://github.com/mattpocock/skills), Copyright (c) 2026 Matt Pocock, distributed under the MIT License. See [LICENSE](./LICENSE) for the full text. Modifications and the fore branding are Copyright (c) 2026 wxitzxg.
