# Web / server deploy

Deploy is separate from the release PR. Only deploy when the user asks.

## Web (Firebase Hosting)
- `apps/wallet`: `pnpm deploy` = `firebase deploy --only hosting:sito-wallet`.
- `apps/sito-presentation-deck`: `pnpm deploy:web` (runs `pnpm e2e:deploy`, builds web, `firebase deploy --only hosting:sito-deck`, project `sitonotas`). Functions are separate: `pnpm deploy:functions`.
- Deck rule: run `pnpm e2e:deploy` on the shipping commit before ANY deploy (web, release PR merge, VPS redeploy); report the result; no deploy on red. Deploy web BEFORE a server that writes a new format field (web parses strictly).
- Deploy from updated `main` (fetch + `pull --ff-only`) after the release PR merge. Firebase account is the personal one.

## Servers
- `servers/wallet` (Spring Boot, Java 21): Docker Compose on the VPS: `docker compose build app && docker compose up -d app` (see `readme.md` "Docker"; `.env` next to compose; external network `proxy-net`). Flyway migrations run at startup, so check `db/migration` in the release diff first.
- Deck server (`apps/sito-presentation-deck/apps/server`): VPS redeploy; read `apps/server/AGENTS.md` first.
- Other servers: check repo CLAUDE.md/AGENTS.md; no pattern verified here.
- Never run remote/destructive commands (`docker compose down -v`, DB scripts in `servers/wallet/scripts`) without explicit user approval.
