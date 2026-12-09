---
guideline_uuid: e59d9fd2-a46d-40af-8859-7e20db691eb0
guideline_slug: stack-adapter-typescript
title: "TypeScript stack adapter"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
  - {record_kind: decision, record_uuid: 3af050eb-caa6-401a-9fce-8bd65d836932, record_title: "The stack adapters' parameter-order, asynchrony, concurrent-group, constant and test-name rules are ratified as written"}
---

# TypeScript stack adapter

Applies `implementation-core` to TypeScript and JavaScript. Selected when the design's stack includes either. React specifics: `guideline:stack-adapter-react`.

## Tooling

| Concern | Tool | Source |
| --- | --- | --- |
| Packages | pnpm; `pnpm install --frozen-lockfile` in CI; exact versions; never `@latest` in scripts | line 22 |
| Types | tsc, strict, `--noEmit` | line 23 |
| Lint | ESLint flat config with type-checked `typescript-eslint` rules | line 24 |
| Format | Prettier | line 25 |
| Tests | Vitest with v8 coverage | line 26 |
| Mutation | Stryker with the Vitest runner | line 27 |
| Boundary validation | zod, parsing external data once at the boundary | line 28 |

Check version compatibility at project start; later findings win (guide:frontend-stack lines 37-44).

## Supply Chain

`pnpm-workspace.yaml` in every project: `minimumReleaseAge: 20160` (14 days in minutes), `savePrefix: ""`, and `allowBuilds` listing each package allowed or denied install scripts with the reason (secondhand, not yet read at the tool's own docs: `TODO(verify)`). pnpm itself pinned through `packageManager` at a release at least 14 days old; one-off CLIs as `npx -y <pkg>@<exact version>`; update bots at `minimumReleaseAge: "14 days"` (lines 45-55).

## Compiler Settings

`strict: true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `verbatimModuleSyntax`, `isolatedModules`; ESM only (line 59).

## Module Layout

| Folder | Holds | Layer |
| --- | --- | --- |
| `src/domain/` | Constants, vocabularies (`as const` with derived unions), types, the error vocabulary | domain constants and types |
| `src/utils/` | Atomic units, pure and effect | atomic |
| `src/services/` | Composed and use-case units, one folder per use-case function, each with an `index.ts` public surface | composed, use-case |
| `src/handlers/` | Entry shells | entry shell |

Path aliases (`@/domain/...`), no deep relative climbs (lines 63-71).

## Language Idioms

- No `any`: `unknown` at untrusted edges, narrowed through zod; no non-null assertions and no `as` casts except at a documented boundary (line 75).
- Types inferred from boundary schemas; interior code never re-validates (line 76).
- Vocabularies as `as const` arrays with derived union types, never TS `enum` (line 77).
- Discriminated unions for variants, with exhaustive `switch` guarded by `never` (line 78).
- Branded types for identifiers and units that must not mix (line 79).
- More than two parameters: one named, typed options object with every field declared, never `Record<string, unknown>` for a known shape (line 80).
- `readonly` inputs; pure functions never mutate arguments (line 81).
- One error vocabulary (`domain/errors.ts`) of `Error` subclasses with a `code` discriminant; expected domain outcomes returned as discriminated unions, not thrown (line 82).
- Money and equality-sensitive decimals with `decimal.js` or `big.js`, half-even at the boundary (line 83).
- ISO-8601 with offset at the boundary; an injected clock (`now: () => Date`); zones through `Intl` or Temporal, never manual offset arithmetic (line 84).
- `async` / `await`, no floating promises (lint-enforced) (line 85).
- Stateless functions over classes; classes only for genuine stateful lifecycles or `Error` subclasses (line 86).

## Signatures and Asynchrony

Names are spelled by `pattern:typescript-names` (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`). How the functions the design names take their inputs and run:

- **Parameter order**: up to two inputs, in the order the design lists what the function takes; more than two, one options object (line 80) whose fields carry the design's names. Injected dependencies (clients, the clock) come last, as one typed parameter.
- **Asynchronous declaration**: a function is `async` exactly when it awaits, that is, an effect atomic whose client returns promises or a unit that calls an `async` function; a pure atomic never is.
- **A concurrent group the design states**: join "all complete" with `Promise.allSettled`, then the design's failure precedence applied to the results; join "fail fast" with `Promise.all`, with an `AbortSignal` passed to each step so the others stop; the group's time limit with `AbortSignal.timeout`; its bound with a small limiter written here rather than a dependency (`guideline:dependencies-and-supply-chain`).

## Testing

Vitest, Arrange / Act / Assert; fake timers and a set system time; no real network (MSW at the HTTP boundary); negative tests for every zod schema (missing field, wrong type, out of range); table-driven boundary tests (lines 90-92).

## Lint Tripwires

Import boundaries are enforced by `eslint-plugin-boundaries` and `import-x/no-cycle` (`decision:2026-12-05-import-boundary-tools`; line 71). Checks R03 and R05.

- `boundaries/dependencies` with `default: "disallow"` and one policy per allowed edge: nothing imports upward; handlers import only `services/<feature>/index.ts` (`fileInternalPath`); cross-feature reuse reaches composed units only. Not the deprecated `entry-point` rule (secondhand, not yet read at the tool's own docs: `TODO(verify)`).
- An import resolver is configured, without which imports through aliases pass silently (`guideline:stack-adapter-react` § Lint Tripwires).
- The policies cover our own modules; external and core modules are not restricted by layer (`guideline:layered-functions` § Third-Party Packages).
- `import-x/no-cycle` (eslint-plugin-import-x) detects cycles, which eslint-plugin-boundaries does not (secondhand, not yet read at the tool's own docs: `TODO(verify)`).
- Each rule is tested: lint virtual files and assert it fires on a bad import and stays quiet on a good one.

## Mutation Pragmas

Line-scoped Stryker directives naming the mutator and the reason: `// Stryker disable next-line StringLiteral: configuration constant` (lines 96-103).

## Pre-commit

`eslint`, `prettier --check`, `tsc --noEmit`, `vitest run --coverage` (lines 32-41). Mutation testing (`stryker run`) is not part of the per-commit gate; when it runs and how its survivors are addressed: `guideline:testing` § Mutation Testing.

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- lang:typescript, lines 18-103
- guide:frontend-stack, lines 37-44
- `decision:2026-12-09-stack-adapter-rules-ratified-as-written` (the parameter-order, asynchronous-declaration and concurrent-group rules in § Signatures and Asynchrony)
