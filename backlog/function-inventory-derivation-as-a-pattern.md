---
backlog_item_uuid: cfa26c23-ff7e-449f-be90-ec8e458c9300
backlog_item_slug: function-inventory-derivation-as-a-pattern
title: "The function-inventory derivation as a repeatable-procedure pattern"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "The app standards import merges into main"
concerns: [repository-structure]
related_records:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
  - {record_kind: guideline, record_uuid: 723d306e-f6a9-4c29-b477-17a1ee183253, record_title: "Deriving the same function inventory and call graph"}
---

# The function-inventory derivation as a repeatable-procedure pattern

## What

`guideline:deriving-the-function-inventory` § The Procedure is a numbered sequence every session follows, in order, with a worked example: a `repeatable-procedure` pattern filed as a guideline. Convert it: the steps and the example become a pattern of their own; the converging-triggers table stays as a decision table, in `guideline:layered-functions`; § Placing and Naming Units cites the project-layout and naming patterns; § Reuse and Duplication cites the shared principles (`backlog:cite-the-shared-naming-and-principle-modules`). Category: improvement.

## Why It Matters

It is the centre of the claim that two sessions given the same design produce the same inventory. As a pattern it is applied as stated and can carry a Conformance Question that `guardrail:inventory-conformance` asks.

## Context to Resume

- Deferred because the staged app standards import changes this guideline (its validation wording); converting it now would conflict with that import, which merges first.
- The review that proposed it ranked it the highest-value conversion in this engine.

## Intended Shape

`patterns/repeatable-procedure/deriving-the-function-inventory.md` holds the steps and the example; the guideline keeps only what is weighed, or is retired with its citations moved to the pattern; `guardrail:inventory-conformance` cites the pattern.
