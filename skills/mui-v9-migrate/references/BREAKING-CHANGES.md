# MUI v9 Breaking Changes Checklist

Source: https://mui.com/material-ui/migration/upgrade-to-v9/

Most of these are auto-fixed by `npx @mui/codemod@latest v9.0.0/preset-safe <path>`. Items marked **manual** need human review.

## Browser support

Targets bumped — drop polyfills tied to old browsers.

- Chrome 117+ (was 109)
- Edge 121+
- Firefox 121+ (was 115)
- Safari 17.0+ (was 15.4)

## Migration order

1. v6 → latest v7 first (Data Grid needs `@mui/material` ≥7.3.0).
2. Resolve every v7 console deprecation warning.
3. Run `v9.0.0/preset-safe` codemod, commit.
4. Run per-component codemods, one commit each.
5. Bump peer deps to v9 (table below).
6. Manual fixes from this doc.
7. Typecheck → build → test → visual regression.

## Component API changes

### Autocomplete

- Right-click on input no longer toggles listbox (left-click unchanged). **manual** if you rely on right-click.
- `freeSolo` type widening: `getOptionLabel` and `isOptionEqualToValue` now accept raw `string`. Update generic type guards. **manual**.

### Backdrop

- Default `aria-hidden="true"` removed. Add it explicitly if your a11y tests asserted on it. **manual**.

### ButtonBase / Button family

- Enter/Spacebar activation now bubbles as `MouseEvent` (was `KeyboardEvent`). Update event-type narrowing. **manual**.
- Disabled non-native buttons no longer fire event handlers.
- New `nativeButton` prop required when replacing native `<button>`.
- Affects: Button, Fab, IconButton, ListItemButton, MenuItem, StepButton, Tab, ToggleButton, AccordionSummary, BottomNavigationAction, CardActionArea, TableSortLabel, PaginationItem.

### Dialog / Modal

- `disableEscapeKeyDown` removed. Use `reason` arg in `onClose`:
  ```tsx
  onClose={(_, reason) => { if (reason !== 'escapeKeyDown') close(); }}
  ```

### GridLegacy → Grid v2

- `GridLegacy` removed entirely.
- `item` prop gone.
- `xs`/`sm`/`md`/`lg`/`xl` → single `size` prop:
  ```diff
  - <Grid item xs={12} md={6}>
  + <Grid size={{ xs: 12, md: 6 }}>
  ```

### List

- `ListItemIcon` default `min-width` 56 → 36px. Restore via theme if needed:

  ```ts
  createTheme({
    components: {
      MuiListItemIcon: { styleOverrides: { root: { minWidth: 56 } } },
    },
  });
  ```

### Material icons

- 23 legacy `*Outline` aliases removed → use `*Outlined`. Examples: `InfoOutline` → `InfoOutlined`, `DeleteOutline` → `DeleteOutlined`.
- Sweep:
  ```bash
  grep -rE "@mui/icons-material/[A-Za-z]+Outline\b" src/
  ```

### Menu / MenuList

- `tabindex` updates dynamically during keyboard navigation.
- `MenuList` `autoFocus` no longer sets `tabindex="0"`.
- `MenuItem` requires a `Menu` or `MenuList` parent (throws otherwise).
- Keyboard navigation now traverses through `React.Fragment` children.

### Slider

- Pointer events instead of mouse events. `onMouseDown` → `onPointerDown`. **manual** for any drag handlers.

### Stepper / Step / StepButton

- `Stepper` renders `<ol>` (was `<div>`).
- `Step` renders `<li>` (was `<div>`). CSS targeting `div` selectors will break. **manual**.
- Roving tabindex keyboard nav added.
- `aria-selected` replaces `aria-current` on `StepButton`.

### TablePagination

- Numbers formatted via `Intl.NumberFormat` by locale (e.g. `103,177` in `en-US`). Snapshot tests will diff. **manual**.

### Tabs

- Tabs rendered outside a `Tabs` parent now throw.
- `tabindex` updates dynamically.

### TextField

- `<TextField select />` renders `<div>` (was native `<label>`). Selectors using `label[for]` break. **manual**.

## Slots / props rename (widespread)

`components` → `slots`, `componentsProps` → `slotProps`. Component-specific overrides (e.g. `BackdropComponent`, `TransitionComponent`) → `slots.componentName`.

Affected: Accordion, Alert, Avatar, AvatarGroup, Autocomplete, Backdrop, Badge, Checkbox, Dialog, Drawer, FilledInput, Input, InputBase, ListItem, ListItemText, Menu, MobileStepper, Modal, OutlinedInput, Popper, Popover, Radio, Rating, Select, Slider, Snackbar, SpeedDial, Switch, SwipeableDrawer, TablePagination, Tabs, TextField, Tooltip.

Input-related:

- `inputProps` → `slotProps.input` (or `slotProps.htmlInput`).
- `inputRef` → `slotProps.input.ref`.
- Affects Checkbox, Radio, Switch, TextField.

## Theme / styling

- `MuiTouchRipple` removed from theme component types — use global CSS instead. **manual**.
- For internal slots, use parent component overrides instead of styling private classes.
- jsdom/test detection: internal `process.env.NODE_ENV === 'test'` replaced with feature detection / UA sniffing. Re-verify any test shims.

## System props removed

Removed from: Box, DialogContentText, Grid, Link, Stack, Typography, TimelineContent, TimelineOppositeContent.

```diff
- <Box mt={2} p={1}>
+ <Box sx={{ mt: 2, p: 1 }}>
```

Side effect (the actual reason): `color` and similar props are now forwarded to the DOM correctly instead of being consumed.

## CSS class collapses

Compound classes flattened into combined selectors. Update any custom CSS targeting these.

- `contentGutters` → `.gutters.content`
- `standardSuccess` → `.standard.colorSuccess`
- `textPrimary` → `.text.colorPrimary`
- Same pattern across: Button, ButtonGroup, Chip, CircularProgress, Dialog, Divider, LinearProgress, PaginationItem, Slider, StepConnector, TableSortLabel, Tab, ToggleButtonGroup.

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

## Pitfalls

- Mixing v7 and v9 `@mui/*` packages produces obscure type/runtime errors. Bump all in one PR.
- `@mui/lab` releases trail `@mui/material` — confirm v9 of `lab` exists before bumping if used.
- Theme augmentation modules (`declare module '@mui/material/styles'`) may need updates if removed slots changed.
- Snapshot/visual tests will diff on: number formatting (TablePagination), `<TextField select />` markup, Stepper `<ol>/<li>`, ListItemIcon spacing.
