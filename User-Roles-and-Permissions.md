## Auth stack

User authentication is Laravel-based and uses Fortify features such as:

- password management
- password confirmation
- two-factor capabilities

The user model also supports API keys and role/permission assignment.

## Role and permission system

The CMS uses Spatie Permission.

The core setup lives in:

- `database/seeders/RolesAndPermissionsSeeder.php`
- `app/Models/User.php`
- `app/Providers/AppServiceProvider.php`

## Seeded roles

The seeder creates these roles:

- `author`
- `user`
- `editor`
- `admin`
- `super-admin`

### Role intent

- **user**: non-admin frontend/customer-style account
- **author**: limited content creation
- **editor**: content-focused administration
- **admin**: broad administrative access
- **super-admin**: full bypass access

## Permission model

Permissions are granular. Core examples include:

- view/create/edit/delete pages
- restore page revisions
- view/upload/delete media
- view/manage menus
- view/manage forms
- view/manage email templates
- view/manage redirects
- view/manage settings
- view/manage scripts
- view/manage themes
- view/manage plugins
- view/manage users
- view analytics
- view activity log
- manage backups
- manage cache
- manage maintenance

## Super-admin bypass

`super-admin` is special. In `App\Providers\AppServiceProvider`, a `Gate::before()` check bypasses normal permission checks for super-admin users.

This means most authorization code can stay simple while still allowing one global override role.

## Admin access

Admin routes require more than a valid login. Users must pass the `admin.role` middleware, which checks for a suitable admin role/permission shape.

Action-level permissions are then enforced inside controllers with `authorize(...)`.

## User administration

`App\Http\Controllers\Admin\UsersController` manages:

- listing users with roles and direct permissions
- creating users
- syncing roles
- syncing direct permissions
- deleting users

The controller also prevents self-deletion.

## Direct permissions

Users may have:

- permissions inherited from roles
- direct permissions assigned on the user

That allows exceptions without having to create a new role for every edge case.

## API keys

The account area supports API key management. This is especially relevant for integration and GraphQL/DataHub access.

The API key ability model includes capabilities such as:

- `graphql.read`
- `graphql.preview`

Preview implies read access, and rate limiting is applied in the app provider.

## What to read in code

For access control and identity behavior, start with:

- `app/Models/User.php`
- `app/Http/Middleware/RequireAdminRole.php`
- `app/Http/Controllers/Admin/UsersController.php`
- `database/seeders/RolesAndPermissionsSeeder.php`
- `app/Providers/AppServiceProvider.php`
