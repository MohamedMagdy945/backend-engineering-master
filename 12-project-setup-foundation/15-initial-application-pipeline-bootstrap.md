# Initial Application Pipeline & Bootstrap

## 1. The Complete `Program.cs` Skeleton

Everything from section 13 wired together cleanly — minimal, ordered, and production-ready:

```csharp
using Serilog;

Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    // 1. Logging
    builder.Host.UseSerilog((ctx, services, logger) => logger
        .ReadFrom.Configuration(ctx.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext());

    // 2. Services (each layer owns its own DI extension)
    builder.Services
        .AddApplication()
        .AddInfrastructure(builder.Configuration)
        .AddApi(builder.Configuration);

    var app = builder.Build();

    // 3. Middleware pipeline (order matters!)
    app.UseForwardedHeaders();
    app.UseExceptionHandler();
    app.UseStatusCodePages();
    app.UseSerilogRequestLogging();

    if (app.Environment.IsDevelopment())
    {
        app.MapOpenApi();
        app.MapScalarApiReference();
    }
    else
    {
        app.UseHsts();
    }

    app.UseHttpsRedirection();
    app.UseCors("DefaultCors");
    app.UseAuthentication();
    app.UseAuthorization();
    app.UseRateLimiter();

    // 4. Endpoints
    app.MapHealthChecks("/health/live", new() { Predicate = c => c.Tags.Contains("live") })
       .AllowAnonymous().ShortCircuit();
    app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") })
       .AllowAnonymous();

    app.MapGroup("/api/v{version:apiVersion}")
       .WithApiVersionSet(app.BuildDefaultApiVersionSet())
       .MapEndpoints();

    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly.");
}
finally
{
    Log.CloseAndFlush();
}

// Needed for WebApplicationFactory<Program> in integration tests
public partial class Program;
```

---

## 2. Bootstrap Order Cheat Sheet

```text
1. Bootstrap logger        (catches startup crashes before DI is built)
2. Configuration & Options (fail fast with ValidateOnStart)
3. Layer DI registration   (AddApplication / AddInfrastructure / AddApi)
4. Proxy & error handling  (UseForwardedHeaders → UseExceptionHandler → UseStatusCodePages)
5. Request logging         (UseSerilogRequestLogging)
6. Env-specific setup      (OpenAPI in Dev, HSTS in Prod)
7. Transport & CORS        (UseHttpsRedirection → UseCors)
8. Security & throttling   (UseAuthentication → UseAuthorization → UseRateLimiter)
9. Health checks & routes  (/health/live, /health/ready, versioned endpoints)
```

---

## 3. Ready-for-First-Feature Checklist

- Solution builds with `TreatWarningsAsErrors` and clean dependency direction
- `Directory.Packages.props` manages all NuGet versions centrally
- Secrets loaded via User Secrets (Dev) / env vars or vault (Prod)
- `Options` validated with `.ValidateOnStart()`
- EF Core configured with migrations scriptable in CI
- Structured logging (Serilog) working without sensitive data
- Global `IExceptionHandler` returns RFC 9457 `ProblemDetails` with `traceId`
- AuthN/AuthZ wired with a fail-closed fallback policy
- CORS, API versioning, OpenAPI, and `/health/live` + `/health/ready` mapped
- `public partial class Program;` exposed for `WebApplicationFactory<Program>` tests
