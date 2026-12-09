---
guideline_uuid: 4317e46e-2a44-4886-8e11-0a7d02d26575
guideline_slug: layered-functions
title: "Layered function architecture"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: ff3916b7-e12f-4c46-9484-494746073bae, record_title: "Effects, calculations and field validators are generic operations; business checks and decisions are one function per rule"}
  - {record_kind: decision, record_uuid: 35008fa8-0ba2-4748-9298-793bbd4204f6, record_title: "Every function has one responsibility to test, and a use-case function only arranges"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
  - {record_kind: decision, record_uuid: 961b0e07-fdd6-4b6b-a5ab-7ed6fce8b610, record_title: "A third-party package used in several places is wrapped in one function of our own that states our intent"}
---

# Layered function architecture

All implementation code is organized into three layers plus a thin entry shell, so independent implementers of the same design produce the same function inventory and call graph (baseline line 69). The unit of separation is the responsibility: one named kind of work, defined once, assigned to exactly one layer (baseline line 49).

## The Layers

| Layer | What it is | May do | Never does |
| --- | --- | --- | --- |
| atomic, pure | One operation with no I/O: a calculator, validator or transform. Deterministic; generic and reusable, except a business check or decision, which is one named function per rule | Take arguments, return values | I/O; raise for business logic (validation happens upstream) |
| atomic, effect | One operation on one class of interaction: a generic request to a store, a downstream service or a broker, or one specific thing done with the standard library. The interaction need not be external | That one operation, on the target and parameters it is given | Fix the specific table, item type or parameters a case needs; wrap itself in a manager; compose other units |
| composed | Owns one responsibility it fulfils by arranging atomic or composed units, such as batch-getting items; created for the responsibility, not only when code is shared | Call atomic and composed units | I/O of its own; business policy of its own; translate or swallow errors |
| use-case | Expresses one case meaningful to a user by only arranging the functions that support it, mostly composed, sometimes atomic | Hold the transaction, error and retry managers (the only layer that may) | Do work of its own; call another feature's use-case function |
| entry shell | Not a layer: a factory call plus one use-case invocation | Parse input, call one use-case function, translate typed errors to the client contract | Business logic |

**An atomic function is one operation, generic and reusable.** One operation per function does not mean one line of code per function. An effect atomic exposes, for example, getting an item from a table as a generic request; it is not one function per record type and table, which would be overly specific. The use-case function specifies which type of item to get from which table, and wires in the request parameters, validated first, that make the request (`decision:2026-12-04-generic-operations-and-one-function-per-business-rule`).

**Which pure atomics are generic** is ruled in `decision:2026-12-04-generic-operations-and-one-function-per-business-rule`: calculations, transforms and field validators are generic, with their specifics passed in; a business check or decision is one named function per rule. When a unit is generic is a working rule, tested in the trials:

- A step is **one named function per rule** when its correctness can be stated only by citing a business rule: a check whose failure, or a decision whose outcome, the acceptance criteria fix for this domain. Its name states the rule. In the validation order, the cross-field and business-rule steps are of this kind.
- **Every other step is a generic operation**: an effect; a calculation or transform; a check applied the same way to every field (presence, type, format, membership in a vocabulary). Everything specific arrives as a parameter: the target, the operands, the pattern, the vocabulary, and the failure it raises, passed as data.
- **The test, when in doubt:** would a reader, given the unit's name and the call that passes its arguments, need the acceptance criteria to know what is being enforced? If so, it is one named function per rule.
- A case the working rule does not settle is raised (`guideline:taking-in-a-design` § When the Design Is Incomplete or Wrong), never decided by the session.

**A generic operation is never duplicated:** a named function whose rule needs a generic operation calls that generic function rather than copying its work, and is therefore composed. There are no getters or setters.

**Every function has one responsibility to test** (`decision:2026-12-04-every-function-has-one-responsibility-to-test`). Single responsibility is the highest-priority reason for separating concerns. An atomic function does one thing. A use-case function only arranges the functions that support its use case, reading as close to natural language as the language allows, and its test checks that it calls the right behaviour at the right time; any work it would do itself is a responsibility that moves into a composed or atomic function. A composed function owns one responsibility it fulfils by arranging other units. Prefer many composed functions to a few that only extract shared code. For example, a use-case function does not validate its input itself: a composed function owns validating that input and arranges atomic validators, each pure and each checking one rule, in the fixed validation order, stopping at the first failure. Likewise, a use-case function that batch-gets items from DynamoDB does not define how: a composed function owns one batch-get request and is tested for that, composing formatting the request (possibly shared with other requests) and an effect atomic that calls the SDK, and returns the items it got with the unprocessed keys or a cursor to the next page. Unprocessed keys are a successful partial result, not a failure; whether to fetch more, with what back-off, or to hand the cursor on is the caller's choice, and the use-case function declares the behaviour it wants (§ Managers, Errors and Serialization). Under 10 lines is a common indication for TypeScript and Python, never a rule; other languages may differ.

The top layer's functions are use-case functions, never "business functions" (ruling 2026-11-14). The rule covers only this layer: "business" stays where it fits elsewhere, as in "business rules" in the validation order (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).

Sources: baseline lines 73-76, 80-81; guide:rest-api line 37; `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`; `decision:2026-12-04-generic-operations-and-one-function-per-business-rule`; `decision:2026-12-04-every-function-has-one-responsibility-to-test`.

## The Call Graph

- **Edges point down only, and form a DAG**: use-case → composed, atomic; composed → composed, atomic (acyclic); atomic → domain constants and types (baseline line 78). Packages, the standard library or third-party, are not limited by layer: there is no rule that an atomic function imports only the standard library, and none is enforced (`decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`); where a third-party package is called is § Third-Party Packages.
- **No upward or sideways calls** into another feature's use-case function; reuse across features happens at composed or atomic (baseline line 78).
- **Entry shells import only a use-case function's public surface** (baseline line 83).
- **The hosting package is imported only by entry shells.** The framework that hosts the handler, such as a Lambda handler framework, is not imported below the entry; units below receive what they need from it as parameters. A client library an effect function uses to reach a store or service is not a hosting package: that effect function imports it (`decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 3).
- **Dependencies are bound at the entry.** The entry shell, through its factory, builds each client and configuration value once and passes it down as explicit parameters; no unit below builds a client, reads the environment or holds a module-level client (lang:python line 92; `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 8).
- **Execution order that carries behaviour** is stated in the design's description and acceptance criteria, not implied by structure (baseline line 79). If the design leaves it implicit, raise it (`guideline:taking-in-a-design`).

## Third-Party Packages

Ruled in `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`:

- **Used once, a package may be called directly** from the function that needs it.
- **Used in several places, it is wrapped in one function of our own** whose name and parameters state our intent, so a switch or change to the package touches that one function. It is wrapped once a change to it would otherwise touch more than one of our functions, and the places that used the package call the wrapper instead.
- **The wrapper is atomic or composed**: atomic when it is one operation (effect when the package performs I/O, pure otherwise); composed when stating our intent takes arranging several units. A package's I/O stays in an effect atomic, since a composed function does no I/O of its own. A function that calls a wrapper atomic is composed or use-case.
- **Never wrap for its own sake** (a wrapper that only renames the package's call), **and never replicate a package**.
- A vendor SDK stays in its provider adapter even when used once (R15).

This is DRY of intent applied to dependencies, and one of the main reasons for the layers: with single responsibility and DRY of intent, code declares its intent, absorbs change, and stays maintainable, composable, extensible, reusable and testable (`decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`).

## Managers, Errors and Serialization

- A use-case function declares the behaviour it wants. Transaction, error and retry managers wrap effect units only inside use-case functions; the units stay manager-free so they are trivially testable (baseline line 81). Retries with backoff live there or in infrastructure configuration, never inside atomic units (guide:events-messaging line 31).
- **A re-attempt follows only a transient failure**, under the configured retry policy. A re-attempt after a non-transient failure is a bug (`decision:2026-12-04-every-function-has-one-responsibility-to-test`).
- **Atomic and composed functions communicate only through what they return and the errors they raise.** A composed function that cannot complete an operation raises its error to the use-case function, which may handle it, including by recording it with the error manager.
- **Ledgers.** A use-case function may record each successful and each failed transaction to a transactions ledger and, separately, each error to an errors ledger; an error can occur in a successful transaction as well as a failed one. The two ledgers and the error manager are roles only until their standard is written.
- Atomics raise typed errors from one shared error vocabulary; composed units propagate them; translation to client-facing codes happens at the entry shell or a declared translation unit (baseline line 82).
- Serialization happens only in a response-shaping unit (baseline line 80).

## Routers and Separate Handlers

One router when the work behind several routes is practically identical; separate entry shells when code or responsibilities would diverge, or branching accumulates (baseline line 63; guide:rest-api line 38).

## Language Variance

The decomposition (names, layers, edges) is derived from the design's responsibilities by `guideline:deriving-the-function-inventory`, the same in every language. Where a language's idioms force a different set of functions, the stack adapter documents the divergence; it never adds behaviour, weakens a guarantee or changes a contract (baseline line 84). Each stack adapter maps the layers to its module layout.

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline §1, line 49
- baseline §3, lines 67-84
- baseline §2, line 63
- guide:rest-api, lines 37-38
- guide:events-messaging, line 31
- ruling:2026-11-14 (the top layer's functions are use-case functions)
- `decision:2026-12-04-generic-operations-and-one-function-per-business-rule` (an atomic function is one generic, reusable operation; the use-case function supplies the specifics; generic field validators and calculations; one function per business rule; the generic-unit rule)
- `decision:2026-12-04-every-function-has-one-responsibility-to-test` (also: batch-get leaves fetching more to the caller; failures and re-attempts)
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (single responsibility for every function type; \"use-case functions\", never \"business functions\")
- `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`
- `decision:2026-12-04-provider-adapter-and-the-ready-standards-items` (only the hosting package is kept at the entry)
