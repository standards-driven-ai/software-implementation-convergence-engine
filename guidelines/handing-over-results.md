---
guideline_uuid: 9dcb9066-3cb5-4690-b529-01ae96981034
guideline_slug: handing-over-results
title: "Handing over results"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
---

# Handing over results

How this engine hands over the work it implements, and what it leaves to others. A session reads it when it offers work for review.

## The Result

1. Each piece of implemented work is handed over as one `merge-proposal` result, in the shape `pattern:merge-proposal-result` states (`decision:2026-12-06-implementations-result-is-a-merge-proposal`).
2. A result describes one head commit. When new commits land, the result is updated to the new head with its checks rerun; it never describes code it was not checked on.
3. Merging stays outside this engine. The result is offered for review; merging is the reviewer's act.
