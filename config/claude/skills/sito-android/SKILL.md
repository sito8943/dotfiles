---
name: sito-android
description: Shared conventions for the user's sito Kotlin/Compose Android apps (SitoNotas, FocusHabit, SitoWallet, SitoChat, SitoFileRemote) and the SitoKit library; use when changing code, Room schema, Gradle or UI in them.
---

# sito Android apps (`~/Documents/sito-app/mobile/`)

Apps: SitoNotas, FocusHabit, SitoWallet (Room + SitoKit), SitoChat, SitoFileRemote (no Room, no kit). Library: SitoKit.
**Where an app differs, that repo's CLAUDE.md/AGENTS.md wins.** Full rules: `SitoWallet/ARCHITECTURE_RULES.md` (Spanish; SitoChat's is the base).

## Stack (same in all)
Kotlin 2.3.x, AGP 9.x, KSP, Java 17, Compose BOM + Material3, minSdk 26 / target 36 / compile 37, one Gradle module `:app`. Room + DataStore in Notas/FocusHabit/Wallet. Check the repo's `libs.versions.toml` for exact versions.

## Before editing
- Read the repo's PROJECT_CONTEXT/ARCHITECTURE_RULES (on demand), the product spec (web/RN app; Wallet: `../SitoWalletReactNative`, Notas: `../../apps/notes`), the backend contract (`../../servers/<x>`), and the real code path.
- Spec looks buggy: say so before "fixing". Never invent backend URLs, DTOs, endpoints, retries, ordering. Missing contract: stop at an "unconfigured" state and ask.
- Check `git status` first; foreign changes: ask. Never overwrite/discard work. Don't reinvent existing conventions.
- Unknown project/flow: say exactly `No conozco este proyecto lo estudio primero?`
- Never read: `build/`, `.gradle/`, `.kotlin/`, `dist/`, `*.apk`, `*.jks`, `keystore.properties`, `local.properties`, `gradle/wrapper`, images.

## Execution policy
- SitoChat and SitoFileRemote (AGENTS.md): do NOT run Gradle, tests, builds, lint, emulators or scripts. Give the developer the exact command and wait for the output; if something breaks, stop and ask what happened.
- Wallet: don't run scripts (`tools/cuadre.py`) unless asked. Notas/FocusHabit/Wallet: running Gradle is fine.

## Architecture
- Manual DI: `core/di/AppContainer` is the only dependency root. No Hilt, no Retrofit, no extra libs without a concrete documented reason (OkHttp + kotlinx-serialization suffice). Charts via `Canvas`.
- Layers: `core/data` = only layer touching Room; HTTP only via kit `RestClient` (and app ImageLoader/RealtimeClient); `core/sync` orchestrates, knows no screens; `feature/<x>` owns its UI, actions and `UiState`; `MainActivity` is just the composition root.
- Room is local truth: UI observes DAO `Flow`s through repositories; no in-memory cache on top; composables never touch DAOs. Server wins for synced ids/timestamps/order.
- Local `id` != `remoteId`; PATCH/DELETE use `remoteId`; soft delete (`deleted_at`) until remote DELETE is confirmed. Never fake a push the server did not confirm. DTOs map to domain before UI.
- Fail explicitly: network/auth/parse/write failures become visible state; no swallowed exceptions, no dropped drafts.
- No destructive migrations: `fallbackToDestructiveMigration` forbidden; every schema change = `Migration` + test; schema exported to `app/schemas/` and committed.

## State and Compose
- State down, events up: immutable `StateFlow` in a `ViewModel`; reusable composables take values + callbacks, never a ViewModel.
- UI tiers (Wallet; use where present): `ui/foundations` raw tokens, `ui/elements` thin primitives, `ui/patterns` stateless compositions, `ui/templates` page scaffolds.
- Read colours/shapes/type from `MaterialTheme` (no hard-coded brand colours in kit code). Same setting looks the same in every app (see `references/sitokit.md`).

## i18n
User-facing text in `res/values` (English) + `res/values-es` (Spanish); never hard-code strings. Kit strings are `kit_*`.

## SitoKit (`../SitoKit`, composite build, not published)
Network, auth session, sync-core, settings/sign-in UI. Auth, HTTP client, sync coordinator and settings cells are changed THERE, not copied into apps. Only code identical in >=2 apps belongs in the kit. After a kit change, build and test every app that uses it (Notas, FocusHabit, Wallet) before merging. Details: `references/sitokit.md`.

## Security
No credentials/tokens/keystores/`local.properties`/`*.jks` in Git. Never log tokens, auth material or user content (note text, amounts, descriptions). TLS in prod; cleartext only in the debug manifest. Tokens only Keystore-encrypted. End the session only when the server rejects the refresh token (`RefreshOutcome.REJECTED`), never on network/5xx. Wallet disables backup (financial data); SitoFileRemote `allowBackup=false`.

## Money (SitoWallet)
Amounts are `Double` (RN/backend compat): never compare with `==`; round only when formatting; sum in SQL `SUM` or `BigDecimal`, not in a `Double` loop.

## Gradle (quiet, narrow)
- Compile: `./gradlew :app:compileDebugKotlin -q 2>&1 | tail -40`
- Debug APK: `./gradlew :app:assembleDebug -q 2>&1 | tail -40`
- Tests: `./gradlew :app:testDebugUnitTest -q 2>&1 | tail -40`
- One test: `./gradlew :app:testDebugUnitTest --tests "dev.sito8943.<app>.<Class>" -q 2>&1 | tail -40`
- FocusHabit only: `./gradlew dist` builds signed minified APK to `dist/FocusHabit-<version>.apk` (gitignored). Notas/Wallet `dist/` holds APKs but no Gradle `dist` task; check the repo.
- Use the narrowest command that covers the change.
