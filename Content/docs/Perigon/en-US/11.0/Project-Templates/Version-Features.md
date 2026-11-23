# Version Features

## 11.0 / Perigon.CLI 11.0.0-beta1

- The CLI and related applications target .NET 11.
- The official `Perigon.templates` project package remains available through `dotnet new`.
- Built-in code generation runs from the command line.
- Studio, the Blazor Dashboard, the MCP Server, and project-local custom template management are not part of v11.
- The CLI is distributed only as a cross-platform managed .NET Tool through NuGet; Native AOT dependency checks belong to generated target services.

### Compatibility matrix

| Component | v11 requirement | Notes |
| --- | --- | --- |
| `Perigon.CLI` | `11.0.0-beta1` | .NET 11 command-line tool (prerelease) |
| .NET SDK | .NET 11 SDK | Build, run, and test the CLI |
| `Perigon.templates` | Version matching v11 | Use `dotnet new list` to confirm installed templates |
| Aspire CLI | Match the template SDK | Local resources and application orchestration |

## Native AOT dependency check

Publish the generated service, for example with `dotnet publish src/Services/ApiService/ApiService.csproj -c Release -r win-x64 -p:PublishAot=true`. `perigon aot jsonContext` remains a target-project command: it uses MSBuildWorkspace/Roslyn in the installed .NET 11 CLI process to update the JSON context, does not require worker files, and does not produce a native CLI. Command parsing has migrated to System.CommandLine 3.0.0 while terminal output and interaction continue to use Spectre.Console. CLI-owned MiniDb and local persistence have been removed; built-in generation has removed `RazorEngineCore` and `Mapster` in favor of C# string/text templates. The generated service's AOT result still depends on its own JSON, reflection, runtime polymorphism, and third-party dependencies.
