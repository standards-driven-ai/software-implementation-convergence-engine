---
guideline_uuid: 9549eca0-4baf-4f4e-b579-646a90c3c832
guideline_slug: stack-adapter-react
title: "React stack adapter"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
---

# React stack adapter

Applies `implementation-core` and `guideline:stack-adapter-typescript` to React. Selected when the design's stack includes React. The visual design system (which tokens, components and variants exist) and the interaction guides are designed by the design side. This engine builds that design system as an artifact people can view and interact with, and builds the UI to it (`decision:2026-11-27-what-this-engine-produces-and-takes-in`); this stack adapter governs how.

## The Posture

Pages are composition. Styling is decided once, low in the stack, and selected by name everywhere above it; nobody restyles a component at its call site. A new look is a new variant where styles live (line 16).

## UI Component Library

The UI component library is a selectable choice, made by the design with the rest of its stack (`guideline:taking-in-a-design` § Selecting Stack Adapters). shadcn/ui on Radix primitives is one default this stack adapter was drafted with; MUI or another library is an equal choice. Where this stack adapter names the default's mechanics (`cva`, `asChild`, Radix), the selected library's equivalent applies (`decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries`).

## The Design System, Built and Viewable

This engine implements the design system people view and interact with: Storybook, or simple dev-only pages presenting the design system (`decision:2026-11-27-what-this-engine-produces-and-takes-in`). It is built from the same `design/` tokens and `ui/` and `components/` code the product uses, never a separate copy, so what people see there is what the product renders. Dev-only pages are left out of the production build. Building it is part of implementation, not only a check that the UI matches the design faithfully.

## Component Layers

| Layer | Folder | What it is | Styles | Maps to |
| --- | --- | --- | --- | --- |
| tokens | `design/` | CSS custom properties | Defines them | domain constants |
| base | `ui/` | Domain-agnostic primitives with a closed set of typed variants | The only place | atomic |
| composed | `components/` | Domain-aware pieces choosing base variants through props | None | composed |
| feature | `features/<feature>/` | One per case meaningful to a user: data access, loading, error and empty states, error boundaries | None | use-case |
| page | `pages/` or `routes/` | Route entry: validated params, features inside layout primitives | None | entry shell |

Dependencies point down only: page → feature → component → ui → design. Features never import another feature's internals. Domain logic lives in plain TypeScript modules, never inside components, and is tested without React (lines 20-28).

## Drop-in Components

1. Renders correctly with only its required data props (line 32).
2. No outer margins; the parent layout primitive owns spacing between siblings (line 33).
3. No `className` or `style` above `ui/`, except data-driven CSS custom properties in visualizations (line 34).
4. Variants are a closed, typed vocabulary defined with `cva` in the default library; never arbitrary colour or size strings (line 35).
5. Fills its container responsively (line 36).
6. References semantic tokens only, never raw colours (line 37).

## Composition, Props and State

- Children and compound components over configuration props; `asChild` (or the selected library's equivalent) over wrapper elements; mutually exclusive props as a discriminated union; extend by wrapping, not editing; explicit typed props, nothing above `ui/` spreading unknown props (lines 41-45).
- Server data in TanStack Query or the framework's loader, never copied into local state; shareable view state in the URL; local interaction state in the lowest component that needs it; one context per app-wide concern (lines 49-54).
- Derive in render; `useEffect` only to synchronize with an external system, one thing per effect, with cleanup; one shared, injectable clock hook for time-driven UI (lines 56-58).

## Performance and Bundles

React Compiler enabled, no hand-written memoization without a profile; route-level code splitting; virtualized long lists; `transform` and `opacity` animation only, respecting reduced motion; no runtime CSS-in-JS; measure before optimizing, with a bundle budget per route (lines 62-67). A client component never imports a barrel that re-exports server-only modules (line 107).

## Accessibility

Semantic HTML first; the selected UI component library for complex widgets; every interaction by keyboard; visible focus; colour never the only carrier of meaning; WCAG AA contrast in every theme (line 71).

## File Conventions

One folder per component with its component, test, stories and `index.ts` public surface; PascalCase components, `useX` hooks, named exports only, one component per file (lines 75-83).

## Testing

- Testing Library querying by role and accessible name; behaviour per variant and state, with negative cases (lines 87-89).
- Playwright against the production build served as the host would, for keyboard and focus, routing, layout, raw HTML and accessibility (axe, WCAG 2.2 A/AA), at phone and desktop sizes, deterministic clock and reduced motion (lines 90; guide:client-testing lines 18-28).
- Pure geometry and decision rules extracted into functions and tested exhaustively; Playwright checks the browser wiring (guide:client-testing line 14).
- JavaScript budgeted per page from the built output and tested (guide:client-testing line 42).

## Lint Tripwires

- `eslint-plugin-boundaries` enforcing the layer DAG from one layer-imports map with `default: "disallow"`, with an import resolver for aliases, without which every cross-layer import passes silently (line 96) (secondhand, not yet read at the tool's own docs: `TODO(verify)`). Checks R03.
- Components import only types from a data layer; one feature cannot import another (line 97).
- `className` and `style` forbidden outside `ui/` (custom properties allowed), in one `no-restricted-syntax` entry; raw colour literals forbidden outside `design/`; `ui/` prop types omit `className` and `style` (lines 98-100).
- `no-restricted-imports` keeps provider adapters behind their interface (line 101). Checks R15.
- `eslint-plugin-react-hooks` and `eslint-plugin-jsx-a11y` (line 102).
- Every tripwire is tested: lint virtual files and assert each rule fires on bad code and stays quiet on good code (line 103).

## Sources

The lines and rulings this guideline derives from (source keys: `registry:guidelines` § Sources).

- lang:react, lines 14-108
- guide:client-testing, lines 5-43
- `decision:2026-11-28-testing-supply-chain-tooling-naming-and-selectable-libraries` (the UI component library is selectable)
- `decision:2026-11-27-what-this-engine-produces-and-takes-in` (the design side designs the visual design system and the interaction guides; this engine builds the design system as an artifact people can view and interact with)
