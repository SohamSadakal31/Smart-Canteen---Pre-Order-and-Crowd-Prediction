# Smart Canteen

Smart Canteen is a college canteen prototype for food pre-orders and crowd-aware seat booking. Students can check live seat availability, reserve a seat for dine-in, place takeaway orders, and track order progress.

- Browse the menu, customize items, and build a cart.
- Hold a seat for five minutes while completing checkout.
- View current occupancy and preparation estimates that account for occupancy.
- Follow order status and view past orders. Checkout simulates payment.

The app uses Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Zustand, and Supabase for authentication, Postgres, and Realtime.

## Run locally

You need Node.js 20.9 or newer, npm, and a Supabase project for development.

1. Install the locked dependencies with `npm ci`.
2. Copy `.env.local.example` to `.env.local`. On PowerShell, run `Copy-Item .env.local.example .env.local`. On macOS or Linux, run `cp .env.local.example .env.local`.
3. Set `NEXT_PUBLIC_SUPABASE_URL` to your Supabase project URL and `NEXT_PUBLIC_SUPABASE_ANON_KEY` to its publishable key or legacy `anon` key. Keep `.env.local` private and keep Supabase secret keys, `service_role` keys, and database passwords out of all `NEXT_PUBLIC_` variables.
4. In the SQL Editor for a fresh Supabase project, run [`supabase/schema.sql`](supabase/schema.sql), then [`supabase/seed.sql`](supabase/seed.sql). The schema adds `seat_bookings` and `orders` to the Realtime publication. The seed adds sample tables, seats, and menu items.
5. Run `npm run dev`, then open [http://localhost:3000](http://localhost:3000). Create a test account and sign in. If email confirmation is enabled, set the Supabase Auth Site URL to `http://localhost:3000` for local testing and confirm your email before signing in.

## Main routes

| Route | Purpose |
| --- | --- |
| `/login`, `/signup` | Account access |
| `/dashboard` | Active orders and canteen occupancy |
| `/canteen` | Live seat map and reservations |
| `/menu` | Menu, customizations, and cart |
| `/checkout` | Order review and simulated payment |
| `/orders` | Order history and status |
| `/profile` | Account details and dining preferences |

## Project notes

- Authentication is enabled by default. Use a test Supabase project and test data until the booking functions enforce caller ownership and the dependency audit findings are addressed.
- The SQL schema includes an optional `pg_cron` job for cleaning up expired bookings. Enable it in the development project if you want automatic cleanup.
- The seeded menu works without photos. The local demo photos in `public/photoscanteen/` are excluded from Git pending confirmation of redistribution rights.
