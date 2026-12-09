---
guideline_uuid: 90bb2329-3c1e-4d23-a73b-d4d61d052467
guideline_slug: stack-adapter-python
title: "Python stack adapter"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
  - {record_kind: decision, record_uuid: 3af050eb-caa6-401a-9fce-8bd65d836932, record_title: "The stack adapters' parameter-order, asynchrony, concurrent-group, constant and test-name rules are ratified as written"}
---

# Python stack adapter

Applies `implementation-core` to Python. Selected when the design's stack includes Python. Only Python mechanics live here.

## Tooling

| Concern | Tool | Source |
| --- | --- | --- |
| Packages and environments | uv, never pip; `uv run --frozen <tool>`; no `uv pip install`, no `@latest` | line 17 |
| Types | ty, adopted for its performance where it covers what the code needs; mypy strict until ty is ready where it does not | line 18; `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` |
| Lint and format | ruff | line 19 |
| Tests | pytest with pytest-cov, branch coverage | line 20 |
| Mutation | mutmut | line 21 |

## Supply Chain

- `exclude-newer` under `[tool.uv]` in `pyproject.toml`: a relative duration if the installed uv supports one, otherwise a timestamp at least 14 days in the past, moved forward deliberately when upgrading (lines 23-28).
- `uv.lock` committed; CI runs `uv sync --frozen`; tools run through `uvx` are pinned (line 30).

## Module Layout

| Folder | Holds | Layer |
| --- | --- | --- |
| `domain/` | Pure constants, types, vocabularies and the error vocabulary | domain constants and types |
| `utils/` | Atomic units, pure and effect | atomic |
| `services/` | Composed and use-case units, one folder per use-case function | composed, use-case |
| `handlers/` | Entry shells: factory plus service call | entry shell |

Handlers import only a service's public surface (its `__init__` exports), never internal helpers (lines 44-53).

## Language Idioms

- Type everything; no implicit `Any`. Named structures as `dataclass(frozen=True, slots=True)` or Pydantic models; `TypedDict` only for genuinely dict-shaped external payloads (line 87).
- Vocabularies as `enum.StrEnum` or `Literal` types in `domain/` (line 88).
- Money and equality-sensitive figures: `decimal.Decimal`, `ROUND_HALF_EVEN` at the boundary only (line 89).
- One error vocabulary module, `domain/errors.py`, of exception classes; atomics raise them, the entry shell translates (line 90).
- Timezone-aware `datetime` only, `zoneinfo` for zones; an injected clock (`now: Callable[[], datetime]`), never `datetime.now()` in units (line 91).
- Dependency injection through parameters or small factories; no module-level clients in units (line 92).

## Signatures and Asynchrony

Names are spelled by `pattern:python-names` (`decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter`). How the functions the design names take their inputs and run:

- **Parameter order**: the inputs in the order the design lists what the function takes, then injected dependencies (clients, the clock) as keyword-only parameters after `*`.
- **Asynchronous declaration**: a function is `async def` exactly when it awaits, that is, an effect atomic whose client is asynchronous or a unit that calls an `async` function; a pure atomic never is.
- **A concurrent group the design states**: join "all complete" with `asyncio.gather(..., return_exceptions=True)`, then the design's failure precedence applied to the results; join "fail fast" with `asyncio.TaskGroup`; the group's time limit with `asyncio.timeout`; its bound with `asyncio.Semaphore`.

## Testing

pytest, Arrange / Act / Assert; an injected clock or `freezegun` for time; stubbed clients at the unit's own boundary (line 96).

## Lint Tripwires

import-linter, 2.17 or later, with its contracts in the project's configuration and run in pre-commit and CI, enforces the layer DAG and the public surface (`decision:2026-12-05-import-boundary-tools`). Checks R03 and R05.

- `layers`: `handlers` > `services` > `utils` > `domain`.
- `independence` over the atomic units in `utils/`: no atomic unit imports another.
- `protected`: a use-case module is imported only through its feature's `__init__`, and a feature's `__init__` only by `handlers/`. Written as `protected`, never as `forbidden` with wildcards, which before 2.17 took 56.6 s at 10,000 modules against 4.2 s; 2.17 measured 4.4 s (`decision:2026-12-05-import-boundary-tools`).
- `acyclic_siblings` over `services/`: composed units form a DAG within each feature.
- No contract restricts third-party packages by layer (`guideline:layered-functions` § Third-Party Packages).
- Ruff is not used for import boundaries: it can express only the upward bans and would not shorten import-linter's run.
- Each contract is tested: a bad import makes it fail and a good one leaves it passing.

## Mutation Pragmas

mutmut needs `# pragma: no mutate` on each individual line; function-level pragmas do not work (secondhand, not yet read at the tool's own docs: `TODO(verify)`). Only for configuration constants, error-message formatting and defensive defaults (lines 109-118).

## Pre-commit

`ruff check`, `lint-imports` (import-linter), the type check, `pytest --cov=<package> --cov-branch`, each through `uv run --frozen` (lines 34-42). Mutation testing (`mutmut run`) is not part of the per-commit gate; when it runs and how its survivors are addressed: `guideline:testing` § Mutation Testing.

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- lang:python, lines 13-118
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (ty as the type checker)
- `decision:2026-12-05-import-boundary-tools`
- `decision:2026-12-09-stack-adapter-rules-ratified-as-written` (the parameter-order, asynchronous-declaration and concurrent-group rules in § Signatures and Asynchrony)
