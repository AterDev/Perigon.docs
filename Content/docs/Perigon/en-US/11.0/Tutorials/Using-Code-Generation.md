# Using Code Generation

v11 provides built-in code generation through the CLI. It generates foundational code from project entities, DTOs, or OpenAPI descriptions without Studio, MCP, or project-local custom templates. The built-in generator uses C# string/text templates bundled with the CLI; it no longer depends on `RazorEngineCore` or `Mapster`.

## Inspect the commands

```powershell
perigon generate --help
perigon generate request --help
```

Restore and build from the project root before generating. Follow the help output from the installed CLI, then review the generated diff, format the project, and run its tests.

## Generate clients

OpenAPI clients can target C#, Angular, and Axios. Use `--only-model` to generate models only and `--cover-base-service` to overwrite an existing base service file. Keep generated code under source control and regenerate it after an API contract change.

## AOT services

For MiniApi or another Native AOT service, register request and response types in the `System.Text.Json` source-generation context and check reflection, runtime polymorphism, and native dependencies. The CLI's own `System.Text.Json` source-generated JSON cleanup is complete. MSBuildWorkspace/Roslyn and dynamic Newtonsoft.Json analysis run in the cross-platform managed CLI process; the AOT generation command handles statically discoverable types and does not replace a publish-time compatibility check for the generated service.
