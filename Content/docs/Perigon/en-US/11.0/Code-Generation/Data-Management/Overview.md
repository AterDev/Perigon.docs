# Data Management Overview

v11 code generation uses the built-in CLI generators and the project's source code as inputs. The built-in generator uses C# string/text templates and no longer depends on RazorEngineCore or Mapster. Studio template, prompt, and custom-generation management has been removed, and Perigon.CLI no longer manages MCP data. Use `perigon agent init` for local development assistance; it installs only the Perigon Skill and Loop spec and provides no MCP behavior.

Keep entities, DTOs, OpenAPI documents, and generated output under normal source control. Run the CLI generation command again after an API contract or model change.
