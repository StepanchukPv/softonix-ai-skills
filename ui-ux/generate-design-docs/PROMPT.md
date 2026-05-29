# Task: Generate Design Documentation from Codebase

You have read access to this repository. Your job is to analyze the frontend and produce design documentation grounded **only in what actually exists in the code**. Do not invent tokens, components, or conventions that aren't there.

## Phase 1 — Discover

Before writing anything, build a picture of the codebase:

1. **Detect the stack**
   - Framework (React, Vue, Svelte, Solid, etc.)
   - Styling approach — check for: Tailwind config, `styled-components`/`emotion` imports, `*.module.css`, vanilla CSS, CSS variables, SCSS, Panda/Vanilla Extract, shadcn/ui, Radix, MUI, Chakra, etc.
   - Component library or design system dependencies in `package.json`
   - Build/bundler hints (Vite, Next.js, Astro, etc.)

2. **Inventory components**
   - Find all components under `src/`, `app/`, `components/`, `ui/`, `lib/`, or wherever they live
   - Distinguish primitives (Button, Input, Card) from composed/feature components
   - Note which are exported from a public index vs. internal-only

3. **Inventory design tokens / foundations**
   - Tailwind config (`theme.extend`)
   - CSS custom properties (`--color-*`, `--spacing-*`, etc.)
   - Theme files (`theme.ts`, `tokens.json`, `design-tokens/*`)
   - Hardcoded values that *should* be tokens (flag these, don't invent tokens for them)

4. **Detect patterns**
   - Spacing scale, type scale, color roles (primary/secondary/destructive/muted)
   - Dark mode handling
   - Responsive breakpoints
   - Animation/motion conventions
   - Accessibility primitives in use (Radix, ARIA patterns, focus styles)

## Phase 2 — Decide structure

Based on repo size, choose ONE:

- **Small repo (< ~15 components, single styling approach):** produce a single `docs/design/DESIGN.md`
- **Medium/large repo:** produce a split structure:
```
  docs/design/
    README.md          # entry point: principles + links
    tokens.md          # colors, spacing, typography, radii, shadows
    components.md      # index of components, one-line each + link
    patterns.md        # recurring UI patterns (forms, empty states, errors)
    accessibility.md   # baseline a11y conventions found in code
```

State your decision and reasoning in one sentence before generating files.

## Phase 3 — Generate

For each component, document at **medium depth**:
- Name and file path
- One-line purpose
- Variants (e.g. `variant: primary | secondary | ghost`)
- States (default, hover, focus, disabled, loading, error — only those actually implemented)
- Tokens consumed (colors, spacing, typography that the component pulls from foundations)
- Key props (without dumping the full TypeScript type — focus on design-relevant ones)

Use this template per component:

```markdown
### ComponentName
**Path:** `src/components/...`
**Purpose:** One sentence.
**Variants:** `primary` · `secondary` · `ghost`
**States:** default, hover, focus, disabled
**Tokens used:** `--color-primary`, `--space-md`, `--radius-sm`
**Notes:** Anything notable — a11y handling, composition, gotchas.
```

For tokens, generate tables grouped by category (color, spacing, typography, radii, shadows, motion). Pull values directly from config/CSS — do not approximate.

## Rules

- **Ground every claim in code.** If you can't point to a file, don't write it.
- **Flag inconsistencies** in a `## Observations` section at the end (e.g. "Button uses `--color-primary` but Card uses hardcoded `#3B82F6`"). Don't silently smooth them over.
- **Don't invent principles.** If the codebase has no stated design principles, say so — don't fabricate "clarity over cleverness" style platitudes.
- **Don't write aspirational docs.** Document what *is*, not what *should be*. Aspirational stuff goes in a separate `## Gaps & Recommendations` section.
- **Keep it skimmable.** Tables for tokens, short bullets for components, prose only where it earns its place.

## Deliverables

1. The markdown file(s) under `docs/design/`
2. A short summary in chat: what you found, what structure you chose, what's missing or inconsistent