---
name: submit
description: "Push the current branch to origin and open one pull request or merge request whose body closes the issue(s) you pick. Run it yourself right after implement, in the same session and before clearing context."
disable-model-invocation: true
---

# Submit

Ship what implement just built. Submit puts the work on a reviewable branch in `origin`, opens one request, and prints its link. You merge it by hand afterward; submit never merges.

Every decision that is yours lands in one gate, answered in a single turn: commit the uncommitted work, get it onto the right branch, name the request, pick the issues it closes, and confirm. Nothing writes before that gate, and nothing is asked twice.

## The gate

One `AskUserQuestion`, composed from the state detected on the way in. Each point appears only when its condition holds:

| Point | Asked when | Options |
| --- | --- | --- |
| Commit | the working tree is dirty | `Commit the session's changes` (default), `Cancel` |
| Branch | the current branch is `origin`'s default | `Worktree` (default), `New branch` |
| Title | always | `Auto: <proposal>` (default), `Type my own` |
| Closes | an issue candidate exists | `Close #<n> <title>` (one per candidate, first is default), `None` |
| Create | always | `Create` (default), `Cancel` |

`AskUserQuestion` holds four questions. When a dirty tree and the default branch coincide, the Commit and Branch points merge into one landing question and a worktree is not offered there, because a worktree does not carry uncommitted changes, which would stay behind on the default branch.

A custom title or an issue number not listed arrives through `Other` in the same turn. There is no second prompt.

## Resolve before the gate

Settle everything the gate does not ask, with no interaction:

1. **State.**

```bash
git status --porcelain          # non-empty means dirty, untracked files included
git rev-parse --abbrev-ref HEAD
```

2. **Platform, base, and existing request.** Read [PLATFORMS.md](PLATFORMS.md) now. It resolves the tracker, refuses any remote but `origin`, derives `<owner>/<repo>`, confirms the base branch, and checks for an existing request. Stop on its non-GitHub/GitLab message, or when a request already exists: print its link and stop.

3. **Issue candidates.** Collect in this order, stopping at the first level that yields anything. The gate settles them.

   1. Explicit arguments to `/submit` (digits, `#123`, issue URLs).
   2. This implement session's context: a ticket, a ticket set, or a spec. For a spec, include only the tickets produced from it.
   3. Digits in the branch name, as a suggested candidate.
   4. Nothing: the gate's `Other` lets the user type one.

   Verify every candidate through [PLATFORMS.md](PLATFORMS.md) before the gate.

4. **Title proposal.**

| Session shape | Proposal |
| --- | --- |
| One ticket | That ticket's title |
| Multiple tickets | Their common parent's title, or the spec title |
| Neither | Latest commit subject: `git log -1 --pretty=%s` |
| No commits | Empty, filled by hand |

## Act after the gate

Carry out the answers, in order:

1. **Land the work.**
   - Commit: add the files this session produced with named paths, and use `git add -A` only when the tree holds nothing unrelated. Then `git commit` with a message derived from the session (the ticket title, or the work's theme).
   - On the default branch: `git switch -c <name>` first, so the commit lands off the default branch; or open a worktree through the `worktree` skill when the tree was clean and the user picked `Worktree`, then resume from that branch.

   A `New branch` on a default branch with no commits yet still works: the first commit lands on the new branch and the default branch stays unborn.

2. **Body.** Write the body to a temp file following [BODY.md](BODY.md).

3. **Push.**

```bash
git push -u origin HEAD
```

A non-fast-forward rejection stops here:

> The push was rejected because origin/<branch> has commits this branch does not. Rebase onto origin/<branch>, or merge it into your branch, resolve, commit, and run /submit again. Submit never force pushes.

4. **Open the request.** Follow the command in [PLATFORMS.md](PLATFORMS.md). Print the URL and stop.

## Boundaries

- You push and open; the user merges by hand and keeps control of CI.
- Never force push, and no flag enables it.
- Target `origin` only; the base branch must live inside `origin`.
- The request closes exactly the issues picked in the gate, and nothing else.
- One request per branch. If one already exists, open, merged, or closed, return its link and stop.