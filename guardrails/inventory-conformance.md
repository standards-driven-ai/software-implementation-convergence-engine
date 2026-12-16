---
guardrail_uuid: 893647e4-240a-48ac-b983-e3945dca0c53
guardrail_slug: inventory-conformance
title: "Inventory Conformance"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
enforces:
  - {record_kind: guideline, record_uuid: 5cb01e1d-eada-4822-b93a-01f3ad9e63cb, record_title: "Core rules"}
  - {record_kind: guideline, record_uuid: 723d306e-f6a9-4c29-b477-17a1ee183253, record_title: "Deriving the same function inventory and call graph"}
  - {record_kind: guideline, record_uuid: 4317e46e-2a44-4886-8e11-0a7d02d26575, record_title: "Layered function architecture"}
related_records:
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
---

# Inventory Conformance

Does the code a Change adds to a project this engine builds hold exactly the function inventory and call graph its design and this engine's derivation give: every responsibility fulfilled, every test case built, and no unit, layer or edge the derivation does not give?

It runs where the review battery reviews a project this engine builds, against the design version the Change pins (`pattern:design-intake`). This repository holds no built code and does not select it (`backlog:guardrails-for-built-projects`). It is the review that stands in for the inventory conformance check of `registry:code-checks` until `backlog:function-inventory-extractor` exists.

## Checklist

- **Every responsibility fulfilled.** Each responsibility the design defines for the cases the Change builds is fulfilled by one unit (`guideline:core-rules` R02).
- **Every test case built.** Each test case the design lists for those cases has a test named by `pattern:test-names`.
- **Layers and edges as derived.** Each unit sits in the layer, and has the call edges, that `guideline:deriving-the-function-inventory` gives for its responsibility; calls point down only and form a DAG (`guideline:layered-functions` § The Call Graph).
- **A closed inventory.** No function exists that neither the design's responsibilities nor the derivation produce, and no use-case function serves no case in the design (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`).
- **Names from the design.** Each function, result and constant the design names is named by spelling its id under the stack's names pattern (`pattern:python-names`, `pattern:typescript-names`).
- **One call per entry.** Each entry shell calls exactly one use-case function (`pattern:entry-shell`; `guideline:core-rules` R05, the half no import tool covers).
- **Undecided work reported.** Work no rule produced is listed in the Change, tagged as `guideline:taking-in-a-design` § Reporting What No Document Decided says.
- **What is reviewed.** The Change's source and test files, read with the pinned design.

## Findings

Per `pattern:review-findings`. A responsibility with no unit, a listed case with no test, a unit or edge the derivation does not give, or a name not spelled from the design's id is a `violation`, naming the unit or case. A unit whose layer or edges the design and the derivation do not settle is an `escalation`, raised to the design's owner.
