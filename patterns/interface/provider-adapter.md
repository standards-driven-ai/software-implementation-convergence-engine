---
pattern_uuid: 4aa2e303-a93b-4210-b674-da44e927f2cf
pattern_slug: provider-adapter
title: "Provider adapter"
record_schema_version: 1
scope: repository
standing: active
pattern_type: interface
related_records:
  - {record_kind: decision, record_uuid: e437cdc1-bfd1-4399-99b7-ce468027b04a, record_title: "Provider adapter and stack adapter, and seven ready standards items"}
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Provider adapter

## Applies To

A provider adapter: the code for one provider behind an interface of our own, so the provider can be replaced by changing the provider adapter, never the domain model. Written by this engine for each capability the design reaches through a vendor: storage, key-value, blob, edge configuration, analytics, email (`guideline:precedent-scope-and-vendors` § Vendors); called by the composed and use-case functions that need the capability. The name and what it is not (a stack adapter): `decision:2026-12-04-provider-adapter-and-the-ready-standards-items`.

## Shape

| Part | Holds |
| --- | --- |
| Interface | One small interface of our own per capability, named for the capability; its fields and errors carry no vendor or transport identity |
| Implementation | One effect atomic per capability, the only code that imports the vendor SDK |
| Client | Built by the entry shell's factory and passed in as a parameter (`pattern:entry-shell`) |
| Tripwire | A lint rule that fails when the vendor SDK is imported anywhere else (`guideline:core-rules` R15) |
| Provenance | Where the vendor must be named in data, a dedicated provenance field, and nowhere else |

The manual path stays the default and complete on its own; the provider adapter adds an integration, never a requirement.

## Example

```ts
// src/domain/email.ts: the interface, named for the capability
export type EmailMessage = { recipientAddress: string; subject: string; textBody: string };
export type EmailSender = (message: EmailMessage) => Promise<void>;

// src/utils/sendEmail.ts: the one effect atomic that imports the vendor SDK
import { VendorMailClient } from "vendor-mail-sdk";

export async function sendEmail(message: EmailMessage, dependencies: { mailClient: VendorMailClient }): Promise<void> {
  await dependencies.mailClient.send({ to: message.recipientAddress, subject: message.subject, text: message.textBody });
}
```

`no-restricted-imports` fails any import of `vendor-mail-sdk` outside `src/utils/sendEmail.ts`. The vendor package is illustrative.

## Conformance Question

> Is each vendor capability reached through an interface of our own named for the capability, with the vendor SDK imported only in its effect atomics, its client passed in from the entry, a lint rule keeping the SDK there, and no vendor identity outside provenance fields?
