---
registry_uuid: 23839b55-36fe-4e15-9e29-1557f6e36624
registry_slug: guardrails
title: "Guardrail Registry"
record_schema_version: 1
standing: active
---

# Guardrail Registry

This engine's own guardrails, beside the kernel's, which are read at the pinned kernel commit. These review a project this engine builds, not this repository, so its `.engine-review.yaml` does not select them (`backlog:guardrails-for-built-projects`); how guardrails run: the kernel's `guideline:review-battery`. Create one with `task record -- new guardrail --slug … --title … --review-pass …`.

| Guardrail | Title |
| --- | --- |
| `guardrail:inventory-conformance` | Inventory Conformance |
| `guardrail:pattern-conformance` | Pattern Conformance |
