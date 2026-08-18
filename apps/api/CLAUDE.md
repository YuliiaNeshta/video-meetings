# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## App overview

Nest.js 11 REST API. Runs on port 3001 by default (override with `PORT` env var).

## Commands

```bash
pnpm dev            # nest start --watch (rebuild on change)
pnpm build          # nest build → dist/
pnpm start          # node dist/main (requires build first)
pnpm start:debug    # nest start --debug --watch
pnpm lint           # eslint src/ and test/
pnpm lint:fix       # eslint --fix
pnpm format         # prettier over src/**

# Tests (Jest + ts-jest)
pnpm test           # run all *.spec.ts
pnpm test:watch     # watch mode
pnpm test:cov       # with coverage report → coverage/
```

To run a single test file:

```bash
pnpm test -- --testPathPattern=app.controller
```

## Architecture

Standard Nest.js module structure under `src/`:

- `main.ts` — bootstrap entry point, creates the Nest app and listens
- `app.module.ts` — root module that imports all feature modules
- Feature modules follow the pattern: `*.module.ts` / `*.controller.ts` / `*.service.ts`

Build output goes to `dist/` (deleted on each build via `nest-cli.json` `deleteOutDir: true`).

Path alias `@/*` maps to `src/*` (tsconfig `paths`).

ESLint config: `eslint.config.mjs` uses `typescript-eslint` flat config with `recommendedTypeChecked` rules.

Decorators require `emitDecoratorMetadata: true` and `experimentalDecorators: true` in tsconfig — do not remove these flags.
