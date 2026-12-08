# Guard mode

The guard path for a merge request whose target matches `release/*`. It ends in `Merged`, `Rejected by gate`, or `Blocked by preflight`. The repo's release merge tool is the single source of truth for the rules: the skill runs it and reports, and re-implements no check. The run stays in the current checkout and dispatches no agents.

## 1. Pin the request

Accept a URL, `!93`, `93`, or a branch, and resolve it to the merge request's numeric iid; the tool takes nothing else. Resolve the host from `origin` (`git remote get-url origin`): the tool this path delegates to speaks to GitLab, so a non-GitLab remote is `Blocked by preflight`. Read the source branch, the target branch, the head SHA, and the commits.

A target that does not match `release/*` at this point means the routing misfired: say so and fall back to the review path in [SKILL.md](SKILL.md).

**Done when** the numeric iid, source, target, head SHA, and commits are in hand.

## 2. Locate the merge tool

Find `tools/release-merge` in the current checkout and confirm it runs. It is checked into the repo, so a checkout of a branch that predates it lacks the tool; that gap is `Blocked by preflight`.

**Done when** the tool runs from the checkout.

## 3. Dry-run verdict

```bash
tools/release-merge <iid> --dry-run
```

The tool checks that the request is `opened`, that the target is a `release/*` branch and the source is not `main`, that the target tip is an ancestor of the source, and that no commit in `target..source` belongs to `main`'s history. A failure names the rule; treat that output as the verdict.

- Pass: record the verdict, go to step 4.
- Fail: the run ends `Rejected by gate`. Report the tool's output, and propose no workaround.

**Done when** a verdict taken from the tool's own output is recorded.

## 4. Merge

```bash
tools/release-merge <iid>
```

The tool re-checks every rule at merge time; a failure there ends the run `Rejected by gate` with its output. A success ends the run `Merged`.

**Done when** the merge result is reported.

## 5. Report

One note, decision first:

```markdown
## MR gate: Merged

<One paragraph: which request merged into which release branch, at which merge SHA.>

### Gate checks

<One line quoting the tool's verdict: its pass line on a pass, the failed rule verbatim on a rejection.>
```

`Rejected by gate` keeps the same body, quotes the tool's failed-rule output, and carries no merge SHA. No axes, no findings list, no follow-up issues: the guard judges rules, not code.
