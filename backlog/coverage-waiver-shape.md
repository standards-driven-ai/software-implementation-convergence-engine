---
backlog_item_uuid: de21b8c1-35c8-4d53-a94e-9d177a475bb6
backlog_item_slug: coverage-waiver-shape
title: "The shape of a coverage waiver"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "The first change whose coverage falls below the floor"
concerns: [guardrails]
related_records:
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
---

# The shape of a coverage waiver

## What

Coverage below the floor is accepted only with a waiver, submitted in the Change, that states the genuine reason (`guideline:testing` § Coverage Follows the Layers). The waiver's shape is not stated: what it names (the files or units, the coverage reached), the reason, who accepts it. The kernel has a `waiver` record kind, a waiver of one check's findings at one path, which may be the home. Category: gap.

## Why It Matters

Without a shape, each session writes its waiver differently, and `guardrail:pattern-conformance` cannot check one.

## Context to Resume

Found with the pattern conversion of 2026-12-09. First question: does the kernel's `waiver` kind fit a coverage waiver, or does this engine need a `data-shape` pattern for it?

## Intended Shape

Either the kernel's `waiver` record, used for coverage below the floor, or a `data-shape` pattern cited by `guideline:testing`.
