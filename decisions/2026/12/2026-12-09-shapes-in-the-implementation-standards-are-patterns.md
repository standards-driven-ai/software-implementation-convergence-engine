---
decision_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18
decision_slug: 2026-12-09-shapes-in-the-implementation-standards-are-patterns
title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"
record_schema_version: 1
scope: repository
decided_on: 2026-12-09
concerns: [repository-structure, guardrails]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T11:05:00Z"}
---

# The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails

## Challenge Statement

This engine's guidelines were harvested as guidance, and many of their sections are shapes applied as written: the import-linter contracts, the ESLint boundary rules, the compiler options, the pnpm supply-chain settings, the React lint tripwires, function signatures, the entry shell, the package wrapper, the provider adapter, the drop-in component contract, and the numbered steps of design intake, migration rehearsal, mutation-survivor triage, bug fixing, flake investigation, analytics verification and the security-patch exception. The kernel separates the two kinds: a guideline guides how work is done and how to choose; a pattern states one shape to apply, and a guideline that needs a shape cites it (the kernel's `guideline:writing-records` § Guidelines and Patterns; `guardrail:standard-form`). Filed as guidance, these shapes carry no closed question a check can ask of an instance, and they are read as open to weighing when they are not.

Two further misfilings: § The Checks of `guideline:checks-and-automation` is a table of values with per-value data, which is a registry, not guidance; and the checks it lists that a reviewer carries out have no guardrail to run them.

On 2026-12-09 it was ruled that patterns are preferred and guidelines kept for judgement, that a guideline holding shapes is split, that a guardrail is written where it can cover the patterns, that a table of values with per-value data is a registry, and that a `data-shape` is the internal content of one record or file while a `project-layout` is which files and directories a project has, what each holds and how they connect.

## Decision

1. **The shapes become patterns.** Each section listed above moves to a pattern of the kernel's types: `data-shape` for one file's content, `interface` for a callable contract, `naming-format` for test names, `repeatable-procedure` for a fixed step sequence. The guideline keeps what is weighed and cites the pattern. The patterns are listed in `registry:patterns`.
2. **One file's content is a `data-shape`; a project's arrangement is a `project-layout`.** The single-file shapes of the stack adapters are `data-shape` patterns now. Their module layouts, file sets and task layouts wait for the `project-layout` type, which the staged app standards import declares (`backlog:project-layout-patterns-for-the-stack-adapters`).
3. **The checks are a registry.** § The Checks moves to `registry:code-checks`; `guideline:checks-and-automation` cites it.
4. **Two guardrails cover the checks a reviewer carries out:** `guardrail:inventory-conformance` (the function inventory and call graph, R02 and the call half of R05) and `guardrail:pattern-conformance` (every pattern of this engine that applies to a changed file or recorded piece of work, through its Conformance Question). They review a project this engine builds, so this repository does not select them; running them there is `backlog:guardrails-for-built-projects`.
5. **Guidelines the staged app standards import changes are not converted now.** `guideline:deriving-the-function-inventory`, `guideline:layered-functions`, `guideline:validation-and-errors` and `guideline:core-rules` are converted after that import merges, each by its own backlog item.

## Rationale

A shape applied as written belongs where it can be applied and checked as written. Moving each into a pattern gives it one home, a complete form, an example and a closed question; the guideline that cited it becomes shorter and holds only what a session weighs. The rules themselves are unchanged: every pattern carries forward the ruling of the Decisions behind the section it came from, and the proposals still awaiting ratification stay marked as such (`backlog:stack-adapter-rules-awaiting-ratification`).

The boundary between a data shape and a project layout follows what is shaped. A configuration file's fields are data a person writes and a tool reads, which is the kernel's `data-shape`; which files a project holds and how they connect is not one file's content. Converting the single-file shapes now and leaving the arrangements for the `project-layout` type avoids both a type declared twice and a conflict with the import that declares it.

A table of checks with what each catches, when it runs and what carries it out is a vocabulary with per-value data, so it is a registry, which other records cite by value. The checks a person or agent carries out become guardrails because a guardrail is the kernel's unit for one narrow question decided against written standards; one general guardrail asking each applicable pattern's own Conformance Question covers every pattern without a guardrail per pattern, and grows as patterns are added.

**When to revisit:** when the `project-layout` type is on main; when a repository can select another repository's guardrails; when a shared module holds a shape this engine states here (`backlog:shapes-shared-with-the-design-side`).

## Options Considered

### Split the shapes into patterns, the checks into a registry and guardrails (chosen)

**Advantages**

- Each shape has one home, applied as stated, with a closed question a check can ask of an instance.
- The guidelines shrink to what is weighed, which is what the kernel's split asks of them.
- The checks become citable values, and the reviewer-run ones become guardrails with a stated question and findings.

**Disadvantages**

- More records: twenty patterns, two guardrails, a registry.
- Until the guidelines the staged import touches are converted, some shapes are stated twice: the entry shell and the package wrapper in their patterns and in `guideline:layered-functions`.
- The guardrails do not run until a built project can select them.

### Keep the guidelines whole

**Advantages**

- No records move; no citations change.

**Disadvantages**

- Shapes stay mixed with guidance, against the kernel's split, and no check can ask a closed question of a built project.
- `guardrail:standard-form` would find each such section on its next change.

### Declare the `project-layout` type here as well, and convert the layouts now

**Advantages**

- The highest-value stack-adapter conversions land at once.

**Disadvantages**

- The type and its Decision are part of the staged import; declaring them here either conflicts with it or references its patterns, which are not on main, so lint fails.

## Consequences

- Twenty patterns are added to `registry:patterns`, and the stack adapters, `guideline:testing`, `guideline:migrations`, `guideline:taking-in-a-design`, `guideline:dependencies-and-supply-chain`, `guideline:precedent-scope-and-vendors` and `guideline:checks-and-automation` cite them.
- `registry:code-checks` and `guardrails/registry.md` are added, and lint indexes the guardrails.
- Backlog items record each deferred conversion, the guardrails' gap and the shapes shared with other engines.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
