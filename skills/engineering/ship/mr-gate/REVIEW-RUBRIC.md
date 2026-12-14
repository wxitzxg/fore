# Review rubric

The four axes below are the review's reference. Each axis agent reads only its own section, plus **Severity** and **Evidence rules**. The orchestrator reads **Blocking criteria** when it verifies and decides.

## Baseline gate

Read `docs/agents/architecture.md` first. It states the layout and the read order. If the baseline it names is missing, the review refuses before any axis agent starts. There is no `inferred` fallback and no legacy path to read: point at `/setup` when legacy documents exist, and at `/fence-wright` on a fresh repo.

## Severity

| Severity | Meaning | Effect on the decision |
| --- | --- | --- |
| `blocking` | The merge request cannot land as it is. | Forces `Request changes` once confirmed. |
| `should-fix` | The merge request can land, but the problem should be fixed in this cycle or the next clean-up. | Becomes a follow-up issue. |
| `nit` | A local preference or polish item. | Becomes a follow-up issue, grouped with its neighbours. |

## Evidence rules

- Every finding cites `path:line` in the worktree, or `path:line` in the baseline, the ADR, or the conventions file.
- A judgement call is written as one: "possible Feature Envy", "possible shallow module".
- A `blocking` finding cites either a rule (baseline entry, ADR, documented convention) or a concrete failure path: the input, the state, and the wrong result.
- Skip anything the repo's tooling already enforces: formatting, lint rules, type errors, import ordering.
- Report one finding in one axis. When two axes could own it, the axis whose rule it breaks owns it.

## Axis 1: Architecture and placement

The question: does the change keep each module the module it was?

Check:

- **Responsibility**: does the code land in the module whose baseline entry owns that responsibility? Does it add a responsibility the entry explicitly excludes?
- **Layer**: controller, application, domain, adapter, utility. Does the logic sit in the layer that owns it, with one reason to change?
- **Dependency direction**: does the change add an edge the baseline forbids, reverse an allowed edge, or create a cycle? Read the module's `package.json`, build file, or import graph, not just the new import line.
- **Contract ownership**: when a type, interface, or protocol moves, does it land in the module the baseline names as its owner? Does the new owner force a downstream dependency the baseline avoids?
- **ADR consistency**: does the change contradict an accepted ADR? Cite the ADR line.
- **Blast radius**: which consumers, public exports, downstream apps, data shapes, or contracts does the change reach? List them, even when no finding follows.
- **Baseline sync**: does the change alter a module's positioning, entry point, allowed or forbidden dependency, seam contract, or red line, while `docs/architecture/baseline.md` shows no corresponding change? A redefinition without a baseline diff is blocking. A baseline that is stale about pre-existing code is a reported gap, not a blocking finding.
- **Module positioning erosion**: does the change turn a lean, extensible module into a place that also fetches data, owns session state, writes permissions, registers routes, or maps another module's types?

The baseline slice gives the expected answer. When the slice is `inferred`, say so and judge from the module's public interface and its existing dependencies.

## Axis 2: Design and reuse

The question: is this the simplest design that fits the repo's existing capabilities?

Check the whole repository, not just the diff:

- **Existing capability**: search the repo for an implementation of the same job before accepting a new one. Look at exports, public types, package indexes, and names that differ by a synonym.
- **Near-duplicates**: classes, methods, mappers, stores, helpers, and constants that repeat most of their shape. A change that adds a third copy of one mapping is the signal.
- **Naming**: does the name match the glossary and the repo's existing names? Are two names for the same concept living side by side, or two concepts sharing one name?
- **Altitude**: is the abstraction too high for the need (speculative generality) or too low (the caller repeats the same assembly)?
- **Extensibility and maintenance**: does the module stay deep (a lot of behaviour behind a small interface), or does the change widen the interface with one-off options?
- **Downstream cost**: does every consuming app now copy the same boilerplate, mapping, or registration that the platform should own?
- **Dead code**: new unreachable branches, unused exports, a file with zero imports, or a superseded implementation left behind.
- **Testability**: does the change make the module harder to exercise through its interface?

### The smell checklist

Twelve Fowler smells (_Refactoring_, ch. 3). Each is a labelled heuristic, never a hard violation. Use it as a search lens, then apply the evidence rules.

| Smell | What it is | Move |
| --- | --- | --- |
| Mysterious Name | A name that does not reveal what the thing does or holds. | Rename it; if no honest name exists, the design is murky. |
| Duplicated Code | The same logic shape appears in more than one place. | Extract the shared shape and call it from both. |
| Feature Envy | A method reaches into another object's data more than its own. | Move the method onto the data it envies. |
| Data Clumps | The same few fields or parameters keep travelling together. | Bundle them into one type. |
| Primitive Obsession | A primitive or string stands in for a domain concept. | Give the concept its own small type. |
| Repeated Switches | The same `switch` or `if` cascade on the same type recurs. | Replace with polymorphism or one shared map. |
| Shotgun Surgery | One logical change forces scattered edits across many files. | Gather what changes together into one module. |
| Divergent Change | One module is edited for several unrelated reasons. | Split it so each module changes for one reason. |
| Speculative Generality | Abstraction, parameters, or hooks added for needs the spec does not have. | Delete it and inline back until a real need appears. |
| Message Chains | Long `a.b().c().d()` navigation the caller should not depend on. | Hide the walk behind one method on the first object. |
| Middle Man | A class or function that mostly delegates onward. | Cut it and call the real target directly. |
| Refused Bequest | A subclass or implementer ignores most of what it inherits. | Drop the inheritance and use composition. |

## Axis 3: Correctness and tests

The question: does this work when the happy path does not?

Check:

- **Failure paths**: provider failure, timeout, retry, expired token, missing route, partial response, empty list, over-limit input.
- **State and ordering**: installation order, hooks registered twice, a cache written before the data is validated, a flag set in `finally` regardless of outcome.
- **Concurrency**: races between session changes, data fetches, and registration or teardown; requests that resolve after unmount.
- **Boundaries**: null, undefined, empty string, duplicate keys, self-reference, unnormalised paths.
- **Dead branches**: a branch no input can reach, or a contract field the source type never sets.
- **Data and identity**: a normalisation applied in one path but not its sibling; an identity compared by display name instead of a stable key.
- **Tests exercise the contract**: do they call the real collaborator, or mock the mechanism under test? A test that mocks the mechanism under test does not prove that mechanism works.
- **Key sequences covered**: failure then retry, token change, install order in both directions, teardown.
- **Assertion quality**: assertions that cannot fail, assertions on snapshots that hide the behaviour, a test name that promises more than the body checks.
- **Core path coverage**: a new core flow with no test at all.

## Axis 4: Intent and scope

The question: does this deliver what it claims, and only that?

Check:

- **Claimed behaviour**: compare the title, description, linked issue, and commit messages against the diff. Which claimed behaviour is missing or partial?
- **Undisclosed behaviour**: which behaviour changes that the description does not mention?
- **Scope creep**: unrelated refactors, renames, dependency additions, generated files, or formatting churn mixed into the change.
- **Stale diff**: files the merge request page lists but the real increment does not touch. Report this in preflight, not here.
- **Inferred intent**: when the description is empty, say the intent is inferred and judge against the title and the commits.

## Blocking criteria

A finding is `blocking` when it matches one of these and verification confirms it:

- **Baseline or ADR violation**: the change contradicts an accepted ADR, or a baseline entry for responsibility, non-responsibility, allowed dependency, seam contract, or red line.
- **Baseline sync**: the change redefines a module's positioning, entry point, dependency, seam contract, or red line, and `docs/architecture/baseline.md` carries no matching change.
- **Module positioning**: a platform or business responsibility lands in a module the baseline does not own, or a lean module gains unrelated concerns.
- **Dependency direction**: a forbidden edge, a reversed edge, or a cycle.
- **Contract ownership**: a shared contract is placed in the wrong module, forcing a dependency the baseline avoids.
- **Duplicate capability**: the change reimplements a capability the repository already provides, or adds another copy of an existing mapping or store.
- **Concrete defect**: a wrong result, wrong data, a race, a leak, or a broken failure path, with the input and state that produce it.
- **Core test gap or test fraud**: the core flow has no test, or the test mocks the mechanism it claims to verify.
- **Undeclared breaking change**: a public API, contract, or data shape changes without a migration note or a compatibility path.
- **Unassessed deep-import delete**: an export or file is removed while `exports` patterns or downstream deep imports may still reach it.

Everything else is `should-fix` or `nit`. In particular: naming, local duplication, abstraction level, readability, non-core test gaps, non-blocking performance, a missing description, a failing pipeline, and formatting.

## Do not flag

- Anything the repo's tooling enforces.
- Pre-existing legacy code the merge request leaves untouched, unless the change makes it worse. Record it as a follow-up issue.
- Personal style preferences with no documented rule. They are `nit` at most.
- A design the baseline explicitly accepts, even when another design would also work.