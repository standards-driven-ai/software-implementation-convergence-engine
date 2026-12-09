---
pattern_uuid: dbdd79d6-de31-4a40-98a6-0e1cb3026476
pattern_slug: python-names
title: "Names in Python, spelled from the design's ids"
record_schema_version: 1
scope: repository
standing: active
pattern_type: naming-format
related_records:
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
  - {record_kind: decision, record_uuid: 3af050eb-caa6-401a-9fce-8bd65d836932, record_title: "The stack adapters' parameter-order, asynchrony, concurrent-group, constant and test-name rules are ratified as written"}
---

# Names in Python, spelled from the design's ids

## Applies To

The names Python code gives what the design names in language-neutral ids: functions, results, constants and tests. Written by this engine when it implements a design whose stack includes Python (`guideline:stack-adapter-python`); read by anyone comparing the code with the design, and by the inventory conformance check (`guideline:checks-and-automation`). Data field names in contracts and records are not spelled here: they are used exactly as the design writes them. Which names the design gives and which this engine chooses: `guideline:naming-and-interfaces` § Function Names.

## Shape

| Name | Spelling | Source |
| --- | --- | --- |
| Function id | `snake_case`: the design's id with each hyphen an underscore | PEP 8 |
| Result name | Spelled as a function id | `decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter` |
| Data field name in a contract or record | Exactly as the design writes it; never respelled | the same Decision |
| Constant | `UPPER_SNAKE_CASE` | PEP 8 |
| Test name | `test_` followed by the case id spelled as a function id | `decision:2026-12-04-test-names-derive-from-case-ids`; `decision:2026-12-09-stack-adapter-rules-ratified-as-written` |

No other part is added to a name: no layer, module or type prefix, and no abbreviation the design does not use.

## Example

Illustrative only: a design naming the function `decide-is-affordable`, the constant `maximum-basket-items` and the case `decide-is-affordable-c3`.

```python
MAXIMUM_BASKET_ITEMS = 50


def decide_is_affordable(basket_total: Decimal, spending_limit: Decimal) -> bool: ...


def test_decide_is_affordable_c3() -> None: ...
```

## Conformance Question

> Is every function, result, constant and test name that comes from a design id spelled by this pattern's table, and every data field name written exactly as the design writes it?
