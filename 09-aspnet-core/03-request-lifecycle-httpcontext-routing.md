# Request Lifecycle, HttpContext & Routing

## 1. End-to-End Request Lifecycle

Every HTTP request entering an ASP.NET Core app follows the same lifecycle — from raw bytes on Kestrel to a response sent back to the client:

```text
1. Client sends HTTP request
         │
         ▼
2. Kestrel parses HTTP & creates HttpContext + DI request scope
         │
         ▼
3. Middleware Pipeline (Request Phase — top to bottom)
   ├── UseForwardedHeaders()
   ├── UseExceptionHandler()
   ├── UseHttpsRedirection()
   ├── [UseRouting()]            ← matches URL → Endpoint + metadata
   ├── UseCors()
   ├── UseAuthentication()       ← sets HttpContext.User
   ├── UseAuthorization()        ← checks Endpoint auth metadata
   ├── UseRateLimiter()
   └── ...
         │
         ▼
4. Endpoint Execution
   ├── Model binding & validation (or Minimal API parameter binding)
   ├── Filters / Endpoint Filters
   └── Controller Action or Minimal API Handler
         │
         ▼
5. Middleware Pipeline (Response Phase — bottom to top)
   └── Logging, compression, error handling (if response hasn't started)
         │
         ▼
6. Kestrel sends HTTP response → OnCompleted callbacks → DI scope disposed
```

### Important Nuance with `WebApplication`

With `WebApplication`, ASP.NET Core **implicitly** inserts `UseRouting()` at the start of the pipeline and endpoint execution at the end:

- Middleware registered in `Program.cs` can inspect the matched `Endpoint` automatically (`context.GetEndpoint()`).
- If you need middleware to run **before** routing (for example, URL rewriting or path-base adjustment), call `app.UseRouting()` explicitly **after** that middleware.

```csharp
app.UseForwardedHeaders();
app.UsePathBase("/api");
app.UseRouting();          // explicit routing boundary

// Everything below sees the matched Endpoint and RouteValues
app.UseCors();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

---

## 2. `HttpContext` (The Per-Request Object)

`HttpContext` encapsulates **everything** about a single HTTP request and its response. It is created when the request arrives and disposed/recycled once the response completes.

### Key Properties

| Property | What It Holds | Common Use |
|---|---|---|
| `Request` | Method, `Path`, `Query`, `Headers`, `Cookies`, `RouteValues`, `Body` (`Stream`) | Inspecting incoming HTTP data |
| `Response` | `StatusCode`, `Headers`, `Cookies`, `Body` (`Stream`), `HasStarted` | Writing status, headers, and response body |
| `User` | `ClaimsPrincipal` | Authenticated identity and claims |
| `Connection` | `RemoteIpAddress`, `LocalIpAddress`, `Id` | Client IP (after `UseForwardedHeaders`), connection info |
| `TraceIdentifier` | Unique string ID per request | Request correlation in logs & `ProblemDetails` |
| `RequestAborted` | `CancellationToken` | Canceling DB/HTTP calls when the client disconnects |
| `Items` | `IDictionary<object, object?>` | Sharing lightweight data across middleware/filters in the same request |
| `RequestServices` | Scoped `IServiceProvider` | Resolving request-scoped services inside middleware |
| `Features` | `IFeatureCollection` | Low-level server/protocol features (timeouts, HTTP/2, etc.) |
| `GetEndpoint()` | Matched `Endpoint?` | Reading endpoint metadata (`[Authorize]`, tags, rate limit policy) |

### Response Lifecycle Hooks & `HasStarted`

Once Kestrel flushes the status line and headers to the network, `Response.HasStarted` becomes `true`. After that point, modifying `StatusCode` or `Headers` throws an `InvalidOperationException`.

```csharp
// Safely add a header right before headers are flushed to the client
app.Use(async (context, next) =>
{
    context.Response.OnStarting(() =>
    {
        context.Response.Headers["X-Trace-Id"] = context.TraceIdentifier;
        return Task.CompletedTask;
    });

    await next();
});
```

Use `Response.OnCompleted(...)` for cleanup or telemetry that should run **after** the response has been completely sent.

### `HttpContext` Lifetime & Thread-Safety Rules

`HttpContext` is **not thread-safe** and is **recycled** after the request ends.

| Do | Don't |
|---|---|
| Pass `context.RequestAborted` to async DB/HTTP calls | Ignore `CancellationToken` on slow queries |
| Copy primitive values (`userId`, `traceId`) before queuing background work | Capture `HttpContext` inside `Task.Run(...)` or `BackgroundService` |
| Read/write `HttpContext` sequentially in the request flow | Access `HttpContext` concurrently inside `Task.WhenAll(...)` |
| Pass data explicitly into Application/Domain services | Inject `IHttpContextAccessor` into core business logic |

> About `IHttpContextAccessor`: It uses `AsyncLocal<HttpContext>` to expose the current context outside controllers/middleware. It adds small overhead and returns `null` in background jobs, message consumers, and unit tests. Keep its use at the **API/presentation boundary** (e.g., logging enrichers or current-user adapters).

---

## 3. Endpoint Routing

ASP.NET Core uses **Endpoint Routing**, which deliberately splits routing into two separate steps:

```text
Step 1: Route Matching (UseRouting)
   Matches HTTP method + URL path → Endpoint + RouteValues + Metadata
         │
         ▼
   Middleware inspects Endpoint metadata
   (CORS policy, Auth requirements, Rate Limit policy, Output Cache)
         │
         ▼
Step 2: Endpoint Execution (Map* / UseEndpoints)
   Actually invokes the matched Controller action or Minimal API handler
```

Why this separation matters: middleware like `UseAuthorization()` knows **whether the target endpoint allows anonymous access or requires an `"Admin"` policy** *before* the endpoint code ever executes.

### Route Templates & Parameters

```csharp
// Required route parameter
app.MapGet("/users/{id:int}", (int id) => ...);

// Optional parameter
app.MapGet("/reports/{year:int?}", (int? year) => ...);

// Default value
app.MapGet("/catalog/{category=all}", (string category) => ...);

// Catch-all parameter (matches remaining path segments including slashes)
app.MapGet("/files/{*filePath}", (string filePath) => ...);
```

### Common Route Constraints

| Constraint | Example | Matches |
|---|---|---|
| `int` / `long` | `{id:int}` | `42` |
| `guid` | `{id:guid}` | `d3b07384-d113-4ec6-a7dc-e427e7b318d9` |
| `bool` | `{active:bool}` | `true`, `false` |
| `alpha` | `{code:alpha}` | `abc` |
| `min` / `max` / `range` | `{page:int:min(1)}` | `1`, `2`, ... |
| `minlength` / `maxlength` | `{slug:maxlength(64)}` | string up to 64 chars |
| `regex(...)` | `{code:regex(^[A-Z]{{3}}$)}` | `USD`, `EUR` *(escape `{}` by doubling)* |

> Key Distinction: Route constraints are for **disambiguating routes**, **not** full input validation. If a client calls `/orders/abc` when your route is `/orders/{id:int}`, routing fails to match and returns **`404 Not Found`** (not `400 Bad Request`). For user-friendly `400` validation errors, bind the parameter and validate it in your model/validator.

### Route Precedence

When multiple routes could match the same URL, ASP.NET Core scores them:

1. **Literal segments** beat parameters (`/orders/latest` beats `/orders/{id}`)
2. **Constrained parameters** beat unconstrained (`/orders/{id:int}` beats `/orders/{slug}`)
3. **Unconstrained parameters** beat catch-all (`/orders/{id}` beats `/orders/{*rest}`)
4. Explicit **`Order`** (e.g., `[HttpGet(..., Order = -1)]`) breaks ties

If two routes still tie with the exact same score and HTTP method, ASP.NET Core throws **`AmbiguousMatchException`** (HTTP `500`).

### Generating Links from Named Routes

Avoid hardcoding URLs when returning `Location` headers or links — use named routes and `LinkGenerator`:

```csharp
app.MapGet("/orders/{id:guid}", GetOrder)
   .WithName("GetOrderById");

app.MapPost("/orders", (CreateOrderRequest req, LinkGenerator links, HttpContext ctx) =>
{
    var id = Guid.NewGuid();
    var url = links.GetUriByName(ctx, "GetOrderById", new { id });
    return TypedResults.Created(url, new { id });
});
```

### Fallback Routes

If no route matches, ASP.NET Core returns `404 Not Found` (or invokes a fallback endpoint if registered):

```csharp
app.MapFallback(() => TypedResults.Problem(
    title: "Endpoint not found",
    statusCode: StatusCodes.Status404NotFound));
```

---

## 4. Short-Circuiting & Cancellation

### Short-Circuiting a Request

Middleware (or routing) can end a request early without calling `next(context)` — for example, when auth fails, rate limits are hit, or a cached response is returned:

```csharp
// Minimal API short-circuit (skips remaining middleware like auth/CORS for health probes)
app.MapGet("/health/live", () => TypedResults.Ok("ok"))
   .ShortCircuit();
```

### Client Disconnects (`RequestAborted`)

When a client closes the tab or cancels a request, Kestrel signals `HttpContext.RequestAborted` (which is automatically bound to any `CancellationToken` parameter in Controllers and Minimal APIs):

```csharp
app.MapGet("/orders", async (AppDbContext db, CancellationToken ct) =>
{
    var orders = await db.Orders.AsNoTracking().ToListAsync(ct);
    return TypedResults.Ok(orders);
});
```

Passing `ct` through to EF Core, `HttpClient`, and async I/O frees database connections and thread/memory resources immediately instead of finishing work nobody will receive.

---

## 5. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Capturing `HttpContext` inside `Task.Run` or a background job | `ObjectDisposedException` or cross-request data leaks | Extract needed values before leaving the request thread |
| Calling `context.Response.Headers[...]` after `await next()` | Throws `InvalidOperationException` if response already started | Register a `Response.OnStarting(...)` callback |
| Accessing `HttpContext` concurrently in `Task.WhenAll` | Race conditions and corrupted state (`HttpContext` is not thread-safe) | Keep `HttpContext` access sequential |
| Using route constraints for validation error UX | Clients receive `404` instead of descriptive `400` | Use constraints only to disambiguate routes; validate values in DTO/handler |
| Defining two identical route patterns with different parameter names (`/users/{id}` and `/users/{name}`) | Runtime `AmbiguousMatchException` (`500`) | Make paths distinct or add non-overlapping constraints |
| Relying on `IHttpContextAccessor` inside domain/application layers | Breaks outside HTTP (workers, queues, unit tests) | Pass user ID / tenant ID / `CancellationToken` explicitly |
| Putting auth/rate-limiting middleware *before* explicit `UseRouting()` | Middleware cannot read endpoint metadata (`[Authorize]`, `[AllowAnonymous]`) | Keep `UseRouting()` before metadata-aware middleware |

---

## 6. Summary

- The **request lifecycle** flows from Kestrel → `HttpContext` creation → request middleware → routing → endpoint execution → response middleware → response flush & DI scope disposal.
- **`HttpContext`** holds all per-request state (`Request`, `Response`, `User`, `Connection`, `Items`, `TraceIdentifier`, `RequestAborted`, `GetEndpoint()`). It is **not thread-safe** and must **never outlive the request**.
- **Endpoint Routing** splits **matching** (`UseRouting`) from **execution** (`Map*`), allowing middleware like CORS, Authorization, and Rate Limiting to read endpoint metadata before running your handler.
- Use **route constraints** to disambiguate routes, **named routes + `LinkGenerator`** for URLs, and **`CancellationToken` (`RequestAborted`)** throughout async I/O.

---

## References

- [Microsoft Learn — Routing in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing)
- [Microsoft Learn — Use HttpContext in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-context)
- [Microsoft Learn — ASP.NET Core Middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/)
- [Microsoft Learn — Make HTTP requests safely / Cancellation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-context#abort-the-request)
