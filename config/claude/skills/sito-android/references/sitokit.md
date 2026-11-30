# SitoKit reference

Path `mobile/SitoKit`, package `dev.sito8943.kit.*`, coords `dev.sito8943.kit:<module>`. Consumed via `includeBuild("../SitoKit")` in the app's `settings.gradle.kts` + `libs.sitokit.*` in `libs.versions.toml` (version is informative). Own `local.properties` with `sdk.dir` needed.

## Modules
- `network`: `RestClient` (get/post/patch/delete, `postForUnit`, raw-body and multipart variants, `send(path, HttpMethod)`), `AuthTokenSupplier`, `RefreshOutcome`, `ApiException`, `NetworkException`.
- `auth`: `AuthSession`, `SessionStore`, `AndroidKeystoreSessionStore(context, json, preferencesName, keyAlias)`, `SessionRepository` (`userId: StateFlow<Long?>`), `AuthApi`, `AuthViewModel` + `AuthUiState`, `PasswordChange`.
- `sync-core`: `SyncCoordinator<R>`, `SyncStatus`, `PendingChanges`, `AccountGuard`, `AccountSwitchPendingException`, `VersionClock`.
- `ui`: settings cells (`SettingsSection/Row/LinkRow/ToggleRow/ValueRow/ActionRow/DestructiveRow/ChoiceRow/SegmentedRow/Note`), `AccountSection`, `SyncSection`, `SecuritySection`, `AuthScreen`, `AccountSwitchDialog`, `KitTextField`.
- Dependencies: `ui` -> `auth`, `sync-core` -> `network`. Wallet uses network/auth/ui (no sync-core); Notas and FocusHabit use all four. SitoChat/SitoFileRemote do not use the kit.

## Stays in each app
Room entities/DAOs, sync engines (push/pull, DTOs, endpoints), `AppContainer`, themes, product screens. Wallet's `core/sync` push is wallet-owned.

## Kit rules
- Only code that is the same in >=2 apps goes in. New dependency needs a concrete reason (OkHttp + kotlinx-serialization, no Retrofit/Hilt).
- Never change a default an installed app depends on: session prefs file name and Keystore alias are parameters so each app keeps its own.
- Refresh is single-flight; session ends only on `RefreshOutcome.REJECTED`.
- DTOs mirror the sito-auth contract (`servers/auth`); don't invent fields.
- UI uses `MaterialTheme` only; strings in `res/values` + `res/values-es`, named `kit_*`. An app overrides a string by defining the same name; it must override every `kit_*` in `values`, `values-en` and `values-es` (a Spanish phone picks the kit's `values-es` before the app's `values`).
- Choice rows: 2-3 short options (theme, language, week start) -> `SettingsSegmentedRow`; longer lists/labels -> `SettingsChoiceRow` (radios) or a dialog.
- Never commit `local.properties`, keystores, credentials.

## Verify
In SitoKit: `./gradlew test assembleDebug -q 2>&1 | tail -40`, then in each of SitoNotas, FocusHabit, SitoWallet: `./gradlew :app:testDebugUnitTest :app:assembleDebug -q 2>&1 | tail -40`. Bump/merge all together (README "Rule").
