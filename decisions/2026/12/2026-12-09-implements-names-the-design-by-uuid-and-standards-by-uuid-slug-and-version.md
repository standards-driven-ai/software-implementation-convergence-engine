---
decision_uuid: b835bc7e-0a81-4fb7-996e-aa38d0c58145
decision_slug: 2026-12-09-implements-names-the-design-by-uuid-and-standards-by-uuid-slug-and-version
title: "A merge proposal names its design by UUID and its standards by UUID, slug and version"
record_schema_version: 1
scope: repository
decided_on: 2026-12-09
concerns: [change-control]
revises:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal", section: Decision}
related_records:
  - {record_kind: decision, record_uuid: 6f198d4c-7c80-4428-87b7-87f22f19e5fb, record_title: "The merge-proposal questions left open before ratification are settled"}
---

# A merge proposal names its design by UUID and its standards by UUID, slug and version

## Challenge Statement

`decision:2026-12-06-implementations-result-is-a-merge-proposal` § Decision item 2 has `implements` name "the ratified technical design it builds against, pinned by version", and `guideline:taking-in-a-design` § Intake Checks had a session pin "its UUID and version". A technical design carries no stored version: git holds its history, and semver is kept for interfaces and packages (the kernel's `decision:2026-12-03-git-holds-version-history-and-semver-is-for-interfaces-and-packages`). So a session could not fill a `design_version`, and nothing said how the standards a proposal was checked against are named.

## Decision

1. **`implements` names the design by its UUID**, with the use cases or responsibilities it fulfils. It carries no commit and no `design_version`.
2. **Each standard is cited by its UUID, its slug and its version.**

`guideline:taking-in-a-design` § Intake Checks states the rule a session follows.

## Rationale

A design's UUID never changes, so it is the one identifier the design side, operations and a reviewer can all match a proposal against. A `design_version` has nothing to hold once designs carry no stored version, and the maintainer ruled the commit out as well. A standard is different: standard modules are released by version, so the version says which text was in force. The UUID stays the same through a rename, and the slug keeps the citation readable.

**When to revisit:** when a consumer needs to know exactly which revision of a design a proposal was built from and cannot get it any other way.

## Options Considered

### The design by UUID; standards by UUID, slug and version (chosen)

**Advantages**

- Every field can be filled from what a design and a standard module actually carry.
- A standard citation survives a rename of its slug and still names the exact text in force.

**Disadvantages**

- The result does not say which revision of the design was read.

### The design by UUID and the commit it was read at

**Advantages**

- Pins the exact revision of the design that was built against.

**Disadvantages**

- Ruled out by the maintainer, who directed that `implements` carry no commit.

## Consequences

- `guideline:taking-in-a-design` § Intake Checks no longer asks for a design version.
- The `merge-proposal` standard module, at the head of its open standards pull request when this was decided, still asks for `implements.read_at_commit` and names standards by slug and version. The module, or this Decision, must change before a result can follow both; until then this engine follows this Decision.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
