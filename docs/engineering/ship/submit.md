## What it does

`submit` pushes the current branch to `origin`, opens one pull request on GitHub or merge request on GitLab, prints the link, sweeps the session's leftover ticket worktrees and branches, lands back on the base branch, then reminds you once that [retro](./retro.md) closes the loop in this session before context clears. It writes the body itself (a metadata line, Summary, Verification, Merge Danger) and appends `Closes #<n>` references so that merging the request by hand closes the linked issues on the tracker.

You drive every irreversible step. Submit never merges, never waits on checks, and never force pushes. It closes exactly the issues you pick in the gate, and nothing else: arguments and session context supply candidates, and branch-name digits are listed but only close when you pick them. The sweep after the request opens deletes only local ticket worktrees and branches that are not the request's source; the source branch and its worktree stay until you merge.

## When to reach for it

You invoke this by typing `/submit`, and the agent will not reach for it on its own.

Run it in the same session that just ran implement, before clearing or compacting context: that session is how submit knows which tickets the branch implements.

| Your situation | Reach for |
| --- | --- |
| Implement finished and committed; push, open the request, link the issues | `submit` |
| The request already exists and you need its link | Run submit again; it returns the link without duplicating |
| Review comments came back on an open request | No fore skill covers this yet |
| Nothing is committed yet | [implement](../build/implement.md) |

## Prerequisites

- **A configured tracker.** Submit reads `docs/agents/issue-tracker.md` (written by [setup](./setup.md)) to pick GitHub or GitLab, falling back to the origin hostname. A local markdown tracker or an unidentifiable remote fails fast and points you at setup, because a code host cannot close markdown files under `.scratch/`.
- **Work on a reviewable branch.** Neither a dirty tree nor the default branch stops submit outright. Both become options in the single gate: a dirty tree gets a `Commit the session's changes` option, and a default branch gets `Worktree` (preferred) or `New branch`, so never fix state and rerun; committing straight to the default branch still bypasses review, so the gate moves the work before the commit.
- The platform CLI: `gh` for GitHub, `glab` for GitLab, authenticated against the origin host.

## How it finds the issues

The linked issues are resolved in a fixed order of confidence:

1. Explicit arguments to `/submit` (numbers or URLs).
2. This implement session's context: one ticket, a ticket set, or a spec.
3. Digits in the branch name, carried forward as a suggested candidate you settle at the gate.
4. Nothing at all: no candidate, and you type one through `Other` or the `/submit` args rather than the skill guessing.

Before any network write you get one gate, a single `AskUserQuestion` that covers every decision in one turn: commit the dirty work, land on the right branch, name the request (the proposed title versus `Type my own`), pick the base when the repo runs a dual-track model (see below), pick the issues to close (none or each candidate), and confirm the create, which defaults to a non-draft request. A custom title, issue number, or base is typed through `Other` in the same turn, so there is never a second prompt. The proposed title follows the commit convention, `<type>: <description>`, and comes from the ticket (one ticket), the common parent or spec (multiple tickets), or the latest commit subject as a fallback.

Origin is the only target, and the base branch must live inside it; a request naming upstream or another remote is refused even when asked for explicitly. A draft is requested through `/submit` args and still opens a request that cannot be merged until you promote it on the code host.

**The dual-track base.** When `develop` exists on `origin` beside the default branch (the trunk-plus-integration model, see the repo's branching ADR), the gate asks which track the request targets: the default branch (daily changes, default answer) or `develop` (big-batch integration). Without `develop`, base is the default branch and the gate does not ask. The track answer also feeds the body's `Track:` metadata and the branch the sweep lands on.

**The sweep.** After the request opens, submit cleans up the session's staging: any ticket worktrees and their branches other than the request's source branch and worktree are removed, and the session switches back to the base branch. `git branch -d` refuses unmerged branches; a refusal is reported, and the branch stays. The source branch and its worktree survive until the request merges; remote branches are never touched.

## Common questions

**Why must I run it in the same session, before clearing context?**

Because issue identity comes from session context. When implement was given a ticket or a ticket set, submit reads that directly; after `/clear`, that fact is gone and all that remains is pattern matching on the branch name, which submit treats as a suggestion rather than a fact. Running submit before clearing is what makes the closing references trustworthy.

**Why the /retro reminder at the end, and what if I decline it?**

Because retros are rare but the session is the only place to run one honestly: after context clears, the work is a diff instead of a memory. So after the request opens, submit says once that `/retro` closes the loop in this session. If you decline, that sentence was the whole reminder; submit never follows up.

**Will it merge once CI passes?**

No, and it will not wait on CI at all. It prints the request link and stops immediately. You watch the checks and merge by hand. That moment of human review is the point: auto-merge after green would turn the request into a formality.

**What happens if the push is rejected?**

Submit stops on a non-fast-forward and tells you to rebase onto or merge `origin/<branch>`, resolve, commit, and rerun. It never force pushes, and there is no hidden flag that makes it force push. A force push on a branch under review can quietly remove commits a reviewer already saw.

**Can the issue it closes be wrong?**

No, not silently. The request closes exactly the issues you pick in the gate: arguments and session context supply candidates, branch-name digits are listed but default to `None`, and a missing issue is typed through `Other`. Verify the issue list in the gate, since that exact list is what the tracker closes on merge.

## It's working if

- A dirty tree and a default branch both appear as options in the gate rather than stopping submit; nothing writes until the gate is answered.
- One gate covers commit, branch, title, base (when `develop` exists on `origin`), issues, and create as a single `AskUserQuestion`, collects any custom value through `Other` with no second prompt, and nothing writes until you pick.
- Exactly one request exists for the branch afterward; rerunning submit returns its link instead of making another.
- The request body carries the `Type | Track | Repos` metadata line, the Summary, Verification and Merge Danger sections, and one `Closes #<n>` line per linked issue.
- After the link, every ticket worktree and branch that is not the request's source is gone, the session sits on the base branch, and the source branch and worktree remain.
- Merging the request by hand closes those issues with a closed-by record, and submit itself did not merge or wait on checks.

## Where it fits

`submit` is the final user-driven step of the main flow: `grill-with-docs -> to-spec -> to-tickets -> implement -> submit -> manual merge`.

- [implement](../build/implement.md) is the closest neighbour: it builds and commits what submit pushes, and its session context supplies the linked issues.

[guide](../../productivity/guide.md) routes across the whole set when you are unsure which skill the situation wants.
