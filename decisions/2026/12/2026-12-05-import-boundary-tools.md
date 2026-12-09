---
decision_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24
decision_slug: 2026-12-05-import-boundary-tools
title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"
record_schema_version: 1
scope: repository
decided_on: 2026-12-05
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript

## Challenge Statement

R03 (calls point down and form a DAG) and R05 (an entry shell imports only a use-case function's public surface) are checked by a layer tripwire named in each stack adapter § Lint Tripwires (`guideline:core-rules`). The Python package named no tool, so both rules were checked by review and a violation could pass unnoticed; the TypeScript package allowed either of two tools (the backlog item `framework.gap.import-boundary-tool`, retired by this Decision).

The import-boundary research of 2026-12-02 generated a project in each language at about 1,000 and 10,000 modules in this engine's module layout, planted eight violations of R03 and R05 and two allowed imports, and ran each candidate against it. Registry and repository figures in that research were read on 2026-12-02.

## Decision

Import boundaries are enforced by import-linter (2.17 or later) in Python, and by eslint-plugin-boundaries with `import-x/no-cycle` from eslint-plugin-import-x in TypeScript. Ruff is not used for import boundaries; it stays the Python linter and formatter. No contract restricts third-party packages by layer. R05's "calls one use-case function" concerns calls, not imports, and stays with review. Every tripwire is tested.

The contracts and policies: `guideline:stack-adapter-python` § Lint Tripwires; `guideline:stack-adapter-typescript` § Lint Tripwires; `guideline:stack-adapter-react` § Lint Tripwires. The check and when it runs: `guideline:checks-and-automation` § The Checks; `guideline:core-rules` R03 and R05.

## Rationale

**import-linter** was the only Python tool that enforced every planted violation with no false positives, and it checks indirect chains. Tach was faster (1.06 s at 10,000 modules) and is the only Python candidate with an editor extension, but it missed two violations (an import of another feature's public surface, and a cycle inside one module), its wildcard visibility did not match in 0.35.3, and the extension is published by a third party. pytestarch could not tell the public surface from allowed composed reuse and took 29.9 s; deply flagged every handler.

**eslint-plugin-boundaries** expressed the whole layer order and R05 with errors in the editor, and with `--cache` ran in 3.37 s at 10,000 files. It is the tool the React guidance these standards draw on already uses. Its one gap, cycles, is closed by `import-x/no-cycle`.

**dependency-cruiser** caught all eight violations, cycles included, and ran a cold full check in 19.9 s against 41.8 s, but has no editor integration, and its cache did not help at 10,000 files (20.8 s). It becomes the choice if the TypeScript stack leaves ESLint, or if a full lint run without cache becomes a problem in CI. Removing the standard-library rule does not change that comparison: both tools expressed it, and neither needs it now.

Registry status, read 2026-12-05 at each project's registry (pypi.org JSON API for import-linter, registry.npmjs.org for the others): import-linter 2.17, published 2026-11-18, classifier "Development Status :: 5 - Production/Stable"; eslint-plugin-boundaries latest 7.4.5, published 2026-11-25, so the newest release at least 14 days old is 7.4.4 (2026-11-15); eslint-plugin-import-x latest 4.19.0, published 2026-12-04, so the newest eligible is 4.18.1 (2026-11-09); dependency-cruiser latest 18.9.0, published 2026-11-22, newest eligible 18.8.0 (2026-11-16). None is alpha or before 1.0. A version is chosen under `guideline:dependencies-and-supply-chain` when a project installs it.

In short: import-linter in Python, because it alone caught everything with nothing false; eslint-plugin-boundaries in TypeScript, because it shows errors where the code is written and the React guidance already uses it, with `import-x/no-cycle` closing its one gap. dependency-cruiser has a real case, a single whole-graph check that is faster on a cold run, and it is stable, not alpha; it loses on editor integration and on a cache that did not help at scale, and it is the named fallback if those stop mattering.

The public-surface rule is a `protected` contract rather than a `forbidden` contract with wildcards because of speed: on 2.16 the `forbidden` form took 56.6 s at 10,000 modules against 4.2 s, and 2.17's release notes fix the slow form ("Speed up `forbidden` contracts with many source and forbidden modules (for example when using wildcards)": import-linter, Release notes § 2.17, https://github.com/seddonym/import-linter/blob/master/docs/release_notes.md, read 2026-12-08) (4.4 s measured).

Ruff would earn a share of the work only by making the check meaningfully faster in parallel, and it does not: Ruff's `banned-api` can express only the upward bans (exact names, no wildcards, one `ruff.toml` per layer directory), so import-linter still runs every contract. Of import-linter's run at 10,000 modules (3.27 s on 2.17, against Ruff's 0.26 s), building the graph took 0.57 s and the rest is checking contracts, chiefly `independence` (2.1 s in the research's profile) and `acyclic_siblings` (1.1 s), which Ruff cannot express; running Ruff beside it would remove none of that.

**When to revisit:** when a project needs import-boundary errors in the Python editor; when the TypeScript stack leaves ESLint; when `import-x/no-cycle` or a full lint run makes the gate slow, its run time not having been measured; when a rule is added that no contract here can express.

## Options Considered

### import-linter; eslint-plugin-boundaries with import-x/no-cycle (chosen)

**Advantages**

- Every planted violation caught in each language, with no false positives, indirect chains included.
- TypeScript errors appear in the editor, where the code is written.
- Both are stable releases, and the TypeScript tool is the one the React guidance already uses.

**Disadvantages**

- No Python editor integration.
- Two tools in TypeScript; `import-x/no-cycle`'s run time is unmeasured.

### Tach for Python

**Advantages**

- The fastest whole-graph checker (1.06 s at 10,000 modules).
- The only Python candidate with an editor extension.
- A public surface defined by exported name.

**Disadvantages**

- Missed two violations: an import of another feature's public surface, and a cycle inside one module.
- Wildcard visibility did not match in the version tested.
- The editor extension is published by a third party.

### import-linter with Ruff for the upward bans

**Advantages**

- Upward bans shown in the editor through Ruff.

**Disadvantages**

- No speed gain: import-linter still runs every contract, and the slow ones are those Ruff cannot express.
- One `ruff.toml` per layer directory restates part of the contracts, a second home that can drift.

### dependency-cruiser for TypeScript

**Advantages**

- One whole-graph tool for layers, public surface and cycles, catching all eight planted violations.
- Independent of the lint engine.
- About twice as fast on a cold full run.
- Stable, not alpha.

**Disadvantages**

- No editor integration, so errors appear only when the check runs.
- Its cache did not help at 10,000 files.

## Consequences

- `guideline:stack-adapter-python` and `guideline:stack-adapter-typescript` § Lint Tripwires name the tools; R03 and R05 are no longer checked by review alone in Python.
- The backlog item `framework.gap.import-boundary-tool` is retired.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
