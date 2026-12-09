---
guideline_uuid: d8fbee5b-4a11-4658-9aa2-50bed318b91e
guideline_slug: migrations
title: "Writing and rehearsing migrations"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Writing and rehearsing migrations

This engine's side of migrations. The migration pattern and the plan (pattern, steps, order against deploys, the data's invariants, how to verify, when to stop) come from the design it builds against; this engine writes the migration and rehearses it; a program runs it in production behind a gate (ruling 2026-11-22, 2026-11-23; `decision:2026-11-27-what-this-engine-produces-and-takes-in`).

## What This Engine Does

It writes the migration code and its tests from the plan, without restating or changing the pattern, rehearses it on a copy of the data at the production schema version the plan pins, records the evidence, and hands the rehearsed migration over for the production run: `pattern:migration-rehearsal`, leaving `pattern:migration-rehearsal-evidence`.

## What It Never Does

- Choose the migration approach: a plan that leaves the approach open, or a rehearsal that shows the plan cannot work, is raised to the design's owner.
- Run a migration against production data.
- Rehearse against a copy whose schema version differs from the plan's pin: that rehearsal is stale and is redone.

## Code Guarantees

Migrated files and records carry a schema version; readers reject unknown versions loudly (guide:data-modeling line 16).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- ruling:2026-11-22 (settled decision 5) and 2026-11-23 (answers 3 and 4): the design provides the migration plan; implementation fulfils it
- guide:data-modeling, line 16
