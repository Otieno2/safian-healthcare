# Security Guidance

## Controls visible in source

- Supabase Auth integration using cookie-aware server and browser clients
- Row Level Security enabled on core database tables
- Database policies intended to distinguish public, customer and administrator access
- Validation dependencies and shared validation utilities
- Middleware and Next.js response security headers
- In-memory rate-limiting utility

## Important limitations and review items

1. **Previously tracked environment file:** a `.env` file was present in the repository. It has been removed from this release branch, but may remain in Git history. Rotate potentially exposed credentials and review provider audit logs.
2. **In-memory rate limiting:** process-local counters are not shared across serverless instances and may reset between invocations. Use a shared store for production abuse controls.
3. **Order integrity:** validate prices, totals, quantities, stock and ownership on the server. Never trust totals submitted by the browser.
4. **Administrator authorization:** verify every admin API route and database mutation independently. Middleware and UI routing are not substitutes for server-side authorization and RLS.
5. **Storage policies:** validate intended product-image visibility and ensure policies do not unintentionally expose private objects or metadata.
6. **Public insert policies:** guest checkout and analytics endpoints need abuse controls, input limits and server-side validation.
7. **Content Security Policy:** review the deployed CSP and third-party script requirements.
8. **Dependency maintenance:** review dependency alerts and update framework, ESLint and related packages through tested changes.

## Incident response for exposed credentials

- Rotate Supabase keys or credentials that may have been stored in the historical file.
- Update Vercel and other deployment environments with replacement values.
- Review Supabase logs and provider audit events for suspicious use.
- Remove sensitive values from Git history using a coordinated history rewrite if necessary.
- Coordinate a re-clone or careful rebase for collaborators after a history rewrite.
- Confirm that no secret is present in build artifacts or release packages.

## Scope

This document records source-level observations. It is not a penetration test, compliance certification or guarantee of production security.
