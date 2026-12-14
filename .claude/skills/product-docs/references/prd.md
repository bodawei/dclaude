# docs/PRD.md

## Purpose

The product requirements document is the source of truth for **who the product is for, what it
must do, and how we will know it works**. The one-pager sets direction; the PRD makes it
precise.

Keep product concerns and implementation concerns distinct. The PRD may include a module map and
module briefs, but it should not become a code tour.

## Outline

### 1. Summary

Two or three paragraphs. Link to `docs/ONE_PAGER.md`; do not repeat it.

### 2. Target users and personas

Who is the primary user? Who is explicitly not the user for v1? What do they already know, what
tools do they use, and what constraints shape their day?

### 3. Problem and opportunity

What is painful today? What is the cost of the status quo? Why is now the right time?

### 4. Value proposition and positioning

One sentence: "For ___ who ___, this is ___ that ___." What alternatives exist, and why is this
different?

### 5. Goals, non-goals, and success metrics

- Goals for v1.
- Explicit non-goals.
- Success signals: activation, time to first result, retention, reliability, or whatever
  actually indicates the core flow works.

### 6. Jobs-to-be-done

The handful of jobs the product must do well. Phrase them as outcomes, not features.

### 7. Primary flows

Describe the journeys end to end:

- The first five minutes.
- The core loop.
- Switching between work items or contexts.
- Reconnecting, recovering, and exiting.
- Sign-in, permissions, and sharing, if applicable.

For each flow, name the entry point, the steps, the success state, and the failure paths.

### 8. Functional requirements

Group requirements by flow. Use stable IDs if the team tracks them. Each requirement should be
testable and should say what the user can do or observe.

### 9. UX principles and states

The principles that should guide trade-offs. Then the states every surface must handle: empty,
loading, partial, error, reconnecting, expired, and closed.

### 10. Data, permissions, and security

What data exists, who owns it, who can see or change it, and what happens on revocation. Link to
threat models or security project entries rather than duplicating them.

### 11. Non-functional requirements

Performance, reliability, accessibility, privacy, observability, and operational constraints.
Keep them concrete enough to verify.

### 12. Module map

The implementation is designed as modules: units larger than a class or function, smaller than an
app, independently testable and as independent as practical. The human designs the boundaries;
the agent implements inside them.

Modules are logical units. Packages are the physical build/workspace units that enforce them.
Services are deployable or process boundaries. Capabilities are the product or domain outcomes
that modules deliver; a capability may span modules and languages. Use the words distinctly; a
module is not a service, and a package is not a design boundary.

| Module | Capability served | Package / project | Language / runtime | Public interface | Owns data | Depends on | Not responsible for |
| ------ | ----------------- | ----------------- | ------------------ | ---------------- | --------- | ---------- | ------------------- |
|        |                   |                   |                    |                  |           |            |                     |

Rules for the map:

- Organize by capability or domain, not by technical layer.
- A module owns its data; shared tables are hidden coupling.
- A module may have internal layers (UI, state, data access, persistence), but other modules only
  use its public interface.
- Shared technical concerns can be infrastructure modules: an API client, a design system, a
  storage adapter. They are dependencies of capability modules, not the top-level decomposition.
- A service is a deployment boundary, not a synonym for module. Extract one only for a reason.
- Start coarse. Split a module when its data ownership, change cadence, failure modes, or
  enforcement needs diverge from its neighbors.
- Record the language and runtime. A module that could move to another language must expose a
  language-neutral contract: OpenAPI, JSON Schema, protobuf/gRPC, AsyncAPI, or a CLI. One
  language's types are not a cross-language contract.

### 13. Module briefs

Each module gets a brief using `references/module-brief.md`. Store it as
`docs/modules/<module>.md` (or in a PRD appendix if the project is small) and link it from the
module map. The brief is the handoff unit for implementation and the thing a review is checked
against.

### 14. Dependencies, risks, and open questions

What could block the work, what is uncertain, and what decision is still open. Record who owns
each open question.

### 15. Release criteria

What must be true before v1 ships? Include the flows that must work, the checks that must pass,
and the known limitations that are acceptable.

### 16. Decision log

A short chronological list of product and architecture decisions with dates and reasons. This is
where "why did we do it this way?" gets answered without archaeology.

## Writing rules

- Describe flows before screens.
- Separate "what the user needs" from "how we will build it".
- Prefer outcomes and acceptance criteria over adjectives.
- Link to the one-pager, module briefs, and roadmap instead of repeating them.
- When a requirement changes, update the flow and the acceptance criteria together.
