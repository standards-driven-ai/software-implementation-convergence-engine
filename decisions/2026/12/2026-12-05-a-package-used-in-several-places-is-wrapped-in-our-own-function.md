---
decision_uuid: 961b0e07-fdd6-4b6b-a5ab-7ed6fce8b610
decision_slug: 2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function
title: "A third-party package used in several places is wrapped in one function of our own that states our intent"
record_schema_version: 1
scope: repository
decided_on: 2026-12-05
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# A third-party package used in several places is wrapped in one function of our own that states our intent

## Challenge Statement

This engine's standards said an atomic function imports only domain constants and types and the standard library (`guideline:core-rules` R03 and `guideline:layered-functions` § The Call Graph, after baseline line 78), and the import-boundary research of 2026-12-02 enforced that as a ban on named third-party packages. Nothing said where a third-party package may be called, or when calls to it are gathered behind a function of ours. Without a rule, one session calls a package from every function that needs it and another wraps it everywhere, so two sessions given the same design produce different inventories, and a change to the package touches as many functions as call it.

## Decision

No rule limits an atomic function to the standard library, and packages are not limited by layer. A third-party package used once may be called directly; once used in several places it is wrapped in one function of our own, at the atomic or composed layer, whose name and parameters state our intent. Wrapping for its own sake and replicating a package are both ruled out. A vendor SDK still stays in its provider adapter even when used once, for vendor independence.

The standard: `guideline:layered-functions` § The Call Graph and § Third-Party Packages; `guideline:dependencies-and-supply-chain` § Adding a Dependency; `guideline:deriving-the-function-inventory` § Placing and Naming Units; `guideline:core-rules` R03 and R15.

## Rationale

Single responsibility and DRY of intent are the main reasons for layered functions: with both, code declares its intent, absorbs change, and is maintainable, composable, extensible, reusable and testable. A third-party package used in several places is a shared intent that will keep those places changing together, so the intent gets one home (baseline § 2): a function of ours, named and parameterized for what we mean by the call, so that a switch of package or a change in its interface touches that one function. A package used once has no second caller to share with, so a wrapper there would be built for a hypothetical consumer (baseline § 6). The wrapper is a responsibility of its own, assigned to one layer (baseline § 1), so the layered decomposition places it like any other unit: atomic when it is one operation, composed when stating our intent takes several.

Limiting atomic functions to the standard library has the appeal of a mechanical check, but it is not a rule of the layered architecture and serves no intent: it would force a third-party call out of the atomic layer for no reason and, in Python, can be expressed only as a list of banned packages. Wrapping every package would be uniform, but a wrapper that only renames a call states nothing of ours, and one that re-implements the package duplicates it. Both are wrapping for its own sake. The chosen rule costs one move when a package gains its second use: the first caller moves onto the new wrapper. That is the moment the shared intent appears, so it is the right moment to give it a home.

A vendor SDK is the exception that already has its own rule: it stays in its provider adapter even when used once, because that rule serves vendor independence, a different intent.

**When to revisit:** when sessions given the same design disagree on when a package counts as used in several places; when a wrapper is found that states no intent beyond the package's own call.

## Options Considered

### Call once directly; wrap once used in several places (chosen)

**Advantages**

- A switch or change to a package touches one function.
- The wrapper states our intent in its name and parameters, so code declares what it means rather than which package it uses.
- No wrapper exists that no second caller needs.
- Places the wrapper by the same layer rules as every other unit.

**Disadvantages**

- The second use of a package moves the first caller onto the wrapper.
- "Several places" needs a reading; this Decision reads it as more than one of our functions.

### Atomic functions import only the standard library

The earlier text of R03 and its import-boundary contract.

**Advantages**

- A mechanical check: a ban on named third-party packages.

**Disadvantages**

- Serves no intent: it forces a third-party call out of the atomic layer for no reason of design.
- No Python tool expresses it except as a list of banned packages, which must be kept up to date by hand.

### Wrap every third-party package

**Advantages**

- Uniform: every package call has a wrapper of ours.

**Disadvantages**

- Wrapping for its own sake: a package used once gains a function that states nothing new.
- Invites wrappers that only rename a call, or that re-implement what the package does.

## Consequences

- R03 no longer names the standard library, and no import-boundary contract bans third-party packages from atomic functions.
- Inventories hold one wrapper per package used in several places, at the atomic or composed layer.
- The design side records the same rule for decomposition.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
