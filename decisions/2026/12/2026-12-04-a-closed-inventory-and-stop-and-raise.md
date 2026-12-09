---
decision_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef
decision_slug: 2026-12-04-a-closed-inventory-and-stop-and-raise
title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"
record_schema_version: 1
scope: repository
decided_on: 2026-12-04
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects

## Challenge Statement

`guideline:taking-in-a-design` let a session make any choice neither the design nor the standards determined and record it as an Assumption, and no standard said who decides whether a caller waits, which steps run concurrently, or the order of effects. The second comparison trial of design detail (2026-12-02), which gave several implementation sessions the same use case at different levels of design detail, found that every session, at every level, listed 13 to 21 choices no document decided; that one undecided input split the sessions by whether failure precedence across several reads was stated; that "keep unproduced work inline and report it" let sessions agree while four gaps in the responsibility types stood; and that the content site's only production defect was an unstated ordering.

## Decision

An implementation's function inventory is closed: it has exactly the functions the rules produce, and work no rule produces is raised before it adds a function or changes a result at a boundary, otherwise done inline and reported. A difference the design, its types and the standards left undecided is reported, never chosen by this engine. The design decides everything that can be observed, concurrency included; this engine decides spelling, library-or-hand-written where only a kind of package is named, unobservable performance technique, and the code change. Every session reports the choices no document decided, and this engine rules only on those whose home is one of its standards.

The composed-function Decision (`decision:2026-12-04-every-function-has-one-responsibility-to-test`) is one of the rules that produce the inventory, not a licence to add units: a composed function for work no responsibility in the design covers is raised.

The standard: `guideline:taking-in-a-design` § When the Design Is Incomplete or Wrong, § What the Design Decides and What This Engine Decides and § Reporting What No Document Decided; `guideline:deriving-the-function-inventory` (steps 6 and 8); `guideline:data-state-and-precision` § Concurrency and Performance; `guideline:core-rules` R02; each language's stack adapter § Signatures and Asynchrony.

## Rationale

Convergence means that sessions given the same design produce the same functions, behaviour and results. A choice left to each session is a place where they can differ, and agreement on a choice nobody made hides the gap rather than closing it. The trial showed both: sessions whose documents said "all reads complete, then precedence" agreed on which failure wins, while the others mostly answered the other way; and sessions that kept unproduced work inline agreed with each other while gaps in the type definitions stood unreported. A closed inventory with naming templates in this engine's standards alone reached 0.91 agreement on names. Stopping for anything that would add a function or change a boundary result closes the gap that "keep it inline and report" left open, and keeps inline work from lowering the coverage bar.

The division of who decides follows what a choice affects. Whether a caller waits, whether a service answering a client gets data from another service in a synchronous or an asynchronous call, and whether a long-running task runs in the background so it does not block execution are design choices: they change what a client sees and how the system behaves, and a design that leaves them open has left behaviour to chance. The design may also require specific internal packages or kinds of package through its standards. Concurrency is worth specifying in the design when it improves performance, which is sometimes obvious and sometimes needs experiment. Leaving technique that cannot be observed to this engine means it is not handicapped when an experiment shows a better alternative: performance backed by evidence beats performance backed by supposition. Putting every performance choice in the design would fix supposition there, where an experiment could not replace it.

The cost is more stops while designs and type definitions are incomplete. That cost falls as the types mature, while the alternative's cost, silent divergence, does not.

**When to revisit:** when technique this engine adds proves observable in practice; when stop-and-raise halts work more often than it prevents divergence; when designs carry expanded inventories and the derivation procedure's role shrinks.

## Options Considered

### A closed inventory, stop-and-raise, and a stated division of decisions (chosen)

The functions are exactly those the rules produce; anything else that adds a function or changes a boundary result stops the session; the design decides observable behaviour and this engine decides only unobservable technique and spelling.

**Advantages**

- What reaches a boundary or adds a function is never one session's choice, so sessions cannot silently diverge on it.
- Gaps surface as reports instead of hiding behind agreement, so the design and the type definitions improve.
- Timing, synchronous or asynchronous calls and background work, which change what a client sees, are settled once in the design.
- This engine keeps room for performance it can prove by experiment, so evidence can replace supposition.

**Disadvantages**

- More stops while designs and type definitions are incomplete.
- Every session must list and tag the choices no document decided, which adds work to each change.

### Make the choice and record it as an Assumption (the earlier standard)

A session decides anything the documents leave open and records the choice in its Change.

**Advantages**

- Work never stops.

**Disadvantages**

- Sessions agree on answers nobody chose, and gaps stay hidden behind agreement.
- Different sessions can still choose differently on inputs a trial did not cover, so behaviour depends on which session wrote the code.
- Inline work produced this way escapes the design's test cases and lowers the coverage bar.

### Every performance choice in the design

The design fixes concurrency, caching and every other technique, observable or not.

**Advantages**

- Nothing, observable or not, is left to this engine.

**Disadvantages**

- Supposition is fixed in the design, and an experiment that finds a better technique cannot replace it without a design change.
- Overspecifies the design with detail that does not change results.

## Consequences

- `backlog:gap-and-fault-reports-to-the-design-side` now knows what a report carries; the result kind that carries it is still open.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
