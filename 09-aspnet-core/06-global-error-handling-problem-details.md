# Global Error Handling & Problem Details

## 1. Why Centralize Error Handling?

Scattering `try/catch` blocks across every controller or endpoint leads to duplicated code, inconsistent JSON error shapes, and accidental leaks of internal details (stack traces, SQL errors, connection strings).

Centralized error handling ensures:

- **One consistent contract** across the entire API (`application/problem+json`, RFC 9457)
- **Zero leaked internals** in production responses
- **Centralized logging & correlation** (`traceId`, request path, user/tenant metadata)
- **Thin endpoints** free of repetitive exception boilerplate

```text
Request
   │
   ▼
UseExceptionHandler()          ◄── catches unhandled exceptions
   │
   ▼
UseStatusCodePages()           ◄── turns empty 4xx/5xx into ProblemDetails
   │
   ▼
Middleware & Endpoint
   ├── Expected failure   ──► Return 400 / 404 / 409 / 422 directly (or via Result pattern)
   └── Unexpected error   ──► Throws ──► IExceptionHandler chain ──► Log + ProblemDetails
```

---

## 2. Expected Errors vs Unexpected Exceptions

Not every error should be thrown as an exception:

| Category | Examples | Recommended Handling |
|---|---|---|
| **Expected (business/input)** | Invalid DTO, order not found, duplicate email, insufficient stock | Return `TypedResults.NotFound()` / `Conflict()` / `ValidationProblem()` or use the **Result pattern** |
| **Unexpected (system/bug)** | Database outage, network timeout, `NullReferenceException`, unhandled failures | Let it bubble to global **`IExceptionHandler`**; log and return `500` (or `503`/`504`) |

> Rule of thumb: Exceptions are for **exceptional** situations, not normal control flow. Reserve global exception handlers for failures endpoints shouldn't handle one-by-one.

---

## 3. Problem Details (RFC 9457)

**RFC 9457** *(which obsoleted RFC 7807)* defines a standard HTTP error format using the media type **`application/problem+json`**.

### Standard Structure

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.6.1",
  "title": "An error occurred while processing your request.",
  "status": 500,
  "detail": "Something went wrong. Please reference the traceId when contacting support.",
  "instance": "POST /api/orders",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00"
}
```

| Field | Purpose |
|---|---|
| `type` | URI identifying the error category (e.g., RFC link or your docs URL) |
| `title` | Short, human-readable summary (stable per error type) |
| `status` | HTTP status code matching the response header |
| `detail` | Specific explanation safe to show to the caller |
| `instance` | Specific occurrence (commonly `{Method} {Path}`) |
| *Extensions* | Extra custom fields such as `traceId`, `errors`, or `errorCode` |

### Registering & Customizing `AddProblemDetails`

```csharp
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = context =>
    {
        context.ProblemDetails.Instance =
            $"{context.HttpContext.Request.Method} {context.HttpContext.Request.Path}";

        context.ProblemDetails.Extensions.TryAdd(
            "traceId",
            context.HttpContext.TraceIdentifier);

        // Only expose exception details in Development
        if (context.Exception is not null && builder.Environment.IsDevelopment())
        {
            context.ProblemDetails.Extensions["exception"] = context.Exception.GetType().Name;
            context.ProblemDetails.Detail = context.Exception.Message;
        }
    };
});
```

---

## 4. `IExceptionHandler` (.NET 8+)

Prior to .NET 8, developers wrote custom `try/catch` middleware. In modern ASP.NET Core, **`IExceptionHandler`** integrates directly with `UseExceptionHandler()` and supports **chained handlers**.

### Implementing a Handler

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

public sealed class GlobalExceptionHandler(
    IProblemDetailsService problemDetailsService,
    ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        // Client disconnected — avoid noisy 500 error logs
        if (exception is OperationCanceledException && httpContext.RequestAborted.IsCancellationRequested)
        {
            logger.LogInformation("Request {Method} {Path} was canceled by the client.",
                httpContext.Request.Method,
                httpContext.Request.Path);

            httpContext.Response.StatusCode = 499; // Client Closed Request (Nginx convention)
            return true;
        }

        logger.LogError(exception,
            "Unhandled exception on {Method} {Path} (TraceId: {TraceId})",
            httpContext.Request.Method,
            httpContext.Request.Path,
            httpContext.TraceIdentifier);

        httpContext.Response.StatusCode = StatusCodes.Status500InternalServerError;

        return await problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            Exception = exception,
            ProblemDetails = new ProblemDetails
            {
                Status = StatusCodes.Status500InternalServerError,
                Title = "Internal Server Error",
                Detail = "An unexpected error occurred while processing the request."
            }
        });
    }
}
```

### Chaining Multiple Handlers

Handlers execute **in registration order**. Return `true` to stop the chain, or `false` to pass the exception to the next handler:

```csharp
// Specific handler runs first
builder.Services.AddExceptionHandler<BadRequestExceptionHandler>();
// Fallback catch-all runs last
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseExceptionHandler();   // Required — activates registered IExceptionHandler instances
app.UseStatusCodePages();    // Converts empty 401/403/404/405 responses into ProblemDetails
```

```text
Exception thrown
      │
      ▼
1. BadRequestExceptionHandler
      ├── Handles it? ──► returns true  (writes 400 ProblemDetails, stops)
      └── Not yours?  ──► returns false (passes to next handler)
      │
      ▼
2. GlobalExceptionHandler
      └── Logs + writes 500 ProblemDetails, returns true
```

> Important Lifetime Note: `IExceptionHandler` implementations are registered as **singletons** by default. Do **not** inject scoped services (like `DbContext`) directly into their constructor.

---

## 5. Handling Non-Exception Error Status Codes (`UseStatusCodePages`)

`UseExceptionHandler()` only catches **thrown exceptions**. It does **not** run when an endpoint or middleware simply sets `404 Not Found`, `401 Unauthorized`, `403 Forbidden`, or `405 Method Not Allowed` with an empty body.

Adding **`app.UseStatusCodePages()`** (with `AddProblemDetails()`) ensures those responses also return valid `application/problem+json` instead of a blank body:

```csharp
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseExceptionHandler();
app.UseStatusCodePages();
```

---

## 6. Common Exception → Status Code Mapping

When mapping exceptions centrally (or converting domain errors to HTTP), stay consistent with HTTP semantics:

| Error / Exception | HTTP Status | Log Level |
|---|---|---|
| `BadHttpRequestException` (malformed JSON / body too large) | `400` / `413` | `Information` / `Warning` |
| Validation failure | `400 Bad Request` (`ValidationProblemDetails`) | `Information` |
| Unauthorized (missing/invalid credentials) | `401 Unauthorized` | `Information` |
| Forbidden (lacks permission) | `403 Forbidden` | `Warning` |
| Resource not found | `404 Not Found` | `Information` |
| Concurrency / duplicate / conflict | `409 Conflict` | `Warning` |
| Client canceled (`RequestAborted`) | `499 Client Closed Request` | `Information` |
| `TimeoutException` (upstream call) | `504 Gateway Timeout` | `Error` |
| Unhandled system/bug exception | `500 Internal Server Error` | `Error` / `Critical` |

---

## 7. Edge Cases to Know

### Response Already Started (`Response.HasStarted`)

If an exception happens **after** Kestrel has already started sending headers or streaming body bytes, ASP.NET Core **cannot** change the status code or write `ProblemDetails`. `ExceptionHandlerMiddleware` logs the error and lets the connection abort cleanly.

### Development vs Production

- In `Development`, you can keep detailed exception messages (or `UseDeveloperExceptionPage()` if you omit `UseExceptionHandler()` in dev).
- In `Production`, **never** return `exception.Message`, `exception.StackTrace`, SQL queries, or internal hostnames — return a generic `detail` plus the `traceId` so support/engineers can look up the full exception in logs.
- Note: Calling `app.UseExceptionHandler()` unconditionally overrides the automatic `DeveloperExceptionPage` in Development. That is often **desirable** if you want clients/frontend devs to always receive `ProblemDetails` (optionally with extra fields gated by `IsDevelopment()`).

### Middleware Ordering

Place `UseExceptionHandler()` near the **very top** of the pipeline (right after `UseForwardedHeaders()` so logs include the real client IP):

```text
1. UseForwardedHeaders()
2. UseExceptionHandler()
3. UseStatusCodePages()
4. UseHsts() / UseHttpsRedirection()
5. UseCors() / UseAuthentication() / UseAuthorization()
6. MapControllers() / MapGet()
```

---

## 8. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Returning `ex.Message` or `ex.StackTrace` in Production | Security vulnerability (leaks SQL, paths, secrets, internals) | Return safe generic message + `traceId`; log full exception server-side |
| Registering `AddExceptionHandler<T>()` and forgetting `app.UseExceptionHandler()` | Handler never executes | Call `app.UseExceptionHandler()` at the top of the pipeline |
| Returning `200 OK` with `{ "success": false, "error": "..." }` | Breaks HTTP semantics, monitoring, retries, and client SDKs | Use proper 4xx/5xx status codes + `ProblemDetails` |
| Forgetting `app.UseStatusCodePages()` | Empty bodies on `404`/`401`/`403`/`405` responses | Call `app.UseStatusCodePages()` alongside `AddProblemDetails()` |
| Injecting scoped services (e.g., `DbContext`) into `IExceptionHandler` | Captive dependency / startup validation error | Keep `IExceptionHandler` stateless/singleton-safe |
| Logging client disconnects (`RequestAborted`) as `Error` | Alert fatigue & false `500` spikes | Check `httpContext.RequestAborted.IsCancellationRequested` |
| Using exceptions for normal validation or "not found" flows | Poor performance, noisy traces, hard-to-read control flow | Return typed HTTP results or use the Result pattern |

---

## 9. Summary

- Centralize unexpected error handling with **`app.UseExceptionHandler()`** + **`IExceptionHandler`** (.NET 8+) instead of scattering `try/catch` blocks.
- Standardize error payloads with **RFC 9457 `ProblemDetails`** (`application/problem+json`) via `AddProblemDetails()` and include a **`traceId`** on every error.
- Add **`app.UseStatusCodePages()`** so non-exception errors (`401`, `403`, `404`, `405`) also return `ProblemDetails`.
- Chain specific `IExceptionHandler` implementations before a catch-all `500` handler, keep them **singleton-safe**, and handle **client disconnects** cleanly.
- Never leak exception details or stack traces in Production; handle expected business errors with explicit results/status codes.

---

## References

- [Microsoft Learn — Handle errors in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling)
- [Microsoft Learn — Handle errors in ASP.NET Core APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling-api)
- [Microsoft Learn — IExceptionHandler API](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.diagnostics.iexceptionhandler)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
