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
- **Auth**: Replit-managed Clerk (email + Google login)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Apps / Artifacts

- **Return Tracker** (`artifacts/return-tracker`) — React + Vite frontend, preview path `/`
- **API Server** (`artifacts/api-server`) — Express 5 backend, preview path `/api`

## Return Tracker Features

- Per-user authentication via Clerk (email + Google login)
- Landing page at `/` for unauthenticated users, redirects to `/dashboard` when signed in
- Sign-in at `/sign-in`, sign-up at `/sign-up`
- Gmail order sync (auto-discovers Order Confirmation / Delivered emails)
- Priority parsing for Nike, See Kai Run, Lululemon, Little Sleepies
- Color-coded urgency dashboard (RED <3d, YELLOW 4–10d, GREEN 10+d)
- Status tracking: pending / returned / kept / missed
- Auto-archive: items stay 7 days after returned/missed before moving to archive
- Finance Bar: sticky footer showing live vs returned totals
- Demo Mode: "Load Sample Data" button in Settings page

## Authentication (Clerk)

- Replit-managed Clerk; provisioned via `setupClerkWhitelabelAuth()`
- Auto-provisioned secrets: `CLERK_SECRET_KEY`, `CLERK_PUBLISHABLE_KEY`, `VITE_CLERK_PUBLISHABLE_KEY`
- In development: Clerk JS loads from CDN (`clerkJSUrl`), no proxy (test keys don't support proxy)
- In production: Clerk proxy at `/api/__clerk` handles all Clerk traffic automatically
- All API routes (`/api/returns/*`) require auth via `requireAuth` middleware
- Each return is scoped to `userId` — complete data isolation between users
- User avatar + sign-out button in header; sign-out redirects to `/`

## Gmail Integration Note

The Gmail connector (connector:ccfg_google-mail_B959E7249792448ABBA58D46AF) was dismissed by the user.
Gmail sync is gracefully disabled — the app works fully with manual entry and demo data.
To enable Gmail sync later:
1. Re-run `proposeIntegration("connector:ccfg_google-mail_B959E7249792448ABBA58D46AF")` via integrations
2. Then `addIntegration` with the resulting connection ID
3. The `artifacts/api-server/src/lib/gmail.ts` file already contains the full connector logic

## Database Schema

- `returns` table — see `lib/db/src/schema/returns.ts`
- Has `userId` column (text, not null, default "") for per-user data isolation
- Drizzle ORM with PostgreSQL, push schema with `pnpm --filter @workspace/db run push`

## OpenAPI & Codegen

- Spec: `lib/api-spec/openapi.yaml`
- Run codegen: `pnpm --filter @workspace/api-spec run codegen`
- Note: codegen script patches `lib/api-zod/src/index.ts` after orval runs (orval overwrites it with bad barrel exports)
