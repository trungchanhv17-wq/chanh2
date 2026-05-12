# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **AI**: OpenAI via Replit AI Integrations (gpt-5-mini for translations)

## Artifacts

### Deutsch Lernen (`artifacts/deutsch-lernen`) — `/`
A German learning app for Vietnamese speakers. React + Vite frontend with 5 modules:
- **Home**: Progress dashboard (streak, words learned, accuracy, daily goal)
- **Vocabulary**: Category tabs (Family/Work/Travel/Daily Life), flashcards with pronunciation via AI
- **Grammar**: Lessons on sentence structure, articles (der/die/das), basic verbs
- **Video**: YouTube embed with user-pasted subtitles synced by timestamp + auto quiz
- **AI Tutor**: Vietnamese → German translation powered by OpenAI (gpt-5-mini)
- **Quiz**: Multiple choice, 3 lives, score tracking saved to backend

### API Server (`artifacts/api-server`) — `/api`
Express 5 backend. Routes:
- `GET /api/healthz` — health check
- `POST /api/ai/translate` — AI translation (Vietnamese → German) via OpenAI
- `GET /api/vocabulary/progress` — user vocabulary progress
- `POST /api/vocabulary/learned` — mark a word as learned
- `POST /api/quiz/results` — save a quiz result

## Database Tables

- `vocabulary_progress` — singleton row tracking learned words, accuracy, streak
- `quiz_results` — records of completed quiz sessions

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
