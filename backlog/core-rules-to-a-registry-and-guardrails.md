---
backlog_item_uuid: 8206b5e0-581a-4d64-93c9-22fe52f55cb6
backlog_item_slug: core-rules-to-a-registry-and-guardrails
title: "Core rules R01–R20 to a registry, with the review-checked rules covered by guardrails"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "The app standards import merges into main"
concerns: [guardrails]
related_records:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
  - {record_kind: guideline, record_uuid: 5cb01e1d-eada-4822-b93a-01f3ad9e63cb, record_title: "Core rules"}
---

# Core rules R01–R20 to a registry, with the review-checked rules covered by guardrails

## What

`guideline:core-rules` is a rule register (R01–R20, each with a severity, its check, its home and its source), neither a guideline nor a pattern. The table moves to a registry; each rule a review checks is covered by a guardrail (`guardrail:inventory-conformance` already covers R02 and the call half of R05; `guardrail:pattern-conformance` covers the rules whose shape is a pattern); each rule a tripwire checks points to its entry in `registry:code-checks`. Category: improvement.

## Why It Matters

A register filed as a guideline is read as guidance, and its checks are split between this table and `registry:code-checks`.

## Context to Resume

Deferred because the staged app standards import changes R07; it merges first. The rule IDs are cited across this engine's guidelines and patterns and must keep resolving.

## Intended Shape

A registry of the core rules holding each rule, its severity and the check that carries it out; the guideline retired or reduced to what is weighed.
