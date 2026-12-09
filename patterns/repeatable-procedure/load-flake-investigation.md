---
pattern_uuid: f10b7f90-958b-4c30-b183-ce7e2e370152
pattern_slug: load-flake-investigation
title: "Investigating a test that fails only under load"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Investigating a test that fails only under load

## Applies To

How this engine investigates a test that fails only under load: such a test has real causes, which are found, not retried away. Carried out when a test passes alone and fails in a loaded run (`guideline:testing` § Flakiness).

## Shape

1. **Reproduce** with throttling and repetition: the test alone, and the test with the one that runs before it.
2. **Run it on the code before the change**, to learn whether the change introduced it.
3. **Report machine load** with every result.
4. **Change no code while long runs are in progress.**
5. **Once the cause is found**, fix it, and revert every speculative fix made on the way.

## Example

`test_publish_order_placed_c2` fails one run in twenty in the full suite. Alone, with CPU throttled and 200 repetitions: no failure. With its predecessor, `test_store_order_c1`: 9 failures in 200, load average 7.8. On the code before the change: the same. Cause: the predecessor leaves a patched clock in place. Fixed by restoring the clock in its fixture; a speculative extra wait added earlier is reverted.
