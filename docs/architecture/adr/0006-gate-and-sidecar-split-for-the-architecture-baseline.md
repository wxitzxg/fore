# Enforce the architecture baseline through a sidecar writer and a merge gate, never a silent update

The baseline feeds `grilling`, `implement`, `implement-spec`, and `mr-gate`. If code or a merge request could update it automatically, consumers would read whatever the repository did last, not the boundary someone confirmed. A boundary change would then always look consistent with its own baseline, and the baseline could gate nothing. Requiring a separate manual pass for every design decision, however, makes the baseline lag behind the conversation where the decision was actually made.

## Decision

- No silent automatic update. No scan, diff, merge request, or inference writes the curated zone on its own. An agent may propose a curated draft or record a decision the user has already made; it does not decide a boundary.
- Work is split four ways:
  - `fence-wright` (user-invoked) scans and refreshes the derived zone, drafts curated entries, and refuses to run while an unmigrated legacy layout exists.
  - `fence-walker` (model-invoked sidecar) is loaded by `grill-with-docs`, `implement`, and `implement-spec`. It writes one curated field at the moment a design decision settles, with no extra confirmation ritual, and writes nothing when no decision lands.
  - `setup` performs the one-time layout migration and the pointer rewrite.
  - `mr-gate` reads curated first, then derived, and blocks a merge request that redefines a module's responsibility, entry point, allowed dependency, seam contract, or red line while the baseline carries no matching change. A baseline that is stale about pre-existing code is reported as a gap, not a blocking finding. A module with no curated entry is reviewed as `inferred`.
- The four skills that depend on the baseline (`grill-with-docs`, `mr-gate`, `implement`, `implement-spec`) refuse to run when `docs/architecture/baseline.md` is missing. Bare `grilling` is exempt for a planning session until the session declares a module boundary.

## Alternatives considered

- **Update the baseline automatically on merge**, from code or from the merge request. Rejected because the gate would compare a change to a baseline the change itself just rewrote, so a redefinition could never be blocking.
- **Let `mr-gate` write the missing baseline change during review.** Rejected because the gate ends at a decision and a draft; editing belongs to the author, and a reviewer-written baseline would record a decision the author did not make.
- **Let the scan draft curated fields and treat silence as consent.** Rejected because an unconfirmed responsibility would enter the zone consumers trust.
- **Use only the sidecar, with no merge gate.** Rejected because a session that never loads the sidecar, or a decision made outside one, would leave no trace, and nothing would catch the mismatch before merge.
- **Use only the merge gate, with no sidecar.** Rejected because the person holding the decision would have to reconstruct it later, and the merge stage would be the first place intent is written.
- **Require an explicit write confirmation from `fence-walker`.** Rejected because the settled decision already is the confirmation, and a second ritual invites skipping the write after the user has just decided.

## Trade-off

The baseline is only as current as the last explicit scan and the last settled decision. It can lag code until someone runs `/fence-wright`, and a decision made in a session that did not load the sidecar is lost until it is restated. The merge gate must distinguish a stale baseline (a gap) from a redefinition without a diff (blocking), a judgement the rubric has to spell out. In return, the baseline never silently follows the code, a review has a stable document to cite, and the merge that changes a boundary is the same merge that changes the baseline, so a reviewer can reject one without the other.