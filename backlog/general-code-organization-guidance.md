---
backlog_item_uuid: 484c1e89-728c-4e1b-b679-c672bab4f24c
backlog_item_slug: general-code-organization-guidance
title: "General code-organization guidance beneath each language's, with its scope declared"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-01
discovered_by: "Review of the first standards, 2026-12-01"
trigger: "A third language module is drafted, or the general layout rules are pulled out of the Python and TypeScript stack adapters"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
---

# General code-organization guidance beneath each language's, with its scope declared

## What

Break out general guidance on code organization that sits beneath each language's guidance, and apply it when guidance for a new language is written. The general guidance declares its own scope. Category: gap.

## Why It Matters

The Python and TypeScript guidance share much of the same content. Without a general layer, each new language restates it and the copies drift.

## Context to Resume

- Guidance on code organization in general would serve every language module, but it must declare its own scope, since the functional approach does not fit every language.
- The standards repository's layout work pulls the general layout rules out of the Python and TypeScript guidance before release (approved 2026-12-03); that work may absorb this item.
- The core module here (`registry:guidelines` § Core module) holds general rules today but declares no scope.

## Intended Shape

A general code-organization guideline with a stated scope (the languages and paradigms it fits), and each language's stack adapter citing it and stating only what differs.
