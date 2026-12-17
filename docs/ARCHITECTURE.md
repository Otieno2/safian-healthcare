# System Architecture

## Overview

Safian Healthcare is a web commerce application built with the Next.js App Router. The application is rendered through Next.js pages and reusable React components. Supabase provides authentication, relational data storage and product-image storage.

## Main layers

- **Presentation:** `src/app/` contains routes, layouts, loading and error boundaries, and API route handlers. `src/components/` contains reusable landing-page, layout, product, shop, order, review and UI components.
- **Application services:** `src/lib/` contains site configuration, environment access, data helpers, notification utilities, rate limiting and Supabase client factories. `src/store/` contains client-side state. `src/types/` contains shared TypeScript types.
- **Data and identity:** Supabase Auth manages user identity. PostgreSQL stores profiles, product catalogues, orders, order items, analytics events and related records. SQL migrations are maintained in `supabase/migrations/`. Supabase Storage is used for product imagery.

## Request and data flow

1. A customer visits the Next.js application.
2. Catalogue data is read from the application data layer and Supabase where configured.
3. Authentication is handled through Supabase Auth and cookie-aware server/browser clients.
4. Cart state is maintained client-side.
5. Order creation and subsequent order operations use application routes and database policies.
6. Administrative pages and endpoints rely on authorization state and database-level access controls.

## Deployment topology

The repository is configured for deployment on Vercel. A deployment consists of the Next.js application, a separately managed Supabase project, hosting environment variables, database migrations and Storage policies.
