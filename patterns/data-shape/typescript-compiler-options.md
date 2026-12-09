---
pattern_uuid: c43ae2d4-3919-42c3-b3a7-fb491937f57f
pattern_slug: typescript-compiler-options
title: "TypeScript compiler options"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# TypeScript compiler options

## Applies To

The `compilerOptions` of a TypeScript project's `tsconfig.json`. Written by this engine when the design's stack includes TypeScript (`guideline:stack-adapter-typescript` § Compiler Settings); read by `tsc`, which the pre-commit gate runs with `--noEmit`, and by the editor and lint tools that load the same file.

## Shape

| Option | Value | Holds |
| --- | --- | --- |
| `strict` | `true` | Every strict check |
| `noUncheckedIndexedAccess` | `true` | An indexed read may be `undefined` |
| `exactOptionalPropertyTypes` | `true` | An optional property is absent or its type, never an explicit `undefined` unless declared |
| `noImplicitOverride` | `true` | An overriding member says `override` |
| `noFallthroughCasesInSwitch` | `true` | No `case` falls through |
| `verbatimModuleSyntax` | `true` | Type-only imports are written `import type` |
| `isolatedModules` | `true` | Each file compiles alone |
| `paths` | `"@/*": ["./src/*"]` | The path alias the module layout uses in place of deep relative climbs |

Never in it: any of these options set to `false` or left out; CommonJS output. The code is ES modules only.

## Example

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "paths": { "@/*": ["./src/*"] }
  }
}
```

## Conformance Question

> Does the project's `tsconfig.json` set every option in this pattern's table to the value it gives?
