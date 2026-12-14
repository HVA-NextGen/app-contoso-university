---
name: dotnet-framework-to-modern
description: Guidance for moving an ASP.NET MVC 5 / .NET Framework 4.8 application to ASP.NET Core MVC on .NET 10, and for handling Windows-only dependencies such as MSMQ and System.Web. Use for the .NET upgrade slice and for slices that replace legacy Windows dependencies.
---

# ASP.NET MVC 5 (.NET Framework) → ASP.NET Core MVC (.NET 10)

## Who does what

- The framework upgrade slice is executed by Microsoft's **upgrade** agent
  (`.github/agents/upgrade.agent.md`). It assesses, plans and applies the upgrade and
  validates the build. Use this skill to check its plan and to finish the remaining work.
- Infrastructure swaps (SQL, storage, messaging) are separate slices for the
  **modernization-implementer** agent.

## Upgrade checklist

1. Convert projects to SDK-style and `PackageReference`; target `net10.0`.
2. Replace `Global.asax`, `App_Start/*` and `Web.config` with `Program.cs` and
   `appsettings.json`. Move connection strings and app settings; no secrets.
3. Controllers: `System.Web.Mvc` → `Microsoft.AspNetCore.Mvc`; `ActionResult` types,
   model binding, `[ValidateAntiForgeryToken]` and bundling differ – check each.
4. Views: Razor syntax mostly carries over; replace `@Scripts.Render` / `@Styles.Render`
   with static files or tag helpers.
5. Entity Framework: use EF Core with the SQL Server provider; keep the schema and seed
   behavior identical (characterization tests must pass).
6. **MSMQ (`System.Messaging`) does not exist on modern .NET.** During the upgrade, put the
   notification sending behind an interface with a local implementation that preserves the
   observable behavior, and record the gap in the evidence file. The Service Bus slice
   replaces it.
7. File uploads: keep the same validation (type, size, naming) behind an interface so the
   Blob Storage slice can swap the implementation.

## Done when

- `dotnet build -c Release` and `dotnet test -c Release` pass on Windows and Linux.
- No references to `System.Web`, `System.Messaging` or `packages.config` remain.
- The evidence file lists every behavior (`BH-xx`) and its test.
