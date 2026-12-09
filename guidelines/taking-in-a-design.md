---
guideline_uuid: 7a988292-7373-4bc5-859c-94f4e78fc6e4
guideline_slug: taking-in-a-design
title: "Taking in the design it builds against"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
---

# Taking in the design it builds against

What this engine accepts as the basis for work, what it checks before writing code, and what it does when the basis is incomplete. Boundary: `decision:2026-11-27-what-this-engine-produces-and-takes-in`.

## Two Bases, Nothing Else

1. **A ratified technical design** (result kind `technical-design`; its definition comes later). The design fixes responsibilities, drawn from a registry of responsibility types with parameters, and language-neutral test cases; it gives each function a language-neutral id and names its data fields and results; spelling and parameter order are this engine's, by the stack adapter's rule (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`). For a user interface, the design also brings the visual design system and the interaction guides the design side designed. Implementation fulfils it under these standards; it never authors or changes the design, the visual design system or the interaction guides: a gap, a conflict with a standard, or a plan that cannot work is raised to the design's owner.
2. **A standard in force**, for upkeep only: a vulnerable dependency updated, drifted code brought back to its design or standard (ruling 2026-11-24). Upkeep changes nothing a user can do; if it would, it needs a design.

Work with neither basis is refused and raised (`guideline:core-rules` R01).

## A Ratified Design Is the Approval

A ratified design is approved for implementation; no further plan needs a person's agreement before work starts (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`). A design describes the whole system, not a change record, so this engine:

1. recognizes what changed in the overall system design since the work last built from it;
2. breaks that change down into an implementation plan;
3. distributes the work, in sequence or in parallel as the plan's dependencies allow (`guideline:checks-and-automation` § Parallel Agents).

## Intake Checks

Before the first line of code, the session confirms:

- the design is ratified, and the session names the design it builds against by its UUID, with no commit or design version (`decision:2026-12-09-implements-names-the-design-by-uuid-and-standards-by-uuid-slug-and-version`), and finds what changed since the work last built from it;
- every case meaningful to a user has its responsibilities and test cases, numbered so tests can cite them (guide:testing-practices line 7);
- the design names its stack, so stack adapters can be selected (§ Selecting Stack Adapters);
- any migration the design needs has its plan in the design (`guideline:migrations`).

## When the Design Is Incomplete or Wrong

- **A gap the design should fill** (a missing criterion, an undecided contract, an edge the design never mentions): stop and raise it to the design's owner. Never fill a design decision in code. A behaviour found with no specification is a gap to propose, not to test into existence (guide:testing-practices line 8).
- **A detail below the design's resolution** that the core standards determine (how a name is spelled, the order of parameters, a module path, or a function's name where the design gives no id): derive it by `guideline:deriving-the-function-inventory`.
- **Work no rule produces** (a closed inventory, `decision:2026-12-04-a-closed-inventory-and-stop-and-raise`): if it would add a function or change a result at a boundary, stop and raise it. Otherwise proceed inline and report it. A difference the design, its types and the standards did not decide is a gap to report, never this engine's choice.
- **A design that conflicts with a standard in force**: code conforms to standards, never the reverse (baseline line 116); raise the conflict rather than choosing silently.

## What the Design Decides and What This Engine Decides

The design decides (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`): the stack, contracts, record shapes, failure outcomes and failure precedence across several effects; which responsibilities exist, their layers and edges; whether a caller waits at once, for completion or for a callback, concurrent groups and their join rule, and background work; build-time, request-time or client, ordering between asynchronous parties, and whether a repeated effect is repeated or reused; the order of effects, the ceiling on the number of calls, staleness, caching, size and time limits; text a client sees, telemetry fields and behaviour on inputs the cases do not list; any named package a standard binds; and function ids, data field names and result names.

This engine decides:

- spelling, parameter-order convention, module placement and asynchronous declaration, by its stack adapters' fixed rules (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`);
- library or hand-written, where the design states only a kind of package, under `guideline:dependencies-and-supply-chain`;
- performance technique that cannot be observed, and the algorithm inside the design's ceilings (`guideline:data-state-and-precision` § Concurrency and Performance);
- the code change from the current state to the design.

## Reporting What No Document Decided

Every session lists, in its Change, the choices no document decided, each tagged: found by reading or by running; blocks or proceeds; and its home (the design or a type definition; one of this engine's standards; a missing or ambiguous criterion; a platform fact learned by running; a new type). This engine rules on the reports whose home is one of its standards; the others go to the design's owner (`backlog:gap-and-fault-reports-to-the-design-side`). A ruling reaches existing, tested code only when its design next changes.

## Selecting Stack Adapters

Stack selection belongs entirely to the design: it names its languages and frameworks (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`). The session applies `implementation-core` and every stack adapter whose condition the stack meets (`registry:guidelines` § Stack adapters). A stack element with no stack adapter (a language this engine has none for) is raised before work starts, never improvised.

The standard tooling for an implementation language (its package manager, type checker, linter, test and mutation tools) is a selectable standard, defined in that language's stack adapter for this engine's use. Any tooling built here, rather than selected, gets a technical design from the design side first (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline §3, lines 69, 84
- baseline §7, lines 113-116
- guide:testing-practices, lines 7-9
- ruling:2026-11-22 and 2026-11-23 (design and implementation are separate; the handoff is a ratified design)
- ruling:2026-11-24 (work is built on a confirmed use case or a standard in force)
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (a ratified design is approved for implementation; stack selection is the design's; tooling is a selectable standard)
