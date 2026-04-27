# MUI v9 Breaking Changes Checklist

Source: https://mui.com/material-ui/migration/upgrade-to-v9/

## Components

- **ListItemIcon**: default `min-width` changed from `56px` → `36px`. Audit dense `List` layouts; restore old value via theme override if needed:
  ```ts
  components: {
    MuiListItemIcon: { styleOverrides: { root: { minWidth: 56 } } },
  }
  ```
- **Grid**: no longer accepts system props (`m`, `p`, `display`, etc.). Move to `sx`:
  ```diff
  - <Grid container m={2} p={1}>
  + <Grid container sx={{ m: 2, p: 1 }}>
  ```
- **Autocomplete / Select listbox**: right-click on input no longer toggles the listbox. Left-click toggle behavior unchanged.
- **Accordion**: prop signature changes — covered by the `v9.0.0/accordion-props` codemod.

## Icons

- 23 legacy aliases ending in `Outline` removed (duplicates of `Outlined`).
  - Codemod-fixable, or sed:
    ```bash
    grep -rE "@mui/icons-material/[A-Za-z]+Outline\b" src/
    ```
  - Replace `FooOutline` → `FooOutlined`.

## System / styling

- Deprecated APIs from v7 (those that logged console warnings) are removed.
- Internal usage of `process.env.NODE_ENV === 'test'` replaced with feature detection. If tests relied on test-env-only code paths in MUI internals, re-verify.

## Peer dep matrix

| Package               | Min version    |
| --------------------- | -------------- |
| `@mui/material`       | `^9`           |
| `@mui/system`         | `^9`           |
| `@mui/icons-material` | `^9`           |
| `@mui/lab`            | `^9` (if used) |
| `@mui/x-data-grid`    | `^9`           |
| `@mui/x-date-pickers` | `^9`           |
| `@mui/x-charts`       | `^9`           |
| `@mui/x-tree-view`    | `^9`           |
| `react`               | `^18` or `^19` |
| `@emotion/react`      | `^11.11`       |
| `@emotion/styled`     | `^11.11`       |

## Migration order

1. Bump v6 → latest v7 first (Data Grid requires `@mui/material` ≥7.3.0).
2. Resolve any v7 console deprecation warnings.
3. Run `v9.0.0/preset-safe` codemod.
4. Bump to v9 peer deps.
5. Apply manual fixes from this doc.
6. Typecheck → build → test → visual regression.

## Pitfalls

- Mixing v7 and v9 `@mui/*` packages produces obscure type and runtime errors. Bump all in one PR.
- `@mui/lab` releases trail `@mui/material` — confirm v9 of `lab` exists before bumping if used.
- Theme augmentation modules (`declare module '@mui/material/styles'`) may need updates if removed slots change.
