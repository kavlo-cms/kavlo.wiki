# Getting Started

## Stack

- PHP 8.3+
- Laravel 13
- Inertia.js + Vue 3 + TypeScript
- Vite
- SQLite by default
- Spatie packages for permissions, media, and activity logging
- Lighthouse + GraphiQL for GraphQL tooling

## First-time setup

1. Install dependencies:

   ```bash
   composer install
   npm install
   ```

2. Prepare the environment:

   ```bash
   cp .env.example .env
   php artisan key:generate
   php artisan migrate
   ```

3. Seed the default roles and admin user:

   ```bash
   php artisan db:seed
   ```

4. Start the app:

   ```bash
   composer dev
   ```

## Default local data

The default environment uses SQLite, and the repository already contains `database/database.sqlite`.

The main seeder in `database/seeders/DatabaseSeeder.php`:

- creates core roles and permissions through `RolesAndPermissionsSeeder`
- discovers themes
- creates a default admin user
- activates the default theme if needed

Default seeded admin credentials:

| Email | Password |
| --- | --- |
| `admin@example.com` | `password` |

Change the password after the first login.

## Useful commands

| Command | Purpose |
| --- | --- |
| `composer dev` | Runs Laravel, queue listener, pail log output, and Vite together |
| `npm run dev` | Runs the frontend dev server |
| `npm run build` | Builds frontend assets |
| `composer test` | Runs Pint and the Laravel test suite |
| `composer ci:check` | Runs lint, format check, type check, and tests |

## Important routes

| Path | Purpose |
| --- | --- |
| `/` | Homepage or resolved page route |
| `/{slug}` | Catch-all public page rendering |
| `/search` | Public search |
| `/forms/{form:slug}/submit` | Form submission endpoint |
| `/admin` | Admin dashboard |
| `/health` | System health JSON |
| `/sitemap.xml` | Sitemap XML |
| `/graphql` | DataHub GraphQL endpoint |
| `/graphiql` | GraphiQL IDE |

## Project layout

| Path | Purpose |
| --- | --- |
| `app/` | Controllers, models, services, middleware, providers |
| `resources/js/` | Inertia/Vue admin application |
| `routes/` | Web and settings routes |
| `blocks/` | Shared block definitions and previews |
| `themes/` | Theme manifests, views, hooks, assets |
| `plugins/` | Plugin packages with manifests and entrypoints |
| `graphql/` | GraphQL schema |
| `tests/` | Unit and feature tests |

## Startup conventions

- The active theme is discovered and registered during boot through `App\Providers\ThemeServiceProvider`.
- Enabled plugins are booted through `App\Services\PluginManager`.
- Admin access requires `auth`, `admin.role`, and `admin.activity` middleware.
- Content route lookups are cached through `App\Services\ContentRouteRegistry`.
