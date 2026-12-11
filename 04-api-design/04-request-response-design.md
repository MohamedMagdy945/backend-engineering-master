# Request & Response Design

## 1. Why Request & Response Design Matters

URLs tell clients **where** a resource lives. Request and response design defines **what is sent and what comes back**: the body, the headers, the status code, and the shape of the data.

A well-designed contract is:

- **Predictable:** every endpoint follows the same conventions
- **Minimal:** clients send and receive only what they need
- **Explicit:** types, formats, and required fields are clear
- **Stable:** clients don't break when the API evolves

```text
Request  = Method + URL + Headers + Body
Response = Status Code + Headers + Body
```

---

## 2. Anatomy of a Request

```http
POST /v1/orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Idempotency-Key: 7f3c9b1e-2a4d-4e8f-9c1a-1b2d3e4f5a6b

{
  "customerId": 7,
  "items": [
    { "productId": 25, "quantity": 2 },
    { "productId": 31, "quantity": 1 }
  ],
  "shippingAddressId": 4
}
```

| Part | Purpose |
|---|---|
| Method + URL | What action on which resource |
| `Content-Type` | Format of the request body |
| `Accept` | Format the client wants back |
| `Authorization` | Who is calling |
| `Idempotency-Key` | Makes retries safe (covered in a later document) |
| Body | The data needed to perform the action |

### Where Data Belongs

| Data | Location | Example |
|---|---|---|
| Resource identity | Path | `/orders/101` |
| Filtering, sorting, paging | Query string | `?status=paid&page=2` |
| Metadata (auth, format, caching, tracing) | Headers | `Authorization`, `If-Match` |
| Resource data | Body | `{ "quantity": 2 }` |

```http
❌ GET /orders?token=eyJhbGci...        ← secrets in URLs end up in logs
❌ POST /orders/create?customerId=7&productId=25&quantity=2
✅ POST /orders  + JSON body + Authorization header
```

> Note: `GET` and `DELETE` requests should not carry a body. Many proxies and frameworks ignore or reject it.

---

## 3. Request Models (Input DTOs)

### Don't Accept Your Entities Directly

```csharp
❌ public IActionResult Create(User user)   // domain/EF entity as input
```

Problems:

- **Over-posting / mass assignment:** a client can send `"isAdmin": true` or `"balance": 1000000`
- Internal fields (`PasswordHash`, `CreatedAt`) become part of the contract
- Database changes break the API

### Use Dedicated Request Models Per Operation

```csharp
public record CreateUserRequest(
    string Name,
    string Email,
    string Password);

public record UpdateUserRequest(
    string Name,
    string Email);
```

Each operation accepts **only** the fields it allows.

| Operation | Request Model | Fields |
|---|---|---|
| Create user | `CreateUserRequest` | name, email, password |
| Update user | `UpdateUserRequest` | name, email |
| Change password | `ChangePasswordRequest` | currentPassword, newPassword |

### Server-Controlled Fields Are Never Accepted

```json
❌ {
  "id": 10,
  "createdAt": "2026-01-01T00:00:00Z",
  "role": "admin",
  "name": "Ahmed"
}
```

`id`, timestamps, roles, computed totals, and status transitions are decided by the server.

---

## 4. Validating Requests

Validate at the API boundary and reject bad input early.

### Validation Levels

| Level | Example | Typical Status |
|---|---|---|
| Syntax | Malformed JSON | `400 Bad Request` |
| Type / format | `"quantity": "two"`, invalid email | `400 Bad Request` |
| Field rules | Name too long, quantity < 1 | `400` or `422` |
| Business rules | Product out of stock, duplicate email | `409 Conflict` / `422` |

### ASP.NET Core Example

```csharp
public record CreateOrderItem(
    [Range(1, int.MaxValue)] int ProductId,
    [Range(1, 100)] int Quantity);

public record CreateOrderRequest(
    [Range(1, int.MaxValue)] int CustomerId,
    [MinLength(1)] List<CreateOrderItem> Items);
```

With `[ApiController]`, invalid input automatically returns:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Items[0].Quantity": ["The field Quantity must be between 1 and 100."]
  }
}
```

**Guidelines**

- Return **all** validation errors at once, not one at a time
- Point to the exact field that failed
- Never trust client-side validation alone

(Error formats are covered in detail in *Error Handling & Problem Details*.)

---

## 5. Response Models (Output DTOs)

### Don't Return Entities Directly

```csharp
❌ return Ok(await _db.Users.FindAsync(id));
```

Problems:

- Leaks sensitive data (`PasswordHash`, `SecurityStamp`)
- Circular references (`User → Orders → User`)
- Lazy-loading surprises and huge payloads
- Database schema becomes the public contract

### Use Response DTOs

```csharp
public record UserResponse(
    int Id,
    string Name,
    string Email,
    DateTimeOffset CreatedAt);
```

```csharp
[HttpGet("{id:int}")]
public async Task<ActionResult<UserResponse>> GetById(int id)
{
    var user = await _db.Users
        .Where(u => u.Id == id)
        .Select(u => new UserResponse(u.Id, u.Name, u.Email, u.CreatedAt))
        .FirstOrDefaultAsync();

    return user is null ? NotFound() : Ok(user);
}
```

### Different Shapes for Different Needs

| Endpoint | Response | Fields |
|---|---|---|
| `GET /products` | `ProductSummary` | id, name, price, thumbnailUrl |
| `GET /products/25` | `ProductDetails` | everything in summary + description, images, specs, stock |

List endpoints return lighter objects; detail endpoints return full objects.

---

## 6. JSON Conventions

Pick conventions once and apply them **everywhere**.

### Naming

```json
✅ { "firstName": "Ahmed", "createdAt": "2026-12-11T09:30:00Z" }   ← camelCase (most common)
✅ { "first_name": "Ahmed", "created_at": "2026-12-11T09:30:00Z" } ← snake_case (also fine)
❌ { "FirstName": "Ahmed", "created_at": "...", "Last-Name": "..." } ← mixed
```

### Dates and Times

Use **ISO 8601** with a time zone, preferably UTC.

```json
✅ "createdAt": "2026-12-11T09:30:00Z"
✅ "createdAt": "2026-12-11T11:30:00+02:00"
❌ "createdAt": "11/12/2026"          ← ambiguous (Nov 12 or Dec 11?)
❌ "createdAt": 1765445400            ← unclear unit, unreadable
```

Use date-only values when time doesn't matter: `"birthDate": "1995-04-20"`.

### Money

```json
✅ { "amount": "149.99", "currency": "USD" }
✅ { "amountInCents": 14999, "currency": "USD" }
❌ { "price": 149.99 }               ← floating point + unknown currency
```

### Enums

Use readable strings, not magic numbers.

```json
✅ "status": "shipped"
❌ "status": 3
```

### IDs

Large numeric IDs can lose precision in JavaScript (`> 2^53`). Return them as strings when that's a risk:

```json
"id": "9007199254740993"
```

### Nulls and Missing Fields

Choose one approach and document it:

| Approach | Example |
|---|---|
| Always include, `null` when empty | `"middleName": null` |
| Omit when empty | field is absent |

Return empty collections as `[]`, never `null`:

```json
✅ "items": []
❌ "items": null
```

### Booleans

Name them as yes/no questions:

```json
✅ "isActive": true, "hasDiscount": false
❌ "active": "yes", "discount": 0
```

---

## 7. Response Envelopes

### Option A: No Envelope (Bare Resource)

```json
{
  "id": 10,
  "name": "Ahmed"
}
```

Status and metadata live in the HTTP status code and headers. Simple and idiomatic for single resources.

### Option B: Envelope for Collections

```json
{
  "data": [
    { "id": 1, "name": "Laptop" },
    { "id": 2, "name": "Mouse" }
  ],
  "page": 2,
  "pageSize": 20,
  "totalCount": 135
}
```

Wrapping collections leaves room for paging metadata and is easy to extend without breaking clients (a bare array cannot get new top-level fields).

### Anti-Pattern: Duplicating HTTP in the Body

```json
❌ HTTP/1.1 200 OK
{
  "success": false,
  "statusCode": 404,
  "message": "Not found",
  "data": null
}
```

The status code already says what happened. Don't hide errors behind `200 OK`.

---

## 8. Responses Per HTTP Method

### `GET` — Return the Representation

```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "v7"

{ "id": 101, "status": "pending", "total": "150.00", "currency": "USD" }
```

### `POST` — Return `201 Created` + `Location`

```http
HTTP/1.1 201 Created
Location: /v1/orders/101
Content-Type: application/json

{ "id": 101, "status": "pending", "total": "150.00", "currency": "USD" }
```

Returning the created resource saves the client an extra `GET` and shows server-generated values (`id`, `createdAt`, `status`).

### `PUT` / `PATCH` — Return the Updated Resource or Nothing

```http
HTTP/1.1 200 OK
{ "id": 10, "name": "Ahmed Ali", "email": "ahmed@example.com" }
```

or

```http
HTTP/1.1 204 No Content
```

### `DELETE` — Usually Nothing

```http
HTTP/1.1 204 No Content
```

### Long-Running Operations — `202 Accepted`

```http
POST /v1/reports
```

```http
HTTP/1.1 202 Accepted
Location: /v1/reports/jobs/88

{ "jobId": 88, "status": "queued" }
```

The client polls the job:

```http
GET /v1/reports/jobs/88
```

```json
{ "jobId": 88, "status": "completed", "resultUrl": "/v1/reports/55" }
```

### Summary Table

| Method | Typical Success | Body |
|---|---|---|
| `GET` | `200 OK` | Resource or collection |
| `POST` (create) | `201 Created` + `Location` | Created resource |
| `POST` (async work) | `202 Accepted` + `Location` | Job status |
| `PUT` / `PATCH` | `200 OK` or `204 No Content` | Updated resource or empty |
| `DELETE` | `204 No Content` | Empty |

---

## 9. Partial Updates with PATCH

Two common formats:

### JSON Merge Patch (RFC 7396)

```http
PATCH /v1/users/10
Content-Type: application/merge-patch+json

{
  "email": "new@example.com",
  "middleName": null
}
```

- Fields present → updated
- Fields set to `null` → removed / cleared
- Fields absent → unchanged

Simple, but cannot distinguish "set to null" from "remove", and can't patch array elements.

### JSON Patch (RFC 6902)

```http
PATCH /v1/users/10
Content-Type: application/json-patch+json

[
  { "op": "replace", "path": "/email", "value": "new@example.com" },
  { "op": "remove",  "path": "/middleName" },
  { "op": "add",     "path": "/tags/-", "value": "vip" }
]
```

More powerful and explicit, but more complex for clients.

| Format | Best For |
|---|---|
| Merge Patch | Most simple field updates |
| JSON Patch | Array edits, precise operations |

---

## 10. Shaping Responses

### Field Selection (Sparse Fieldsets)

```http
GET /v1/products?fields=id,name,price
```

```json
{ "data": [ { "id": 25, "name": "Laptop", "price": "999.00" } ] }
```

Reduces payload size — useful for mobile clients.

### Embedding Related Resources

```http
GET /v1/orders/101?include=customer,items
```

```json
{
  "id": 101,
  "status": "pending",
  "customer": { "id": 7, "name": "Ahmed" },
  "items": [ { "productId": 25, "quantity": 2 } ]
}
```

Reduces round trips. Limit what can be included to avoid very expensive queries.

### Compression

```http
GET /v1/products
Accept-Encoding: gzip, br
```

```http
HTTP/1.1 200 OK
Content-Encoding: br
```

---

## 11. Useful Response Headers

| Header | Purpose | Example |
|---|---|---|
| `Content-Type` | Body format | `application/json; charset=utf-8` |
| `Location` | URL of the created resource or job | `/v1/orders/101` |
| `ETag` | Version of the representation (caching, concurrency) | `"v7"` |
| `Cache-Control` | Caching rules | `private, max-age=60` |
| `Retry-After` | When to retry (`429`, `503`) | `30` |
| `X-Request-Id` / `traceparent` | Correlate logs across services | `00-4bf9...-01` |
| `RateLimit-*` | Remaining quota | `RateLimit-Remaining: 42` |

### Optimistic Concurrency with ETag

```http
GET /v1/products/25
→ ETag: "v7"

PUT /v1/products/25
If-Match: "v7"
{ ... }
```

If someone else updated it first:

```http
HTTP/1.1 412 Precondition Failed
```

This prevents "lost updates" when two clients edit the same resource.

---

## 12. Full Example in ASP.NET Core

```csharp
public record CreateProductRequest(
    [Required, StringLength(100)] string Name,
    [Range(0.01, 1_000_000)] decimal Price,
    [Required, StringLength(3, MinimumLength = 3)] string Currency);

public record ProductResponse(
    int Id,
    string Name,
    decimal Price,
    string Currency,
    DateTimeOffset CreatedAt);

[ApiController]
[Route("v1/products")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _products;

    public ProductsController(IProductService products) => _products = products;

    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductResponse>> GetById(int id)
    {
        var product = await _products.GetAsync(id);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpPost]
    public async Task<ActionResult<ProductResponse>> Create(CreateProductRequest request)
    {
        var product = await _products.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }
}
```

```csharp
// Program.cs — consistent JSON conventions for the whole API
builder.Services.AddControllers()
    .AddJsonOptions(o =>
    {
        o.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
        o.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
    });

builder.Services.AddResponseCompression();
```

---

## 13. Request & Response Design Checklist

| ✔ | Rule |
|---|---|
| ☐ | Separate request and response DTOs; never expose entities |
| ☐ | Each operation accepts only the fields it allows |
| ☐ | Inputs validated at the boundary; all errors returned together |
| ☐ | One naming convention (e.g., camelCase) across the API |
| ☐ | Dates in ISO 8601 UTC, money with explicit currency, enums as strings |
| ☐ | Empty collections are `[]`, not `null` |
| ☐ | Collections wrapped with paging metadata |
| ☐ | Correct status codes; no errors hidden behind `200 OK` |
| ☐ | `201` + `Location` on create, `204` on delete |
| ☐ | `ETag` / `If-Match` for concurrent updates where needed |

---

## 14. Summary

- A request is **method + URL + headers + body**; a response is **status + headers + body**. Put each piece of data in its proper place.
- Use dedicated **request DTOs** to prevent over-posting and **response DTOs** to avoid leaking internals.
- **Validate at the boundary** and return clear, field-level errors.
- Apply **consistent JSON conventions**: naming, ISO 8601 dates, explicit currency, string enums, `[]` for empty lists.
- Let **HTTP status codes and headers** carry status and metadata; envelope collections, not everything.
- Match responses to methods: `200`, `201 + Location`, `202` for async work, `204` for empty results.
- Use **PATCH formats, field selection, includes, compression, and ETags** to keep payloads efficient and updates safe.
