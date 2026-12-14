---
applyTo: "**/*.cs,**/*.csproj,**/*.cshtml,**/*.config,**/appsettings*.json"
---

# .NET conventions for this factory line

- Until the upgrade slice is merged, the app is .NET Framework: build with MSBuild on Windows.
- After the upgrade: SDK-style projects, `PackageReference`, nullable reference types enabled
  in new files, `appsettings.json` + environment variables instead of `Web.config`.
- Dependency injection through `Program.cs`; register Azure clients with
  `Microsoft.Extensions.Azure` and `DefaultAzureCredential` (azure-passwordless skill).
- Data access: Entity Framework Core with async APIs in request paths.
- Keep LocalDB (or a local SQL container) usable for development through
  `appsettings.Development.json`, without passwords committed.
- Tests: xUnit; HTTP-level tests with `WebApplicationFactory` after the upgrade.
  Integration tests that need Docker use `[Trait("Category", "Integration")]`.
- Logging: `ILogger<T>` with structured messages; never log file contents or personal data.
