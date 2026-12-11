# Two-domain workflow-stage bucket layout

The bucket layout that came with the upstream fork (`engineering/`, `productivity/`, `misc/`, `in-progress/`, `deprecated/`) hid the workflow behind a single flat `engineering/` directory: 22 skills spanning the whole idea-to-ship pipeline sat side by side with no story about which skill to reach for at which stage. It also had no home for skills the maintainer rarely uses but expects to need again.

We restructure the bucket tree along two axes: **domain** (writing code vs. not) as the top level, and **workflow stage** as the grouping inside the engineering domain, following the classic software-engineering process (requirements, design, implementation, testing, delivery, maintenance). The stage axis was chosen over a pure domain split because the maintainer's own retrieval instinct is "which step am I on", and over a pure stage split because non-code skills (`teach`, `handoff`, `wait-what`) have no meaningful stage.

## Decision

- Top level: two domains, **engineering** (the pipeline) and a **general** bucket for non-code skills (grill-me, to-questionnaire, teach, handoff, wait-what, writing-for-agents). Membership is by kinship with the core workflow, not usage frequency.
- Engineering domain: four stage buckets, `discover/` (grilling, grill-with-docs, domain-modeling, research, wayfinder), `design/` (codebase-design, code-deepen, fence-wright, fence-walker), `build/` (implement, implement-spec, tdd, worktree, bug-diagnosis), `ship/` (submit, mr-gate, code-review, to-spec, to-tickets, setup). Contested placements resolved: to-spec/to-tickets and setup stay in `ship/` because they serve downstream work. Skills that span stages (the grill family) keep one physical location in `discover/` and appear under both stages in the README and `guide` indexes.
- Six-way stage split (verify/deliver/maintain separate) is deferred until skill growth makes single-skill buckets worthwhile.
- `misc/` is redefined as a shelf for rarely-used-but-wanted skills: no plugin.json entry, not beta (`in-progress/` keeps that role), promoted back when usage data justifies it. Single flat list, no internal sub-buckets; at 15+ skills it triggers a review, not a re-sort.
- `prototype` is removed outright: the skill, its docs page, its plugin.json entry, the guide's prototype detour, and wayfinder's Prototype ticket type (leaving research/grilling/task). The rationale is that a prototype is heavy work, and embedding one-off runnable experiments in the workflow did not fit this maintainer's scale; the concept survives only as incidental prose in unrelated skills.

## Invariants this creates

- A skill's physical location answers "which domain and stage"; its index entries (bucket README, top-level README, `guide`) answer "when do I reach for it". One physical location per skill, always.
- Promoted-set rules from the plugin ADR (0002) still apply, now read as: promoted = engineering domain + general bucket; everything else stays out of `plugin.json`.
- Renames (`diagnosing-bugs` → `bug-diagnosis`, `improve-codebase-architecture` → `code-deepen`) put the maintainer's first retrieval keyword first; no global naming convention was adopted, and upstream names diverge by exactly these two.
