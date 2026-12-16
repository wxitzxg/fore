# Engineering

Skills for daily code work, organized along the idea-to-ship pipeline. The bucket splits into four workflow stages: `discover/` (work out what to build), `design/` (shape the answer), `build/` (make it real), `ship/` (land it). [triage](./triage/SKILL.md) sits at the bucket root, off the flow: it is the on-ramp for work that arrived rather than work you started.

**User-invoked** skills are reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`). **Model-invoked** skills are model- or user-reachable (rich trigger phrasing so the model can reach for them).

## Discover

Work out what to build.

**User-invoked**

- **[grill-with-docs](./discover/grill-with-docs/SKILL.md)**: Grilling session that also builds your project's domain model, sharpening terminology and updating `docs/architecture/glossary.md` and ADRs inline.
- **[wayfinder](./discover/wayfinder/SKILL.md)**: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on the issue tracker, resolved one at a time until the way to the destination is clear.

**Model-invoked**

- **[domain-modeling](./discover/domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model by challenging terms, stress-testing with scenarios, and updating `docs/architecture/glossary.md` and ADRs inline.

Cross-stage tools this stage keeps at hand, physically in [productivity](../productivity/README.md): [grilling](../productivity/grilling/SKILL.md), the interview primitive under both grills, and [research](../productivity/research/SKILL.md), background-agent reading legwork.

## Design

Shape the answer, and keep the codebase worth building in.

**User-invoked**

- **[code-deepen](./design/code-deepen/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[fence-wright](./design/fence-wright/SKILL.md)**: Scan a Maven multi-module repo and write or refresh `docs/architecture/baseline.md`: machine-derived structure plus human-confirmed module boundaries. Run once, then again after module structure changes.

**Model-invoked**

- **[codebase-design](./design/codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: small interfaces, clean seams, testable through the interface.
- **[fence-walker](./design/fence-walker/SKILL.md)**: Record a positioning decision the conversation has settled into the curated zone of `docs/architecture/baseline.md`, and write nothing when no decision lands. Loaded as a sidecar by the design and build skills.

Cross-stage tools this stage keeps at hand: [grill-with-docs](./discover/grill-with-docs/SKILL.md), physically in `discover/`, where most decisions about what a module is meant to be get made, plus [grilling](../productivity/grilling/SKILL.md) and [research](../productivity/research/SKILL.md) as above.

## Build

Make it real.

**User-invoked**

- **[implement](./build/implement/SKILL.md)**: Build the work described by a spec or set of tickets, driving `/tdd` at pre-agreed seams and closing out with `/code-review` before committing.
- **[implement-spec](./build/implement-spec/SKILL.md)**: Implement a whole spec on one integration branch. Works the tickets as a task graph, running implementer subagents across the ready frontier for maximum concurrency, then closes out with `/code-review`.

**Model-invoked**

- **[tdd](./build/tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[bug-diagnosis](./build/bug-diagnosis/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug, then minimise, hypothesise, instrument, fix, and regression-test.

## Ship

Land it.

**User-invoked**

- **[setup](./ship/setup/SKILL.md)**: Configure this repo for the engineering skills (issue tracker, triage labels, architecture doc layout). Run once per repo.
- **[to-spec](./ship/to-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker.
- **[to-tickets](./ship/to-tickets/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, whether as text in a local file or as native blocking links on a real tracker.
- **[submit](./ship/submit/SKILL.md)**: Push the current branch and open a pull request or merge request whose body closes the linked issues; on a dual-track repo (a `develop` on origin) the gate asks main or develop, and after the link it sweeps leftover ticket worktrees. Run by hand after implement, in the same session.
- **[mr-gate](./ship/mr-gate/SKILL.md)**: Merge-request gate in two modes: a four-axis architecture review for another author's request (verified blocking findings, decision, follow-up issues), and a release guard that runs the repo's merge tool over a `release/*` target and merges on a pass.
- **[retro](./ship/retro/SKILL.md)**: Suggest improvements to the coding agent's environment (navigation, automated checks, coding standards, steering files, tooling) after a session, most severe first.

**Model-invoked**

- **[code-review](./ship/code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents.

## Bucket root

**User-invoked**

- **[triage](./triage/SKILL.md)**: Move issues through a state machine of triage roles.
