This guide walks through hosting a separate Conan Exiles Auction instance on your own domain. The production frontend is served by Netlify; Supabase provides authentication, the database, realtime updates, and the bid Edge Function; Discord supplies OAuth and server membership information.

## What you need

- A GitHub account and permission to create a fork.
- A Discord account that can create a Discord application.
- A Supabase account.
- A Netlify account and a domain you control.
- Node.js `24.21.0` and npm for local development and releases. The project records its Node version in `.nvmrc`.

## 1. Fork the repository

1. Fork the project to your GitHub account or organization.
2. Clone your fork and work from its default branch:

   ```sh
   git clone https://github.com/<your-account>/conan-exiles-auction.git
   cd conan-exiles-auction
   ```

3. Confirm that GitHub Actions are enabled for the fork.
4. The database workflow currently listens for changes on the `master` branch. If your fork uses another default branch, update the branch filter in [db-migration.yml](../.github/workflows/db-migration.yml).

<img width="1212" height="591" alt="image" src="https://github.com/user-attachments/assets/9a351b64-a3b3-44b3-bacb-b80e0f65b2ec" />

## 2. Create a Supabase project

1. Create a Supabase project. Choose a region near your users and save the database password securely.
2. In **Project Settings → API**, copy the project URL and the publishable (anon) key. These values are used by the browser application.
3. In **Project Settings → General**, note the project reference ID. You will need it for GitHub Actions.
4. Keep production and development data separate. For local development, preferably create a second Supabase project and use its URL/key in `environment.development.ts`.

<img width="1448" height="591" alt="image" src="https://github.com/user-attachments/assets/a04ad366-7cef-463a-8994-aa91a006b68d" />
<img width="1448" height="591" alt="image" src="https://github.com/user-attachments/assets/c4125e63-10bc-4612-bd50-d277c3ab522e" />


### Configure the browser application

Update the two fields in [environment.production.ts](../src/environments/environment.production.ts) to your project's Supabase URL and publishable key. These browser values are public configuration; RLS and server-side checks must protect the data. Never put a database password or service-role key in the Angular environment.

If you will run the app locally, configure [environment.development.ts](../src/environments/environment.development.ts) with your development Supabase project. `npm start` uses the development configuration; production builds use the production file.

<img width="1134" height="591" alt="image" src="https://github.com/user-attachments/assets/df960860-d35f-4057-93be-d1ea6daa7299" />

## 3. Create a Discord application and configure OAuth

The app uses Discord OAuth through Supabase. It does not require a Discord bot or bot token.

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and create an application for your instance.
2. In **OAuth2**, add the Supabase callback URL to the application's redirect URLs. Use the exact callback shown by your Supabase project; it is typically:

   ```text
   https://<project-ref>.supabase.co/auth/v1/callback
   ```

3. Copy the Discord **Client ID** and **Client Secret**.
4. In Supabase, open **Authentication → Providers → Discord**, enable the provider, and enter the Client ID and Client Secret.
5. In Supabase **Authentication → URL Configuration**, set the Site URL to your production origin, for example:

   ```text
   https://auction.example.com
   ```

6. Add the exact application redirect destinations to the allowed redirect URLs:

   ```text
   https://auction.example.com/guilds
   http://localhost:4200/guilds
   ```

   Add local or preview URLs only if you use them. The application asks Discord for the `identify` and `guilds` OAuth scopes.

Keep the Discord Client Secret in the Supabase provider configuration only. Do not commit it or put it in frontend environment files.

<img width="1437" height="808" alt="image" src="https://github.com/user-attachments/assets/a034dd95-7ccc-4f0d-8103-284cedfcbfaf" />
<img width="1437" height="808" alt="image" src="https://github.com/user-attachments/assets/d3c2dd84-1baf-4056-988c-31a886e8c249" />
<img width="1437" height="808" alt="image" src="https://github.com/user-attachments/assets/e05ffffa-b731-4dc7-a132-ca3ad22dfa50" />

## 4. Create and configure a Netlify site

The repository's GitHub Actions workflow deploys a production build to a Netlify site by site ID. Netlify does not need to build the app from a connected Git repository.

1. Create a site in Netlify for your fork.
2. In the Netlify site settings, copy the **Site ID**.
3. Create a Netlify personal access token with permission to deploy to that site.
4. Add your private domain in **Domain management**. Follow Netlify's DNS instructions for the records it provides, then wait for DNS verification and HTTPS provisioning.
5. Decide on one canonical origin, such as `https://auction.example.com`, and use it consistently in the Netlify domain settings and Supabase URL Configuration.

The Netlify configuration is in [netlify.toml](../netlify.toml). It publishes `dist/conan-exiles-auction/browser` and includes an SPA fallback for Angular routes.

## 5. Add GitHub Actions secrets

In your fork, open **Settings → Secrets and variables → Actions** and add these repository secrets:

| Secret | Used by | Value |
| --- | --- | --- |
| `NETLIFY_AUTH_TOKEN` | Production site deployment | The Netlify personal access token. |
| `NETLIFY_SITE_ID` | Production site deployment | The Site ID for the Netlify site created above. |
| `SUPABASE_ACCESS_TOKEN` | Database/function workflow | A Supabase personal access token for the account that owns the project. |
| `SUPABASE_PROJECT_ID` | Database/function workflow | The Supabase project reference ID. |
| `SUPABASE_DB_PASSWORD` | Database migration workflow | The database password for the Supabase project. |

The Discord Client Secret is configured in the Supabase Auth provider, not in GitHub Actions. The Supabase Edge Function uses the project's runtime configuration, including its service-role key; do not copy privileged credentials into the browser application.

<img width="1437" height="808" alt="image" src="https://github.com/user-attachments/assets/9a24b851-985d-492c-9837-169fcb516e6b" />


## 6. Deploy the database and Edge Function

The repository contains ordered migrations in `supabase/migrations/` and the `place-bid` function in `supabase/functions/`. The `Deploy Supabase Migrations` workflow applies the migrations and deploys this function.

1. Confirm all three `SUPABASE_*` secrets are set.
2. If your default branch is `master`, push a change to `supabase/migrations/` or `supabase/functions/` to trigger the workflow. For an initial deployment with no such change, run the workflow manually from **Actions → Deploy Supabase Migrations → Run workflow**.
3. Wait for the workflow to complete successfully before testing auction creation or bidding.

The workflow uses the Supabase CLI to link to your project, push the remote database migrations, and deploy `place-bid`. Review the migration files before applying them to an existing project; the initial migration creates the application tables.

## 7. Deploy the frontend

The production deployment workflow runs when a `v*` tag is pushed. It builds the app with the production configuration and deploys the resulting static files to the Netlify site configured by `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID`.

The recommended release path is:

1. Commit your configuration changes and ensure the worktree is clean.
2. Run the tests:

   ```sh
   npm ci
   npm test -- --watch=false
   ```

3. Run the release helper with the appropriate version bump:

   ```sh
   npm run release -- patch
   ```

   Use `minor` or `major` instead when appropriate. The helper bumps the package version, folds `[Unreleased]` changelog entries into a dated release, commits, tags, and pushes the branch and tag. The tag starts the Netlify deployment workflow.

The release helper requires Git push access to your fork. The workflow also needs permission to create a GitHub Release; the repository workflow declares `contents: write`.

If you do not want to use the release helper, you can deploy manually using the same production build and Netlify publish directory, but doing so will not create the GitHub Release or follow the project's automated versioning process.

## 8. Verify the instance

After both workflows succeed:

1. Open your canonical HTTPS domain and confirm the application loads.
2. Sign in with Discord. If OAuth fails, check that the Supabase callback URL is registered in the Discord application and that the app's `/guilds` destination is in Supabase's allowed redirect URLs.
3. Confirm your Discord servers load and that a server dashboard can be opened.
4. Create an auction, then confirm the detail page and currency icons load.
5. Test bidding with a different Discord account that belongs to the auction's server. Confirm the bid appears in the history and updates in realtime.
6. Check the Netlify deployment's file browser for the built assets if an image is missing. A request returning HTTP 200 is not sufficient with the SPA fallback; verify that the response is an image rather than the application HTML.
