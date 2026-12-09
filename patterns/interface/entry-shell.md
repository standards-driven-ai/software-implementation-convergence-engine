---
pattern_uuid: 155171c5-9fd4-4335-a240-b543c3004319
pattern_slug: entry-shell
title: "Entry shell"
record_schema_version: 1
scope: repository
standing: active
pattern_type: interface
related_records:
  - {record_kind: decision, record_uuid: 35008fa8-0ba2-4748-9298-793bbd4204f6, record_title: "Every function has one responsibility to test, and a use-case function only arranges"}
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Entry shell

## Applies To

The entry shell: the thin handler through which a request, event or command reaches one use-case function. It is not a layer. Written by this engine for each entry the design names (`guideline:layered-functions`); called by the hosting framework, such as a Lambda handler framework or a web framework's route. Its rules are those of `guideline:layered-functions` § The Layers and § The Call Graph, stated here as one shape; the R05 check reads them (`guideline:core-rules`).

## Shape

In order:

1. **Factory.** Builds each client and configuration value once, reading the environment, and binds them as explicit parameters. Nothing below the entry builds a client, reads the environment or holds a module-level client.
2. **Parse.** Turns the host's input into the use-case function's typed inputs.
3. **One call.** Invokes exactly one use-case function, imported through its feature's public surface only, with the inputs and the bound dependencies.
4. **Translate.** Turns the typed errors of the shared error vocabulary into the client contract, and passes the result to the response-shaping unit, which alone serializes.

The hosting package is imported here and nowhere below; units below receive what they need from it as parameters. A client library an effect atomic uses to reach a store or service is not a hosting package.

Never in it: business logic; a second use-case call; a client built below the factory; an import of a use-case module's internals; internal error detail sent to the client.

## Example

```python
# handlers/place_order.py
from orders.services.place_order import place_order  # the feature's public surface


def build_dependencies(environment: Mapping[str, str]) -> PlaceOrderDependencies:
    return PlaceOrderDependencies(
        orders_table=OrdersTable(boto3.client("dynamodb"), environment["ORDERS_TABLE_NAME"]),
        now=lambda: datetime.now(UTC),
    )


DEPENDENCIES = build_dependencies(os.environ)


def handler(event: Mapping[str, Any], context: LambdaContext) -> Mapping[str, Any]:
    request = parse_place_order_request(event)
    try:
        placed_order = place_order(
            request.order,
            request.spending_limit,
            orders_table=DEPENDENCIES.orders_table,
            now=DEPENDENCIES.now,
        )
    except DomainError as error:
        return error_response(error)
    return order_placed_response(placed_order)
```

## Conformance Question

> Does the entry shell only build its dependencies once, parse the host's input, call one use-case function through its public surface, and translate typed errors to the client contract, with no business logic and no client built below it?
