---
decision_uuid: 85536eb0-7a73-4b58-a5e5-859ad73d4c67
decision_slug: 2026-12-06-implementations-result-is-a-merge-proposal
title: "Implementation's result is a reference to a merge proposal"
record_schema_version: 1
scope: repository
decided_on: 2026-12-06
concerns: [change-control]
revises:
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in", section: Decision}
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Implementation's result is a reference to a merge proposal

## Challenge Statement

This engine produces working, tested code (`decision:2026-11-27-what-this-engine-produces-and-takes-in`), but code is not something it hands to anyone: it lands in a repository, on a branch, behind a review. Nothing names what this engine passes on when its work is done, so `produced_result_kinds` in `engine.yaml` is empty and nothing can be routed from it. At least two parties need something from it. Operations may start once implementation completes, and may listen for signals such as integration progress or completion before acting (`backlog:signals-for-an-operations-engine`). The design side receives gap and fault reports that must say which implementation they concern (`backlog:gap-and-fault-reports-to-the-design-side`). Without a defined result, each session would report its work in its own shape, and a downstream party would have to search repositories to find what implements which design.

Hosts name the unit of proposed, reviewable code differently: a pull request on some hosts, a merge request on others, a change or a merge proposal on others still. A result kind named after one host's term would tie this engine's contract to that host.

## Decision

1. **This engine's result kind is `merge-proposal`:** a reference to one proposal to merge a branch of code into a base branch, wherever it is hosted. The code stays in its repository; the result points to it and states what it is.
2. **A `merge-proposal` result carries:**
   - **repository:** where the code lives, as a location that does not depend on the host's vendor (its clone address, and the workspace's reference to that repository where one exists);
   - **proposal:** the host's identifier for the proposal (its number or id) and its address;
   - **head:** the head branch and the head commit the result describes;
   - **base:** the base branch it would merge into, and the base commit it was checked against;
   - **implements:** the ratified technical design it builds against, pinned by version, and the use cases or responsibilities of that design it fulfils;
   - **checked against:** the versions of the kernel and of every standards package the work was checked against;
   - **checks:** each check run on the head commit, with its outcome;
   - **state:** draft, open, merged or closed, and the merge commit once merged.
3. **Consumers.** Operations reads it to know what will be, or has been, merged, and which checks passed, before acting. The design side reads it to tie a gap or fault report to the implementation it concerns. Whoever reviews and merges reads it as the summary of what the proposal implements and against which standards. A steward may route it like any other result.
4. **A result describes one head commit.** When new commits land, the result is updated to the new head, with its checks rerun; a result never describes code it was not checked on.
5. **Merging stays outside this engine.** The result is offered for review; merging is the reviewer's act, as it is today.

When ratified, `produced_result_kinds` in `engine.yaml` names `merge-proposal`, and the Produces list of `decision:2026-11-27-what-this-engine-produces-and-takes-in` points here.

## Rationale

What this engine finishes with is not a file or a message but a proposal: code on a branch, checked against a design and its standards, waiting to be merged. A result kind should describe what is actually handed over, so the natural result is a reference to that proposal, carrying enough for each consumer to act without opening the repository first. Code itself is the substance of the work, but a commit alone says nothing about which design it implements, which standards it was checked against, whether its checks passed, or whether it has been merged; every consumer would have to reconstruct that. A released artifact would carry more for operations, but releasing belongs to whoever runs releases, and not every piece of implementation work produces one. Producing no result at all would keep things simple, but operations would have to poll repositories, and the design side could not tie a gap report to the code it concerns.

The fields follow the consumers. Operations needs the repository, the proposal, the head and base, the state and the checks, so it can act on completion or listen for progress. The design side needs to know which design version and which use cases the code implements. A reviewer needs the same, plus the standards versions, to judge whether the proposal is complete. Pinning the head commit, and updating the result when it moves, keeps the result honest: it never claims checks for code they were not run on.

The name avoids any host's term. "Pull request" and "merge request" are each one host family's vocabulary, and "change request" would collide with the kernel's Change records and with the change requests of service-management practice. "Merge proposal" says what the thing is, a proposal to merge, in plain words any host's unit fits. The cost is that it is not the term most developers use every day, so the definition must say that a pull request or a merge request is one.

**When to revisit:** when a host's unit of proposed code does not fit the fields; when operations or the design side needs something the result does not carry; when this engine produces work that does not go through a merge proposal (for example a rehearsed migration's evidence alone).

## Options Considered

### A reference to a merge proposal (chosen)

The result names the hosted proposal and carries the repository, the proposal's identifier and address, head and base, the design and use cases it implements, the standards versions it was checked against, its checks and its state.

**Advantages**

- Describes what this engine actually hands over: proposed, checked code awaiting a merge.
- Each consumer acts from the result without searching repositories: operations knows what will merge and whether its checks passed; the design side can tie a report to the code; a reviewer sees what the proposal implements and against which standards.
- Ties code to its design and standards versions, which the code itself does not record.
- Host-neutral: any host's pull request, merge request or change fits it.
- Leaves merging where it is, outside this engine.

**Disadvantages**

- The result must be updated whenever the head commit moves, or it describes stale code.
- Depends on a host that exposes a proposal with an identifier and address; work done without one (a local repository with no host) needs another form.
- "Merge proposal" is not the everyday term on most hosts, so the definition has to map it.

### A reference to a commit

The result is the repository and a commit.

**Advantages**

- The simplest reference, the same on every host, and enough to find the code.

**Disadvantages**

- Says nothing about the design or standards versions, the checks, or whether the code has been merged; every consumer reconstructs it.
- Before the merge, the commit is not on the base branch, so a consumer cannot tell whether it is ever meant to be.

### A released artifact

The result is a built, versioned artifact (a package, an image, a deployable bundle).

**Advantages**

- What operations ultimately deploys, with a version.

**Disadvantages**

- Releasing and deploying belong to whoever runs them, not to this engine.
- Not every piece of implementation work produces an artifact, and the artifact exists only after a merge, so review has nothing to read.

### No result passed on

The code stays in its repository and nothing is handed over.

**Advantages**

- Nothing new to define or keep up to date.

**Disadvantages**

- Nothing can be routed from this engine; operations must poll repositories, and the design side cannot tie a gap report to the code it concerns.
- Each session reports its finished work in its own shape.

### Name the kind after a host's term (`pull-request` or `merge-request`)

**Advantages**

- The term developers already use on that host.

**Disadvantages**

- Ties a contract between engines to one host family's vocabulary; a different host would need a translation or a second kind.
- "Change request", the obvious neutral alternative, collides with the kernel's Change records and with service-management practice.

## Consequences

- `produced_result_kinds` gains `merge-proposal` once this Decision is ratified, so a steward can route this engine's results.
- The kind needs a definition (its fields and their types), homed with the other result kinds once they have a home, and the operations signal and the gap-report backlog items can then refer to it.
- **Open before ratification:** the name (`merge-proposal`), the field list, and whether a rehearsed migration or an upkeep change is a merge proposal like any other or a kind of its own.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
