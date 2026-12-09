---
decision_uuid: 6f198d4c-7c80-4428-87b7-87f22f19e5fb
decision_slug: 2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations
title: "The merge proposal's name and fields are settled; upkeep is a merge proposal; rehearsing a migration belongs to a software-operations engine"
record_schema_version: 1
scope: repository
decided_on: 2026-12-09
concerns: [change-control]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T12:01:10Z"}
revises:
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal", section: Consequences}
related_records:
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
---

# The merge proposal's name and fields are settled; upkeep is a merge proposal; rehearsing a migration belongs to a software-operations engine

## Challenge Statement

`decision:2026-12-06-implementations-result-is-a-merge-proposal` was ratified on 2026-12-08, but its § Consequences, now sealed, still lists three points as open before ratification: the name `merge-proposal`, the field list, and whether a rehearsed migration or an upkeep change is a merge proposal like any other or a result kind of its own. A session reading it cannot tell whether ratification settled them. Meanwhile `guideline:handing-over-results` had a session ask the maintainer which form to use each time it handed over a migration or an upkeep change, and a backlog item held the question.

Migrations raise a second question. `decision:2026-11-27-what-this-engine-produces-and-takes-in` lists rehearsed migration code with its evidence among what this engine produces, and `guideline:migrations` has this engine both write the migration and rehearse it on a copy of the data, recording duration, record counts and the result of each verification. Writing code and running it against data are different kinds of work: one ends in a proposal to merge, the other in evidence of how the migration behaves on data.

## Decision

1. **The name and the field list are settled.** Ratifying `decision:2026-12-06-implementations-result-is-a-merge-proposal` settled the name `merge-proposal` and the fields in its § Decision item 2, as `pattern:merge-proposal-result` shapes them; its § Consequences no longer holds them open.
2. **An upkeep change is handed over as a merge proposal**, like code implemented against a design.
3. **Writing a migration stays here; rehearsing it does not.** This engine writes the migration code and its tests and hands them over as a merge proposal. Rehearsing the migration, running it against rehearsal data and producing its evidence, belongs to a software-operations engine.
4. **No result kind of its own** is added for either; `produced_result_kinds` stays `[merge-proposal]`.
5. **Interim, this session's reading of the ruling rather than the maintainer's words:** until a software-operations engine exists, this engine rehearses as `guideline:migrations` states and hands the evidence over with the migration's merge proposal (§ What This Engine Does, item 3 there).

The standard: `guideline:handing-over-results` § The Result, item 1. What moves to a software-operations engine, and when: `backlog:rehearsing-migrations-moves-to-operations`.

## Rationale

Each point is settled by asking what this engine actually ends with. An upkeep change ends the same way as code built against a design: commits on a branch, checked, waiting to be merged. Its consumers want the same facts (what will merge, which checks passed, which standards it was checked against), so a kind of its own would repeat the merge proposal under another name.

A migration is two pieces of work. Writing its code is implementation and ends in a merge proposal like any other code. Rehearsing it is running that code against data and measuring what happens, which is operating a system, not building one; it sits with the party that also runs the migration in production behind its gate, so the evidence and the production run come from the same hands and the same kind of environment. Splitting the two removes the case the merge-proposal Decision's "When to revisit" named, a rehearsed migration's evidence handed over alone, because that evidence is no longer this engine's result.

The name and fields need saying again only because the record that defined them is sealed: its text cannot change, so a later record states that ratification settled them (`decision:2026-11-26-later-records-relate-to-earlier-ones`).

The interim keeps today's practice until the engine that should own rehearsal exists, so no migration goes unrehearsed in the meantime.

**When to revisit:** when a software-operations engine exists (`backlog:rehearsing-migrations-moves-to-operations`); when an upkeep change or a migration's code needs something the merge-proposal fields do not carry.

## Options Considered

### Upkeep and migration code as merge proposals; rehearsal moves to a software-operations engine (chosen)

**Advantages**

- One result kind for everything this engine hands over, so a steward routes all of it the same way and each consumer reads one shape.
- Rehearsal sits with the party that runs the production migration, so its evidence describes the same kind of run.
- This engine's result stays what it actually ends with: proposed, checked code.

**Disadvantages**

- Until a software-operations engine exists, rehearsal stays here under an interim, and a later change must move it.
- Migration evidence has no field in the merge proposal; in the interim it travels beside it.

### A result kind of its own for a rehearsed migration, and another for an upkeep change

**Advantages**

- Each kind could carry exactly what its consumer needs, such as a rehearsal's evidence.

**Disadvantages**

- An upkeep change would repeat the merge proposal's fields under another name.
- Keeps rehearsal, which is operating work, in an implementation engine's results.

### Rehearsal stays here, with its evidence linked from the merge proposal

**Advantages**

- Nothing moves; the current guideline stands.

**Disadvantages**

- Keeps operating work in the implementation engine permanently, so the party that runs the production migration relies on evidence it did not produce.

## Consequences

- `guideline:handing-over-results` § The Result item 1 states the ruling and the interim; a session no longer asks which form to use.
- The backlog item that held the question is resolved and deleted.
- `backlog:rehearsing-migrations-moves-to-operations` holds the move: once a software-operations engine exists, the rehearsal steps and the evidence shape in `guideline:migrations` move there, and the Produces list of `decision:2026-11-27-what-this-engine-produces-and-takes-in` ("rehearsed migration code with its evidence") is changed by a later record.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
