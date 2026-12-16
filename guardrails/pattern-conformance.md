---
guardrail_uuid: 1c47b677-5afe-41a5-acb6-d3ed5627d524
guardrail_slug: pattern-conformance
title: "Pattern Conformance"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
related_records:
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
---

# Pattern Conformance

Does each file a Change adds or changes in a project this engine builds, and each procedure the Change records, follow every pattern of this engine that applies to it?

One guardrail covers every pattern in `registry:patterns`, each specifically, through the pattern's own Conformance Question. It runs where the review battery reviews a project this engine builds. This repository holds no built code and does not select it (`backlog:guardrails-for-built-projects`).

## Checklist

- **Which patterns apply.** A pattern applies when the changed file or the Change is an instance of what its Applies To names, within the stack adapters the design selects (`pattern:design-intake`, step 4). By type: a `data-shape` pattern applies to the configuration file or the record it names; a `naming-format` or `interface` pattern to the code it names; a `repeatable-procedure` pattern to work the Change says it carried out, and to what that work left.
- **Each applicable pattern's Conformance Question**, asked of each instance: answered from the instance and the pattern alone. A pattern with no Conformance Question is compared with its Shape.
- **A pattern added later** to `registry:patterns` is covered the same way, with no change to this guardrail.

## Findings

Per `pattern:review-findings`. An instance whose answer is no is a `violation`, naming the pattern, the instance and the part of the Shape it departs from. An instance whose pattern's Applies To does not settle whether it applies is an `escalation`.
