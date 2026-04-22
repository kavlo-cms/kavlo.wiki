This wiki explains how the CMS works from setup through runtime, content editing, extensibility, and operations. It is written from the codebase, not from assumptions about a typical Laravel app.

## What this CMS is

The project is a Laravel 13 CMS with:

- an Inertia/Vue 3 admin
- a dual-mode page editor
- a block system for pages and forms
- theme-based frontend rendering
- a constrained plugin runtime
- media, menus, redirects, forms, email templates, backups, analytics, and GraphQL/DataHub support

## How to use this wiki

1. Start with [Getting Started](Getting-Started) for installation and local development.
2. Read [Architecture](Architecture) for the overall request flow and system layout.
3. Read [Pages and Editor](Pages-and-Editor) and [Blocks](Blocks) to understand authoring.
4. Read [Themes](Themes) and [Plugins](Plugins) for the detailed authoring/runtime contracts for extensions.
5. Use [Admin Operations](Admin-Operations), [Users Roles and Permissions](Users-Roles-and-Permissions), and [Data and Integrations](Data-and-Integrations) for administration and integration work.

## Core ideas

### Public rendering

Public requests resolve through `App\Services\ContentRouteRegistry` and render through `App\Http\Controllers\PageController`. The active theme determines the final Blade view, and guest page responses may be cached by `App\Services\PublicPageCache`.

### Admin editing

Pages are edited in either:

- **builder mode** using structured blocks stored in `pages.blocks`
- **content mode** using Blade/HTML content stored in `pages.content`

The main editor lives in `resources/js/admin/Pages/Edit.vue`.

### Extensibility

- **Themes** define views, canvas styling, and page types.
- **Plugins** extend blocks, form actions, DataHub resources, admin navigation, and more through a scope-checked runtime.

### Operational tooling

The admin also exposes:

- forms and submissions
- menus and redirects
- media library
- scripts
- themes and plugins
- backups and restore checkpoints
- cache and maintenance controls
- analytics and activity logs
- GraphQL/DataHub visibility

## Main code locations

| Area | Path |
| --- | --- |
| Routes | `routes/web.php` |
| Public page rendering | `app/Http/Controllers/PageController.php` |
| Admin page management | `app/Http/Controllers/Admin/PageController.php` |
| Core models | `app/Models/` |
| Core services | `app/Services/` |
| Admin UI | `resources/js/admin/` |
| Themes | `themes/` |
| Plugins | `plugins/` |
| Blocks | `blocks/` and `themes/{theme}/blocks/` |

## Related pages

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Pages and Editor](Pages-and-Editor)
- [Blocks](Blocks)
- [Themes](Themes)
- [Plugins](Plugins)
- [Admin Operations](Admin-Operations)
- [Users Roles and Permissions](Users-Roles-and-Permissions)
- [Data and Integrations](Data-and-Integrations)
❯
❯
❯
❯
❯ cat Home.md -p
# CMS Wiki

This wiki explains how the CMS works from setup through runtime, content editing, extensibility, and operations. It is written from the codebase, not from assumptions about a typical Laravel app.

## What this CMS is

The project is a Laravel 13 CMS with:

- an Inertia/Vue 3 admin
- a dual-mode page editor
- a block system for pages and forms
- theme-based frontend rendering
- a constrained plugin runtime
- media, menus, redirects, forms, email templates, backups, analytics, and GraphQL/DataHub support

## How to use this wiki

1. Start with [Getting Started](Getting-Started) for installation and local development.
2. Read [Architecture](Architecture) for the overall request flow and system layout.
3. Read [Pages and Editor](Pages-and-Editor) and [Blocks](Blocks) to understand authoring.
4. Read [Themes](Themes) and [Plugins](Plugins) for the detailed authoring/runtime contracts for extensions.
5. Use [Admin Operations](Admin-Operations), [Users Roles and Permissions](Users-Roles-and-Permissions), and [Data and Integrations](Data-and-Integrations) for administration and integration work.

## Core ideas

### Public rendering

Public requests resolve through `App\Services\ContentRouteRegistry` and render through `App\Http\Controllers\PageController`. The active theme determines the final Blade view, and guest page responses may be cached by `App\Services\PublicPageCache`.

### Admin editing

Pages are edited in either:

- **builder mode** using structured blocks stored in `pages.blocks`
- **content mode** using Blade/HTML content stored in `pages.content`

The main editor lives in `resources/js/admin/Pages/Edit.vue`.

### Extensibility

- **Themes** define views, canvas styling, and page types.
- **Plugins** extend blocks, form actions, DataHub resources, admin navigation, and more through a scope-checked runtime.

### Operational tooling

The admin also exposes:

- forms and submissions
- menus and redirects
- media library
- scripts
- themes and plugins
- backups and restore checkpoints
- cache and maintenance controls
- analytics and activity logs
- GraphQL/DataHub visibility

## Main code locations

| Area | Path |
| --- | --- |
| Routes | `routes/web.php` |
| Public page rendering | `app/Http/Controllers/PageController.php` |
| Admin page management | `app/Http/Controllers/Admin/PageController.php` |
| Core models | `app/Models/` |
| Core services | `app/Services/` |
| Admin UI | `resources/js/admin/` |
| Themes | `themes/` |
| Plugins | `plugins/` |
| Blocks | `blocks/` and `themes/{theme}/blocks/` |

## Related pages

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Pages and Editor](Pages-and-Editor)
- [Blocks](Blocks)
- [Themes](Themes)
- [Plugins](Plugins)
- [Admin Operations](Admin-Operations)
- [Users Roles and Permissions](Users-Roles-and-Permissions)
- [Data and Integrations](Data-and-Integrations)
