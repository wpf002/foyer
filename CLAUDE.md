# Foyer

Foyer reads a house and writes a renovation brief. Fifteen intake answers and six photos per room

## Stack
- Node (pnpm), Next.js, React, Fastify, Prisma, Tailwind, Anthropic SDK, Zod, Turborepo, TypeScript

## Commands
- `pnpm dev`: `turbo run dev`
- `pnpm build`: `turbo run build`
- `pnpm lint`: `turbo run lint`
- `pnpm typecheck`: `turbo run typecheck`
- `pnpm format`: `prettier --write "**/*.{ts,tsx,md,json,css}"`
- `pnpm db:generate`: `pnpm --filter @foyer/db exec prisma generate`
- `pnpm db:migrate`: `pnpm --filter @foyer/db exec prisma migrate dev`
- `pnpm db:studio`: `pnpm --filter @foyer/db exec prisma studio`
- `pnpm db:validate`: `pnpm --filter @foyer/db exec prisma validate`
- `pnpm eval`: `pnpm --filter @foyer/eval run eval`
- Prisma: `prisma migrate dev` locally, `prisma migrate deploy` in prod

## Layout
- `apps/`: `api`, `web`
- `eval/`
- `packages/`: `ai`, `artifacts`, `cost`, `db`, `rubric`, `ui`
- `scripts/`
- Root config: `package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json`, `turbo.json`

## Environment
Vars from the env example (values live in `.env`, never commit it): `NODE_ENV`, `DATABASE_URL`, `ANTHROPIC_API_KEY`, `FOYER_MODEL_CHEAP`, `FOYER_MODEL_REASONING`, `FOYER_MODEL_VISION`, `FOYER_MODEL_JUDGE`, `FOYER_PROMPT_CACHE`, `FOYER_SPEND_CAP_USER_USD`, `FOYER_SPEND_CAP_GLOBAL_USD`, `COST_BASELINE_PROVIDER`, `COST_BASELINE_API_KEY`, `API_PORT`, `API_HOST`, `NEXT_PUBLIC_API_URL`, `WEB_URL`, `CHROME_PATH`, `FAL_KEY`

## Decisions
- _(add as they're made)_
<!-- claude-state:start -->
## Current State
_Snapshot 2026-12-12, generated from the repo. Update this section at the end of every session._

- Branch: `intake-rewrite` · remote: `git@github.com:wpf002/foyer.git`
- Uncommitted changes at snapshot: 0 file(s)
- Recent commits:
  - 2026-11-13 Make the web app phone-ready
  - 2026-11-13 Add email and password sign-in
  - 2026-11-12 Freeze rubric at 1.0.0 on the 4.32 run; leftover judge notes go to eval/BACKLOG.md
  - 2026-11-12 Revert the code-side budget cut: it removed most items on cases with noisy prices. Keep regroup pricing as a 
  - 2026-11-12 Cut the plan to the Q13 budget in code, following the critique's drop order
  - 2026-11-12 Lock the 1.0 ship bar, give the judge priced items, fix wall-shelf and DIY-handyman rewrites
  - 2026-11-12 Rubric 0.3.3: plug-in fixtures skip pro review, wall drilling gets wiring and landlord checks, roomRead stops
  - 2026-11-11 Rubric 0.3.2: anti-tip straps are DIY, no stock phrase, floating shelves only for load rule
- TODO/FIXME markers in source: 3 (`grep -rn "TODO\|FIXME" --exclude-dir=node_modules .`)
- Working on now: _(next session fills this in)_
- Broken / blocked: _(next session fills this in)_
- Next steps: _(next session fills this in)_

## Session Protocol
- On start: read this file, then run `git log -10 --oneline` and `git status`. Don't re-explore the whole codebase unless the task needs it.
- On end (or when Will says "wrap up" / "handoff"): rewrite **Current State** with what changed, what's broken, decisions made, and the next 1–3 steps. Keep it short. Commit it with the work.
- Record lasting decisions (stack choices, naming, constraints) under **Decisions** so they aren't re-litigated.
<!-- claude-state:end -->
