---
registry_uuid: 820476ea-746f-406c-8674-6e8e81e7668b
registry_slug: code-checks
title: "Code Checks"
record_schema_version: 1
standing: active
governed_by:
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
---

# Code Checks

The checks that hold the code of a project this engine builds to its design and these standards: what each catches, when it runs and what carries it out (`decision:2026-12-09-shapes-in-the-implementation-standards-are-patterns`). How gates fail and how tasks run them: `guideline:checks-and-automation`. The rules they check: `guideline:core-rules`.

| Value | Catches | When | Carried out by |
| --- | --- | --- | --- |
| `pre-commit-gate` | Lint, format, types, tests with coverage, the core and stack adapter tripwires | Every commit | Each stack adapter § Pre-commit; coverage below the floor needs a waiver (`guideline:testing` § Coverage Follows the Layers) |
| `layer-tripwire` | An import that breaks the call graph's DAG or reaches past a public surface (R03, R05) | Every commit, as lint | `pattern:python-import-boundary-contracts`; `pattern:typescript-import-boundary-rules`; `pattern:react-lint-tripwires` |
| `supply-chain-configuration` | A missing release-age setting, unpinned versions, unfrozen installs, tag-pinned actions (R11–R14) | Every commit | Configuration files checked by a tripwire test; for pnpm, `pattern:pnpm-workspace-supply-chain-settings` |
| `function-inventory-conformance` | A responsibility no unit fulfils or a test case not built; a unit in another layer or with other edges than the derivation gives; a use-case function serving no case in the design (R02) | Before the pull request | `guardrail:inventory-conformance`, by review until `backlog:function-inventory-extractor` exists |
| `pattern-shape-conformance` | A file or a recorded piece of work that departs from a pattern of this engine that applies to it | Before the pull request | `guardrail:pattern-conformance` |
| `mutation-testing` | Tests that would not notice a change in behaviour | End of a block of work or before a release, on request | `pattern:mutation-survivor-triage`; reported, not necessarily blocking |
| `convergence-trial` | Two independent sessions given the same design produce different inventories or call graphs | On request, and before ratifying a Decision that changes these standards | Manual until `backlog:function-inventory-extractor` exists; every difference is traced to the standard or design gap that allowed it |
