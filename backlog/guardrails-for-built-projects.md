---
backlog_item_uuid: 712f3760-49ad-41a2-bce0-493d6412a973
backlog_item_slug: guardrails-for-built-projects
title: "Running this engine's guardrails in the projects it builds"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "This engine first implements a ratified design in a project repository, or the kernel lets a repository select another repository's guardrails"
concerns: [guardrails]
related_records:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Running this engine's guardrails in the projects it builds

## What

`guardrail:inventory-conformance` and `guardrail:pattern-conformance` review the code a Change adds to a project this engine builds. They are written here, but nothing runs them there: a repository selects only the kernel's guardrails and its own (the kernel's `guideline:review-battery` § What Qualifies as a Guardrail), and a project this engine builds holds neither this engine's guardrails nor a way to select them. This repository holds no built code, so it does not select them either. Category: gap.

## Why It Matters

Until they run, the inventory and every pattern's Conformance Question are checked only by whoever reviews the Change, unprompted, so two reviews of the same Change can differ, and a departure from a pattern can merge unnoticed.

## Context to Resume

- Made by `decision:2026-12-09-shapes-in-the-implementation-standards-are-patterns`.
- Options: the kernel lets a repository select guardrails from a repository or standard module it pins (as standard modules already provide closed-question checks, the kernel's `guideline:review-battery` § Standard Module Closed-Question Guardrails); or this engine's guardrails move into a standard module a built project selects.
- `backlog:function-inventory-extractor` would turn most of the inventory check into a program.

## Intended Shape

A project this engine builds selects both guardrails in its `.engine-review.yaml`, read at the version of this engine it was built against, and the review battery runs them on each Change there. Both guardrails then become `active`.
