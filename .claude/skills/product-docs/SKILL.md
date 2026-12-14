---
name: product-docs
description: Use when creating, revising, or reviewing a project's product documentation such as the one-pager (docs/ONE_PAGER.md), the PRD (docs/PRD.md), roadmap entries (docs/ROADMAP.md), or implementation module briefs, including questions like "what should this look like again?" and requests for examples. Covers the Amazon-style one-pager, the product requirements document (users, value proposition, flows, requirements, module architecture), and the human/AI division of labor where the human designs modules and the agent owns their implementation.
---

# Product documentation

These documents separate product intent from execution. Keep the documents in their lanes.
Each one answers a different question. Collapsing them makes the product follow the code instead
of the other way around.

| Document            | Question it answers                                 | Owner                     |
| ------------------- | --------------------------------------------------- | ------------------------- |
| `docs/ONE_PAGER.md` | Why does this exist, and what does it feel like?    | Human product owner       |
| `docs/PRD.md`       | Who is it for, what must it do, and how do we know? | Human, with agent support |
| `docs/ROADMAP.md`   | What are we doing next, and in what order?          | Derived from the PRD      |
| `README.md`         | How do I run and build it?                          | Engineering               |
| `AGENTS.md`         | How should an agent work in this repository?        | Engineering               |

The paths are the default convention. If the project already keeps these documents elsewhere,
use its locations and do not move them without asking. If a document does not exist yet, say so
rather than working as if it did.

The product owner writes the first draft of the one-pager. The agent may edit it for clarity but
must not invent product direction. When the product intent is unclear, ask; do not fill the gap
with plausible-sounding copy.

## docs/ONE_PAGER.md — direction and feeling

An Amazon-inspired "working backwards" press release: roughly 500 words, written in prose as if
the product already exists. It should be evocative and customer-facing.

It answers: **what changes for the customer, and why would they care?**

It contains a concrete problem scene, the promise, the experience, a customer or founder quote,
and what is available now. It does not contain personas tables, requirements, architecture,
roadmaps, or a feature matrix.

See `references/one-pager.md` for the shape, checklist, and examples.

## docs/PRD.md — the product source of truth

The PRD is where the product-y concerns live: target users, value proposition, jobs-to-be-done,
flows, requirements, success metrics, risks, and the module map. It links to the one-pager
instead of repeating it.

It should be written around **flows and outcomes**, not a feature list. A reader should be able
to trace the first five minutes, the core loop, and the recovery paths.

See `references/prd.md` for the full outline.

## The module model

A **module** is an implementation-level unit: larger than a class or function, smaller than an
app. A capability layer can be built from one or more modules. Technical layers usually live
inside a module, not between modules. Modules should be independently testable and, as much as
practical, independent of each other.

This is the unit of collaboration: the human designs the module boundary and contract, and the
agent owns the implementation inside it.

### Vocabulary

Use these words distinctly. They answer different questions and should not be used
interchangeably:

| Word           | Means                                                                                                            | Example                                            |
| -------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Capability** | A product or domain outcome the system provides. It is realized by one or more modules and is language-agnostic. | "sign a user in", "search the catalog"             |
| **Domain**     | A group of related capabilities and modules that share a boundary context.                                       | identity, catalog, billing                         |
| **Module**     | The logical design unit. It owns a capability (or part of one), a contract, and its data.                        | `catalog-search`, `identity`                       |
| **Package**    | The physical build/install unit that enforces a boundary.                                                        | a library target, workspace package, build project |
| **Service**    | A deployable or process boundary. Reserve the word for runtime separation.                                       | a background indexing worker                       |
| **Layer**      | Internal organization inside a module, or a shared cross-cutting module. Not the main axis.                      | UI, state, data access, persistence                |

"Service" is often used for any logical chunk in a monolith. In these documents, call that a
module. "Package" is not a design boundary either; it is how the build system enforces one.

A **capability** is the level at which the product is planned and the level at which language
choice makes sense: "search the catalog" does not care which language implements it. A **module** is the implementation unit that delivers it. One capability may be
delivered by several modules, possibly in different languages; a module should have one primary
capability.

### Modules, layers, and capabilities

- Decompose by **capability or domain**, not by technical layer. If the modules are
  "controllers", "services", and "repositories", every feature change crosses several modules. A
  capability module owns its work end-to-end and may have internal layers.
- Layers are useful **inside** a module. A search feature might have internal UI, state, data
  access, and persistence layers. Its external contract is the feature's public interface, not
  each internal layer.
- Shared technical concerns can be their own infrastructure modules: an API client, a design
  system, a storage adapter, an auth client. These are dependencies of capability modules, not
  the top-level decomposition.
- Start coarse. A small app may need only a handful of modules. Split when a real seam appears:
  different data ownership, different change cadence, different failure modes, or a boundary that
  must be enforced.
- A module is not automatically a service. A service implies a process or deployment boundary.
  Start with in-process modules and explicit interfaces. Extract a service only when there is a
  reason: independent scaling, isolation, a security boundary, independent release cadence, or
  separate team ownership.
- A module owns its data. Shared database tables and shared mutable state are hidden coupling
  even when the interfaces look clean.
- The contract comes before the code. Write the public interface, owned data, dependencies,
  error model, security rules, tests, and acceptance criteria first.

### Enforcing the boundary

Tooling should enforce a design that already exists, not invent one. Once the module map is
coarse but real, add enforcement early enough that code does not sprawl across boundaries. Use
the project's own ecosystem; the kinds of enforcement are the same everywhere:

- **Package or target isolation.** Give each module its own build unit with a declared dependency
  list, so an undeclared import fails to build. This is the lowest-cost first step. Examples:
  workspace packages, Swift package targets, Cargo crates, Go modules, Gradle subprojects.
- **Dependency rules.** Tag modules by scope and type and ban the imports the design forbids.
  Examples: Nx module-boundary rules, dependency-cruiser, ArchUnit, import-linter.
- **A graph-aware build tool.** A project graph, caching, and "affected" commands pay off once the
  repository has enough modules that rebuilding everything hurts.
- **A hermetic build graph** such as Bazel or Buck2 gives reproducible, strict, multi-language
  builds, but it is a much heavier tool with a steeper learning curve. Choose it only when scale,
  multi-language builds, or reproducibility justify it.

Start with bigger build units and coarse rules. Splitting one later is much easier than
untangling code that was never separated. Do not add heavy tooling before the one-pager and PRD
make the module map meaningful.

### Polyglot readiness

A project usually starts in one language and may later add another. Leave that door open without
paying for it prematurely:

- A module's language is an implementation detail. In-process modules share a runtime; crossing a
  language boundary requires a process, worker, WASM, or CLI boundary.
- At a language boundary, the contract must be language-neutral: OpenAPI, JSON Schema,
  protobuf/gRPC, AsyncAPI, or a CLI contract. One language's types are not a cross-language
  contract.
- Keep business and domain logic out of framework handlers. Web-framework request objects, native
  handles, ORM entities, and other runtime-specific types must not leak across a module's public
  interface if that module may move behind a process boundary.
- Every module or service owns its data. Do not let two languages share a database schema and
  call it integration.
- Tooling should follow the language, not fight it. Each language keeps its native toolchain in
  its own directory. A thin orchestrator such as `just`, `make`, or `mise` can run them together.
  A polyglot build graph is the strongest option when it genuinely justifies its cost; do not
  adopt one before a second language exists.
- When a second language does appear, choose the boundary deliberately: service/worker first,
  WASM for portable compute, FFI only when the coupling is worth it.
- **FFI** means Foreign Function Interface: in-process calls into code written in another
  language, usually native code. Examples are Node N-API addons, JNI on the JVM, Python
  `ctypes`/`cffi`/PyO3, Go `cgo`, and Swift's C interop. It removes serialization and network
  latency, but it couples ABIs, runtimes, build tooling, and crash domains: a crash in native code
  takes down the host. Prefer a worker/service boundary unless the FFI surface is small, stable,
  and genuinely performance-critical.

### Adoption path

Start with the primary language and its native package tooling. Add a graph-aware build tool when
the project graph, caching, and affected commands justify it, and add another language only when a
real capability benefits from its ecosystem, performance, or isolation. If the build graph becomes
genuinely polyglot, a hermetic build system is the natural next step.

To keep that path open, avoid coupling the build to one tool's custom executors or plugins. Keep
build, test, and lint steps as plain CLI commands that any orchestrator can call. The module map
and contracts should outlive the build tool.

See `references/module-brief.md` for the module brief template.

## docs/ROADMAP.md — execution sequencing

The roadmap is a consequence of the PRD, not a substitute for it. It sequences modules and
product milestones, tracks status, and records the current state honestly.

Roadmap entries written before the PRD existed are provisional. Do not treat them as product
commitments; re-derive them once the PRD exists.

One-session tasks belong in the project's task list or the PR description, never in the roadmap.

See `references/roadmap.md` for the entry template and status rules.

## Working with an agent

The division of labor is deliberate:

- **Human:** product direction, priorities, the one-pager, module boundaries, contracts, and
  acceptance.
- **Agent:** implementation inside an agreed module, tests, and documentation updates.

Practical rules:

- Do not let the agent invent product direction. If the one-pager or PRD is silent on a product
  decision, ask.
- If a request changes scope, update the PRD first, then the roadmap, then the code. If it
  changes a module boundary or contract, propose that change explicitly before implementing it.
- Keep implementation work inside one module per session where possible. That makes the context
  small, the review sharp, and the ownership real.
- Review at the seams: contracts, data ownership, error propagation, and tests. Do not review
  every line and then wonder why the module is entangled.
- Record decisions and open questions where the next person will look: the PRD for product
  decisions, module briefs for implementation decisions, and the roadmap only for sequencing.

## Workflow

1. Read the one-pager, PRD, roadmap, relevant module briefs, and the code you are changing.
2. Classify the request: product direction, requirements, module design, implementation, or
   sequencing.
3. For a one-pager request: do not draft the product vision unless the human asks. Ask the
   product questions, then edit for clarity and voice.
4. For a PRD request: use the reference template, keep product concerns separate from
   implementation detail, and include a module map.
5. For a module request: write or revise the module brief and contract before coding.
6. For a roadmap request: derive the sequence from the PRD and update status, current state, and
   next actions.
7. For code: implement inside the module, add tests, and run the repository checks.

## Anti-patterns

- Turning the one-pager into a feature list or requirements document.
- Using the PRD as a roadmap, or the roadmap as the product spec.
- Splitting modules by technical layer and calling the result decoupled.
- Creating microservices before there is an operational reason.
- Leaking framework, ORM, or runtime-specific types across a module contract.
- Assuming the current language will own every future module.
- Adopting one build system for every language before a second language exists.
- Letting the agent invent the product vision or silently expand scope.
- Letting implementation cross module boundaries without an explicit contract change.
- Duplicating the same content across documents instead of linking to the source of truth.

## References

- `references/one-pager.md` — press-release shape, voice, and review checklist.
- `references/prd.md` — full PRD outline, including the module map.
- `references/module-brief.md` — contract-first module template.
- `references/roadmap.md` — status rules and project entry template.
