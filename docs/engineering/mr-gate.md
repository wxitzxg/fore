## What it does

`mr-gate` reviews a merge request you did not write and returns a merge decision. It reads the real diff in a throwaway worktree, judges it against the repo's architecture **baseline** and conventions along four axes, verifies every **blocking** finding with a fresh reviewer, and then says `Request changes`, `Approve`, or `Blocked by preflight`. When the baseline is missing it returns `Refused` instead: no axis runs, because there is nothing to judge against.

The baseline is read in the order the contract at `docs/agents/architecture.md` fixes: the curated zone first, because it states what each module is meant to be, then the derived zone, because it states the machine-scanned current shape. A module with no curated entry is reviewed from its code and public interface, and its conclusions are labelled `inferred`. A baseline that is stale about pre-existing code is reported as a gap, not a blocker. A change that redefines a module's positioning, entry point, dependency, seam contract, or red line without a matching baseline diff is blocking.

This is a **gate**, not a self-check. The author needs an answer, so the skill must rank findings into blocking and non-blocking, and it must publish the blocking ones with evidence the author can act on. Non-blocking findings do not disappear: they become follow-up issues grouped by module.

## When to reach for it

You invoke this by typing `/mr-gate`; the agent will not reach for it on its own.

Reach for it when you own the architecture of a repo and someone else's merge request has to be accepted or sent back. The boundary against its closest sibling:

| Situation | Reach for |
| --- | --- |
| You wrote the change and want to know whether it is built right and is the right thing | [code-review](./code-review.md) |
| You are the architecture owner and a merge request from another author needs a decision | `mr-gate` |
| The whole codebase has drifted, not one merge request | [improve-codebase-architecture](./improve-codebase-architecture.md) |
| You need to open the request itself, with closing references | [submit](./submit.md) |

## Prerequisites

A local clone with a working `origin`, and the host CLI (`glab` for GitLab, `gh` for GitHub). The skill fetches the source branch, detaches a worktree at the head SHA, and keeps your main checkout untouched.

The skill requires `docs/architecture/baseline.md`, and it refuses to run without it: it points at `/setup` when legacy documents exist, and at `/fencewright` on a fresh repo. The project conventions (`CONVENTIONS.md`, `CODING_STANDARDS.md`, or `CONTRIBUTING.md`) sharpen the review when they exist, but the baseline is the hard gate.

## The four axes

| Axis | Question it answers |
| --- | --- |
| Architecture and placement | Does the change keep each module the module it was, in the layer that owns it, along the dependencies the baseline allows? |
| Design and reuse | Is this the simplest design that fits the repository's existing capabilities, or another copy of something already there? |
| Correctness and tests | Does it work when the happy path does not, and do the tests exercise the real contract? |
| Intent and scope | Does the diff deliver what it claims, and nothing else? |

Preflight sits before the axes and guards one thing: whether the review is trustworthy. A stale diff, a conflict, or a head SHA that cannot be fetched blocks the run. A missing description or a failing pipeline does not; it becomes a finding.

## Verified blocking, published advice

The skill draws a hard line between a finding and a verified finding. Every candidate blocking item goes back to a fresh reviewer with the cited location and the claimed rule. The reviewer returns `CONFIRMED`, `REJECTED`, or `DOWNGRADE`; rejected items leave the report, downgraded items become `should-fix` or `nit`, and the decision is recomputed. That verification pass is what makes a public rejection defensible.

`should-fix` and `nit` items do not live in the merge request comment as a wall of bullets. The skill groups them by module or theme into follow-up issues, which you review alongside the draft note. Nothing is posted and no issue is created until you confirm.

## Common questions

**How is this different from `/code-review`?**

`/code-review` is the author's self-check along Standards and Spec, and it deliberately refuses to rank findings across axes or name a winner. `mr-gate` is the opposite stance: you are reviewing someone else's work, so it must produce a decision, separate blocking from non-blocking, and verify the blocking items before publishing. Use `code-review` on your own branch; use `mr-gate` on a request that needs an approval decision.

**What if the repo has no architecture baseline?**

The skill refuses to review. The baseline is the gate, so without `docs/architecture/baseline.md` there is no reference for module positioning and no trustworthy decision. The run is reported as `Refused`, a fourth outcome, not as an `Approve`, a `Request changes`, or a `Blocked by preflight`. The refusal names the next command: `/setup` when legacy documents (`GLOSSARY.md`, `CONTEXT.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`) exist, or `/fencewright` on a fresh repo. The skill reads the new layout only and never falls back to a legacy path. Once the baseline exists, a module with no curated entry is still reviewed from its code and public interface, and its conclusions are labelled `inferred`; a stale baseline entry about pre-existing code is a reported gap, not a blocker.

**Can it review a GitHub pull request?**

Yes. The host is resolved from `git remote -v`: GitLab uses `glab`, GitHub uses `gh`. The review itself runs against the worktree with plain git, so the host only supplies the merge request metadata and the later comment.

**Will it post the review without asking me?**

No. It drafts the summary note and the follow-up issues first, and publishes only after you confirm. Posting under your name is the point where your judgement, not the sub-agents', is the final word.

## It's working if

- A stale diff stops at preflight, before any axis agent runs, and the report names the merge command that fixes it.
- A missing `docs/architecture/baseline.md` returns `Refused` before any axis runs, and names `/setup` or `/fencewright` according to whether legacy documents exist.
- The report opens with `Refused` when the baseline is missing, and otherwise with `Request changes`, `Approve`, or `Blocked by preflight`, never with a list of findings.
- Every blocking finding cites a curated baseline entry, an ADR line, or a concrete failure path, and carries a verifier verdict.
- A module with no curated entry is reviewed from its code and interface and labelled `inferred`, never given a fabricated entry.
- A baseline that is stale about pre-existing code appears under `Baseline gaps`, clearly marked non-blocking, and does not change the decision.
- A change that redefines positioning, an entry point, a dependency, a seam contract, or a red line without a matching baseline diff is blocking.
- `should-fix` and `nit` items arrive as a small number of follow-up issues grouped by module, not as a long comment.
- Nothing appears on the merge request before you confirm the draft.
- The temporary worktree is gone after the run, and your main checkout never moved.

## Where it fits

`mr-gate` is a **standalone architecture gate**, outside the build chain. The build flow produces a branch and [submit](./submit.md) opens the request; `mr-gate` is what you run when that request is not yours and the architecture has to hold.

Its neighbours: [code-review](./code-review.md) is the author-side review of the same diff, [improve-codebase-architecture](./improve-codebase-architecture.md) is the whole-codebase survey rather than one request, and the separate architecture baseline scan that writes `docs/architecture/baseline.md` produces the baseline this skill cites. For which skill fits a situation, [guide](./guide.md) is the router over the whole set.