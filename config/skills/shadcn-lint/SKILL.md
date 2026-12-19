---
name: shadcn-lint
description: Agent-first design system linter for Tailwind CSS and shadcn/ui. Use when setting up @shadcn/lint, auditing Tailwind/shadcn component styling, enforcing design tokens, preventing arbitrary values (e.g. p-[13px]), or configuring ESLint/Oxlint design system rules.
---

# @shadcn/lint — Agent-First Design System Linter

`@shadcn/lint` is an agent-first linter for Tailwind CSS design systems (Tailwind v4 & v3, React, Svelte, Vue, ESLint & Oxlint). It enforces component styling boundaries, prevents arbitrary styling overrides, and ensures agents stick to declared design tokens and variants.

## Core Capabilities

1. **`shadcn/no-restyle`**: Prevents passing unauthorized classes to design-system components. Components own their internal spacing and shape; parent callers control external layout (margin, width, gap).
2. **`shadcn/no-raw-colors`**: Rejects hardcoded palette colors (e.g. `bg-red-500`, `#ff0000`) and forces using semantic theme tokens (`bg-destructive`, `text-primary`).
3. **`shadcn/no-arbitrary-values`**: Bans arbitrary one-off values (e.g., `p-[13px]`, `w-[327px]`).
4. **`shadcn/no-inline-styles`**: Disallows `style={{ ... }}` on components.
5. **`shadcn/no-unknown-classes`**: Reports classes that Tailwind configuration cannot generate.
6. **`shadcn/require-static-classes`**: Enforces statically analyzable class names on components.

---

## When to Use This Skill

- When the user asks to **set up `@shadcn/lint`** in a project.
- When creating or refactoring UI components to ensure they comply with design tokens.
- When configuring ESLint or Oxlint rules for Tailwind CSS or shadcn/ui.
- When diagnosing lint errors where components reject external padding or raw color classes.

---

## Project Setup Workflow (from `SETUP.md`)

When asked to install and register `@shadcn/lint` in a project:

### 1. Inspect the Project
- Detect the package manager (`pnpm-lock.yaml`, `package-lock.json`, `bun.lockb`, `yarn.lock`).
- Check whether it is a monorepo/workspace or single package.
- Identify the linter: ESLint (`eslint.config.*`) or Oxlint (`oxlint.json`).
- Locate component directories, `components.json`, and Tailwind CSS theme config.

### 2. Install Dependency
Run with the project's package manager:
```bash
npm install -D @shadcn/lint
# or: pnpm add -D @shadcn/lint
# or: bun add -d @shadcn/lint
```

### 3. Register Plugin in ESLint / Oxlint

**Flat Config (`eslint.config.mjs` / `eslint.config.js`):**
```javascript
import shadcn from "@shadcn/lint"

export default [
  // 1. Lint application files with component contracts
  {
    files: ["**/*.{js,jsx,ts,tsx}"],
    plugins: {
      shadcn,
    },
    rules: {
      "shadcn/no-restyle": ["error", { allow: ["layout"] }],
      "shadcn/no-raw-colors": "error",
      "shadcn/no-arbitrary-values": "warn",
    },
  },
  // 2. Turn off no-restyle inside the UI component folder so components can style themselves
  {
    files: ["components/ui/**/*.{js,jsx,ts,tsx}"],
    rules: {
      "shadcn/no-restyle": "off",
    },
  },
]
```

**Oxlint (`oxlint.json`):**
```json
{
  "jsPlugins": ["@shadcn/lint"],
  "rules": {
    "shadcn/no-restyle": ["error", { "allow": ["layout"] }],
    "shadcn/no-raw-colors": "error"
  }
}
```

---

## Component Contracts & Policies

Components should own their internal layout. Parents only control external positioning:

```tsx
// ✅ Correct: parent controls placement and size variant
<Button size="lg" className="mt-4 w-full" />

// ❌ Error: parent attempts to override internal padding/shape
<Button className="p-4 rounded-full" />
```

To configure exceptions for specific components, use `contracts`:
```javascript
"shadcn/no-restyle": ["error", {
  allow: ["layout"],
  contracts: [
    { pattern: "^Button$", allow: ["w-full", "mt-*", "mb-*"] },
  ],
}]
```

---

## Reference Documentation
For deep configuration and specific framework rules:
- Setup details: see [SETUP.md](SETUP.md)
- Complete rule options: see [references/rules.md](references/rules.md)
- Design system patterns: see [references/design-systems.md](references/design-systems.md)
- Troubleshooting: see [references/troubleshooting.md](references/troubleshooting.md)
