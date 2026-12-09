---
backlog_item_uuid: f20f6fd3-8623-4a86-b207-a712a274a800
backlog_item_slug: shapes-shared-with-the-design-side
title: "Shapes this engine and the design side both state, given one home"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "A shared technology standard module is selectable by both engines, or the design side states one of these shapes as a pattern"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Shapes this engine and the design side both state, given one home

## What

Shapes both engines state or need, with no single home:

- the report of choices no document decided (`guideline:taking-in-a-design` § Reporting What No Document Decided), which the design side is writing as its own pattern;
- the domain event name and the event payload (`guideline:naming-and-interfaces`);
- the error envelope and vocabulary, the idempotency key, the cursor page and a decimal on the wire (`guideline:data-state-and-precision`, `backlog:validation-and-errors-shapes`);
- the injected clock;
- the layers, the entry shell, the package wrapper and the provider adapter (`pattern:entry-shell`, `pattern:package-wrapper`, `pattern:provider-adapter`; `backlog:shared-layered-function-standard`);
- the test-case procedures both state: `pattern:mutation-survivor-triage` and `pattern:test-names` (`backlog:shared-testing-practice-standard`).

Category: gap.

## Why It Matters

The design side writes these shapes and this engine applies them; stated in two places, they drift, and a session reading one engine cannot see the other's.

## Context to Resume

- This engine cannot cite the design side's records today: lint resolves a reference only here or in the pinned kernel.
- The entry shell, package wrapper and provider adapter were written here as patterns because this engine applies them to code; the undecided-choice report was not, because the design side is writing it (`backlog:gap-and-fault-reports-to-the-design-side`).

## Intended Shape

Each shape in one home, a shared technology module or the design side's, selected by both engines; this engine's copies replaced by citations.
