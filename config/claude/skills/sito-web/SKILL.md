---
name: sito-web
description: Use when writing or changing code in the user's sito React/Vite/Tauri web apps (wallet, notes, period-calendar, deck web, portfolio, wordle, sito-editor, sito-file-browser, lib/ui) to apply shared conventions.
---

# sito-web: shared conventions for sito React apps

Applies to repos under `/Users/sito8943/Documents/sito-app`. The repo's own CLAUDE.md/AGENTS.md/ARCHITECTURE_RULES.md **always wins** on conflict; this skill only holds what is common.

## 0. Detect the stack first

Read the repo `package.json` and load ONLY the matching reference:
- `@sito/dashboard-app` (wallet, period-calendar, simutrans-panel-web, sito-compras/web): read `references/dashboard-app.md`.
- `@sito/ui` (about 12 apps; layering, tokens, Button/Dialog/etc.): read `references/sito-ui.md`.
- `@tauri-apps/*` or `src-tauri/` (tauri-utilities/*): read `references/tauri.md`.
- None of these (e.g. wordle-clone uses an old `@sito/ui`, own components): skip references.

## 1. Structure

- One component per file (`Something.tsx`), one hook per file (`useSomething.ts`).
- Siblings of that component/hook: `utils.ts` (helpers), `constants.ts`, `types.ts` (types/interfaces only), `index.ts` (public exports). Never declare reusable helpers/constants/types inside the component file.
- When a component grows, give it its own folder and keep existing imports working by re-exporting from `index.ts`.
- Move files first, improve second: do not mix a file move with a behavior or visual change.
- Reuse `@sito/*` components/hooks (and sibling projects' code) before hand-rolling.
- Folder layout differs per repo (`src/{views,layouts,providers,lib}` vs feature-sliced `src/{app,features,shared}`): repo CLAUDE.md wins; do not pick one.

## 2. Architecture

- Context + Provider with a typed access hook; no prop-drilling; no business logic in presentational components.
- Manager classes encapsulate domain operations and are exposed through providers, not global singletons. Side effects live in managers/providers/hooks, not UI leaves.
- Explicit typed domain models; validate external data (API, storage, imported JSON) before use.
- Server state through React Query hooks (keys centralized); components never fetch directly.
- Exceptions to these rules must be documented in the PR.

## 3. Routes and i18n (central)

- Routes only from one central file (`src/lib/routes.ts` or `shared/config/routes.ts`), `as const` objects plus helper fns for dynamic routes and query keys. Never hardcode paths in `navigate`, `<Link>`, `<Route>`, menus.
- All user-facing strings via i18n resources in `src/lang` (or the repo's i18n folder); add keys to every language the repo ships; never `t("key", { defaultValue })` in TSX; never hardcode or concatenate texts.

## 4. Styling

- Tailwind 4 + semantic tokens (theme variables in one tokens file such as `variables.css`/`global.css`/`theme.css`); never raw palette colors (`bg-red-500`); reuse tokens, add new ones to the tokens file.
- Most Tailwind repos: avoid long utility chains in JSX; use a sibling `styles.css` with semantic class names, `@reference` to the tokens file and `@apply`; states via modifier classes or data attributes.
- Exact approach differs (wallet allows some inline utilities, portfolio/deck/notes forbid them, file-browser and sito-editor use plain CSS, no Tailwind): repo CLAUDE.md wins.
- New UI should animate smoothly (fade/ease via motion tokens) and respect `prefers-reduced-motion` (`motion-reduce:` fallback).
- Adding or changing a card, tile, panel, list or grid of them: read `references/cards.md` (7 UI rules: no box around a flat list, padding ≥ radius, concentric radii, microcopy under CTAs, truth instead of zeros, table vs cards).

## 5. Icons and types

- Icons: FontAwesome only (`@fortawesome/react-fontawesome`), one import name per glyph; no emojis or Unicode glyphs in JSX.
- TypeScript strict; never `any`; types in `types.ts`; always pass generics where a lib needs them.

## 6. Feature usage

- Where `@sito/feature-usage` is installed (check `package.json`; today: wallet, notes, period-calendar, deck server, file-browser, sito-editor): count EVERY user-facing action from day one (not only pages, menus, settings): opens, previews, tabs, navigation, drags.

## 7. Before commit and commands

- Run Prettier (`pnpm format`) BEFORE `git add` (some pre-commit hooks format after staging), then lint (oxlint with `--max-warnings 0` in most repos; eslint in period-calendar, wordle, file-browser) and the build.
- Keep output quiet: `pnpm build 2>&1 | tail -40`, `pnpm lint 2>&1 | tail -40`, `pnpm test --reporter=dot`, single test `pnpm exec vitest run --reporter=dot path/to/file.test.tsx`.
- Add/update tests next to changed code. Check the repo's package manager (pnpm in most; npm in wordle and file-browser).
- Commits: semantic; releases follow the workspace `/Users/sito8943/Documents/sito-app/CLAUDE.md` (version branch, CHANGELOG with hashes, merge not squash).
- Never read: `node_modules`, `dist`, `coverage`, lockfiles, `.env*`, `.firebase`, `test-results`, `playwright-report`.
