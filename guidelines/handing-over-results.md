---
guideline_uuid: 9dcb9066-3cb5-4690-b529-01ae96981034
guideline_slug: handing-over-results
title: "Handing over results"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
  - {record_kind: decision, record_uuid: 6f198d4c-7c80-4428-87b7-87f22f19e5fb, record_title: "The merge proposal's name and fields are settled; upkeep is a merge proposal; rehearsing a migration belongs to a software-operations engine"}
---

# Handing over results

How this engine hands over the work it implements, and what it leaves to others. A session reads it when it offers work for review.

## The Result

1. Code implemented against a ratified design, the viewable design system included, and each upkeep change are handed over as one `merge-proposal` result, in the shape `pattern:merge-proposal-result` states. A migration's code and tests are written here and handed over the same way; rehearsing the migration, running it against rehearsal data and producing its evidence, belongs to a software-operations engine. Until one exists, this engine rehearses as `guideline:migrations` states and hands the evidence over with the migration's merge proposal (§ What This Engine Does, item 3 there; `backlog:rehearsing-migrations-moves-to-operations`) (`decision:2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations`).
2. A result describes one head commit. When new commits land, the result is updated to the new head with its checks rerun; it never describes code it was not checked on.
3. Merging stays outside this engine. The result is offered for review; merging is the reviewer's act.

## Sources

- `decision:2026-12-06-implementations-result-is-a-merge-proposal` § Decision, items 1, 2, 4 and 5.
- `decision:2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations` § Decision (item 1: upkeep changes and migration code as merge proposals, rehearsal with a software-operations engine, and its interim).
