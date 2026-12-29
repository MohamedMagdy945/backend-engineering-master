# ASP.NET Core Web APIs (Controllers vs Minimal APIs)

## 1. Two Ways to Build HTTP APIs in ASP.NET Core

ASP.NET Core provides two first-class programming models for building Web APIs on top of the same routing, DI, middleware, and Kestrel pipeline:

- **Controllers (MVC API)** — class-based endpoints inheriting from `ControllerBase`, organized with attributes (`[ApiController]`, `[Route]`, `[HttpGet]`).
- **Minimal APIs** — lightweight route-mapped delegates (`app.MapGet`, `app.MapPost`, `MapGroup`) with minimal ceremony and lower runtime overhead.

```text
Incoming HTTP Request
          │
          ▼
   Kestrel & Middleware
          │
          ▼
       Routing
      ┌───┴───────────────────┐
      ▼                       ▼
 Controllers              Minimal APIs
 (OrdersController)       (MapGroup("/api/orders"))
      │                       │
      └───────────┬───────────┘
                  ▼
     Same Services, DI, Auth,
     ProblemDetails & JSON
```

Both models can even coexist inside the **same application**. The choice is primarily about **ergonomics, organization, performance/AOT requirements, and team preference**.

---

## 2. Controllers (`ControllerBase` + `[ApiController]`)

Controllers group related endpoints as methods inside a class. For APIs (without Razor views), inherit from **`ControllerBase`** rather than `Controller`.

### Example

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/orders")]
public sealed class OrdersController : ControllerBase
{
    private readonly IOrderService _orders;

    public OrdersController(IOrderService orders)
    {
        _orders = orders;
    }

    [HttpGet("{id:guid}")]
    [ProducesResponseType<OrderDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<OrderDto>> GetById(
        Guid id,
        CancellationToken ct)
    {
        var order = await _orders.GetByIdAsync(id, ct);
        return order is null ? NotFound() : Ok(order);
    }

    [HttpPost]
    [ProducesResponseType<OrderDto>(StatusCodes.Status201Created)]
    [ProducesResponseType<ValidationProblemDetails>(StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<OrderDto>> Create(
        CreateOrderRequest request,
        CancellationToken ct)
    {
        var created = await _orders.CreateAsync(request, ct);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }
}
```

Registration in `Program.cs`:

```csharp
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

### What `[ApiController]` Gives You Automatically

| Feature | Behavior |
|---|---|
| **Attribute routing required** | Forces explicit `[Route]` / HTTP method attributes |
| **Automatic HTTP 400** | Invalid `ModelState` returns a `400 ValidationProblemDetails` before your action runs |
| **Binding source inference** | Complex types → body, route params → route, simple types → query, `IFormFile` → form |
| **Multipart/form-data inference** | `IFormFile` / `IFormFileCollection` automatically infer `[FromForm]` |
| **Problem Details errors** | Client errors (4xx) automatically format as RFC 9457 `ProblemDetails` |

### Return Types in Controllers

| Return Type | OpenAPI Awareness | When to Use |
|---|---|---|
| `T` / `Task<T>` | Knows success type | Simple endpoints that always succeed |
| `IActionResult` | Needs `[ProducesResponseType]` | Multiple status codes or non-JSON responses (`File`, `NoContent`) |
| `ActionResult<T>` | Infers `200 OK` schema `T` | **Default best choice** — lets you return `OrderDto`, `Ok(dto)`, `NotFound()`, or `BadRequest()` |

> Tip: Prefer explicit routes like `[Route("api/orders")]` over `[Route("api/[controller]")]`. Renaming the controller class should not accidentally break your public API URL.

---

## 3. Minimal APIs (`MapGet` / `MapGroup` / `TypedResults`)

Minimal APIs map HTTP methods and route patterns directly to handlers (lambdas or static methods), removing controller classes, base inheritance, and much of the MVC pipeline overhead.

### Example

```csharp
var orders = app.MapGroup("/api/orders")
    .WithTags("Orders");

orders.MapGet("/{id:guid}", async Task<Results<Ok<OrderDto>, NotFound>> (
    Guid id,
    IOrderService service,
    CancellationToken ct) =>
{
    var order = await service.GetByIdAsync(id, ct);
    return order is null ? TypedResults.NotFound() : TypedResults.Ok(order);
});

orders.MapPost("/", async (
    CreateOrderRequest request,
    IOrderService service,
    CancellationToken ct) =>
{
    var created = await service.CreateAsync(request, ct);
    return TypedResults.Created($"/api/orders/{created.Id}", created);
})
.AddEndpointFilter<ValidationFilter<CreateOrderRequest>>();
```

### Parameter Binding Inference

Minimal APIs resolve handler parameters in a predictable order:

1. **Route values** (`{id:guid}` in the pattern)
2. **Query string** (simple types not in the route, e.g., `?page=2`)
3. **Headers** (when marked with `[FromHeader]`)
4. **Services from DI** (registered types like `IOrderService`, `ILogger<T>`, `DbContext`)
5. **Special framework types** (`HttpContext`, `HttpRequest`, `HttpResponse`, `ClaimsPrincipal`, `CancellationToken`)
6. **JSON request body** (complex types on `POST`/`PUT`/`PATCH` not registered in DI)

You can always be explicit with `[FromRoute]`, `[FromQuery]`, `[FromHeader]`, `[FromBody]`, `[FromServices]`, or `[AsParameters]` (to bundle multiple route/query/service parameters into a request object).

### `Results` vs `TypedResults`

| Helper | Return Type | Benefits |
|---|---|---|
| `Results.Ok(dto)` | `IResult` | Flexible, concise, works with any branch — but **does not** automatically describe response types for OpenAPI or unit tests |
| `TypedResults.Ok(dto)` | `Ok<OrderDto>` | Strongly typed, easier to unit test, and **automatically populates OpenAPI response metadata** when paired with `Results<T1, T2, ...>` |

```csharp
// Compile-time checked return branches + automatic OpenAPI docs
static async Task<Results<Ok<OrderDto>, NotFound, BadRequest>> GetOrder(
    Guid id,
    IOrderService service,
    CancellationToken ct)
{
    if (id == Guid.Empty) return TypedResults.BadRequest();

    var order = await service.GetByIdAsync(id, ct);
    return order is null ? TypedResults.NotFound() : TypedResults.Ok(order);
}
```

### Route Groups (`MapGroup`)

`MapGroup` applies shared configuration to a set of endpoints without repeating yourself:

```csharp
var v1 = app.MapGroup("/api/v1")
    .RequireAuthorization()
    .RequireRateLimiting("standard");

var orders = v1.MapGroup("/orders")
    .WithTags("Orders");

orders.MapGet("/", ListOrders);
orders.MapGet("/{id:guid}", GetOrder);
orders.MapPost("/", CreateOrder);
```

---

## 4. Organizing Minimal APIs Without Bloating `Program.cs`

A common complaint about Minimal APIs is turning `Program.cs` into a giant file. Keep it clean by grouping endpoints by **feature** (or vertical slice) using extension methods:

```text
Features/
└── Orders/
    ├── OrderEndpoints.cs     ← MapOrderEndpoints()
    ├── CreateOrder.cs        ← Request, validator, handler
    └── GetOrderById.cs       ← Response DTO, handler
```

```csharp
// Features/Orders/OrderEndpoints.cs
public static class OrderEndpoints
{
    public static IEndpointRouteBuilder MapOrderEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/orders")
            .WithTags("Orders");

        group.MapGet("/{id:guid}", GetOrderById.Handle);
        group.MapPost("/", CreateOrder.Handle);

        return app;
    }
}
```

Then `Program.cs` stays concise:

```csharp
app.MapOrderEndpoints();
app.MapCustomerEndpoints();
app.MapPaymentEndpoints();
```

---

## 5. Side-by-Side Comparison

| Aspect | Controllers | Minimal APIs |
|---|---|---|
| **Style** | OOP classes (`ControllerBase`) + attributes | Functional delegates / static methods |
| **Boilerplate** | More (class, attributes, constructor DI) | Minimal (parameters injected per handler) |
| **Performance & memory** | Very fast, slightly higher allocation & startup | Fastest in ASP.NET Core; lowest overhead |
| **Native AOT support** | Not fully supported | **First-class** (with `CreateSlimBuilder` & JSON source gen) |
| **Filters** | Rich MVC filter pipeline (Authorization, Resource, Action, Exception, Result) | Endpoint Filters (`IEndpointFilter`) — simple & composable |
| **Validation** | Built-in `DataAnnotations` via `[ApiController]` | Traditionally manual / FluentValidation / endpoint filters *(built-in DataAnnotations validation added in .NET 10 via `AddValidation()`)* |
| **OpenAPI metadata** | `[ProducesResponseType]` + conventions | Automatic with `TypedResults` & `Results<...>` |
| **Content negotiation** | Full input/output formatters (JSON, XML, custom) | JSON-centric by default (custom `IResult` possible) |
| **Model binding** | Very rich (complex forms, custom binders, `[ModelBinder]`) | Simpler (route, query, header, JSON, DI, `BindAsync`, `[AsParameters]`) |
| **File/code structure** | Familiar MVC `Controllers/` layout | Flexible — pairs naturally with Vertical Slice Architecture |
| **Testability** | Easy to instantiate or test via `WebApplicationFactory` | Static named handlers are easy to unit test + `WebApplicationFactory` |

---

## 6. Choosing Between Controllers and Minimal APIs

```text
What are you building?
│
├── Need Native AOT or ultra-low startup/memory (serverless, edge)? ──► Minimal APIs
│
├── Small API, microservice, or Vertical Slice Architecture? ─────────► Minimal APIs
│
├── Large existing MVC codebase / team already fluent in Controllers? ► Controllers
│
├── Heavy use of MVC filters, XML/custom formatters, or OData? ───────► Controllers
│
└── Mixed needs (e.g., new slices + legacy controllers)? ─────────────► Both in one app
```

### Practical Rule of Thumb

- **New greenfield APIs & microservices:** start with **Minimal APIs** (`MapGroup` + static handler methods + `TypedResults`).
- **Existing enterprise apps or MVC-heavy teams:** stick with **Controllers** unless there is a clear reason to migrate.
- **Avoid half-hearted rewrites:** Controllers are fully supported and fast — don't rewrite stable controllers just for style.

---

## 7. Common Mistakes

| Mistake | Why It Hurts | Fix |
|---|---|---|
| Dumping all Minimal API routes inside `Program.cs` | Unreadable, hard to navigate & merge | Split into feature extension methods (`MapOrderEndpoints()`) |
| Inheriting API controllers from `Controller` instead of `ControllerBase` | Pulls in unneeded MVC view helpers (`View`, `ViewData`) | Inherit from `ControllerBase` and add `[ApiController]` |
| Using `Results.*` instead of `TypedResults.*` | Loses compile-time type safety and OpenAPI schema generation | Return `TypedResults.*` with `Results<T1, T2>` |
| Using `[Route("api/[controller]")]` | Renaming a class silently changes the public URL | Use explicit route templates (`[Route("api/orders")]`) |
| Putting business logic directly in controllers or endpoint lambdas | Hard to test, duplicate logic, tight HTTP coupling | Keep endpoints thin; delegate business logic to services/handlers |
| Resolving heavy/scoped services via `HttpContext.RequestServices` | Service locator anti-pattern; hides dependencies | Inject via constructor (Controllers) or handler parameters (Minimal APIs) |
| Forgetting `CancellationToken` on async endpoints | Keeps running DB/HTTP work after the client disconnects | Accept `CancellationToken ct` and pass it downstream |

---

## 8. Summary

- **Controllers** (`ControllerBase` + `[ApiController]`) give you structured, class-based endpoints with rich MVC filters, model binding, content negotiation, and automatic validation responses.
- **Minimal APIs** (`MapGet`, `MapGroup`, `TypedResults`) cut boilerplate, offer the lowest runtime overhead, support **Native AOT**, and fit naturally with Vertical Slice Architecture.
- Keep endpoints **thin** in both models: bind/validate HTTP input, call application logic, pass `CancellationToken`, and return typed HTTP responses.
- Both share the exact same ASP.NET Core core pipeline and can **coexist** in a single project.

---

## References

- [Microsoft Learn — Choose between controller-based APIs and minimal APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/apis)
- [Microsoft Learn — Minimal APIs overview](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/overview)
- [Microsoft Learn — Create web APIs with ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/web-api/)
- [Microsoft Learn — TypedResults and Results<...>](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/responses)
