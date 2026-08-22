# Leja Brand Design

This folder is an orientation note only. It is not a token source, not a component
library, and not a second design-system configuration.

## Canonical Source

Leja uses one design system:

- `packages/ui/src/theme/index.css` imports the shared theme stack.
- `packages/ui/src/theme/tokens.css` defines base Leja tokens for Tailwind.
- `packages/ui/src/theme/light.css` and `packages/ui/src/theme/dark.css` define
  the semantic shadcn theme variables.
- `packages/ui/src/theme/brand-*.css` contains the small per-app semantic
  overrides allowed by the app shell.
- `@leja/ui` owns shared shadcn primitives, utilities, and reusable UI.

Frontend apps must import the shared theme from `@leja/ui`. They must not import
files from `.brand-design`.

## Boundaries

- Do not add token files here.
- Do not add app-specific design-system folders here.
- Do not add nested README, SPEC, or generated visual-spec files here.
- Do not restore retired backup brand systems as separate palettes.
- Do not create local `components/ui` folders in apps.
- Do not hardcode design tokens in app CSS or components.

## Product Rule

Leja is one residential ecosystem operating system. Web, Professional, Resident,
and Admin can have app-shell defaults, but they all draw from the same shared
theme and component system.

When a future visual decision is needed, update `packages/ui/src/theme` and the
relevant shared component in `@leja/ui`, then keep this folder as guidance only.
