# Safian Healthcare & Medical Supplies

A Next.js commerce application for Safian Healthcare & Medical Supplies, serving customers in Kenya. The platform combines a product catalogue, customer accounts, order workflows, WhatsApp-assisted ordering and an administrative interface backed by Supabase.

## Technology

- Next.js App Router and React
- TypeScript
- Supabase Auth, PostgreSQL and Storage
- Tailwind CSS
- Zustand, Zod, React Hook Form and Recharts

## Requirements

- Node.js 20 or later
- npm
- A Supabase project with the required schema and storage configuration

## Local development

1. Install dependencies: `npm ci`.
2. Copy `.env.example` to `.env.local`.
3. Set the Supabase URL, public anon/publishable key and canonical site URL in `.env.local`.
4. Review and apply SQL migrations in `supabase/migrations/` to your Supabase project.
5. Start the development server: `npm run dev`.
6. Open http://localhost:3000.

Never commit local environment files or service-role keys.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript checks |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |

## Project structure

- `src/app/`: App Router pages, layouts and API route handlers
- `src/components/`: Reusable interface components
- `src/lib/`: Configuration, Supabase clients and shared utilities
- `src/store/`: Client-side state stores
- `src/types/`: Shared TypeScript types
- `supabase/migrations/`: Database schema and incremental SQL changes
- `supabase/email-templates/`: Supabase authentication email templates
- `public/`: Static assets and search-engine resources

## Documentation

The `docs/` directory contains the system overview, setup instructions, deployment notes, database guide, security review and operational checklist.

## Important security notice

The repository history previously contained a tracked `.env` file. The cleaned release branch removes that file and ignores local environment files. Removing a secret from the latest revision does not remove it from earlier Git history. Treat credentials that may have been stored there as potentially exposed: rotate affected keys, passwords and tokens, review provider logs, and remove sensitive history using an approved repository-history rewrite if required. Never place Supabase service-role keys in a `NEXT_PUBLIC_*` variable.

## Release status

This package is prepared from the `release/clean-packages-2026-12` branch. Static source review is not a substitute for running the application against a configured Supabase project. See `docs/RELEASE_AUDIT.md` for verification limits and follow-up checks.
