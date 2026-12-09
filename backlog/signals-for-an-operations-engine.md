---
backlog_item_uuid: 431e7bda-d959-4e54-9a6e-9db07c5bd8fb
backlog_item_slug: signals-for-an-operations-engine
title: "Signals this engine sends for an operations engine"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-28
discovered_by: "Review of the first standards, 2026-11-28"
trigger: "The first signal meant for an operations engine, or the result kinds are defined"
concerns: [change-control]
related_records:
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
---

# Signals this engine sends for an operations engine

## What

Implementation work may produce a signal meant for an operations engine, beyond the code it hands over. `decision:2026-11-27-what-this-engine-produces-and-takes-in` lists only code, rehearsed migrations and upkeep changes among what this engine produces.

## Why It Matters

Without a result kind for it, such a signal has no defined shape or route, so it is lost or sent differently by each session.

## Context to Resume

Raised in the review of the first standards (2026-11-28). The kind is deliberately not defined yet.

## Intended Shape

A result kind for the signal, named in `engine.yaml` `produced_result_kinds`, and the Decision's Produces list amended to include it.
