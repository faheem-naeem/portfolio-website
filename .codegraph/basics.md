# Codegraph — portfolio-website

Codegraph builds a function-level dependency graph of this repo (tree-sitter → SQLite) and answers
structural questions offline. **Prefer it over blind `grep`/`find` when orienting in, modifying, or
committing unfamiliar code**: grep finds strings, codegraph finds callers, blast radius, and cycles,
in far fewer tokens.

## Setup

```bash
npm i -g @optave/codegraph   # once per machine
codegraph build              # from repo root; re-run after pulling
```

The graph lives at `.codegraph/graph.db` (local build output, gitignored). Only this file is committed.
`.codegraphrc.json` excludes the vendored, minified Draco decoder/encoder in `apps/web/static/draco/`,
which otherwise dominates every hotspot list.

## When to use what

| Situation | Command |
|---|---|
| "Where is this symbol?" | `codegraph where <name>` |
| "What does this function touch, and who calls it?" | `codegraph context <name> -T` |
| "What breaks if I change this?" | `codegraph fn-impact <name> -T` |
| "What depends on this file?" | `codegraph impact <file> -T` |
| "What does this file import / export to whom?" | `codegraph deps <file>` · `codegraph exports <file> -T` |
| Before committing | `codegraph diff-impact --staged -T` |
| Getting oriented in a new area | `codegraph brief <file>` · `codegraph structure --depth 2` |
| Understanding a whole subsystem | `codegraph audit --quick <target>` |
| Finding dead code | `codegraph roles --role dead -T` |
| Health / hotspots | `codegraph stats` · `codegraph map` · `codegraph triage -T` |

`-T` excludes test files; use it by default. `-j` emits JSON. Full list: `codegraph --help`.

## This repo

- **Languages:** TypeScript (146 files), JavaScript (25), TSX (7). 178 files, 2,412 symbols, 4,396 edges.
- **Layout:** pnpm/Turborepo monorepo. `apps/*` = one app per subdomain (`web` is the Three.js site;
  `api`, `resume`, `status`, `metrics`, `ask`, `ctf` are Workers; `bugs`, `changelog`, `manual`, `a11y`
  are static/Astro). `packages/data` (single source of personal content), `packages/ui`, `packages/config`.
- **Most-connected modules:** `packages/data/src/index.ts` (fan-in 33; changes ripple to every app) ·
  `apps/web/src/Application/Application.ts` (16 in / 11 out) · `apps/web/src/Application/UI/EventBus.ts` (13 in) ·
  `apps/metrics/src/snapshot.ts` and `transform.ts` · `apps/api/src/env.ts`.
- **Entrypoints:** `codegraph roles --role entry -T` lists 72.

## Health baseline (as of 2026-12-02)

- **Cycles:** 1 file-level cycle of 17 files inside `apps/web/src/Application/` (World/Audio classes
  reference each other through `Application`). Intentional singleton pattern; don't "fix" it as part of
  unrelated work (see the `apps/web` rule in CLAUDE.md).
