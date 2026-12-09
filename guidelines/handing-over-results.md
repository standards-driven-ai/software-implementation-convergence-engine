---
guideline_uuid: 9dcb9066-3cb5-4690-b529-01ae96981034
guideline_slug: handing-over-results
title: "Handing over results"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
  - {record_kind: decision, record_uuid: 6f198d4c-7c80-4428-87b7-87f22f19e5fb, record_title: "The merge-proposal questions left open before ratification are settled"}
  - {record_kind: decision, record_uuid: 3c9fa385-6122-49c3-b3d5-2c1f0e611664, record_title: "The merge-proposal result is a result kind, defined in a module every reader can select"}
---

# Handing over results

How this engine hands over the work it implements, and what it leaves to others. A session reads it when it offers work for review.

## The Result

1. Code implemented against a ratified design, the viewable design system included, and each upkeep change are handed over as one `merge-proposal` result, as the selected `merge-proposal` standard module defines it: its shape, the one head commit a result describes, and its checks (the module's `definition.md` § The Result and § Checks; `decision:2026-12-09-the-merge-proposal-result-is-a-result-kind`). A migration's code and tests are written here and handed over the same way; rehearsing the migration, running it against rehearsal data and producing its evidence, belongs to a software-operations engine. Until one exists, this engine rehearses as `guideline:migrations` states and hands the evidence over with the migration's merge proposal (§ What This Engine Does, item 3 there; `backlog:rehearsing-migrations-moves-to-operations`) (`decision:2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations`).
2. Merging stays outside this engine. The result is offered for review; merging is the reviewer's act.

## Sources

- `decision:2026-12-06-implementations-result-is-a-merge-proposal` § Decision, items 1 and 5; its items 2 and 4, the result's fields and the one head commit it describes, are the `merge-proposal` module's (`decision:2026-12-09-the-merge-proposal-result-is-a-result-kind`).
- `decision:2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations` § Decision (item 1: upkeep changes and migration code as merge proposals, rehearsal with a software-operations engine, and its interim).
