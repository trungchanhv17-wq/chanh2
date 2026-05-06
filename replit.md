# Deutsch Lernen

A comprehensive German language learning app for Vietnamese speakers with vocabulary management, spaced repetition, quizzes, grammar lessons, video lessons, and AI-powered translation.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/deutsch-lernen run dev` — run the frontend (port 18556)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `AI_INTEGRATIONS_OPENAI_API_KEY` + `AI_INTEGRATIONS_OPENAI_BASE_URL` — OpenAI for AI Translator
- Required env: `SESSION_SECRET` — session secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + TailwindCSS v4 + shadcn/ui + framer-motion
- API: Express 5 + pino logging
- DB: PostgreSQL + Drizzle ORM
- AI: Replit AI Integrations (OpenAI) for translation
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth)
- `lib/api-client-react/src/generated/` — React Query hooks (generated)
- `lib/api-zod/src/generated/` — Zod validators (generated)
- `lib/db/src/schema/` — Drizzle DB schema files
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/deutsch-lernen/src/pages/` — Frontend pages

## Architecture decisions

- Contract-first OpenAPI: spec drives both frontend hooks and server validators via Orval codegen
- `indexFiles: false` on the Zod Orval output to avoid duplicate export conflicts
- Spaced repetition (SM2 algorithm simplified) implemented in vocabulary review route
- AI translation uses Replit AI Integrations (no user API key needed)
- Monorepo with shared libs: api-zod, api-client-react, db, integrations-openai-ai-server

## Product

- **Vocabulary**: Add, browse, filter, favorite words with mastery tracking (A1-B2 levels)
- **Spaced Repetition**: Flashcard review sessions based on SM2 algorithm scheduling
- **Quiz**: Multiple-choice and fill-in-the-blank quizzes with instant feedback and scoring
- **Grammar**: Structured grammar lessons with markdown content and examples
- **Videos**: Curated YouTube video lessons by level and topic
- **AI Translator**: German ↔ Vietnamese/English translation with explanations
- **Stats**: Learning dashboard with activity calendar, progress metrics, streaks

## User preferences

- App is designed for Vietnamese learners of German
- UI should be in Vietnamese where appropriate (topic titles, descriptions)
- Do not use emojis anywhere in the UI

## Gotchas

- After modifying `openapi.yaml`, always run codegen before using hooks
- `lib/api-zod/src/index.ts` must only export `./generated/api` (not types/) — orval split mode causes duplicate exports otherwise
- `orval.config.ts` has `indexFiles: false` for the zod output to prevent auto-generated index conflicts
- The Zod output `api.ts` contains all schemas — no separate types folder

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- OpenAI integration: `lib/integrations-openai-ai-server/` (server-side client)
