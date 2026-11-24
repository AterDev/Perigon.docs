# MiniApi Quick Start

`MiniApi` targets lightweight APIs and microservices. It uses Minimal API, PostgreSQL, the Request Delegate Generator, and NativeAOT. It does not include a built-in EF Core migration resource, AdminService, or a default Angular frontend.

The released `Perigon.templates` package is 1.3.18. Its MiniApi project targets .NET 11 and uses Perigon.PostgreSQL 0.3.8. The template ships an Aspire 13.6.5 AppHost. Install the Aspire CLI before running it.

The template repository pins SDK 11.0.100 for the current MiniApi source. Building a generated project therefore requires the .NET 11 SDK.

## Create a project

```powershell
dotnet new install Perigon.templates --version 1.3.18
dotnet new perigon-miniapi -n MyMiniApi --frontType None
cd MyMiniApi
```

Use `--frontType Angular` to generate the frontend. AppHost includes it when its `package.json` is present.

## Configure and run

Set `ConnectionStrings:Default` in `src/AppHost/appsettings.Development.json` or user secrets to point to a running PostgreSQL instance. Choose a cache mode in the same configuration:

```json
{
  "Components": {
    "Cache": "Memory"
  }
}
```

AppHost passes the cache mode to ApiService through `Components__Cache`. For `Redis` or `Hybrid`, set `ConnectionStrings:Cache` to a running Redis instance. The generated AppHost uses external connections by default.

```powershell
aspire start --non-interactive
```

MiniApi does not use the EF migration script. When adding entities, declare properties such as `public DbSet<User> Users { get; set; }` in `src/Definition/EntityFramework/AppDbContext/DefaultDbContext.cs`. Perigon.PostgreSQL 0.3.8 initializes these properties through its source generator and generates model metadata for Native AOT. Generic data access can call `context.Set<TEntity>()`. The template opts into snake_case naming for compatibility with existing databases.

ApiService calls `EnsureCreatedAsync` at startup to initialize the database schema. Perigon.PostgreSQL 0.3.8 creates a missing target database by connecting to PostgreSQL's `postgres` maintenance database (or `template1` when the target is named `postgres`) with the same host and credentials; it then creates its schemas and tables. The connection string must specify `Database`; when the database is missing, the role must be able to connect to the maintenance database and have the `CREATEDB` privilege. An existing target database does not require maintenance-database access. Production deployments should normally provision databases separately and avoid granting `CREATEDB` to the application role.

In the current template source, `DefaultDbContext` is registered through ASP.NET Core DI with Perigon.PostgreSQL's `DbContextOptions<DefaultDbContext>`. `FrameworkExtensions.AddDbContext` reads the connection string directly from `builder.Configuration` and uses `AddDbContextPool` with `UseNpgsql`, `EnableConnectionPooling()`, a 15-second connection timeout, and a 30-second command timeout; it sets `registration.EnableOpenTelemetry` to `true`. Perigon.PostgreSQL handles the corresponding Npgsql telemetry registration, so do not register Npgsql telemetry manually a second time, and do not pass a connection string through the context constructor. Prefer Perigon.PostgreSQL attributes for entity metadata such as indexes and uniqueness. Use the naming convention for table names, add an explicit table name only when the convention must be overridden, and do not duplicate attribute configuration in `OnModelCreating`.

A pooled DbContext is still rented within a scope; do not retain or use it across scopes. If the context carries mutable request, tenant, or similar state, clear that state before returning it to the pool.

Keep business API contracts in the module's `Models/{Entity}Dtos` directory, with one public DTO per file. Endpoints should bind and validate input, call Managers, and shape responses; request and response types should not be declared inside the Endpoint file. For example, CommonMod user contracts live under `src/Modules/CommonMod/Models/UserDtos`, and ApiService's `UserEndpoints` reference those DTOs.

The user login endpoint is `POST /api/users/login`. OpenAPI uses the `User` tag and the summary supplied by `WithSummary("用户登录")`; the endpoint no longer declares a `UserLogin` operationId or description explicitly. `UserEndpoints.Login` does not inject `Localizer` and publicly returns `Task<ApiResult<UserInfoDto>>`, returning `UserInfoDto` directly on success. A missing user returns 404 and an incorrect password returns 403; both responses are declared in OpenAPI as `ErrorResult` with `application/problem+json`. The `RestEndpointBase` helpers `BadRequest`, `NotFound`, `Forbid`, `Conflict`, and `Problem` accept `Localizer.xxx` string constants and place them directly in `ProblemDetails.Detail`, without resolving localization in the handler. `ErrorResultProblemDetailsWriter` receives `Localizer` through constructor injection and translates every non-empty `Detail` in the request context; if no matching resource exists, it keeps the original text. The helpers no longer use a temporary extension to pass formatting arguments. The shared Problem Details configuration wraps exceptions, business errors, validation errors, and empty error responses as `ErrorResult`, with the standard fields plus `traceId` and `errors`; ordinary errors have an empty `errors` collection, while model-validation failures populate it by field. Responses use `application/problem+json`, including when the request's `Accept` header does not list JSON. Production deployments should avoid returning raw exception details: log the exception on the server and return a generic client-facing detail.

MiniApi enables .NET 11 Minimal API validation in the current source. `ApiService` and the `CommonMod` assembly that declares validated DTOs each register `AddValidation`, allowing validation metadata to be generated across assemblies and remain Native AOT-compatible. `UserLoginDto` uses the native `[ValidatableType]`, `[Required]`, and `[StringLength]` attributes to declare its rules. The template does not replace .NET 11's built-in validation messages, so validation errors are not localized by request language yet; validation-message localization remains a future task. When validation fails, the handler is not called and the framework returns HTTP 400 with a `ValidationProblemDetails`-compatible `ErrorResult`. `ApiResult<T>` publishes `200` with `T` and `400` with `ErrorResult` in OpenAPI; when `FromResult(...)` wraps another result, declare its response metadata explicitly. The `UserLoginDto` parameter infers the JSON request body, so `Accepts<T>` and `Produces<T>` do not need to be repeated for every endpoint.

## OpenAPI, AOT, and tests

The default OpenAPI JSON document is available at:

```text
/openapi/v1.json
```

Non-production environments also expose Swagger UI at `/swagger` (or `/swagger/index.html`). It uses `Swashbuckle.AspNetCore.SwaggerUI` 10.3.0 to load the OpenAPI JSON above. Production environments map neither the OpenAPI JSON endpoint nor Swagger UI.

ApiService is configured for NativeAOT and can be published directly:

```powershell
dotnet publish src/Services/ApiService/ApiService.csproj -c Release
```

NativeAOT requires every independent request or response JSON root type to be resolvable from a registered context at compile time. Run `dotnet restore` from the project root before using the command. The current development workflow uses Perigon.CLI 11.0.0-beta1: run `perigon aot jsonContext` from the project root, or `perigon aot jsonContext --path <project-root>`. The command scans services under `src/Services` and generates or updates the corresponding `ApiJsonSerializerContext`; it only changes the context file and does not update service startup registration. A new service or context must still be added to the service's JSON resolver, for example by inserting `ApiJsonSerializerContext.Default` into `TypeInfoResolverChain` with `ConfigureHttpJsonOptions`. Run the command again after changing endpoint signatures, module models, or service structure, then review the generated file. Types represented by `object`, non-generic `IResult`, runtime polymorphism, reflection or dynamic registration, and other request or response types that the CLI cannot determine still require a manual `[JsonSerializable(typeof(...))]` entry in the context. Nested DTOs, collection elements, and property types that are statically reachable from a registered root do not need individual entries.

`aot jsonContext` runs in the installed .NET 11 CLI process and uses MSBuildWorkspace/Roslyn to analyze the target project; it only updates JSON context files and does not mean that the CLI itself needs or can be distributed as a Native AOT binary.

Unit tests do not start Aspire:

```powershell
dotnet test --project tests/UnitTest/UnitTest.csproj
```

Run integration tests when validating AppHost, PostgreSQL, or service contracts:

```powershell
dotnet test --project tests/ApiTest/ApiTest.csproj --treenode-filter '/*/*/*/*[Category=Integration]'
```

See the [Production Operations Runbook](../Tutorials/Production-Operations-Runbook.md) for publishing and container health checks.

For the layer boundaries, source-generated AOT workflow, and Perigon CLI commands, see [MiniApi Architecture and Tooling](./MiniApi-Architecture-and-Tooling.md).

### Annotated enum schemas

MiniApi emits OpenAPI 3.1 annotated enumerations for numeric, non-flags enums. Each member has a numeric `const`, `title`, and a description from `DescriptionAttribute` (falling back to the member name). The shared source-generation package enables this only in projects using `Microsoft.NET.Sdk.Web`; it collects enums from the Web project and its project-reference projects at build time, so adding an enum does not require a registration entry in the transformer.

The new generator package writes `enum-meta.generated.xml` during the build. It is a build artifact that records the enum type, member name, numeric value, and description for other tools. The Web project embeds the metadata for its runtime OpenAPI transformer and also copies the XML to the root of the build and publish output directories for tooling. Enums generated by other source generators in the same Web compilation are not included. The transformer uses the generated type metadata and does not discover enum members through runtime reflection, which keeps the Native AOT path static. The current template source uses `Perigon.AspNetCore.SourceGeneration` 1.1.3 to generate the metadata. Flags and string enums retain the framework schema. The annotated schema restricts values to declared members; consumers and code generators vary in their support for this pattern. The former `x-enumData` extension is no longer emitted.
