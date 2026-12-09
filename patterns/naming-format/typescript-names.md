---
pattern_uuid: 082ff132-3671-4eba-a615-f09c1b4db72a
pattern_slug: typescript-names
title: "Names in TypeScript, spelled from the design's ids"
record_schema_version: 1
scope: repository
standing: active
pattern_type: naming-format
related_records:
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
  - {record_kind: decision, record_uuid: b06def2e-9460-4e1a-9782-123c0e00e847, record_title: "Test names derive from the design's case ids, and a test the design does not state is raised to it or held by a foundational standard"}
  - {record_kind: decision, record_uuid: 3af050eb-caa6-401a-9fce-8bd65d836932, record_title: "The stack adapters' parameter-order, asynchrony, concurrent-group, constant and test-name rules are ratified as written"}
---

# Names in TypeScript, spelled from the design's ids

## Applies To

The names TypeScript and JavaScript code gives what the design names in language-neutral ids: functions, results, constants and tests. Written by this engine when it implements a design whose stack includes either language (`guideline:stack-adapter-typescript`); read by anyone comparing the code with the design, and by the inventory conformance check (`guideline:checks-and-automation`). Data field names in contracts and records are not spelled here: they are used exactly as the design writes them. Which names the design gives and which this engine chooses: `guideline:naming-and-interfaces` § Function Names.

## Shape

| Name | Spelling | Source |
| --- | --- | --- |
| Function id | `camelCase`: the design's id with each hyphen dropped and the next letter capitalized | `decision:2026-12-04-names-come-from-the-design-and-spelling-from-the-stack-adapter` |
| Result name | Spelled as a function id | the same Decision |
| Data field name in a contract or record | Exactly as the design writes it; never respelled | the same Decision |
| Constant | A module-level constant in `UPPER_SNAKE_CASE`; a vocabulary stays an `as const` array with a derived union | lang:typescript line 77; `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`; `decision:2026-12-09-stack-adapter-rules-ratified-as-written` |
| Test name | The case id exactly as the design writes it, as the title of the `it` or `test` call | `decision:2026-12-04-test-names-derive-from-case-ids`; `decision:2026-12-09-stack-adapter-rules-ratified-as-written` |

No other part is added to a name: no layer, module or type prefix, and no abbreviation the design does not use.

## Example

Illustrative only: a design naming the function `decide-is-affordable`, the constant `maximum-basket-items` and the case `decide-is-affordable-c3`.

```typescript
export const MAXIMUM_BASKET_ITEMS = 50;

export function decideIsAffordable(basketTotal: Decimal, spendingLimit: Decimal): boolean { /* … */ }

test("decide-is-affordable-c3", () => { /* … */ });
```

## Conformance Question

> Is every function, result, constant and test name that comes from a design id spelled by this pattern's table, and every data field name written exactly as the design writes it?
