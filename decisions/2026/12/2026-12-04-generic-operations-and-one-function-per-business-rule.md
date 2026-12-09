---
decision_uuid: ff3916b7-e12f-4c46-9484-494746073bae
decision_slug: 2026-12-04-generic-operations-and-one-function-per-business-rule
title: "Effects, calculations and field validators are generic operations; business checks and decisions are one function per rule"
record_schema_version: 1
scope: repository
decided_on: 2026-12-04
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Effects, calculations and field validators are generic operations; business checks and decisions are one function per rule

## Challenge Statement

Every atomic function this engine writes is either one generic operation, with the specifics passed in, or one function per record, field or rule. `guideline:deriving-the-function-inventory` already made effect atomics generic (step 4), but step 3 still wrote one validator per field rule (`validate_email_presence`, `validate_email_format`, after lang:python line 83), and nothing said which checks stay named. The second comparison trial of design detail (2026-12-02) found that nothing states when a unit is generic, so two sessions would draw the line differently.

## Decision

Effects, calculations, transforms and field validators are generic operations with their specifics passed in, replacing one validator per field rule; business checks and decisions are one named function per rule. There are no getters or setters. When a unit is generic is a working rule, to be tested in the trials, and a case it does not settle is raised.

The standard, with the working rule and its test: `guideline:layered-functions` § The Layers; `guideline:deriving-the-function-inventory` steps 3 to 5 and its example.

## Rationale

An atomic function is one operation, and an operation is generic: getting an item from a table is one operation whatever the item and the table. One function per record type and table would be overly specific for an atomic function, and would multiply functions that differ only in their arguments. The atomic therefore exposes a generic request, and the use-case function names the item type and the table and wires in the validated parameters, so two reads are two calls to one function. A generic atomic that writes an item to a store is such an operation; a setter on an object is not, and there are no getters or setters. Field validators follow the same reasoning: presence, type, format and vocabulary checks are applied the same way to every field, so each is one function with the field's specifics passed in. What the guidance's per-field example forbids, one validator doing several checks, stays forbidden: each call still checks one rule.

Business checks and decisions are different. Their correctness can be stated only by citing a rule of the domain, so the rule is the concept and deserves a name and its own tests. Making them generic too, with a `check_equal`, would give the fewest functions but would wrap one operator, add no concept, and lose the rule's name from the code. A generic operation copied into a named function would be a second home for the same intent, so a named function calls the generic one instead, which keeps one place to test and to change it.

The trial supports the direction without settling it. Sessions with generic atomics converged on the inventory with fewer functions (nine against twelve, all at full agreement). The specifics moved into the use-case function and constants, where agreement was lower (0.47 against 0.89 on constants), and fetched records became untyped dictionaries; `decision:2026-12-04-provider-adapter-and-the-ready-standards-items` answers the records point by typing them. The evidence is three sessions on one use case, so the ruling rests on the reasoning above rather than on the runs, and the line between generic and named is a working rule that the trials test, in the same wording the design side uses.

**When to revisit:** when a trial compares generic and per-rule checks; when the generic-unit rule is ratified, amended or replaced; when scattered constants recur under generic atomics.

## Options Considered

### Generic effects, calculations and field validators; one function per business rule (chosen)

**Advantages**

- An atomic is one operation, reusable across records and fields: two reads are two calls to one function, not two functions.
- Fewer functions for the same behaviour, with full agreement on the inventory in the trial.
- Each business rule keeps a name and its own tests, so the domain's rules stay visible in the code.
- Writing to a store is a generic operation, never a setter.

**Disadvantages**

- Specifics move to the use-case function and constants, where the trial's agreement was lower.
- The line between generic and named is a working rule until the trials test it.

### One function per record and per field rule

Step 3's earlier form: `validate_email_presence`, `validate_email_format`, and one effect per record type and store.

**Advantages**

- Higher agreement on constants in the trial, since each specific lives in a named function.
- Each field rule is visible by name.

**Disadvantages**

- Overly specific for an atomic function: functions multiply that differ only in their arguments.
- More functions, and more tests, for the same behaviour.

### Generic everything, business checks included

**Advantages**

- The fewest functions.

**Disadvantages**

- A generic equality check wraps one operator and adds no concept.
- The business rule loses its name, so a reader needs the acceptance criteria to know what a call enforces.

## Consequences

- Step 3 of `guideline:deriving-the-function-inventory` and its example change; inventories hold fewer validators and the same number of business checks.
- **Open in the working rule**, for the trials: whether a check that a record named by another record exists, and a decision that a typed slug names a loaded item, are named functions or generic operations; whether a mapping from one domain value to a label is a generic lookup over a named table; and whether one field checked against a limit the criteria fix is generic, with the limit a named constant. Each is raised when met.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
