---
name: submit
description: "Push the current branch to origin and open one pull request or merge request whose body closes the issue(s) you pick. Run it yourself right after implement, in the same session and before clearing context."
disable-model-invocation: true
---

# Submit

Ship what implement just built: push the branch to `origin`, open one request, and print its link. The user merges by hand; submit never merges.

Every decision that is yours lands in one gate, answered in a single turn. Nothing writes before that gate, and nothing is asked twice.

## The gate

One `AskUserQuestion`, composed from the state detected on the way in. Each point appears only when its condition holds:

| Point | Asked when | Options |
| --- | --- | --- |
| Commit | the working tree is dirty | `Commit the session's changes` (default), `Cancel` |
| Branch | the current branch is `origin`'s default | `Worktree` (default), `New branch` |
| Title | always | `Auto: <proposal>` (default), `Type my own` |
| Base | `develop` exists on `origin` | `<default branch>` (default), `develop` |
| Closes | an issue candidate exists | `Close #<n> <title>` (one per candidate, first is default), `None` |
| Create | always | `Create` (default), `Cancel` |

`AskUserQuestion` holds four questions. When more points trigger than fit, they merge, in this order: dirty tree plus the default branch merge Commit and Branch into one landing question without the worktree option (a worktree does not carry uncommitted changes); any remaining overflow folds Closes into Create, whose options become `Create, closing #<n>...` (default), `Create without closing`, `Cancel`. Every state fits four under these two merges.

Custom titles, unlisted issue numbers, and a base other than the two listed arrive through `Other`; there is no second prompt.

## Resolve before the gate

Settle everything the gate does not ask, with no interaction:

1. **State.**

```bash
git status --porcelain          # non-empty means dirty, untracked files included
git rev-parse --abbrev-ref HEAD
```

2. **Platform, base, and existing request.** Read [PLATFORMS.md](PLATFORMS.md) now; it resolves the base and detects a second track: when `develop` exists on `origin`, the gate asks `Base` with the default branch against `develop` (default the default branch: the daily track is where MRs go unless you chose the big-batch track). Without `develop`, base is the default branch and the gate does not ask. Stop with the platform message when the tracker is unidentified or a request already exists.

3. **Issue candidates.** Collect in this order, stopping at the first level that yields anything. The gate settles them.

   1. Explicit arguments to `/submit` (digits, `#123`, issue URLs).
   2. This implement session's context: a ticket, a ticket set, or a spec. For a spec, include only the tickets produced from it.
   3. Digits in the branch name, as a suggested candidate.
   4. Nothing: the gate's `Other` lets the user type one.

   Verify every candidate through [PLATFORMS.md](PLATFORMS.md) before the gate.

4. **Title proposal.** The title follows the commit convention: `<type>: <description>`. The type is the one on the branch's latest conventional-commit subject (`git log -1 --pretty=%s`), `feat` when no subject carries one.

| Session shape | Proposal |
| --- | --- |
| One ticket | That ticket's title, prefixed with the type when the title lacks one |
| Multiple tickets | Their common parent's title, or the spec title, same prefix rule |
| Neither | Latest commit subject: `git log -1 --pretty=%s` |
| No commits | Empty, filled by hand |

## Act after the gate

Carry out the answers, in order:

1. **Land the work.**
   - Commit: add the files this session produced with named paths, and use `git add -A` only when the tree holds nothing unrelated. Then `git commit` with a message derived from the session (the ticket title, or the work's theme).
   - On the default branch: `git switch -c <name>` first, so the commit lands off the default branch; or open a worktree through the `worktree` skill when the tree was clean and the user picked `Worktree`, then resume from that branch.

   A `New branch` on an unborn default branch still works: the first commit lands on the new branch.

2. **Body.** Write the body to a temp file following [BODY.md](BODY.md).
3. **Push.**

```bash
git push -u origin HEAD
```

A non-fast-forward rejection stops here:

> The push was rejected because origin/<branch> has commits this branch does not. Rebase onto origin/<branch>, or merge it into your branch, resolve, commit, and run /submit again. Submit never force pushes.

4. **Open the request.** Follow the command in [PLATFORMS.md](PLATFORMS.md). Print the URL.

5. **Sweep.** With the request open, the MR source branch and the worktree it lives in stay, untouched; everything else this session's tickets built gets cleaned:

   - Other ticket worktrees from this session: `git worktree remove <path>`, then `git branch -d <branch>` for each. `-d` refuses unmerged branches; a refusal means work is not merged, so leave the branch and say so.
   - Never touch the MR source branch, the worktree holding it, or any remote branch.
   - Then land on the base branch: the switch runs in the main checkout (`git -C <main-checkout> switch <base>`, the gate's Base answer, or the default branch), because the source worktree keeps the session's branch checked out and a branch cannot be checked out in two worktrees. The session continues from the main checkout.

6. **Close the loop.** After the sweep, one sentence: `/retro` closes the loop in this session, before context clears. If the user declines, that sentence was the whole step; no follow-up.

## Boundaries

- Submit never merges or force pushes; no flag enables either.
- Target `origin` only; the base branch must live inside `origin`.
- The request closes exactly the issues picked in the gate.
- One request per branch, in any state: return its link and stop.
- The sweep deletes only local ticket branches and ticket worktrees; the MR source branch and its worktree survive until the request merges.
