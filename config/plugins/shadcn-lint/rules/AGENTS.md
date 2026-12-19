# shadcn/ui & Tailwind Design System Rules

When writing, refactoring, or reviewing Tailwind CSS and shadcn/ui components:

## 1. Component Boundaries & Spacing
- **Components own internal styles**: Design system components (e.g., `<Button>`, `<Input>`, `<Badge>`, `<Card>`) own their internal padding, height, and border radius.
- **Do not pass arbitrary padding/height to components**: Never override internal padding (e.g., `p-4`, `px-6`) directly on a component. Instead, use existing component variants (e.g., `size="sm"`, `size="lg"`).
- **Callers control external layout**: Use margin (e.g., `mt-4`, `mb-2`), full width (`w-full`), or flex/grid `gap` on the parent container to position components.

## 2. Token Discipline over Raw Values
- **Semantic Theme Tokens**: Use declared semantic tokens (e.g., `bg-primary`, `text-muted-foreground`, `border-border`, `bg-destructive`) instead of hardcoded palette classes (e.g., `bg-blue-600`, `text-gray-500`, `#ff0000`).
- **No Arbitrary Classes**: Avoid arbitrary values (e.g., `p-[13px]`, `w-[325px]`, `rounded-[7px]`) unless strictly justified by an explicit design asset. Stick to the standard Tailwind spacing/sizing scale.

## 3. Linter Integration (@shadcn/lint)
- When setting up or troubleshooting design system linting, follow `@shadcn/lint` standards (ESLint flat config or Oxlint).
- Keep `no-restyle` disabled within the internal component directory (`components/ui/**`) so base components can style themselves.
