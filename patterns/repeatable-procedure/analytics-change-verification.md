---
pattern_uuid: 1f125321-d469-4e30-9e0b-d0ff17eae920
pattern_slug: analytics-change-verification
title: "Verifying a change to how analytics are recorded"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Verifying a change to how analytics are recorded

## Applies To

How this engine checks a content site after any change to how analytics are recorded, so that what a visit sends is seen, not assumed. Carried out on such a change (`guideline:stack-adapter-content-site` § Measurement); what the site measures is the design's.

## Shape

1. **Build** the site as it ships: a real production build.
2. **Serve it with a stand-in** for the analytics provider's script, which records what it receives.
3. **Visit** the pages the change affects.
4. **List what each visit sends**: each event and its fields.
5. **Compare** the list with what the design says the site measures, and put the list in the Change.

## Example

A change adds a download event. The production build is served with a stand-in script; visiting `/guides/pricing/` and clicking the PDF link sends `page_view {path: "/guides/pricing/"}` and `download {file: "pricing.pdf"}`, which matches the design's measurement list.

## Conformance Question

> Does the Change carry the list of what a visit sends, taken from a production build served with a stand-in for the provider's script?
