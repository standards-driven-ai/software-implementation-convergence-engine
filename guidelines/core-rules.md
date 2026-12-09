---
guideline_uuid: 5cb01e1d-eada-4822-b93a-01f3ad9e63cb
guideline_slug: core-rules
title: "Core rules"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: 35008fa8-0ba2-4748-9298-793bbd4204f6, record_title: "Every function has one responsibility to test, and a use-case function only arranges"}
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
---

# Core rules

The binding, checkable statements of `implementation-core`. Each either holds or is violated. Cited as `guideline:core-rules` R{nn}. Severity `blocking` stops the change; `warning` is reported. The guideline each rule enforces explains it; the rule only states it.

| Rule | Statement | Severity | How it is checked | Guideline | Source |
| --- | --- | --- | --- | --- | --- |
| R01 | Work starts only from a ratified design, pinned by version, or, for upkeep, from a cited standard in force | blocking | The Change names the design's UUID and version, or the standard; review | `guideline:taking-in-a-design` | ruling 2026-11-22/23; ruling 2026-11-24 |
| R02 | Every responsibility the design defines is fulfilled and every test case it lists is built; function names, parameters, layers and edges follow `guideline:deriving-the-function-inventory`; the inventory is closed: no function exists that the design's responsibilities and that procedure do not produce, and work that would add one or change a result at a boundary is raised first; every choice the design and the standards leave open is reported as an Assumption | blocking | Inventory conformance (`guideline:checks-and-automation`) | `guideline:deriving-the-function-inventory` | baseline line 69; decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries |
| R03 | Calls point down only and form a DAG: use-case → composed, atomic; composed → composed, atomic; atomic → domain constants and types; no feature calls another feature's use-case function | blocking | Layer tripwire (each stack adapter § Lint Tripwires) | `guideline:layered-functions` | baseline line 78; `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function` |
| R04 | Transaction, error and retry managers appear only in use-case functions, and a re-attempt follows only a transient failure, under the configured retry policy | blocking | Review; stack adapter lint where tooled | `guideline:layered-functions` | baseline lines 75, 81; `decision:2026-12-04-every-function-has-one-responsibility-to-test` |
| R05 | An entry shell imports only a use-case function's public surface, and calls one use-case function | blocking | Layer tripwire for the import; review for the call, which no import tool covers | `guideline:layered-functions` | baseline line 83; guide:rest-api line 37 |
| R06 | A pure atomic performs no I/O and raises no error for business logic | blocking | Review; tests run without stubs for it | `guideline:layered-functions` | baseline lines 73, 80 |
| R07 | Input is validated once, at the boundary, in the order presence → type → format → domain → cross-field → business rules, and invalid input is rejected, never coerced, unless a documented justification is cited | blocking | Review; negative tests (R09) | `guideline:validation-and-errors` | baseline lines 120-123 |
| R08 | No client-facing response carries a stack trace, exception text or an upstream body | blocking | Negative tests asserting the error envelope | `guideline:validation-and-errors` | baseline line 127; guide:rest-api line 24 |
| R09 | Every validation rule and every authorization gate has a negative test asserting the rejection and its code | blocking | Review of tests against the design's rules | `guideline:validation-and-errors` | baseline lines 128, 149; guide:rest-api line 42 |
| R10 | Every test of behaviour is named from the design's case id it builds, or, where the design gives no case ids, cites in its title the acceptance criterion it proves | warning | Test-title scan | `guideline:testing` | guide:testing-practices line 7; `decision:2026-12-04-test-names-derive-from-case-ids` |
| R11 | No dependency, CI action, base image or one-off tool version published less than 14 days before installation is installed, except a security patch confirmed genuine and recorded in the Change, and the age is enforced in configuration | blocking | Supply-chain configuration tripwire; review of any recorded security patch | `guideline:dependencies-and-supply-chain` | baseline line 132; `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` |
| R12 | Versions are pinned exactly, the lockfile is committed, and CI installs frozen | blocking | Supply-chain configuration tripwire | `guideline:dependencies-and-supply-chain` | baseline line 133 |
| R13 | Dependency install scripts are denied unless allow-listed, each allowed entry with a comment saying why | blocking | Supply-chain configuration tripwire | `guideline:dependencies-and-supply-chain` | baseline line 134 |
| R14 | Every CI action is pinned to a full commit SHA | blocking | Workflow scan | `guideline:dependencies-and-supply-chain` | baseline line 137 |
| R15 | No vendor or transport identity appears in a domain name, field, URL or contract outside provenance fields, and a vendor SDK is imported only inside its provider adapter | blocking | Lint import restriction; review of names | `guideline:precedent-scope-and-vendors` | baseline lines 100, 141; guide:hosting line 13 |
| R16 | A bug fix includes a test that fails on the code before the fix, and its commit message names the root cause | blocking | Review; the test run against the parent commit | `guideline:testing` | baseline line 154; guide:testing-practices line 14 |
| R17 | Tests use no real clock, randomness, sleep or network | blocking | Review; stack adapter lint where tooled | `guideline:testing` | baseline line 151 |
| R18 | Commits and merges are gated on the exit status of their checks | blocking | The hook and CI configuration | `guideline:checks-and-automation` | guide:testing-practices lines 21-22 |
| R19 | A migration is rehearsed on a copy at the schema version the plan pins, with its evidence recorded, and is never run against production data by this engine | blocking | Rehearsal evidence in the Change; review | `guideline:migrations` | ruling 2026-11-22/23 |
| R20 | Money and equality-sensitive figures never use binary floating point | blocking | Review; stack adapter lint where tooled | `guideline:data-state-and-precision` | guide:data-modeling line 22 |
