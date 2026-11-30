---
name: sito-server-java
description: Shared conventions for the user's sito Spring Boot backends (wallet, notes, auth, habits, remote-relay); use when changing Java code, tests or migrations in sito-app/servers.
---

# sito Spring Boot backends

Applies to `servers/{wallet,notes,auth,habits,sito-remote-relay}`: Java 21, Spring Boot 3.5, Maven Wrapper, MapStruct, H2 in tests.
Precedence: the repo's `CLAUDE.md`/`AGENTS.md` wins over this skill. When in doubt, match the neighboring module.
`sito-chat-server` is different (own auth, BCrypt users, no build execution by the agent): do not apply this skill beyond Java basics; follow its own AGENTS.md.

## Layers and packages
- Flow `controller -> service -> repository`. Base package `com.sito8943.sito<App>`.
- `controllers/` HTTP only: parse input, delegate, return. No business rules, no Specification building, no ad-hoc try/catch.
- `services/<domain>/` (+ `requests/`) own business logic. `application/<domain>/` has dtos, mapper, specifications; `application/common/` has pagination, filters, `CurrentUserProvider`. `domain/` has entities, enums, repository contracts. `infrastructure/` has config, components, `GlobalExceptionHandler`.
- Keep package names and casing exactly (e.g. `transactionCategories`, `viewConfigs`). No big-bang refactors; small atomic changes; no new deps unless needed; no `System.out.println`.
- Keep the HTTP contract (paths, methods, headers, response shapes) unless asked. Frontends depend on it.

## Naming
- `<Domain>Controller`, `<Domain>Service`, `<Domain>DTO`, `Common<Domain>DTO` (light), `<Domain>Mapper` (`@Mapper(componentModel = "spring")`), `<Domain>Specifications`, `I<Domain>Repository`.
- Request models differ per repo: wallet code uses `Create/Update/Get/Import<Domain>...` (its AGENTS.md says `...Command`/`...Query`); notes uses `...Request` except sync/profiles/viewConfigs (`Command`/`Query`). Rule: match the neighboring module; repo CLAUDE.md wins.
- Mappers: MapStruct only; ignore id, audit timestamps, `deletedAt`, slugs on create/update; map FK ids to lightweight entity refs via helper methods.

## Filters and specifications
- List/export queries extend `IFilterDTO` (`filters`, `page`, `pageSize`, `sort`, `order`, `deleted`, `id`).
- Call `query.parseAndAssignFilters()` before reading any filter field. Syntax: comma tokens `field==v`, `>=`, `<=`, `>`, `<`; invalid tokens are silently ignored.
- Build `Specification.allOf()` then `spec = spec.and(...)` in the service; run `findAll(spec[, pageable])`. User-owned entities extend `OwnedSpecification`. Do not bypass with ad-hoc queries.

## Auth and current user
- Only `sito-auth` (`../auth`) stores credentials and signs tokens (RS256, JWKS). Every other backend is an OAuth2 resource server: no passwords, no token issuing, no `/auth/**`, no sign-in, no user CRUD.
- `SitoAuthJwtConverter` maps the token to `CustomUserDetails`; `UserProvisioningService` creates the local user row on first request (id = token `sub`).
- In services use `CurrentUserProvider` (`getCurrentUserId()`, `resolveUserId/resolveOwnerId`). The authenticated user always wins over a client-sent `userId`. Scope every query to it.
- Entities loaded by id (path, body, batch, id references) must go through the repo's owned lookup (wallet: `getOwnedById`/`requireOwned`; notes: `OwnedEntityLookup`; habits: `OwnedSyncService`). Missing and foreign ids both return 404, never 403. Never plain `findById` on request ids.
- Batch delete/restore skip missing/foreign ids and still return `ids.length` (offline replay).

## Soft delete
- `deletedAt` + `softDeleteBatch` / `restoreBatch`; never replace with hard delete on entities that support it. `RecordStatus`/`deleted` filter: use `notDeleted()`; keep each endpoint's existing semantics.
- Where a repo has hard-delete rules (notes tombstones, link rows first), follow its CLAUDE.md.

## Dates (UTC)
- Stored `LocalDateTime` values are UTC; JVM pinned to UTC. Do not use `LocalDateTime.now()` directly: use the repo helper (`ApiDateTimes.parseUtc` / `ApiDateTimes.now()` in notes/habits). Output is ISO-8601 with offset.

## Database and Flyway
- Migrations in `src/main/resources/db/migration`: append-only, never edit or renumber an applied one, never reuse a reserved/skipped version (notes: `V3`).
- Schema owner varies: auth/habits Flyway with `ddl-auto=validate`; notes Hibernate `ddl-auto=update` with hand-applied Flyway. Check `application.properties` before changing entities.
- Never commit `.env`, `flyway.conf`, keys or secrets. Tests use in-memory H2, never a local MySQL.

## Errors
- Map errors only in `GlobalExceptionHandler`: `ResourceNotFoundException` 404, `IllegalArgumentException` 400, `AuthenticationCredentialsNotFoundException` 401, `ConflictResourceException`/`DataIntegrityViolationException` 409, fallback 500. Throw, do not catch, in controllers.

## Tests
- Every business change adds or updates tests; never delete a test without an equivalent. Service logic: JUnit 5 + Mockito. Controller contracts: `MockMvc`.
- Authenticated tests: notes `@Import(SitoAuthTestTokens.Config.class)` + `SitoAuthTestTokens.token(userId, email, roles)`; habits extend `support/ApiTestSupport`. Reuse what the repo already has.
- Keep output small:
  - all: `./mvnw -q test 2>&1 | tail -40`
  - one: `./mvnw -q test -Dtest=Class#method 2>&1 | tail -40`
  - compile: `./mvnw -q -DskipTests compile 2>&1 | tail -40`
- Before finishing: tests green; report what changed, why, and any risk.

## Skip when reading
`target/`, `.mvn`, `uploads/`, `backups/`, `*.db`, `all.json`, `.env*`, `*.log`.
