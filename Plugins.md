## Purpose

Plugins extend the CMS without changing core code. They can add:

- admin navigation
- page-builder blocks
- form blocks and form actions
- embeddable forms
- DataHub channels and resources
- media usage references
- plugin-owned storage usage
- outbound HTTP integrations

The plugin system is deliberately constrained rather than fully open-ended.

## Plugin discovery and boot

The main service is `App\Services\PluginManager`.

There are two distinct operations:

### Discover

`discover()` scans the `plugins/` directory, reads plugin manifests, syncs the `plugins` table, and returns metadata for the admin UI.

### Boot

`bootPlugins()` reads which plugins are enabled in the database and boots only those plugins during application startup.

If a plugin fails during boot, the manager disables it and logs a warning.

## Plugin manifest

Plugins are declared through `plugin.json`.

Example fields:

- `name`
- `slug`
- `version`
- `description`
- `author`
- `entrypoint`
- `scopes`
- `model_namespace`
- `migrations`
- `admin_nav`

Manifest validation is implemented in `App\Plugins\PluginManifest`.

## Scope model

Plugins must explicitly request capability scopes in the format:

```text
{object}:{read|write}
```

Allowed objects include:

- `admin_nav`
- `datahub`
- `forms`
- `hooks`
- `http`
- `media`
- `migrations`
- `models`
- `storage`

The manifest validator rejects unsupported scope objects and invalid combinations.

## Entrypoint contract

Each plugin entrypoint must implement `App\Contracts\PluginBase`:

```php
interface PluginBase
{
    public function boot(PluginContext $context): void;
}
```

The plugin manager loads the entrypoint class and passes a `PluginContext` into `boot()`.

## Plugin context

`App\Plugins\PluginContext` is the safe runtime surface provided to plugins.

It exposes methods such as:

- `addFilter()`
- `addAction()`
- `registerAdminNav()`
- `registerFormBlock()`
- `registerFormAction()`
- `registerEmbeddableForm()`
- `registerDataHubChannel()`
- `registerDataHubResource()`
- `registerMediaUsage()`
- `storage()`
- `http()`

Each method checks the relevant scope before allowing the registration.

## What plugins can realistically extend

With the current runtime, plugins can:

- append to the admin nav
- expose additional blocks to the page builder
- expose additional fields/actions to the form builder
- add DataHub resources and channels
- contribute media usage lookups
- store plugin data through plugin-scoped storage
- call external APIs with a plugin-aware HTTP client

They do this mainly through the hook system and typed registration methods, not by registering Laravel service providers.

## Uploading and enabling plugins

The admin plugins page uses `App\Http\Controllers\Admin\PluginsController`.

Supported workflow:

1. upload an archive
2. extract it into `plugins/`
3. discover the plugin
4. enable it from the admin
5. run plugin migrations if declared
6. boot the plugin entrypoint

The UI is in `resources/js/admin/Plugins/Index.vue`.

## Migrations

If a plugin declares migration paths, it must request `migrations:write`.

When a plugin is enabled, the manager runs those migrations before marking the plugin enabled.

This makes activation the point where database changes are applied.

## Example plugin

`plugins/example-seo/` is the best reference implementation in this repository.

It demonstrates:

- a custom page-builder block
- a custom page type
- a form block
- a custom form action
- an embeddable form registration
- a DataHub channel and resource
- media usage registration
- plugin storage and HTTP client usage

If you are building a new plugin, start by reading:

- `plugins/example-seo/plugin.json`
- `plugins/example-seo/ExampleSeoPlugin.php`
- `app/Plugins/PluginManifest.php`
- `app/Plugins/PluginContext.php`
- `app/Services/PluginManager.php`

## Hook system

Plugins and themes both build on `App\Services\HookManager`.

The hook manager supports:

- filters
- actions

Filters transform values, while actions are fire-and-forget callbacks. Hook usage is intentionally simple and explicit.