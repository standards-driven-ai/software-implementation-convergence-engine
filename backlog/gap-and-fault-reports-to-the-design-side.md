---
backlog_item_uuid: e1eff178-98dc-4a10-ab72-9ad1af46f11a
backlog_item_slug: gap-and-fault-reports-to-the-design-side
title: "Gap and fault reports sent back to the design side"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-28
discovered_by: "Review of the first standards, 2026-11-28"
trigger: "The first gap or fault report, or the result kinds are defined"
concerns: [change-control]
related_records:
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
---

# Gap and fault reports sent back to the design side

## What

Implementation may find a gap or a fault in the design it builds against and report it back to the design side. The design side must fix the gap and update its standards so it does not miss that kind of gap again. `decision:2026-11-27-what-this-engine-produces-and-takes-in` says a gap is raised to the design's owner, but no result kind carries the report.

## Why It Matters

Without a defined report, the design side cannot reliably fix the gap at its source or improve its standards, and the same gap recurs in later designs.

## Context to Resume

Raised in the review of the first standards (2026-11-28). The kind is deliberately not defined yet. `guideline:taking-in-a-design` holds the current intake checks that find such gaps.

The report's content is now set by `decision:2026-12-04-a-closed-inventory-and-stop-and-raise`: each choice no document decided, tagged found by reading or by running, blocks or proceeds, and its home; reports are de-duplicated before anyone rules (`guideline:taking-in-a-design` § Reporting What No Document Decided). Only the result kind that carries it is still open.

## Intended Shape

A result kind for the report, named in `engine.yaml` `produced_result_kinds`, and the Decision's Produces list amended to include it.
