---
pattern_uuid: 98c61710-dd3f-4853-94ce-cce49a9e5776
pattern_slug: drop-in-component
title: "Drop-in component contract"
record_schema_version: 1
scope: repository
standing: active
pattern_type: interface
related_records:
  - {record_kind: decision, record_uuid: 84e1a387-c1e8-4af4-aa7c-ff851a6ce00a, record_title: "The first standards are a core module and stack adapters, each traced to its source"}
  - {record_kind: decision, record_uuid: 789821e8-7539-4f3b-aa9a-b45750c8b8b3, record_title: "Testing, supply chain, tooling, naming and selectable libraries in the first standards"}
  - {record_kind: decision, record_uuid: dc603181-c954-4b02-be7a-44a6e74cfe18, record_title: "The shapes in this engine's guidelines become patterns, and its checks a registry and guardrails"}
---

# Drop-in component contract

## Applies To

The contract every React component this engine builds keeps, so a page can drop it in anywhere and it looks and behaves as designed with no restyling at its call site. Written by this engine for each component in `ui/`, `components/` and `features/` (`guideline:stack-adapter-react` § Drop-in Components); read by the parent that composes it, and checked by `pattern:react-lint-tripwires` where lint can check it. The mechanics named here (`cva`) are those of the default UI component library; the selected library's equivalent applies (`guideline:stack-adapter-react` § UI Component Library).

## Shape

1. **Required data props suffice.** It renders correctly with only its required data props.
2. **No outer margins.** The parent's layout primitive owns the spacing between siblings.
3. **No `className` or `style` above `ui/`**, as a prop or on an element, except data-driven CSS custom properties in visualizations. `ui/` prop types omit both.
4. **Variants are a closed, typed vocabulary**, defined with `cva`; never an arbitrary colour or size string.
5. **It fills its container** responsively.
6. **Semantic tokens only**, never raw colours.

## Example

A base component in `ui/` and a composed component choosing its variant through a prop:

```tsx
// ui/Badge/Badge.tsx
const badgeVariants = cva("inline-flex items-center rounded-md px-2 text-sm", {
  variants: {
    tone: {
      neutral: "bg-muted text-muted-foreground",
      positive: "bg-success text-success-foreground",
    },
  },
  defaultVariants: { tone: "neutral" },
});

export type BadgeProps = { label: string } & VariantProps<typeof badgeVariants>;

export function Badge({ label, tone }: BadgeProps) {
  return <span className={badgeVariants({ tone })}>{label}</span>;
}

// components/OrderStatusBadge/OrderStatusBadge.tsx
export function OrderStatusBadge({ status }: { status: OrderStatus }) {
  return <Badge label={orderStatusLabel(status)} tone={status === "paid" ? "positive" : "neutral"} />;
}
```

## Conformance Question

> Does the component render with only its required data props, set no outer margin, take and set no `className` or `style` above `ui/` (data-driven custom properties in visualizations aside), offer variants only as a closed typed vocabulary, fill its container, and reference only semantic tokens?
