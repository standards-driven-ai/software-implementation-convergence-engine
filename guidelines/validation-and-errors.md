---
guideline_uuid: de8974e0-01bc-472a-94d2-0f9db22db691
guideline_slug: validation-and-errors
title: "Validation and error handling in code"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
---

# Validation and error handling in code

How code validates input and handles failure. The contract itself (status codes, the error envelope, which fields exist) comes from the design; this guideline governs how code realizes it.

## Validation

- **At the boundary only**: the entry shell, consumer or loader validates; interior code trusts validated values (line 120). Every ingress counts, including the URL (guide:testing-practices line 34).
- **Stored data is validated on read.** A read from a store is a loader, so each item read is parsed against its record type and schema version before anything uses it; a failure is a typed error, never coerced (line 120; guide:data-modeling line 16; `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 6).
- **Fixed order, stop at the first failure**: presence → type → format → domain → cross-field → business rules (line 121; guide:rest-api line 16).
- **Allow-lists over deny-lists** (line 122).
- **Reject, don't coerce.** Contradictory input is rejected, naming what was wrong; silent coercion needs a documented justification (line 123). Unknown fields, impossible dates and duplicate list entries are rejected (guide:testing-practices line 34).
- **The server resolves what it already knows**: routing, money, identity and legal fields come from its own records; caller-supplied values for them are ignored or rejected as the design states (line 124; guide:rest-api line 18).
- **Ingress reports, the domain decides**: a webhook receiver or poller reports what the external party said, in provider-neutral terms, with no domain identity logic or data access (guide:events-messaging line 11).

## Errors

- Atomics raise typed errors from one shared error vocabulary; composed units propagate; the entry shell or a declared translation unit translates (baseline line 82).
- **A store's or service's own failure is wrapped**, in the effect atomic that called it, in a typed error from that vocabulary, with the original kept as its cause for the logs; it never passes through unwrapped (baseline lines 82, 127; `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 2).
- **Fail closed** by default; fail-open requires a documented justification (line 125). Missing or unparseable credentials evaluate to the most restrictive outcome (guide:rest-api line 32).
- **Fail loud, never silent loss**: a raised error, an observable signal, or a reconciliation backstop. Reporting success while work was lost is the worst failure (line 126). A broad catch around a loop hides total loss (guide:testing-practices line 38). Poison messages go to a dead-letter queue with an alarm (guide:events-messaging line 30).
- **Internal details never reach clients**: no stack traces, exception text or upstream bodies; they go to logs (line 127; guide:rest-api line 24).
- **Authorization is gated in the entry shell or use-case function**, never stored in the data (guide:rest-api line 31).

## Every Rule Implies a Negative Test

Each validation rule and each authorization gate has a test feeding it bad input and asserting the rejection and its code (line 128; `guideline:core-rules` R09).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline §8, lines 120-128
- baseline §3, line 82
- guide:rest-api, lines 16-18, 24, 31-32
- guide:events-messaging, lines 11, 29-30
- guide:testing-practices, lines 34, 38
