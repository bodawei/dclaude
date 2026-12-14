# Writing a module ERD

An ERD (Engineering Requirements Document) specifies one module: its public
types, its public functions, and how they work underneath. It lives in
`docs/ERD-<Module>.md`. The PRD gives the product overview; the ERD links to it
and does not repeat it.

The examples below come from a Swift module that reads events from a remote site. Where a rule
names a Swift feature, apply the equivalent in the module's own language.

## Shape

In this order:

1. Purpose, capability served, language and boundary, package and dependencies,
   owns, does not own.
2. Public data types (one subsection per type).
3. Public functions (one subsection per function).
4. Error model.
5. Logging and metrics.
6. Appendix: open issues, with a "MUST resolve before declaring spec done" list.

Material that has not been reworked yet goes below a clearly marked cutoff, and
nothing above the cutoff depends on it.

## One rule, one place

- Every testable rule is a `PREFIX-N` requirement, stated once. Prose explains
  how or why and leaves the rule to the requirement. If prose and a requirement
  say the same thing, cut the prose. If they say different things, that is an
  error in the spec: resolve it before implementing.
- Rules that apply to every function (errors, logging, metrics) go in their
  shared section. A function's section lists only where it differs ("As in §10,
  with two additions: …").
- When two requirements overlap, merge them into one and retire the other.

## Requirement IDs and wording

- Prefix by function or type: `FETCHREGION-`, `CREATESESSION-`, `AREA-`,
  `LOG-`, `METRIC-`. Use plain counters (`FETCHREGION-6`, not `FETCHREGION-6A`).
- Write "`fetchRegions` shall …": name the subject and use "shall".
- Before the first draft of the spec is frozen, IDs may be renumbered freely.
  Once it is frozen, IDs are permanent: retire one in place,
  `**FETCHREGION-14** *[RETIRED — merged into FETCHREGION-13.]*`, or leave a
  gap, and give new requirements the next free number.
- Every failure requirement names the error case it throws
  (`networkError`, `httpError`, `apiError`, `parsingError`, …). If the case is
  not known yet, write "[Error type TBD]" so the gap is visible.
- Try to group a function's requirements by its logical phases of operation
  (for example request, parse, validate).

## Public contract versus implementation

Each function section has two parts.

- **The contract**, first: the signature, plus requirements a caller can
  observe. It speaks in the caller's terms: what is returned, what is thrown,
  what the caller may do with the result. Endpoints, cookies, payload fields and
  DTOs stay out of it.
- **Implementation details**, after it: the endpoints, payloads, mapping,
  processing order, concurrency limits, and internal requirements that still
  bind tests (for example "shall never log the `PHPSESSID` value").

Properties a caller relies on belong with the type: whether it can be
serialized (`Codable` in Swift), whether it is safe to share across concurrent
calls, and what decides its identity.

## Data types

- Every code block compiles, including the conformances or interfaces it declares.
- If the encoded form is custom, show the JSON for every case and say how a
  decoder tells the cases apart.
- Define identity explicitly. When equality uses only some stored properties,
  write the equality and hashing explicitly (in Swift, `==` and `hash(into:)`)
  and add an `AREA-1`-style requirement saying what equality uses. Identity
  fields are immutable and are set when the value is created.
- A key derived from several fields (such as `fullyQualifiedName`) states its
  exact format and which characters the parts must never contain.
- Surface human-readable values in public types, and keep the remote system's internal
  identifier forms inside the module.

## Describing a remote API

For each endpoint, under the function's implementation details:

- the method and full URL, and its query parameters;
- the response envelope, and each element's shape, in a short pseudo-schema;
- one real captured example;
- observed quirks, marked as observations ("appears to", "seems").

Then say how the payload maps to the public types:

- Decode into private DTOs that mirror the wire format. Decode only
  the fields that are used, so changes elsewhere in the payload cannot break the
  call.
- Map DTOs to public types in a separate step. Value checks (lengths, forbidden
  characters, matching between endpoints) happen there.
- When results from several calls depend on each other, state the processing
  order and which result is the source of truth.

## Tolerated bad data and edge cases

- For each kind of bad data that is skipped rather than thrown, say exactly what
  is dropped (one field, the item, the whole collection) and that a warning is
  logged.
- State what an empty result means: an error, or a valid empty return.
- If the order of a returned array is part of the contract, give the sort key.

## Open issues

Anything that blocks a requirement goes in the appendix, and an inline marker
(`[Error type TBD]`) at the requirement points to it.

## Review checklist

A section is ready to implement when every item holds:

- every code block compiles;
- every rule appears exactly once, and no prose contradicts a requirement;
- every failure names its error case, or carries a visible TBD marker;
- the contract names no wire details;
- every skipped-data case says what is dropped;
- every open question is in the appendix.
