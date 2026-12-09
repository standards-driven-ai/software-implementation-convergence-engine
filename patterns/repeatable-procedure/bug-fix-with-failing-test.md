---
pattern_uuid: 8df5103c-42ef-49ad-8bc3-21a2d120b554
pattern_slug: bug-fix-with-failing-test
title: "Fixing a bug from a failing test"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Fixing a bug from a failing test

## Applies To

How this engine fixes a bug in code it built: from a test that fails because of the bug, to a root-cause fix covering the class of cases. Carried out whenever a bug is found (`guideline:testing` § Bugs and Guards); its commit is read by the reviewer of the Change.

## Shape

1. **Reproduce** the bug with a test, and confirm the test fails on the code before the fix.
2. **Find the root cause**, and fix it there, not at the symptom.
3. **Cover the class** of edge cases the bug belongs to, with as many tests as that takes, not only the case reported.
4. **Audit for every other instance** of the same fault, and fix it in the shared primitive.
5. **Raise new behaviour.** If the fix defines behaviour the design does not state, raise a new criterion to the design's owner, not only a test (`guideline:testing` § Tests Prove Criteria).
6. **Commit** with a message that names the root cause.

## Example

A refund over the original charge was accepted.

1. `test_decide_is_refundable_c5` refunds 10.01 of a 10.00 charge; it fails on the current code.
2. Root cause: `decide_is_refundable` compared the refund with the unrounded charge.
3. Tests added at the limit, one cent above and one cent below.
4. `decide_is_creditable` made the same comparison; both now call `compare_money_amounts`.
5. No new behaviour: criterion AC-5 already states it.
6. Commit: "Refunds compared with the unrounded charge; compare rounded amounts in one place".

## Conformance Question

> Does the fix come with a test shown to fail on the old code, tests covering the bug's class, and a commit message naming the root cause?
