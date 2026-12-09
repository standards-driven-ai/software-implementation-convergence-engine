---
pattern_uuid: c5030b8b-1591-4b86-a31a-9399dea407bc
pattern_slug: migration-rehearsal
title: "Writing and rehearsing a migration"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Writing and rehearsing a migration

## Applies To

How this engine writes and rehearses a migration the design plans. The migration pattern and the plan (steps, order against deploys, the data's invariants, how to verify, when to stop) come from the design; a program runs the migration in production behind a gate. What this engine never does: `guideline:migrations` § What It Never Does.

## Shape

1. **Read the plan.** If it leaves the approach open, stop and raise it to the design's owner.
2. **Write the migration code and its tests** from the plan, without restating or changing the pattern.
3. **Take a copy** of the data at the production schema version the plan pins. A copy at another version is not used.
4. **Rehearse** on the copy, measuring the duration and the record counts and running each verification the plan states.
5. **If the rehearsal shows the plan cannot work**, stop and raise it to the design's owner.
6. **Record the evidence**: `pattern:migration-rehearsal-evidence`.
7. **Hand the rehearsed migration over** for the production run, with its evidence.

## Example

A plan adds a currency code to every order, at schema version 4. The code and its tests are written; a copy taken at version 4 is migrated in 6 minutes 12 seconds; 182,004 orders before and after; both verifications pass; the evidence goes in the Change, which is handed over for the gated production run.

## Conformance Question

> Was the migration rehearsed on a copy at the plan's pinned schema version, with evidence following `pattern:migration-rehearsal-evidence`, before it was handed over?
