# Creating Solutions

We provide two ways to create a solution quickly:

- Command line: `perigon new <name>`.
- Command line: create a solution with `dotnet new` or `perigon new`.

Both options are interactive and guide you through solution initialization. This guide explains the key configuration choices.

## Select project type

There are currently two types of projects available:
-Standard: Complete MVC API+EF Core+Aspire support, suitable for the vast majority of scenarios.
-Light (AOT): In cases where AOT support is required, use MinimalAPI+Peripheral. Postgres+Aspire

## Database

Both templates use PostgreSQL. `ApiStandard` uses EF Core with PostgreSQL and an Aspire migration resource; `MiniApi` uses PostgreSQL through `Perigon.PostgreSQL` and does not include a built-in EF Core migration resource.

The templates no longer expose a database-provider selection. If a project requires another provider, maintain that integration in a project-specific fork rather than treating it as a supported template configuration.

## Connection Strings

When using Aspire, you don’t need to configure connection strings manually—Aspire generates and injects them automatically. If you need to connect to an existing database, define the resource in `AppHost`.

See: [Configuring Dev Environment with Aspire](./Project-Templates/Configuring-Dev-Environment-with-Aspire.md).

## Caching

Options:

- Memory: in-memory only via `IMemoryCache`.
- Redis: distributed cache via `IDistributedCache`.
- Hybrid: combines both.

Caching is unified by `Microsoft.Extensions.Caching.Hybrid`, which dispatches to memory or distributed caches by policy. The framework provides a `CacheService` to simplify usage; prefer it for consistency.

Additional cache settings can be configured in `appsettings.json` after creation.

> [!TIP]
> For HybridCache details, see the [Microsoft docs](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid?view=aspnetcore-9.0).

## Select Official Modules

During solution creation, you can select official modules directly. The tool reads the official module list from the `Perigon.Modules` repository, then automatically installs the selected modules into the target service after the solution is created.

The current metadata comes from `Perigon.Modules/modules.json`, for example:

- [`Perigon.SystemMod`](./Modules/SystemMod.md): users, roles, menus, system configuration and logs, plus data scopes, data scope groups, and group membership management.
- [`Perigon.CMSMod`](./Modules/CMSMod.md): article categories, article editing, and article image uploads.
- [`Perigon.ResourceMod`](./Modules/ResourceMod.md): environments, categories, resource definitions, dynamic properties, role-based access, personal-resource review, and favorites.

See [Official Modules](./Project-Templates/Module-Example.md) for module boundaries and installation guidance.

If the current network environment cannot access the official module list, solution creation can still continue, but you will not be able to select official modules during that run.

> [!TIP]
> Official modules are still regular module packages underneath. If you skip them during creation, you can install them later with commands such as `perigon module install Perigon.SystemMod <ServiceName>`.

## Message Queue

Not supported during creation.

## Authentication

Default: JWT. Other methods require manual integration.

## Frontend Framework

Currently supports an Angular template.

## Default Module Behavior

The latest templates no longer include example modules such as `SystemMod` by default. If you need them, select the official modules during creation or install them later after the solution is created.
