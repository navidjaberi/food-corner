# Food Corner

I first built Food Corner during my frontend internship with the Next.js Pages Router, Redux and Firebase. I later rebuilt it with React 19, the Next.js 16 App Router, Server Actions and Supabase. The current app includes a responsive customer ordering flow, an admin dashboard and dark mode.

**Live demo:** https://food-corner-beta-gray.vercel.app

The app has two roles:

- **Customers** browse the menu, order food, save favorites, write reviews and change their avatar.
- **Admins** manage the menu (add, edit and delete foods) and follow all orders from a dashboard.

![Home page](docs/screenshots/home.png)

## Try it

Use the live demo to browse the menu and try the customer flow. To explore the admin dashboard, create a dedicated admin account in your own Supabase project using the setup steps below.

## Features

- Menu with search and category filters (data is loaded on the server)
- Food detail pages with dynamic metadata
- Sign up / sign in with Supabase Auth
- Admin dashboard: orders list with status filters, change order status, manage the menu
- Add and edit foods with image upload to Supabase Storage
- Cart saved in `localStorage`, checkout creates an order in the database
- Reviews with a 1-5 star rating and an average rating for each food
- Favorites saved per user
- Profile page with avatar upload, display name, order status, favorites and password change
- Confirm modals for signing out and deleting
- Separate "Owner login" page for the admin account
- Customers need their current password to change it
- Protected pages (`/admin`, `/profile`) using Next.js proxy
- Dark mode (follows the system setting, can be toggled and is saved in a cookie)
- Responsive layout with a mobile menu

| Menu (dark mode) | Mobile |
| --- | --- |
| ![Menu](docs/screenshots/menu-dark.png) | ![Mobile](docs/screenshots/mobile.png) |

![Admin dashboard](docs/screenshots/admin.png)

## Tech stack

- [Next.js 16](https://nextjs.org/) with the App Router, Server Components and Server Actions
- [React 19](https://react.dev/) (`useActionState`, `useTransition`)
- [Supabase](https://supabase.com/) for the database, auth and file storage
- CSS Modules with CSS variables for theming
- [lucide-react](https://lucide.dev/) for icons
- [Vitest](https://vitest.dev/) for unit tests

## Architecture

Server Components load the menu. Server Actions handle checkout and authenticated updates. Supabase provides authentication, Postgres data and file storage. The cart stores local state in the browser.

```
app/
  page.js              home page
  foods/               menu, food details, reviews and favorites
  admin/               dashboard for orders and the menu (admins only)
  cart/                cart page and checkout action
  login/               sign in / sign up
  profile/             avatar, orders, favorites and password change
components/            shared UI components
context/CartContext.js cart state (useReducer + localStorage)
lib/                   supabase clients, data functions and helpers
supabase/              database schema and seed data
proxy.js               refreshes the session and protects pages
```

## Authentication and security

Supabase Auth manages sessions. Row Level Security policies scope access to orders, favorites and admin data. The checkout Server Action reads current menu prices from the database and calculates the order total on the server.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run unit tests |

## Run it locally

Use Node.js 22, matching CI, and a [Supabase](https://supabase.com/) project.

1. In the Supabase **SQL Editor**, run `supabase/schema.sql`, `supabase/seed.sql` and `supabase/roles-and-reviews.sql` in this order.
2. Create a dedicated user in **Authentication > Users > Add user**. Confirm it and assign the admin role using its email address:

```sql
update public.profiles set role = 'admin'
where id = (select id from auth.users where email = 'your-admin@example.com');
```

3. Copy `.env.example` to `.env.local` and set `NEXT_PUBLIC_SUPABASE_URL` to your project URL and `NEXT_PUBLIC_SUPABASE_ANON_KEY` to your public anon key.
4. Install and start:

```bash
npm ci
npm run dev
```

New accounts are customers by default.

## Testing and CI

Run `npm test` for the Vitest unit suite covering cart calculations, ratings and formatting. GitHub Actions runs `npm ci`, lint, unit tests and a production build on pushes to `master` and on pull requests.
