## Purpose

Themes control the frontend presentation layer. They provide:

- Blade views for page rendering
- optional custom page types
- optional hook registrations in `functions.php`
- optional block definitions and overrides
- canvas styling information for the page builder

## Theme discovery

Theme discovery is implemented in `App\Models\Theme::discover()`.

The method scans `themes/`, reads `theme.json`, and syncs records into the `themes` table.

If no active theme exists, the default theme slug is `midnight-blue`.

## Active theme loading

`App\Providers\ThemeServiceProvider` registers the active theme during boot.

Key responsibilities:

- discovering themes
- finding the active theme
- prepending the `theme::` view namespace
- prepending block view namespaces
- loading the active theme's `functions.php` file if present

That means the active theme is more than a stored setting: it changes Blade resolution and extension behavior at runtime.

## Theme manifest

A theme is primarily described by `theme.json`.

Typical fields:

- `name`
- `slug`
- `version`
- `description`
- `author`
- `canvas`
- `pageTypes`

The `canvas` object influences editor styling, and `pageTypes` extend the page type list shown in the editor.

## Theme structure

A typical theme layout looks like this:

```text
themes/{slug}/
├── theme.json
├── functions.php
├── views/
│   ├── layouts/
│   ├── pages/
│   └── errors/
├── blocks/
└── assets/
```

## Page types

Page types come from:

- core defaults in `App\Services\PageTypeManager`
- the active theme's `theme.json`
- plugin filters via `page_types`

The page type determines which view name is used when rendering a page. If the requested view does not exist, public rendering falls back to `theme::pages.show`.

## Theme hooks

Themes can register filters and actions inside `functions.php` using the hook facade.

Examples of what a theme can influence:

- admin navigation
- page types
- block availability
- render-time output filters

This gives themes lightweight extensibility without requiring the full plugin runtime.

## Activating themes

Theme activation is handled by `Theme::activate()`.

Activation:

- disables any previously active theme
- marks the new theme as active
- forgets the active theme cache
- flushes the public page cache

The admin UI for this lives in `resources/js/admin/Settings/Themes.vue`.

## Theme authoring guidance

If you are building a theme, the key places to study are:

- `themes/midnight-blue/theme.json`
- `themes/midnight-blue/functions.php`
- `App\Providers\ThemeServiceProvider`
- `App\Services\PageTypeManager`
- `App\Services\BlockManager`

Those files define most of the theme contract used by the CMS.
