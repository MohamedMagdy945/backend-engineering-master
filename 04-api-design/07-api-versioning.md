# API Versioning

## 1. Why Version an API?

Once an API is published, clients depend on its contract: URLs, fields, types, status codes, and behavior. You don't control when (or whether) those clients update — mobile apps stay installed for years, and partner integrations change slowly.

Eventually you need to make a change that **would break existing clients**. Versioning lets you introduce that change **without breaking them**:

```text
v1 clients ──► /v1/orders  ──► old contract (still works)
v2 clients ──► /v2/orders  ──► new contract
```

> Note: Versioning is a **last resort**, not a habit. The best strategy is to evolve the API **without breaking changes** (see *API Evolution & Backward Compatibility*) and create a new version only when a breaking change is truly unavoidable.

---

## 2. Breaking vs. Non-Breaking Changes

### Non-Breaking (Safe) Changes

Existing clients keep working without changes.

| Change | Example |
|---|---|
| Add a new endpoint | `GET /v1/invoices` |
| Add an **optional** request field | `"notes"` on create order |
| Add a response field | `"estimatedDelivery"` on order |
| Add a new optional query parameter | `?includeArchived=true` |
| Relax validation | Max name length 50 → 100 |
| Add a new HTTP method to a resource | `PATCH /v1/users/{id}` |

### Breaking Changes

Existing clients may fail or behave incorrectly.

| Change | Example |
|---|---|
| Remove or rename a field | `name` → `fullName` |
| Change a field's type | `"price": 99.5` → `"price": "99.50"` |
| Change a field's meaning or unit | `amount` in dollars → cents |
| Add a **required** request field | `"currency"` becomes mandatory |
| Remove or rename an endpoint | `/v1/users` → `/v1/accounts` |
| Change URL structure | `/orders/{id}` → `/customers/{cid}/orders/{id}` |
| Tighten validation | Max name length 100 → 50 |
| Change status codes | `200` → `201`, `404` → `204` |
| Add a new enum value clients don't handle | `status: "on_hold"` (*often* breaking) |
| Change default behavior | Default sort, default page size |
| Change authentication | API key → OAuth only |

> Note: Even "safe" changes can break poorly written clients — e.g., strict deserializers that reject unknown fields. Document that clients must **ignore unknown fields** (the *tolerant reader* principle).

---

## 3. Versioning Strategies

There are four common places to put the version.

### 3.1 URL Path Versioning

```http
GET /v1/orders/101
GET /v2/orders/101
```

**Pros**

- Very **visible and explicit**
- Easy to test in a browser, `curl`, or logs
- Simple routing and caching (different URLs)
- Easy to route versions to different deployments at the gateway

**Cons**

- The URL should identify a resource; `v1/orders/101` and `v2/orders/101` are the **same order**
- Clients must change all URLs to upgrade
- Tends to version the **whole API** at once

**Used by:** Stripe (`/v1`), Twitter/X, Google APIs, most public APIs.

---

### 3.2 Query Parameter Versioning

```http
GET /orders/101?api-version=2.0
```

**Pros**

- Clean base URL
- Easy to add and test
- Easy to default when missing

**Cons**

- Easy to forget
- Mixes versioning with filtering parameters
- Some caches treat query strings inconsistently

**Used by:** Microsoft Azure APIs (`?api-version=2024-01-01`).

---

### 3.3 Header Versioning

Custom header:

```http
GET /orders/101
Api-Version: 2
```

Date-based header (Stripe style):

```http
GET /v1/charges/ch_123
Stripe-Version: 2024-06-20
```

**Pros**

- URLs stay clean and stable
- Versioning is separated from resource identity

**Cons**

- Less visible; can't test by pasting a URL in a browser
- Caches must include the header in the cache key (`Vary: Api-Version`)
- Easy to forget in client code

---

### 3.4 Media Type Versioning (Content Negotiation)

```http
GET /orders/101
Accept: application/vnd.example.order.v2+json
```

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.example.order.v2+json
Vary: Accept
```

**Pros**

- The most "RESTful": the resource stays the same, its **representation** is versioned
- Can version individual resources independently

**Cons**

- Most complex for clients and tooling
- Hard to test manually
- Rarely used in practice

**Used by:** GitHub (`application/vnd.github+json`).

---

### 3.5 Comparison

| Aspect | URL Path | Query | Header | Media Type |
|---|---|---|---|---|
| Visibility | ✅ High | ✅ High | ⚠️ Low | ⚠️ Low |
| Easy to test in browser | ✅ | ✅ | ❌ | ❌ |
| Clean resource URLs | ❌ | ⚠️ | ✅ | ✅ |
| Caching simplicity | ✅ | ⚠️ | ⚠️ Needs `Vary` | ⚠️ Needs `Vary` |
| Client simplicity | ✅ | ✅ | ⚠️ | ❌ |
| REST purity | ❌ | ❌ | ⚠️ | ✅ |
| Popularity | Very high | Medium | Medium | Low |

**Practical recommendation:** use **URL path versioning** (`/v1`) for most public and internal APIs. It's the easiest for everyone to understand, debug, and route. Choose header or date-based versioning if you need very frequent, fine-grained changes.

---

## 4. Version Numbering Schemes

### Major Versions Only

```http
/v1  →  /v2  →  /v3
```

Only **breaking** changes get a new version. Non-breaking changes are added to the current version without changing its number.

> Note: Don't expose minor/patch versions (`/v1.2.3`) in public URLs. Clients only care about compatibility, which is exactly what the major version expresses.

### Date-Based Versions

```http
Api-Version: 2026-12-14
```

Each breaking change gets a dated version. A client is **pinned** to the version it first integrated with and upgrades explicitly.

```text
2025-03-01   initial
2025-09-15   "amount" changed from dollars to cents
2026-06-01   "customer" expanded by default removed
```

**Used by:** Stripe, Azure. Works well for APIs that change often in small ways.

---

## 5. Deciding What a Version Covers

### Whole-API Versioning

```http
/v1/users, /v1/orders, /v1/products
/v2/users, /v2/orders, /v2/products
```

Simple mental model, but a breaking change in one resource forces a new version of everything.

### Per-Resource Versioning

```http
/v1/users
/v2/orders     ← only orders changed
/v1/products
```

More flexible, but clients must track a version per resource. Usually managed with header or media type versioning.

Most teams choose **whole-API major versions** and avoid breaking changes as much as possible, so new versions are rare.

---

## 6. Implementing Multiple Versions

### Keep Versions Thin

Don't duplicate the whole application per version. Share the domain and application logic; version only the **API layer** (routes, DTOs, mapping).

```text
┌─────────────────┐   ┌─────────────────┐
│ V1 Controllers  │   │ V2 Controllers  │
│ V1 DTOs         │   │ V2 DTOs         │
└────────┬────────┘   └────────┬────────┘
         └──────────┬──────────┘
                    ▼
        ┌───────────────────────┐
        │  Application Services │   ← shared
        │  Domain Model         │   ← shared
        │  Database             │   ← shared
        └───────────────────────┘
```

### Transform at the Edge (Stripe Style)

Keep **one** internal implementation (the latest version) and convert responses back to older versions with small transformation steps:

```text
Internal response (latest)
   → transform 2026-06-01 → 2025-09-15
   → transform 2025-09-15 → 2025-03-01
   → response for a client pinned to 2025-03-01
```

This keeps old versions working without maintaining multiple copies of business logic.

---

## 7. Versioning in ASP.NET Core

Using the `Asp.Versioning.Mvc` package:

```csharp
// Program.cs
builder.Services.AddControllers();

builder.Services
    .AddApiVersioning(options =>
    {
        options.DefaultApiVersion = new ApiVersion(1, 0);
        options.AssumeDefaultVersionWhenUnspecified = true;
        options.ReportApiVersions = true;   // adds api-supported-versions header

        options.ApiVersionReader = ApiVersionReader.Combine(
            new UrlSegmentApiVersionReader(),
            new HeaderApiVersionReader("Api-Version"));
    })
    .AddMvc()
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'V";          // v1, v2 (for Swagger/OpenAPI)
        options.SubstituteApiVersionInUrl = true;
    });
```

### Separate Controllers per Version

```csharp
namespace Api.V1.Controllers;

public record OrderResponseV1(int Id, decimal Total, string Status);

[ApiController]
[ApiVersion("1.0", Deprecated = true)]
[Route("v{version:apiVersion}/orders")]
public class OrdersController(IOrderService orders) : ControllerBase
{
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderResponseV1>> Get(int id)
    {
        var o = await orders.GetAsync(id);
        return o is null ? NotFound() : Ok(new OrderResponseV1(o.Id, o.Total, o.Status.ToString()));
    }
}
```

```csharp
namespace Api.V2.Controllers;

public record Money(string Amount, string Currency);
public record OrderResponseV2(int Id, Money Total, string Status, DateTimeOffset CreatedAt);

[ApiController]
[ApiVersion("2.0")]
[Route("v{version:apiVersion}/orders")]
public class OrdersController(IOrderService orders) : ControllerBase
{
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderResponseV2>> Get(int id)
    {
        var o = await orders.GetAsync(id);
        return o is null
            ? NotFound()
            : Ok(new OrderResponseV2(
                o.Id,
                new Money(o.Total.ToString("F2"), o.Currency),
                o.Status.ToString().ToLowerInvariant(),
                o.CreatedAt));
    }
}
```

Both controllers share `IOrderService`; only the contract differs.

**Response headers**

```http
HTTP/1.1 200 OK
api-supported-versions: 2.0
api-deprecated-versions: 1.0
```

### Minimal APIs

```csharp
var versionSet = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .ReportApiVersions()
    .Build();

var orders = app.MapGroup("v{version:apiVersion}/orders")
    .WithApiVersionSet(versionSet);

orders.MapGet("{id:int}", GetOrderV1).MapToApiVersion(1, 0);
orders.MapGet("{id:int}", GetOrderV2).MapToApiVersion(2, 0);
```

---

## 8. Deprecation and Sunset

Old versions can't live forever. Retire them **predictably**.

### Lifecycle

```text
Active ──► Deprecated ──► Sunset (removed)
           │                │
           │ still works,   │ returns 410 Gone
           │ warns clients  │ or 404
```

### Communicate in Responses

Standard headers:

```http
HTTP/1.1 200 OK
Deprecation: @1767225600
Sunset: Wed, 30 Jun 2027 23:59:59 GMT
Link: <https://api.example.com/docs/migrations/v1-to-v2>; rel="deprecation"
```

| Header | Standard | Meaning |
|---|---|---|
| `Deprecation` | RFC 9745 | When the endpoint was / will be deprecated (Unix timestamp) |
| `Sunset` | RFC 8594 | When the endpoint will stop working |
| `Link; rel="deprecation"` | RFC 9745 | Where to read about it |

After the sunset date:

```http
HTTP/1.1 410 Gone
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/version-retired",
  "title": "API version retired",
  "status": 410,
  "detail": "v1 was retired on 2027-06-30. Please migrate to v2.",
  "migrationGuide": "https://api.example.com/docs/migrations/v1-to-v2"
}
```

### Deprecation Policy Checklist

- Announce deprecation **well in advance** (e.g., 6–12 months for public APIs)
- Publish a **migration guide** with before/after examples
- **Monitor usage** per version and per client; contact heavy users directly
- Send reminders (email, dashboard, changelog)
- Consider **brownouts** — short planned outages of the old version — to surface forgotten clients before final removal

---

## 9. Internal vs. Public APIs

| Aspect | Public API | Internal API |
|---|---|---|
| Who controls clients | Third parties | Your organization |
| Deprecation period | Months to years | Days to weeks |
| Versioning formality | High | Lower |
| Alternative to versioning | Rarely possible | Coordinated deploys, contract tests |

For internal microservices, **consumer-driven contract tests** (e.g., Pact) and expand-and-contract changes often remove the need for explicit versions entirely.

---

## 10. Common Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| No version from day one | First breaking change has no clean path | Start with `/v1` (or a default version) |
| New version for every change | Many versions to maintain | Version only for breaking changes |
| Copy-pasting the whole codebase per version | Bugs fixed in one version but not others | Share core logic; version DTOs and controllers |
| Silent breaking changes within a version | Clients break unexpectedly | Treat a version as an immutable contract |
| Removing versions without notice | Broken integrations, lost trust | Deprecation headers, migration guide, sunset date |
| Exposing `v1.2.3` in URLs | Clients pin to meaningless minor versions | Major versions only |
| Mixing strategies inconsistently | Confusing for clients | Pick one strategy for the whole API |

---

## 11. Summary

- Version an API to make **breaking changes** without breaking existing clients — but prefer **evolving without breaking** whenever possible.
- Know the difference: **adding** optional things is usually safe; **removing, renaming, retyping, or tightening** is breaking.
- Four strategies: **URL path** (most common and practical), **query parameter**, **header** (including date-based), and **media type** (most RESTful, least used).
- Use **major versions only** (or dates); never expose minor/patch versions to clients.
- Keep versions **thin**: share domain and application logic, version only the API layer.
- Retire versions predictably with **`Deprecation` and `Sunset` headers**, migration guides, usage monitoring, and `410 Gone` after removal.
