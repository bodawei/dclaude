# Module brief

A module is an implementation-level unit: larger than a class or function, smaller than an app.
It owns a capability end-to-end and exposes a contract to the rest of the system. The human
designs the boundary; the agent owns the implementation inside it.

A module is not a service. A service is a deployable or process boundary. A package is the
physical build/workspace unit that enforces the module boundary. Use the words distinctly.

Write the brief before the code. If the brief cannot be written clearly, the module is not ready
to implement.

## Template

```markdown
# Module: [name]

## Purpose

The capability this module owns, in one or two sentences. What user or system outcome depends on
it?

## Capability served

The product or domain capability this module contributes to. Capabilities are language-agnostic;
a capability may be delivered by more than one module.

## Language / runtime and boundary

The implementation language and runtime. State whether the module runs in-process, as a worker or
service, as WASM, or as a CLI. If it may move behind a process boundary or to another language,
say so here.

## Contract format

For an in-process module, the public interface in the implementation language is usually enough.
For a cross-language boundary, use a language-neutral contract: OpenAPI, JSON Schema,
protobuf/gRPC, AsyncAPI, or a CLI contract. Do not use one language's types as the contract for a
module written in another.

## Package / build unit

Where it lives: a workspace package, a library target, a build-system project, or a folder inside
a larger package. The package is the enforcement mechanism; the module is the design unit.

## Owns

- The responsibilities and data this module is the source of truth for.

## Does not own

- Nearby responsibilities that belong elsewhere. This is often the most useful section.

## Public interface

The contract other modules may use: API routes, function signatures, events, or types. Include
request/response shapes and error cases. Internal helpers are not part of the contract.

## Data ownership

What data this module owns, where it lives, and who may read or write it. State explicitly if
the module must not share a table or mutable store with another module.

## Dependencies

- Allowed dependencies: modules, libraries, or services this module may use.
- Forbidden dependencies: things it must not reach into.
- Direction: which modules may depend on this one, and which must not.

## Error model

What can fail, what the caller sees, and what is retried, surfaced, or swallowed. Do not invent a
new error shape if the codebase already has one.

## Security and permissions

Who may call the interface, what is authenticated, what is authorized, and what must never be
logged. Link to the threat model or security project entry.

## Performance and limits

Expected load, timeouts, caps, backpressure, and what happens when a limit is reached.

## Observability

Logs, metrics, and events that make the module's behavior understandable in production. Do not
log secrets or user content.

## Tests and acceptance

- Unit tests for the module's contract and edge cases.
- Integration tests at the module boundary.
- The acceptance criteria that must pass before the module is considered done.
- Any fake or fixture the tests need so they do not depend on a real external system.

## Migration and rollout

If the module replaces existing code, say how the change is sequenced and what can be removed
after it lands.

## Open questions and decisions

What is unresolved, who owns it, and what was already decided. Record the reason, not just the
choice.

## Definition of done

A short checklist: contract implemented, tests passing, docs updated, no forbidden dependencies,
and the acceptance criteria met.
```

## Rules of thumb

- One capability per module. If the purpose needs "and", it may be two modules.
- Contract first, implementation second. The agent should not discover the public interface while
  writing the code.
- Prefer in-process modules. A service is a deployment boundary; extract one only for scaling,
  isolation, security, independent release cadence, or separate ownership.
- Decompose by capability, not by controller/service/repository layers.
- A module may have internal layers. Other modules use only its public interface.
- Shared technical concerns — an API client, a design system, a storage adapter — can be
  infrastructure modules. They are dependencies, not the top-level decomposition.
- Start coarse. Split when data ownership, change cadence, failure modes, or enforcement needs
  diverge.
- Make the boundary real with the build system: a separate package or target for isolation, and a
  dependency-rule check for the imports the design forbids.
- The human owns the boundary and acceptance. The agent owns the code and tests inside it.
- One module per implementation session where possible. If a change crosses a boundary, propose a
  contract change first.
- Language is an implementation detail. Keep framework, ORM, and runtime-specific types out of the
  public contract so the module can later move behind a process boundary or to another language.
- A cross-language boundary needs a language-neutral contract. One language's types do not travel.
- Do not add a second runtime or a polyglot build system until a real capability needs it. Leave
  the door open by keeping the boundary clean, not by building the doorway in advance.
