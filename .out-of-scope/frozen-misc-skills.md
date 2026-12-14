# Changes to `misc/` skills

The skills under `skills/misc/` (`git-guardrails-claude-code`, `migrate-to-shoehorn`, `scaffold-exercises`, `setup-pre-commit`, `wizard`, and anything else that lands there) sit on the shelf. Bug reports, feature requests and PRs against them are closed.

## Why this is out of scope

`misc/` is the shelf: skills I rarely use but want to keep. They aren't promoted: they don't ship in the Claude Code plugin, they have no docs page, and I'm not running them day to day, so I can't tell whether a fix is right or notice when one breaks something else. Maintaining them at the same bar as the promoted skills would cost the same as a promoted skill for a fraction of the use.

The shelf is not a freeze and not a beta program: `in-progress/` is where public feedback-wanted work lives, and a shelf resident is promoted back into `engineering/` or `productivity/` when usage justifies it. Until then it rests as-is. The shelf holds a flat list; at 15+ residents the list itself gets a review, not a re-sort.

They stay in the repo because they still work for some people as-is. If one doesn't work for you, install it with skills.sh and fix your copy: the files are yours to edit.

If a `misc/` skill is promoted back into `engineering/` or `productivity/` later, it's back in scope from that point.

## Prior requests

- #14: "Potential typo in setup-pre-commit/SKILL.md"
- #301: "`block-dangerous-git.sh` is bypassed by any git global option (e.g. `git -C <dir> push`)"
- #465: "git-guardrails-claude-code documentation is missing benefits over built in Claude code deny rules"
- #898: "git-guardrails-claude-code: hook fails open without jq and misses common git spellings"
