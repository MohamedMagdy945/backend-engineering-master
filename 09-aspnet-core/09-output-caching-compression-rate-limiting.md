# Output Caching, Response Compression & Rate Limiting

## 1. Protecting Throughput & Latency in the Pipeline

ASP.NET Core ships three built-in middleware components that reduce backend load, cut bandwidth, and protect endpoints from abuse:

| Middleware | Purpose | Key Benefit |
|---|---|---|
| **Output Caching** (`UseOutputCache`) | Stores generated HTTP responses on the **server** | Skips DB queries & handler execution for repeated requests |
| **Response Compression** (`UseResponseCompression`) | Compresses response bodies (Brotli / Gzip) | Reduces network payload size & latency on slow links |
| **Rate Limiting** (`UseRateLimiter`) | Throttles requests per client/IP/user/endpoint | Protects APIs from spikes, scrapers, and DoS |

```text
Incoming Request
       │
       ▼
  UseForwardedHeaders()      ← real client IP for rate limiting!
       │
       ▼
  UseRateLimiter()           ← reject abusive traffic early (429)
       │
       ▼
  UseResponseCompression()   ← compress responses leaving the app
       │
       ▼
  UseOutputCache()           ← return cached response before hitting handler
       │
       ▼
  Endpoint Handler
```

---

## 2. Output Caching (`AddOutputCache` / `UseOutputCache`)

Unlike older **Response Caching** middleware (which relies heavily on client-sent `Cache-Control` headers), **Output Caching** (.NET 7+) is **server-controlled**:

- Stores responses in memory by default — or in **Redis** (`AddStackExchangeRedisOutputCache`) for multi-instance apps.
- Includes built-in **request coalescing (locking)** so 500 concurrent requests for an expired key trigger **only 1** backend computation instead of a cache stampede.
- Supports **tag-based invalidation**.

### Default Safety Rules

By default, ASP.NET Core **will NOT cache**:
- Non-`GET` / non-`HEAD` requests
- Requests containing an `Authorization` header (unless explicitly opted in with a custom policy!)
- Responses containing `Set-Cookie`
- Non-`200 OK` responses

### Configuring Policies & Tag Invalidation

```csharp
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(policy => policy.NoCache()); // opt-in per endpoint

    options.AddPolicy("ProductsList", policy => policy
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "category", "sort")
        .Tag("products"));
});

var app = builder.Build();
app.UseOutputCache();

app.MapGet("/api/products", ListProducts)
   .CacheOutput("ProductsList");

// Invalidate all tagged responses after a write
app.MapPost("/api/products", async (
    CreateProductRequest req,
    IProductService service,
    IOutputCacheStore cache,
    CancellationToken ct) =>
{
    var created = await service.CreateAsync(req, ct);
    await cache.EvictByTagAsync("products", ct);
    return TypedResults.Created($"/api/products/{created.Id}", created);
});
```

> Security Warning: Never cache authenticated/personalized endpoints unless your policy explicitly calls `.SetVaryByHeader(...)` or `.SetVaryByValue(...)` with the user/tenant identifier. Otherwise User A's private data could be served to User B!

---

## 3. Response Compression (`AddResponseCompression`)

Compresses HTTP response bodies using **Brotli (`br`)** (better ratio, preferred by modern browsers) or **Gzip (`gzip`)** when the client sends `Accept-Encoding: br, gzip`.

```csharp
using System.IO.Compression;
using Microsoft.AspNetCore.ResponseCompression;

builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true; // see BREACH/CRIME warning below
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();
});

builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Fastest; // Optimal balances ratio vs CPU
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Fastest;
});

var app = builder.Build();
app.UseResponseCompression(); // Place before middleware that writes response bodies
```

### Important Caveats

- **BREACH / CRIME attack risk:** Enabling compression on HTTPS (`EnableForHttps = true`) can leak secrets (like CSRF tokens) if a single response contains **both** attacker-controlled input (reflected query/body) and secret values. Avoid compressing sensitive dynamic pages/responses containing secrets.
- **CPU vs bandwidth tradeoff:** Use `CompressionLevel.Fastest` for dynamic APIs; `SmallestSize` wastes CPU on every request.
- **Already-compressed content:** Don't re-compress images (`.jpg`, `.png`), video, or `.zip` files — default MIME lists skip binary formats automatically.
- **Reverse proxy alternative:** In production behind Nginx, Cloudflare, or an API Gateway, offloading compression to the **edge/proxy** often saves app server CPU.

---

## 4. Rate Limiting (`AddRateLimiter` / `UseRateLimiter`)

Built into ASP.NET Core since .NET 7 (`System.Threading.RateLimiting`), rate limiting caps how many requests a client can make in a window or concurrently.

### Built-In Algorithms

| Algorithm | How It Works | Best For |
|---|---|---|
| **Fixed Window** | Resets a fixed quota every N seconds (e.g., 100 req/min) | Simple quotas; allows bursts across window boundaries |
| **Sliding Window** | Splits the window into segments for smoother resets | Smoother limits without boundary bursts |
| **Token Bucket** | Refills tokens steadily; allows short bursts up to capacity | Public APIs with bursty legitimate traffic |
| **Concurrency** | Limits **simultaneous in-flight** requests (not req/sec) | Expensive endpoints (PDF generation, heavy reports) |

### Partitioned Per-IP / Per-User Example

```csharp
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.OnRejected = async (context, cancellationToken) =>
    {
        if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
        {
            context.HttpContext.Response.Headers.RetryAfter =
                ((int)Math.Ceiling(retryAfter.TotalSeconds)).ToString();
        }

        await Results.Problem(
            title: "Too many requests",
            detail: "Rate limit exceeded. Please try again later.",
            statusCode: StatusCodes.Status429TooManyRequests)
            .ExecuteAsync(context.HttpContext);
    };

    // Named policy partitioned by authenticated user or client IP
    options.AddPolicy("api", httpContext =>
    {
        var key = httpContext.User.Identity?.IsAuthenticated == true
            ? $"user:{httpContext.User.FindFirst("sub")?.Value}"
            : $"ip:{httpContext.Connection.RemoteIpAddress}";

        return RateLimitPartition.GetTokenBucketLimiter(key, _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 60,
            TokensPerPeriod = 30,
            ReplenishmentPeriod = TimeSpan.FromMinutes(1),
            QueueLimit = 0
        });
    });

    // Global limiter (optional)
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
        RateLimitPartition.GetFixedWindowLimiter(
            httpContext.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 300,
                Window = TimeSpan.FromMinutes(1)
            }));
});

var app = builder.Build();
app.UseForwardedHeaders(); // Must run first so RemoteIpAddress is the real client!
app.UseRateLimiter();

app.MapGet("/api/orders", ListOrders).RequireRateLimiting("api");
app.MapGet("/health/live", () => Results.Ok()).DisableRateLimiting();
```

### Multi-Instance Caveat

ASP.NET Core's built-in `UseRateLimiter()` stores counters **in memory per process**.

- With 4 API replicas behind a load balancer, a limit of `100 req/min` effectively becomes up to `400 req/min` across the cluster.
- For strict **distributed** rate limiting across replicas, enforce limits at an **API gateway / reverse proxy** (Cloudflare, Envoy, Kong, YARP) or use a **Redis-backed** limiter.

---

## 5. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Using `RemoteIpAddress` for rate limiting without `UseForwardedHeaders()` | Every user shares the proxy's IP bucket; one user blocks everyone | Place `UseForwardedHeaders()` before `UseRateLimiter()` |
| Forgetting to disable rate limiting on `/health/live` | Orchestrator probes get `429` and falsely restart healthy pods | Call `.DisableRateLimiting()` on health endpoints |
| Caching authenticated responses without user/tenant in the cache key | Severe cross-user data leak | Keep default no-cache for `Authorization` headers or vary explicitly by user/tenant |
| Calling `UseOutputCache()` before `UseCors()` | Cached responses can bypass CORS headers | Place `UseCors()` before `UseOutputCache()` |
| Expecting in-memory `UseRateLimiter()` to enforce a global cluster quota | Limit multiplies by replica count | Enforce global quotas at the gateway or with Redis |
| Using `CompressionLevel.SmallestSize` on high-traffic APIs | High CPU usage for tiny extra savings | Use `CompressionLevel.Fastest` (or offload to proxy/CDN) |
| Returning `429` without `Retry-After` or `ProblemDetails` | Clients retry aggressively and break backoff logic | Set `Retry-After` header and return `429 ProblemDetails` in `OnRejected` |

---

## 6. Summary

- **Output Caching** (`UseOutputCache`) provides server-controlled caching with **stampede protection** and **tag invalidation** — keep it opt-in and never leak personalized responses.
- **Response Compression** (`UseResponseCompression`) cuts payload size via Brotli/Gzip — watch CPU cost and HTTPS **BREACH/CRIME** risks.
- **Rate Limiting** (`UseRateLimiter`) supports Fixed Window, Sliding Window, Token Bucket, and Concurrency limiters partitioned per client/user — always pair with `UseForwardedHeaders()`, return `429` + `Retry-After`, and disable on health checks.

---

## References

- [Microsoft Learn — Output caching middleware in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output)
- [Microsoft Learn — Response compression in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/performance/response-compression)
- [Microsoft Learn — Rate limiting middleware in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit)
