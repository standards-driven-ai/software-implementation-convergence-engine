---
decision_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99
decision_slug: 2026-11-27-what-this-engine-produces-and-takes-in
title: "What this engine produces and takes in"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# What this engine produces and takes in

## Challenge Statement

This engine has a purpose but no stated boundary: nothing says what it accepts as a basis for work, what it hands back, or where its work stops. Engines state their own boundaries and never cite each other (kernel `decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards`), so this engine's side must be written here, in terms that name no other engine. Without it, a session could start coding from an unratified sketch, fill design gaps in code, or run a migration against production data.

## Decision

This engine takes in a ratified technical design (with, for a user interface, the visual design system and interaction guides designed for it), or, for upkeep only, a standard in force. It produces working, tested code that realizes the design, the design system built as something people can view, rehearsed migration code with its evidence, and upkeep changes under a cited standard. It authors no design and runs no migration against production data.

What it takes in and what it may not change: `guideline:taking-in-a-design` § Two Bases, Nothing Else and `guideline:core-rules` R01. The viewable design system: `guideline:stack-adapter-react` § The Design System, Built and Viewable. Migrations: `guideline:migrations` and R19. Upkeep: `guideline:dependencies-and-supply-chain` § Upkeep.

`produced_result_kinds` in `engine.yaml` stays empty until the first standards are ratified; the result kind for code is named then. A result kind for it, a reference to a merge proposal, is proposed in the draft `decision:2026-12-06-implementations-result-is-a-merge-proposal`.

## Rationale

Designing and implementing are different kinds of work with different results, ratifiers, checks and guardrails. Each engine holds a single responsibility, so the handoff between the two is a ratified design. An engine that took requests and designed as it went would be multi-phase, and would raise the new problem of deciding when a piece of work needs both phases; two sessions given one request would also design differently, so their code would diverge. A handoff also suits designs that are not implemented at once: a ratified design can wait, be staged, or be implemented in parts, and the boundary makes that easy to manage. The cost is that a small fix the design missed waits for the design's owner, which is accepted because the fix then lands in the design, where every later implementation sees it.

The design side provides each migration plan and this engine fulfils it. That lets a design be staged as pending a migration, and keeps every irreversible act behind a gate outside this engine, so all of this engine's work stays reversible. Running migrations in production here would save a handoff after rehearsal but would put the whole engine at the irreversible effect class for the sake of one step.

Upkeep needs no design because, given the cited standard, two sessions make the same change. The design system is designed on the design side and built here, as a viewable artifact, because building and presenting it is code.

**When to revisit:** this engine and the design's owner exchange more defect reports and clarifications than results; a case arises where this engine needs to choose a migration approach; rehearsed migrations often meet production conditions the plan did not state.

## Options Considered

### Ratified design or standard in force, no production runs (chosen)

This engine starts only from a ratified, pinned design or a standard in force, and never runs a migration in production.

**Advantages**

- A fleet of sessions starts from the same pinned input, so it can converge.
- Each engine keeps one responsibility; design and implementation keep their own checks and guardrails.
- A design can be staged, held or implemented in parts, because the handoff is a record.
- Every irreversible act stays behind a gate outside this engine, so all of its work is reversible.

**Disadvantages**

- A small fix the design missed waits for the design's owner.
- Every piece of new behaviour needs a ratified design first, even when the change is small.

### Accept requests directly, designing as needed

This engine takes a request and designs whatever it needs while implementing.

**Advantages**

- Fewer handoffs for small work.

**Disadvantages**

- Makes this engine multi-phase, and adds the problem of deciding when work needs both phases.
- Two sessions given one request would design differently, so their code would diverge.
- Mixes two kinds of work with different checks and guardrails in one engine.

### Run migrations in production

This engine rehearses a migration and then runs it against production data itself.

**Advantages**

- No handoff after rehearsal.

**Disadvantages**

- Puts this engine at the irreversible effect class for all its work, for the sake of one step.

## Consequences

- `guideline:taking-in-a-design` and `guideline:migrations` carry the working detail; `guideline:core-rules` R01 and R19 make it checkable.
- The `technical-design` definition, when written, is the contract this Decision points to; the intake checks may then move into it.
- `bounds` in `engine.yaml` is filled from this Decision once the kernel's manifest field exists.
- Two further results are open, their kinds not yet defined: a signal meant for an operations engine (`backlog:signals-for-an-operations-engine`), and a gap or fault report to the design side, which fixes the gap and updates its standards (`backlog:gap-and-fault-reports-to-the-design-side`).

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
