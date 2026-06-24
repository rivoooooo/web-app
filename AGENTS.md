# Pinterest Design System Reference

A comprehensive Markdown document (`DESIGN.md`) documenting Pinterest's marketing-surface visual design system — colors, typography, shapes, components, layout, and elevation. No code, no build system, no packages.

## Project

- **File:** `DESIGN.md` (~29 KB) — the sole meaningful file.
- **Stack:** Plain Markdown. No languages, frameworks, or dependencies.
- **Purpose:** Design reference for Pinterest's chrome (colors, typography, radius tokens, component specs) covering home, search results, and `create.pinterest.com` surfaces.
- **`.reasonix/`:** Contains session metadata (auto-generated `.json` files). Ignore during normal work.

## Commands

- **Preview Markdown:** `npx @squoosh/cli` is *not* needed. Use any Markdown renderer (VS Code preview, `glow`, `marked` CLI).
- No build, test, lint, or format commands exist.

## Architecture

A single flat document organized by topic:

| Section | Lines | What it covers |
|---|---|---|
| Overview | 1–17 | Design philosophy, key characteristics, shape geometry |
| Colors | 19–58 | Brand, surface, text, semantic, editorial tokens with hex values |
| Typography | 60–88 | Pin Sans font stack, size/weight/leading table, principles |
| Layout | 90–104 | Spacing system (8px base), grid/container, whitespace philosophy |
| Elevation & Depth | 106–121 | Shadow levels (flat, hairline, modal scrim, hover) |
| Shapes | 123–141 | Border radius scale (16px, 32px, pill), photography geometry |
| Components | 143–end | Buttons, chips, inputs, modal, nav, pin card, search bar specs |

## Conventions

- **Token references** use `{category.token}` notation (e.g. `{colors.primary}`, `{rounded.md}`, `{typography.body-md}`). Keep this consistent if adding new spec content.
- **Component specs** follow a `**`component-name`**` heading, then list properties (background, text, type, padding, height, rounded) in sentence form.
- **Hover states are intentionally undocumented** per system policy — only Default and Active/Pressed states are spec'd.
- **Tables** are used for scales (typography hierarchy, radius tokens, elevation levels) — keep them pipe-aligned for readability.
- Don't add code snippets, CSS, or implementation details. This is a pure design reference.
- Hex colors always lowercase, e.g. `#e60023` not `#E60023`.

## Notes

(Add quick notes here — anything worth remembering across sessions.)
