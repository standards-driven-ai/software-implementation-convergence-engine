---
backlog_item_uuid: cbb532bd-6d46-4663-88e9-6dd3c0c73600
backlog_item_slug: rehearsing-migrations-moves-to-operations
title: "Rehearsing migrations moves to a software-operations engine"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "The maintainer's ruling on the merge-proposal questions, 2026-12-09"
trigger: "a software-operations engine exists"
concerns: [change-control]
related_records:
  - {record_kind: decision, record_uuid: 6f198d4c-7c80-4428-87b7-87f22f19e5fb, record_title: "The merge proposal's name and fields are settled; upkeep is a merge proposal; rehearsing a migration belongs to a software-operations engine"}
---

# Rehearsing migrations moves to a software-operations engine

## What

`decision:2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations` puts rehearsing a migration, running it against rehearsal data and producing its evidence, with a software-operations engine; writing the migration code stays here. Until that engine exists, this engine rehearses under the Decision's interim. What moves once it does:

- the rehearsal steps in `guideline:migrations` § What This Engine Does, items 2 and 3 (rehearse on a copy at the plan's pinned schema version; hand over with the evidence), and the § What It Never Does line on stale rehearsals;
- the evidence shape in `guideline:migrations` § What This Engine Does, item 2 (duration, record counts, the result of each verification the plan states). No pattern holds it yet.

Category: gap.

## Why It Matters

Until the move, this engine does operating work its ruling places elsewhere, and the evidence comes from a party other than the one that runs the production migration.

## Context to Resume

- The interim: `guideline:handing-over-results` § The Result, item 1.
- `decision:2026-11-27-what-this-engine-produces-and-takes-in` lists "rehearsed migration code with its evidence" among what this engine produces; its Produces list changes by a later record when rehearsal moves.

## Intended Shape

The rehearsal steps and the evidence shape homed in the software-operations engine; `guideline:migrations` left with writing the migration code and its tests, handed over as a merge proposal; the interim removed from `guideline:handing-over-results`; a later Decision revising the produces-and-takes-in Decision's Produces list; this item deleted.
