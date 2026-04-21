# Data and Integrations

## DataHub overview

The CMS exposes a DataHub-oriented view of structured content through `App\Services\DataHubRegistry` and the admin dashboard at `App\Http\Controllers\Admin\DataHubController`.

The DataHub page summarizes:

- channels
- resources
- routeable content
- hooks
- relevant artisan commands

## Core resources

Out of the box, the DataHub treats these as first-class resources:

- pages
- menus
- forms

For each resource, the registry describes:

- source
- model
- GraphQL type
- supported delivery modes
- record counts
- route counts
- notable fields

## GraphQL

GraphQL support is present through Lighthouse, with schema files under `graphql/`.

Relevant pieces include:

- `graphql/schema.graphql`
- `app/GraphQL/Queries/ContentQuery.php`
- `app/Http/Middleware/AuthenticateGraphqlApiKey.php`

The main public-facing endpoints are:

- `/graphql`
- `/graphiql`

## Preview-aware GraphQL access

GraphQL queries can expose preview data based on authenticated context or API key abilities.

This is important because the CMS supports unpublished and previewable content, and the GraphQL layer mirrors some of that behavior in a controlled way.

## Content route payloads

`ContentRouteRegistry` also acts as a structured data source.

It can produce payloads for:

- pages
- menus
- forms

Those payloads are used both for route resolution and for integration-facing delivery.

## Forms as data resources

Forms are not just admin records. They can also be exposed as structured definitions with:

- fields
- submission path
- success behavior
- block configuration

That makes them usable in frontend or headless scenarios.

## Email templates

Email templates are builder-backed content entities that can be used by operational workflows such as form notifications.

They combine:

- structured content blocks
- subject lines
- template contexts

This makes the email system part content management, part integration infrastructure.

## Scripts and external integrations

Scripts provide a controlled way to inject:

- inline snippets
- remote assets
- uploaded script files

This is the simplest integration path for many analytics or third-party embeds.

## Plugin integration points

Plugins can extend the data layer through:

- `datahub.channels`
- `datahub.resources`
- form actions
- media usage references
- plugin HTTP clients
- plugin storage

This is why the DataHub page is useful even if you are not using GraphQL directly: it shows which parts of the CMS are being exposed and extended.

## What to read in code

For integrations and structured delivery, start with:

- `app/Services/DataHubRegistry.php`
- `app/Http/Controllers/Admin/DataHubController.php`
- `app/GraphQL/Queries/ContentQuery.php`
- `graphql/schema.graphql`
- `app/Services/FormBuilder.php`
- `app/Services/ContentRouteRegistry.php`
