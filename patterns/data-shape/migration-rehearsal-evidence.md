---
pattern_uuid: 60bffded-f265-4cd8-af25-75940f70c42a
pattern_slug: migration-rehearsal-evidence
title: "Evidence of a migration rehearsal"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Evidence of a migration rehearsal

## Applies To

The evidence a migration rehearsal leaves: what this engine hands over with a rehearsed migration, so the program that runs it in production behind a gate, and the design's owner, can see that it was rehearsed on the right data and passed what the plan asks. Written by this engine at the end of `pattern:migration-rehearsal`, in the Change that carries the migration; read by whoever approves the production run.

## Shape

| Field | Holds | Present |
| --- | --- | --- |
| `plan` | The design's migration plan the code implements, by the design's UUID and version | Always |
| `schema_version` | The production schema version the plan pins, which the rehearsal's copy had | Always |
| `duration` | How long the rehearsal ran, as an ISO-8601 duration | Always |
| `record_counts` | For each record kind the plan migrates: the count before and the count after | Always |
| `verifications` | For each verification the plan states, in the plan's order: what it checks and its result, `passed` or `failed`, with what was observed | Always, one entry per verification the plan states |

Never in it: a verification the plan does not state, presented as one it does; evidence from a copy at another schema version, which is stale and is redone (`guideline:migrations` § What It Never Does); any production data.

## Example

```yaml
plan: {design_uuid: 9c422b54-1fd9-45ac-b7ae-6d2a01a17109, design_version: 7}
schema_version: 4
duration: PT6M12S
record_counts:
  - {record_kind: order, before: 182004, after: 182004}
verifications:
  - {checks: "every order carries a currency code", result: passed, observed: "182004 of 182004"}
  - {checks: "order totals are unchanged", result: passed, observed: "0 differences"}
```

The design and its UUID are illustrative.

## Conformance Question

> Does the evidence name the plan's design and version and the pinned schema version, and give the duration, the before and after counts for each record kind the plan migrates, and a result for every verification the plan states?
