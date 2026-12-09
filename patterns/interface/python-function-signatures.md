---
pattern_uuid: 43612a09-732b-4658-9116-a7cce4fed2c4
pattern_slug: python-function-signatures
title: "Python function signatures and asynchrony"
record_schema_version: 2
scope: repository
standing: active
pattern_type: interface
governed_by:
  - {record_kind: decision, record_uuid: 6f93e11b-5cb3-40f9-875c-b2be642cdfb8, record_title: "Function ids, field names and result names come from the design; the stack adapter spells them by fixed rule"}
  - {record_kind: decision, record_uuid: d2b187e2-a72f-4312-9c38-8fe7be2de7ef, record_title: "A closed inventory: work no rule produces is raised, and the design decides timing, concurrency and the order of effects"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
  - {record_kind: decision, record_uuid: 3af050eb-caa6-401a-9fce-8bd65d836932, record_title: "The stack-adapter rules awaiting ratification are ratified as written"}
---

# Python function signatures and asynchrony

## Applies To

How a Python function the design names takes its inputs and runs: its parameter order, whether it is `async`, and how a concurrent group the design states is joined. Written by this engine for every function it writes in Python (`guideline:stack-adapter-python` § Signatures and Asynchrony); read by anyone comparing the code with the design. The names are spelled by `pattern:python-names`; the inputs, the concurrent groups and their join rules come from the design (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`). Its rules are ratified as written (`decision:2026-12-09-stack-adapter-rules-ratified-as-written`).

## Shape

### Parameters

1. The inputs, in the order the design lists what the function takes.
2. Then `*`.
3. Then the injected dependencies (clients, the clock), keyword-only.

### Asynchronous declaration

A function is `async def` exactly when it awaits: an effect atomic whose client is asynchronous, or a unit that calls an `async` function. A pure atomic never is.

### A concurrent group the design states

| The design states | Written as |
| --- | --- |
| Join "all complete" | `asyncio.gather(..., return_exceptions=True)`, then the design's failure precedence applied to the results |
| Join "fail fast" | `asyncio.TaskGroup` |
| The group's time limit | `asyncio.timeout` |
| The group's bound on concurrent calls | `asyncio.Semaphore` |

## Example

A design whose use-case function `place-order` takes an order and a spending limit, and whose composed unit `notify-parties` joins two notifications "all complete" within 2 seconds:

```python
async def place_order(order: Order, spending_limit: Decimal, *, orders_table: OrdersTable, now: Callable[[], datetime]) -> PlacedOrder: ...


def decide_is_affordable(basket_total: Decimal, spending_limit: Decimal) -> bool: ...


async def notify_parties(order: PlacedOrder, *, email_client: EmailClient, events_client: EventsClient) -> None:
    async with asyncio.timeout(2):
        results = await asyncio.gather(
            send_order_confirmation(order, email_client=email_client),
            publish_order_placed(order, events_client=events_client),
            return_exceptions=True,
        )
    raise_by_failure_precedence(results)
```

## Conformance Question

> Does every function the design names take its inputs in the design's order and its injected dependencies keyword-only after `*`, is it `async` exactly when it awaits, and is every concurrent group joined by the construct this pattern's table gives for the design's join rule?
