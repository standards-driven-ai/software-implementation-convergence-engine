---
pattern_uuid: 228efa0b-6f46-4ffd-b3a5-7e6b61b6ef26
pattern_slug: react-lint-tripwires
title: "React lint tripwires"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# React lint tripwires

## Applies To

The ESLint entries a React project this engine builds holds beyond the TypeScript ones (`pattern:typescript-import-boundary-rules`). Written by this engine when the design's stack includes React (`guideline:stack-adapter-react` § Lint Tripwires); read by ESLint, which the pre-commit gate and CI run. They keep the component layers' dependency order (`guideline:stack-adapter-react` § Component Layers), the drop-in contract (`pattern:drop-in-component`) and provider adapters' isolation (`pattern:provider-adapter`).

## Shape

| Entry | Holds | Rule it keeps |
| --- | --- | --- |
| `boundaries/dependencies` | One layer-imports map with `default: "disallow"`: page → feature → component → ui → design; a feature never imports another feature; a component imports only types from a data layer; with an import resolver for aliases, without which every cross-layer import passes silently | `guideline:core-rules` R03 |
| `no-restricted-syntax` | One entry forbidding `className` and `style` outside `ui/`, CSS custom properties allowed | Drop-in rule 3 |
| Raw colour literals | Forbidden outside `design/` | Drop-in rule 6 |
| `ui/` prop types | Omit `className` and `style` | Drop-in rule 3 |
| `no-restricted-imports` | Each vendor SDK importable only inside its provider adapter | `guideline:core-rules` R15 |
| `eslint-plugin-react-hooks` | Enabled | The rules of hooks |
| `eslint-plugin-jsx-a11y` | Enabled | Accessibility in markup |

Every entry has a test: lint virtual files and assert each rule fires on bad code and stays quiet on good code.

The eslint-plugin-boundaries settings are secondhand, not yet read at the tool's own docs: `TODO(verify)`.

## Example

The entries of a project with the features `checkout` and `orderHistory`, and an analytics provider adapter in `src/providers/analytics/`:

| Entry | Holds |
| --- | --- |
| `boundaries/dependencies` | `pages` → `features`; `features` → `components`, `ui`, `design`; `components` → `ui`, `design`; `ui` → `design`; `features/checkout` may not import `features/orderHistory` |
| `no-restricted-syntax` | `<OrderSummary className="mt-4" />` in `components/` fails; `style={{ "--bar-width": `${share}%` }}` in a visualization passes |
| Raw colour literals | `#0a7d3b` in `components/OrderSummary.tsx` fails; in `design/tokens.css` passes |
| `ui/` prop types | `ButtonProps` omits `className` and `style` |
| `no-restricted-imports` | The vendor's analytics SDK imported in `features/checkout` fails; in `providers/analytics/` passes |
| `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y` | Enabled for `src/**/*.tsx` |

## Conformance Question

> Does the project's ESLint configuration hold every entry in this pattern's table, each with a test that it fires on bad code and stays quiet on good code?
