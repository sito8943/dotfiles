---
name: sito-release
description: Use when asked to release, version, publish or cut a release of a sito-app project (npm lib, web app, Tauri app, Android app, server); encodes the branch, changelog, PR-merge and cleanup routine.
---

# sito-release

Workspace: `/Users/sito8943/Documents/sito-app`. Per-repo differences: check the repo's `CLAUDE.md`/`AGENTS.md`. Never release without the user asking.

## Checklist

1. **Account**: `gh1` = personal (sito8943 repos), `gh` = work. Verify with `gh auth status`; switch if wrong.
2. **Start from fresh main** (never from a feature/release branch):
   `git fetch origin && git checkout main && git pull --ff-only origin main`
3. **Pick the version** (semver; fix = patch, feature = minor). Last tag/version: `git describe --tags --abbrev=0` or `package.json`.
4. **Branch named after the version**. Naming varies by repo; mirror `git branch -r`:
   - libs (`lib/ui`, `lib/-sito-dashboard-app`), `sito-editor`: `0.12.1` (bare)
   - `sito-presentation-deck`: `chore/release-X.Y.Z`; `SitoWallet` (Android): `release/X.Y.Z`
5. **Changelog** (`CHANGELOG.md`; `changelog.md` in lib/ui):
   - rename `## Unreleased` to `## X.Y.Z - YYYY-MM-DD` (lib/ui) / `## [X.Y.Z] - date` (dashboard-app, deck, Keep a Changelog) / `## [X.Y.Z]` (sito-editor).
   - SitoWallet: no Unreleased; add `## X.Y.Z` listing `` `hash` type(scope): subject ``.
   - Entries end with the commit hash, e.g. `(b1ae7d60)` or `` (`3fa350b`) ``: get them with `git log --oneline <prev>..HEAD`.
   - Match the repo's language (deck: Spanish; others English).
6. **Bump the version by hand** (edit the `"version"` line; `npm pkg set` re-sorts keys). Files per type are in the reference:
   npm libs/deck: `package.json`; Tauri: `package.json` + `src-tauri/Cargo.toml` + `Cargo.lock` + `tauri.conf.json`; Android: `app/build.gradle.kts`.
   Deck also adds release notes in `apps/web/src/lang/{en,es,ca}/releases.ts`.
7. **Checks before the PR**: repo's build/lint/format (`pnpm build`, `pnpm lint`, `pnpm format:check`; Prettier/husky repos reject unformatted files, so run `pnpm format` on touched files incl. CHANGELOG/CLAUDE.md). Deck: `pnpm e2e:deploy` first (CI doesn't run e2e; no deploy on red).
8. **Last commit**: `chore(release): X.Y.Z` (only version + changelog files). Semantic commits earlier. Ending lines per the session's attribution reminder.
9. **Push + PR**: `git push -u origin <branch>`, `gh pr create` (title `chore(release): X.Y.Z`).
10. **Wait for green checks**: `gh pr checks <n> --watch`. Fix format/lint failures; do not merge red.
11. **Merge**: `gh pr merge <n> --merge --delete-branch` (NEVER `--squash`/`--rebase`).
12. **Publish/ship** from updated main (`git checkout main && git fetch -p && git pull --ff-only`), by type:
    - npm lib: `references/npm.md`
    - Tauri app (+ Homebrew): `references/tauri-homebrew.md`
    - Android: `references/android.md`
    - Web/server deploy: `references/deploy.md`
13. **Clean up** (order matters): `git checkout main`, `git fetch -p`, `git pull --ff-only`, run the repo's build to confirm main compiles (`cargo build` for Rust crates), then delete `node_modules`, `target/`, `src-tauri/target`, unversioned `dist`/`build`, `.DS_Store`, scratch files. Do NOT delete `dist` if versioned (e.g. `lib/sito-file-icons`) or anything another job is using. Delete the merged local branch.

## Notes
- Some repos (sito-editor) forbid running builds/installs without explicit authorization: check `AGENTS.md`; if so, give the commands instead.
- Publishing, deploys, pushing tags: confirm with the user first if not explicitly requested.
