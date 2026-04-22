## Purpose

Plugins extend the CMS without patching core code. The plugin runtime is intentionally constrained: plugins do not register Laravel service providers or bootstrappers directly. Instead, they expose a manifest, implement a single entrypoint contract, and use a scope-checked `PluginContext`.

That design gives you extension points for content, forms, DataHub, admin navigation, media usage, storage, and outbound HTTP while keeping the runtime inspectable and easier to secure.

## Mental model

A plugin in this CMS is:

1. a directory under `plugins/{slug}/`
2. a `plugin.json` manifest
3. an entrypoint class that implements `App\Contracts\PluginBase`
4. optional migrations, models, views, assets, and helper classes
5. a set of registrations made during `boot(PluginContext $context)`

Core code discovers plugins from disk, validates the manifest, stores metadata in the `plugins` table, and boots only enabled plugins.

## Main code locations

| Area | Path |
| --- | --- |
| Entrypoint contract | `app/Contracts/PluginBase.php` |
| Manifest schema loader | `app/Services/PluginConfigManifest.php` |
| Manifest normalization / scope rules | `app/Plugins/PluginManifest.php` |
| Runtime context | `app/Plugins/PluginContext.php` |
| Plugin manager | `app/Services/PluginManager.php` |
| Scoped storage helper | `app/Plugins/PluginStorage.php` |
| Scoped HTTP helper | `app/Plugins/PluginHttpClient.php` |
| Hook system | `app/Services/HookManager.php` |
| Example implementation | `plugins/example-seo/` |

## Lifecycle

### 1. Discovery

`App\Services\PluginManager::discover()` scans `plugins/`, reads each `plugin.json`, validates it, and syncs records into the `plugins` table.

Important behaviors:

- invalid manifests can be ignored during discovery when the manager is running in a tolerant mode
- removed plugin directories are deleted from the `plugins` table
- manifest-derived values such as `scopes` and `update_url` are exposed to the admin UI

### 2. Enable

`PluginManager::enable()`:

1. reads the plugin manifest from disk
2. guards plugin-declared sources
3. runs plugin migrations if allowed
4. resolves and boots the entrypoint
5. marks the plugin as enabled in the database

This means activation is not just a flag flip. It is the moment where installer-like side effects happen.

### 3. Boot on application startup

`PluginManager::bootPlugins()`:

- reads enabled plugin slugs from the database
- re-reads each plugin manifest from disk
- boots only enabled plugins
- disables a plugin automatically if boot throws

So a broken plugin can self-disable at runtime rather than taking down the whole boot sequence indefinitely.

### 4. Disable

`PluginManager::disable()` only sets `is_enabled = false`. It does not roll back migrations or remove plugin data. Plugin uninstall is currently a manual operational concern.

## Directory structure

A realistic plugin layout looks like this:

```text
plugins/example-plugin/
├── plugin.json
├── ExamplePlugin.php
├── database/
│   └── migrations/
├── Models/
├── views/
├── assets/
└── support/
```

There is no required file naming convention beyond the manifest and a valid entrypoint class, but keeping migrations under `database/migrations` matches the default behavior expected by `PluginManifest`.

## Manifest: `plugin.json`

Manifest validation happens in two stages:

1. **schema validation** via `App\Services\PluginConfigManifest` and `resources/schemas/plugin.schema.json`
2. **runtime normalization / guardrails** via `App\Plugins\PluginManifest::fromConfig()`

### Required fields

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | Human-readable plugin name |
| `entrypoint` | yes | Fully-qualified class name implementing `App\Contracts\PluginBase` |

### Supported fields

| Field | Type | Purpose |
| --- | --- | --- |
| `slug` | string | Optional declared slug; directory name remains authoritative for install/discovery |
| `version` | string | Displayed version metadata |
| `description` | string | Admin-facing description |
| `author` | string | Author metadata |
| `update_url` | string URI | Optional remote release/update endpoint |
| `entrypoint` | string | Entrypoint class |
| `provider` | string | Legacy field; rejected as a migration path from old provider-based plugins |
| `scopes` | string[] | Capabilities in `<object>:<read|write>` form |
| `migrations` / `migration_paths` | string or string[] | Relative migration directories inside the plugin |
| `model_namespace` / `models` | string | Namespace of plugin-owned models |
| `admin_nav` | object[] | Admin navigation entries |

### Example manifest

From `plugins/example-seo/plugin.json`:

```json
{
  "$schema": "../../resources/schemas/plugin.schema.json",
  "name": "Example SEO Plugin",
  "slug": "example-seo",
  "version": "1.0.0",
  "description": "Example constrained-runtime plugin showing admin nav, a page-builder block, a page type, forms, DataHub, media, storage, and HTTP capabilities.",
  "author": "Kavlo Team",
  "entrypoint": "Plugins\\ExampleSeo\\ExampleSeoPlugin",
  "scopes": [
    "admin_nav:write",
    "datahub:write",
    "forms:write",
    "hooks:write",
    "http:write",
    "media:read",
    "migrations:write",
    "models:read",
    "storage:write"
  ],
  "model_namespace": "Plugins\\ExampleSeo\\Models"
}
```

### Validation rules that matter

`App\Plugins\PluginManifest` adds several behavioral rules on top of the JSON schema:

- `entrypoint` is mandatory
- legacy `provider`-only plugins are rejected
- scopes must use the exact `object:read` or `object:write` format
- only these scope objects are allowed:
  - `admin_nav`
  - `datahub`
  - `forms`
  - `hooks`
  - `http`
  - `media`
  - `migrations`
  - `models`
  - `storage`
- migration paths require `migrations:write`
- `model_namespace` requires `models:read` or `models:write`
- `admin_nav` requires `admin_nav:write`

Also note that `PluginManifest::hasScope()` treats `write` as implying `read` for the same object.

## Entrypoint contract

Plugins must implement:

```php
namespace App\Contracts;

use App\Plugins\PluginContext;

interface PluginBase
{
    public function boot(PluginContext $context): void;
}
```

Runtime constraints enforced by `PluginManager::resolveEntrypoint()`:

- the class must exist or be loadable from plugin PHP files
- it must implement `App\Contracts\PluginBase`
- its constructor must not require arguments

That means dependency injection is not the extension model here. If the plugin needs services, it should resolve them at runtime or use what `PluginContext` exposes.

## `PluginContext`: the public plugin API

`App\Plugins\PluginContext` is the main authoring surface. If you are writing plugin documentation or examples, this is the class to mirror.

### Metadata and path helpers

| Method | Purpose |
| --- | --- |
| `slug(): string` | Returns the plugin slug |
| `tablePrefix(): string` | Returns a plugin-prefixed table name seed like `plugin_example_seo_` |
| `path(string $relative = ''): string` | Resolves paths inside the plugin directory |
| `hasScope(string $scope): bool` | Checks whether the plugin has a capability |

These are safe helpers for plugin-owned file lookups and naming.

### Hook registration

| Method | Scope required | Purpose |
| --- | --- | --- |
| `addFilter(string $hook, callable $callback, int $priority = 10)` | `hooks:write` | Register a filter |
| `addAction(string $hook, callable $callback, int $priority = 10)` | `hooks:write` | Register an action |

This is the lowest-level extensibility surface. Most plugin behavior can be built out of hook registrations.

### Structured registrations

| Method | Scope required | Purpose |
| --- | --- | --- |
| `registerAdminNav(array $items)` | `admin_nav:write` | Append admin navigation entries |
| `registerFormBlock(array $block)` | `forms:write` | Add form-builder blocks |
| `registerFormAction(array $action)` | `forms:write` | Add form submission actions |
| `registerEmbeddableForm(array $form)` | `forms:write` | Register plugin-backed embeddable forms |
| `registerDataHubChannel(array $channel)` | `datahub:write` | Add DataHub channels |
| `registerDataHubResource(array $resource)` | `datahub:write` | Add DataHub resources |
| `registerMediaUsage(callable $resolver)` | `media:read` | Contribute media usage references |

### Stateful helpers

| Method | Scope required | Purpose |
| --- | --- | --- |
| `storage(): PluginStorage` | `storage:read` / `storage:write` depending on operation | Plugin-scoped file storage |
| `http(): PluginHttpClient` | `http:read` / `http:write` depending on operation | Plugin-scoped HTTP client |

## What each registration expects

### `registerAdminNav()`

Takes an array of nav entries with:

- `group` (required)
- `title` (required)
- `href` (required)
- `icon` (optional)
- `permission` (optional)

The entries are appended onto the `admin.nav` filter consumed by `HandleInertiaRequests`.

### `registerFormBlock()`

Adds a form-builder block to the `form_builder.blocks` filter.

Expected keys are not schema-enforced by one dedicated class, but the runtime expects the same general block shape used by the builder:

- `type`
- `label`
- optional `description`
- optional `group`
- optional `icon`
- optional `fields`
- optional `defaultData`
- optional `source`

The context auto-fills `source` with the plugin slug when omitted.

### `registerFormAction()`

Adds an action to the `form_actions` filter.

Required:

- `key`
- `label`
- `handler` (must be callable)

Optional:

- `description`
- `source`
- `fields`

The handler receives:

```php
function (Form $form, array $data, Request $request, array $config): array
```

The example SEO plugin uses this to persist submission snapshots to plugin storage and optionally POST them to an external endpoint.

### `registerEmbeddableForm()`

Adds a plugin-managed form-like unit to the `embeddable_forms` filter.

Useful keys:

- `key`
- `label`
- `description`
- `view`
- `render`
- `preview_blocks`
- `preview_html`

`EmbeddableFormRegistry::renderRegistered()` prefers:

1. callable `render`
2. Blade `view`

For the editor, `preview_blocks` and `preview_html` provide palette/preview support.

### `registerDataHubChannel()`

Adds a channel to `datahub.channels`.

The core registry uses keys such as:

- `key`
- `label`
- `type`
- `endpoint`
- `path`
- `ide_path`
- `ide_url`
- `description`
- `visibility`
- `queries`

Plugins are free to append similar channel objects.

### `registerDataHubResource()`

Adds a resource to `datahub.resources`.

Common keys:

- `key`
- `label`
- `description`
- `source`
- `fields`
- `supports`
- `model`
- `graphql_type`
- `record_count`
- `generated_routes`

### `registerMediaUsage()`

Takes a resolver callable:

```php
function (Media $media): array
```

Each returned item is normalized into:

- `type`
- `label`
- `href`
- `context`

This feeds media usage lookup surfaces in the admin.

## `PluginStorage`

`App\Plugins\PluginStorage` keeps plugin file access namespaced under:

- private: `storage/app/plugins/{slug}/...`
- public: `{public-root}/plugins/{slug}/...`

### Methods

| Method | Notes |
| --- | --- |
| `root(string $visibility = 'private')` | Absolute root path |
| `path(string $path = '', string $visibility = 'private')` | Absolute path to a plugin-relative file |
| `put(string $path, string $contents, string $visibility = 'private')` | Write file |
| `get(string $path, string $visibility = 'private')` | Read file or `null` |
| `exists(string $path, string $visibility = 'private')` | Existence check |
| `delete(string $path, string $visibility = 'private')` | Delete file |
| `files(string $path = '', string $visibility = 'private')` | List plugin-relative files |
| `makeDirectory(string $path = '', string $visibility = 'private')` | Create directory |
| `url(string $path)` | Public URL for a public file |

Guardrails:

- read operations require `storage:read` (or `storage:write`, which implies read)
- write operations require `storage:write`
- path traversal like `../` is rejected

## `PluginHttpClient`

`App\Plugins\PluginHttpClient` wraps Laravel’s HTTP client with scope checks and a small, immutable configuration API.

### Configuration methods

| Method | Purpose |
| --- | --- |
| `withHeaders(array $headers)` | Add headers |
| `acceptJson()` | Set `Accept: application/json` |
| `asJson()` | Set JSON headers |
| `baseUrl(string $baseUrl)` | Set base URL |
| `timeout(int $seconds)` | Set request timeout |
| `connectTimeout(int $seconds)` | Set connect timeout |

### Request methods

| Method | Scope rules |
| --- | --- |
| `get()` | Requires `http:read` |
| `request('GET' / 'HEAD' / 'OPTIONS', ...)` | Requires `http:read` |
| `post()` | Requires `http:write` |
| `request()` with mutating verbs | Requires `http:write` |

### Guardrails

- only `http` and `https` URLs are allowed
- relative URLs require `baseUrl()` first
- default user-agent is `cms-plugin/{slug}`

## Hooks and extension points used by core

These hook names are directly used in core services:

| Hook | Consumed by | Purpose |
| --- | --- | --- |
| `admin.nav` | `HandleInertiaRequests` | Add admin navigation items |
| `blocks.paths` | `BlockManager` | Add/override block directories |
| `blocks.available` | `BlockManager` | Add page-builder blocks |
| `blocks.render` | `kavlo_render_block()` | Override live block rendering |
| `page_types` | `PageTypeManager` | Add or change page types |
| `form_builder.blocks` | `FormBuilder` | Add form-builder blocks |
| `form_actions` | `FormBuilder` | Add form submission actions |
| `embeddable_forms` | `EmbeddableFormRegistry` | Add plugin-backed embeddable forms |
| `datahub.channels` | `DataHubRegistry` | Add DataHub channels |
| `datahub.resources` | `DataHubRegistry` | Add DataHub resources |
| `media.usage.references` | `MediaUsageService` | Add media usage references |
| `email_builder.blocks` | `EmailTemplateBuilder` | Add email builder blocks |
| `email_template.contexts` | `EmailTemplateBuilder` | Add email template contexts |

Plugins are not limited to these names. They can also define plugin-private hooks such as the example plugin’s `plugins.example-seo.capabilities`.

## Example plugin walkthrough

`plugins/example-seo/ExampleSeoPlugin.php` is the best current reference.

It demonstrates:

- adding a page-builder block via `blocks.available`
- custom rendering for that block via `blocks.render`
- adding a page type via `page_types`
- registering a form block
- registering a form action with a callable handler
- registering an embeddable form with a custom renderer
- registering DataHub channels and resources
- registering media usage references
- using `PluginStorage`
- using `PluginHttpClient`

If you want to create a new plugin, clone the structure and simplify from there rather than starting from zero.

## Authoring pattern: minimal plugin

### `plugin.json`

```json
{
  "$schema": "../../resources/schemas/plugin.schema.json",
  "name": "My Plugin",
  "entrypoint": "Plugins\\MyPlugin\\MyPlugin",
  "scopes": ["hooks:write"]
}
```

### Entrypoint

```php
<?php

namespace Plugins\MyPlugin;

use App\Contracts\PluginBase;
use App\Plugins\PluginContext;

class MyPlugin implements PluginBase
{
    public function boot(PluginContext $context): void
    {
        $context->addFilter('blocks.available', function (array $blocks): array {
            $blocks[] = [
                'type' => 'my-plugin-banner',
                'label' => 'My Plugin Banner',
                'description' => 'Example plugin block.',
                'group' => 'components',
                'icon' => 'Square',
                'fields' => [
                    ['key' => 'title', 'label' => 'Title', 'type' => 'text'],
                ],
                'defaultData' => [
                    'title' => 'Hello from my plugin',
                ],
                'source' => 'my-plugin',
            ];

            return $blocks;
        });
    }
}
```

## Operational notes

### Upload/install flow

The admin UI in `App\Http\Controllers\Admin\PluginsController` supports:

1. upload archive
2. extract plugin package
3. discover it
4. enable it
5. run migrations
6. boot the entrypoint

### Failure modes

Common failures are:

- invalid `plugin.json`
- missing or unloadable entrypoint class
- entrypoint not implementing `PluginBase`
- constructor requiring arguments
- missing scope for a registration method
- invalid migration path escaping the plugin directory
- runtime exception during boot

### Updates

Plugins can declare `update_url` in the manifest. The admin plugin screen already reads update reports through `PluginUpdateChannelService`, so documenting that field is worthwhile even if you are not implementing an auto-updater in every plugin.

## Recommended reading order in the codebase

1. `plugins/example-seo/plugin.json`
2. `plugins/example-seo/ExampleSeoPlugin.php`
3. `app/Contracts/PluginBase.php`
4. `app/Plugins/PluginContext.php`
5. `app/Plugins/PluginManifest.php`
6. `app/Services/PluginManager.php`
7. `app/Plugins/PluginStorage.php`
8. `app/Plugins/PluginHttpClient.php`

## Related pages

- [Blocks](Blocks)
- [Themes](Themes)
- [Pages and Editor](Pages-and-Editor)
- [Data and Integrations](Data-and-Integrations)
