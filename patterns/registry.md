---
registry_uuid: bdff1804-4c13-4e43-80c6-96fe4360f06f
registry_slug: patterns
title: "Pattern Registry"
record_schema_version: 1
standing: active
---

# Pattern Registry

This engine's patterns: each states one shape this engine applies as written, sitting under its type (`registry:pattern-types`). Create one with `task record -- new pattern --slug … --title … --pattern-type …`. The guidelines that cite them: `registry:guidelines`.

| Pattern | Title |
| --- | --- |
| `pattern:python-names` | Names in Python, spelled from the design's ids |
| `pattern:typescript-names` | Names in TypeScript, spelled from the design's ids |
| `pattern:python-import-boundary-contracts` | Python import-boundary contracts for import-linter |
| `pattern:typescript-import-boundary-rules` | TypeScript import-boundary rules for ESLint |
| `pattern:typescript-compiler-options` | TypeScript compiler options |
| `pattern:pnpm-workspace-supply-chain-settings` | Supply-chain settings in pnpm-workspace.yaml |
| `pattern:react-lint-tripwires` | React lint tripwires |
| `pattern:migration-rehearsal-evidence` | Evidence of a migration rehearsal |
| `pattern:python-function-signatures` | Python function signatures and asynchrony |
| `pattern:typescript-function-signatures` | TypeScript function signatures and asynchrony |
| `pattern:drop-in-component` | Drop-in component contract |
| `pattern:entry-shell` | Entry shell |
| `pattern:package-wrapper` | Wrapper of a third-party package used in several places |
| `pattern:provider-adapter` | Provider adapter |
| `pattern:mutation-survivor-triage` | Addressing every surviving mutant |
| `pattern:bug-fix-with-failing-test` | Fixing a bug from a failing test |
| `pattern:load-flake-investigation` | Investigating a test that fails only under load |
| `pattern:migration-rehearsal` | Writing and rehearsing a migration |
| `pattern:analytics-change-verification` | Verifying a change to how analytics are recorded |
| `pattern:design-intake` | Taking in a ratified design |
| `pattern:security-patch-exception` | Installing a security patch before the minimum release age |
| `pattern:test-names` | Test names from the design's cases |
