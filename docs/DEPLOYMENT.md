# Deployment Guide

## Recommended hosting

The project is configured for deployment on Vercel. Supabase is provisioned and managed separately.

## Pre-deployment checklist

- Confirm the production Supabase project and database.
- Review and apply the required migrations.
- Verify Row Level Security policies and Storage access.
- Rotate credentials that may have been committed in repository history.
- Configure required environment variables in the hosting provider.
- Set `NEXT_PUBLIC_SITE_URL` to the production canonical URL.
- Confirm public contact details and WhatsApp routing with the business owner.
- Run linting, type checking and a production build.
- Test customer registration, login, catalogue browsing, cart operations, order creation and admin workflows.
- Verify metadata, sitemap, robots rules and the configured custom domain.

## Vercel deployment

1. Import the repository into Vercel.
2. Select the intended production branch.
3. Add required environment variables in Vercel project settings.
4. Deploy a preview and complete acceptance checks.
5. Promote the verified build to production.
6. Configure the custom domain and confirm HTTPS and canonical metadata.

## Local production verification

```bash
npm ci
npm run lint
npm run typecheck
npm run build
npm start
```

A successful static review does not establish that external Supabase services, email delivery, payment collection or live order workflows are operational.
