# Breaking Changes

- The `studio` command is removed. Use command-line commands and `dotnet new` to create solutions.
- The Dashboard/Blazor frontend project is removed.
- MCP configuration, Agent MCP commands, and the MCP Server are removed.
- Project-local custom templates, template management, and custom generation tasks are removed. Migrate to the built-in generation workflow or code maintained by the project itself.
- The CLI and its documentation require the .NET 11 SDK.
- The CLI is distributed only as a cross-platform managed .NET Tool through NuGet; it does not ship a native CLI package. `aot jsonContext` still requires the .NET 11 SDK and uses MSBuildWorkspace/Roslyn in the CLI process to analyze the target project; it does not require side-by-side worker files. Native AOT publishing checks belong to the generated target service.
