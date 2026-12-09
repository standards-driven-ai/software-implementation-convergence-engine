---
guideline_uuid: f01e1fbd-32f7-4304-b4ed-4661247d51a2
guideline_slug: testing
title: "Testing as a design check"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
  - {record_kind: decision, record_uuid: 35008fa8-0ba2-4748-9298-793bbd4204f6, record_title: "Every function has one responsibility to test, and a use-case function only arranges"}
---

# Testing as a design check

How this engine proves the code does what the design says. Tests are written by this engine from the design's acceptance criteria; the criteria themselves are the design's.

## Tests Prove Criteria

- **A test's name derives from the design's case id**, spelled by the stack's names pattern (`pattern:python-names`, `pattern:typescript-names`); the case id traces the test to its criterion and to the slot of its case template (`decision:2026-12-04-test-names-derive-from-case-ids`). Where a design gives no case ids, each test cites the acceptance criterion it proves in its title (`register-account AC-3: …`) (guide:testing-practices line 7).
- A behaviour with no criterion is a gap raised to the design's owner, never tested into existence (line 8). New behaviour defined while fixing a bug means a new criterion, not only a test (line 9).
- **A test the design does not state** is first raised to the design's owner as a gap, wherever it fits the level at which the design specifies test cases. A low-level test that falls below that level, and should exist whatever the design approach, may instead be a foundational implementation standard of this engine, written once for every implementation (`decision:2026-12-04-test-names-derive-from-case-ids`).

## Coverage Follows the Layers

| Layer | What its tests prove |
| --- | --- |
| atomic | Aim for full line and branch coverage; 80% or more is acceptable when the untested paths add little (error-message formatting, defensive defaults) and testing them would only lengthen the run (baseline line 147; ruling 2026-10-25) |
| composed | Orchestration, pass-through, short-circuiting, and that parameters change results (line 147) |
| use-case | That it calls the right behaviour at the right time, on every happy path and every documented error case (line 147; `decision:2026-12-04-every-function-has-one-responsibility-to-test`) |

- **Aim for full coverage of what is built**, knowing full coverage is not an exact ratio across systems, and some code warrants far more than the floor (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).
- **About 80% is the floor.** Coverage below it is accepted only with a waiver, submitted in the Change, that states the genuine reason; not everything is tested, but nothing falls below the floor silently (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).

## How Every Test Is Written

- Positive **and** negative tests for every unit (line 149).
- Mock only at the unit's own boundary (direct delegates or SDK client), never deeper; never mock managers inside pure functions (line 150).
- Deterministic: stubbed clocks, no randomness, no real sleeps, no network; Arrange / Act / Assert (line 151).
- Test level follows whose behaviour is asserted: truth that lives in an engine (a datastore condition, search semantics, broker routing) is an integration test (line 152; guide:events-messaging line 36).
- Prove parameters are used: different inputs produce observably different results (line 153).
- Assert the action succeeded, not merely that nothing visibly broke (guide:testing-practices line 17). Check tests actually ran: skipped suites and tests that never reach their interesting case pass vacuously (line 16).
- Event handlers are tested with constructed events, including duplicates and out-of-order sequences (guide:events-messaging line 35).

## Bugs and Guards

- Reproduce a bug with a failing test before fixing it, and confirm it fails on the old code; fix the root cause, cover the class of edge cases it belongs to, and name the root cause in the commit message (line 154; guide:testing-practices line 14).
- When one instance is found, audit for every other instance and fix it in the shared primitive (guide:testing-practices line 26). One judgment per concept: a single function decides a condition and every view reads it (line 27). One home per kind of constant, with a tripwire test (line 29).
- Every guard is shown to fail: lint rules, tripwires and budgets each get tests that feed them bad input and assert they fire, and stay quiet on good input (line 15).

## Mutation Testing

- Mutation testing judges a suite's quality; coverage shows what ran, mutation testing shows what the tests would notice (line 148; ruling 2026-10-25).
- It validates test quality and does not necessarily block (line 158; `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`). It runs at the end of a block of work or before a release, on request, in slices with incremental results, never on every change (guide:testing-practices lines 50-52).
- **Every survivor is addressed**; none is left standing unexamined (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`):
  - a survivor that reveals a gap in the tests or the code has the gap fixed: killed with a behavioural test, or removed by simplifying code whose mutant is equivalent (guide:testing-practices line 54);
  - a survivor that pins behaviour the design does not state is reported to the design's owner as such, not killed with a test of this engine's own invention (`decision:2026-12-04-test-names-derive-from-case-ids`);
  - an acceptable survivor is listed and suppressed with a line-level pragma naming the mutator and the reason (each stack adapter § Mutation Pragmas). Acceptable survivors: configuration constants, error-message formatting, dependency configuration parameters, defensive defaults (lines 159-162).
- Fixtures are built per test, never at module level or in a shared setup that belongs to no test, so their assertions run against mutants (guide:testing-practices line 53).
- Scores are read separately: killed of covered, and covered of all (line 55).

## Flakiness

A test that fails only under load has real causes: reproduce with throttling and repetition, alone and with its predecessor, on the code before the change; report machine load with the result; revert speculative fixes once the cause is found; never edit code while long runs are in progress (guide:testing-practices lines 59-62).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline §12, lines 147-154
- baseline §12 Mutation Testing Philosophy, lines 158-164
- guide:testing-practices, lines 5-29, 48-62
- guide:events-messaging, lines 35-36
- ruling:2026-10-25 (aim for full coverage, accept 80% or more, judge the suite by mutation testing)
- `decision:2026-12-04-every-function-has-one-responsibility-to-test` (a use-case function's test checks that it calls the right behaviour at the right time)
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (mutation testing does not necessarily block and its survivors are addressed; about 80% coverage is a floor, below it only with a waiver)
- `decision:2026-12-04-test-names-derive-from-case-ids` (a test the design does not state goes back to it as a gap, or is a foundational implementation standard)
