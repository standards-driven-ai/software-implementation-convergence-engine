---
decision_uuid: b06def2e-9460-4e1a-9782-123c0e00e847
decision_slug: 2026-12-04-test-names-derive-from-case-ids
title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"
record_schema_version: 1
scope: repository
decided_on: 2026-12-04
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard

## Challenge Statement

Every test this engine writes builds a test case the design lists (`guideline:core-rules` R02), and R10 asked only that its title cite the acceptance criterion it proves. The second comparison trial of design detail (2026-12-02) found test names agreed at only 0.04 to 0.28 in every arrangement tried, and led to a proposal that cases live in the design as data, produced from each type's case templates crossed with the criteria, each with an id, and that a test's name derive from its case id. Without that, two implementations cannot be compared case by case. Nor did anything say what happens to a test a session finds it needs that the design does not state.

## Decision

A test's name derives from the design's case id, spelled by the stack adapter's rule; where a design gives no case ids, a test cites its acceptance criterion in its title. The case-data form is the design's and waits for a trial; this engine builds the cases as given. A test the design does not state is raised to the design's owner as a gap, unless it falls below the level at which the design specifies test cases and belongs in a foundational implementation standard. A surviving mutant that pins behaviour the design does not state is reported, not killed with a test of this engine's own invention.

The standard: `guideline:testing` § Tests Prove Criteria and § Mutation Testing; `guideline:deriving-the-function-inventory` step 1; `guideline:core-rules` R10; each language's names pattern (`pattern:python-names`, `pattern:typescript-names`).

## Rationale

The convergence this engine aims at is the same test cases, the same function decomposition and the same behaviour and results every time; minor variance inside a function, such as a conditional expression in place of an if statement, is acceptable. Test names are where every arrangement in the trial diverged most, so two implementations of one design could not be compared case by case. Cases as data with ids are the only mechanism proposed that gives the same test cases every time, and a name derived from the case id makes each test traceable to the case it builds. Keeping titles that cite only the acceptance criterion needs nothing new from the design, but several tests prove the same criterion, so their names still diverge.

The mechanism was not tested in the trial. The cases trial compares cases as data, with and without typed lines, case by case and with branch coverage, and also asks whether narrowing test cases drops only what adds nothing, without losing behavioural coverage. Until designs carry case ids, the earlier rule stays as the fallback.

A test the design does not state is either a gap at the design's level, which belongs in the design so every implementation gets it and the cases stay the same everywhere, or a low-level test every implementation should have whatever the design, which a foundational standard can hold once. Writing it only in one implementation would make that implementation's tests differ from every other's, which is the divergence case ids exist to remove.

**When to revisit:** after the cases trial; when names derived from case ids prove unreadable in a language; when narrowing cases is found to drop behavioural coverage.

## Options Considered

### Names from case ids (chosen)

**Advantages**

- Two implementations can be compared test by test.
- Each test is traceable to the case it builds, which serves the aim of the same test cases every time.
- Removes the point where every arrangement in the trial diverged.

**Disadvantages**

- Depends on designs carrying case ids, which the design format does not yet define.
- Untested until the cases trial.

### Tests a session finds it needs, written where it finds them

**Advantages**

- No wait for the design or a standard.

**Disadvantages**

- Implementations of one design end with different tests, and the gap in the design stays unfixed for the next one.

### Titles that cite the criterion only (the earlier R10)

**Advantages**

- Needs nothing new from the design.

**Disadvantages**

- Several tests share a criterion, so names still diverge and implementations cannot be compared case by case.

## Consequences

- `guideline:testing` § Tests Prove Criteria and § Mutation Testing state points 4 and 5.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
