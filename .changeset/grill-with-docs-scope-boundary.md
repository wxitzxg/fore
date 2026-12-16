---
"fore": minor
---

grill-with-docs: hold the horizontal and vertical scope boundary

The mechanism removed from grilling in 66b416a returns at the orchestration
layer. grill-with-docs names the module or slice before the first question,
sorts cross-boundary questions before asking (facts are looked up, seam
decisions stay in session against the baseline, changes to the owning module
trigger an immediate file-an-issue yes/no via the baseline's Cross-repo owner
entry), treats management decisions as settled inputs with unresolved ones
recorded as pending preconditions, and restates the out-of-scope list at
close. Bare grilling stays atomic and mechanism-free.
