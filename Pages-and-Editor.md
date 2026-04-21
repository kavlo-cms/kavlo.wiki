# Pages and Editor

## Page model

Pages are stored in `App\Models\Page`.

Important fields include:

- `title`
- `slug`
- `type`
- `editor_mode`
- `content`
- `blocks`
- `metadata`
- `is_published`
- `is_homepage`
- `parent_id`
- `meta_title`
- `meta_description`
- `og_image`
- `publish_at`
- `unpublish_at`
- `published_at`

The model also has:

- `parent()` and `children()` for hierarchy
- `revisions()` for page history
- helpers such as `revisionSnapshot()` and `restore()`

## Editor modes

The page editor is centered on `resources/js/admin/Pages/Edit.vue`.

The editor supports two modes:

### Builder mode

Builder mode edits `form.blocks` and renders the block canvas UI.

Core editor pieces:

- `partials/BlockCanvas.vue`
- `partials/BlockPalette.vue`
- `partials/SettingsPanel.vue`

The editor also stores local UI state for:

- selected block
- left and right panel widths
- preview mode
- current device preview

### Content mode

Content mode edits `form.content`.

The editor uses `partials/PageContentEditor.vue` and receives a content context from the backend through `PageContentRenderer::publicContext()`, including:

- context variables
- snippet suggestions

This mode is meant for more direct Blade/HTML-oriented editing.

## Page editing request flow

`App\Http\Controllers\Admin\PageController::edit()` builds the editor payload.

It sends:

- the page record
- available pages for relationships and links
- revisions
- available blocks
- embeddable forms
- content editor context
- theme config
- preview URL
- available page types

## Page creation and updates

`Admin\PageController` handles:

- standard create/store
- quick create
- update
- duplicate
- trash and restore
- reorder
- preview and live preview
- revision restore

### Slugs and hierarchy

Slugs are normalized and built from title/parent state in the controller. When a parent slug changes, descendant slugs are cascaded.

If the editor requests it, a redirect can be created automatically when a slug changes.

### Publishing

Publish state is controlled with:

- `is_published`
- `published_at`
- `publish_at`
- `unpublish_at`

The controller also gates publish-related changes through authorization, not just generic edit access.

## Revisions

Revisions are stored in `App\Models\Revision`.

Each revision can keep:

- block snapshots
- metadata snapshots
- a broader page snapshot

On meaningful page changes, the editor creates a revision before updating the page. Restoring a revision first creates a restore point, then applies the chosen revision back to the page.

The revisions UI is part of `partials/SettingsPanel.vue`.

## Preview behavior

The editor supports:

- **theme preview mode** inside the main editor layout
- **saved revision preview** inside a dialog

The preview system is theme-aware and device-aware. Device presets include:

- desktop
- tablet
- mobile

## Settings panel

`partials/SettingsPanel.vue` is the right-hand panel. It has three tabs:

- **Page**
- **Block**
- **Revisions**

The page tab controls:

- title
- slug
- page type
- parent page
- publish state
- homepage flag
- scheduling
- SEO fields
- custom metadata

The block tab changes dynamically based on the currently selected block schema.

## What gets saved

The editor submits one unified form object through Inertia with both content-model data and editor-only toggles like `create_redirect`.

At save time, the backend:

1. validates the request
2. validates block structure
3. creates a revision if the page changed materially
4. persists the page
5. updates redirects and descendants if needed
6. busts related caches

This is why the page editor feels like a single workspace even though it updates several subsystems.
