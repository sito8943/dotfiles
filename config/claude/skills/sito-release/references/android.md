# Android release (mobile/SitoWallet)

Evidence: `mobile/SitoWallet` git history (`chore(release): 0.2.2`), `README.md`.

## Version bump
In `app/build.gradle.kts` (`defaultConfig`): increment BOTH
- `versionCode` by 1 (integer, e.g. 22 -> 23; Play/installs require monotonic increase)
- `versionName = "X.Y.Z"` (matches the branch/changelog)
The release commit touches only `CHANGELOG.md` + `app/build.gradle.kts`.

## Branch and changelog
Branch `release/X.Y.Z`; PR merged with `--merge --delete-branch` (PRs #7, #8 pattern). `CHANGELOG.md` has no Unreleased section: add `## X.Y.Z` on top with one line per commit: `` - `hash` type(scope): subject ``.

## Build the APK
```bash
./gradlew :app:assembleRelease     # R8-minified; needs keystore.properties + sitowallet-release.jks (untracked, never commit)
```
Copy the signed APK to `dist/SitoWallet-X.Y.Z.apk` (`dist/` is untracked; one APK per version is kept there). Debug build: `./gradlew :app:assembleDebug -q 2>&1 | tail -40` (separate `applicationId`, label "SitoWallet Dev").
If the repo's CLAUDE.md/AGENTS.md says otherwise (output path, signing), follow it. Release builds always use fixed HTTPS.

## After
Cleanup per SKILL.md step 13; delete `build/`, `app/build/`, `.gradle/`, `.kotlin/` (not `dist/` APKs the user keeps, not `*.jks`/`keystore.properties`).
