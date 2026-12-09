---
decision_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8
decision_slug: 2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter
title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"
record_schema_version: 1
scope: repository
decided_on: 2026-12-04
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule

## Challenge Statement

This engine's standards said the design names no functions or parameters, and that every function name is derived here (`guideline:deriving-the-function-inventory`, `guideline:naming-and-interfaces`, `guideline:taking-in-a-design`). The second comparison trial of design detail (2026-12-02) led to a proposal that the design give each function a language-neutral id, built by rule from its type and the design's own field and result names, and that the per-language package own spelling. Without a ruling, two sessions spelling or ordering the same names differently diverge even when the design agrees.

## Decision

Function ids and the names of data fields and results come from the design, and this engine does not rename them. Each stack adapter spells them, and fixes parameter order, module placement and asynchronous declaration, by fixed rule. Where a design gives no id yet, names are derived as before. The parameter-order rules written into the Python and TypeScript stack adapters are the agent's proposal, awaiting ratification; until then a case they do not settle is raised.

The standard: `guideline:naming-and-interfaces` § Function Names; `guideline:deriving-the-function-inventory`; `guideline:taking-in-a-design` § What the Design Decides and What This Engine Decides; `pattern:python-names` and `pattern:typescript-names`; `guideline:stack-adapter-python` and `guideline:stack-adapter-typescript` § Signatures and Asynchrony and § Module Layout.

## Rationale

The earlier standard kept names out of the design because function names and parameters can shift with the language a design is implemented in, and a design is meant to express a coherent design for convergent implementations, not a pseudo coding language. That reason holds for spelling and parameter order, which differ by language. It does not hold for the names themselves: a field, a result or a responsibility already has a name in the design, and a language-neutral id built by rule from it keeps one home for that name. Ids from the design therefore remove a place where sessions could differ, while the stack adapter keeps what genuinely varies by language.

This is a design argument, not a measured finding. Naming templates in this engine's standards alone reached 0.91 agreement with nothing named in the design, and the gap to full agreement was one session disagreeing about which units exist, not about names. Keeping names here alone would avoid a new dependency on the design format, but a function's name would then depend on the language's package rather than on the design that defines it. Whether ids stay neutral across languages needs a second stack to test.

**When to revisit:** when a second stack shows an id cannot be spelled by rule; when designs carrying ids and naming templates here are compared directly.

## Options Considered

### Names from the design; spelling by the stack adapter (chosen)

**Advantages**

- A name the design already owns has one home; this engine never renames it.
- Names do not depend on a language; only their spelling does, by fixed rule.
- The reason for the earlier standard, that names and parameters shift by language, is kept where it applies: spelling and parameter order.

**Disadvantages**

- Not shown by the runs to converge better than templates here.
- Depends on designs carrying ids, which the design format is still defining.

### Naming templates in this engine's standards only

Every function name is derived here from the design's responsibilities, as before.

**Advantages**

- Measured at 0.91 agreement with nothing named in the design.
- Needs nothing new from the design.

**Disadvantages**

- A function's name depends on the language's stack adapter rather than on the design that defines the responsibility.
- Names the design already owns are derived a second time here, so two homes can disagree.

## Consequences

- Each language has a names pattern (`patterns/naming-format/`) and its stack adapter a § Signatures and Asynchrony; a new language needs both before its stack adapter is selected.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
