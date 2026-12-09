---
pattern_uuid: 0c68d4af-e172-406b-9bb2-237613d2106a
pattern_slug: test-names
title: "Test names from the design's cases"
record_schema_version: 1
scope: repository
standing: active
pattern_type: naming-format
related_records:
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Test names from the design's cases

## Applies To

The name every test this engine writes gives itself, so it traces to the design's case and criterion. Written by this engine for each test (`guideline:testing` § Tests Prove Criteria); read by anyone tracing a test to the design, and by the inventory conformance check (`guardrail:inventory-conformance`). Why: `decision:2026-12-04-test-names-derive-from-case-ids`. The spelling in each language: `pattern:python-names`, `pattern:typescript-names`.

## Shape

### A design with case ids

| Part | Holds |
| --- | --- |
| Case id | The design's id for the case the test builds, exactly; spelled by the stack's names pattern |

Nothing is added: no layer, module or type prefix beyond what the stack's names pattern adds.

### A design without case ids

| Part | Holds |
| --- | --- |
| Use-case id | The design's id of the use case the criterion belongs to |
| Criterion | `AC-` followed by the criterion's number |
| Separator | `: ` |
| Behaviour | What the test shows, in a few words |

## Example

- With case ids, the case `decide-is-affordable-c3`: `test_decide_is_affordable_c3` in Python; `it("decide-is-affordable-c3", …)` in TypeScript.
- Without, criterion 3 of `register-account`: `register-account AC-3: rejects an address already registered`.

## Conformance Question

> Is every test named by the design's case id, spelled by the stack's names pattern, or, where the design gives no case ids, titled with the use-case id, `AC-` and the criterion's number, `: ` and the behaviour?
