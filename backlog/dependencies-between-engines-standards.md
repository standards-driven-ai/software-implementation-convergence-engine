---
backlog_item_uuid: 4d6749f4-2df1-413c-8ba8-13c82520a9f7
backlog_item_slug: dependencies-between-engines-standards
title: "Dependencies between engines' standards: provided and fulfilled type values"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-12-08
discovered_by: "The third responsibilities pass, 2026-12-08"
trigger: "The standards repository's modules work begins, or a design uses a type value no selected stack adapter fulfils"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
---


# Dependencies between engines' standards: provided and fulfilled type values

## What

The proposal is held once, in the Software Design engine's `backlog:dependencies-between-engines-standards`: two manifest fields on a standards module (`provides_types`, `fulfils_types`) and one more rule in the selection check. This item keeps only this engine's part: each stack adapter here would carry `fulfils_types`, naming the type values it says how to build. Category: idea.

## Why It Matters

A design can use a type that no selected stack adapter says how to build. Today the gap shows only when a session meets the type and stops on it (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`); the check would find it when the selection or the design changes.

## Context to Resume

- The design, its prior art and what must happen before it is ratified: the Software Design engine's item, above.

## Intended Shape

`fulfils_types` on each stack adapter here, once the manifest fields and the selection check exist.
