# Architecture

## High-level structure

This CMS splits responsibilities between:

- **Laravel backend** for routing, persistence, authorization, rendering, caching, and operational services
- **Inertia/Vue admin** for content editing and administration
- **Blade theme layer** for public rendering
- **GraphQL/DataHub layer** for structured content delivery

The main application entry points are in `routes/web.php`.

## Public request flow

Public pages are handled by `App\Http\Controllers\PageController`.

### Resolution

1. `PageController::show()` receives the slug.
2. `App\Services\ContentRouteRegistry::resolvePage()` resolves that slug from a cached manifest.
3. The active theme slug is read from the `themes` table.
4. `App\Services\PageTypeManager::viewFor()` maps the page type to a theme view.
5. If the type-specific view does not exist, rendering falls back to `theme::pages.show`.

### Rendering

There are two main rendering shapes:

- **content mode** pages use `pages.content` and theme Blade views
- **builder mode** pages use structured `blocks` data and theme/core block rendering

The public page controller shares the page object into the view and renders HTML directly.

### Public caching

`App\Services\PublicPageCache` caches rendered HTML for:

- guest requests
- `GET` requests
- non-AJAX requests
- requests without query strings

This cache is flushed when routes or content are invalidated.

## Content route registry

`App\Services\ContentRouteRegistry` is one of the central services in the CMS.

It builds and caches a manifest of:

- pages
- menus
- forms

It is used for:

- public page resolution
- sitemap generation
- DataHub/GraphQL exposure
- menu and form lookups

When content changes, controllers frequently call `ContentRouteRegistry::forget()` to flush route, menu, and public page cache state.

## Admin architecture

The admin lives under `/admin` and is protected by:

- `auth`
- `admin.role`
- `admin.activity`

The admin route tree is defined in `routes/web.php` and served through Inertia pages under `resources/js/admin/`.

Key admin domains include:

- pages
- forms
- media
- users and permissions
- themes and plugins
- redirects and menus
- scripts and settings
- backups, cache, maintenance, analytics, activity

## Main models

| Model | Role |
| --- | --- |
| `App\Models\Page` | Core content entity with title, slug, type, blocks, metadata, SEO fields, scheduling, and editor mode |
| `App\Models\Revision` | Snapshot store for page restores |
| `App\Models\Form` | Builder-backed form definitions |
| `App\Models\FormSubmission` | Captured submission payloads |
| `App\Models\Menu` / `MenuItem` | Navigation trees |
| `App\Models\Redirect` | Redirect table with 301/302 mapping |
| `App\Models\Theme` | Theme discovery and active theme state |
| `App\Models\Plugin` | Plugin discovery and enabled state |
| `App\Models\Setting` | Global key-value settings |
| `App\Models\User` | Authenticated users with roles, permissions, 2FA, and API keys |

## Authorization model

The CMS uses Spatie Permission.

- Roles and permissions are seeded in `database/seeders/RolesAndPermissionsSeeder.php`
- Controllers call `$this->authorize(...)` for action-level checks
- The admin route group also uses permission middleware on individual resources
- `super-admin` bypasses all checks in `App\Providers\AppServiceProvider`

## Search, sitemap, and health

- **Search**: public search at `/search`, admin search at `/admin/search`
- **Sitemap**: `/sitemap.xml`
- **Health**: `/health`

These are backed by dedicated services and controllers rather than being mixed into page rendering.

## Operational patterns

Across the codebase, the common pattern is:

1. validate request input
2. authorize the action
3. update models or run a service
4. flush any related caches
5. return an Inertia redirect or JSON payload

That pattern shows up repeatedly in pages, forms, redirects, scripts, plugins, backups, and other admin tools.
