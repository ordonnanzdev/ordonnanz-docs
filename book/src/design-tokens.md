# Design tokens and theme packs

`ui/tokens/tokens.json` is the single source of truth for colour, type, spacing, radius,
motion, appearance and theme-pack tokens. Run `cargo xtask tokens` after editing it; the
generated `ui/tokens/dist/tokens.css` is drift-checked by `cargo xtask check --strict`.
Existing panel variable names (`--bg`, `--surface`, `--text`, `--font-ui`, `--radius-md`,
`--motion-fast`, ...) remain byte-compatible.

## Theme packs

{{#include media/tokens.html}}

Each entry under `themePacks` has an `appearance` (`light`, `dark` or `system`) and a full
colour set with every semantic key (`bg`, `surface`, `surface-raised`, `border`,
`border-strong`, `text`, `text-muted`, `primary`, `on-primary`, `primary-hover`,
`accent-fill`, `on-accent`, `link`, `selected`, `logo`, `focus-ring`, `danger`, `success`,
`warning`). The generator scopes each pack's palette to its native resolved theme
(`[data-theme-pack="daylight"][data-theme="light"]` etc.) so it never overrides a
system-chosen dark or light appearance; the existing `[data-theme="dark"]` and `:root`
light blocks remain the base palettes. `appearance = system` follows the OS
`prefers-color-scheme` strictly by default; choosing a theme pack in Appearance also applies
its native appearance mode (Light for Daylight/Frost, Dark for Midnight/High contrast,
System for System), and the Appearance selector can override to Light or Dark or return to
System.

Shipped packs:

- `system` — desktop Appearance choice that stores `theme_pack = "system"` and applies no
  pack override, following the OS between the base light (Daylight) and dark (Midnight)
  palettes.
- `daylight` — light default.
- `midnight` — dark navy/gold default.
- `frost` — light translucent skin; opacity/glass values come from the `transparency`
  block (`--transparency-frost-surface`, `--transparency-frost-surface-dark`), with opaque
  fallback when transparency/reduced-transparency is off.
- `high-contrast` — maximum contrast dark pack.

Runtime knobs are generated as CSS custom properties: `--appearance-*`, `--accent-*`,
`--density-*`, `--transparency-*`, and `--motion-reduced`. Components must consume tokens
(no hard-coded colours) and use logical CSS properties for RTL.

The generated stylesheet also owns shared base rules: `color-scheme` follows light/dark
appearance, and scrollbars use a 10px transparent track with a rounded thumb coloured by
`--border-strong` (hover `--text-muted`, active `--text`). The desktop app and panel both
import this sheet, so scrollbars follow every theme pack without per-app overrides; browsers
without `::-webkit-scrollbar` receive the standard `scrollbar-width`/`scrollbar-color`
fallback.

## Authoring a pack

1. Add a pack with all required colour keys and an `appearance`.
2. Add or reuse the entries in `ui/tokens/contrast.json`: AA text pairs require >= 4.5:1,
   non-text boundaries/focus require >= 3:1.
3. Run `cargo test -p xtask generate::tests` (contrast, broken-pair rejection, selectors) and
   `cargo xtask tokens`; commit the regenerated CSS.
4. Check the panel and desktop at representative light/dark/high-contrast and RTL states.
