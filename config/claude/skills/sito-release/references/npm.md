# npm library publish

Applies to `lib/ui` (`@sito/ui`), `lib/-sito-dashboard-app` (`@sito/dashboard-app`), and other `@sito/*` packages (feature-usage, file-icons, plugin-workspace, commands). Check repo CLAUDE.md for specifics.

## Rules
- Release PR only bumps `version` in `package.json` and renames the changelog heading; nothing else.
- No `link:` dependencies; consumers install from npm.
- `dist/` is untracked build output (except `lib/sito-file-icons`, where it is versioned).
- Release PR must already be merged (`--merge --delete-branch`).

## Steps
```bash
git fetch origin && git checkout main && git pull --ff-only origin main
git log -1 --oneline            # must be the Merge of the release PR
pnpm install --frozen-lockfile
pnpm build 2>&1 | tail -40
pnpm dist:check                 # lib/ui and dashboard-app have it
npm publish --access public     # npm login/2FA may prompt the user
npm view <pkg> version          # confirm
```
- The repos' docs say "the maintainer runs `npm publish`": when the user asks you to publish, do it, otherwise hand them the command.
- Order across libs: `@sito/ui` first, then `@sito/dashboard-app`, then apps that depend on them (bump their dependency version in a separate PR).
- Then cleanup (SKILL.md step 13): `node_modules` and `*.tgz` stray packs can be deleted.
