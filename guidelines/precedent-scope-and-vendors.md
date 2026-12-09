---
guideline_uuid: ea2632ac-bcb2-4705-bebb-6797f5a864c3
guideline_slug: precedent-scope-and-vendors
title: "Precedent, scope deferral and vendor independence"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Precedent, scope deferral and vendor independence

How code stays consistent with what exists, defers only with intent recorded, and keeps vendors at the edge.

## Precedent

- **Correct over shortcut.** Implementation is cheap; when a shortcut and the correct design compete, choose correct, weighing at full cost the operational surfaces, consistency surfaces and standing infrastructure cost (line 112).
- **Check before inventing**: confirm a mechanism, pattern, name or location does not already exist in the codebase (line 113).
- **Follow the precedent or explain the deviation** in the Change (line 114), after testing that the precedent's structural preconditions hold for the new case (line 115).
- **Code conforms to standards, never the reverse.** Deployed state is evidence of drift, never authority to change the target (line 116).

## Deferral

Build nothing for a hypothetical consumer. When the design defers scope, or this engine defers a detail within it, record the defined target, the trigger condition that reopens it, and the known gap meanwhile, and install a tripwire where tooling exists (line 105). The record is a backlog item in the repository being built.

## Vendors

- The manual path is the default and complete on its own; integrations are additive. Vendor identity appears in no field name, URL or contract, only in dedicated provenance fields (line 141).
- Storage, KV, blob, edge configuration, analytics and email sit behind provider adapters of our own, the vendor SDK inside them and kept there by lint: `pattern:provider-adapter` (guide:hosting line 13; guide:content-site line 42).
- Portable, standard features first: standard `Request` / `Response`, environment variables for configuration, the Node runtime over edge-only APIs unless a measured need (guide:hosting line 14).
- Infrastructure that must exist (environment variables, domains, scheduled jobs) is documented in the repository, and defined as code where the host supports it (guide:hosting line 16).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- baseline §6, line 105
- baseline §7, lines 112-116
- baseline §11, line 141
- guide:hosting, lines 13-16
- guide:content-site, line 42
