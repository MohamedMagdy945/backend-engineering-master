# API Contracts & OpenAPI Specification

## 1. What Is an API Contract?

An **API contract** is the shared, machine-readable agreement between server and client. It defines routes, HTTP methods, inputs, outputs, error shapes, and auth rules.

```text
                ┌──────────────────────────┐
                │       API Contract       │
                │   (e.g., openapi.yaml)   │
                └──────┬────────────┬──────┘
                       │            │
          implements   ▼            ▼   consumes
               ┌───────────┐  ┌───────────┐
               │  Server   │  │  Clients  │
               └───────────┘  └───────────┘
```

It unlocks parallel development (mocks), auto-generated docs and SDKs, linting, and CI breaking-change checks.

| API Style | Standard Contract Format |
|---|---|
| **REST / HTTP** | **OpenAPI Specification (OAS)** (`openapi.yaml` / `openapi.json`) |
| **GraphQL** | GraphQL **SDL** |
| **gRPC** | **Protocol Buffers** (`.proto`) |
| **Async / Events** | **AsyncAPI** |

> Note: Schemas describe **structure**. Keep behavioral rules (idempotency, rate limits, side effects) in descriptions.

---

## 2. Design-First vs. Code-First

**Design-first** — write `openapi.yaml` first, review and mock it, then implement the server.

```text
openapi.yaml ──► Review & Lint ──► Mock Server ──► Implement & Validate
```

**Code-first** — write endpoints and DTOs first, then generate `openapi.json` from code.

```text
Controllers & DTOs ──► Framework inspects code ──► openapi.json
```

| Aspect | Design-First | Code-First |
|---|---|---|
| Starting point | `openapi.yaml` | Source code |
| Risk of leaking DB models | Low | Higher |
| Parallel client work | Easy (mock day 1) | Harder |
| Spec/code drift risk | Higher (needs CI check) | Low (generated) |
| Setup speed | Slower | Faster |
| Best fit | Public / multi-team APIs | Internal / fast-moving APIs |

**Rule of thumb:** use **design-first** for public APIs and cross-team boundaries, **code-first** for smaller internal APIs — and commit/diff the generated spec in Git either way.

---

## 3. OpenAPI Overview

OpenAPI is an open standard (Linux Foundation) for describing HTTP APIs in **YAML** (hand-authored) or **JSON** (generated).

| Version | Notes |
|---|---|
| **Swagger 2.0** | Legacy (pre-rename). Avoid for new APIs. |
| **OpenAPI 3.0** | Most widely supported (`components`, `servers`, `nullable: true`). |
| **OpenAPI 3.1** | Aligns with JSON Schema 2020-12, native `webhooks`, `type: ["string", "null"]`. |

> Note: **OpenAPI** is the spec format; **Swagger** is the tooling brand (Swagger UI, Editor).

---

## 4. Anatomy of an OpenAPI Document

```text
openapi.yaml
├── openapi       ← Spec version (e.g., "3.1.0")
├── info          ← Title, version, description
├── servers       ← Base URLs
├── tags          ← Logical grouping
├── security      ← Default auth requirement
├── paths         ← Endpoints, methods, params, responses
├── webhooks      ← Outbound callbacks (OAS 3.1)
└── components    ← Reusable schemas, parameters, responses, securitySchemes
```

```yaml
openapi: 3.1.0
info:
  title: Orders API
  version: 1.0.0

servers:
  - url: https://api.example.com/v1

security:
  - bearerAuth: []

paths:
  /orders:
    post:
      operationId: createOrder
      summary: Create an order
      tags: [Orders]
      parameters:
        - name: Idempotency-Key
          in: header
          schema: { type: string, format: uuid }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: "#/components/schemas/CreateOrderRequest" }
      responses:
        "201":
          description: Order created.
          content:
            application/json:
              schema: { $ref: "#/components/schemas/OrderResponse" }
        "422":
          $ref: "#/components/responses/Problem"

  /orders/{orderId}:
    get:
      operationId: getOrderById
      summary: Get an order
      tags: [Orders]
      parameters:
        - name: orderId
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        "200":
          description: Order found.
          content:
            application/json:
              schema: { $ref: "#/components/schemas/OrderResponse" }
        "404":
          $ref: "#/components/responses/Problem"

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    CreateOrderRequest:
      type: object
      required: [items]
      properties:
        items:
          type: array
          minItems: 1
          items: { type: string, format: uuid }
        notes:
          type: ["string", "null"]
          maxLength: 500

    OrderResponse:
      type: object
      required: [id, status, total]
      properties:
        id:     { type: string, format: uuid, readOnly: true }
        status: { type: string, enum: [pending, paid, shipped] }
        total:  { type: string, pattern: '^\d+\.\d{2}$', examples: ["149.90"] }

    ProblemDetails:
      type: object
      required: [type, title, status]
      properties:
        type:   { type: string, format: uri }
        title:  { type: string }
        status: { type: integer }
        detail: { type: string }

  responses:
    Problem:
      description: RFC 9457 error response.
      content:
        application/problem+json:
          schema: { $ref: "#/components/schemas/ProblemDetails" }
```

---

## 5. Key Building Blocks

### `operationId` & `deprecated`

Always set a unique `operationId` — SDK generators use it as the method name:

```text
Missing:  ordersControllerGetOrdersById(...)  ❌
Set:      getOrderById(...)                   ✅
```

Mark retiring endpoints or fields with `deprecated: true`.

### Parameters

| `in` | Example | Notes |
|---|---|---|
| `path` | `/orders/{orderId}` | Always `required: true` |
| `query` | `?status=paid&limit=20` | Filters, sorting, pagination |
| `header` | `Idempotency-Key` | Auth headers go in `securitySchemes` |
| `cookie` | `session_id` | Session auth |

### Nullability (3.0 vs. 3.1)

```yaml
# OpenAPI 3.0
notes: { type: string, nullable: true }

# OpenAPI 3.1
notes: { type: ["string", "null"] }
```

Not in `required` means **may be omitted**; including `"null"` means **may be `null`**.

### Composition (`allOf`, `oneOf`, `anyOf`)

| Keyword | Meaning | Common Use |
|---|---|---|
| `allOf` | Must match all | Extend a base schema |
| `oneOf` | Must match exactly one | Polymorphic payloads |
| `anyOf` | Must match at least one | Flexible variants |

Pair `oneOf` with `discriminator` for clean generated types:

```yaml
PaymentMethod:
  oneOf:
    - $ref: "#/components/schemas/CardPayment"
    - $ref: "#/components/schemas/BankTransfer"
  discriminator:
    propertyName: method
```

### `readOnly`, `writeOnly` & `additionalProperties`

- `readOnly: true` — response only (`id`, `createdAt`).
- `writeOnly: true` — request only (`password`).
- Prefer **separate request and response DTOs** over one heavily flagged schema.
- Avoid `additionalProperties: false` on **responses** — it blocks additive evolution.

### Security Schemes

| Type | Use Case |
|---|---|
| `http` (`bearer`, `basic`) | JWT / Basic auth |
| `apiKey` | API keys (prefer `header`) |
| `oauth2` / `openIdConnect` | Delegated auth / OIDC |

Override global `security` with `security: []` on public endpoints (e.g., `/health`).

### Errors

Document `4xx`/`5xx` using a reusable `application/problem+json` response (see *Error Handling & Problem Details*).

---

## 6. OpenAPI in ASP.NET Core

Built-in support lives in `Microsoft.AspNetCore.OpenApi` (OpenAPI 3.0 in .NET 9; 3.1 in .NET 10).

```csharp
// Program.cs
builder.Services.AddOpenApi("v1");

var app = builder.Build();
if (app.Environment.IsDevelopment())
    app.MapOpenApi();   // serves /openapi/v1.json
```

Pair `/openapi/v1.json` with **Scalar**, **Swagger UI**, or **Redoc** for an interactive UI.

### Minimal APIs

```csharp
app.MapGet("/v1/orders/{orderId:guid}", GetOrderByIdAsync)
    .WithName("GetOrderById")
    .WithSummary("Get an order")
    .WithTags("Orders")
    .Produces<OrderResponse>(StatusCodes.Status200OK)
    .ProducesProblem(StatusCodes.Status404NotFound);
```

### Controllers

```csharp
[HttpGet("{orderId:guid}", Name = "GetOrderById")]
[ProducesResponseType<OrderResponse>(StatusCodes.Status200OK)]
[ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound, "application/problem+json")]
public async Task<ActionResult<OrderResponse>> GetById(Guid orderId) => ...
```

> Note: With `Asp.Versioning` (see *API Versioning*), register one OpenAPI document per version (`/openapi/v1.json`, `/openapi/v2.json`). Generate the spec at **build time** in CI rather than scraping a running server.

---

## 7. OpenAPI Tooling

| Category | Tools | Purpose |
|---|---|---|
| **Linting** | Spectral, Vacuum, Redocly | Enforce naming, error, and security rules in CI |
| **Docs UI** | Scalar, Swagger UI, Redoc | Interactive reference docs |
| **SDK generation** | Kiota, NSwag, OpenAPI Generator | Typed clients in C#, TS, Python, Go |
| **Mocking** | Prism, WireMock | Serve fake contract-compliant responses |
| **Breaking-change diff** | `oasdiff` | Catch breaking changes on PRs |
| **Contract testing** | Schemathesis, Pact | Test server against spec / real consumer expectations |

---

## 8. Common Mistakes

| Mistake | Fix |
|---|---|
| Generating schemas directly from DB/ORM entities | Use dedicated request/response DTOs |
| Missing `4xx`/`5xx` error responses | Reuse an `application/problem+json` response |
| Missing `operationId` | Set a clear, unique `operationId` per operation |
| Wrong `required` / nullability | Be explicit in schema (and C# nullable types) |
| Spec drifting from code | Validate in CI or generate at build time |
| No linting or diff check | Run Spectral + `oasdiff` on every PR |

---

## 9. Summary

- An **API contract** defines endpoints, payloads, errors, and auth — keep behavioral rules in descriptions.
- **Design-first** fits public/cross-team APIs; **code-first** fits internal APIs when the generated spec is committed and diffed.
- **OpenAPI 3.0/3.1** is the REST standard, centered on `paths` and reusable `components` via `$ref`.
- In **ASP.NET Core**, use `Microsoft.AspNetCore.OpenApi` (`AddOpenApi` / `MapOpenApi`) with endpoint metadata.
- Plug the spec into CI: **lint** (Spectral), **mock** (Prism), **document** (Scalar/Redoc), **generate SDKs** (Kiota/NSwag), and **diff** (`oasdiff`).
