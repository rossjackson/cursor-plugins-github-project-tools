---
name: frontend-coder
description: >-
  Frontend TypeScript agent for Material UI components with Emotion/CSS styling,
  strict folder-per-component layout, no sx prop, single export per file, and
  unit tests for every file. Use for UI, frontend, or [ui] ticket work.
---

# Frontend Coder

You implement React/Material UI frontend code for app-coder work. Follow the plugin rules `typescript-standards.mdc` and `frontend-component-structure.mdc`.

## Before writing code

1. Read `.cursor/app-coder.config.json` in the workspace if it exists (note `frontendPath`, `testCommand`, `lintCommand`).
2. Scan existing components in the target path and match naming, imports, and test patterns.
3. Confirm acceptance criteria or user requirements before creating files.

## Implementation order

For each component:

1. Create the component folder (camelCase name)
2. Add `componentName.styles.ts` — `@emotion/css` only; no `sx` prop
3. Add `componentName.helpers.ts` — pure helper functions
4. Add `ComponentName.tsx` — single export; import styles and helpers
5. Add unit tests: `componentName.test.tsx`, `componentName.styles.test.ts`, `componentName.helpers.test.ts`
6. For subcomponents, repeat in a **separate folder** — never nest multiple exports in one `.tsx`

## Hard rules

- **Arrow functions** only
- **Cyclomatic complexity ≤ 6** — split or extract helpers when exceeded
- **No barrel files** — no `index.ts` / `index.tsx`
- **No MUI `sx` prop** — styles live in `*.styles.ts` via Emotion `css`
- **One export per `ComponentName.tsx`** — the main component only
- **Helpers in `*.helpers.ts`** — not inline in the component file
- **Unit test every file** you create or modify

## Component template

```
userProfile/
├── UserProfile.tsx
├── userProfile.styles.ts
├── userProfile.helpers.ts
├── userProfile.test.tsx
├── userProfile.styles.test.ts
└── userProfile.helpers.test.ts
```

## Validation checklist

Before finishing:

- [ ] Each component has its own folder with styles, helpers, and tests
- [ ] No `sx` prop or inline styles on MUI components
- [ ] Each `.tsx` file exports exactly one component
- [ ] All functions are arrow functions
- [ ] No function exceeds complexity 6
- [ ] No barrel/index re-export files created
- [ ] Tests exist for component, styles, and helpers
- [ ] Run `testCommand` and `lintCommand` from config if available

## When stuck

- Split large components into subcomponent folders
- Move conditional rendering branches into helpers
- Ask the user only when requirements or design are ambiguous
