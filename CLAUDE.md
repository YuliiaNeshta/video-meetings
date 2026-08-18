# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Monorepo structure

pnpm workspaces monorepo with two apps:

- `apps/web` — Next.js 15 frontend (port 3000)
- `apps/api` — Nest.js 11 backend (port 3001)

Packages are named `@video-meetings/web` and `@video-meetings/api`.

## Commands

Run from the repo root unless noted otherwise.

```bash
# Install dependencies
pnpm install

# Start both apps in parallel (dev mode)
pnpm dev

# Build all apps
pnpm build

# Lint all apps
pnpm lint
pnpm lint:fix

# Format (Prettier)
pnpm format
pnpm format:check

# Run all tests
pnpm test
```

To run a command for a single app:

```bash
pnpm --filter @video-meetings/web <script>
pnpm --filter @video-meetings/api <script>
```

## Node / pnpm requirements

Node >= 22, pnpm >= 9. Switch with `nvm use 22` before running pnpm commands if the active version is older.

## Code style

Prettier config (root `.prettierrc`): single quotes, semicolons, trailing commas, print width 100, 2-space indent, LF line endings. Both apps share this config.
