---
pattern_uuid: 4e071191-652e-4d52-a245-fb2d743a3a2c
pattern_slug: python-import-boundary-contracts
title: "Python import-boundary contracts for import-linter"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 6f0f53b5-8f68-4efd-a023-9276628c4f24, record_title: "Import boundaries are enforced by import-linter in Python and eslint-plugin-boundaries with import-x/no-cycle in TypeScript"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Python import-boundary contracts for import-linter

## Applies To

The import-linter contracts a Python project this engine builds holds in its configuration (`pyproject.toml` or the project's import-linter file). Written by this engine when the design's stack includes Python (`guideline:stack-adapter-python` § Lint Tripwires); read by import-linter, 2.17 or later, which the pre-commit gate and CI run. Together the contracts keep the layer DAG and the public surfaces (`guideline:core-rules` R03, R05) over the folders of the Python module layout (`guideline:stack-adapter-python` § Module Layout). Why these tools: `decision:2026-12-05-import-boundary-tools`.

## Shape

Four contracts, each always present:

| Contract | Type | Covers | Holds |
| --- | --- | --- | --- |
| Layers point down | `layers` | The project's package | `handlers` > `services` > `utils` > `domain`: a layer imports only the layers below it |
| Atomic units are independent | `independence` | Every atomic unit in `utils/` | No atomic unit imports another |
| Use-case functions behind their public surface | `protected` | Each use-case module in `services/` | A use-case module is imported only through its feature's `__init__`, and a feature's `__init__` only by `handlers/` |
| Composed units are acyclic | `acyclic_siblings` | `services/` | Composed units form a DAG within each feature |

Each contract has a test: a bad import makes it fail, and a good one leaves it passing.

Never in it:

- a contract that restricts third-party packages or the standard library by layer (`guideline:layered-functions` § Third-Party Packages);
- the public-surface contract written as `forbidden` with wildcards, which before 2.17 took 56.6 s at 10,000 modules against 4.2 s (2.17 measured 4.4 s);
- Ruff's import rules standing in for any contract: they express only the upward bans.

## Example

The contracts of a project `orders` with one feature, `place_order`, whose use-case module is `services/place_order/place_order.py`, and two atomic units:

| Contract | Type | Covers | Holds |
| --- | --- | --- | --- |
| Layers point down | `layers` | `orders` | `orders.handlers` > `orders.services` > `orders.utils` > `orders.domain` |
| Atomic units are independent | `independence` | `orders.utils.get_item`, `orders.utils.decide_is_affordable` | Neither imports the other |
| Use-case functions behind their public surface | `protected` | `orders.services.place_order.place_order` | Imported only by `orders.services.place_order` (its `__init__`), which only `orders.handlers` imports |
| Composed units are acyclic | `acyclic_siblings` | `orders.services` | The composed units of `place_order` import one another without a cycle |

## Conformance Question

> Does the project's import-linter configuration hold exactly these four contracts over its own package, each with a test that a bad import fails it and a good one passes, and no contract restricting packages by layer?
