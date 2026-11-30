# @sito/ui (npm, `lib/ui`; used by about 12 apps)

Source of truth for the lib itself: `/Users/sito8943/Documents/sito-app/lib/ui/ARCHITECTURE_RULES.md` (read before changing lib/ui). Consumers install from npm by exact version; never `link:` (type-check/dedupe breakage). Fresh releases may need `minimumReleaseAgeExclude` in the app's `pnpm-workspace.yaml`.

## Layering (downward dependencies only)
`apps/tools -> @sito/dashboard-app -> @sito/dashboard -> @sito/ui`. `@sito/ui` never imports dashboard libs or app code. Workflows (FormDialog, ConfirmationDialog, Page, tables) belong in the upper layers, not in ui.

## What it provides (primitives)
`Button`, `IconButton`, `Spinner`, `Dialog`, `DialogActions`, `ContextMenu*`, `useDialog`, `ToastProvider`/`useToast`. Headless-first: behavior, a11y and stable DOM hooks, no product wording, no required providers (router, i18n, query, storage). Reuse these before creating new primitives; app-specific compositions stay local.

## Styling and tokens
- Package CSS is plain CSS; public entrypoints `@sito/ui/styles.css` and `@sito/ui/theme.css`. No Tailwind/CSS-in-JS in the lib.
- Tokens are `--sito-ui-{color,space,size,radius,border,shadow,font,motion}-*`; override at `:root`, app root or theme scope. Public class hooks use `sito-ui-*` prefix plus `data-*` attributes.
- In Tailwind apps import `@sito/ui` into a lower cascade layer (portfolio: `components.sito-ui` sub-layer) so app component classes win; do not move it out. Unlayered global CSS beats Tailwind utilities: keep element defaults in `@layer base`.
- Hover/`:active` rules match only `:enabled` buttons; anchors styled as buttons use `a.sito-ui-button` rules in the app CSS.

## Usage preferences (from user QA)
- Every button has a surface: `Button color="primary" variant="submit"` (filled) or `variant="outlined"`; the default text variant reads as plain text. Do not repeat the same text in a heading and its button.
- No colored side borders on cards/rows (use a dot + colored label); prefer a clickable card over an extra action button.
- Smooth motion: use motion tokens, ease state changes, rotate chevrons instead of swapping glyphs, honor reduced motion.

## Releasing lib/ui
Start from updated main; branch named by version; PR only bumps `version` (edit by hand) and renames `## Unreleased` in `changelog.md`; merge with `--merge --delete-branch`; maintainer runs `npm publish --access public`. Details in the workspace CLAUDE.md.
