# erepublik-agent

Single source of truth for every coding agent: `AGENTS.md` and `GEMINI.md` are symlinks to this file.

Deterministic (no LLM on the hot path) eRepublik automation: a daily runner (safe-daily sweep + integrated medal-farm gate), standalone farming CLIs, and a local UI dashboard, all driving one persistent CloakBrowser profile. Also ships as a Windows Electron installer.

Cycle flow, layering, memory model, farm gate, captcha, return-home, UI, how to extend: [docs/architecture.md](docs/architecture.md). User-facing setup/env vars: [README.md](README.md). Design history: `docs/superpowers/`.

## Build & test

```bash
npm install
npm test                 # vitest run (co-located *.test.ts); npm run test:watch
npm run typecheck        # tsc --noEmit (no lint is wired up)
npm run build            # tsc -p tsconfig.build.json + copy src/ui/public → dist/
```

Run `npm test` and `npm run typecheck` before committing. The app runs via `tsx` (no build step needed to run it).

## Run locally (real account)

Needs `.env` (copy `.env.example`; never commit it). A new account starts with a manual login that populates `sessions/profile/{ERP_ACCOUNT_SLUG}/`:

```bash
npm run bootstrap        # one-shot headed login; later runs reuse the profile, never ERP_LOGIN/ERP_PASSWORD
npm run healthcheck      # session still authenticates?
npm run missions         # today's missions
npm run agent            # one daily cycle;  npm start = long-running loop + UI dashboard
npm run farmable         # dry-run list of farmable battles
npm run farmer           # empty-div farming pipeline;  npm run farm-one -- --battle=<id>
```

Farming CLIs are dry-run unless `-- --execute` is added. The UI dashboard binds the first free port in 3737–3747 (URL logged at startup). `HEADED=true` shows the browser. `debug-deploy`, `debug-headers`, `debug-profile`, `debug-inventory` are probe scripts.

## Release & deploy

- **Docker (server install):** `./release.sh [tag]` — buildx `linux/amd64`, pushes `registry.yurii.live/erepublik-agent:{tag,latest}` (needs `REGISTRY_USER`/`REGISTRY_PASSWORD` if not already logged in). `docker-compose.yml` runs `erepublik-agent` with `.env` and `./sessions:/app/sessions`; the host needs a bootstrapped profile in `sessions/` before first start. The deploy host is not recorded in this repo (monorepo docs list `192.168.10.18` as the default for projects not yet moved) — confirm before deploying.
- **Windows installer (Electron):** pushing a `vX.Y.Z` git tag triggers `.github/workflows/release-electron.yml` (build, test, `electron-builder --win nsis`, publish to GitHub Releases). Local: `npm run build:electron`, `npm run start:electron`, `npm run dist:electron`. Version source: `package.json`.

## Conventions and gotchas

- ESM + TypeScript: imports use `.js` suffixes even for `.ts` files.
- **Every HTTP call goes through `apiCall()`**, which enforces `src/transport/allowlist.ts`. A new endpoint must be added there; do not bypass `apiCall` (it adds CSRF `_token` and `X-Requested-With`).
- **`runCycle` is the only writer of session memory** (`sessions/*.json`); tools in `src/tools/` and strategies in `src/farm/strategies/` must not write it.
- Day/week anchors are PST (`src/erepublik/{day,week}.ts`), not UTC.
- Deploys need a real `page.goto(/military/battlefield/{id})` first (the browser `Referer` is checked).
- `Forbidden` from a deploy endpoint means IP/account flagged: abort the run, never retry.
- Telegram is a silent no-op when `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` are unset.
- `config/settings.json` is UI-editable and gitignored; after the first run it replaces `.env` for the settings it seeds. `.env`, `sessions/`, and the profile hold credentials/cookies: never commit or paste them.
- eRepublik API reference: `~/KnowledgeBase/Erepublik/API/README.md`.
