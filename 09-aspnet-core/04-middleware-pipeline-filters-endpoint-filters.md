# Middleware Pipeline, Filters & Endpoint Filters

## 1. The Middleware Pipeline

Middleware are small components chained together around every HTTP request. Each one can run code **before** calling `next`, **after** `next` returns, or **short-circuit** the request by not calling `next`.

```text
Request  ──► [ M1 before ] ──► [ M2 before ] ──► [ Endpoint ]
                                                      │
Response ◄── [ M1 after  ] ◄── [ M2 after  ] ◄────────┘
```

If `M1` does **not** call `await next(context)`, `M2` and the endpoint never run — the response flows straight back out (short-circuiting).

### Building-Block Methods

| Method | Behavior | Rejoins Main Pipeline? |
|---|---|---|
| `app.Use(...)` | Runs logic and can call `await next()` | Yes |
| `app.Run(...)` | Terminal middleware (no `next`); ends pipeline | No |
| `app.Map("/path", ...)` | Branches on path prefix | No |
| `app.MapWhen(pred, ...)` | Branches on any predicate | No |
| `app.UseWhen(pred, ...)` | Branches on predicate, then continues | **Yes** |

```csharp
// Inline middleware
app.Use(async (context, next) =>
{
    var start = Stopwatch.GetTimestamp();
    await next();
    var elapsed = Stopwatch.GetElapsedTime(start);
    app.Logger.LogInformation("{Method} {Path} → {Status} ({Ms} ms)",
        context.Request.Method, context.Request.Path,
        context.Response.StatusCode, elapsed.TotalMilliseconds);
});
```

> Tip: Use `UseWhen` (not `MapWhen`) when a conditional branch should still reach your endpoints afterward.

---

## 2. Writing Custom Middleware

### 2.1 Convention-Based Middleware

Must have a constructor taking `RequestDelegate` and a public `Invoke` or `InvokeAsync` method.

```csharp
public sealed class CorrelationIdMiddleware(RequestDelegate next)
{
    private const string HeaderName = "X-Correlation-Id";

    // Scoped services go in InvokeAsync — NOT the constructor!
    public async Task InvokeAsync(HttpContext context, ICorrelationContext correlation)
    {
        var id = context.Request.Headers[HeaderName].FirstOrDefault()
                 ?? context.TraceIdentifier;

        correlation.CorrelationId = id;
        context.Response.OnStarting(() =>
        {
            context.Response.Headers[HeaderName] = id;
            return Task.CompletedTask;
        });

        await next(context);
    }
}

app.UseMiddleware<CorrelationIdMiddleware>();
```

> Critical Lifetime Rule: Convention-based middleware is constructed **once** (effectively singleton). Inject **scoped** services as parameters of `InvokeAsync`, never in the constructor.

### 2.2 Factory-Based Middleware (`IMiddleware`)

Strongly typed and resolved per request from DI — so constructor injection of **scoped** services works naturally.

```csharp
public sealed class AuditMiddleware(IAuditWriter writer) : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        await next(context);
        await writer.LogAsync(context.Request.Path, context.Response.StatusCode);
    }
}

// Required DI registration
builder.Services.AddTransient<AuditMiddleware>();

// Pipeline
app.UseMiddleware<AuditMiddleware>();
```

| Aspect | Convention-Based | `IMiddleware` |
|---|---|---|
| Extra DI registration | Not needed | Required (`AddTransient` / `AddScoped`) |
| Scoped DI in constructor | No (captive dependency!) | Yes |
| Compile-time contract | No | Yes |
| Allocation overhead | None (created once) | Created per request |

---

## 3. Middleware Ordering Rules

Order is everything — each middleware sees only what ran before it.

```text
1. UseForwardedHeaders()        ← real client IP/scheme behind reverse proxy
2. UseExceptionHandler()        ← catches errors from everything below
3. UseHsts()                    ← production HTTPS policy header
4. UseHttpsRedirection()        ← redirect HTTP → HTTPS
5. MapStaticAssets() / Static   ← serve static files early (skip auth/rate limit)
6. UseRouting()                 ← match URL → Endpoint (implicit in WebApplication)
7. UseCors()                    ← must run BEFORE auth & response generation
8. UseAuthentication()          ← populates HttpContext.User
9. UseAuthorization()           ← enforces policies against User + Endpoint
10. UseRateLimiter()            ← throttle after routing (can be per-endpoint/user)
11. UseOutputCache()            ← return cached response before running endpoint
12. Custom middleware           ← logging, tenant resolution, correlation IDs
13. MapControllers / MapGet ... ← endpoint execution
```

Key ordering traps:
- `UseExceptionHandler()` goes near the **top** so it catches exceptions from middleware, routing, and endpoints alike.
- `UseCors()` runs **before** `UseAuthorization()` so preflight `OPTIONS` requests and `401`/`403` responses carry CORS headers.
- `UseAuthentication()` must run **before** `UseAuthorization()`.
- `UseRateLimiter()` after `UseAuthentication()` lets you partition limits by authenticated user ID instead of just IP.

---

## 4. MVC / Controller Filters

Filters run **inside** MVC's action execution (after routing and middleware). They understand MVC concepts like `ModelState`, bound action arguments, and `IActionResult`.

```text
Middleware
  └── Authorization Filters   (IAsyncAuthorizationFilter) — runs first; short-circuits 401/403
        └── Resource Filters  (IAsyncResourceFilter)      — wraps model binding (e.g., caching)
              └── [ Model Binding & Validation ]
                    └── Action Filters    (IAsyncActionFilter)    — wraps action method
                          └── [ Controller Action ]
                    └── Exception Filters (IAsyncExceptionFilter) — catches action/binding errors
              └── Result Filters          (IAsyncResultFilter)    — wraps IActionResult execution
```

| Filter Type | Interface | Best For |
|---|---|---|
| **Authorization** | `IAsyncAuthorizationFilter` | Custom access checks (prefer Auth Policies when possible) |
| **Resource** | `IAsyncResourceFilter` | Short-circuiting before model binding (response caching, disabling form binding) |
| **Action** | `IAsyncActionFilter` | Inspecting bound args, validation short-circuit, timing/logging actions |
| **Exception** | `IAsyncExceptionFilter` | Controller-specific error translation (not global API errors) |
| **Result** | `IAsyncResultFilter` | Wrapping/modifying `IActionResult` headers or payloads |

### Example: `IAsyncActionFilter`

```csharp
public sealed class ExecutionTimeFilter(ILogger<ExecutionTimeFilter> logger) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context, ActionExecutionDelegate next)
    {
        var start = Stopwatch.GetTimestamp();
        var executed = await next(); // runs the action

        logger.LogInformation("Action {Action} finished in {Ms} ms (Exception: {HasError})",
            context.ActionDescriptor.DisplayName,
            Stopwatch.GetElapsedTime(start).TotalMilliseconds,
            executed.Exception is not null);
    }
}
```

### Filter Scopes & Execution Order

Filters can be applied at three scopes and execute **Global → Controller → Action** (reversing on the way out):

```csharp
// Global
builder.Services.AddControllers(o => o.Filters.Add<ExecutionTimeFilter>());

// Controller or Action (use ServiceFilter when the filter has DI dependencies)
[ServiceFilter(typeof(ExecutionTimeFilter))]
```

Implement `IOrderedFilter` (lower `Order` runs outermost) to override default scoping.

---

## 5. Minimal API Endpoint Filters (`IEndpointFilter`)

Minimal APIs don't use MVC filters — they use lightweight **`IEndpointFilter`** wrappers that run right around the route handler, with access to **bound parameters** and the **return value**.

```csharp
public sealed class ValidationFilter<T>(IValidator<T> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var request = context.Arguments.OfType<T>().FirstOrDefault();
        if (request is null)
            return TypedResults.Problem(statusCode: 400, title: "Request body is required.");

        var result = await validator.ValidateAsync(request, context.HttpContext.RequestAborted);
        if (!result.IsValid)
            return TypedResults.ValidationProblem(result.ToDictionary());

        return await next(context); // proceed to next filter or handler
    }
}
```

Attach per endpoint or across an entire `RouteGroupBuilder`:

```csharp
var orders = app.MapGroup("/v1/orders");

orders.MapPost("/", CreateOrder)
    .AddEndpointFilter<ValidationFilter<CreateOrderRequest>>();

// Inline filter (runs outermost if registered first)
orders.AddEndpointFilter(async (ctx, next) =>
{
    var result = await next(ctx);
    return result;
});
```

- **Order:** filters run **FIFO** (first added wraps outermost).
- **Startup inspection:** use `.AddEndpointFilterFactory((factoryCtx, next) => ...)` when you need to inspect `factoryCtx.MethodInfo` or attributes once at startup instead of on every request.
- Unlike middleware, endpoint filters can **inspect or replace the handler's return object** before it is serialized to HTTP.

---

## 6. Middleware vs. MVC Filters vs. Endpoint Filters

| Aspect | Middleware | MVC Filters | Endpoint Filters |
|---|---|---|---|
| Works with | **Everything** (MVC, Minimal APIs, static files) | Controllers / Razor Pages only | Minimal APIs only (and route groups) |
| Access to bound parameters | No (raw `HttpContext` only) | Yes (`ActionArguments`) | Yes (`Arguments`) |
| Access to return value | Raw response `Stream` only | Yes (`IActionResult`) | Yes (`object?` before serialization) |
| Short-circuit before model binding | Yes | Resource filters only | No (binding happens first) |
| Global error handling | Yes (`UseExceptionHandler`) | No (misses middleware/routing) | No |
| Best for | Logging, CORS, auth, rate limiting, exceptions, headers, compression | Controller-specific concerns | Minimal API validation, mapping, auditing |

**Rule of thumb:** default to **middleware** for cross-cutting HTTP concerns; reach for **filters / endpoint filters** only when you need access to **bound C# arguments or return values**.

---

## 7. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Injecting a scoped service into convention-based middleware constructor | Captive dependency / `InvalidOperationException` | Inject it in `InvokeAsync(...)`, or implement `IMiddleware` |
| Forgetting to register an `IMiddleware` class in DI | Runtime `InvalidOperationException` | Call `builder.Services.AddTransient<T>()` |
| Placing `app.Run(...)` before other middleware/endpoints | Everything registered after it never executes | Use `app.Use(...)`; reserve `Run` for terminal fallback |
| Using `MapWhen` expecting the request to reach endpoints | Pipeline ends at the branch | Use `UseWhen` so the branch rejoins |
| Modifying headers/status after `await next()` | `InvalidOperationException` once response started | Use `Response.OnStarting(...)` |
| Relying on `IExceptionFilter` for global API error handling | Misses exceptions in middleware, routing, and Minimal APIs | Use `UseExceptionHandler()` / `IExceptionHandler` |
| Putting `UseAuthorization()` before `UseAuthentication()` | `HttpContext.User` is empty; requests fail with `401` | Always register `UseAuthentication()` first |
| Putting `UseCors()` after `UseAuthorization()` | Preflight/error responses miss CORS headers | Register `UseCors()` after `UseRouting()` and before auth |
