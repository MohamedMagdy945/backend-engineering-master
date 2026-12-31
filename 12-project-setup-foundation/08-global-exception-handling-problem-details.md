# Global Exception Handling & Problem Details

## 1. Why Set This Up Early

Unhandled exceptions should never return HTML pages, stack traces, or inconsistent JSON shapes. Centralize them once into RFC 9457 **`application/problem+json`** (see *Error Handling & Problem Details*).

```text
Request ──► Middleware ──► Endpoint ──► throws exception
                                              │
                 GlobalExceptionHandler ◄─────┘
                        │
                        ▼
        HTTP 500 / 4xx + application/problem+json + traceId
```

---

## 2. Enable Problem Details + `IExceptionHandler` (.NET 8/9+)

```csharp
public sealed class GlobalExceptionHandler(
    IProblemDetailsService problemDetails,
    ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context, Exception exception, CancellationToken ct)
    {
        var (status, title) = exception switch
        {
            ValidationException => (StatusCodes.Status400BadRequest, "Validation failed"),
            NotFoundException   => (StatusCodes.Status404NotFound, "Resource not found"),
            ConflictException   => (StatusCodes.Status409Conflict, "Conflict"),
            _                   => (StatusCodes.Status500InternalServerError, "Internal server error")
        };

        if (status >= 500)
            logger.LogError(exception, "Unhandled exception on {Method} {Path}",
                context.Request.Method, context.Request.Path);

        context.Response.StatusCode = status;

        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = context,
            Exception = exception,
            ProblemDetails = new ProblemDetails
            {
                Status = status,
                Title = title,
                Detail = status >= 500 ? "An unexpected error occurred." : exception.Message,
                Instance = context.Request.Path
            }
        });
    }
}
```

### Register in `Program.cs`

```csharp
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = ctx =>
    {
        ctx.ProblemDetails.Extensions["traceId"] = ctx.HttpContext.TraceIdentifier;
    };
});

builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

var app = builder.Build();

app.UseExceptionHandler();   // place near the top of the pipeline
app.UseStatusCodePages();    // converts empty 404/401/403 into ProblemDetails too
```

---

## 3. Sample Response

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.6.1",
  "title": "Internal server error",
  "status": 500,
  "detail": "An unexpected error occurred.",
  "instance": "/v1/orders/999",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00"
}
```

You can also chain multiple handlers — e.g., `AddExceptionHandler<ValidationExceptionHandler>()` before `AddExceptionHandler<GlobalExceptionHandler>()`. First handler returning `true` wins.

---

## 4. Exceptions vs. Expected Errors

- Reserve **exceptions** for unexpected failures (DB down, bugs, network errors).
- For expected business failures (not found, invalid state), consider returning a **Result pattern** or explicit `TypedResults` (`NotFound()`, `Conflict()`, `ValidationProblem()`).

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Returning `exception.Message` or stack traces on `500` in prod | Return a generic message; log full exception internally |
| Wrapping every controller action in `try/catch` | Handle globally with `IExceptionHandler` |
| Putting `app.UseExceptionHandler()` after routing/auth | Put it near the **top** of the middleware pipeline |
| Using `IExceptionFilter` instead of middleware | `IExceptionFilter` misses Minimal APIs and middleware errors |
| Forgetting `UseStatusCodePages()` | Empty `404`/`405` responses skip Problem Details format |
