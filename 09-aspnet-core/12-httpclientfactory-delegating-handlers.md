# Outgoing HTTP with `IHttpClientFactory` & Delegating Handlers

## 1. Why You Should Never Do `new HttpClient()` Per Request

Creating and disposing `HttpClient` on every request is one of the most common .NET production bugs:

| Approach | Problem |
|---|---|
| `using var client = new HttpClient();` per request | **Socket exhaustion** — disposed sockets linger in `TIME_WAIT`, eventually crashing outbound calls under load |
| Plain `static readonly HttpClient` (default handler) | Reuses sockets forever, which historically caused **stale DNS** when upstream IPs changed |
| **`IHttpClientFactory`** *(recommended)* | Pools underlying `HttpMessageHandler` instances and rotates them periodically (default **2 minutes**) so DNS stays fresh with no socket exhaustion |

```text
Your Service
    │
    ▼
Typed HttpClient (transient wrapper — cheap to create/dispose)
    │
    ▼
DelegatingHandler 1  (e.g., Correlation ID)
    │
    ▼
DelegatingHandler 2  (e.g., Resilience: Timeout / Retry / Circuit Breaker)
    │
    ▼
Pooled SocketsHttpHandler  (reused connections, rotated every 2 min)
    │
    ▼
External API
```

> Alternative for non-DI/standalone code: A single `static HttpClient` configured with `new SocketsHttpHandler { PooledConnectionLifetime = TimeSpan.FromMinutes(2) }` also avoids both socket exhaustion and stale DNS.

---

## 2. Three Ways to Use `IHttpClientFactory`

| Pattern | When to Use |
|---|---|
| **Basic** (`factory.CreateClient()`) | Ad-hoc / quick one-off calls |
| **Named** (`factory.CreateClient("Payments")`) | Multiple endpoints sharing configuration without a dedicated wrapper class |
| **Typed** (`AddHttpClient<IPaymentsClient, PaymentsClient>()`) | **Recommended** — strongly typed, encapsulated, easy to mock and unit test |

### Typed Client Example (Recommended)

```csharp
public interface IPaymentsClient
{
    Task<PaymentResponse?> GetPaymentAsync(Guid paymentId, CancellationToken ct);
}

public sealed class PaymentsClient(HttpClient httpClient) : IPaymentsClient
{
    public async Task<PaymentResponse?> GetPaymentAsync(Guid paymentId, CancellationToken ct)
    {
        using var response = await httpClient.GetAsync($"api/payments/{paymentId}", ct);

        if (response.StatusCode == HttpStatusCode.NotFound)
            return null;

        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<PaymentResponse>(cancellationToken: ct);
    }
}
```

Register in `Program.cs`:

```csharp
builder.Services.AddHttpClient<IPaymentsClient, PaymentsClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Payments:BaseUrl"]!);
    client.Timeout = TimeSpan.FromSeconds(15);
    client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
})
.SetHandlerLifetime(TimeSpan.FromMinutes(5));
```

> Watch out for **trailing slashes** in `BaseAddress`: always end `BaseAddress` with `/` (e.g., `https://api.example.com/v1/`) and pass relative paths **without** a leading `/` (`"orders/10"`), otherwise `HttpClient` discards the `/v1/` segment!

### Critical Lifetime Trap: Captive Dependency

Typed clients are registered as **Transient**.

- **Never** inject a typed `HttpClient` wrapper directly into a **Singleton** service (or a long-running `BackgroundService` constructor).
- Holding onto one typed client instance forever keeps its handler pinned and **defeats DNS rotation**.
- Instead, inject `IHttpClientFactory` (or create a scope / use `SocketsHttpHandler.PooledConnectionLifetime` directly) inside singletons.

---

## 3. Delegating Handlers (Outgoing HTTP Middleware)

A **`DelegatingHandler`** is the outgoing equivalent of ASP.NET Core middleware: it intercepts every HTTP request sent by that client before it hits the network and every response coming back.

Common uses:
- Attaching **auth headers / OAuth tokens**
- Propagating **correlation IDs** (`X-Correlation-Id`)
- **Logging & metrics** (avoid logging sensitive headers or PII bodies!)
- **Header enrichment** (API version, user agent)

### Example: Correlation ID Handler

```csharp
public sealed class CorrelationIdHandler(IHttpContextAccessor httpContextAccessor)
    : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        var traceId = httpContextAccessor.HttpContext?.TraceIdentifier;
        if (!string.IsNullOrEmpty(traceId))
        {
            request.Headers.TryAddWithoutValidation("X-Correlation-Id", traceId);
        }

        return base.SendAsync(request, cancellationToken);
    }
}
```

Registering handlers in order (handlers are **Transient**):

```csharp
builder.Services.AddTransient<CorrelationIdHandler>();
builder.Services.AddTransient<BearerTokenHandler>();

builder.Services.AddHttpClient<IPaymentsClient, PaymentsClient>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
})
.AddHttpMessageHandler<CorrelationIdHandler>()   // runs first (outer)
.AddHttpMessageHandler<BearerTokenHandler>();    // runs second (inner)
```

> Important Note: `DelegatingHandler` instances run in a pooled handler scope separate from the incoming request's DI scope. Avoid injecting **scoped** services like `DbContext` into a `DelegatingHandler`.

---

## 4. Resilience with `Microsoft.Extensions.Http.Resilience`

In modern .NET (.NET 8+), Microsoft provides a built-in Polly v8–based resilience pipeline for `HttpClient`:

```bash
dotnet add package Microsoft.Extensions.Http.Resilience
```

```csharp
builder.Services.AddHttpClient<IPaymentsClient, PaymentsClient>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
})
.AddStandardResilienceHandler();
```

`AddStandardResilienceHandler()` adds a production-ready pipeline automatically:
1. **Rate limiter** (caps concurrent outbound calls)
2. **Total request timeout** (overall deadline across retries)
3. **Retry with exponential backoff + jitter** (transient errors / `5xx` / `408` / `429`)
4. **Circuit breaker** (stops hammering a failing dependency)
5. **Attempt timeout** (per individual HTTP try)

> Idempotency Warning: Only retry **safe / idempotent** requests (`GET`, `PUT`, `DELETE`, or `POST` with an `Idempotency-Key`). Blindly retrying non-idempotent `POST /payments` can charge customers twice!

---

## 5. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| `using var client = new HttpClient()` inside a loop/request | Socket exhaustion (`SocketException`) under load | Use `IHttpClientFactory` (or `SocketsHttpHandler` with `PooledConnectionLifetime`) |
| Injecting a typed `HttpClient` into a Singleton service | Pins the handler forever; stale DNS issues | Inject `IHttpClientFactory` inside singletons |
| Using a leading `/` with a versioned `BaseAddress` (`GetAsync("/orders")`) | Drops the `/v1/` prefix and calls `https://host/orders` | End `BaseAddress` with `/` and use relative path `"orders"` |
| Injecting scoped services (`DbContext`) into `DelegatingHandler` | Handler pooling breaks scope isolation / stale context | Keep handlers stateless or resolve scopes explicitly when needed |
| Retrying non-idempotent `POST` requests blindly | Duplicate orders / double charges | Disable retries for non-idempotent writes or send an `Idempotency-Key` |
| Setting no timeout (or only default `100s`) | Slow upstream hangs threads & ties up resources | Configure strict attempt & total timeouts via resilience handler |
| Buffering huge responses with `GetStringAsync` / `ReadAsStringAsync` | High memory pressure | Use `HttpCompletionOption.ResponseHeadersRead` and stream the response |

---

## 6. Summary

- Use **`IHttpClientFactory`** with **Typed Clients** to prevent **socket exhaustion** and keep **DNS fresh** via pooled handler rotation.
- Never capture a typed client inside a **Singleton** — inject `IHttpClientFactory` instead.
- Use **`DelegatingHandler`** pipelines for cross-cutting outgoing concerns (correlation IDs, auth tokens, headers).
- Attach **`AddStandardResilienceHandler()`** for timeouts, retries with jitter, and circuit breakers — and be careful with retries on non-idempotent writes.

---

## References

- [Microsoft Learn — Use IHttpClientFactory to implement resilient HTTP requests](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory)
- [Microsoft Learn — Make HTTP requests with HttpClientFactory in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-requests)
- [Microsoft Learn — Build resilient HTTP apps (Microsoft.Extensions.Http.Resilience)](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)
