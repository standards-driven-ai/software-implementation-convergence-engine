---
pattern_uuid: 7dd882ba-de94-4d7b-8e7c-007067d21266
pattern_slug: pnpm-workspace-supply-chain-settings
title: "Supply-chain settings in pnpm-workspace.yaml"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Supply-chain settings in pnpm-workspace.yaml

## Applies To

The supply-chain settings in `pnpm-workspace.yaml`, which every TypeScript or JavaScript project this engine builds holds. Written by this engine (`guideline:stack-adapter-typescript` § Supply Chain); read by pnpm on every install. They enforce in configuration, not by memory, the minimum release age, exact versions and the install-script allow-list (`guideline:dependencies-and-supply-chain` § Pinning and Installing; `guideline:core-rules` R11–R13).

## Shape

| Field | Value | Holds |
| --- | --- | --- |
| `minimumReleaseAge` | `20160` | 14 days, in minutes: no version published more recently is installed |
| `savePrefix` | `""` | An added dependency is saved at its exact version, with no range |
| `allowBuilds` | One entry per package whose install script is allowed (`true`) or denied (`false`), each with a comment saying why | Install scripts run only for the packages allowed here |

All three are always present. Never in it: a release age below 14 days, a range prefix, a package allowed to build without a reason. A security patch confirmed genuine is installed by `pattern:security-patch-exception`, never by lowering `minimumReleaseAge`.

The field names are secondhand, not yet read at pnpm's own docs: `TODO(verify)`.

## Example

```yaml
minimumReleaseAge: 20160 # 14 days, in minutes
savePrefix: ""
allowBuilds:
  esbuild: true # builds its platform binary at install
  core-js: false # its install script only prints a message
```

## Conformance Question

> Does the project's `pnpm-workspace.yaml` set `minimumReleaseAge: 20160` and `savePrefix: ""`, and list in `allowBuilds` every package whose install script runs, each with a comment saying why?
