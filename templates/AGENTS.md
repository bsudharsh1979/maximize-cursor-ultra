# AGENTS.md

<!-- Project knowledge file for AI agents. Especially valuable for cloud
     agents, which start with zero context. Keep it current — stale info
     is worse than no info. -->

## What this project is

One paragraph: what the app does, who uses it, what matters most (e.g. "correctness over speed", "this API has external consumers — never break contracts").

## Architecture

- `src/api/` — REST endpoints (Express). One file per resource.
- `src/services/` — business logic. API handlers stay thin.
- `src/db/` — Prisma schema and migrations.
- `web/` — React frontend (Vite).

## How to run and verify

```bash
npm install
npm run dev        # starts API on :3000 and web on :5173
npm run test       # unit tests — MUST pass before any PR
npm run typecheck  # MUST be clean before any PR
```

## Conventions agents must follow

- New endpoints follow the pattern in `src/api/users.ts`
- Database changes require a migration: `npx prisma migrate dev`
- Never commit `.env` or modify `src/legacy/` (scheduled for deletion)

## Definition of done

A change is complete when: tests pass, typecheck is clean, and new behavior has test coverage.
