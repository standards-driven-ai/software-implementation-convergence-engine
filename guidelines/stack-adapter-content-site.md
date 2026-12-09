---
guideline_uuid: cae1ddf8-52ab-42f2-8f77-4745db556af3
guideline_slug: stack-adapter-content-site
title: "Content site stack adapter"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Content site stack adapter

Applies `implementation-core`, `guideline:stack-adapter-typescript` and `guideline:stack-adapter-react` to a static site meant to be read and found. Selected when the design's stack is a static content site. What the site contains, its content architecture and what it measures are the design's; this stack adapter governs how the build delivers them.

## Static Delivery

- Static export enforced by the build, so anything needing a server fails the build; leaving static export is a design decision, not an implementation one (line 7; guide:hosting line 12).
- Trailing-slash export, so every page is served unchanged by any static host (line 8).
- Images optimized at build time; content rasters as WebP with explicit dimensions, diagrams as SVG; platform icons and share cards are the exceptions (line 9).
- Headers and redirects defined once in the repository, with host configuration generated from that definition, since framework headers do not apply to a static export (line 10). Security headers (CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`) are among them (guide:hosting line 32).
- Framework JavaScript budgeted per page and tested; optional features loaded on demand (line 11; guide:client-testing line 42). No client component imports a barrel that re-exports server-only code (line 12).

## SEO Mechanics

- Complete HTML at build time; content never needs interaction or client rendering to load (line 16).
- Page metadata built through one helper that sets every field the page needs, since framework metadata merges one level deep (line 20).
- JSON-LD serialized with `<` escaped so content can never close the script element (line 18).
- Share cards rendered from a static route as explicit `.png` files, with TTF or OTF copies of brand fonts for the renderer (lines 21-22).
- SEO tested as behaviour against the built output without JavaScript: robots, sitemap membership, canonical, Open Graph and card tags, JSON-LD, feed entries, 404 status (line 23; guide:client-testing line 27).

## Content Authoring

MDX in the repository; front matter validated strictly (unknown fields rejected, dates round-trip, a detail page's parent must exist); compiled at build time; content components named for meaning, not presentation (line 38).

## Measurement

- Analytics behind a provider adapter of our own, the only code knowing the vendor: `pattern:provider-adapter` (line 42).
- Nothing recorded until the analytics script has loaded, tested with the script's readiness under the test's control (line 43).
- Analytics off unless configured; half or invalid configuration fails the build (line 47).
- After any change to how analytics are recorded, what a visit sends is checked on a real build: `pattern:analytics-change-verification` (line 49).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- guide:content-site, lines 5-49
- guide:hosting, lines 12, 28-32
- guide:client-testing, lines 27, 42
