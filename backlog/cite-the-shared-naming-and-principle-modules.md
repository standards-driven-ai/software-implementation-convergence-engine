---
backlog_item_uuid: 3ce229f0-7b00-49c9-90cb-ad95a01b4f27
backlog_item_slug: cite-the-shared-naming-and-principle-modules
title: "Cite the shared naming-rules and principles modules in place of their restatements"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [debt]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "This engine selects the general naming-rules and principles standard modules"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Cite the shared naming-rules and principles modules in place of their restatements

## What

`guideline:naming-and-interfaces` § Naming restates the naming rules the shared `general/naming-rules` standard module holds, and `guideline:precedent-scope-and-vendors` § Precedent and § Deferral restate principles the shared `general/principles` module holds (correct design over shortcuts, check before inventing, follow the precedent or explain the deviation, work conforms to standards, defer with a recorded trigger). Replace each restatement with a citation. Category: debt.

## Why It Matters

Three copies of the same naming rules, across this engine, the design side and the shared module, drift apart.

## Context to Resume

This engine selects no standard module yet (`task module -- list`: nothing locked), so lint cannot resolve a citation of the shared modules' records. Selecting them is a change to this engine's dependencies, outside the conversion that found this.

## Intended Shape

Both modules selected and pinned; the two guidelines keep only what is this engine's own (spelling the design's names, function names the design leaves, explicit interfaces, the vendor rules) and cite the modules for the rest.
