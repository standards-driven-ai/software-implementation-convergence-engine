---
decision_uuid: 3af050eb-caa6-401a-9fce-8bd65d836932
decision_slug: 2026-12-09-stack-adapter-rules-ratified-as-written
title: "The stack adapters' parameter-order, asynchrony, concurrent-group, constant and test-name rules are ratified as written"
record_schema_version: 1
scope: repository
decided_on: 2026-12-09
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T12:01:10Z"}
extends:
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
---

# The stack adapters' parameter-order, asynchrony, concurrent-group, constant and test-name rules are ratified as written

## Challenge Statement

Four Decisions ratified on 2026-12-08 call for fixed rules in the stack adapters and the names patterns, and the rules were written into those standards as the agent's proposals, each marked "awaiting ratification". The Decisions settle that a fixed rule spells or orders these things; the rules themselves were not ratified. Until they are, two sessions may treat a rule as binding or as open, and their code can differ in parameter order, `async` declarations, how a concurrent group is joined, how a TypeScript constant is spelled, or how a test is named.

## Decision

The four rule sets are ratified as written, each in the standard that holds it:

1. **Asynchronous declaration and a concurrent group the design states:** `guideline:stack-adapter-python` and `guideline:stack-adapter-typescript` § Signatures and Asynchrony, the "Asynchronous declaration" and "A concurrent group the design states" rules (called for by `decision:2026-12-04-a-closed-inventory-and-stop-and-raise`).
2. **Parameter order:** the same two guidelines, § Signatures and Asynchrony, the "Parameter order" rule (called for by `decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`).
3. **The TypeScript constant spelling:** `pattern:typescript-names` § Shape, the Constant row (called for by `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 5).
4. **The test-name spelling:** `pattern:python-names` and `pattern:typescript-names` § Shape, the Test name row (called for by `decision:2026-12-04-test-names-derive-from-case-ids`).

Each rule's "the agent's proposal, awaiting ratification" marker is removed; nothing else in its text changes. A case these rules do not settle is raised, as any undecided difference is (`guideline:taking-in-a-design` § When the Design Is Incomplete or Wrong).

## Rationale

The earlier Decisions chose the mechanism, a fixed rule per stack adapter, and left only the wording of each rule open. Ratifying that wording as written makes every rule binding at once, so two sessions given the same design order parameters, declare asynchrony, join concurrent work and name constants and tests the same way. The four earlier Decisions are sealed and still describe the rules as proposals; this record adds the ratification without changing them (`decision:2026-11-26-later-records-relate-to-earlier-ones`).

**When to revisit:** when a convergence trial finds sessions diverging under one of these rules (`guideline:checks-and-automation`); when a language's idioms make a rule awkward enough to need a recorded divergence.

## Options Considered

### Ratify the four rule sets as written (chosen)

**Advantages**

- Every rule binds now, so sessions stop diverging on them.
- No rule text changes, so nothing written under the proposals needs revisiting.

**Disadvantages**

- Any weakness in the wording is now a ratified rule, changed only by a later Decision.

### Change some rules before ratifying

**Advantages**

- A rule could be improved before it binds.

**Disadvantages**

- No change was asked for, and the rules stay open meanwhile.

### Leave them as proposals

**Advantages**

- Nothing to record.

**Disadvantages**

- Sessions keep treating the rules differently, which the earlier Decisions set out to prevent.

## Consequences

- The markers are removed from `guideline:stack-adapter-python`, `guideline:stack-adapter-typescript`, `pattern:python-names` and `pattern:typescript-names`, and each cites this Decision.
- The backlog item that held the four rule sets is resolved and deleted.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
