## Purpose

Blocks are the core authoring unit for the page builder. They define what authors can insert, configure, preview, nest, drag, and render.

In this CMS, a block is not a single file or a single runtime concept. A block spans:

- **discovery metadata** (`block.json` or hook-provided definitions)
- **editor schema** (fields, labels, icons, grouping, nesting rules)
- **builder preview** (`Preview.vue`)
- **live/theme rendering** (`render.blade.php` or `blocks.render` hook)
- **payload validation and normalization**

That makes blocks one of the most important extension surfaces for themes and plugins.

## Mental model

There are three related block layers:

1. **manifest/discovery layer**
   What the CMS can discover from disk (`blocks/*`, theme block directories).

2. **editor schema layer**
   What the admin UI uses to build settings panels and palette metadata.

3. **render layer**
   How a block appears in:
   - the builder canvas preview
   - the public theme output

You can override or extend blocks at different layers depending on what you are building.

## Main code locations

| Area | Path |
| --- | --- |
| Block discovery | `app/Services/BlockManager.php` |
| Disk manifest loader | `app/Services/BlockManifest.php` |
| Disk manifest schema | `resources/schemas/block.schema.json` |
| Builder payload validation | `app/Services/BuilderBlockPayload.php` |
| Core page block schemas | `resources/js/admin/Pages/config/blockSchemas.ts` |
| Preview loader | `resources/js/admin/Pages/config/blockPreviews.ts` |
| Builder schema merge | `resources/js/composables/useBlockSchemas.ts` |
| Public block-kit API | `resources/js/block-kit/` |
| Core blocks | `blocks/` |
| Theme block overrides | `themes/{theme}/blocks/` |

## Where blocks come from

`App\Services\BlockManager::getAvailableBlocks(string $theme)` discovers blocks from:

1. `themes/{active-theme}/blocks`
2. `blocks/`

Those paths can also be altered via the `blocks.paths` filter.

### Discovery rules

For each discovered block directory:

- the directory name becomes the block `type`
- `block.json` is read if present
- default fallback metadata is synthesized if no manifest is present
- the first block of a given type wins, so the active theme gets first chance to override a core block type

After disk discovery, the result is passed through:

```php
Hook::applyFilters('blocks.available', $blocks)
```

That is how plugins can append additional page-builder blocks without writing into the core or theme block directories.

## Block directory structure

A typical core or theme block looks like:

```text
blocks/hero/
├── block.json
├── Preview.vue
└── render.blade.php
```

Not every block needs all three files:

- `block.json` is for discovery metadata
- `Preview.vue` is for builder canvas preview
- `render.blade.php` is for live/theme output

If preview or render files are missing, the system falls back to generic behavior where possible.

## Block manifest: `block.json`

Disk manifests are validated by `App\Services\BlockManifest` against `resources/schemas/block.schema.json`.

### Required fields

| Field | Required | Notes |
| --- | --- | --- |
| `label` | yes | Human-readable label |
| `group` | yes | Palette grouping |
| `icon` | yes | Lucide-style icon name |

### Supported fields

| Field | Purpose |
| --- | --- |
| `description` | Palette/help text |
| `source` | Origin metadata |
| `inlineEditable` | Signals inline editing in builder previews |
| `acceptsChildren` | Marks container-like blocks |
| `allowedChildren` | Restricts nested child block types |
| `fields` | Manifest-defined editor fields |
| `defaultData` | Default payload for new block instances |

### Example: `blocks/hero/block.json`

```json
{
  "$schema": "../../resources/schemas/block.schema.json",
  "label": "Hero",
  "description": "Full-width hero section with configurable content width and CTA",
  "group": "components",
  "icon": "Sparkles",
  "source": "core",
  "fields": [
    {
      "key": "background_image",
      "label": "Background Image",
      "type": "media"
    }
  ],
  "defaultData": {
    "width_mode": "full-page-constrained"
  }
}
```

### Important limitation

The **disk manifest schema is narrower than the runtime editor schema**.

`resources/schemas/block.schema.json` currently supports these field types in `block.json`:

- `text`
- `textarea`
- `url`
- `select`
- `toggle`
- `number`
- `media`
- `page-link`

But the richer in-app block schema used by `@/block-kit` also supports:

- `color`
- `gradient`
- field `presets`
- richer `defaultValue` shapes

So:

- **disk `block.json` manifests** are the stable cross-language metadata contract
- **`@/block-kit` schemas** are the richer TypeScript authoring contract used inside the admin/editor layer

If you need advanced editor controls like gradients or shared presets, you should think in terms of the block-kit/runtime schema, not only the raw disk manifest schema.

## Core schema layer

Core blocks are also defined in `resources/js/admin/Pages/config/blockSchemas.ts`.

This file is the main source of truth for:

- labels
- descriptions
- groups
- icons
- field definitions
- inline-editability flags
- child/nesting capabilities

Examples in core today include:

- text blocks: `heading`, `text`, `quote`, `list`, `content`
- layout blocks: `section`, `columns`, `divider`, `spacer`
- media blocks: `image`, `video`
- component blocks: `hero`, `button`, `callout`

### Why both `block.json` and `blockSchemas.ts` exist

Because the system merges:

- static/core schemas from TypeScript
- theme/plugin block definitions supplied by the backend

Static core schemas win for known core types. Plugin/theme block definitions fill in where no core schema already exists.

This merge happens in `resources/js/composables/useBlockSchemas.ts`.

## `@/block-kit`: the public block authoring API

The CMS now exposes a supported public block authoring surface under:

```text
resources/js/block-kit/
```

Main entrypoint:

```ts
import { ... } from '@/block-kit';
```

### Exports

From `resources/js/block-kit/index.ts`:

- all shared block components
- schema helper functions
- schema/types
- style helpers re-exported from `@/lib/blockStyles`
- `MediaItem`
- block/page types

### Public schema types

`resources/js/block-kit/schema.ts` defines:

| Type | Purpose |
| --- | --- |
| `BlockField` | A single settings field |
| `BlockSchema` | Full block editor schema |
| `AvailableBlock` | Palette/discovery-ready block definition |
| `BlockOption` | Select option |
| `BlockPreset` | Color/gradient preset |
| `BlockPageOption` | Page chooser option |

### Supported block field types in block-kit

The richer TypeScript schema supports:

- `text`
- `textarea`
- `url`
- `select`
- `color`
- `gradient`
- `toggle`
- `number`
- `media`
- `page-link`

### Helper builders

From `resources/js/block-kit/fields.ts`:

- `textField()`
- `textareaField()`
- `urlField()`
- `numberField()`
- `toggleField()`
- `mediaField()`
- `pageLinkField()`
- `selectField()`
- `colorField()`
- `gradientField()`

Shared presets:

- `commonWidthField`
- `commonTextColorField`
- `commonButtonColorField`
- `commonTextGradientField`
- `commonButtonGradientField`
- `commonHeroHeadlineGradientField`

### Shared components

From `resources/js/block-kit/components/index.ts`:

- `BlockFieldInput`
- `BlockColorInput`
- `BlockGradientInput`
- `BlockMediaInput`
- `BlockPageLinkInput`
- `BlockInlineText`

### Shared style helpers

`resources/js/block-kit/styles.ts` re-exports `@/lib/blockStyles`, which includes helpers for:

- block widths
- text tones and hex colors
- gradients
- button variants
- color preset definitions

This is the current public extension surface for writing custom admin-aware blocks without depending on private editor internals.

## Builder payload shape

Builder blocks are persisted as JSON arrays. The frontend block type in `resources/js/types/blocks.d.ts` is:

```ts
export interface Block {
    id: string;
    type: string;
    data: any;
    order: number;
}
```

Server-side normalization in `App\Services\BuilderBlockPayload::normalizeBlocks()` ensures:

- every block has an `id`
- every block has a `type`
- `data` is always an array/object-like structure
- `order` is populated if omitted
- nested child arrays are normalized recursively for:
  - `children`
  - `col_0`, `col_1`, etc.

## Validation rules

`BuilderBlockPayload` enforces two kinds of correctness:

1. **structure validation**
2. **allowed type validation**

### Structure validation

`validateStructure()` recursively validates blocks against `resources/schemas/builder-blocks.schema.json` and ensures nested child containers are arrays of blocks.

### Allowed types validation

`validateAllowedTypes()` flattens the normalized payload and rejects unsupported block types.

For pages, `Admin\PageController::validatePageBlocks()` also layers in page-specific rules such as:

- only allowed page block types may be used
- the `content` block is unique
- the `content` block is top-level only

So UI restrictions are not the only protection; the backend also guards the model.

## Nesting rules

Some blocks are containers.

Examples:

- `section` uses `data.children`
- `hero` uses `data.children` and currently allows `button`
- `columns` uses `data.col_0`, `data.col_1`, etc.

Editor schema fields that matter:

- `acceptsChildren`
- `allowedChildren`

In the UI:

- `BlockSlot.vue` handles nested draggable drop zones
- it enforces `allowedTypes`
- it rejects `content` block drops in nested slots

In persisted data:

- nested block arrays live inside `data.children` or `data.col_*`

## Builder canvas behavior

The main builder canvas is `resources/js/admin/Pages/partials/BlockCanvas.vue`.

It supports:

- inline page title editing
- top-level drag-and-drop reordering
- insert-between controls
- empty-state insertion
- selected-block toolbars
- responsive device-framed preview
- file-drop media upload shortcuts

The builder palette is `BlockPalette.vue`.

It:

- groups blocks using schema group metadata
- supports search
- clones palette items into draggable block instances
- uses `crypto.randomUUID()` for new block IDs

## Preview components

Preview resolution is handled by `resources/js/admin/Pages/config/blockPreviews.ts`.

It dynamically loads:

```ts
import.meta.glob('/blocks/*/Preview.vue')
```

Rules:

- if `/blocks/{type}/Preview.vue` exists, it is used
- otherwise the editor falls back to `GenericBlockPreview.vue`

### Current implication

Theme Blade overrides are first-class for live rendering, but theme-specific Vue preview overrides are **not** resolved through the same `theme::blocks` namespace mechanism. Preview loading is currently based on `/blocks/*/Preview.vue`.

That is worth knowing when you design theme-only blocks or override strategies.

## Inline editing

Some blocks are marked `inlineEditable: true` in `blockSchemas.ts`.

These blocks use preview components that expose authoring directly on the canvas, typically through:

- `InlineEdit`
- `BlockInlineText`

Examples:

- `heading`
- `text`
- `quote`
- `list`
- `hero`
- `button`
- `callout`

The settings panel and inline preview editing work together: one is form-like field editing, the other is direct-manipulation editing.

## Live rendering

Public rendering flows through `kavlo_render_block()` in `app/Helpers/kavlo_helpers.php`.

Resolution order:

1. `blocks.render` hook can short-circuit and return custom HTML
2. `theme::blocks.{type}.render`
3. core `blocks/{type}/render.blade.php`

The helper passes:

- `block`
- `data`
- `page` (shared current page context)

into the resolved render file.

That `page` availability matters for blocks like the builder-first `content` block, which renders the page’s content editor HTML in-place.

## Theme overrides vs plugin rendering

There are two main ways to customize live block output:

### 1. Theme override

Add:

```text
themes/my-theme/blocks/hero/render.blade.php
```

This replaces the core hero render template for the active theme.

### 2. Plugin render hook

Use:

```php
$context->addFilter('blocks.render', function ($rendered, array $block, array $data) {
    if (($block['type'] ?? null) !== 'my-block') {
        return $rendered;
    }

    return new HtmlString('<div>...</div>');
});
```

This is how `plugins/example-seo/ExampleSeoPlugin.php` renders `seo-audit-summary`.

## Plugin-defined blocks

Plugins typically add page-builder blocks via:

```php
$context->addFilter('blocks.available', function (array $blocks) {
    $blocks[] = [
        'type' => 'seo-audit-summary',
        'label' => 'SEO Audit Summary',
        'description' => 'Example plugin page-builder block...',
        'group' => 'components',
        'icon' => 'Search',
        'fields' => [...],
        'defaultData' => [...],
        'source' => 'example-seo',
    ];

    return $blocks;
});
```

This means plugin blocks do not need on-disk `block.json` manifests if they are registered programmatically.

## Core blocks to study

Good references in this repository:

| Block | Why it is useful |
| --- | --- |
| `blocks/heading/` | Simple text block with inline editing and style controls |
| `blocks/text/` | Rich text-like paragraph block with color/gradient handling |
| `blocks/button/` | Shows page-link, variants, tones, gradients, and inline text |
| `blocks/hero/` | Container block with children and width-mode behavior |
| `blocks/columns/` | Multi-slot nested block example |
| `blocks/content/` | Builder-first content editor integration block |

## Form blocks vs page blocks

The CMS has multiple block systems that look similar but are not identical.

### Page blocks

- discovered via `BlockManager`
- rendered by themes / `kavlo_render_block()`
- stored on `pages.blocks`

### Form blocks

- defined by `App\Services\FormBuilder`
- extended through `form_builder.blocks`
- shape forms and submissions rather than page layout

### Email builder blocks

- defined by `App\Services\EmailTemplateBuilder`
- extended through `email_builder.blocks`

The UI patterns are similar, but the runtime and allowed behaviors differ.

## The builder-first content block

The `content` block is important because it stabilizes the editor model.

It:

- renders the page content editor output inside the block flow
- is draggable like other top-level blocks
- is unique
- is top-level only
- suppresses the old fixed content-before/after rendering when present

This is the recommended bridge between the content editor and builder, instead of trying to auto-convert arbitrary Tiptap/HTML documents into native block trees.

## Recommended authoring patterns

### If you are building a core/theme block

- use `block.json` for discovery metadata
- add `render.blade.php` for public rendering
- add `Preview.vue` for builder UX
- keep nested child structures explicit (`children`, `col_*`)

### If you are building a plugin block

- register through `blocks.available`
- use `@/block-kit` types/helpers in admin code if you ship editor-facing code
- render through `blocks.render` or a dedicated Blade view strategy

### If you need richer controls

Prefer the block-kit/runtime schema over hand-rolling editor controls. That keeps plugin and future core blocks aligned with the supported authoring surface.

## Good reading order in the codebase

1. `app/Services/BlockManager.php`
2. `app/Services/BlockManifest.php`
3. `resources/schemas/block.schema.json`
4. `resources/js/admin/Pages/config/blockSchemas.ts`
5. `resources/js/composables/useBlockSchemas.ts`
6. `resources/js/admin/Pages/partials/BlockCanvas.vue`
7. `resources/js/admin/Pages/partials/BlockSlot.vue`
8. `resources/js/admin/Pages/config/blockPreviews.ts`
9. `app/Helpers/kavlo_helpers.php`
10. `resources/js/block-kit/`

## Related pages

- [Pages and Editor](Pages-and-Editor)
- [Themes](Themes)
- [Plugins](Plugins)
- [Data and Integrations](Data-and-Integrations)
