# Solution & Project Structure

## 1. Recommended Clean Layout

Start with a simple, predictable structure — don't add projects you don't need yet.

```text
MyApp/
├── MyApp.slnx                   # (or MyApp.sln)
├── Directory.Build.props        # shared MSBuild settings
├── Directory.Packages.props     # central NuGet versions
├── .editorconfig                # formatting & analyzer rules
├── .gitignore
├── src/
│   ├── MyApp.Domain/            # entities, value objects, domain errors
│   ├── MyApp.Application/       # use cases, DTOs, validators, interfaces
│   ├── MyApp.Infrastructure/    # EF Core, external APIs, email, auth impl
│   └── MyApp.Api/               # Program.cs, endpoints/controllers, middleware
└── tests/
    ├── MyApp.UnitTests/
    └── MyApp.IntegrationTests/
```

---

## 2. Creating It With the .NET CLI

```bash
mkdir MyApp && cd MyApp
dotnet new sln -n MyApp

# Source projects
dotnet new classlib -n MyApp.Domain         -o src/MyApp.Domain
dotnet new classlib -n MyApp.Application    -o src/MyApp.Application
dotnet new classlib -n MyApp.Infrastructure -o src/MyApp.Infrastructure
dotnet new webapi   -n MyApp.Api            -o src/MyApp.Api

# Test projects
dotnet new xunit -n MyApp.UnitTests        -o tests/MyApp.UnitTests
dotnet new xunit -n MyApp.IntegrationTests -o tests/MyApp.IntegrationTests

# Add all projects to the solution
dotnet sln add src/**/*.csproj tests/**/*.csproj

# Baseline files
dotnet new gitignore
dotnet new editorconfig
```

*(In PowerShell, list the `.csproj` paths explicitly instead of `**/*.csproj`.)*

---

## 3. Shared Build Settings (`Directory.Build.props`)

Put common properties once at the repo root so every `.csproj` stays minimal:

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
  </PropertyGroup>
</Project>
```

---

## 4. What Lives in Each Project

| Project | Contains | Never Contains |
|---|---|---|
| `Domain` | Entities, enums, value objects, domain exceptions | EF Core, HTTP, JSON, external SDKs |
| `Application` | Use cases/handlers, DTOs, validators, interfaces (`IAppDbContext`) | `HttpContext`, SQL, DbContext impl |
| `Infrastructure` | `DbContext`, migrations, repositories, HTTP clients, JWT generator | Controllers, endpoint routing |
| `Api` | `Program.cs`, endpoints/controllers, middleware, DI bootstrap | Business rules, direct SQL |

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Creating 10+ projects before the first feature | Start with 4 `src` projects (or even 1 for tiny APIs) |
| Keeping `Class1.cs` and `WeatherForecastController.cs` | Delete template leftovers immediately |
| Repeating `<TargetFramework>` / `<Nullable>` in every `.csproj` | Move shared properties to `Directory.Build.props` |
| Mixing tests inside `src/` | Keep `src/` and `tests/` separated |
