# Repository Guidance

## Project purpose

This repository contains a personal developer portfolio for **faheemnaeem.dev**. It is being extended from the current single website into a pnpm/Turborepo monorepo in which each subdomain is a separate app.

## Current site stack (`apps/web`)

- Framework: plain TypeScript/React application, with Three.js and a custom webpack build
- Build tool: webpack 5
- Package manager: pnpm 9 workspaces (`pnpm-lock.yaml` at the repo root, converted from the old npm lockfile)
- Node: no `.nvmrc` on purpose (Cloudflare builds would read it and change the production Node version)
- Deployment: **Cloudflare Workers (static assets) via Workers Builds Git integration**. Worker name `portfolio-website`, config in root `wrangler.jsonc` (assets dir `apps/web/public`). Custom domains (faheemnaeem.dev + 1 other) are managed in the dashboard, so `wrangler.jsonc` has no `routes`. Static assets have a 25 MiB per-file limit.
- `apps/web/server/index.ts` is only a local Express static server for `public/`. It is not deployed. `buildspec.yaml` (AWS CodeBuild) is legacy and not used by the Cloudflare deploy.
- Build command (repo root): `pnpm turbo run build --filter=web`. Cloudflare runs `npm run build`, so the root `build` script deliberately builds ONLY `web` (production isolation). Use `pnpm build:all` to build every app. Never change the root `build` script to build other apps.
- Development command: `pnpm --filter web dev`
- Production output directory: `apps/web/public/`
- Cloudflare build settings for the monorepo are documented in `MIGRATION.md` (root directory = repo root, not `apps/web`).

## Target structure

- `apps/web` -> `faheemnaeem.dev` (existing site)
- `apps/resume` -> `resume.faheemnaeem.dev` (Worker)
- `apps/api` -> `api.faheemnaeem.dev` (Worker)
- `apps/status` -> `status.faheemnaeem.dev` (Worker + cron)
- `apps/bugs` -> `bugs.faheemnaeem.dev` (static)
- `apps/changelog` -> `changelog.faheemnaeem.dev` (static)
- `apps/manual` -> `manual.faheemnaeem.dev` (static)
- `apps/a11y` -> `a11y.faheemnaeem.dev` (static + CI job)
- `apps/ask` -> `ask.faheemnaeem.dev` (Worker + Workers AI, free tier)
- `apps/ctf` -> `ctf.faheemnaeem.dev` (Worker)
- `apps/metrics` -> `metrics.faheemnaeem.dev` (Worker + cron)
- `packages/data` -> single source of truth for resume, projects, and career JSON
- `packages/ui` -> shared design tokens, CSS, header, and footer
- `packages/config` -> shared tsconfig, ESLint, and Prettier configuration

## Tooling

- pnpm workspaces
- Turborepo
- TypeScript strict mode
- Vitest
- Hono for Worker routing
- Wrangler for Workers

## Rules

- All personal content must come from `packages/data`; never hardcode resume facts.
- Everything must run at $0 on the Cloudflare Workers Free plan. Do not add paid APIs, SDKs or services. AI features use Cloudflare Workers AI (free allowance 10,000 Neurons/day) via the `AI` binding, with no API keys. Respect free limits: 5 cron triggers per account, 100,000 Worker requests/day, KV 1,000 writes/day (use D1 for counters).
- Never commit secrets. Use `.dev.vars` locally (and keep it gitignored) and `wrangler secret put` in production.
- Commit `.dev.vars.example` with placeholders only.
- Never use employer/client code, data, or screenshots.
- Every app must pass WCAG 2.2 AA, support dark mode via `prefers-color-scheme`, work at 360px width, and target a Lighthouse performance score of 95+.
  - Exception: `apps/web` is a Three.js 3D experience. Do not refactor or "optimize" its scene, shaders, or interactions to chase scores; only fix real accessibility issues around it.
- Work on a feature branch in a separate worktree created from `origin/master` (for example `git fetch origin && git worktree add ../pw-<topic> -b <topic> origin/master`), then open a pull request. The default branch is `master`; never commit directly to it.
- Never switch branches in the main checkout (other sessions may be using it).
- `apps/web` deploys automatically from `master` through Workers Builds. Subdomain Workers are deployed manually after merge with `cd apps/<id> && npx wrangler deploy` (see `DEPLOYMENT.md`).

## Codegraph

This repo has a codegraph dependency graph. Read `.codegraph/basics.md` first; it has the command menu and this repo's structure, entrypoints, and health baseline.

Use codegraph instead of blind grep/find when orienting in, modifying, or committing unfamiliar code.

- `codegraph build`: build/refresh the graph (run after pulling).
- `codegraph where <name>`: find where a symbol is defined and used.
- `codegraph context <name> -T`: full context (source, deps, callers).
- `codegraph fn-impact <name> -T`: blast radius before editing.
- `codegraph impact <file> -T`: what depends on a file.
- `codegraph diff-impact --staged -T`: impact of staged changes, before committing.

Skip it for non-code files, trivial edits, or when you already have enough context.
