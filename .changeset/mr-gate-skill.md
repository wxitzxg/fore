---
"fore": minor
---

Add `mr-gate`, a user-invoked architecture gate for merge requests from other authors. It reviews the real diff in a throwaway worktree along four axes, verifies every blocking finding, decides whether the request can merge, and turns non-blocking findings into follow-up issues.