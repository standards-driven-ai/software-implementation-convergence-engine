---
guideline_uuid: ca77668a-075e-4c5f-871c-4921c13b7e4a
guideline_slug: data-state-and-precision
title: "Data, state, concurrency and numeric precision in code"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
---

# Data, state, concurrency and numeric precision in code

The data model's shape (entities, fields, what is derived and what is stored) is the design's. This guideline governs how code keeps the model's guarantees.

## State and Concurrency

- **Race-free by construction**: atomic conditional writes or transactional locks, never read-check-write or timing assumptions. An unlikely race is still a defect (guide:data-modeling line 12).
- **Duplicate-safe consumption**: every consumer is idempotent through a durable marker keyed by event id; redelivery produces side effects exactly once, and out-of-order arrival is assumed (line 13; guide:events-messaging line 29).
- **Idempotent retries and concurrency control** where the design asks for them: an `Idempotency-Key` whose outcome is stored durably and replayed; `ETag` / `If-Match` on shared resources (guide:rest-api lines 19-20).
- **Snapshot at the boundary**: point-in-time records copy values at the event that fixes them, never read through to live entities (guide:data-modeling line 10).
- **Retain history**: soft delete, append-only logs, inactivation over removal; never a TTL on domain records (line 11).
- **Absence is not zero**: missing data is absent or null, never a sentinel (line 9). Clearing an optional field removes its key on save (guide:testing-practices line 37).
- **Presentation never persists**, and **records carry no authorization** (baseline lines 53-54).
- **Schema versions**: every persisted or generated file carries one; readers reject unknown versions loudly; caches regenerate on a bump (guide:data-modeling line 16).
- **Paginated or chunked data** is joined and deduplicated at boundaries; results never depend on the window (guide:testing-practices line 35).

## Concurrency and Performance

- **The design decides any concurrency that can be observed** (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`): concurrent groups and how they join (all complete, or fail fast, with a bound and a time limit), background work, ordering, and whether a caller waits or not, at once, for completion or for a callback; also failure precedence across several effects, the order of effects and the ceiling on the number of calls. Code carries those choices through its stack adapter's mechanism (each language's stack adapter § Signatures and Asynchrony).
- **This engine may add only concurrency, or other performance technique, that changes nothing observable**: the same results, the same failures under the design's precedence, the same number of calls and the same order of effects. Within those limits, and within the design's ceilings, the algorithm is this engine's.

## Numeric Precision

- Carry full precision internally; round only at a boundary. A rounded value is never an input to further arithmetic (guide:data-modeling line 20).
- Fixed working precision, quantized once at the output or storage boundary, with half-even rounding (line 21).
- **A zero amount carries no sign**: a negative zero is normalized to zero before it is stored, compared or serialized (`decision:2026-12-04-provider-adapter-and-the-ready-standards-items`, item 7).
- Never binary floating point for money or equality-sensitive figures; use the language's exact decimal type (line 22; each stack adapter § Language Idioms).
- Decimals cross JSON as strings at full precision; the client rounds for display (line 23; guide:rest-api line 26).
- Settlement rounds to the currency's minor unit and reconciles, residue posted, never dropped (line 24).
- Measured quantities may use floating point, with comparison tolerances defined once as named constants and boundaries tested explicitly (line 25).

## Time

Arithmetic in UTC, converted at the edge; dates validated by round-trip; leap years, DST nights and year boundaries tested where dates are touched (guide:testing-practices line 33). Clocks are injected (each stack adapter § Language Idioms).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- guide:data-modeling, lines 9-25
- guide:events-messaging, lines 29-31
- guide:rest-api, lines 19-20, 26
- guide:testing-practices, lines 33, 35-37
- baseline §1, lines 53-54
- `decision:2026-12-04-a-closed-inventory-and-stop-and-raise` (observable concurrency is the design's; this engine adds only concurrency that changes nothing observable)
- `decision:2026-12-04-provider-adapter-and-the-ready-standards-items` (a zero amount carries no sign)
