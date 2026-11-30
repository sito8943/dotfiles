# Tauri release + Homebrew tap

Evidence: `tauri-utilities/sito-editor`, `sito-file-browser`, `sito-wireguard-vpn`, `tauri-utilities/homebrew-tap` (repo `sito8943/homebrew-tap`).

## Version bump (one release commit, as in `chore(release): 0.9.0`)
Edit by hand: `package.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` (the app's own `[[package]]` entry), `src-tauri/tauri.conf.json`, plus `CHANGELOG.md` (`## [X.Y.Z]`, hashes in backticks, sections Added/Changed/Fixed).
Branch is the bare version (`0.9.0`); PR merged with `--merge --delete-branch`.
Gotcha (broke 0.8.0): npm and Rust versions of Tauri plugins must match, or the macOS build fails and ships no DMG. Check before tagging.

## Ship
1. After merge: `git checkout main && git pull --ff-only`.
2. Create a GitHub Release with tag `vX.Y.Z` (`gh release create vX.Y.Z --title vX.Y.Z --notes-from-tag` or notes from CHANGELOG). Tag must start with `v`.
3. Publishing the release triggers `.github/workflows/build-macos.yml`: builds unsigned arm64 + Intel `.dmg` and attaches them (`Sito.Editor_X.Y.Z_{aarch64,x64}.dmg`). Not run on push/PR.
4. `.github/workflows/update-homebrew-cask.yml` regenerates the cask (version + sha256) and pushes to `sito8943/homebrew-tap` (`Casks/<name>.rb`, commit `<name> X.Y.Z`). Do not edit casks by hand ("auto-generated"). `homebrew/sito-editor.rb` in the app repo is only a template.
5. Verify: `gh run list --limit 5`, `gh release view vX.Y.Z`, then `brew update && brew info --cask sito8943/tap/<name>`.

## Notes
- Apps are unsigned: users run `xattr -dr com.apple.quarantine "/Applications/<App>.app"` (Homebrew 6 removed `--no-quarantine`). New cask also needs a README row in homebrew-tap.
- Tauri apps are `private` (no npm publish).
- sito-editor policy: do not run builds/installs without authorization; give commands.
