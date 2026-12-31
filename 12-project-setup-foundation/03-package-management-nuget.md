# Package Management & NuGet

## 1. Central Package Management (CPM)

Manage **every** NuGet version in one root file (`Directory.Packages.props`) so projects never drift to mismatched versions.

```xml
<!-- Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>

  <ItemGroup>
    <!-- API -->
    <PackageVersion Include="Microsoft.AspNetCore.OpenApi" Version="9.0.0" />
    <PackageVersion Include="Asp.Versioning.Http" Version="8.1.0" />

    <!-- Database -->
    <PackageVersion Include="Microsoft.EntityFrameworkCore" Version="9.0.0" />
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="9.0.0" />

    <!-- Logging & Validation -->
    <PackageVersion Include="Serilog.AspNetCore" Version="9.0.0" />
    <PackageVersion Include="FluentValidation.DependencyInjectionExtensions" Version="11.11.0" />

    <!-- Testing -->
    <PackageVersion Include="xunit" Version="2.9.2" />
    <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="9.0.0" />
  </ItemGroup>
</Project>
```

Inside each `.csproj`, omit `Version`:

```xml
<ItemGroup>
  <PackageReference Include="Serilog.AspNetCore" />
</ItemGroup>
```

---

## 2. Common CLI Commands

```bash
# Add / remove
dotnet add src/MyApp.Api package Serilog.AspNetCore
dotnet remove src/MyApp.Api package Serilog.AspNetCore

# Restore & verify
dotnet restore

# Check outdated or vulnerable packages
dotnet list package --outdated
dotnet list package --vulnerable --include-transitive
```

---

## 3. Keeping Packages in the Right Layer

| Layer | Appropriate Packages |
|---|---|
| `Domain` | Almost none (pure C#) |
| `Application` | `FluentValidation`, `MediatR` (if used), `Microsoft.Extensions.Logging.Abstractions` |
| `Infrastructure` | `EF Core`, DB provider, `StackExchange.Redis`, `MailKit`, HTTP SDKs |
| `Api` | `Serilog.AspNetCore`, `Asp.Versioning`, OpenAPI/Scalar, JWT bearer |

---

## 4. Supply-Chain & Hygiene Basics

- Pin the .NET SDK version in **`global.json`** if your team needs identical builds.
- Enable **NuGet Audit** (on by default in .NET 8/9) — with `TreatWarningsAsErrors`, known vulnerabilities break CI.
- Remove unused packages regularly so builds stay fast and attack surface stays small.
- Lock restore graph in CI with `dotnet restore --locked-mode` when using `packages.lock.json`.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Different EF Core versions across projects | Enable `Directory.Packages.props` (CPM) |
| Adding EF Core provider packages to `Domain` | Keep DB packages in `Infrastructure` |
| Ignoring transitive vulnerability warnings | Run `dotnet list package --vulnerable --include-transitive` in CI |
| Pinning pre-release packages in production | Use stable releases only |
