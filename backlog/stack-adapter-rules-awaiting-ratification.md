---
backlog_item_uuid: d430cb36-8ae5-4f70-847a-a91be20a40d8
backlog_item_slug: stack-adapter-rules-awaiting-ratification
title: "Stack-adapter rules awaiting ratification"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-04
discovered_by: "Writing the stack adapters, 2026-12-04"
trigger: "Before a session first applies one of these rules to a ratified design"
concerns: [standards-packages, decision-records]
related_records:
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
---

# Stack-adapter rules awaiting ratification

## What

Four sets of rules in the stack adapters and naming patterns were written as proposals when the Decisions that call for them were ratified, and are not yet ratified themselves. Category: gap.

- The asynchronous-declaration and concurrent-group rules in `guideline:stack-adapter-python` and `guideline:stack-adapter-typescript` (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`).
- The parameter-order rules in `guideline:stack-adapter-python` and `guideline:stack-adapter-typescript` (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`).
- The TypeScript constant spelling, a draft in `pattern:typescript-names` (`decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 5).
- The test-name spelling in `pattern:python-names` and `pattern:typescript-names` (`decision:2026-12-04-test-names-derive-from-case-ids`).

## Why It Matters

Each Decision settles that a fixed rule spells or orders these things; the rule itself is still a proposal. Until each is ratified, two sessions may treat it as binding or as open, and their results can differ.

## Context to Resume

- The Decisions above are ratified; only the named guideline sections and patterns are open.

## Intended Shape

Each rule ratified as written or changed, through a Decision or as an edit of the guideline or pattern backed by one, and this item deleted.
