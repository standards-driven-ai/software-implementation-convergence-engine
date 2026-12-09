---
pattern_uuid: 24104e28-966f-43b5-9593-843de3b70326
pattern_slug: package-wrapper
title: "Wrapper of a third-party package used in several places"
record_schema_version: 1
scope: repository
standing: active
pattern_type: interface
related_records:
  - {record_kind: decision, record_uuid: 961b0e07-fdd6-4b6b-a5ab-7ed6fce8b610, record_title: "A third-party package used in several places is wrapped in one function of our own that states our intent"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Wrapper of a third-party package used in several places

## Applies To

The function of our own through which code reaches a third-party package that is used in several places, so a switch or change to the package touches that one function. Written by this engine once a change to the package would otherwise touch more than one of our functions; the places that used the package call the wrapper instead. Used once, a package may be called directly from the function that needs it. Why: `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`; how it sits in the layers: `guideline:layered-functions` § Third-Party Packages.

## Shape

| Part | Holds |
| --- | --- |
| Name and parameters | Our intent, never the package's vocabulary: what the caller wants done, with the parameters that intent needs |
| Layer | Atomic when stating the intent is one operation: effect when the package performs I/O, pure otherwise. Composed when stating the intent takes arranging several units; the package's I/O then stays in an effect atomic it calls |
| Callers | The functions that used the package, now calling the wrapper. A function that calls a wrapper atomic is composed or use-case |
| Body | The one place the package is called |

Never:

- a wrapper for its own sake, which only renames the package's call;
- a replica of the package written by hand;
- a wrapper standing in for a provider adapter: a vendor SDK stays in its provider adapter even when used once (`pattern:provider-adapter`).

## Example

A slug library used by three features, wrapped once as a pure atomic:

```python
# utils/make_url_slug.py
from slugify import slugify


def make_url_slug(title: str) -> str:
    return slugify(title, max_length=80, word_boundary=True)
```

## Conformance Question

> Is every third-party package that more than one of our functions would otherwise call reached only through one wrapper named for our intent, placed at the layer this pattern gives, and is no wrapper a mere rename of the package's call?
