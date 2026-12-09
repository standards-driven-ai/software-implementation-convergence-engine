---
decision_uuid: 35008fa8-0ba2-4748-9298-793bbd4204f6
decision_slug: 2026-12-04-every-function-has-one-responsibility-to-test
title: "Every function has one responsibility to test, and a use-case function only arranges"
record_schema_version: 1
scope: repository
decided_on: 2026-12-04
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Every function has one responsibility to test, and a use-case function only arranges

## Challenge Statement

Every use-case function written or changed decides which work it holds itself and which it hands to composed or atomic functions, and that choice decides how each function is tested. Step 6 of `guideline:deriving-the-function-inventory` settled it with a rule derived from the guidance (baseline line 74 and the intent-divergence test, line 61), not a ruling: a composed function was created only when two or more use-case functions needed the identical sequence for the same reason, and a sequence one use-case function used stayed in it. Under that rule a use-case function holds work of its own whenever no other use case shares it, and whether to extract a function depends on what other use cases happen to contain. Nor did any standard say how a failure passes up the layers, or when an operation is attempted again.

## Decision

Single responsibility is the highest-priority reason for separating concerns: every function has one responsibility to test. A use-case function only arranges the functions that support its use case; any work it would do itself is a responsibility that moves into a composed or atomic function. Many composed functions are preferred to a few that only extract shared code. A use-case function declares the failure and re-attempt behaviour it wants and is the only layer holding managers; units below communicate only through returns and raised errors. Function size is an indication, never a rule.

The standard, with the validation and batch-get examples, failures and re-attempts, and the ledgers as roles: `guideline:layered-functions` § The Layers and § Managers, Errors and Serialization; `guideline:deriving-the-function-inventory` steps 2 and 6; `guideline:testing` § Coverage Follows the Layers; `guideline:core-rules` R04.

## Rationale

Single responsibility holds for every kind of function: an atomic function does one thing, a composed function arranges other functions into a reusable capability, and a use-case function expresses one case meaningful to a user and reads in the direction of natural language. A use-case function that only arranges is tested for one thing, that it calls the right behaviour at the right time; one that also does work must have every such responsibility tested there too, which makes its testing needlessly complex. A use-case function that only arranges also reads as its use case, which the derivation procedure already asked of it (step 2).

The earlier rule, extracting a composed function only when a second use-case function needs the same sequence, has the appeal of fewer functions, but it under-splits. Under-split functions strain testing, let tests miss behaviour, and leave more room for bugs. The rule also makes every new or changed use-case function depend on a search of the others ("is this used elsewhere?"), and that search fails across parallel branches: each branch can introduce the same functionality without anyone noticing, since it was not shared when it was written. A rule that depends only on the responsibilities of the use case in hand needs no such search and gives two sessions the same inventory. The price is more functions and more names to choose, which the naming standards and the design's ids keep consistent across sessions.

The examples show the rule at two common places. Input validation is a responsibility of its own: the composed validation function owns the order and the stop at the first failure, and each atomic validator owns one rule, so a failing test points to one rule or to the arrangement, never to both. Batch-getting shows where a capability ends and a use case's policy begins. An earlier form of the example had the composed function continue with unprocessed items under exponential back-off. That assumed every caller wants every item, which is not so: a caller is often a client that wants one page and needs the cursor to ask for the next one later. Keeping the composed function to one request that reports what it got and what is left lets each caller choose.

Failures follow the same line. Atomic and composed functions that communicate only through returns and raised errors can be tested by their inputs and outputs alone, and the use-case function, which declares the behaviour it wants, is where a failure is handled and recorded. A transient failure can succeed on a second attempt, so a re-attempt under a configured policy serves the use case; a non-transient one will fail the same way again, so re-attempting it wastes calls and delays the error, which makes it a bug. Recording transactions and errors in two ledgers keeps both visible: an error can occur in a transaction that still succeeds, which a single success-or-failure record would hide.

**When to revisit:** when a convergence trial shows two sessions splitting the same use-case function differently under this rule; when a language's idioms make many small composed functions harmful (then recorded as a language divergence); when the standard for the managers and ledgers is written; when the shared layered-function standard is published and this rule moves into it (`backlog:shared-layered-function-standard`).

## Options Considered

### One responsibility per function; a use-case function only arranges (chosen)

Every function has one responsibility to test; a use-case function only arranges; any other work moves into a composed or atomic function, created for its responsibility whether or not it is shared today.

**Advantages**

- Each function's test checks one responsibility; a use-case function's test checks only the arrangement, so its tests stay simple.
- Whether to extract a function depends only on the use case in hand: no search of other use cases, and no dependence on what they happen to contain.
- Parallel branches cannot each hide the same work inside a use-case function, because the work is a named function from the start.
- A use-case function reads as its use case.

**Disadvantages**

- More functions, and more names to choose; the naming standards and the design's ids have to keep those names the same across sessions.

### A composed function only when two or more use-case functions need the same sequence

The earlier rule in step 6: a sequence one use-case function uses stays in it.

**Advantages**

- Fewer functions; a sequence is extracted only once a second use exists.

**Disadvantages**

- Use-case functions hold work of their own, so their tests must cover every such responsibility, which makes them needlessly complex.
- Under-splits, which strains testing, lets tests miss behaviour and leaves more room for bugs.
- Every new or changed use-case function needs an "is this used elsewhere?" search.
- Parallel branches can each add the same functionality unnoticed, since it was not shared when written.

### A batch-get composed function that continues with unprocessed items under back-off

The first form of the batch-get example: the composed function keeps requesting unprocessed items, with exponential back-off, until it has them all.

**Advantages**

- A caller that wants every item gets them from one call.

**Disadvantages**

- Assumes every caller wants every item; a client that wants one page and the cursor to the next is forced to wait for all of them.
- Fixes one policy for the rest in a capability that callers with different needs could share.

## Consequences

- `guideline:deriving-the-function-inventory` (steps 2 and 6, and its example), `guideline:layered-functions` § The Layers and `guideline:testing` § Coverage Follows the Layers state this rule. No earlier Decision held the replaced rule, so none is superseded; the first standards stay in force through `decision:2026-11-27-first-standards-are-a-core-module-and-stack-adapters`.
- Function inventories hold more composed functions. The convergence trial (`guideline:checks-and-automation`) checks that independent sessions split the same use case the same way.
- A batch-get or paging capability returns what it got and what is left; the caller chooses what to do with the rest.
- `guideline:layered-functions` § Managers, Errors and Serialization and R04 state the failure and re-attempt rules; the managers' and ledgers' own standard is still to come.
- The rule belongs to the layered-function standard and moves with it when that standard is shared (`backlog:shared-layered-function-standard`).

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
