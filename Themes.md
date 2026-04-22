## Purpose

Themes own the frontend presentation layer. In this CMS, a theme is not just a CSS skin; it influences:

- public Blade view resolution
- page type availability
- block overrides and theme-specific blocks
- page-builder canvas styling
- editor-facing block style presets
- optional hook registrations through `functions.php`

The active theme is loaded at application boot and changes how `theme::...` and block views resolve.

## Mental model

Themes in this project do **not** implement a PHP interface like plugins do. The theme contract is file-based:

1. a directory under `themes/{slug}/`
2. a `theme.json` manifest
3. a `views/` directory
4. optional `blocks/` overrides
5. optional `functions.php` hook registrations

So for theme authors, the “public API” is mostly:

- the manifest format
- Blade view naming
- hook usage
- block override structure

## Main code locations

| Area | Path |
| --- | --- |
| Theme model | `app/Models/Theme.php` |
| Theme manifest loader | `app/Services/ThemeManifest.php` |
| Theme bootstrapping | `app/Providers/ThemeServiceProvider.php` |
| Page types | `app/Services/PageTypeManager.php` |
| Block discovery | `app/Services/BlockManager.php` |
| Default theme example | `themes/midnight-blue/` |
| Theme manifest schema | `resources/schemas/theme.schema.json` |

## Theme lifecycle

### Discovery

`App\Models\Theme::discover()` scans `themes/`, reads `theme.json` when available, and syncs rows in the `themes` table.

It also:

- removes stale database records for deleted theme directories
- activates the default theme if no active theme exists

### Activation

`Theme::activate()`:

1. deactivates any currently active theme
2. marks the new theme active
3. clears the cached active theme slug
4. flushes the public page cache

So activation is a runtime boundary that affects rendered output immediately.

### Bootstrapping

`App\Providers\ThemeServiceProvider` is what makes the active theme matter at runtime.

During boot it:

1. ensures a theme can be found even before the DB is fully ready
2. discovers themes
3. resolves the active theme slug
4. prepends the `theme::` view namespace to `themes/{slug}/views`
5. prepends the `blocks` namespace to:
   - `themes/{slug}/blocks`
   - `blocks`
6. loads `themes/{slug}/functions.php` if it exists

That means a theme can affect both Blade page resolution and block rendering.

## Theme directory structure

A typical theme looks like:

```text
themes/my-theme/
├── theme.json
├── functions.php
├── views/
│   ├── layouts/
│   ├── pages/
│   ├── partials/
│   └── errors/
├── blocks/
│   └── {block-type}/
│       └── render.blade.php
└── assets/
```

Only some of these are required, but `theme.json` and the necessary views for the pages you want to support are the practical minimum.

## Theme manifest: `theme.json`

Manifest loading is handled by `App\Services\ThemeManifest`, which validates against `resources/schemas/theme.schema.json`.

### Required fields

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | Display name |
| `slug` | yes | Must match `^[a-z0-9]+(?:-[a-z0-9]+)*$` |

### Supported fields

| Field | Type | Purpose |
| --- | --- | --- |
| `version` | string | Display metadata |
| `description` | string | Admin-facing description |
| `author` | string | Author metadata |
| `preview` | string | Optional preview image or metadata value |
| `canvas.class` | string | Classes applied to the builder canvas |
| `canvas.font` | string or `null` | Optional font hint for editor canvas |
| `blockStyles.textColorPresets` | array | Editor-facing text color presets |
| `pageTypes` | array | Additional theme-owned page types |

### Example

From `themes/midnight-blue/theme.json`:

```json
{
  "$schema": "../../resources/schemas/theme.schema.json",
  "name": "Midnight Blue",
  "slug": "midnight-blue",
  "version": "1.0.0",
  "description": "A dark, modern theme with deep navy tones and sky-blue accents.",
  "author": "CMS Team",
  "canvas": {
    "class": "bg-slate-950 text-slate-200",
    "font": null
  },
  "blockStyles": {
    "textColorPresets": [
      { "label": "Moonlight", "value": "#e2e8f0" },
      { "label": "Sky", "value": "#38bdf8" }
    ]
  },
  "pageTypes": [
    { "type": "page", "label": "Standard Page", "view": "pages.show" },
    { "type": "landing", "label": "Landing Page", "view": "pages.landing" }
  ]
}
```

## What the manifest fields actually do

### `canvas`

The page builder receives theme config from `Admin\PageController::edit()` and `Pages/Edit.vue`.

Current effects:

- `canvas.class` affects the editor canvas wrapper styling
- `canvas.font` is available for editor theming

This is editor-only metadata. It does not automatically inject CSS into the public theme.

### `blockStyles.textColorPresets`

Themes can define text color presets that appear inside the page builder for `text_color` fields.

Current usage:

- the manifest is validated in `theme.schema.json`
- theme config is sent to `resources/js/admin/Pages/Edit.vue`
- `SettingsPanel.vue` overrides the default `text_color` presets when the active theme provides them

This is one of the key places where themes shape the authoring experience, not just the frontend.

### `pageTypes`

Theme page types are consumed by `App\Services\PageTypeManager`.

Behavior:

- core starts with `page => pages.show`
- active theme page types are loaded from `theme.json`
- plugin filters can then modify the final list through `page_types`

Each page type needs:

- `type`
- `label`
- `view`
- optional `description`

The `view` is a Blade view name relative to the theme namespace, for example:

- `pages.show`
- `pages.landing`
- `pages.full-width`

If the view does not exist, rendering falls back to `theme::pages.show`.

## Public rendering model

Public page rendering flows through the active theme.

For standard pages, the default theme uses `themes/midnight-blue/views/pages/show.blade.php`. That view demonstrates the current editor model:

- pages can have `content`
- pages can have `blocks`
- rendering order depends on `editor_mode`
- if a draggable `content` block exists, fallback before/after content rendering is suppressed

This makes `pages.show` the best reference point for understanding how a theme should compose content and builder blocks.

## View namespace rules

The active theme registers:

- `theme::` => `themes/{slug}/views`
- `blocks` => first `themes/{slug}/blocks`, then core `blocks`

That gives you two main extension modes:

1. **theme page/layout views** through `theme::...`
2. **block overrides** by placing render files under `themes/{slug}/blocks/{block-type}/`

## Block overrides

Theme block overrides work because `kavlo_render_block()` checks for:

1. `theme::blocks.{type}.render`
2. core `blocks/{type}/render.blade.php`

So if your theme adds:

```text
themes/my-theme/blocks/hero/render.blade.php
```

that file overrides the core hero block render template for the active theme.

### Important limitation

Block discovery still comes from `App\Services\BlockManager`, which scans:

1. `themes/{theme}/blocks`
2. `blocks`

and de-duplicates by directory name.

That means a theme can both:

- override an existing block type by matching its directory name
- add a theme-only block by adding a new block directory with a `block.json`

## Theme-defined blocks

If you add a new block under `themes/{slug}/blocks/{type}`, `BlockManager` will discover it the same way it discovers core blocks.

At minimum you should provide:

```text
themes/my-theme/blocks/promo-banner/
├── block.json
└── render.blade.php
```

If the admin builder also needs a custom preview, add a matching Vue preview under the global `/blocks/{type}/Preview.vue` pattern only if the codebase currently supports loading it from there. Right now preview module loading is done from `/blocks/*/Preview.vue`, so theme-owned preview Vue components are not yet part of the same dynamic override system as Blade block rendering.

In practice, theme authors today have the strongest support for:

- Blade render overrides
- manifest-driven page types
- editor canvas and preset styling

## `functions.php`

If `themes/{slug}/functions.php` exists, `ThemeServiceProvider` loads it automatically.

This is the theme’s runtime extension entrypoint.

Unlike plugins, themes do not receive a `ThemeContext`. They use the hook facade directly:

```php
use App\Facades\Hook;
```

### Typical usage

```php
<?php

use App\Facades\Hook;

Hook::addFilter('page_types', function (array $types): array {
    $types[] = [
        'type' => 'campaign',
        'label' => 'Campaign Page',
        'view' => 'pages.campaign',
        'description' => 'Theme-specific campaign layout.',
        'source' => 'theme:my-theme',
    ];

    return $types;
});
```

The default theme’s `functions.php` includes a commented example for `admin.nav`.

## Hook API available to themes

Themes use the same `App\Services\HookManager` as plugins.

Supported methods:

| Method | Purpose |
| --- | --- |
| `Hook::addFilter($hook, $callback, $priority = 10)` | Transform a value |
| `Hook::addAction($hook, $callback, $priority = 10)` | Fire a side-effect callback |

Filter callbacks receive the current value as the first argument and must return the new value.

Action callbacks receive only their action arguments.

Lower priority runs earlier.

## Practical hooks a theme can use

These are the most relevant core hooks for themes:

| Hook | Why a theme would care |
| --- | --- |
| `admin.nav` | Add theme settings or design tools to the admin nav |
| `blocks.paths` | Change block discovery paths |
| `blocks.available` | Add/adjust page-builder blocks |
| `blocks.render` | Override block rendering dynamically instead of with Blade-only overrides |
| `page_types` | Add theme-specific page types |
| `embeddable_forms` | Register theme-packaged embeddable forms if desired |

Themes can technically use any hook name, but these are the ones already exercised by core systems.

## Page type authoring

A theme page type is the cleanest way to add specialized layouts without forking the whole page controller flow.

### Minimal example

`theme.json`:

```json
{
  "pageTypes": [
    {
      "type": "landing",
      "label": "Landing Page",
      "view": "pages.landing",
      "description": "Marketing-first page layout."
    }
  ]
}
```

`themes/my-theme/views/pages/landing.blade.php`:

```blade
@extends('theme::layouts.app')

@section('content')
    <main class="landing-page">
        @foreach($page->blocks ?? [] as $block)
            {!! kavlo_render_block(is_array($block) ? $block : []) !!}
        @endforeach
    </main>
@endsection
```

## Builder/editor styling owned by themes

Today the theme contract reaches into the editor in two main ways:

1. **canvas classes**
2. **text color presets**

This is a useful design-system boundary:

- themes own tokens and design defaults
- blocks and the builder own editing mechanics

If you are deciding where a new visual preset system should live, theme manifest support is usually the right home when the value is design-system-wide rather than block-specific.

## Theme authoring recommendations

### Do

- keep `theme.json` valid against `resources/schemas/theme.schema.json`
- use explicit page types rather than overloading `pages.show` for every use case
- prefer block render overrides to controller branching
- treat `functions.php` as lightweight hook registration, not as a dumping ground for unrelated app logic
- use the default `midnight-blue` theme as the reference implementation

### Avoid

- assuming theme activation is just visual; it changes runtime view resolution
- depending on non-existent DI/theme boot contracts
- placing files outside the `themes/{slug}` directory and expecting discovery
- coupling a theme too tightly to one-off plugin internals unless the hook/API is intentional

## A minimal starter theme

```text
themes/my-theme/
├── theme.json
├── views/
│   ├── layouts/app.blade.php
│   └── pages/show.blade.php
└── functions.php
```

`theme.json`:

```json
{
  "$schema": "../../resources/schemas/theme.schema.json",
  "name": "My Theme",
  "slug": "my-theme",
  "canvas": {
    "class": "bg-white text-slate-900",
    "font": null
  },
  "pageTypes": [
    {
      "type": "page",
      "label": "Standard Page",
      "view": "pages.show"
    }
  ]
}
```

## Recommended reading order in the codebase

1. `themes/midnight-blue/theme.json`
2. `themes/midnight-blue/views/pages/show.blade.php`
3. `themes/midnight-blue/functions.php`
4. `app/Providers/ThemeServiceProvider.php`
5. `app/Models/Theme.php`
6. `app/Services/ThemeManifest.php`
7. `app/Services/PageTypeManager.php`
8. `app/Services/BlockManager.php`

## Related pages

- [Blocks](Blocks)
- [Pages and Editor](Pages-and-Editor)
- [Plugins](Plugins)
- [Architecture](Architecture)
