---
name: mr-gate
description: "Merge-request gate in two modes: review another author's work along four axes, or guard a release/* target through the repo's merge tool to a verified merge."
disable-model-invocation: true
---

A merge request handed to this skill is a **gate**. In **review** mode, a request from another author is judged along four axes: it ends in `Request changes`, `Approve`, `Blocked by preflight`, or `Refused` when the baseline is missing, and every **blocking** finding is verified before it stops the merge. Everything non-blocking becomes a **follow-up issue**. The review gate ends at a decision and a draft; editing, pushing, and merging stay with the author and the user.

In **guard** mode, a request whose target matches `release/*` ends in `Merged`, `Rejected by gate`, or `Blocked by preflight`: no axes, no agents, and no worktree, the repo's release merge tool runs the checks, and a pass ends in the merge itself. Read [GUARD-MODE.md](GUARD-MODE.md) when the target matches and the user did not ask for a review.

Read [REVIEW-RUBRIC.md](REVIEW-RUBRIC.md) for the axes and blocking criteria. Read [OUTPUT-FORMAT.md](OUTPUT-FORMAT.md) before drafting.

## 1. Pin the request

Accept a URL, `!93`, `93`, or a branch. Resolve the host from `origin` (`git remote get-url origin`): `glab` for GitLab, `gh` for GitHub. Read the title, description, source and target branches, head SHA, commits, notes, conflicts, and pipeline.

**Done when** title, description, head SHA, target branch, and commits are in hand.

## 2. Build the worktree

```bash
git fetch origin <source-branch> <target-branch>
git worktree add --detach <tmpdir>/mr-gate-<iid> <head-sha>
```

Run every read there. Remove it when the run ends.

**Done when** `git rev-parse HEAD` equals the head SHA.

## 3. Preflight

```bash
base=$(git merge-base origin/<target-branch> <head-sha>)
git log "$base"..<head-sha> --oneline
git diff "$base"...<head-sha>
```

Stop with `Blocked by preflight` and the exact remedy when the review is invalid: empty diff, conflicts, unfetchable head or worktree, or a non-converged diff (the host's `diff_refs.base_sha` differs from the local merge base).

A missing description, a failing pipeline, and a formatting failure are findings, not blockers.

**Done when** a preflight verdict is recorded.

## 4. Load context

When `docs/architecture/baseline.md` is missing from the worktree, **refuse the review**: stop before dispatching the axes, read no legacy path, and name the baseline as the missing gate. Point at `/setup` when legacy documents (`GLOSSARY.md`, `CONTEXT.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`) exist, and at `/fence-wright` on a fresh repo. A missing baseline is not an `Approve`, a `Request changes`, or a `Blocked by preflight`; it is a refusal to review.

Read `docs/agents/architecture.md` first. It is the single source for the layout and the read order, including the multi-context glossary map. Then read the sources it names: the baseline (curated zone first, then derived), the glossary or the glossary the map names, the ADRs, and the conventions. Parse the baseline against `docs/agents/baseline-format.md`, the schema the contract names, and do not invent a second schema. Do not fall back to a legacy path.

Build the **baseline slice** for the touched modules: responsibility, positioning, non-responsibility, allowed and forbidden dependencies, entry points, seam contracts, red lines, relevant ADRs. A module without an entry is reviewed from its code and public interface, and its conclusions are labelled **inferred**.

Record a baseline that is stale about pre-existing code as a **gap**, never a blocking finding. When the diff redefines a module's positioning, entry point, dependency, seam contract, or red line and `docs/architecture/baseline.md` has no matching change, that is **blocking**.

Write the claimed intent in one sentence from the title, description, linked issues, and commits. An empty description makes the intent `inferred`.

**Done when** the baseline gate passed, every touched module has a cited entry or an `inferred` label, every stale pre-existing fact is recorded as a gap, and the intent has a source.

## 5. Dispatch the axes

Start each axis agent with a fresh context. Axes 1 (architecture and placement) and 4 (intent and scope) read the full diff. Axes 2 (design and reuse) and 3 (correctness and tests) read it whole when small; above 20 files or 800 changed lines, group by module or directory and give each group its own agent.

Each brief carries the worktree path, diff command, baseline slice, intent, and the rubric. Each finding cites `path:line`; judgement calls are named; a severity is proposed. The agent reviews directly, spawns no agents, and invokes no other review skill.

**Done when** every axis and every file group has reported.

## 6. Verify blocking findings

Each candidate blocking finding goes to a fresh verifier with the cited location, the baseline line, and the claimed defect. It returns `CONFIRMED`, `REJECTED`, or `DOWNGRADE` (to `should-fix` or `nit`). The verifier reviews directly, spawns no agents, and invokes no other review skill.

Drop rejected findings, apply downgrades, and recompute the decision. `should-fix` and `nit` stay unverified.

**Done when** every blocking finding has a verdict, and the draft holds only confirmed or downgraded findings.

## 7. Decide

| Condition | Decision |
| --- | --- |
| Preflight blocked the review | `Blocked by preflight` |
| At least one confirmed blocking finding | `Request changes` |
| No blocking findings | `Approve` |

A blocking finding cites a baseline entry, an ADR, a documented convention, or a concrete failure path. A redefinition of positioning, an entry point, a dependency, a seam contract, or a red line is blocking even when the old baseline entry is thin or absent, because the change needs a matching baseline diff. A preference is `should-fix` or `nit`; seniority and deadlines do not soften a blocking finding.

**Done when** the decision follows from the verified findings, and the report names the rule that produced it.

## 8. Draft

Follow [OUTPUT-FORMAT.md](OUTPUT-FORMAT.md): decision first, findings by axis with evidence, why, and fix, then an ordered fix plan for the blocking items. Group `should-fix` and `nit` findings into follow-up issues by module or theme; a pre-existing problem goes to an issue or a baseline gap, never the blocking list.

**Done when** the draft note and the proposed issue list are ready to read.

## 9. Publish

Show the draft and the issues. Publish after the user confirms, following the publication checklist in OUTPUT-FORMAT.md. A re-review follows the same file's re-review rules. Remove the worktree whether the result is published or declined.

**Done when** the result is published or explicitly declined, and the worktree is removed.