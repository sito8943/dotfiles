# @sito/dashboard-app (wallet, period-calendar, simutrans-panel-web, sito-compras/web)

Libs: `@sito/dashboard` (Table, inputs, Button) + `@sito/dashboard-app` (providers, Page, dialogs, hooks, clients). Browser only, never SSR.

**Mandatory before writing code or plans on tables, forms, layout, theme or translations:** read `/Users/sito8943/Documents/sito-app/apps/shared-docs/SUMMARY.md` (about 100 lines, has hard rules, provider order, Table/hooks/clients/i18n/theme). Open the full `shared-docs/*` (usage-guide, table-guide, table-state, style-customization, translations-reference, `app/*`) only when the summary points there. Summary wins over older references.

## Key rules
- Import only from `@sito/dashboard-app` / `@sito/dashboard`; never internal paths (check: `rg "@sito/dashboard-app/src/" src`).
- Pass generics (`Page<ProductDto>`, `PrettyGrid<T>`); no `any`; DTOs extend base DTOs (`Table<TRow>`: `TRow extends BaseDto`; update DTO extends `DeleteDto`).
- Never hand-roll token refresh: use `IManager` / `BaseClient`.
- Use official hooks (`useDeleteDialog`, `useMutationForm`, `useImportDialog`, `useFormDialog`) and extension points (`extraActions`, `renderCustomPreview`) before forking. Same `queryKey` for listing and mutation hooks.
- User feedback only via `useNotification()`; render `<Notification />` once.
- Provider order: ConfigProvider > ManagerProvider > AuthProvider > NotificationProvider > DrawerMenuProvider > NavbarProvider. One central `AppProviders`. `AuthProvider` storage keys must equal the IManager keys.
- Table (`@sito/dashboard`) needs `TranslationProvider` + `TableOptionsProvider`; it is server-driven: refetch on page/size/sort/filter change and call `setTotal(total)` after every response.
- `IconButton` in dashboard-app takes a FontAwesome `IconDefinition`, not a ReactNode.

## Styling with the lib
- Preference order: component style props (`className`, `containerClassName`...) -> `--color-*` CSS vars -> internal class overrides scoped by a wrapper class. Override vars after the lib CSS.
- Tailwind consumer: `corePlugins.preflight:false`, `content` includes `node_modules/@sito/dashboard-app/dist/**/*.js`, `darkMode:"class"`.
- Status classes: use `status-*` (`status-success`, `status-error`); never define global `.success`/`.error` (reserved by shared UI). Status text on surfaces: `text-text-success`/`text-text-error` (not `text-bg-*`, which are fills).
- Semantic tokens only: `bg-bg-warning text-warning`, `text-text-muted`, `bg-base`, `border-border`, `bg-bg-primary`, `hover:bg-hover-primary`.

## Forms and dialogs (wallet pattern; check the repo CLAUDE.md)
- Form dialog hook returns the `useFormDialog` result spread flat; the dialog takes one props object spread into `<FormDialog {...props}>`; parent passes `<Dialog {...hook} />`; props type extends `FormDialogPropsType`/`TriggerFormDialogPropsType`.
- Early-return guard goes before JSX with the state the component renders in (`if (isOnline) return null;`).

## Offline / sync (wallet-specific; leave in repo CLAUDE.md)
IndexedDB clients, `OfflineManager`, `offlineSyncService` flow: not shared across repos.

## Troubleshooting
Styles broken -> Tailwind preflight/content. Back button inert -> `navigate` ignores numbers. Session cleared -> storage key mismatch. Provider errors -> missing or misordered provider.
