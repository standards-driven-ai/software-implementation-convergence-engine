---
guideline_uuid: 689b232b-41c7-403b-8384-e95bd5b0c664
guideline_slug: checks-and-automation
title: "This engine's checks and task automation"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# This engine's checks and task automation

The checks that hold code to the design and the standards, and how a repository this engine builds runs them.

## The Checks

The checks that hold the code to the design and the standards, with what each catches, when it runs and what carries it out, are the values of `registry:code-checks`. The two a reviewer carries out are guardrails: `guardrail:inventory-conformance` and `guardrail:pattern-conformance`.

## Gates Fail Closed

- A commit or merge runs only when its checks succeed: chained with `&&`, never `;`, and never piped through a filter that can exit 0 on failure (guide:testing-practices line 21).
- A pre-commit task may report every step even when one fails, so a person sees the full picture, but the commit itself is gated on exit status (line 22; baseline line 179).

## Task Automation

- Tasks run through a Taskfile, not ad-hoc scripts: quick validation tasks (`task validate`), one comprehensive `task pre-commit`, and targeted tasks such as `task mutation-test` (baseline line 178).
- Pre-commit surfaces quality metrics without blocking on subjective thresholds (line 179). The coverage floor is not subjective: falling below it without a waiver fails the change (`guideline:testing` § Coverage Follows the Layers).

## Repository Hygiene

Tripwires for: no source file git-ignored (anchor template ignore entries), no two files differing only in letter case, formatters excluded from template folders; a branch builds from a clean export when in doubt (guide:testing-practices lines 43-46).

## Parallel Agents

One worktree and branch per agent; shared harnesses built before fanning out; agents never run formatters over whole folders or edit shared records, and delete their scratch files before reporting; typecheck and every suite run after each merge; findings that would change behaviour go to the design's owner, not straight into code (guide:testing-practices lines 66-69).

## Documentation

One authoritative document per topic, with brief summaries linking to its section elsewhere; the README is a navigation hub with a documentation index (baseline lines 172-174).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline Task Automation & Pre-commit, lines 178-179
- baseline Documentation, lines 172-174
- guide:testing-practices, lines 19-22, 41-46, 64-69
- baseline §3, line 69
