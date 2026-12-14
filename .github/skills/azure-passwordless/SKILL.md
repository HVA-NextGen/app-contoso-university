---
name: azure-passwordless
description: Patterns for connecting applications to Azure services with managed identity instead of passwords, keys or connection strings with secrets. Use when migrating storage, messaging or databases to Azure, or when writing Bicep for those services.
---

# Passwordless Azure access

## Principles

- Code authenticates with **DefaultAzureCredential** (Azure Identity). In Azure it resolves
  to the app's managed identity; on a developer machine to `az login` or the IDE sign-in.
- Configuration holds **endpoints and names only** – never keys, SAS tokens or passwords.
- Grant the managed identity the smallest **data-plane role** on the specific resource.
- Disable key/local authentication on the service when it supports it.
- Keep a local-development option that needs no Azure (file system, containers or emulators)
  behind a profile or environment setting, as the app profile describes.

## Java (Spring Boot 3)

- Use the Spring Cloud Azure starters, versions aligned through the `spring-cloud-azure-dependencies` BOM that matches your Spring Boot version (check the compatibility table before choosing).
  - Blob Storage: `spring-cloud-azure-starter-storage-blob`, configured with
    `spring.cloud.azure.storage.blob.endpoint`.
  - Service Bus: `spring-cloud-azure-starter-servicebus` (or the JMS / Spring Messaging
    variants) with `spring.cloud.azure.servicebus.namespace`.
  - PostgreSQL: `spring-cloud-azure-starter-jdbc-postgresql` with
    `spring.datasource.azure.passwordless-enabled=true` and the managed identity name as the
    database user.
- Do not set `spring.cloud.azure.*.connection-string` or `account-key`.

## .NET

- `Azure.Identity` + the service SDKs (`Azure.Storage.Blobs`, `Azure.Messaging.ServiceBus`),
  registered with `Microsoft.Extensions.Azure` (`AddAzureClients`) and `DefaultAzureCredential`.
- Azure SQL: `Microsoft.Data.SqlClient` with
  `Authentication=Active Directory Default` in the connection string (no user or password),
  and a contained database user for the managed identity.

## Bicep: data-plane roles for the app's managed identity

| Need | Built-in role | Role definition ID |
|---|---|---|
| Pull images from ACR | AcrPull | `7f951dda-4ed3-4680-a7ca-43fe172d538d` |
| Read/write blobs | Storage Blob Data Contributor | `ba92f5b4-2d11-453d-a403-e96b0029c9fe` |
| Send messages | Azure Service Bus Data Sender | `69a216fc-b8fb-44d8-bc22-1f3c2cd27a39` |
| Receive messages | Azure Service Bus Data Receiver | `4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0` |

Verify IDs with `az role definition list --name "<role name>" --query "[0].name" -o tsv`.

Databases use Microsoft Entra authentication rather than Azure RBAC data-plane roles:
PostgreSQL Flexible Server – add the managed identity as an Entra administrator or create a
role for it; Azure SQL – Entra-only authentication and a contained user
(`CREATE USER [<identity>] FROM EXTERNAL PROVIDER`). Document the exact steps in the
evidence file.

## Review checklist

- [ ] No `AccountKey=`, `SharedAccessKey=`, `Password=` or SAS tokens anywhere
- [ ] Key/local auth disabled where supported (`allowSharedKeyAccess: false`,
      `disableLocalAuth: true`)
- [ ] Each role assignment is scoped to one resource, not the resource group
