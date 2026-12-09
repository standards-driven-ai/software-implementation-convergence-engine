---
pattern_uuid: 4e47b302-1096-4e5f-a795-4e4339d6946a
pattern_slug: typescript-function-signatures
title: "TypeScript function signatures and asynchrony"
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

# TypeScript function signatures and asynchrony

## Applies To

How a TypeScript function the design names takes its inputs and runs: its parameters, whether it is `async`, and how a concurrent group the design states is joined. Written by this engine for every function it writes in TypeScript or JavaScript (`guideline:stack-adapter-typescript` § Signatures and Asynchrony); read by anyone comparing the code with the design. The names are spelled by `pattern:typescript-names`; the inputs, the concurrent groups and their join rules come from the design (`decision:2026-12-04-a-closed-inventory-and-stop-and-raise`). Its rules are ratified as written (`decision:2026-12-09-stack-adapter-rules-ratified-as-written`).

## Shape

### Parameters

1. Up to two inputs: positional, in the order the design lists what the function takes. More than two: one options object whose fields carry the design's names, declared as `guideline:stack-adapter-typescript` § Language Idioms requires (a named, typed object with every field declared).
2. Then the injected dependencies (clients, the clock), last, as one typed parameter.

### Asynchronous declaration

A function is `async` exactly when it awaits: an effect atomic whose client returns promises, or a unit that calls an `async` function. A pure atomic never is.

### A concurrent group the design states

| The design states | Written as |
| --- | --- |
| Join "all complete" | `Promise.allSettled`, then the design's failure precedence applied to the results |
| Join "fail fast" | `Promise.all`, with an `AbortSignal` passed to each step so the others stop |
| The group's time limit | `AbortSignal.timeout` |
| The group's bound on concurrent calls | A small limiter written in the project, not a dependency (`guideline:dependencies-and-supply-chain`) |

## Example

A design whose use-case function `place-order` takes an order and a spending limit, and whose composed unit `notify-parties` joins two notifications "all complete" within 2 seconds:

```ts
export async function placeOrder(
  order: Order,
  spendingLimit: Decimal,
  dependencies: { ordersTable: OrdersTable; now: () => Date },
): Promise<PlacedOrder> { /* … */ }

export async function notifyParties(
  order: PlacedOrder,
  dependencies: { emailClient: EmailClient; eventsClient: EventsClient },
): Promise<void> {
  const signal = AbortSignal.timeout(2000);
  const results = await Promise.allSettled([
    sendOrderConfirmation(order, { emailClient: dependencies.emailClient, signal }),
    publishOrderPlaced(order, { eventsClient: dependencies.eventsClient, signal }),
  ]);
  raiseByFailurePrecedence(results);
}
```

## Conformance Question

> Does every function the design names take at most two inputs positionally in the design's order (otherwise one options object), its injected dependencies last as one typed parameter, is it `async` exactly when it awaits, and is every concurrent group joined by the construct this pattern's table gives for the design's join rule?
