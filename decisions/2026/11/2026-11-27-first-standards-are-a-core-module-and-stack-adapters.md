---
decision_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a
decision_slug: 2026-11-27-first-standards-are-a-core-module-and-stack-adapters
title: "The first standards are a core module and stack adapters, each traced to its source"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# The first standards are a core module and stack adapters, each traced to its source

## Challenge Statement

The engine needs first standards that let a fleet of agents given the same design produce the same function inventory and call graph. Software standards are harvested from an existing body of engineering guidance and from past build sessions. That guidance mixes language-agnostic practice with Python, TypeScript and React mechanics, and two stacks are needed at first: a content site and an app. The pinned kernel defines no guideline or rule record kind, so the standards also need a format that can become declared kinds later without renaming.

## Decision

This engine's first standards are one core module, `implementation-core` (eleven guidelines and twenty rules), that every implementation applies, and stack adapters (`python`, `typescript`, `react`, `content-site`) that carry one language's or delivery form's mechanics without changing the core. Every standard cites its sources, and a gap in the guidance is raised rather than invented. The files take a provisional format until the kernel accepts engine-declared kinds. Choosing a stack stays the design's. Standards are not ratified file by file: each is in force through the Decision that backs it.

The organization, the citation rule and how standards come into force: `registry:guidelines` (opening, § Stack adapters, § Sources). Once the kernel declared the guideline and pattern kinds, the provisional format gave way to them: each standard is a guideline under `guidelines/`, and a shape it applies is a pattern under `patterns/`. Selecting stack adapters: `guideline:taking-in-a-design` § Selecting Stack Adapters.

## Rationale

Standards are meant to be selected and composed: a group picks the modules that fit its discipline and stack, so a stack is a selection rather than a fork (kernel `decision:2026-11-25-standards-packages-are-selected-and-composed`). Splitting a core from stack adapters follows the guidance's own split between its language-agnostic baseline and its per-language rules, so each standard keeps one home. One document per stack would be easier to read once, but it copies the core into every stack, and copies drift. Waiting for the kernel's declared kinds would avoid a provisional format, but developing standards is the bulk of the work before launch, and putting it behind kernel work would delay everything that depends on it.

Tracing every line to its source keeps the standards reviewable and makes drift visible when either side changes. A silent or contradictory source becomes a question for the maintainer instead of an invention, which matters because an invented standard is applied by every session alike. A provisional header with minted UUIDs avoids a second rename once kinds can be declared. Ratification belongs to Decisions, not to files: a per-file standing would be a second status beside the Decision that actually governs the standard, and the two could disagree.

**When to revisit:** the kernel accepts engine-declared kinds; a shared standards package for layered functions or testing practice exists that several engines select (`backlog:shared-layered-function-standard`); a third stack is needed.

## Options Considered

### Core module plus stack adapters, traced, provisional format (chosen)

A language-agnostic core and one stack adapter per language or delivery form, every line traced to its source, in a provisional header that can become a declared kind.

**Advantages**

- A stack is a selection of stack adapters; nothing is copied per stack, so there is no copy to drift.
- Matches how standards are meant to be used: selected and composed per project, with one home per standard.
- Every line is reviewable against its source, and a gap in the source becomes a question instead of an invention.
- Work on the standards starts now, without waiting for kernel work.

**Disadvantages**

- The kernel's lint does not yet check the shape of these files, so drift in their format is caught only by review.
- The format may need adjusting when kinds are declared.

### One document per stack

Each stack (content site, app) gets one self-contained document holding everything a session needs for it.

**Advantages**

- One file to read per stack.

**Disadvantages**

- Copies the language-agnostic core into every stack, so the copies drift and sessions on different stacks follow different versions of a shared rule.
- A third stack means a third copy, and a change to the core means editing every copy.

### Wait for the kernel's declared kinds before drafting

Write no standards until the kernel can govern engine-declared kinds.

**Advantages**

- No provisional format, so nothing to migrate later.

**Disadvantages**

- Puts the bulk of the pre-launch work behind kernel work, the longest pole.
- Leaves sessions with no standards to converge on in the meantime.

## Consequences

- `registry:guidelines` indexes every standard, the stack adapters, the two stacks and the source keys; `registry:patterns` indexes the patterns.
- Whether a standard is in force follows its backing Decision; nothing in a standard's own header says so.
- A convergence trial (`guideline:checks-and-automation`) is the evidence for ratifying changes to the core.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
