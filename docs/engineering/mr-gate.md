## What it does

`mr-gate` puts a merge request through a **gate** and returns a decision. In review mode it reads the real diff in a throwaway worktree, judges it against the repo's architecture **baseline** and conventions along four axes, verifies every **blocking** finding with a fresh reviewer, and then says `Request changes`, `Approve`, `Blocked by preflight`, or `Refused` when the baseline is missing.

When the baseline is missing it returns `Refused` instead: no axis runs, because there is nothing to judge against. The baseline is read in the order the contract at `docs/agents/architecture.md` fixes: the curated zone first, because it states what each module is meant to be, then the derived zone, because it states the machine-scanned current shape. A module with no curated entry is reviewed from its code and public interface, and its conclusions are labelled `inferred`. A baseline that is stale about pre-existing code is reported as a gap, not a blocker. A change that redefines a module's positioning, entry point, dependency, seam contract, or red line without a matching baseline diff is blocking.

This is a **gate**, not a self-check. The author needs an answer, so the skill must rank findings into blocking and non-blocking, and it must publish the blocking ones with evidence the author can act on. Non-blocking findings do not disappear: they become follow-up issues grouped by module.

A request whose target matches `release/*` takes the **guard mode** instead, and it never reaches the axes. The repo's release merge tool (`tools/release-merge`) is the single source of truth: the skill runs its dry-run for the verdict, runs it again to merge on a pass, and ends in `Merged`, `Rejected by gate`, or `Blocked by preflight`. Guard mode re-implements no check and reviews no code. Release picks are already-reviewed mainline code, and the accident class worth catching is wrong commits, which the tool's rules catch mechanically.

## When to reach for it

You invoke this by typing `/mr-gate`; the agent will not reach for it on its own.

Reach for review mode when you own the architecture of a repo and someone else's merge request has to be accepted or sent back. Reach for guard mode when a merge has to land in a `release/*` branch and the merge itself must pass the release rules. The boundaries against the closest siblings:

| Situation | Reach for |
| --- | --- |
| You wrote the change and want to know whether it is built right and is the right thing | [code-review](./code-review.md) |
| You are the architecture owner and a merge request from another author needs a decision | `mr-gate` |
| A merge into a `release/*` branch must pass the release rules, and then merge | `mr-gate` (guard mode) |
| The whole codebase has drifted, not one merge request | [improve-codebase-architecture](./improve-codebase-architecture.md) |
| You need to open the request itself, with closing references | [submit](./submit.md) |

The mode follows the target branch: a `release/*` target takes guard mode unless you ask for a review of that request.

## Prerequisites

A local clone with a working `origin`, and the host CLI (`glab` for GitLab, `gh` for GitHub). The review mode fetches the source branch, detaches a worktree at the head SHA, and keeps your main checkout untouched. Guard mode needs no worktree; it needs the repo's `tools/release-merge` in the checkout.

The skill requires `docs/architecture/baseline.md`, and it refuses to run without it: it points at `/setup` when legacy documents exist, and at `/fence-wright` on a fresh repo. The project conventions (`CONVENTIONS.md`, `CODING_STANDARDS.md`, or `CONTRIBUTING.md`) sharpen the review when they exist, but the baseline is the hard gate. Guard mode reads none of these: its rules come from the tool.

## The four axes

| Axis | Question it answers |
| --- | --- |
| Architecture and placement | Does the change keep each module the module it was, in the layer that owns it, along the dependencies the baseline allows? |
| Design and reuse | Is this the simplest design that fits the repository's existing capabilities, or another copy of something already there? |
| Correctness and tests | Does it work when the happy path does not, and do the tests exercise the real contract? |
| Intent and scope | Does the diff deliver what it claims, and nothing else? |

Preflight sits before the axes and guards one thing: whether the review is trustworthy. A stale diff, a conflict, or a head SHA that cannot be fetched blocks the run. A missing description or a failing pipeline does not; it becomes a finding.

## The guard mode

The guard path is short: pin the request down to a numeric iid, locate `tools/release-merge`, run it with `--dry-run`, and run it again without the flag on a pass. The tool's mechanical rules (an `opened` request, a `release/*` target, a non-`main` source, the source rebased on the target tip, no `main`-history commits in the range) appear in its output, and that output is the verdict; the skill adds no check and proposes no workaround around its own gate.

The dry-run passing merges without a second question. Naming the request when you invoke the skill is the go signal, and the machine gate, not a re-read of the verdict, is what stands between the call and the merge. A failed dry-run stops before any merge, so the only runs that end in `Merged` are the ones whose checks all passed at merge time, because the tool re-checks every rule there too.

## Verified blocking, published advice

The review draws a hard line between a finding and a verified finding. Every candidate blocking item goes back to a fresh reviewer with the cited location and the claimed rule. The reviewer returns `CONFIRMED`, `REJECTED`, or `DOWNGRADE`; rejected items leave the report, downgraded items become `should-fix` or `nit`, and the decision is recomputed. That verification pass is what makes a public rejection defensible.

`should-fix` and `nit` items do not live in the merge request comment as a wall of bullets. The skill groups them by module or theme into follow-up issues, which you review alongside the draft note. Nothing is posted and no issue is created until you confirm.

## Common questions

**How is this different from `/code-review`?**

`/code-review` is the author's self-check along Standards and Spec, and it deliberately refuses to rank findings across axes or name a winner. `mr-gate` is the opposite stance: you are reviewing someone else's work, so it must produce a decision, separate blocking from non-blocking, and verify the blocking items before publishing. Use `code-review` on your own branch; use `mr-gate` on a request that needs an approval decision.

**What if the repo has no architecture baseline?**

The skill refuses to review. The baseline is the gate, so without `docs/architecture/baseline.md` there is no reference for module positioning and no trustworthy decision. The run is reported as `Refused`, a fourth outcome, not as an `Approve`, a `Request changes`, or a `Blocked by preflight`. The refusal names the next command: `/setup` when legacy documents (`GLOSSARY.md`, `CONTEXT.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`) exist, or `/fence-wright` on a fresh repo. The skill reads the new layout only and never falls back to a legacy path. Once the baseline exists, a module with no curated entry is still reviewed from its code and public interface, and its conclusions are labelled `inferred`; a stale baseline entry about pre-existing code is a reported gap, not a blocker.

**Why does guard mode merge without asking me again?**

The review mode publishes nothing until you confirm, and guard mode looks like it breaks that rule. It does not: the confirmation in review mode guards *your judgement* over the sub-agents', and in guard mode there is no judgement to guard, only machine checks. The point of invoking the guard on a specific request is to merge it if the checks pass; a second prompt would re-ask a question the checks have already answered. A failure stops the run before the merge, so nothing merges on a maybe.

**What if the repo has no `tools/release-merge`?**

Guard mode ends in `Blocked by preflight`. The whole point of the mode is that one tool owns the rules, so a missing tool blocks the run rather than sending the skill off to re-implement the checks with drift between the skill and the script as the price.

**Can it review a GitHub pull request?**

Yes. The host is resolved from `git remote -v`: GitLab uses `glab`, GitHub uses `gh`. The review itself runs against the worktree with plain git, so the host only supplies the merge request metadata and the later comment. The review works on GitHub, but the guard path does not: the tool it delegates to speaks to GitLab, so a non-GitLab remote ends in `Blocked by preflight`.

**Will it post the review without asking me?**

No. It drafts the summary note and the follow-up issues first, and publishes only after you confirm. Posting under your name is the point where your judgement, not the sub-agents', is the final word. The guard's merge is the one exception, and the previous question covers why.

## It's working if

- A stale diff stops at preflight, before any axis agent runs, and the report names the merge command that fixes it.
- A missing `docs/architecture/baseline.md` returns `Refused` before any axis runs, and names `/setup` or `/fence-wright` according to whether legacy documents exist.
- The report opens with `Refused` when the baseline is missing, and otherwise with `Request changes`, `Approve`, or `Blocked by preflight`, never with a list of findings.
- Every blocking finding cites a curated baseline entry, an ADR line, or a concrete failure path, and carries a verifier verdict.
- A module with no curated entry is reviewed from its code and interface and labelled `inferred`, never given a fabricated entry.
- A baseline that is stale about pre-existing code appears under `Baseline gaps`, clearly marked non-blocking, and does not change the decision.
- A change that redefines positioning, an entry point, a dependency, a seam contract, or a red line without a matching baseline diff is blocking.
- `should-fix` and `nit` items arrive as a small number of follow-up issues grouped by module, not as a long comment.
- Nothing appears on the merge request before you confirm the draft.
- A `release/*` request ends in `Merged` with the gate checks shown, or stops with `Rejected by gate` quoting the failed rule, and never merges silently.
- The temporary worktree is gone after the run, and your main checkout never moved.

## Where it fits

`mr-gate` is a **standalone gate**, outside the build chain. The build flow produces a branch and [submit](./submit.md) opens the request; `mr-gate` is what you run when that request needs a decision, a review decision in review mode or a pass through the release rules in guard mode.

Its neighbours: [code-review](./code-review.md) is the author-side review of the same diff, [improve-codebase-architecture](./improve-codebase-architecture.md) is the whole-codebase survey rather than one request, and the separate architecture baseline scan that writes `docs/architecture/baseline.md` produces the baseline this skill cites. For which skill fits a situation, [guide](./guide.md) is the router over the whole set.
