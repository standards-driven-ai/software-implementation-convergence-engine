---
decision_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a
decision_slug: 2026-12-04-provider-adapter-and-the-ready-standards-items
title: "Provider adapter and stack adapter, and seven ready standards items"
record_schema_version: 1
scope: repository
decided_on: 2026-12-04
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Provider adapter and stack adapter, and seven ready standards items

## Challenge Statement

This engine's standards used the bare word "adapter" for code that holds one vendor's SDK (`guideline:core-rules` R15 and three standards), while the second comparison trial of design detail (2026-12-02) led to a proposal of "stack adapter" for the per-option package an engine works through. The same trial found eight choices that every implementation session, at every level of design detail, left undecided; each needs one line in a standard rather than a line in every design. One of the eight, what "present" means for a request field, decides which failure a client sees and is the design's; the other seven govern how code is written.

## Decision

**Names.** Code for one provider behind a port is a *provider adapter*; the per-option package an engine works through is a *stack adapter*, where the design side's adaptations are found too. The bare word "adapter" is not used. Where they are stated: `registry:guidelines` § Stack adapters; `guideline:precedent-scope-and-vendors` § Vendors; `guideline:core-rules` R15.

**The seven items** are ruled once, each in the standard that owns its subject:

| # | Item | Home | Why there |
| --- | --- | --- | --- |
| 2 | Whether a store's own failure passes through or is wrapped | `guideline:validation-and-errors` § Errors | It holds the shared error vocabulary rule |
| 3 | Whether a selected platform package may be imported below the entry shell | `guideline:layered-functions` § The Call Graph | An import edge is a call-graph rule |
| 4 | The shape of fetched records and where record types live | `guideline:naming-and-interfaces` § Explicit Interfaces | It is the explicit-interfaces rule applied to reads |
| 5 | Where constants live and how each is named | `guideline:naming-and-interfaces` § Naming, with each stack adapter's spelling | Placement is already ruled in the derivation guideline; naming is this guideline's |
| 6 | Whether stored data is trusted or validated on read | `guideline:validation-and-errors` § Validation | It holds the boundary rule |
| 7 | How a zero amount is signed | `guideline:data-state-and-precision` § Numeric Precision | It holds every numeric-precision rule |
| 8 | How dependencies are bound at the entry | `guideline:layered-functions` § The Call Graph | Binding is an entry-shell rule |

In short: a store's failure is wrapped; only the hosting package stays at the entry; fetched records are typed; constants have one home and a declarative or design-given name; stored data is validated on read; a zero amount carries no sign; dependencies are bound once at the entry. Items 2 to 6 and 8 are derived from the guidance the engine cites; item 7, where the guidance is silent, was ruled on 2026-12-08; the TypeScript constant spelling is the agent's proposal.

Item 1, what "present" means for a request field, is not this engine's: it decides which failure a client sees, and behaviour on inputs the cases do not list is the design's (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`).

## Rationale

A choice that every session leaves undecided is a choice every session makes for itself, so it recurs as a divergence in every implementation. The same eight choices recurred in every session at every level of design detail, so stating each once, in the standard that already owns its subject, removes a recurring divergence at little cost. Six of the seven lines follow from guidance this engine already cites; stating them closes the reading each session made for itself. The import line is narrow on purpose: what an entry shell owns is the framework that hosts it, so only that package is kept at the entry, while a client library is the very thing an effect function exists to call, and moving it up would leave the effect function with nothing to do. A zero amount carrying no sign means two equal amounts always compare, store and print the same. Writing the choice into every design instead would let each design choose differently, but nothing in these seven items varies by design: they govern how code is written, and a line repeated in every design can also vary by accident. The first item is the exception, because what counts as a present request field decides which failure a client sees, and behaviour a client sees is the design's.

The names follow the same reasoning about one home per meaning. "Adapter" already has a code sense in the guidance, code that holds one vendor's SDK behind a port, and the trial gave it a package sense, the per-option package an engine works through. Qualifying both senses ("provider adapter", "stack adapter") removes the collision without renaming anything that works.

**When to revisit:** when a design needs a stored record trusted without parsing (a measured cost); when a language's idioms make entry-bound dependencies awkward (then recorded as a language divergence); when the proposals marked above are ruled on.

## Options Considered

### One line per item in the standard that owns it (chosen)

**Advantages**

- Each choice is made once, in the standard that owns its subject; designs do not repeat it.
- Removes a divergence that recurred in every session of the trial.
- Most lines follow from guidance already cited, so little new is ruled.

**Disadvantages**

- One line, the TypeScript constant spelling, is a draft until ruled.

### A line in every design

**Advantages**

- Each design can choose differently where it needs to.

**Disadvantages**

- The same choice is written in every design, and can vary by accident where nothing calls for a difference.
- These items govern how code is written, not what a client sees, so they are not the design's to vary.

### Leave the bare word "adapter"

**Advantages**

- No renaming in the standards.

**Disadvantages**

- One word with two meanings, the code that holds a vendor's SDK and the per-option package an engine works through, so a reader must guess which is meant.

## Consequences

- "Stack package" is renamed "stack adapter" throughout this engine's standards: the per-language standards, their guidelines (`guideline:stack-adapter-{slug}`) and the Decisions that name them, so "package" means only a third-party or platform package.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
