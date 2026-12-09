---
guideline_uuid: 00f23e8f-ed99-42c5-bfc1-edded005db64
guideline_slug: naming-and-interfaces
title: "Naming and explicit interfaces in code"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
---

# Naming and explicit interfaces in code

How this engine spells the names the design gives, names what the design leaves to it, and shapes every unit's inputs (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`).

## Naming

- **Self-description test**: a reader needs neither a person nor a glossary. A misleading name is renamed, not documented around (line 92).
- Verbose when it aids understanding (`customer_account_id`, not `ca_id`); verbosity that adds nothing is noise (line 93).
- Industry terms only when they genuinely fit; otherwise a precise internal term (line 94).
- Qualify only what the namespace does not already say; fields keep their entity qualifier (`order_id` stays `order_id`) (line 95).
- Don't bake a role or mechanism into a broader concept (`is_suspended`, not `is_admin_suspended`) (line 96).
- Declarative names state what is (`supported_formats`), not what should happen (`export_formats`) (line 97).
- Related fields go under a parent key (`address.street`), not prefixed siblings (line 98).
- Actor fields carry a typed suffix: `created_by_user_id`, never `created_by` (line 99).
- No vendor or transport identity in domain names (line 100; `guideline:precedent-scope-and-vendors`).
- Modules are named for the capability they provide, never a consumer; a module with one consumer belongs to that consumer (line 101).
- Events are facts in the past tense named for the domain (`OrderPlaced`), never commands disguised as events; one event type per meaning, never a `kind` field that changes its semantics (guide:events-messaging lines 23, 25).

- **Constants** live in the domain module, one home per kind of constant, with a tripwire test that fails when another file declares its own copy (`guideline:deriving-the-function-inventory` § Placing and Naming Units; guide:testing-practices line 29). A constant the design names keeps the design's name, spelled by the stack adapter's rule; any other is named declaratively for what it is (line 97; `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 5).

## Function Names

- A function the design gives a language-neutral id is named by spelling that id under the stack's names pattern (`pattern:python-names`, `pattern:typescript-names`); a data field or result keeps the name the design gives it. The rules below govern the names the design leaves to this engine.
- A function that performs an action starts with a verb (`resolve_app_version`, `register_user`; lang:python lines 59-76). Starting with a verb is usual, not a rule in itself (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).
- A function that only gives access to some information may be named with a noun for that information (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).
- No getters or setters, ever: they are a code smell (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).

## Explicit Interfaces

- Inputs are explicit, individually named and typed, with required and optional visible at the signature (line 88).
- An opaque aggregate standing in for a known field set is the anti-pattern; fields that travel together and recur become a named, typed structure (line 88).
- An aggregate is legitimate only for a genuinely open or uniform input, and the interface says so (line 88).
- This applies at every layer and to every external contract: requests, responses, template variables, message payloads, component props (line 88). No catch-all `data` or `params` objects for known fields (guide:rest-api line 9).
- Event payloads are explicit and typed and carry a schema version, an event id, an occurrence time and a snapshot of the values the event fixes (guide:events-messaging line 24).

- **Fetched records are typed.** Each record shape the design defines is one named, typed structure in the domain module (each stack adapter § Module Layout). A generic effect atomic returns the stored item as it is, an open input its interface declares as such; a generic parsing atomic validates it against its record type (`guideline:validation-and-errors` § Validation) and returns the typed record before anything else uses it (line 88; `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 4).

Language mechanics (option objects, typed structures) are in each stack adapter § Language Idioms.

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline §4, line 88
- baseline §5, lines 92-101
- guide:events-messaging, lines 23-25
- guide:rest-api, line 9
- lang:python, lines 59-76
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (function names)
