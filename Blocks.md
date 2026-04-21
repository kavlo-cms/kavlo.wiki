# Blocks

## Block sources

Blocks are discovered from two places:

- `themes/{active-theme}/blocks`
- `blocks/`

This is handled by `App\Services\BlockManager`.

The manager:

1. gathers block paths
2. reads block manifests
3. merges results by block type
4. applies `blocks.available` hooks

The active theme gets first chance to define or override a block.

## Block definitions

Each block directory can include a manifest such as `block.json` and optional preview/render assets.

Typical block concerns include:

- label
- description
- icon
- group
- field definitions
- default data
- nesting rules

The admin consumes these through `resources/js/composables/useBlockSchemas.ts`.

## Block editor schemas

The editor resolves block schemas from:

- static/core schema definitions
- backend-provided block definitions from themes/plugins

The resulting schema controls the block settings UI and determines which form fields to show in the settings panel.

## Block canvas behavior

The builder canvas supports:

- drag-and-drop ordering
- insertion between blocks
- nested content for container-like blocks
- block selection and focused editing
- responsive previews

The main canvas component is `resources/js/admin/Pages/partials/BlockCanvas.vue`.

## Preview components

The admin preview system loads preview components per block type from the `blocks/` tree.

If a specialized preview does not exist, the editor falls back to a generic block preview path.

This allows block editing to feel visual even before the public theme renders the final page.

## Rendering

On the public side, block rendering is theme-aware.

Blocks may be rendered by:

- theme-provided views
- shared/core views
- plugin hook callbacks

Plugin code can hook into rendering using `blocks.render`, which allows a plugin to return markup for a specific block type without requiring a theme file.

## Form blocks vs page blocks

Pages and forms both use block-style editing, but they are not identical:

- page blocks shape public page layout and content
- form blocks shape submission fields and submission actions

Form blocks are managed through `App\Services\FormBuilder`, while page blocks are managed through `BlockManager` plus editor-side schemas.

## Embeddable forms

Pages can embed forms through:

- dedicated page-builder form blocks
- content helpers such as `kavlo_form('slug')`
- plugin-registered embeddable form definitions

The embeddable form system is decorated for the editor so authors can preview and choose form-like content elements without wiring raw HTML by hand.
