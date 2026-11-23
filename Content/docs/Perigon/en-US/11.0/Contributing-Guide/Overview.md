# Contributing Guide Overview

The v11 contribution workflow targets the .NET 11 command-line tool. Studio, the Blazor Dashboard, the MCP Server, and custom template management are no longer part of the repository.

## Project structure

- `src/Apps/CommandLine`: System.CommandLine 3.0.0 commands and the CLI entry point; terminal output and interaction continue to use Spectre.Console.
- `src/Modules/CoreMod`: services, managers, and solution workflows.
- `src/CodeGenerator`: Roslyn, OpenAPI, and built-in code generation based on C# string/text templates.
- `src/Share`: shared entities, models, contexts, and helpers.
- `tests`: command, service, manager, and generation tests.

## Code generation

Code generation uses Roslyn static analysis and Microsoft.OpenApi parsing, with C# string/text templates for built-in output. When changing a generator, review the command-line entry point, generation models, and output format, then add focused tests for behavior changes. `perigon agent init` only installs the Perigon Skill and Loop spec shipped with the CLI; it has no MCP behavior.

## Running and testing

From the repository root, build with `dotnet build -c Release` and run tests with `dotnet test`. Native AOT publishing validation belongs to generated target services; the CLI itself is distributed as a cross-platform managed .NET Tool through NuGet and produces neither a native CLI nor side-by-side worker files.
