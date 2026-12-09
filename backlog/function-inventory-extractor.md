---
backlog_item_uuid: fd7bcae2-3c04-45ef-8ee0-91d131bcaf01
backlog_item_slug: function-inventory-extractor
title: "A tool that extracts the function inventory and call graph from code and diffs it against the design"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-11-27
discovered_by: "Drafting the first standards, 2026-11-27"
trigger: "The technical-design definition names its inventory format"
concerns: [guardrails]
related_records:
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
---

# A tool that extracts the function inventory and call graph from code and diffs it against the design

## What

A tool that reads code and extracts its function inventory (every unit's name, layer and signature) and call graph (its edges), then checks them against the design's responsibilities and diffs them against another session's code built from the same design.

## Why It Matters

Rule R02 (`guideline:core-rules`) and the convergence trial in `guideline:checks-and-automation` are checked by review until this exists. A tool makes divergence measurable, so each difference can be traced to the standard or design gap that allowed it.

## Context to Resume

The design's format for responsibilities is set by the `technical-design` definition, which comes later, and by the responsibilities registry under consideration. Layer membership can be read from each stack adapter's module layout. Under the working principle of `decision:2026-12-04-a-closed-inventory-and-stop-and-raise`, a design will carry its inventory as a generated view expanded from typed lines, and a check compares the inventory extracted from the code with that expansion: this tool is that check on the code side. Ids are language-neutral, so the neutral format can compare ids once each stack adapter's spelling rule is reversed (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`).

## Intended Shape

One program per language's stack adapter, each emitting the same neutral inventory format; a diff that reports missing, extra, renamed, relayered and re-edged units.
