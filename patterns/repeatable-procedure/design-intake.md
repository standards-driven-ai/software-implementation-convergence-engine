---
pattern_uuid: cca0d1c2-e41a-43a7-bd48-3af3ad6f1f1d
pattern_slug: design-intake
title: "Taking in a ratified design"
record_schema_version: 2
scope: repository
standing: active
pattern_type: repeatable-procedure
governed_by:
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Taking in a ratified design

## Applies To

What this engine does with a ratified technical design before the first line of code: confirm it can be built, find what changed, and plan the work. Carried out at the start of every implementation whose basis is a design (`guideline:taking-in-a-design`); a ratified design is the approval, so nothing else needs a person's agreement before work starts (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`). Any check that fails stops the work and is raised to the design's owner (`guideline:taking-in-a-design` § When the Design Is Incomplete or Wrong).

## Shape

1. **Confirm the design is ratified.** If it is not, refuse and raise (`guideline:core-rules` R01).
2. **Name it** by the design's UUID alone, with no commit or design version (`decision:2026-12-09-implements-names-the-design-by-uuid-and-standards-by-uuid-slug-and-version`).
3. **Confirm every case meaningful to a user has its responsibilities and its test cases**, numbered so tests can cite them.
4. **Confirm the design names its stack**, and select `implementation-core` and every stack adapter whose condition the stack meets (`registry:guidelines` § Stack adapters). A stack element with no stack adapter is raised before work starts.
5. **Confirm any migration the design needs has its plan** in the design (`guideline:migrations`).
6. **Find what changed** in the overall system design since the work last built from it, as the kernel's local version index shows it (`decision:2026-12-08-the-kernel-keeps-a-local-version-index`).
7. **Break that change down** into an implementation plan.
8. **Distribute the work**, in sequence or in parallel as the plan's dependencies allow (`guideline:checks-and-automation` § Parallel Agents).

## Example

The orders design, ratified. Each of its three use cases has its responsibilities and numbered cases; the stack is TypeScript with React and one Python service, so `implementation-core`, the TypeScript, React and Python stack adapters are selected; the one migration has its plan. Since the work last built from it, the design added a currency code to orders; the plan has three parts, two of them independent, so they run in parallel.

## Conformance Question

> Does the Change name the design by its UUID alone, and was each confirmation in this pattern passed before the first line of code?
