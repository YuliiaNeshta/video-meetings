# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## App overview

Next.js 15 frontend using the App Router. Runs on port 3000 in dev mode.

## Commands

```bash
pnpm dev          # next dev --port 3000
pnpm build        # next build
pnpm start        # next start (requires build first)
pnpm lint         # next lint
pnpm lint:fix     # next lint --fix
pnpm format       # prettier over src/**
```

## Architecture

Uses Next.js App Router (`src/app/`). The root layout is at [src/app/layout.tsx](src/app/layout.tsx) and the home page at [src/app/page.tsx](src/app/page.tsx).

Path alias `@/*` maps to `src/*`.

ESLint config: `eslint.config.mjs` extends `next/core-web-vitals` and `next/typescript` (flat config format).
