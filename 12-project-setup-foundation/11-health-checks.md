# Health Checks

## 1. Liveness vs. Readiness

Expose **two** separate endpoints so orchestrators (Docker, Kubernetes, load balancers) make the right decision:

| Endpoint | Question | Checks | On Failure |
|---|---|---|---|
| `/health/live` | "Is the process running?" | **None** (self only) | Restart container |
| `/health/ready` | "Can it serve traffic?" | Database, Redis, critical dependencies | Stop routing traffic (don't restart!) |

> Note: Never put the database check on `/health/live` — a brief DB blip would cause Kubernetes to restart all your healthy API pods in a loop.

---

## 2. Packages

```bash
dotnet add src/MyApp.Api package AspNetCore.HealthChecks.NpgSql
# optional: AspNetCore.HealthChecks.Redis, AspNetCore.HealthChecks.Uris
```

*(Or use `AddDbContextCheck<AppDbContext>()` from `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore`.)*

---

## 3. Registration & Mapping

```csharp
// Registration
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddNpgSql(
        builder.Configuration.GetConnectionString("Database")!,
        name: "postgres",
        tags: ["ready"],
        timeout: TimeSpan.FromSeconds(3));

// Mapping (AllowAnonymous + ShortCircuit skips auth/logging noise if desired)
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live")
}).AllowAnonymous().ShortCircuit();

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready"),
    ResponseWriter = WriteJsonResponse
}).AllowAnonymous();
```

Simple JSON response writer:

```csharp
static Task WriteJsonResponse(HttpContext context, HealthReport report)
{
    context.Response.ContentType = "application/json";
    var payload = new
    {
        status = report.Status.ToString(),
        checks = report.Entries.Select(e => new
        {
            name = e.Key,
            status = e.Value.Status.ToString(),
            durationMs = e.Value.Duration.TotalMilliseconds
        })
    };
    return context.Response.WriteAsJsonAsync(payload);
}
```

*(Do not leak raw exception messages or connection strings in public health check output.)*

---

## 4. Custom Health Check

```csharp
public sealed class ExternalApiHealthCheck(HttpClient http) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context, CancellationToken ct = default)
    {
        try
        {
            using var res = await http.GetAsync("/ping", ct);
            return res.IsSuccessStatusCode
                ? HealthCheckResult.Healthy()
                : HealthCheckResult.Degraded($"Status {(int)res.StatusCode}");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("External API unreachable.", ex);
        }
    }
}
```

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Checking the DB on `/health/live` | Put external deps on `/health/ready` only |
| No timeout on dependency checks | Set short timeouts (e.g., 2–5 seconds) |
| Exposing stack traces / internal URLs publicly | Return status + duration only (or restrict internally) |
| Blocking health checks behind `[Authorize]` | Mark probes `.AllowAnonymous()` |
| Heavy queries inside health checks | Use lightweight pings (`SELECT 1`) |
