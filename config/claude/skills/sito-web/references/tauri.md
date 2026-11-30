# Tauri apps (tauri-utilities/sito-editor, sito-file-browser, others)

Tauri 2 + React 19 + Vite, Rust edition 2021 in `src-tauri/`. macOS first; keep Windows/Linux branches explicit. Repo-specific policies (e.g. "do not run builds/tests unless authorized", ownership maps `PROJECT_CONTEXT.md`) stay in each repo's CLAUDE.md: read it first.

## Frontend/backend boundary
- UI leaves never call Tauri directly. Native calls go through `@sito/plugin-workspace` (npm; Rust crate `tauri-plugin-sito-workspace` in `tauri-utilities/tauri-plugin-sito-workspace`) or one explicit plugin binding.
- file-browser: all `invoke(...)` live in `src/shared/services/api.ts`, one typed wrapper per command with a comment; features call the wrapper (usually via a manager).
- Commands return structured errors; blocking filesystem work runs off Tauri's async executor; destructive ops need plugin permissions plus UI confirmation.
- Settings declared in sync across TS type, TS defaults and the Rust struct (`#[serde(rename_all = "camelCase", default)]`); TOML files are the source of truth.
- Plugin permissions go in `src-tauri/capabilities/default.json`. Webview network access needs a CSP `connect-src` entry in `tauri.conf.json`; prefer read-only, fail-silent calls with timeout.
- Keep CLI sidecar identifiers (e.g. `sfb`) in step with `tauri.conf.json`.

## Shared libs
`@sito/ui`, `@sito/commands` (hotkeys), `@sito/feature-usage`, `@sito/file-icons`, `@sito/plugin-workspace`: install by exact npm version, no `link:`. Features expose a public API via `index.ts` and never import another feature's internals; `src/shared` only for cross-feature code.

## Terminal/editor specifics (sito-editor)
PTY lives in `src-tauri/src/terminal.rs`; render through `features/terminal/engines.ts` (xterm.js or ghostty-web); never hand-roll emulation or scrape terminal output for agent status. CodeMirror owns editing; never overwrite externally changed files without a conflict flow.

## Commands and build quirks
- Dev: `pnpm tauri dev` (or `pnpm dev` for web only); bundle: `pnpm tauri build`. Rust: `cargo check -q`, `cargo test -q` (use `--manifest-path src-tauri/Cargo.toml` from root). Quiet: `pnpm build 2>&1 | tail -40`.
- `tauri build` refuses plugin npm/crate minor mismatches (`tauri dev` does not): pin both to the same version.
- CI pins Rust 1.99.1 (1.100 + tauri-build fails "Is a directory (os error 21)").
- macOS notifications only show in the bundled app, not `tauri dev`.
- GitHub macOS runners often fail to acquire: rerun the job. Test CI with `gh1 workflow run "Build macOS" --ref <branch>`.
- Patched deps live in `patches/` (pnpm patch); keep them when upgrading.
- Cleanup after work: delete `node_modules` and `src-tauri/target` (see workspace CLAUDE.md).
