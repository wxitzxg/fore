# fore

A collection of spec-driven development skills (slash commands and behaviors) loaded by coding agents. Skills are organized into buckets and consumed by per-repo configuration emitted by `/setup`.

## Language

**Issue tracker**:
The tool that hosts a repo's issues: GitHub Issues, Linear, a local `.scratch/` markdown convention, or similar. Skills like `to-tickets`, `to-spec`, and `triage` read from and write to it.
_Avoid_: backlog manager, backlog backend, issue host

**Issue**:
A single tracked unit of work inside an **Issue tracker**: a bug, task, spec, or slice produced by `to-tickets`.
_Avoid_: ticket (use only when quoting external systems that call them tickets, or for a **Decision ticket**, see below)

**Decision ticket**:
A `wayfinder` unit: a child **Issue** of a `wayfinder:map` holding a *question* whose resolution is a decision, not a slice of a build to execute. The **decision** qualifier is what keeps it distinct from an implementation ticket; `wayfinder` introduces the term, then uses "ticket".

**Spec**:
An **Issue** published by `to-spec` to the **Issue tracker**, holding the problem statement, user stories, and the list of decisions. It is the parent **Issue** of the tickets `to-tickets` produces: it stays open while those tickets are in flight and gets closed by the acceptance ticket once every child ticket is done.
_Avoid_: spec document (it lives on the tracker as an **Issue**, not as a file in the repo), PRD

**Triage role**:
A canonical state-machine label applied to an **Issue** during triage (e.g. `needs-triage`, `ready-for-afk`). Each role maps to a real label string in the **Issue tracker** via `docs/agents/triage-labels.md`.

**Scope boundary**:
The limit of the decisions a design session may settle. It has two independent axes.

**Horizontal scope boundary**:
The boundary between the module or repository the session owns and neighbouring modules or repositories. A session may decide how to consume an existing capability across this boundary, but not change the neighbour that owns it.

**Vertical scope boundary**:
The boundary between development design and management decisions. Development design treats settled management decisions as inputs and records unresolved ones as explicit assumptions rather than deciding them.

**Management decision**:
A decision about whether work should happen, its priority, schedule, staffing, ownership between teams, or business acceptance. It is distinct from a decision about how to design or implement the work.

**Architecture baseline**:
A shared statement of the current module boundaries, module responsibilities, and architectural restrictions. It records the existing architecture rather than proposing a target architecture.

## Relationships

- An **Issue tracker** holds many **Issues**
- An **Issue** carries one **Triage role** at a time
- A **Spec** is an **Issue** (published by `to-spec`, parent of the tickets `to-tickets` produces)
- A **Decision ticket** is an **Issue** (a child of a `wayfinder:map`)
- A **Scope boundary** has two independent axes: **horizontal** and **vertical**
- An **Architecture baseline** records module boundaries, responsibilities, and restrictions

## Flagged ambiguities

- "backlog" was previously used to mean both the *tool* hosting issues and the *body of work* inside it. Resolved: the tool is the **Issue tracker**; "backlog" is no longer used as a domain term.
- "backlog backend" / "backlog manager". Resolved: collapsed into **Issue tracker**.
