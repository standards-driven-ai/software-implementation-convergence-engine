---
guideline_uuid: 4e594a2e-24ac-4006-b26a-572d4dbf2167
guideline_slug: dependencies-and-supply-chain
title: "Dependencies, supply-chain safety and upkeep"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Dependencies, supply-chain safety and upkeep

How this engine adds, pins and updates dependencies, and how it keeps code and dependencies current without a new design.

## Adding a Dependency

- Before adding one: check the exact name (typosquats), its maintenance and download history, and whether a few lines of our own code would do. Fewer dependencies is a security property (line 136). These trade-off criteria decide whether a library is used; no list of approved libraries is kept (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).
- A dependency the design does not name, added to realize it, is recorded as an Assumption in the Change.
- Once added, a package used in several places is reached through one function of our own that states our intent, and is never replicated (`guideline:layered-functions` § Third-Party Packages).
- No shared contracts package for a single-writer responsibility; callers own thin typed helpers, and boundary validation is the safety net (baseline line 108).

## Pinning and Installing

- **Minimum release age: 14 days**, for packages, CI actions, container base images and tools run through one-off runners. Enforced in the package manager's configuration, not by memory (line 132; mechanics in each stack adapter § Supply Chain). The one exception is a security patch (§ Security Patches).
- Exact versions pinned and the lockfile committed; CI installs frozen (line 133).
- Install scripts denied by default; allow-list only packages that genuinely need to build, each with a comment saying why (line 134).
- Update bots use the same 14-day minimum age (line 135).
- CI actions are pinned to a full commit SHA, not a tag (line 137).
- Versions are chosen by semver among releases at least 14 days old, not by publish date (guide:frontend-stack line 44).
- Secrets live in the platform's secret store, never in the repository; separate values per environment (guide:hosting line 31).

## Upkeep

Upkeep is work whose basis is a standard in force, not a design (ruling 2026-11-24; `guideline:taking-in-a-design`):

- a vulnerable or outdated dependency updated within the rules above;
- code that drifted from its design or a standard brought back to it.

Upkeep changes nothing a user can do. Patch and minor updates go monthly, majors deliberately (guide:frontend-stack line 57). An update with no release at least 14 days old waits, unless it is a security patch (§ Security Patches).

## Security Patches

A security patch may skip the 14-day wait (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`), once it is confirmed genuine and not published from a hijacked account; without confirmation it waits like any other release. The exception covers that one package at that one version; the minimum age for everything else is unchanged. How it is confirmed, installed and recorded: `pattern:security-patch-exception`.

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline Supply-Chain Safety, lines 132-137
- baseline §6, line 108
- guide:frontend-stack, lines 44, 55-57
- guide:hosting, line 31
- ruling:2026-11-24 (upkeep is built on a standard in force)
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (a security patch may skip the 14-day wait once confirmed genuine)
- `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`
