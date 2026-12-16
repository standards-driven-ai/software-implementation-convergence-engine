---
backlog_item_uuid: 6a2b3091-3ad4-4106-9ff4-2ca76200ebbe
backlog_item_slug: splitting-a-design-for-parallel-builds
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
  - {record_kind: pattern, record_uuid: cca0d1c2-e41a-43a7-bd48-3af3ad6f1f1d, record_title: "Taking in a ratified design"}
  - {record_kind: guideline, record_uuid: 689b232b-41c7-403b-8384-e95bd5b0c664, record_title: "This engine's checks and task automation"}
  - {record_kind: decision, record_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67, record_title: "Implementation's result is a reference to a merge proposal"}
  - {record_kind: backlog_item, record_uuid: 52c11c34-bed4-4fe2-87f3-6274f6f1d79e, record_title: "Independent-reader reproducibility and parallel-agent fan-out as procedures every engine shares"}
  - {record_kind: backlog_item, record_uuid: f8f0c212-1d39-4867-910b-bd04ce5fed70, record_title: "Trials of model arrangements for implementing a design"}
---

# Splitting a design's features into work that agents build in parallel, each in its own worktree

## What

Software Design may take a suite of related features as a whole and hand over one design for all of them (the maintainer's statement in steward request `01a27cc1-6a21-72aa-b14b-cdf3a0253245`, 2026-12-15). `pattern:design-intake` steps 7 and 8 break the change down into an implementation plan and distribute the work "in sequence or in parallel", citing `guideline:checks-and-automation` § Parallel Agents (one worktree and branch per agent, shared harnesses built before fanning out, no whole-folder formatting, typecheck and suites after each merge). Neither says how big a piece is, how pieces are cut, what order they run in, or how they come back together. Category: gap.

## Why It Matters

- When concurrent agents share one git index (one working tree), one agent's staging and commits can take in another's changes; when sessions share one scratch directory, one can read or delete another's files.
- Pieces cut too large lose the parallelism; pieces cut across a dependency wait on each other or conflict at merge; pieces cut without a contract between them drift apart in names and shapes the design fixed.

## Context to Resume

- **Defined target:** steps 7 and 8 of `pattern:design-intake` filled in, backed by a Decision, after the function inventory is derived (`guideline:deriving-the-function-inventory`) and before any builder starts. Steps 1 and 2 below (how to cut and size) are guideline content; steps 3 to 5 are a `repeatable-procedure` pattern (§ Intended Shape):
  1. **Cut along the design's own seams.** A piece is one service's, or one client's, units for one or more feature elements, cut so that every call it makes into another piece is to a unit whose signature the design already fixes. The layer DAG orders the pieces: shared libraries and atomic units a piece depends on are built first, or stubbed to the design's signature.
  2. **Size each piece** so one agent finishes it within one session's context without compaction: a stated ceiling on the units and test cases per piece, set from measured builds, not guessed; no build has measured it yet, and the model-arrangement trials (`backlog:trials-of-model-arrangements`) are related work that could record it.
  3. **Isolate each piece.** Beyond § Parallel Agents (one worktree and branch per agent, no edits to shared records): the worktree is created from the integration branch; each piece has its own scratch directory, and never another agent's index, working tree or scratch directory; no piece edits a lockfile or a file another piece owns; a change to shared code is its own piece, done first.
  4. **Bring the pieces together** on one integration branch, in the DAG's order, with the checks § Parallel Agents requires after each merge; the integration branch's head is the one head commit the `merge-proposal` result describes (the `merge-proposal` module's `definition.md` § The Result).
  5. **Record the plan** (pieces, owners, order, and the seam each depends on) where the merge proposal can cite it, so a reviewer can see how the work was split.
- **The trigger:** the next design this engine builds that takes a suite of related features at once, or the next build that runs more than one agent at a time.
- **Known gap meanwhile:** § Parallel Agents already requires one worktree and branch per agent, but nothing checks it before fanning out, and it says nothing of scratch directories, piece size, cutting or order; each build cuts and sizes its work its own way, and a reviewer cannot see how the work was split.
- **Ruled by the maintainer (2026-12-15), in steward request `01a27cc1-6a21-72aa-b14b-cdf3a0253245`:** agents may merge pieces into an integration branch, as step 4 has them do. The rule that agents never merge (the kernel's `guideline:repository-routing` § When and Where to Push) applies to the default branch: the maintainer directs those merges for now, and a configurable auto-merge is the steward engine's to build, in its own backlog.
- **That scope belongs in the kernel's guideline**, which every engine reads, so the qualifier is the kernel's change to make. It is routed there as a Decision, proposed in the kernel's pull request 16, "Kernel follow-ups: battery run rules, template guidance in engine-migrate, grant capability check, backlog", https://github.com/standards-driven-ai/convergence-engine-kernel/pull/16, an open draft when read on 2026-12-15; this engine's Decision for this item cites it once it merges.
- `backlog:trials-of-model-arrangements` measures which arrangement of models is cheapest; this item is about how the work is cut.
- `backlog:procedures-every-engine-runs` moves § Parallel Agents fan-out to a procedure shared by every engine. The split: isolation and merge mechanics (steps 3 and 4) go to that shared procedure once it exists, and this engine keeps cutting, sizing and recording the plan (steps 1, 2 and 5).
- Whether one agent coordinating many builders also merges their pieces, or a separate session does, is open.

## Intended Shape

A Decision; a `repeatable-procedure` pattern holding the fixed steps (isolate and integrate in order, citing the shared procedure once it exists; record the plan); § Parallel Agents in `guideline:checks-and-automation` holding how to cut and size the pieces, citing the pattern; and `pattern:design-intake` step 8 linking to it (the split between guideline and pattern per the kernel's `guideline:writing-records` § Guidelines and Patterns).
