---
pattern_uuid: ea182dba-8fc0-4d6e-a78f-eb7c48f70d62
pattern_slug: security-patch-exception
title: "Installing a security patch before the minimum release age"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Installing a security patch before the minimum release age

## Applies To

How this engine installs a security patch published less than 14 days ago, the one exception to the minimum release age (`guideline:dependencies-and-supply-chain` § Security Patches; `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`). Carried out when a vulnerable dependency's fix is younger than the minimum age; the Change it leaves is read by its reviewer.

## Shape

1. **Name the patch**: the package and the one version that fixes the vulnerability.
2. **Confirm it is genuine**, not published from a hijacked account: the project's official security advisory naming the fixed version, or signed or attested release provenance.
3. **Without confirmation, stop**: the patch waits like any other release.
4. **Install that one package at that one version.** The minimum release age for everything else is unchanged; the configuration's age setting is never lowered for it.
5. **Record in the Change**: the patch (package and version), the confirmation, and where the confirmation was read.

## Example

`example-parser` 4.2.1 fixes a published vulnerability and is 3 days old. Its project's security advisory names 4.2.1 as the fixed version, and the release carries attested provenance. 4.2.1 alone is installed; the Change records "`example-parser` 4.2.1; confirmed by the project's security advisory and the release's provenance attestation; read at the project's advisories page and the registry's provenance record".

## Conformance Question

> Does every dependency version younger than the minimum release age in the Change come with the patch named, its confirmation and where that was read, with the age setting unchanged?
