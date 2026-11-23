# Quick Start

## Prerequisites

1. Install the .NET 11 SDK.
2. Install the Aspire CLI that matches the project template and prepare Docker or a compatible container runtime.
3. Install the v11 CLI, then run `perigon --help` to inspect the available commands.

## Create a solution

Install and use the official project template package:

```powershell
dotnet new install Perigon.templates
dotnet new perigon-webapi -n MyProject
cd MyProject
```

Use `dotnet new list` to confirm the template names and versions available in the installed package.

## Run and generate

Start local resources with Aspire:

```powershell
aspire start --non-interactive
```

Before running a built-in generation command, inspect `perigon --help` and the relevant subcommand's `--help` output. v11 does not provide Studio pages, MCP tools, or project-local custom Razor templates.

The CLI no longer maintains its own MiniDb or a project-state database under the user profile. Commands read their own arguments and options. Most solution commands locate the solution from the current directory; configuration and generated output remain project files such as `.config/perigon.config.toml` and should be version-controlled.

To install the development files shipped with the CLI, run `perigon agent init`. An interactive terminal lets you choose `Perigon Skill`, `Loop spec`, or both; a non-interactive invocation installs both automatically. The command does not configure or start MCP.

## AOT publishing check for generated services

Build in Release mode, then run a Native AOT check for the generated service's target runtime. The CLI itself is a cross-platform managed .NET Tool and is not published as a native CLI:

```powershell
dotnet build -c Release
dotnet publish src/Services/ApiService/ApiService.csproj -c Release -r win-x64 -p:PublishAot=true
```

`perigon aot jsonContext` uses MSBuildWorkspace/Roslyn in the installed .NET 11 CLI process to analyze the target project and update its JSON context; it does not require worker files or produce a native CLI. Command parsing uses System.CommandLine 3.0.0 while terminal output and interaction continue to use Spectre.Console. Generated services require separate validation for JSON, reflection, runtime polymorphism, and native dependencies.

Stop Aspire with:

```powershell
aspire stop --non-interactive
```
