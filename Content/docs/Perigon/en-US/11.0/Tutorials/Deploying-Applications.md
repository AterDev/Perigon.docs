# Deploying Applications

v11 uses .NET 11. Before publishing, confirm that the target runtime, template project, and Aspire versions match, then run a Release build and publish check.

## Prerequisites

- .NET 11 SDK.
- Docker or a compatible container runtime.
- A target RID such as `win-x64` or `linux-x64`.

```powershell
dotnet restore
dotnet build -c Release
```

## Native AOT publishing check for generated services

The CLI itself is a cross-platform managed .NET Tool and is not published as a native CLI. Enable Native AOT explicitly when publishing a generated target service:

```powershell
dotnet publish src/Services/ApiService/ApiService.csproj -c Release -r win-x64 -p:PublishAot=true
```

Linux example:

```powershell
dotnet publish src/Services/ApiService/ApiService.csproj -c Release -r linux-x64 -p:PublishAot=true
```

`perigon aot jsonContext` uses MSBuildWorkspace/Roslyn in the CLI process to analyze the target project and update its JSON context; it does not require worker files. Command parsing uses System.CommandLine 3.0.0 while terminal output and interaction continue to use Spectre.Console. The generated service's Native AOT result still depends on its JSON, reflection, runtime polymorphism, and third-party dependencies; the CLI is always distributed through NuGet as a cross-platform managed .NET Tool.

Generated Web API services require separate checks for JSON source generation, reflection, runtime polymorphism, and native libraries. A service being AOT-compatible does not make every CLI feature AOT-compatible.

## Aspire orchestration

Use the project's AppHost and Aspire when the application needs databases, caches, or multiple service dependencies:

```powershell
aspire start --non-interactive
aspire publish --project .\src\AppHost\AppHost.csproj --output-path .\artifacts\aspire --non-interactive
```

Before handing artifacts to the deployment platform, inspect images, connection strings, Secrets, and migration Job settings. Stop local resources with:

```powershell
aspire stop --non-interactive
```
