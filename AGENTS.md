Skills are organized into bucket folders under `skills/`:

- `engineering/`: daily code work, grouped into four stage buckets: `discover/`, `design/`, `build/`, `ship/`
- `productivity/`: daily non-pipeline workflow tools, not code-specific
- `misc/`: the shelf for rarely-used-but-wanted skills
- `in-progress/`: beta: public on purpose, feedback wanted, not shipped in the plugin
- `deprecated/`: no longer used

Every skill in `engineering/` or `productivity/` (the **promoted** buckets) must have a reference in the top-level `README.md` and an entry in `.claude-plugin/plugin.json`'s `skills` array (the Claude Code plugin ships exactly the promoted set). Skills in `misc/`, `in-progress/`, and `deprecated/` must not appear in either.

`misc/` is a shelf, not a beta program: skills rest there unused-but-kept, with no plugin entry and no docs page, and get promoted back into `engineering/` or `productivity/` when usage justifies it. Its `README.md` is a flat list; when the shelf reaches 15+ skills, that triggers a review of what to promote or remove, not a re-sort.

Install commands are copied verbatim from [.agents/install-block.md](./.agents/install-block.md). `.claude-plugin/marketplace.json` makes the repo its own marketplace under the name `wxitzxg`, carrying two plugins: `fore` (full set) and `fore-core` (exactly grilling, guide, research, wait-what, served from `core/`). Run `claude plugin validate . --strict` plus `claude plugin validate core --strict` after touching either manifest. Why a Claude plugin but not (yet) a Codex one lives in [docs/architecture/adr/0002-ship-as-a-claude-code-plugin.md](./docs/architecture/adr/0002-ship-as-a-claude-code-plugin.md).

Each skill entry in the top-level `README.md` must link the skill name to its `SKILL.md`.

Each bucket folder has a `README.md` that lists every skill in the bucket with a one-line description, with the skill name linked to its `SKILL.md`. The promoted buckets' `README.md`s and the top-level `README.md` group entries into **User-invoked** and **Model-invoked**; non-promoted bucket `README.md`s (`misc/`, `in-progress/`) use a flat list.

Skills in `engineering/` and `productivity/` also have a human-facing docs page at `docs/<bucket>/<skill-name>.md` (the docs tree mirrors those two bucket folders under `skills/`). Docs pages live in the repo and link relatively within it: there is no external docs site. When you add, rename, or change the behaviour of a skill in `engineering/` or `productivity/`, create or re-sync its docs page following [.agents/writing-docs.md](./.agents/writing-docs.md). A finished page carries four sections: **What it does**, **When to reach for it**, **Common questions**, and **It's working if**. `writing-docs.md` holds the template, the section order, and where to hunt for the questions. Skills in the non-promoted buckets (`misc/`, `in-progress/`, `deprecated/`) get **no** docs page. The one exception is a promoted skill removed outright: its page stays, marked archived (see `writing-docs.md`).

Every `SKILL.md` is either user-invoked (`disable-model-invocation: true` plus `policy.allow_implicit_invocation: false` in `agents/openai.yaml`, reachable only by the human) or model-invoked (model- or user-reachable). See [.agents/invocation.md](./.agents/invocation.md).

[`guide`](./skills/productivity/guide/SKILL.md) is the router that maps every user-reachable skill and how they relate. The same trigger that re-syncs a docs page applies to it: whenever you add, rename, remove, or change how a user-reachable skill fits the flows, re-read `guide`'s `SKILL.md` and update it so the map stays accurate: a new skill it never mentions, or a stale one it still routes to, is a router that lies.

`scripts/link-skills.sh` is a maintainer-only dev script sitting outside the normal editing flow. It links every skill outside `deprecated/` and `misc/` into the local harness skill directories (`~/.claude/skills`, `~/.agents/skills`) as symlinks into this repo, so a `git pull` keeps installed skills current.

Do not run it as a step of adding, removing, or renaming a skill. Those directories are the human's own local install, and a plugin install can already own those names: the script deletes any same-named real directory it finds, then repoints it at whichever checkout it was invoked from. Run it only when the human explicitly asks for a relink, and never from inside `.claude/worktrees/`: `REPO` resolves from the script's own location, so a run from a worktree points every symlink at a scratch checkout that disappears with the worktree.

No em-dashes anywhere in this repo's prose (`SKILL.md` files, docs, `README.md`, `CHANGELOG.md`, ADRs, changesets, code comments). Where a sentence reaches for one, rewrite it instead with a comma, colon, period, parentheses, or a conjunction, whichever the sentence actually wants; never do a blind character substitution.

Every skill that dispatches a subagent says to start it with a fresh context window. Some harnesses (Codex, for one) fork the parent conversation by default, and a fork inherits the parent's context, which is what the subagent was meant to escape.

## Agent skills

### Issue tracker

Issues are tracked as GitHub issues in wxitzxg/fore, operated via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage roles map 1:1 to the default label strings: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`. Issues are judged against [`SCOPE.md`](./SCOPE.md).

### Architecture docs

Single-context: the baseline, glossary, and ADRs live under `docs/architecture/`. See `docs/agents/architecture.md` and `docs/agents/domain.md`.
