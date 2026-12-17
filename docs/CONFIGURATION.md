# Configuration and Environment

## Required variables

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public anon/publishable key |
| `NEXT_PUBLIC_SITE_URL` | Canonical public URL |

## Optional variables

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_CONTACT_PHONE` | Public contact phone |
| `NEXT_PUBLIC_CONTACT_WHATSAPP` | WhatsApp number in international format, digits only |
| `NEXT_PUBLIC_CONTACT_EMAIL` | Public contact email |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID` | Google Analytics measurement ID |

The application defines fallback contact details in `src/lib/env.ts` and `src/lib/site-config.ts`. Confirm these values with the business owner before production use.

## Local setup

1. Copy `.env.example` to `.env.local`.
2. Replace placeholders with values from the intended Supabase project.
3. Set `NEXT_PUBLIC_SITE_URL` to the exact local or production origin.
4. Restart the development server after changing environment variables.

## Secret handling

- Never commit `.env`, `.env.local`, provider tokens, passwords or private keys.
- Keep `.env.example` limited to variable names and safe placeholders.
- Supabase anon/publishable keys are designed for client use but still depend on correct Row Level Security policies.
- Never expose a Supabase service-role key to browser code or a `NEXT_PUBLIC_*` variable.
- Rotate credentials that may have appeared in repository history.
