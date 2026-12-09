---
guideline_uuid: 723d306e-f6a9-4c29-b477-17a1ee183253
guideline_slug: deriving-the-function-inventory
title: "Deriving the same function inventory and call graph"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
  - {record_kind: decision, record_uuid: 35008fa8-0ba2-4748-9298-793bbd4204f6, record_title: "Every function has one responsibility to test, and a use-case function only arranges"}
  - {record_kind: decision, record_uuid: ff3916b7-e12f-4c46-9484-494746073bae, record_title: "Effects, calculations and field validators are generic operations; business checks and decisions are one function per rule"}
---

# Deriving the same function inventory and call graph

The procedure every session follows, in order, so a fleet of agents given the same design produces the same function inventory (every unit's name, layer and signature) and the same call graph (its edges). The design fixes responsibilities, drawn from a registry of responsibility types with parameters, and language-neutral test cases; it gives each function a language-neutral id and names its data fields and results, and leaves spelling and parameter order to the stack adapter (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`). Where a design gives no id yet, the function's name is derived here. When a design carries its own expanded inventory, that inventory is taken as given, and which composed functions exist is settled there (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`). Steps 2 to 7 derive the units, and step 8 records whatever is left (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).

## The Procedure

1. **Take the design's responsibilities and test cases as given.** Every responsibility is fulfilled and every test case is built; none is dropped, merged or redefined. A test added to fix a bug is added to the design's test-case list.
2. **One use-case function per case meaningful to a user** (baseline line 75). It only arranges the functions that support its use case, mostly composed and sometimes atomic, and does no work of its own; read with its function and argument names, it reads as close to natural language as the language allows (`decision:2026-12-04-every-function-has-one-responsibility-to-test`).
3. **Validators: generic field checks, one named function per business rule** (`decision:2026-12-04-generic-operations-and-one-function-per-business-rule`). Presence, type, format and domain checks are generic pure atomics (`validate_presence`, `validate_format`), each applied to one field with its pattern or vocabulary and its failure passed in; the cross-field and business-rule steps are one named pure atomic per rule (`validate_price_currency_matches`). They are applied in the fixed order presence → type → format → domain → cross-field → business rules (`guideline:validation-and-errors`). Never one validator doing several checks: not `validate_user_data` (lang:python line 83).
4. **One effect atomic per generic operation on one class of interaction** (baseline line 73; `decision:2026-12-04-generic-operations-and-one-function-per-business-rule`): getting an item from a table, writing an item to a table, calling a downstream service, publishing an event, or one specific thing done with the standard library. It takes the target (the table, the item type, the service) and the request as parameters. The use-case function supplies the specific table, item type and validated parameters; no effect atomic is written per record type or per table. An operation already provided by an existing atomic is reused, not rewritten (`guideline:precedent-scope-and-vendors` § Precedent).
5. **One generic pure atomic per calculation or transform** the design's behaviour needs (`subtract`), and **one named pure atomic per business decision** (`decide_is_affordable`) (baseline line 73; `decision:2026-12-04-generic-operations-and-one-function-per-business-rule`). A calculation built from several operations is a composed unit named for its result. A named function whose rule needs a generic operation calls that generic atomic rather than copying it, and is therefore a composed unit (step 6): a generic operation is never duplicated. When a unit is generic is a working rule; a case it does not settle is raised (step 8).
6. **One composed unit per responsibility fulfilled by arranging other units** (`decision:2026-12-04-every-function-has-one-responsibility-to-test`). Any work beyond arranging that the use-case function would otherwise do is a responsibility of its own, and moves into a composed unit, or an atomic one (steps 3 to 5). A composed unit is created for its responsibility whether or not another use-case function needs it today: many composed functions are preferred to a few that only extract shared code. An existing unit with the same responsibility is reused, not rewritten (`guideline:precedent-scope-and-vendors` § Precedent). A composed unit splits the work of responsibilities the design defines; one for work that no responsibility in the design covers is not produced by these rules, and is raised (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`). Under 10 lines is a common indication for TypeScript and Python, never a rule.
7. **One entry shell per entry point** (route, event subscription, command), or one router where the work is practically identical (baseline line 63).
8. **Report what the procedure leaves open**, as an Assumption in the Change, tagged as `guideline:taking-in-a-design` § Reporting What No Document Decided says. Anything that would add a function or change a result at a boundary is raised before it is written (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`).

## Placing and Naming Units

- **A third-party package used in several places is reached through one wrapper of our own**, an atomic (steps 4 and 5) or composed (step 6) unit named for our intent; a package used once is called directly (`guideline:layered-functions` § Third-Party Packages).
- **Vocabularies and constants are defined once**, in the domain module, and imported everywhere else (baseline line 51).
- **Group by responsibility, never by consumer**: `validation`, `parameter_handling`, `response_formats`, never `api_gateway_utils` or `shared_utils` (baseline line 168). Each library file has one responsibility.
- **Names follow `guideline:naming-and-interfaces`**, including § Function Names.
- **Module paths follow the stack adapter's layer mapping** (each `stack-adapter:*` § Module Layout).

## Converging Triggers

When several triggers lead to one outcome, name the case before writing it (baseline line 62; guide:events-messaging line 19):

| Case | When | Shape |
| --- | --- | --- |
| Shared orchestrator | The workflow itself is the shared intent | One use-case function; several entry shells call it |
| Shared library | Shared logic, different operational contexts | Composed or atomic units several use-case functions call |
| Distinct implementations | The resemblance is coincidental | Separate units, even if they look alike today |

## Reuse and Duplication

- Reuse while functionality must stay identical; split the moment it diverges (baseline line 64).
- Duplication is correct when the same change would not necessarily drive both copies (baseline line 61).
- Validation is never duplicated: once at the boundary, trusted inside (baseline line 65).

## Example (illustrative only)

A design defines the responsibility "register an account", with test cases for "email present" and "email well-formed", and storage of one user record. The procedure yields: `register_user` (use-case, named here), which only arranges: it calls `validate_registration_input`, then names the users table and the user item and passes them, built from the validated input, to `put_item`; `validate_registration_input` (composed: owns validating the registration input; it arranges the atomic validators in the fixed order, one call per rule, and stops at the first failure: `validate_presence` on the email field for "email present", then `validate_format` on the email field with the email pattern for "email well-formed", each with its failure passed in); `validate_presence`, `validate_format` (pure atomic validators, each checking one rule on the field it is given; generic, so reusable for any field); a cross-field or business rule, had the design one, would be one more named pure atomic in the same arrangement, such as `validate_password_confirmation_matches`; `put_item` (effect atomic: writes the item it is given to the table it is given, for example a DynamoDB table, as one store write; reusable by any case); one entry shell for the registration route. `validate_registration_input` exists because validating the input is a responsibility of its own, not because another case uses it today. `put_item` writes to a store; it is not a setter on an object. There are no getters or setters (`guideline:naming-and-interfaces` § Function Names; `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline §1, lines 49, 51
- baseline §2, lines 60-65
- baseline §3, lines 73-78, 84
- baseline Code Organization, line 168
- lang:python, lines 59-83
- guide:events-messaging, lines 17-19
- `decision:2026-12-04-generic-operations-and-one-function-per-business-rule` (an atomic function is one generic, reusable operation; the use-case function supplies the specifics; the generic-unit rule; a generic function is never duplicated)
- `decision:2026-12-04-every-function-has-one-responsibility-to-test`
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (there are no getters or setters)
- `decision:2026-12-04-a-closed-inventory-and-stop-and-raise`; `decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (the design fixes responsibilities and test cases; single responsibility for every function type; function names)
