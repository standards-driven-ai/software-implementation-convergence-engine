---
backlog_item_uuid: 0074b7e0-25a2-48db-a7c7-4c922f8d1723
backlog_item_slug: shared-layered-function-standard
title: "A shared, selectable layered-function standard"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-01
discovered_by: "The first standards' open questions, 2026-12-01"
trigger: "A ruling on how the standards repository is organized"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 35008fa8-0ba2-4748-9298-793bbd4204f6, record_title: "Every function has one responsibility to test, and a use-case function only arranges"}
---

# A shared, selectable layered-function standard

## What

The layered-function standard (the layer vocabulary, single responsibility per function type, the call graph's DAG) is needed by this engine and by the design side. It is to be a selectable, shared standard (settled 2026-12-01) in the standards repository, with per-engine extensions that need no rework each time the shared standard updates.

**Target.** One shared layered-function standard in the standards repository that engines select. This engine keeps only its extension: what is implementation's own (`guideline:deriving-the-function-inventory`, each stack adapter's module layout and lint tripwires), written to cite the shared standard rather than restate it, so a shared update reaches this engine by selection, not by edits here.

**Gap meanwhile.** `guideline:layered-functions` and the layer terms in `guideline:core-rules` R03 to R06 are this engine's own copy. A change to the layered-function standard on the design side is not seen here unless someone carries it over, so the two can drift.

## Why It Matters

Two engines holding their own copies of one standard means every ruling on it is applied twice, and a design and the code built from it could be judged against different layer rules.

## Context to Resume

Question 12 of the first standards' open questions, settled on 2026-12-01: the layered-function standard is needed by the implementation side as well as the design side, so it is shared. Nothing moves now: the standards repository's organization is still under consideration, and the ruling on it decides where the shared standard lives and how an engine extends it. The same question named the testing practice as a candidate for sharing; on 2026-12-04 it was made shared too, the whole approach to testing including coverage and mutation testing (`backlog:shared-testing-practice-standard`). The two move together. The rule that every function has one responsibility to test (`decision:2026-12-04-every-function-has-one-responsibility-to-test`) is part of this standard and moves with it.

## Intended Shape

The shared standard published and selected by this engine; `guideline:layered-functions` reduced to this engine's extension, citing the shared standard; R03 to R06 citing it for the layer definitions.
