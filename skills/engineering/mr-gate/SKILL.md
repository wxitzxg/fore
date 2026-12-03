---
name: mr-gate
description: "Review another author's merge request as an architecture gate: four axes, verified blocking findings, a merge decision, and follow-up issues."
disable-model-invocation: true
---

A merge request you did not write is a **gate**, not a self-check. The author is asking for a merge decision, so the review ends in one of three answers, and every **blocking** finding survives verification before it can stop the merge.

The skill reviews the real diff in a throwaway **worktree**, judges it against the repo's architecture **baseline** and conventions, and turns everything non-blocking into **follow-up issues**.

Read [REVIEW-RUBRIC.md](REVIEW-RUBRIC.md) for the four axes and the blocking criteria. Read [OUTPUT-FORMAT.md](OUTPUT-FORMAT.md) before drafting the report.

## 1. Pin the merge request

Accept a URL, a merge request number (`!93` or `93`), or a branch name. Resolve the host from the `origin` remote (`git remote get-url origin`): GitLab uses `glab`, GitHub uses `gh`. Read the title, description, source and target branches, head SHA, commit list, existing notes, conflicts, and pipeline status.

**Done when** the title, description, head SHA, target branch, and commit list are in hand, and the host CLI has answered.

## 2. Build the review worktree

```bash
git fetch origin <source-branch> <target-branch>
git worktree add --detach <tmpdir>/mr-gate-<iid> <head-sha>
```

Run every read in that worktree. Detaching at the head SHA keeps the review pinned if the author force-pushes mid-review. Remove the worktree when the run ends.

**Done when** `git rev-parse HEAD` in the worktree equals the head SHA.

## 3. Run preflight

Compute the real increment from the merge base, not from the file list the merge request page happens to show:

```bash
base=$(git merge-base origin/<target-branch> <head-sha>)
git log "$base"..<head-sha> --oneline
git diff "$base"...<head-sha>
```

Block the review when the review itself would be invalid:

- the diff is empty
- the merge request has conflicts
- the head SHA cannot be fetched, or the worktree cannot be created
- the diff is not converged: the host's `diff_refs.base_sha` for the merge request differs from the local `git merge-base origin/<target-branch> <head-sha>`, so the page diff includes changes the source branch never made

Report `Blocked by preflight` with the exact remedy, for example "merge `origin/main` into the source branch, push, and rerun". Stop here when blocked.

Record every other preflight problem as a finding: a missing description, a failing pipeline, a formatting failure. They inform the decision without preventing the review.

**Done when** a preflight verdict is recorded.

## 4. Load the baseline

Read every source that exists, in this order:

1. `docs/architecture/baseline.md`: the curated zone first (responsibilities, non-responsibilities, seam contracts, red lines), then the derived zone (module list, dependency edges, entry points).
2. `docs/architecture/glossary.md`: the domain language.
3. `docs/architecture/adr/`: decisions that touch the changed modules.
4. `CONVENTIONS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`.
5. Legacy layout: `GLOSSARY.md`, `CONTEXT.md`, `docs/adr/`, `docs/decisions/`.

Build a **baseline slice** for the modules the diff touches: each module's responsibility and non-responsibility, its allowed dependencies and entry points, the red lines that apply, and the ADRs that bear on it.

A missing file is not an error: continue silently. A module without a baseline entry is reviewed by reading its code and public interface, and every conclusion about it is labelled **inferred** rather than **violates baseline**.

**Done when** every touched module carries either a cited baseline entry or an `inferred` label, and the relevant ADRs are listed.

## 5. Read the intent

Write the claimed intent in one sentence from the title, description, linked issues, and commit messages. When the description is empty, infer the intent from the title and commits and label it `inferred`. The intent is the yardstick for axis 4, not a reason to forgive a blocking finding.

**Done when** one sentence of claimed intent exists, with its source.

## 6. Dispatch the four axes

Start each axis sub-agent with a fresh context window. Axes 1 (architecture and placement) and 4 (intent and scope) read the full diff. Axes 2 (design and reuse) and 3 (correctness and tests) read it whole in a small merge request; above 20 changed files or 800 changed lines, group the files by module or directory and give each group its own agent.

Every brief carries the worktree path, the diff command, the baseline slice, the claimed intent, the rubric, and these rules:

- Review directly in this context.
- Cite `path:line` or baseline `path:line` on every finding.
- Name a judgement call as a judgement call.
- Propose a severity from the rubric.
- Perform the review yourself: spawn no further agents and invoke no other review skill.

**Done when** every axis has reported, every file group in axes 2 and 3 has a report, and each finding carries a citation and a proposed severity.

## 7. Verify the blocking findings

Hand every candidate blocking finding to a verifier with a fresh context window. The verifier receives the cited location, the baseline entry, and the claimed defect, then returns one of:

- `CONFIRMED`: the code and the cited rule say what the finding claims.
- `REJECTED`: the citation is wrong, the rule does not apply, or the defect is not real.
- `DOWNGRADE`: the problem is real but does not meet the blocking bar; say whether it is `should-fix` or `nit`.

The verifier brief carries the same guardrails: review directly, spawn no agents, and invoke no other review skill.

Drop every rejected finding. Apply every downgrade, then recompute the decision. `should-fix` and `nit` findings stay unverified and carry that label in the report.

**Done when** every blocking finding has a verifier verdict, and the draft contains only confirmed or downgraded findings.

## 8. Decide

Apply the decision rules in this order:

| Condition | Decision |
| --- | --- |
| Preflight blocked the review | `Blocked by preflight` |
| At least one `CONFIRMED` blocking finding | `Request changes` |
| No blocking findings | `Approve` |

A blocking finding stays blocking when the author is senior or the deadline is tight. A preference without a cited rule or a concrete failure path is never blocking; the rubric files it as `nit`.

**Done when** the decision follows from the verified findings, and the report says which rule produced it.

## 9. Draft the report and the follow-up issues

Follow [OUTPUT-FORMAT.md](OUTPUT-FORMAT.md). The draft opens with the decision, groups findings by axis, and gives every finding evidence, why it matters, and a fix. It closes with an ordered fix plan for the blocking items.

Group the `should-fix` and `nit` findings into **follow-up issues** by module or theme, with one issue per theme and a checklist of lines inside it. A pre-existing problem the review surfaces but the merge request does not touch belongs in a follow-up issue too, never in the blocking list.

**Done when** the report draft and the proposed issue list are ready for the user to read.

## 10. Confirm, publish, and clean up

Show the draft and the proposed issues. Publish only after the user confirms.

Follow the publication checklist in [OUTPUT-FORMAT.md](OUTPUT-FORMAT.md) when the user confirms. For a re-review, follow the same file's re-review rules. Whether the result is published or declined, remove the review worktree before the run ends.

**Done when** the result is published or explicitly declined, and the worktree is removed.

## The gate's rules

- A blocking finding cites a baseline entry, an ADR, a documented convention, or a concrete failure path. Anything else is `should-fix` or `nit`.
- A merge request that redefines a module's responsibility, entry points, allowed dependencies, seam contract, or red line carries a matching `docs/architecture/baseline.md` diff. A redefinition without one is blocking.
- The baseline itself is read-only. When it is stale, silent, or contradicted by pre-existing code, report the gap; the architecture scan that produces it is the remedy, not this review.
- The gate ends at a decision and a draft. Editing the branch, pushing, and merging stay with the author and the user.
- Write the report in the language the user is using; keep identifiers, paths, and code in English.