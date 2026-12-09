---
pattern_uuid: 92d1a597-59d1-4132-8356-adbbd5ff8a88
pattern_slug: typescript-import-boundary-rules
title: "TypeScript import-boundary rules for ESLint"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# TypeScript import-boundary rules for ESLint

## Applies To

The ESLint flat-config entries that hold a TypeScript project's import boundaries. Written by this engine when the design's stack includes TypeScript or JavaScript (`guideline:stack-adapter-typescript` § Lint Tripwires); read by ESLint with eslint-plugin-boundaries and eslint-plugin-import-x, which the pre-commit gate and CI run. They keep the layer DAG and the public surfaces (`guideline:core-rules` R03, R05) over the folders of the TypeScript module layout (`guideline:stack-adapter-typescript` § Module Layout). A React project adds its component layers: `pattern:react-lint-tripwires`. Why these tools: `decision:2026-12-05-import-boundary-tools`.

## Shape

| Entry | Setting | Holds |
| --- | --- | --- |
| `boundaries/dependencies` | `default: "disallow"`, then one policy per allowed edge | Nothing imports upward; `handlers` import only `services/<feature>/index.ts` (`fileInternalPath`); a use-case function imports composed and atomic units; a composed unit imports composed and atomic units; across features, only composed units are reached; `utils` import only `domain` |
| Import resolver | The resolver for the project's path aliases (`@/…`), in the config's `settings` | Without it, imports through aliases pass silently |
| `import-x/no-cycle` | `error` | Cycles, which eslint-plugin-boundaries does not detect |

Each entry has a test: lint virtual files and assert it fires on a bad import and stays quiet on a good one.

Never in it:

- the deprecated `boundaries/entry-point` rule;
- a policy that restricts external or core modules by layer (`guideline:layered-functions` § Third-Party Packages).

The rule names and settings are secondhand, not yet read at the tools' own docs: `TODO(verify)`.

## Example

The entries of a project with one feature, `placeOrder`:

| Entry | Setting | Holds |
| --- | --- | --- |
| `boundaries/dependencies` | `default: "disallow"`; policies `handlers` → `services/placeOrder/index.ts`; `services` → `services`, `utils`, `domain`; `utils` → `domain` | `src/handlers/placeOrder.ts` may import `@/services/placeOrder`, never `@/services/placeOrder/storeOrder` |
| Import resolver | The TypeScript resolver reading `tsconfig.json` `paths` | `@/utils/getItem` resolves to `src/utils/getItem.ts` |
| `import-x/no-cycle` | `error` | `storeOrder.ts` and `formatOrderItem.ts` cannot import each other |

## Conformance Question

> Does the project's ESLint configuration hold `boundaries/dependencies` with `default: "disallow"` and one policy per allowed edge, an import resolver for its aliases, and `import-x/no-cycle`, each with a test, and no policy restricting external modules by layer?
