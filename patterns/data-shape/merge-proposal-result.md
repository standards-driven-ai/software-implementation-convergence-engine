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
---

# The merge-proposal result

## Applies To

The result this engine hands over for each piece of implemented work: a reference to one proposal to merge a branch of code into a base branch, wherever it is hosted. The code stays in its repository; the result points to it and states what it is. This engine writes it when it offers work for review and rewrites it when the head moves (`guideline:handing-over-results`); operations, the design side, a steward and whoever reviews and merges read it.

## Shape

| Field | Holds | Always present |
| --- | --- | --- |
| `repository` | Where the code lives, as a location that does not depend on the host's vendor: its clone address, and the workspace's reference to that repository where one exists | yes |
| `proposal` | The host's identifier for the proposal (its number or id) and its address | yes |
| `head` | The head branch and the one head commit the result describes | yes |
| `base` | The base branch it would merge into, and the base commit it was checked against | yes |
| `implements` | The ratified technical design it builds against, pinned by version, and the use cases or responsibilities of that design it fulfils | yes |
| `checked_against` | The versions of the kernel and of every standards package the work was checked against | yes |
| `checks` | Each check run on the head commit, with its outcome | yes |
| `state` | One of `draft`, `open`, `merged`, `closed`; and the merge commit once `merged` | yes; the merge commit only when merged |

A result never names a host's vendor in a field name, and never describes code it was not checked on.

## Example

```yaml
repository: {clone: "https://git.example.org/team/crosstable.git", workspace_reference: crosstable}
proposal: {id: "12", address: "https://git.example.org/team/crosstable/pulls/12"}
head: {branch: feature/pairings, commit: 3f9c2a1e5b7d4c6a8e0f1b2c3d4e5f6a7b8c9d0e}
base: {branch: main, commit: 9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b}
implements: {design: "crosstable-pairings@1.2.0", fulfils: [pair-a-round, record-a-result]}
checked_against: {kernel: 9ee3324761b3ba2c1aac9cb47848f4238f87ff20, standards: {http-apis: 1.0.0}}
checks: [{check: tests, outcome: passed}, {check: types, outcome: passed}, {check: lint, outcome: passed}]
state: open
```

## Conformance Question

> Does the result carry every field in the table, describe exactly one head commit, list checks run on that commit only, and name no host vendor in a field name?
