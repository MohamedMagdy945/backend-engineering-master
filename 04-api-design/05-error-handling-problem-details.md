# Error Handling & Problem Details (RFC 9457)

## 1. Why Error Design Matters

Successful responses get most of the attention, but clients spend a lot of their code handling **failures**. A good error response lets the client answer three questions:

```text
1. What went wrong?            → status code + type
2. Is it my fault or yours?    → 4xx vs 5xx
3. What can I do about it?     → details, field errors, retry hints
```

Bad error handling leads to:

- Clients parsing error **message strings** to decide what to do
- Every endpoint returning a **different error shape**
- **Sensitive details** (stack traces, SQL) leaking to attackers
- Errors hidden behind `200 OK`

---

## 2. Use the Right Status Code First

The status code is the **primary** signal. Clients, proxies, monitoring tools, and retry policies all rely on it.

### Client Errors (4xx) — The Request Must Change

| Status | Meaning | Example |
|---|---|---|
| `400 Bad Request` | Malformed or invalid input | Invalid JSON, wrong types |
| `401 Unauthorized` | Not authenticated | Missing or expired token |
| `403 Forbidden` | Authenticated but not allowed | User accessing another user's order |
| `404 Not Found` | Resource doesn't exist (or is hidden) | `/orders/999` |
| `405 Method Not Allowed` | Method not supported on resource | `DELETE /payments/5` |
| `409 Conflict` | Conflicts with current state | Duplicate email, order already shipped |
| `412 Precondition Failed` | `If-Match` ETag doesn't match | Concurrent update |
| `415 Unsupported Media Type` | Wrong `Content-Type` | Sending XML to a JSON-only API |
| `422 Unprocessable Content` | Valid syntax, invalid semantics | Business rule violated |
| `429 Too Many Requests` | Rate limit exceeded | Too many calls per minute |

### Server Errors (5xx) — The Server Failed

| Status | Meaning | Example |
|---|---|---|
| `500 Internal Server Error` | Unexpected failure | Unhandled exception |
| `502 Bad Gateway` | Upstream returned an invalid response | Downstream service crashed |
| `503 Service Unavailable` | Temporarily unavailable | Maintenance, overload |
| `504 Gateway Timeout` | Upstream didn't respond in time | Slow dependency |

### Retry Semantics

```text
4xx → Don't retry the same request (except 408, 429 after waiting)
5xx → Retrying may succeed (503 / 504 especially), with backoff
```

> Note: Use `404` instead of `403` when revealing that a resource **exists** would itself be a leak (e.g., another tenant's invoice).

---

## 3. The Problem: Inconsistent Error Bodies

Without a standard, every team invents its own format:

```json
{ "error": "Not found" }
```

```json
{ "success": false, "message": "Invalid email", "code": 1043 }
```

```json
{ "errors": ["Name is required"], "statusCode": 400 }
```

Clients need custom parsing for every API — or even every endpoint.

---

## 4. Problem Details (RFC 9457)

**RFC 9457** (which replaced RFC 7807 in 2023) defines a **standard JSON format for HTTP API errors**, served with the media type:

```http
Content-Type: application/problem+json
```

### Standard Members

| Member | Type | Description |
|---|---|---|
| `type` | URI | Identifies the **kind** of problem. Clients branch on this. Defaults to `about:blank`. |
| `title` | string | Short, human-readable summary of the problem type. Same for every occurrence. |
| `status` | number | The HTTP status code (repeated for convenience). |
| `detail` | string | Human-readable explanation **specific to this occurrence**. |
| `instance` | URI | Identifies **this specific occurrence** (e.g., the request path or an error ID). |

All members are optional, but `type`, `title`, and `status` should almost always be present.

### Example

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Only 2 units of product 25 are available, but 5 were requested.",
  "instance": "/v1/orders"
}
```

### `type` vs `title` vs `detail`

```text
type    → machine-readable ID     → "https://api.example.com/problems/insufficient-stock"
title   → general human summary   → "Insufficient stock"
detail  → this occurrence         → "Only 2 units of product 25 are available..."
```

**Clients should branch on `type`, never on `title` or `detail`.** Text may change or be translated; `type` is part of the contract.

Ideally, the `type` URI resolves to documentation describing the problem and how to fix it.

---

## 5. Extension Members

You can add your own fields for extra, machine-readable context.

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Only 2 units of product 25 are available, but 5 were requested.",
  "instance": "/v1/orders",
  "productId": 25,
  "available": 2,
  "requested": 5,
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

### Validation Errors

A common extension is an `errors` object grouping messages by field:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/validation-error",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "instance": "/v1/users",
  "errors": {
    "email": ["Email is required."],
    "password": [
      "Password must be at least 8 characters.",
      "Password must contain a number."
    ]
  },
  "traceId": "00-9a1c..."
}
```

RFC 9457 also shows an array style that points at the exact location using JSON Pointer:

```json
"errors": [
  { "detail": "must be a positive integer", "pointer": "#/items/0/quantity" },
  { "detail": "must be a valid email",      "pointer": "#/email" }
]
```

Pick one style and use it everywhere.

### Multiple Problems

If a request has several **different** problem types, return the most relevant or severe one. Use the `errors` extension for multiple issues of the **same** type (like validation).

---

## 6. Designing Your Problem Types

Define a **catalog** of problem types, like you define endpoints.

| `type` | Status | When |
|---|---|---|
| `/problems/validation-error` | 400 | Input fails validation |
| `/problems/unauthenticated` | 401 | Missing / invalid token |
| `/problems/forbidden` | 403 | Lacks permission |
| `/problems/not-found` | 404 | Resource doesn't exist |
| `/problems/email-already-registered` | 409 | Duplicate email on sign-up |
| `/problems/order-not-cancellable` | 409 | Order already shipped |
| `/problems/insufficient-stock` | 409 | Not enough units |
| `/problems/rate-limited` | 429 | Quota exceeded |
| `/problems/internal-error` | 500 | Unexpected failure |

**Guidelines**

- One `type` per **distinct client reaction** (retry, fix input, show message, re-login)
- Don't create a type per exception class; create one per **meaningful situation**
- Keep `type` URIs stable — they are part of your public contract
- Use `about:blank` (with just `title` = the status phrase) when there's nothing more specific to say

---

## 7. Security: What Not to Expose

```json
❌ {
  "title": "Internal Server Error",
  "status": 500,
  "detail": "SqlException: Invalid column name 'IsDeletd' at Orders.Repository.GetById(Int32 id) in C:\\src\\Orders\\Repository.cs:line 42"
}
```

This leaks database schema, file paths, and code structure.

```json
✅ {
  "type": "https://api.example.com/problems/internal-error",
  "title": "An unexpected error occurred.",
  "status": 500,
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

**Rules**

- **Never** return stack traces, SQL, or exception messages in production
- Return a **trace ID** so support can find the full details in the logs
- Log the full exception **server-side**
- Avoid user enumeration: `"Invalid email or password"` instead of `"Email not found"`

---

## 8. Expected vs. Unexpected Errors

```text
Expected errors (part of the business)        Unexpected errors (bugs / infrastructure)
─────────────────────────────────────         ─────────────────────────────────────────
Validation failed                              NullReferenceException
Order not found                                Database is down
Email already registered                       Timeout calling another service
Insufficient stock

→ 4xx with a specific problem type             → 500 / 503 with a generic problem
→ Logged at Information / Warning              → Logged at Error with full stack trace
→ Detail is safe to show                       → Detail is hidden
```

### Handling Expected Errors

Two common approaches:

**A) Exceptions mapped centrally**

```csharp
public class InsufficientStockException(int productId, int available, int requested)
    : Exception($"Only {available} units of product {productId} are available.")
{
    public int ProductId { get; } = productId;
    public int Available { get; } = available;
    public int Requested { get; } = requested;
}
```

**B) Result objects (no exceptions for control flow)**

```csharp
public record Error(string Type, string Title, int Status, string Detail);

public class Result<T>
{
    public T? Value { get; }
    public Error? Error { get; }
    public bool IsSuccess => Error is null;
    // factory methods omitted
}
```

Both are valid. Exceptions are simpler; result objects make failure paths explicit and avoid the cost of throwing.

---

## 9. Problem Details in ASP.NET Core

### Built-in Support

```csharp
// Program.cs
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = ctx =>
    {
        ctx.ProblemDetails.Instance =
            $"{ctx.HttpContext.Request.Method} {ctx.HttpContext.Request.Path}";

        ctx.ProblemDetails.Extensions["traceId"] =
            Activity.Current?.Id ?? ctx.HttpContext.TraceIdentifier;
    };
});

builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

var app = builder.Build();

app.UseExceptionHandler();   // unhandled exceptions → problem details
app.UseStatusCodePages();    // empty 4xx/5xx responses → problem details
```

With `[ApiController]`, model validation failures already return `ValidationProblemDetails` (`400`, `errors` grouped by field).

### Global Exception Handler (`IExceptionHandler`)

```csharp
public sealed class GlobalExceptionHandler(
    IProblemDetailsService problemDetails,
    ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context, Exception exception, CancellationToken ct)
    {
        var problem = exception switch
        {
            InsufficientStockException e => new ProblemDetails
            {
                Type   = "https://api.example.com/problems/insufficient-stock",
                Title  = "Insufficient stock",
                Status = StatusCodes.Status409Conflict,
                Detail = e.Message,
                Extensions =
                {
                    ["productId"] = e.ProductId,
                    ["available"] = e.Available,
                    ["requested"] = e.Requested
                }
            },

            NotFoundException e => new ProblemDetails
            {
                Type   = "https://api.example.com/problems/not-found",
                Title  = "Resource not found",
                Status = StatusCodes.Status404NotFound,
                Detail = e.Message
            },

            _ => new ProblemDetails
            {
                Type   = "https://api.example.com/problems/internal-error",
                Title  = "An unexpected error occurred.",
                Status = StatusCodes.Status500InternalServerError
            }
        };

        if (problem.Status >= 500)
            logger.LogError(exception, "Unhandled exception");
        else
            logger.LogWarning("Handled business error: {Type}", problem.Type);

        context.Response.StatusCode = problem.Status!.Value;

        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = context,
            ProblemDetails = problem,
            Exception = exception
        });
    }
}
```

### Returning Problems From Controllers

```csharp
[HttpPost("{id:int}/cancellation")]
public async Task<IActionResult> Cancel(int id)
{
    var order = await _orders.GetAsync(id);
    if (order is null)
        return NotFound();   // → problem details via AddProblemDetails

    if (order.Status == OrderStatus.Shipped)
        return Problem(
            type:   "https://api.example.com/problems/order-not-cancellable",
            title:  "Order cannot be cancelled",
            statusCode: StatusCodes.Status409Conflict,
            detail: $"Order {id} has already been shipped.");

    await _orders.CancelAsync(id);
    return NoContent();
}
```

---

## 10. Errors and Retries

Help clients decide **whether and when** to retry.

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json
Retry-After: 30

{
  "type": "https://api.example.com/problems/rate-limited",
  "title": "Too many requests",
  "status": 429,
  "detail": "Limit of 100 requests per minute exceeded."
}
```

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/problem+json
Retry-After: 120

{
  "type": "about:blank",
  "title": "Service Unavailable",
  "status": 503
}
```

| Response | Client Action |
|---|---|
| `400`, `404`, `409`, `422` | Don't retry; fix the request or show the error |
| `401` | Refresh the token, then retry once |
| `429` | Wait for `Retry-After`, then retry |
| `500` | Maybe retry with backoff (only if the operation is idempotent) |
| `502`, `503`, `504` | Retry with exponential backoff + jitter |

---

## 11. Client-Side Handling Example

```typescript
const res = await fetch("/v1/orders", { method: "POST", body, headers });

if (!res.ok) {
  const problem = await res.json();   // application/problem+json

  switch (problem.type) {
    case "https://api.example.com/problems/validation-error":
      showFieldErrors(problem.errors);
      break;
    case "https://api.example.com/problems/insufficient-stock":
      showMessage(`Only ${problem.available} left in stock.`);
      break;
    default:
      showMessage(`Something went wrong. Reference: ${problem.traceId}`);
  }
}
```

The client branches on `type` and uses extension members — no string parsing.

---

## 12. Error Handling Checklist

| ✔ | Rule |
|---|---|
| ☐ | Correct status codes; errors are never returned as `200 OK` |
| ☐ | All errors use `application/problem+json` |
| ☐ | Every error has `type`, `title`, and `status` |
| ☐ | Clients branch on `type`, which is documented and stable |
| ☐ | Validation errors list every failing field |
| ☐ | No stack traces, SQL, or internal messages in production |
| ☐ | A `traceId` connects every error response to server logs |
| ☐ | Unhandled exceptions are caught centrally |
| ☐ | `Retry-After` is sent with `429` and `503` |
| ☐ | Expected errors logged as warnings; unexpected errors as errors |

---

## 13. Summary

- The **status code** is the first and most important error signal: **4xx = client must change the request, 5xx = server failed**.
- **RFC 9457 Problem Details** standardizes error bodies with `type`, `title`, `status`, `detail`, and `instance`, using `application/problem+json`.
- **`type`** is the machine-readable identifier clients branch on; `title` and `detail` are for humans.
- Add **extension members** for context such as field-level validation `errors`, domain data, and a `traceId`.
- Build a **catalog of problem types** based on what the client should do next.
- **Never leak internals**; log details server-side and return a trace ID.
- In ASP.NET Core, use **`AddProblemDetails`, `IExceptionHandler`, and `Problem()`** to produce consistent errors everywhere.
