# Admin Operations

## Overview

The admin exposes operational features well beyond page editing. Most of them follow the same pattern:

1. authorize
2. validate
3. update a model or run a service
4. flush caches if needed
5. return to an Inertia page or JSON API

## Forms and submissions

Forms are managed by `App\Http\Controllers\Admin\FormsController`.

Important ideas:

- forms are block-based, not static HTML forms
- form definitions are stored on the `forms` table
- submission payloads are stored separately
- the builder uses `App\Services\FormBuilder`

The admin supports:

- create/edit/delete
- field validation through block rules
- public submission actions
- submission listing and export

The default form action stores submissions and can optionally send notification email.

## Media library

Media is managed through `App\Http\Controllers\Admin\MediaController`.

The CMS uses Spatie MediaLibrary and organizes uploads by collection/folder.

Media features:

- upload with server-side validation
- folder browsing
- search
- rename/update metadata
- alt text storage
- usage tracking before deletion

Deletion is blocked when the file is still referenced unless a force flag is used.

## Menus

Menus are hierarchical and are built from `Menu` and `MenuItem`.

They support:

- custom links
- page-linked items
- nested items
- ordering

Rendered menu state is tied into cached route/menu behavior through `ContentRouteRegistry` and menu render cache invalidation.

## Redirects

Redirects are managed by `App\Http\Controllers\Admin\RedirectsController`.

They support:

- `301` and `302`
- enable/disable toggling
- normalized source paths
- cache flushing on changes

Redirects are also created from the page editor when a slug changes and the editor requests a redirect.

## Scripts

Scripts are managed from the admin and are intended for site-wide inserts such as tracking snippets or hosted assets.

The script system supports:

- inline scripts
- external URLs
- uploaded files
- placement decisions such as head/body
- loading strategy controls such as blocking/defer/async

## Backups and restore

Backups are controlled by `App\Http\Controllers\Admin\BackupsController`.

The underlying services are:

- `App\Services\BackupExporter`
- `App\Services\BackupRestorer`
- `App\Services\DeploymentReadinessService`

The UI supports:

- exporting a full archive
- creating named rollback checkpoints
- inspecting an archive before restore
- restoring from an uploaded archive

These flows are treated as sensitive operations and use password confirmation middleware.

## Cache and maintenance

Operational controls also include:

- cache status and clearing
- maintenance mode enable/disable

Maintenance mode is implemented using Laravel's down/up behavior, while cache tooling also flushes CMS-specific caches such as public page HTML.

## Analytics and activity

The admin includes:

- page analytics
- activity history

Page analytics track visits and metadata such as route, device context, and referrer details.

Activity logging relies heavily on Spatie Activitylog and is used to create an audit trail of admin actions and model changes.

## Email templates and email settings

Email support is split into:

- **email templates** for block-based email composition
- **email settings** for delivery configuration and test sends

Templates are reused by systems such as form notification delivery.

## Themes and plugins admin

Themes and plugins both have dedicated admin pages.

- themes are discovered from disk and activated one at a time
- plugins are discovered from disk, can be uploaded from archives, and can be enabled/disabled through the admin

Because activation can have side effects such as migrations or hooks, these pages are operational controls, not just content settings.