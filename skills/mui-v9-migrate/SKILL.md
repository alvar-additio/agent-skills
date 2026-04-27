---
name: mui-v9-migrate
description: Use when upgrading a Material UI v7 (or v6) project to v9, including dependency bumps, codemods, and manual breaking-change fixes across @mui/material, @mui/system, @mui/icons-material, and @mui/x-* packages. Trigger keywords - mui v9, material-ui v9, upgrade mui, migrate mui, @mui/material upgrade.
license: MIT
---

# Material UI v7 → v9 Migration

MUI jumped v7 → v9 (no v8). Official guide is the source of truth:
https://mui.com/material-ui/migration/upgrade-to-v9/

For `@mui/x-*` (Data Grid, Date Pickers): https://mui.com/x/migration/migration-data-grid-v8/

## Workflow

1. **Audit current setup**
   - Read `package.json`. List all `@mui/*` packages and versions.
   - If on v6 or earlier: upgrade to v7.x first (Data Grid requires `@mui/material` ≥7.3.0). Then proceed to v9.
   - Locate theme provider, custom theme, and any `styled`/`sx` usage hot spots.

2. **Run codemods**
   - Run the safe preset:
     ```bash
     npx @mui/codemod@latest v9.0.0/preset-safe <path>
     ```
   - Per-component codemods as needed (e.g. `v9.0.0/accordion-props`).
   - Inspect each diff before committing.

3. **Apply manual breaking changes**
   See `references/BREAKING-CHANGES.md` for the full list. Highlights:
   - `ListItemIcon` default `min-width` 56px → 36px. Audit list layouts.
   - Removed legacy `*Outline` icon aliases — switch to `*Outlined` counterparts.
   - `Grid` component no longer accepts system props — move to `sx`.
   - Deprecated APIs removed (those flagged in v7 console warnings).
   - Listbox: right-click no longer toggles input (left-click still does).
   - Internal `process.env.NODE_ENV === 'test'` checks replaced — verify any test env shims still apply.

4. **Update dependencies**

   ```bash
   # core
   bun add @mui/material@^9 @mui/system@^9 @mui/icons-material@^9
   # x packages (if used)
   bun add @mui/x-data-grid@^9 @mui/x-date-pickers@^9 @mui/x-charts@^9 @mui/x-tree-view@^9
   ```

   Match the user's package manager (npm/yarn/pnpm/bun).

5. **Validate**
   - Typecheck (`tsc --noEmit`).
   - Build the app.
   - Run unit + integration tests.
   - Smoke-test theming, dense lists, Grid layouts, Accordions, icons.
   - If a visual regression suite exists, run it — bundle is ~3% smaller, but spacing/icon shifts are likely.

## See also

- `references/BREAKING-CHANGES.md` — checklist of every breaking change.
