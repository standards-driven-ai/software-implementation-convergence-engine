---
registry_uuid: d6c92a2f-70e3-4a4a-bd67-3f508f687194
registry_slug: decisions
title: "Decision Registry"
record_schema_version: 1
standing: active
---

# Decision Registry

This engine's Decisions: rulings on how its discipline is practised. What every engine shares is ruled in the kernel. Create one with `task record -- new decision --slug … --title …`; it is listed here automatically.

| Decision | Title |
| --- | --- |
| `decision:2026-11-27-what-this-engine-produces-and-takes-in` | What this engine produces and takes in |
| `decision:2026-11-27-first-standards-are-a-core-module-and-stack-adapters` | The first standards are a core module and stack adapters, each traced to its source |
| `decision:2026-12-04-every-function-has-one-responsibility-to-test` | Every function has one responsibility to test, and a use-case function only arranges |
| `decision:2026-12-04-generic-operations-and-one-function-per-business-rule` | Effects, calculations and field validators are generic operations; business checks and decisions are one function per rule |
| `decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter` | Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule |
| `decision:2026-12-04-a-closed-inventory-and-stop-and-raise` | A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects |
| `decision:2026-12-04-test-names-derive-from-case-ids` | Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard |
| `decision:2026-12-04-provider-adapter-and-the-ready-standards-items` | Provider adapter and stack adapter, and seven ready standards items |
| `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function` | A third-party package used in several places is wrapped in one function of our own that states our intent |
| `decision:2026-12-05-import-boundary-tools` | Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript |
| `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` | Testing, supply chain, tooling, naming and selectable libraries in the first standards |
| `decision:2026-12-06-implementations-result-is-a-merge-proposal` | Implementation's result is a reference to a merge proposal |
| `decision:2026-12-09-upkeep-is-a-merge-proposal-and-rehearsal-belongs-to-operations` | The merge-proposal questions left open before ratification are settled |
| `decision:2026-12-09-stack-adapter-rules-ratified-as-written` | The stack-adapter rules awaiting ratification are ratified as written |
| `decision:2026-12-09-implements-names-the-design-by-uuid-and-standards-by-uuid-slug-and-version` | A merge proposal names its design by UUID and its standards by UUID, slug and version |
| `decision:2026-12-09-shapes-in-the-implementation-standards-are-patterns` | The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails |
