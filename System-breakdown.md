# System Design

This document describes the architecture currently implemented in the repository. It is intended as a technical orientation, not a deployment runbook or a specification of planned features.

## Architecture at a glance

Conan Exiles Auction is a browser-rendered Angular single-page application. Netlify serves the compiled application and static assets. The browser uses Supabase for authentication, database access, and realtime events; a Supabase Edge Function coordinates secure bid placement with Discord and Postgres.

```mermaid
flowchart LR
    Browser["Browser: Angular SPA"]
    Netlify["Netlify CDN and SPA hosting"]
    SupabaseAuth["Supabase Auth"]
    Postgres["Supabase Postgres and RLS"]
    Realtime["Supabase Realtime"]
    Edge["Supabase Edge Function: place-bid"]
    Discord["Discord OAuth and REST API"]
    GitHub["GitHub repository and Actions"]

    Browser -->|static app and assets| Netlify
    Browser -->|OAuth, queries, mutations| SupabaseAuth
    Browser -->|auction reads and owner mutations| Postgres
    Browser -->|bid-change subscriptions| Realtime
    Browser -->|place-bid request| Edge
    Browser -->|guild list using provider token| Discord
    Edge -->|verify identity and guild membership| Discord
    Edge -->|validate and record bid| Postgres
    Postgres -->|broadcast bid_changed| Realtime
    GitHub -->|tagged production build and deploy| Netlify
    GitHub -->|migration and function deployment workflow| Postgres
```

## Frontend

The client is an Angular 22+ application using standalone components, Angular Router, signals for local reactive state, RxJS for the authentication stream, and reactive forms for auction creation and bidding. Tailwind CSS and component styles provide the UI.

### Routes

| Route | Component | Behavior |
| --- | --- | --- |
| `/` | `Login` | Guest entry page; signed-in users are redirected to `/guilds`. |
| `/guilds` | `GuildSelector` | Lists the signed-in user's Discord servers. |
| `/guilds/:guildId` | `GuildDashboard` | Lists active, unexpired auctions for a server and opens the create-auction form. |
| `/auctions/:auctionId` | `AuctionDetail` | Shows auction information and bids, and provides owner actions and bid submission. |

The guild and auction routes use a signed-in guard. The root route redirects signed-in users to the server selector.

### Main components and services

- `App` owns the root view, current-user stream, global loading state, and guest-facing content.
- `SupabaseService` creates the Supabase client, observes auth-state changes, starts Discord OAuth, and requests the user's Discord guild list.
- `Auction` is the data-access service for guilds, auctions, bids, mutations, and realtime subscriptions.
- `GuildSelector`, `GuildDashboard`, and `AuctionDetail` implement the primary server and auction flows.
- `AuctionForm` handles create/update form state and validation.
- Shared UI components include the page title, button, and home-screen “What's New?” panel. The latter fetches the deployed `CHANGELOG.md`.
- `LoadingService` exposes a shared loading signal; individual components use signals for their view state.

The browser calls Discord's `/users/@me/guilds` endpoint to display guilds. It also loads guild counts and feature data where available. Discord avatar and guild-icon images are loaded from Discord's CDN.

## Data model

The Supabase migrations define three application tables:

| Table | Purpose and notable fields |
| --- | --- |
| `guilds` | Discord server reference, with `discord_guild_id`, `guild_name`, and creation time. |
| `auctions` | Auction owner, server ID, title, description, blind/open setting, JSONB currency-and-weight list, status, end time, and creation time. `guild_id` references the server's Discord ID. |
| `bids` | Auction ID, bidder Discord identity, currency symbol, amount, calculated weight, and creation time. |

Auction status values include `DRAFT`, `ACTIVE`, `ENDED`, and `CANCELLED`. The supported currency symbols and labels are defined in the frontend and each auction stores its selected currencies and weights.

Migrations live in `supabase/migrations/` and are applied in timestamp order. Current migrations establish the schema, use Discord guild IDs for auction references, restrict auction mutations to their seller, and move bid access behind database functions and the Edge Function.

## Important request flows

### Sign-in and server selection

1. The client starts Supabase OAuth with Discord using the `identify` and `guilds` scopes.
2. Supabase returns an authenticated session and a Discord provider token.
3. The client uses that provider token to retrieve the user's guilds from Discord.
4. Selecting a guild upserts its Discord ID and name into `guilds`, then navigates to its dashboard.

### Auction management

The dashboard reads auctions for the selected Discord guild, filtering to `ACTIVE` auctions whose `end_time` is in the future. Auction creation and owner edits/deletes use the Supabase client; database row-level security (RLS) policies enforce the seller identity for auction writes.

Expiration is based on `end_time` in application queries, the detail view, and bid validation. No scheduled expiry worker is defined in this repository.

### Bid submission and updates

1. The client sends the auction ID, selected currency, amount, and current Discord provider token to the `place-bid` Edge Function. The Supabase client also sends the user's Supabase access token in the request authorization header.
2. The function validates the request and Supabase user, checks the Discord token and linked Discord identity, and confirms the user belongs to the auction's Discord server.
3. The function calls the `place_auction_bid` Postgres function using the service-role client.
4. The database function locks the auction row, rechecks that bidding is open and the bidder is not the seller, validates that the currency is configured with a positive integer weight, and ensures the weighted bid is valid and exceeds the current highest bid. It then inserts the bid.
5. A database trigger broadcasts `bid_changed` on the auction's private Realtime topic. The detail component responds by reloading bid history.

Bid reads use the `get_auction_bids` database function. Direct table-level bid reads and inserts are revoked by the secure-bidding migration.

## Production infrastructure and release

- **Web hosting:** Netlify serves the production site at `https://auction.aymkh.tn`. The site is built with `npm run build -- --configuration production` and publishes `dist/conan-exiles-auction/browser`.
- **Static files:** Angular copies files from `public/` into the browser build output. `CHANGELOG.md` is also copied to the output root for the What's New panel.
- **Single-page routing:** `netlify.toml` rewrites unknown paths to `/index.html` so Angular routes work on direct navigation. As a result, a missing static-file path can return the app HTML with HTTP 200; verify the response content type as well as the status when debugging an asset URL.
- **Production releases:** `npm run release -- patch|minor|major` checks for a clean worktree, runs tests, bumps the package version, folds `[Unreleased]` changelog entries into a dated release, commits, tags, and pushes. The `v*` tag triggers `.github/workflows/deploy-netlify.yml`, which creates a GitHub Release, builds the production app, and deploys it to Netlify.
- **Database and Edge Function delivery:** `.github/workflows/db-migration.yml` runs on pushes to `master` that change Supabase migrations or functions, and on manual dispatch. It links the Supabase project, applies migrations, and deploys `place-bid`.
- **Backend:** Supabase provides OAuth-backed Auth, Postgres, RLS, RPC functions, Realtime, and the `place-bid` Deno Edge Function.

Angular's production environment configuration contains the Supabase URL and publishable/anon key used by the browser. These are client configuration, not service credentials. Deployment credentials, the database password, and the Edge Function service-role key are supplied through GitHub Actions secrets and Supabase's function environment; privileged service-role credentials must not be added to the frontend.

The development server uses `environment.development.ts`; production builds replace the environment with `environment.production.ts`. The root `environment.ts` re-exports the production configuration.

## Security boundaries

- The browser is an untrusted client. Route guards and UI checks improve navigation and UX but are not the authorization boundary.
- Auction read access is public at the database policy layer; auction create/update/delete operations are restricted by RLS to the seller's authenticated user ID.
- Bid submission is not a direct client insert. The Edge Function verifies Supabase and Discord identities and guild membership before invoking the privileged database function.
- Bid rules are revalidated in Postgres within a transaction that locks the auction row, so client-side validation is not trusted for correctness.
- The service-role key is used only by the Edge Function and is not included in the Angular environment.
- Guild-table policies are defined separately from auction-owner policies; changes to guild authorization should be reviewed against the policies in the migrations.

## Local development

- Install dependencies with `npm ci`.
- Run the development server with `npm start`.
- Build the production bundle with `npm run build`.
- Run tests with `npm test` (the release helper uses `npm test -- --watch=false`).

The Node.js version used by CI and Netlify is recorded in `.nvmrc`.
