---
backlog_item_uuid: 6a2b3091-3ad4-4106-9ff4-2ca76200ebbe
backlog_item_slug: sizing-work-for-parallel-builds
title: "Splitting a design's features into work that agents build in parallel, each in its own worktree"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "Building the first product with several agents at once, 2026-12-09"
trigger: "The next design this engine builds that takes a suite of related features at once, or the next build that runs more than one agent at a time"
concerns: [change-control, efficiency]
related_records:
  - {record_kind: guideline, record_uuid: 689b232b-41c7-403b-8384-e95bd5b0c664, record_title: "This engine's checks and task automation"}
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
  - {record_kind: backlog_item, record_uuid: f8f0c212-1d39-4867-910b-bd04ce5fed70, record_title: "Trials of model arrangements for implementing a design"}
---

# Splitting a design's features into work that agents build in parallel, each in its own worktree

## What

Software Design may take a suite of related features as a whole and hand over one design for all of them. This engine has no standard for splitting that design into smaller pieces of work that agents build at the same time. The only guidance is `guideline:checks-and-automation` § Parallel Agents: one worktree and branch per agent, shared harnesses built before fanning out, no whole-folder formatting, typecheck and suites after each merge. It does not say how big a piece is, how pieces are cut, what order they run in, or how they come back together. Category: gap.

## Why It Matters

- On the first product built with several agents at once, concurrent agents shared one git index (one working tree), and two sessions shared one scratch directory. That caused trouble in the build: with one index, one agent's staging and commits can take in another's changes, and a shared scratch directory lets one session read or delete another's files.
- Pieces cut too large lose the parallelism; pieces cut across a dependency wait on each other or conflict at merge; pieces cut without a contract between them drift apart in names and shapes the design fixed.

## Context to Resume

- **Defined target:** a `repeatable-procedure` pattern, backed by a Decision, that this engine runs after taking in a design (`guideline:taking-in-a-design`) and deriving its function inventory (`guideline:deriving-the-function-inventory`), and before any builder starts:
  1. **Cut along the design's own seams.** A piece is one service's, or one client's, units for one or more feature elements, cut so that every call it makes into another piece is to a unit whose signature the design already fixes. The layer DAG orders the pieces: shared libraries and atomic units a piece depends on are built first, or stubbed to the design's signature.
  2. **Size each piece** so one agent finishes it within one session's context without compaction: a stated ceiling on the units and test cases per piece, set from measured builds (see `backlog:trials-of-model-arrangements`), not guessed.
  3. **Isolate each piece.** Its own git worktree and branch, created from the integration branch; its own scratch directory; never another agent's index, working tree or scratch directory. No piece edits a shared record, a lockfile, or a file another piece owns; a change to shared code is its own piece, done first.
  4. **Bring the pieces together** on one integration branch, merged one at a time with typecheck and every suite run after each, in the DAG's order; the integration branch's head is the one head commit the `merge-proposal` result describes (`guideline:handing-over-results`).
  5. **Record the plan** (pieces, owners, order, and the seam each depends on) where the merge proposal can cite it, so a reviewer can see how the work was split.
- **The trigger:** the next design this engine builds that takes a suite of related features at once, or the next build that runs more than one agent at a time.
- **Known gap meanwhile:** a build that runs agents in parallel follows § Parallel Agents, gives every agent its own worktree and scratch directory (never a shared index), cuts pieces by service or client, and states in its merge proposal how it split the work.
- `backlog:trials-of-model-arrangements` measures which arrangement of models is cheapest; this item is about how the work is cut, and the trials supply the size ceiling.
- Whether one agent coordinating many builders also merges their pieces, or a separate session does, is open.

## Intended Shape

A procedure pattern and its Decision; § Parallel Agents in `guideline:checks-and-automation` then summarizes it and links to it.
