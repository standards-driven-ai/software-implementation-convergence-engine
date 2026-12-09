---
backlog_item_uuid: c55c4dbd-eedd-4efb-9d80-384570ea80fe
backlog_item_slug: result-kinds-for-migrations-and-upkeep
title: "Whether a rehearsed migration or an upkeep change is a merge proposal or a result kind of its own"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "Review battery on the manifest/produced-result-kinds change, 2026-12-09"
trigger: "The ratifier answers, or this engine first hands over a rehearsed migration or an upkeep change"
concerns: [decision-records]
related_records:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
---

# Whether a rehearsed migration or an upkeep change is a merge proposal or a result kind of its own

## What

`decision:2026-11-27-what-this-engine-produces-and-takes-in` names rehearsed migration code with its evidence, and upkeep changes, among what this engine produces. `decision:2026-12-06-implementations-result-is-a-merge-proposal` makes `merge-proposal` the engine's one result kind but leaves open whether these two are merge proposals like any other or kinds of their own. Category: gap.

## Why It Matters

`engine.yaml` lists only `merge-proposal`. If either needs a kind of its own, a steward routing that work would find no engine producing it, or would route it here as a merge proposal that does not carry what its consumer needs (a migration's rehearsal evidence).

## Context to Resume

- The merge-proposal Decision's § Rationale "When to revisit" already names one case: work that does not go through a merge proposal, such as a rehearsed migration's evidence alone.
- The shape of the result: `pattern:merge-proposal-result`; the shape of a rehearsal's evidence: `guideline:migrations`.
- Question for the ratifier: is each a merge proposal (with migration evidence linked from it), or a kind of its own? Meanwhile `guideline:handing-over-results` has a session ask the maintainer which form to use; neither `guideline:migrations` nor `guideline:dependencies-and-supply-chain` § Upkeep states a handover form.

## Intended Shape

The ratifier's answer recorded as a later Decision that relates to the merge-proposal Decision; `produced_result_kinds` and `pattern:merge-proposal-result` changed to match if a kind is added; this item deleted.
