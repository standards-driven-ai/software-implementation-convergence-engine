---
backlog_item_uuid: 3cc40dd1-36d2-4255-a209-0c46eb396ee6
backlog_item_slug: merge-proposal-result-kind-module
title: "The merge-proposal result kind as a versioned result-kind module"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "Review battery on the manifest/produced-result-kinds change, 2026-12-09"
trigger: "A consumer outside this engine (a steward, operations or the design side) first reads a merge-proposal result"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
---

# The merge-proposal result kind as a versioned result-kind module

## What

The `merge-proposal` result kind's shape lives in `pattern:merge-proposal-result`, in this engine. Another engine that reads the result (a steward, an operations engine, the design side) cannot cite this engine (the kernel's `guideline:repository-routing` § Citing Across Repositories), so the kind needs a home every reader can select: a versioned result-kind standard module, typed fields included. Category: gap.

## Why It Matters

Until then, a reader outside this engine has no definition to check a result against, and a result carries no version of the definition it follows, which the kernel's `backlog:stamp-result-kind-versions` expects.

## Context to Resume

- The kernel places result-kind modules under `result-kind/` (`guideline:standard-modules` in the kernel).
- `decision:2026-12-06-implementations-result-is-a-merge-proposal` § Consequences, second bullet: the kind needs a definition, homed with the other result kinds.

## Intended Shape

A `merge-proposal` result-kind module in the standards repository, released and selected here; `pattern:merge-proposal-result` replaced by a citation of it; each result stamped with the module's version; `checked_against.kernel` given its released form (a version, under a new key name) once the kernel is released by version; this item deleted.
