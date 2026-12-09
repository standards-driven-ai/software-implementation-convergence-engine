---
registry_uuid: 4dbf6d9e-facf-4dd2-828c-30cc9a8cc338
registry_slug: guidelines
title: "Guideline Index"
record_schema_version: 1
standing: active
---

# Guideline Index

This engine's guidelines: one core module every stack applies, stack adapters selected per stack, and the standard for handing over what the engine produces. The shapes they apply are patterns (`registry:patterns`). They are in force through the Decisions behind them, which are ratified; a standards file is not ratified on its own. How they are organized and why: `decision:2026-11-27-first-standards-are-a-core-module-and-stack-adapters`. What the engine produces and takes in: `decision:2026-11-27-what-this-engine-produces-and-takes-in`. Open items: `backlog/`.

## Core module: `implementation-core`

Applies to every implementation, whatever the stack.

| Standard | Kind | Title |
| --- | --- | --- |
| `guideline:taking-in-a-design` | guideline | Taking in the design it builds against |
| `guideline:layered-functions` | guideline | Layered function architecture |
| `guideline:deriving-the-function-inventory` | guideline | Deriving the same function inventory and call graph |
| `guideline:naming-and-interfaces` | guideline | Naming and explicit interfaces in code |
| `guideline:validation-and-errors` | guideline | Validation and error handling in code |
| `guideline:data-state-and-precision` | guideline | Data, state, concurrency and numeric precision in code |
| `guideline:testing` | guideline | Testing as a design check |
| `guideline:dependencies-and-supply-chain` | guideline | Dependencies, supply-chain safety and upkeep |
| `guideline:migrations` | guideline | Writing and rehearsing migrations |
| `guideline:precedent-scope-and-vendors` | guideline | Precedent, scope deferral and vendor independence |
| `guideline:checks-and-automation` | guideline | This engine's checks and task automation |
| `guideline:core-rules` | guideline (rules R01–R20) | Core rules |

## Handing over

How this engine hands over what it implements; applies whatever the stack.

| Standard | Kind | Title |
| --- | --- | --- |
| `guideline:handing-over-results` | guideline | Handing over results |

## Stack adapters

A stack adapter carries one language's or one delivery form's mechanics: tooling, module layout, idioms, lint tripwires and mutation pragmas. It never changes the core's decomposition, guarantees or contracts. A provider adapter is different: code for one provider behind a port (`guideline:precedent-scope-and-vendors` § Vendors). Standards never use the bare word "adapter" (`decision:2026-12-04-provider-adapter-and-the-ready-standards-items`). These are this engine's stack adapters; the design side's adaptations are found with them (`decision:2026-12-04-provider-adapter-and-the-ready-standards-items`).

| Stack adapter | Applies when the design's stack includes | Title |
| --- | --- | --- |
| `guideline:stack-adapter-python` | Python | Python stack adapter |
| `guideline:stack-adapter-typescript` | TypeScript or JavaScript | TypeScript stack adapter |
| `guideline:stack-adapter-react` | React (with `guideline:stack-adapter-typescript`) | React stack adapter |
| `guideline:stack-adapter-content-site` | A static content site (with `guideline:stack-adapter-typescript` and `guideline:stack-adapter-react`) | Content site stack adapter |

## Stacks at first

Two stacks at first: a content site and an app. Choosing a stack is a design decision; this engine applies the stack adapters that match the stack the design names (`guideline:taking-in-a-design` § Selecting Packages).

| Stack | Stack adapters applied |
| --- | --- |
| Content site | `implementation-core`, `guideline:stack-adapter-typescript`, `guideline:stack-adapter-react`, `guideline:stack-adapter-content-site` |
| App | `implementation-core`, `guideline:stack-adapter-typescript`, `guideline:stack-adapter-react`; `guideline:stack-adapter-python` for any Python service the design names |

## Sources

Every standard cites the lines it derives from, in its `sources` list and inline, or the dated ruling it applies. Where the guidance is silent or contradictory, the standard says so and points to a backlog item that asks the maintainer, instead of inventing (`decision:2026-11-27-first-standards-are-a-core-module-and-stack-adapters`). The sources, read on 2026-11-27:

| Key | Source |
| --- | --- |
| `baseline` | The engineering guidance these standards were first harvested from: its language-agnostic baseline document. Cited by section and line |
| `guide:{name}` | One topic guide of that guidance (`testing-practices`, `data-modeling`, `rest-api`, `events-messaging`, `hosting`, `frontend-stack`, `content-site`, `client-testing`). Cited by line |
| `lang:{name}` | One language rules file of that guidance (`python`, `typescript`, `react`). Cited by line |
| `ruling:{date}` | A dated ruling recorded in the launch rulings digest |

The guidance and the digest are held outside this repository; line numbers are those of the copy read on 2026-11-27. The layer the guidance calls "business" is named "use-case" throughout, per the ruling of 2026-11-14 that renamed it.
