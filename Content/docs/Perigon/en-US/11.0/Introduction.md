# Introduction

Perigon.CLI v11 is a .NET 11 command-line development tool distributed through NuGet. v11 is command-line only. It no longer ships the Studio graphical interface, MCP Server, or custom template management features.

## Core capabilities

- Create and update solutions with the official `Perigon.templates` package.
- Run built-in DTO, Manager, Controller, and client code generation from the CLI.
- Use Aspire to manage local resources and publishing workflows for template projects.
- Publish generated services with `dotnet publish`; run the CLI as a cross-platform managed .NET Tool.
- Use `perigon agent init` to install the Perigon Skill and Loop spec shipped with the CLI.

The official project template package remains available for solution creation. It is separate from the custom Razor generation templates that could be managed inside a project in v10.

## Requirements

- .NET 11 SDK.
- Docker or a compatible container runtime for Aspire resources and container publishing.
- CLI and SDK versions that match the selected project template and Aspire packages.

After installing the CLI, run `perigon --help` to inspect the commands provided by the installed version. Create projects with `dotnet new`, then use the built-in generation commands from the CLI.

## State and configuration boundary

The v11 CLI no longer includes MiniDb or another CLI-owned local database/persistence store. Commands receive their inputs through arguments and options, use the current directory or an explicit project path as their scope, and read or update project files such as `.config/perigon.config.toml`, template-generated configuration, and source code. Solutions, templates, and generated output remain project files and should be version-controlled; the CLI does not save project state in a hidden database under the user profile.

## Agent initialization

`perigon agent init` installs local development files shipped with the CLI. It does not connect to or start an MCP Server.

```pwsh
perigon agent init
```

In an interactive terminal, the command displays a multi-selection prompt where you can choose `Perigon Skill` or `Loop spec` independently. When standard input or output is redirected, it runs non-interactively and installs both: the skill goes to `.agents/skills/perigon`; the loop spec goes to `.agents/skills/code-review`, `.agents/skills/commit-message`, `.agents/skills/delivery-loop`, `.agents/skills/docs`, `.agents/skills/test`, and `docs`. Re-running updates the bundled Skill and Loop spec files while preserving existing files under `docs`. v11 has no Agent MCP commands, MCP configuration, or MCP Server.

## Native AOT publishing boundary

The v11 CLI is distributed only as a cross-platform managed .NET Tool through NuGet; it does not ship a native AOT CLI package. `aot jsonContext` remains a command for generated Native AOT services: it runs in the installed .NET 11 CLI process, reads the target project, and uses MSBuildWorkspace/Roslyn to analyze services below `src/Services` and generate or update the JSON context. It does not compile the analyzer into a native CLI image and does not require worker files beside the package. Command parsing uses System.CommandLine 3.0.0 while terminal output and interaction continue to use Spectre.Console; the CLI's own `System.Text.Json` calls have completed their source-generated JSON cleanup. CLI-owned MiniDb and local persistence have been removed. Built-in generation no longer uses `RazorEngineCore` or `Mapster`; it uses C# string/text templates.

Native AOT compatibility checks belong to the target service. The generated service must run `dotnet publish` against its own APIs, JSON serialization, reflection, runtime polymorphism, and third-party dependencies; AOT support in a generated service does not mean that the CLI itself needs or supports native publishing. The CLI remains cross-platform managed code and requires neither side-by-side workers nor a native executable.

## Features removed in v11

- The `studio` command and the Dashboard/Blazor frontend project.
- MCP configuration, Agent MCP commands, and the MCP Server.
- Project-local custom templates, template management, and custom generation tasks.

The `10.0` directory remains available for historical reference. Use this directory for v11 command-line workflows and upgrade guidance.
