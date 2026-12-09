---
backlog_item_uuid: 7916f1f6-2d2b-4c2c-a242-5f1e15d8df31
backlog_item_slug: layered-functions-cites-its-shapes
title: "Layered functions: the layers table to a registry, and the entry shell and package wrapper cited from their patterns"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [debt]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "The app standards import merges into main"
concerns: [repository-structure]
related_records:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
  - {record_kind: guideline, record_uuid: 4317e46e-2a44-4886-8e11-0a7d02d26575, record_title: "Layered function architecture"}
---

# Layered functions: the layers table to a registry, and the entry shell and package wrapper cited from their patterns

## What

`guideline:layered-functions` still states shapes that now have, or should have, their own home:

- § The Layers table (layer, what it is, may do, never does) is a vocabulary with per-value data: a registry. The design side already holds one in its own repository, which this engine cannot cite today.
- § The Call Graph, the entry-shell and dependency-binding bullets: cite `pattern:entry-shell` in place of restating it.
- § Third-Party Packages: cite `pattern:package-wrapper`.
- The batch-get passage in § The Layers: an `interface` pattern for a batch-get result (items, unprocessed keys or a cursor; a partial result is a success).

Category: debt.

## Why It Matters

Until then the entry shell and the package wrapper are stated twice, in the patterns and in the guideline, and the layers table is stated in both engines.

## Context to Resume

- Deferred because the staged app standards import changes this guideline; it merges first.
- The layers table's one home is open: the design side's function-layers registry, a shared module (`backlog:shared-layered-function-standard`), or a registry here. Tables of values with per-value data belong in a registry, and each such table is checked for a duplicate before one is made.

## Intended Shape

The guideline keeps the working rules that are weighed (generic versus named functions, one responsibility to test, managers, re-attempts) and cites the patterns and the layers registry for every shape.
