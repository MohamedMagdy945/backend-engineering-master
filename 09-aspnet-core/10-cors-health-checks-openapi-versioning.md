# CORS, Health Checks & OpenAPI / Versioning Integration

## 1. CORS (Cross-Origin Resource Sharing)

**CORS** is a **browser security mechanism** that controls whether JavaScript loaded from one origin (`https://app.example.com`) may read responses from another origin (`https://api.example.com`).

> Key Fact: CORS is **not** API security or authentication. Tools like `curl`, Postman, and server-to-server clients ignore CORS completely. Always protect APIs with authentication and authorization.

### Configuring Named CORS Policies

```csharp
const string FrontendPolicy = "Frontend";

builder.Services.AddCors(options =>
{
    options.AddPolicy(FrontendPolicy, policy =>
    {
        policy.WithOrigins(
                "https://app.example.com",
                "https://admin.example.com")
              .WithMethods("GET", "POST", "PUT", "PATCH", "DELETE")
              .WithHeaders("Authorization", "Content-Type", "Idempotency-Key")
              .AllowCredentials(); // Needed for cookies / credentialed browser requests
    });
});

var app = builder.Build();

app.UseRouting();           // implicit in WebApplication unless placed explicitly
app.UseCors(FrontendPolicy); // MUST run BEFORE Auth, ResponseCaching, OutputCache & Endpoints
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

### Critical CORS Rules

- **Never combine `AllowAnyOrigin()` with `AllowCredentials()`:** ASP.NET Core throws at runtime because it violates the CORS specification.
- **Exact origin matching:** Origins include scheme + host + port — no trailing slash (`https://app.example.com`, not `https://app.example.com/`).
- **Preflight (`OPTIONS`) requests:** Browsers send an unauthenticated `OPTIONS` request before non-simple requests (e.g., JSON `POST` or custom `Authorization` header). Because `UseCors()` runs **before** `UseAuthentication()` and `UseAuthorization()`, preflight requests succeed with `204`.
- **Keep allowed origins in config:** Read origins from `appsettings.json` / environment variables rather than hardcoding `localhost`.

---

## 2. Health Checks (`AddHealthChecks` / `MapHealthChecks`)

Health checks let load balancers, Docker, and Kubernetes determine whether an instance should **stay running** or **receive traffic**.

### Liveness vs Readiness Probes

| Probe | Endpoint | What It Checks | Action on Failure |
|---|---|---|---|
| **Liveness** | `/health/live` | Only that the process is responsive (no external DB/Redis calls!) | Orchestrator **restarts** the container |
| **Readiness** | `/health/ready` | Critical dependencies (database, cache, message broker) | Orchestrator **removes pod from load balancer** (stops sending traffic) |

> Critical Rule: **Never** put a database check inside your **liveness** probe. If the database blips for 10 seconds, Kubernetes would restart all your healthy API pods at once and trigger a cascading outage.

### Implementation Example

```csharp
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.Extensions.Diagnostics.HealthChecks;

builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddCheck<DatabaseHealthCheck>("database", tags: ["ready"]);

var app = builder.Build();

// Liveness: fast, no external calls, skips auth/rate-limiting middleware
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live")
})
.AllowAnonymous()
.DisableRateLimiting()
.ShortCircuit();

// Readiness: checks tagged dependencies with a JSON report
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready"),
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(new
        {
            status = report.Status.ToString(),
            checks = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                durationMs = e.Value.Duration.TotalMilliseconds
            })
        });
    }
})
.AllowAnonymous()
.DisableRateLimiting();
```

Custom `IHealthCheck`:

```csharp
public sealed class DatabaseHealthCheck(AppDbContext db) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            return await db.Database.CanConnectAsync(cancellationToken)
                ? HealthCheckResult.Healthy()
                : HealthCheckResult.Unhealthy("Cannot connect to database.");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("Database check failed.", ex);
        }
    }
}
```

> Security Note: Do **not** expose connection strings, internal IPs, or raw exception messages in public readiness responses. Keep detailed reports on an internal port/network or restrict access.

---

## 3. OpenAPI Integration

OpenAPI produces a machine-readable JSON/YAML contract describing your endpoints, request bodies, status codes, and auth schemes.

### Built-In `Microsoft.AspNetCore.OpenApi` (.NET 9+)

Starting in .NET 9, ASP.NET Core includes built-in OpenAPI document generation via `Microsoft.AspNetCore.OpenApi` (replacing Swashbuckle as the default template package — though Swashbuckle and NSwag remain available if you prefer them):

```csharp
builder.Services.AddOpenApi(options =>
{
    options.AddDocumentTransformer((document, context, ct) =>
    {
        document.Info.Title = "Orders API";
        document.Info.Version = "v1";
        return Task.CompletedTask;
    });
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi(); // serves /openapi/v1.json
}
```

Pair the generated `/openapi/v1.json` with any interactive viewer (such as **Scalar**, **Swagger UI**, or **Redoc**).

### Getting Accurate Schemas

- **Minimal APIs:** Return `TypedResults.*` with `Results<Ok<OrderDto>, NotFound>` and add `.WithName(...)`, `.WithSummary(...)`, `.WithTags(...)`.
- **Controllers:** Use `ActionResult<T>` and `[ProducesResponseType<T>(StatusCodes.Status200OK)]`.
- **Auth scheme docs:** Add a document transformer (or Swashbuckle `AddSecurityDefinition`) to document JWT Bearer auth so tools like Scalar/Swagger UI show the Authorize button.
- **Exposure:** Typically expose interactive docs only in `Development`/`Staging`, or behind authentication in production.

---

## 4. API Versioning (`Asp.Versioning`)

API versioning lets you introduce breaking changes safely without breaking existing clients. In ASP.NET Core, the standard packages are **`Asp.Versioning.Http`** (Minimal APIs) and **`Asp.Versioning.Mvc`** (Controllers).

### Configuration

```csharp
using Asp.Versioning;

builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true; // adds api-supported-versions & api-deprecated-versions headers

    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"));
})
.AddApiExplorer(options =>
{
    options.GroupNameFormat = "'v'V";
    options.SubstituteApiVersionInUrl = true;
});
```

### Usage in Minimal APIs

```csharp
var versionSet = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .HasDeprecatedApiVersion(new ApiVersion(1, 0))
    .ReportApiVersions()
    .Build();

var orders = app.MapGroup("/api/v{version:apiVersion}/orders")
    .WithApiVersionSet(versionSet);

orders.MapGet("/{id:guid}", GetOrderV1).MapToApiVersion(1, 0);
orders.MapGet("/{id:guid}", GetOrderV2).MapToApiVersion(2, 0);
```

### Usage in Controllers

```csharp
[ApiController]
[ApiVersion("1.0", Deprecated = true)]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/orders")]
public sealed class OrdersController : ControllerBase
{
    [HttpGet("{id:guid}")]
    [MapToApiVersion("1.0")]
    public ActionResult<OrderV1Dto> GetV1(Guid id) => ...;

    [HttpGet("{id:guid}")]
    [MapToApiVersion("2.0")]
    public ActionResult<OrderV2Dto> GetV2(Guid id) => ...;
}
```

### Versioning Strategy Comparison

| Strategy | Example | Pros | Cons |
|---|---|---|---|
| **URL segment** | `/api/v2/orders` | Clear, easy to route/cache/debug | Changes resource URL |
| **Header** | `X-Api-Version: 2.0` | Clean URLs | Harder to test in a browser; needs `Vary` for caches |
| **Query string** | `/api/orders?api-version=2.0` | Simple defaults | Easy to overlook; clutters query params |

---

## 5. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Using `AllowAnyOrigin()` in production (or expecting CORS to block `curl`) | False sense of security or overly permissive cross-site access | Restrict to explicit origins; enforce AuthN/AuthZ independently |
| Putting `UseCors()` after `UseAuthorization()` | Preflight `OPTIONS` requests fail with `401` | Place `UseCors()` after `UseRouting()` and before Auth middleware |
| Adding trailing slashes to `WithOrigins("https://app.example.com/")` | CORS silently fails to match browser `Origin` header | Omit trailing slashes |
| Checking DB/Redis in the **liveness** probe | Temporary DB blip triggers cascading pod restarts | Split `/health/live` (process only) and `/health/ready` (dependencies) |
| Leaking exception messages/stack traces from health endpoints | Information disclosure | Return status + duration only on public endpoints |
| Leaving OpenAPI/Swagger UI publicly open on sensitive internal APIs | Exposes full API surface to attackers | Gate by environment or require auth |

---

## 6. Summary

- **CORS** is a browser-only policy configured with explicit origins and placed **before** Auth and caching middleware.
- **Health Checks** must separate **liveness** (process alive, no external dependencies) from **readiness** (dependencies reachable) and skip auth/rate limiting.
- **OpenAPI** (`Microsoft.AspNetCore.OpenApi` in .NET 9+) generates contracts directly from `TypedResults` and `[ProducesResponseType]`.
- **API Versioning** (`Asp.Versioning`) lets v1 and v2 coexist cleanly and advertise deprecated versions via response headers.

---

## References

- [Microsoft Learn — Enable CORS in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/cors)
- [Microsoft Learn — Health checks in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)
- [Microsoft Learn — ASP.NET Core OpenAPI support](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/overview)
- [GitHub — Asp.Versioning (dotnet/aspnet-api-versioning)](https://github.com/dotnet/aspnet-api-versioning)
