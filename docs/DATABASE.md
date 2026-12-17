# Database and Supabase

## Migration workflow

The SQL migration files in `supabase/migrations/` define the schema, seed data, notifications, reviews, storage configuration, indexes and security-policy changes.

For a new environment:

1. Create a Supabase project.
2. Review the SQL files in `supabase/migrations/`.
3. Apply migrations in their intended dependency order using the Supabase SQL Editor or Supabase CLI.
4. Verify expected tables, functions, triggers, policies and indexes.
5. Configure the product image bucket and confirm its intended public/private access model.
6. Provision an administrator through a controlled database-owner process.

Some migration filenames use overlapping numbering. Review dependencies before applying them. Do not blindly replay migrations against a production database.

## Main data domains

- `profiles`: application profile linked to Supabase Auth users
- `categories`: product categories
- `products`: catalogue records, prices, stock and publication state
- `product_images`: product image references
- `orders` and `order_items`: customer orders and line items
- `analytics_events`: basic application event tracking
- `notifications` and `reviews`: supporting features introduced by later migrations

## Row Level Security

The initial migration enables Row Level Security on core tables and defines policies for public catalogue reads, customer-owned records and administrator operations. Later migrations adjust several policies and function permissions.

Before production launch, test policies using anonymous, authenticated-customer and administrator sessions. Verify order creation, order-item insertion, customer profile updates, review submission, storage reads and administrative mutations. Database policies must enforce authorization independently of interface controls.

## Administrator provisioning

Do not expose an unrestricted public role-promotion operation. Provision administrators through a trusted database-owner process, verify the target account, and confirm that role-promotion functions cannot be executed by anonymous or ordinary authenticated users.
