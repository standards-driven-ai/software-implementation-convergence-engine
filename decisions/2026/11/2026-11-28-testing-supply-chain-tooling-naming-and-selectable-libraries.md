---
decision_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3
decision_slug: 2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries
title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"
record_schema_version: 1
scope: repository
decided_on: 2026-11-28
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Testing, supply chain, tooling, naming and selectable libraries in the first standards

## Challenge Statement

The first standards of this engine left open questions on testing, dependencies, tooling, naming and the UI component library. Each needs one settled position that the core guidelines and stack adapters can state and cite, and that can be found and weighed when someone later asks to overturn it.

## Decision

Ten positions in the first standards: mutation testing reports rather than necessarily blocks, and every survivor is addressed; about 80% coverage is the floor, below it only with a waiver; a confirmed-genuine security patch may skip the 14-day minimum age for that one package at that one version; the top layer's functions are "use-case functions"; libraries are chosen by trade-off criteria, with no list kept; ty is the type checker once it covers what the code needs; standard tooling for a language is a selectable standard, and tooling built here gets a design first; a ratified design is approved for implementation, and this engine plans and distributes the change itself; action functions usually start with a verb, information-access functions may be nouns, and there are no getters or setters; the UI component library is selectable.

The standard: `guideline:testing` § Coverage Follows the Layers and § Mutation Testing; `guideline:dependencies-and-supply-chain` § Adding a Dependency and § Security Patches; `guideline:core-rules` R11; `guideline:layered-functions` § The Layers; `guideline:taking-in-a-design` § A Ratified Design Is the Approval and § Selecting Stack Adapters; `guideline:naming-and-interfaces` § Function Names; `guideline:stack-adapter-python` (Types); `guideline:stack-adapter-react` § UI Component Library.

## Rationale

The ten positions share one perspective: a standard should fix what makes sessions converge and keep quality high, and should leave open what varies legitimately between projects and people. Where a rule would block work without adding quality, or fix a choice that is a matter of preference, it is loosened; where a practice degrades code, it is ruled out entirely.

Testing follows that line. Mutation testing measures how good the tests are; it is not a pass or fail gate, so it does not necessarily block, but what it finds is not ignored: a gap is fixed and an accepted survivor is marked. Coverage gets a floor of about 80%, which is reasonable on the understanding that not everything will be tested, while some code deserves far more; going below the floor needs a stated reason and a waiver, so the floor cannot erode silently. A blocking mutation gate or a fixed coverage target would be simpler to check, but either would stop work on numbers that do not measure the same thing across systems.

The supply-chain exception weighs the 14-day minimum release age against the risk of leaving a known vulnerability open. The wait exists because compromised releases are usually caught within days; a security patch that has been confirmed genuine, and not published from a hijacked account, removes that reason. Limiting the exception to one package at one version keeps it from widening into a general bypass.

The naming and tooling positions keep vocabulary and choices precise without overreaching. "Use-case function" replaces "business function" for the top layer only, so "business rules" and similar uses stay where they fit. Getters and setters are ruled out entirely: they are a code smell and a clear sign of sub-optimal code, and a generic operation on a store, or a function named for the action it performs, does the job instead. ty is preferred for its performance once it provides every check the code needs. Standard tooling is a selectable standard rather than a fixed one, and tooling the group builds itself is designed like any other software.

Libraries are guided by trade-off criteria, not a list. A list would never be complete, would need upkeep for every library and language, and would say nothing when a language lacks a suitable library, where another method is used. The UI component library is selectable for the same reason: people prefer different libraries, and embedding one in other stack adapters would force that preference on every project.

Taking in a design follows from designs describing the whole system rather than change records: this engine works out the change from the current state to the ratified design and plans and distributes that work itself.

Recording the ten positions in one Decision keeps one home for questions settled together, which the guidelines cite; ten Decisions would allow each to be superseded alone but would add ten records of a line or two each.

**When to revisit:** when a shared testing-practice standard is published (`backlog:shared-testing-practice-standard`) and items 1 and 2 move into it; when ty lacks a check the code needs; when a confirmed-genuine patch proves malicious.

## Options Considered

### The ten positions, recorded in one Decision (chosen)

**Advantages**

- Quality checks inform and are acted on without blocking on numbers that do not measure the same thing across systems.
- A floor with a waiver keeps coverage from eroding silently while allowing far more where code warrants it.
- Security patches reach production quickly once confirmed genuine, without opening a general bypass of the release-age rule.
- Preferences (the UI library, standard tooling) are selectable, and practices that degrade code (getters and setters) are ruled out.
- The guidelines cite one record, and the reasons are kept for any later overturn.

**Disadvantages**

- One Decision holds ten small positions, so one cannot be superseded without touching the record of the others.
- Confirming a patch genuine is a judgement made per patch, with no mechanical check yet.

### Mutation testing as a blocking gate, with a fixed coverage target

**Advantages**

- Mechanical: a change passes or fails on numbers.

**Disadvantages**

- Blocks work on survivors and percentages that do not measure the same thing across systems.
- A fixed target invites tests written to reach the number rather than to cover behaviour.

### Every patch waits the full minimum release age

**Advantages**

- One rule with no exception to judge.

**Disadvantages**

- Leaves a known vulnerability open for up to 14 days after a genuine fix exists.

### A maintained list of approved libraries, with one embedded UI library

**Advantages**

- A session looks a library up instead of weighing trade-offs.

**Disadvantages**

- Never complete; needs upkeep for every library and language, and says nothing when a language has no suitable library.
- Forces one preference for a UI library on every project.

### One Decision per position

**Advantages**

- Each position can be superseded alone.

**Disadvantages**

- Ten records for questions settled together, most of a line each.

## Consequences

- `guideline:dependencies-and-supply-chain`, `guideline:testing`, `guideline:taking-in-a-design`, `guideline:naming-and-interfaces`, `guideline:layered-functions` and the Python and React stack adapters state these positions and cite this Decision.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
