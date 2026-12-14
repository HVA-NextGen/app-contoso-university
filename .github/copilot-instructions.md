# Modernization factory – repository instructions

This repository is a production line of the **HVA-NextGen modernization factory** (kit v1.0).
The shared custom agents live in the organization (`HVA-NextGen/.github-private/agents`).
Microsoft's **upgrade** agent is installed in this repository (`.github/agents/upgrade.agent.md`)
for the framework upgrade slice. This file, `.github/instructions/` and `.github/skills/`
carry the app-specific knowledge.

## Factory app profile

| Item | Value |
|---|---|
| Application | ContosoUniversity – students, courses, instructors, departments, enrollment statistics, teaching-material uploads and notifications; imported from Azure-Samples/dotnet-migration-copilot-samples (MIT) |
| Legacy stack | .NET Framework 4.8.x, ASP.NET MVC 5, Entity Framework, `packages.config`, IIS Express |
| Build (legacy) | Windows: `nuget restore ContosoUniversity.sln` then `msbuild ContosoUniversity.sln /p:Configuration=Release` |
| Build and test (after upgrade) | `dotnet build -c Release` and `dotnet test -c Release` |
| Legacy dependencies | SQL Server LocalDB, MSMQ (notifications), local file system (teaching-material uploads) |
| Target | .NET 10 (ASP.NET Core MVC), Azure SQL Database, Azure Blob Storage, Azure Service Bus – all with managed identity – on Azure Container Apps |
| Agent environment | Windows (required for .NET Framework) |
| Evidence | `docs/modernization/` |

## Rules for every agent and every pull request

1. One slice per pull request, linked to its issue (`Closes #<number>`).
2. Preserve the documented behaviors (`BH-xx` in `docs/modernization/01-discovery.md`) and
   prove it with tests.
3. Keep `main` releasable: the **build-and-test** check must pass.
4. No secrets, keys or passwords in code, configuration, tests or docs. Azure access is
   passwordless (managed identity).
5. Do not modify factory-owned files unless the issue explicitly asks:
   `.github/workflows/**`, `.github/agents/**`, `.github/skills/**`,
   `.github/instructions/**`, this file.
6. Describe every pull request with the **factory-evidence** skill.
7. Never push to `reference/*` branches.

## Review guidance (also used by Copilot code review)

Flag: secrets or connection strings with passwords; skipped, deleted or weakened tests;
`System.Web` or `System.Messaging` left after the upgrade; synchronous database calls added
in request paths; unvalidated file uploads (type, size, path); changes outside the slice scope.
