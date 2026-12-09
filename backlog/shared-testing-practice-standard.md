---
backlog_item_uuid: 233987fd-ad0d-4efd-abc4-0a312b056df1
backlog_item_slug: shared-testing-practice-standard
title: "A shared, selectable testing-practice standard"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-04
discovered_by: "The first standards' open questions, 2026-12-04"
trigger: "A ruling on how the standards repository is organized"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
---

# A shared, selectable testing-practice standard

## What

The testing practice is a shared standard: the whole approach to testing, including coverage and mutation testing (settled 2026-12-04). It is needed by this engine and by the design side, alongside the layered-function standard (`backlog:shared-layered-function-standard`).

**Target.** One shared testing-practice standard in the standards repository that engines select. This engine keeps only its extension: what is implementation's own (each package's test tooling and mutation pragmas), written to cite the shared standard rather than restate it.

**Gap meanwhile.** `guideline:testing` and the testing rules in `guideline:core-rules` (R10, R16, R17) are this engine's own copy. A change to the testing practice on the design side is not seen here unless someone carries it over, so the two can drift.

## Why It Matters

Two engines holding their own copies of one practice means every ruling on it is applied twice, and a design's test specifications and the tests built from them could be judged against different practices.

## Context to Resume

Question 12 of the first standards' open questions named the testing practice as a candidate for sharing; the position of 2026-12-01 addressed the layered-function standard only, and the testing practice was settled on 2026-12-04. Nothing moves now: the standards repository's organization is still under consideration, and the ruling on it decides where the shared standard lives and how an engine extends it. It moves together with the layered-function standard.

## Intended Shape

The shared standard published and selected by this engine; `guideline:testing` reduced to this engine's extension, citing the shared standard; R10, R16 and R17 citing it.
