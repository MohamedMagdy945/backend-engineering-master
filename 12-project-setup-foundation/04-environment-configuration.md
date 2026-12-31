# Environment Configuration (Development / Production)

## 1. How ASP.NET Core Picks the Environment

ASP.NET Core reads **`ASPNETCORE_ENVIRONMENT`** (falls back to `DOTNET_ENVIRONMENT`).

```text
If not set  ──► defaults to "Production"  (safe default!)
```

Common values: `Development`, `Staging`, `Production`.

```bash
# Local shell
ASPNETCORE_ENVIRONMENT=Development dotnet run --project src/MyApp.Api
```

Locally, `src/MyApp.Api/Properties/launchSettings.json` sets `Development` automatically for `dotnet run` and IDEs.

---

## 2. Configuration Loading Order (Last Wins)

```text
1. appsettings.json                         ← shared defaults (committed)
2. appsettings.{Environment}.json           ← env overrides (committed, NO secrets)
3. User Secrets (Development only)          ← local machine secrets
4. Environment variables                    ← container / cloud overrides
5. Command-line arguments                   ← ad-hoc overrides
```

Example:

```json
// appsettings.json
{
  "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" } },
  "ConnectionStrings": { "Database": "" },
  "Cors": { "AllowedOrigins": [] }
}
```

```json
// appsettings.Development.json
{
  "Logging": { "LogLevel": { "Default": "Debug" } },
  "Cors": { "AllowedOrigins": [ "http://localhost:5173" ] }
}
```

Override nested keys in env vars using double underscore `__`:

```bash
ConnectionStrings__Database="Host=db;Database=myapp;Username=app;Password=..."
Cors__AllowedOrigins__0="https://app.example.com"
```

---

## 3. Environment Checks in `Program.cs`

Keep environment differences **minimal** and explicit:

```csharp
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    // optional: auto-apply migrations / seed sample data
}
else
{
    app.UseHsts();
}
```

| Behavior | Development | Production |
|---|---|---|
| OpenAPI / docs UI | Enabled | Intentional (off or protected) |
| Detailed exception pages | Optional | **Never** (RFC 9457 generic error) |
| HSTS | Off | On |
| Log level | `Debug` / console | `Information` / structured JSON |
| Secrets | User Secrets / `.env` | Env vars / Key Vault / Secrets Manager |

---

## 4. Common Mistakes

| Mistake | Fix |
|---|---|
| Deploying with `ASPNETCORE_ENVIRONMENT=Development` | Always set `Production` in staging/prod |
| Checking `if (env == "Prod")` strings | Use `app.Environment.IsProduction()` / `IsEnvironment(...)` |
| Putting prod secrets in `appsettings.Production.json` | Inject via env vars or a secrets manager |
| Huge behavioral divergence between Dev and Prod | Keep pipelines as close to Prod as possible |
