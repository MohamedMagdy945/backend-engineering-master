# CORS & API Versioning Configuration

## 1. CORS Setup

**CORS** is enforced by **browsers** (not Postman/`curl`) to restrict which frontend origins can call your API.

```csharp
const string CorsPolicy = "DefaultCors";
var allowedOrigins = builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>() ?? [];

builder.Services.AddCors(options =>
{
    options.AddPolicy(CorsPolicy, policy =>
    {
        policy.WithOrigins(allowedOrigins)
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials(); // ONLY when using cookies/credentials
    });
});

// Pipeline — MUST be after UseRouting() and BEFORE UseAuthentication()/UseAuthorization()
app.UseCors(CorsPolicy);
```

> Security rule: Never combine `.AllowAnyOrigin()` with `.AllowCredentials()` (ASP.NET Core throws an exception if you try). Configure explicit origins per environment via `appsettings` / env vars.

```json
// appsettings.Development.json
{ "Cors": { "AllowedOrigins": [ "http://localhost:5173" ] } }
```

---

## 2. API Versioning Setup

*(Versioning strategies and deprecation policies live in `04-api-design/07-api-versioning.md`.)*

```bash
dotnet add src/MyApp.Api package Asp.Versioning.Http
dotnet add src/MyApp.Api package Asp.Versioning.Mvc.ApiExplorer
```

*(Use `Asp.Versioning.Mvc` instead of `Asp.Versioning.Http` if using Controllers.)*

```csharp
builder.Services
    .AddApiVersioning(options =>
    {
        options.DefaultApiVersion = new ApiVersion(1, 0);
        options.AssumeDefaultVersionWhenUnspecified = true;
        options.ReportApiVersions = true; // adds api-supported-versions header
        options.ApiVersionReader = new UrlSegmentApiVersionReader();
    })
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'V";          // v1, v2
        options.SubstituteApiVersionInUrl = true;
    });
```

### Minimal API Version Set

```csharp
var versionSet = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .ReportApiVersions()
    .Build();

var orders = app.MapGroup("/api/v{version:apiVersion}/orders")
    .WithApiVersionSet(versionSet);

orders.MapGet("/{id:guid}", GetOrderV1).MapToApiVersion(1, 0);
orders.MapGet("/{id:guid}", GetOrderV2).MapToApiVersion(2, 0);
```

---

## 3. Common Mistakes

| Mistake | Fix |
|---|---|
| Using `AllowAnyOrigin()` in production | Explicitly list allowed frontend origins |
| Calling `app.UseCors()` after `UseAuthorization()` | Place `UseCors()` before auth so preflight/`401` keep headers |
| Putting trailing slash in origin (`https://app.com/`) | Exact origin match — no trailing slash (`https://app.com`) |
| No versioning setup from day one | Start with `/v1` or `DefaultApiVersion(1, 0)` |
| Forgetting `SubstituteApiVersionInUrl = true` | OpenAPI paths show `{version}` literally instead of `v1` |
