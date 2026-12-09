---
pattern_uuid: 62a635b6-714c-4758-a29b-5263a47511d8
pattern_slug: mutation-survivor-triage
title: "Addressing every surviving mutant"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Addressing every surviving mutant

## Applies To

What this engine does with a mutation-testing run, so that every surviving mutant is addressed and none is left standing unexamined. Carried out by this engine at the end of a block of work or before a release, on request, never on every change (`guideline:testing` § Mutation Testing); its outcome is read by the reviewer of the Change and, for a survivor the design does not state, by the design's owner. Why every survivor is addressed: `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`.

## Shape

1. **Run** the stack's mutation tool (each stack adapter § Tooling) in slices, keeping incremental results.
2. **Read the scores separately**: mutants killed of those covered, and mutants covered of all.
3. **Take each survivor in turn** and give it exactly one outcome:
   - **A gap in the tests or the code**: kill it with a behavioural test, or, where the mutant is equivalent, remove it by simplifying the code.
   - **Behaviour the design does not state**: report it to the design's owner as such; never kill it with a test of this engine's own invention (`decision:2026-12-04-test-names-derive-from-case-ids`).
   - **An acceptable survivor**, one of: a configuration constant, error-message formatting, a dependency configuration parameter, a defensive default. List it, and suppress it with a line-level pragma naming the mutator and the reason (each stack adapter § Mutation Pragmas).
4. **Confirm none is left**: every survivor of the run has one of the three outcomes.
5. **Record** in the Change the scores and, for each survivor, its outcome.

## Example

A run over `utils/` with three survivors:

| Survivor | Outcome |
| --- | --- |
| `decide_is_affordable`: `<=` mutated to `<` | Gap: killed by a test at the limit, `test_decide_is_affordable_c4` |
| `format_order_line`: the separator string mutated | Acceptable, error-message formatting: `# pragma: no mutate` with the reason |
| `apply_discount`: rounding of a negative total mutated | The design states no rule for negative totals: reported to the design's owner |

Scores: 41 of 44 covered killed; 44 of 46 covered.

## Conformance Question

> Does the Change give the run's two scores and, for every surviving mutant, exactly one of the three outcomes, with each suppressed survivor of an acceptable kind and its pragma naming the mutator and the reason?
