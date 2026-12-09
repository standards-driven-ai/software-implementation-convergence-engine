---
pattern_uuid: 942e3648-15a6-4546-9ee2-b33f8417fa9f
pattern_slug: merge-proposal-result
title: "The merge-proposal result"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
  - {record_kind: decision, record_uuid: 6f198d4c-7c80-4428-87b7-87f22f19e5fb, record_title: "The merge proposal's name and fields are settled; upkeep is a merge proposal; rehearsing a migration belongs to a software-operations engine"}
---

# The merge-proposal result

## Applies To

The result this engine hands over for code implemented against a ratified design and for an upkeep change made under a cited standard in force (`decision:2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations`; what an upkeep change's basis is: `guideline:dependencies-and-supply-chain` § Upkeep): a reference to one proposal to merge a branch of code into a base branch, wherever it is hosted. A host's pull request, merge request or change proposal is a merge proposal. The code stays in its repository; the result points to it and states what it is. This engine writes it when it offers work for review and rewrites it when the head moves (`guideline:handing-over-results`); operations, the design side, a steward and whoever reviews and merges read it.

## Shape

| Field | Sub-field | Holds | Always present |
| --- | --- | --- | --- |
| `repository` | `clone` | The repository's clone address | yes |
| | `workspace_reference` | The workspace's name for that repository | only where the workspace lists it |
| `proposal` | `id` | The host's identifier for the proposal (its number or id), as text | yes |
| | `address` | The proposal's web address | yes |
| `head` | `branch` | The head branch | yes |
| | `commit` | The one head commit the result describes, as a full commit hash | yes |
| `base` | `branch` | The base branch it would merge into | yes |
| | `commit` | The base commit it was checked against | yes |
| `implements` | | The work's basis, in exactly one of the two forms below | yes |
| `checked_against` | `kernel` | The kernel pin the engine states: its commit, until the kernel is released by version (`backlog:merge-proposal-result-kind-module`) | yes |
| | `standards` | Each standards package checked against, mapped to its version | yes; empty when none is selected |
| `checks` | `check` | One check run on the head commit, by name | yes, one entry per check |
| | `outcome` | `passed` or `failed` | yes |
| `state` | `status` | One of `draft`, `open`, `merged`, `closed` | yes |
| | `merge_commit` | The merge commit | only when `status` is `merged` |

No field name names a host's vendor (`guideline:precedent-scope-and-vendors` § Vendors).

### `implements` for design work

| Sub-field | Holds | Always present |
| --- | --- | --- |
| `design_uuid` | The ratified technical design it builds against, by its UUID (`guideline:taking-in-a-design` § Intake Checks) | yes |
| `design_version` | The exact version of that design it builds against | yes |
| `fulfils` | The design's use cases or responsibilities it fulfils, by id | yes, at least one |

### `implements` for upkeep

| Sub-field | Holds | Always present |
| --- | --- | --- |
| `standard` | The cited standard in force it is made under: its `reference` (`kind:slug`) and the `version` of the repository or standards module that holds it | yes |
| `scope` | What it changes, in one line, such as a dependency update or a drift fix (`guideline:dependencies-and-supply-chain` § Upkeep) | yes |

## Example

Design work:

```yaml
repository: {clone: "https://git.example.org/team/crosstable.git", workspace_reference: crosstable}
proposal: {id: "12", address: "https://git.example.org/team/crosstable/pulls/12"}
head: {branch: feature/pairings, commit: 3f9c2a1e5b7d4c6a8e0f1b2c3d4e5f6a7b8c9d0e}
base: {branch: main, commit: 9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b}
implements: {design_uuid: 1b4e28ba-2fa1-4d3b-8a5f-6c2d9e0f7a31, design_version: 1.2.0, fulfils: [pair-a-round, record-a-result]}
checked_against: {kernel: 9ee3324761b3ba2c1aac9cb47848f4238f87ff20, standards: {http-apis: 1.0.0}}
checks: [{check: tests, outcome: passed}, {check: types, outcome: passed}, {check: lint, outcome: passed}]
state: {status: open}
```

Upkeep, differing only in `implements` (the other fields as above):

```yaml
implements: {standard: {reference: "guideline:dependencies-and-supply-chain", version: 0.2.0}, scope: "dependency update: a date library from 4.1.0 to 4.2.1"}
```

## Conformance Question

> Does the result carry every field and sub-field the tables mark as always present, with `implements` in exactly one of its two forms, `outcome` and `status` taking only the listed values, a `merge_commit` exactly when `status` is `merged`, and no field name that names a host's vendor?
