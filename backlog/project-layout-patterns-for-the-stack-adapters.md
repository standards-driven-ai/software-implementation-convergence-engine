---
backlog_item_uuid: 6bf4dffc-7c0e-4ce1-bc95-5ae8ac341f41
backlog_item_slug: project-layout-patterns-for-the-stack-adapters
title: "Project-layout patterns for the stack adapters and the task layout"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "The guideline-to-pattern conversion, 2026-12-09"
trigger: "The app standards import merges into main, so the project-layout pattern type is declared on main"
concerns: [repository-structure]
related_records:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Project-layout patterns for the stack adapters and the task layout

## What

The stack adapters still state, as guidance, where things sit in a built project and what each holds. Each becomes a `project-layout` pattern, citing a `data-shape` for any one file's content:

- Python: § Module Layout (`domain/`, `utils/`, `services/`, `handlers/`); § Supply Chain (`[tool.uv] exclude-newer`, the committed `uv.lock`, frozen installs in CI, pinned `uvx` tools); § Pre-commit.
- TypeScript: § Module Layout (`src/` folders, path aliases); § Supply Chain's file set (`pnpm-workspace.yaml`, citing `pattern:pnpm-workspace-supply-chain-settings`; `packageManager`; pinned one-off CLIs; update bots); § Pre-commit.
- React: § Component Layers (`design/`, `ui/`, `components/`, `features/`, `pages/`); § File Conventions (one folder per component).
- Content site: headers and redirects defined once, with host configuration generated from them.
- `guideline:checks-and-automation` § Task Automation (`validate`, `pre-commit`, `mutation-test`) and § Repository Hygiene.
- `guideline:naming-and-interfaces`: the constants' one home with its tripwire.

Category: improvement.

## Why It Matters

These are about 60% of four guidelines, concrete and checkable; until they are patterns, `guardrail:pattern-conformance` cannot ask a closed question of a built project's tree.

## Context to Resume

- The type `project-layout` is declared by the staged app standards import (`registries/pattern-types.md` and its Decision), not yet on main. Declaring it here as well would either conflict with that import or reference its patterns, which are not on main; so these conversions wait for it.
- The maintainer's boundary (stated 2026-12-09): a `data-shape` is the internal content of one record or file (its fields, format, schema); a `project-layout` is which files and directories a project has, what each holds and how the pieces connect, citing a data-shape for any one file's content. The single-file shapes of the stack adapters were converted to `data-shape` patterns under it (`decision:2026-12-09-shapes-in-the-implementation-standards-are-patterns`).
- The imported type's membership test says a layout is not data one party writes for another; it should state the boundary above.

## Intended Shape

One `project-layout` pattern per concern above, each with a Conformance Question; the type's row in the pattern-types registry amended to state the boundary; the stack adapters keep tooling choices, idioms and testing guidance, and cite the patterns.
