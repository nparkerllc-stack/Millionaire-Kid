# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Artifacts

### Kid Millionaire Blueprint (`artifacts/kid-millionaire`)
- React + Vite frontend-only educational website
- URL: `/` (root)
- Pages: Home, Calculator, Book, Resources, About
- Pure client-side — no backend needed
- Features: Compound interest calculator with recharts charts, Present Value Discounter, Stripe simulated checkout for $19.99 eBook, financial literacy resources focused on Black/Brown communities
- Theme: Navy blue primary, gold/amber secondary (blue/white/gold government-inspired)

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

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
