---
backlog_item_uuid: c0cbb937-2836-4cb3-b7b3-1e1d579e2fe6
backlog_item_slug: validation-and-errors-shapes
title: "Validation and errors: the validation order and the error vocabulary as patterns"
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
---

# Validation and errors: the validation order and the error vocabulary as patterns

## What

`guideline:validation-and-errors` holds two shapes:

- The validation order (presence, type, format, domain, cross-field, business rules), now collecting every failure it can determine: a `repeatable-procedure` pattern, shared in intent with the design side's boundary validation (`backlog:shapes-shared-with-the-design-side`).
- The error vocabulary, named and never stated: error class, code, cause kept for logs, client translation; a `data-shape` or `interface` pattern, with how an effect atomic wraps a store's failure.

Category: improvement.

## Why It Matters

Each session re-derives the error vocabulary's shape; the order is applied as written, with no weighing in it.

## Context to Resume

Deferred because the staged app standards import rewrites § Validation (validation reports every failure it can); it merges first.

## Intended Shape

Both shapes as patterns, cited by the guideline, which keeps fail closed, fail loud and allow-lists.
