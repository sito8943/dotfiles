---
name: sito-server-node
description: Use when changing code in the user's sito Node servers (Hono deck server, Express wordle-daily-backend, NestJS sito-etfs-explorer, Fastify simutrans-panel-agent and automated-visual-qa) to follow their shared conventions.
---

# sito Node servers

Repos (under `/Users/sito8943/Documents/sito-app`): `apps/sito-presentation-deck/apps/server` (Hono), `servers/wordle-daily-backend` (Express, plain JS), `servers/sito-etfs-explorer` (NestJS), `servers/simutrans-panel-agent` (Fastify), `servers/automated-visual-qa` (Fastify).

## Step 0
Read the repo's `package.json` to identify the framework and scripts. Framework-specific and domain rules live in the repo's `CLAUDE.md`/`AGENTS.md` (only the deck server has one: read `apps/server/AGENTS.md` before any change there). Do not apply deck rules (MCP, zod/mini, layers) elsewhere.

## Shared rules
- Match the existing style of the repo: ESM + TypeScript (`"type": "module"`, NodeNext, `.js` in relative imports) in deck and simutrans; `tsx` for dev/tests. Wordle is plain CommonJS-style JS: don't convert it.
- Strict TS where the repo already has it (`strict`, `noUncheckedIndexedAccess`). Don't loosen tsconfig. etfs-explorer and automated-visual-qa are intentionally loose; don't "fix" that unasked.
- Config: read env in one module (`config.ts`, `config/env.ts`, `config/env.js`, `@nestjs/config`), never `process.env` scattered in features. New var: add to `.env.example`. Never commit or print `.env`.
- Database: Postgres via `pg` everywhere (TypeORM only in etfs-explorer). Schema changes via new migration/SQL file, never edit an applied one.
- Errors: throw/return a typed HTTP error handled in one place (deck `http/errors.ts`, wordle `HttpError` + `errorHandler`, simutrans `errors/`); stable error codes, no stack traces or secrets in responses.
- Logging: use the framework logger when it exists (`request.log` / `app.log` in Fastify, Nest `Logger`); never log tokens, passwords or keys.
- Validate input at the route boundary with the repo's existing mechanism (zod in deck, class-validator DTOs in Nest, `dto/` in wordle). No shared validation lib: don't add a new one.
- Routes stay thin; logic lives in services/managers/lib; SQL only in repos/managers.

## Verify (quiet output)
- Deck: `pnpm typecheck && pnpm lint && pnpm test && pnpm build 2>&1 | tail -40`; one test: `pnpm --filter @sito-deck/server exec vitest run --reporter=dot <file>`.
- simutrans: `npm run typecheck && npm run lint && npm test 2>&1 | tail -40`.
- automated-visual-qa: `npm run typecheck && npm test 2>&1 | tail -40`.
- etfs-explorer: `npm run lint && npm test 2>&1 | tail -40` (jest; lint uses `--fix`).
- wordle: `npm test 2>&1 | tail -40` (`node --test`).

## Deploy
Deck, wordle, simutrans and automated-visual-qa have a `Dockerfile` + `docker-compose*.yml` (VPS/Dokploy); etfs-explorer only has a compose file. Keep `.dockerignore`, `.env.example` and compose env in sync when adding env vars or build inputs. Don't deploy or touch prod without the user asking.
