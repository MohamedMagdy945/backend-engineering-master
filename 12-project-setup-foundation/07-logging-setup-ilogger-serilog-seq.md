# Logging Setup (ILogger, Serilog, Seq)

## 1. How the Stack Fits Together

```text
Your Code (ILogger<T>)  ──►  Serilog (structured sink pipeline)  ──►  Console (JSON)
                                                                  ──►  Seq (local/central UI)
```

Keep business/application code depending **only** on `ILogger<T>` (`Microsoft.Extensions.Logging.Abstractions`) — wire **Serilog** at the `Api` host boundary.

---

## 2. Packages (`Api` Project)

```bash
dotnet add src/MyApp.Api package Serilog.AspNetCore
dotnet add src/MyApp.Api package Serilog.Sinks.Seq
```

---

## 3. Minimal Setup in `Program.cs`

```csharp
using Serilog;

Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    builder.Host.UseSerilog((context, services, logger) => logger
        .ReadFrom.Configuration(context.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext());

    var app = builder.Build();

    // Logs one structured summary event per HTTP request
    app.UseSerilogRequestLogging();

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
```

---

## 4. Configuration (`appsettings.json` & Seq)

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning",
        "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
      }
    },
    "WriteTo": [
      { "Name": "Console" },
      { "Name": "Seq", "Args": { "serverUrl": "http://localhost:5341" } }
    ],
    "Enrich": [ "FromLogContext" ]
  }
}
```

Run Seq locally with Docker:

```bash
docker run --rm -it -e ACCEPT_EULA=Y -p 5341:80 datalust/seq:latest
```

Open `http://localhost:5341` to search structured logs by property (e.g., `OrderId = 'ord_101'`).

*(In production containers, write structured JSON to stdout using `RenderedCompactJsonFormatter` and let your log collector ship it.)*

---

## 5. Structured Logging Rules

Use **message templates**, never string interpolation:

```csharp
// ❌ Loses structured properties & allocates even when Debug is off
logger.LogInformation($"Order {order.Id} created for {order.UserId}");

// ✅ Structured — searchable in Seq / ELK
logger.LogInformation("Order {OrderId} created for user {UserId}", order.Id, order.UserId);
```

| Level | Use For |
|---|---|
| `Debug` / `Trace` | Local troubleshooting (off in prod) |
| `Information` | Meaningful business events, startup, request summaries |
| `Warning` | Recoverable issues, retries, validation/rate-limit spikes |
| `Error` | Failed operations requiring attention |
| `Critical` / `Fatal` | App crash or unrecoverable outage |

**Never log:** passwords, JWTs, refresh tokens, API keys, connection strings, or payment card numbers.

---

## 6. Common Mistakes

| Mistake | Fix |
|---|---|
| String interpolation in `LogInformation($"...")` | Use structured message templates `{Property}` |
| Referencing `Serilog` directly in `Application`/`Domain` | Use `ILogger<T>` everywhere outside `Api` |
| Missing `Log.CloseAndFlush()` | Always flush in `finally` on shutdown |
| Noisy `Microsoft.*` `Information` logs drowning signal | Override `Microsoft.AspNetCore` to `Warning` |
| Logging request/response bodies blindly | Redact secrets, tokens, and PII |
