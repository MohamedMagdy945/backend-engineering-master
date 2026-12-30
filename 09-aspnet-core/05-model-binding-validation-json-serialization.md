# Model Binding, Validation & JSON Serialization

## 1. The Input Pipeline

When an HTTP request reaches your endpoint, raw text and bytes (URL segments, query strings, headers, JSON bodies, form fields) must be converted into strongly typed C# objects and verified before your business logic runs:

```text
Raw HTTP Request (URL, Query, Headers, JSON Body, Form)
                    │
                    ▼
        1. JSON Deserialization / Parsing
           (System.Text.Json for JSON bodies)
                    │
                    ▼
        2. Model / Parameter Binding
           (Populate DTOs, primitives, route/query values)
                    │
                    ▼
        3. Input Validation
           (DataAnnotations / FluentValidation → 400 ValidationProblemDetails)
                    │
                    ▼
        4. Endpoint Handler / Controller Action
           (Receives clean, typed Request DTO)
```

Separating **binding**, **validation**, and **business rules** keeps endpoints clean and ensures invalid payloads fail fast at the HTTP boundary.

---

## 2. Model Binding

Model binding maps incoming HTTP data to action or handler parameters.

### Binding Sources

| Source | Attribute | Typical Use | Example |
|---|---|---|---|
| **Route** | `[FromRoute]` | Resource identifiers | `GET /orders/{id}` |
| **Query** | `[FromQuery]` | Filtering, sorting, pagination | `GET /orders?page=2&pageSize=20` |
| **Body** | `[FromBody]` | Structured JSON/XML payload | `POST /orders` |
| **Header** | `[FromHeader]` | Metadata (correlation ID, idempotency key) | `Idempotency-Key: abc-123` |
| **Form** | `[FromForm]` | File uploads & `multipart/form-data` | `IFormFile file` |
| **DI Services** | `[FromServices]` | Request-scoped services *(automatic in Minimal APIs)* | `IOrderService service` |

### Default Inference: Controllers vs Minimal APIs

With `[ApiController]` on **Controllers**:
- Complex types → `[FromBody]`
- `IFormFile` / `IFormFileCollection` → `[FromForm]`
- Parameter name matching a route token → `[FromRoute]`
- Other simple types (`int`, `Guid`, `string`, `bool`, enums, `DateOnly`) → `[FromQuery]`

With **Minimal APIs**:
1. Route values
2. Query string
3. Headers (only with explicit `[FromHeader]`)
4. Registered DI services
5. Special framework types (`HttpContext`, `HttpRequest`, `HttpResponse`, `ClaimsPrincipal`, `CancellationToken`)
6. JSON body (complex types on `POST` / `PUT` / `PATCH` not registered in DI)

```csharp
// Grouping route + query + header + service parameters in Minimal APIs
public sealed record ListOrdersQuery(
    [FromQuery] int Page = 1,
    [FromQuery] int PageSize = 20,
    [FromHeader(Name = "X-Tenant-Id")] string? TenantId = null,
    IOrderService Service = null!);

app.MapGet("/api/orders", async ([AsParameters] ListOrdersQuery query, CancellationToken ct) =>
    TypedResults.Ok(await query.Service.ListAsync(query.Page, query.PageSize, query.TenantId, ct)));
```

### Key Binding Rules & Gotchas

- **One body per request:** The HTTP body stream is read once, so you cannot have two `[FromBody]` parameters. Wrap multiple values into a single request DTO.
- **Avoid `[FromBody]` on `GET`:** Many proxies, CDNs, and HTTP clients ignore or strip request bodies on `GET`.
- **Never bind directly to database entities:** Always bind to dedicated **Request DTOs** to prevent **over-posting (mass assignment)** — e.g., a client sending `"isAdmin": true` or `"price": 0`.
- **Non-nullable reference types (NRTs):** When `<Nullable>enable</Nullable>` is set, MVC treats non-nullable `string Name { get; set; }` properties as implicitly `[Required]`. Make optional fields explicitly nullable (`string? Notes`).

### Custom Binding

- **Minimal APIs (`TryParse` / `BindAsync`):**
  - Implement `public static bool TryParse(string? value, out T result)` on a value object/struct for route/query binding.
  - Implement `public static ValueTask<T?> BindAsync(HttpContext context)` for full async access to headers, query, or body.
- **Controllers (`IModelBinder`):** Implement `IModelBinder` (and `IModelBinderProvider` or `[ModelBinder(typeof(...))]`) when default binding isn't enough.

```csharp
// Minimal API custom query/route binding with TryParse
public readonly record struct OrderNumber(string Value)
{
    public static bool TryParse(string? input, out OrderNumber result)
    {
        if (!string.IsNullOrWhiteSpace(input) && input.StartsWith("ORD-"))
        {
            result = new OrderNumber(input);
            return true;
        }

        result = default;
        return false;
    }
}

app.MapGet("/api/orders/{number}", (OrderNumber number) => TypedResults.Ok(number.Value));
```

---

## 3. Input Validation

There are three levels of validation in a backend API:

| Level | Example | Typical HTTP Status |
|---|---|---|
| **Syntax / Format** | Invalid JSON syntax, `"abc"` passed for `int` | `400 Bad Request` |
| **Input / Structural** | Missing email, negative quantity, string too long | `400 Bad Request` (`ValidationProblemDetails`) |
| **Business / Domain** | Insufficient balance, duplicate email, order already shipped | `409 Conflict` / `422 Unprocessable Entity` / `400` |

### Option A: DataAnnotations

Built into .NET (`System.ComponentModel.DataAnnotations`):

```csharp
public sealed class CreateOrderRequest
{
    [Required]
    public Guid CustomerId { get; init; }

    [Required, MinLength(1), MaxLength(100)]
    public List<OrderItemRequest> Items { get; init; } = [];

    [StringLength(500)]
    public string? Notes { get; init; }
}
```

For cross-field rules (e.g., `EndDate > StartDate`), implement `IValidatableObject`:

```csharp
public sealed class DateRangeRequest : IValidatableObject
{
    public DateOnly StartDate { get; init; }
    public DateOnly EndDate { get; init; }

    public IEnumerable<ValidationResult> Validate(ValidationContext context)
    {
        if (EndDate < StartDate)
            yield return new ValidationResult(
                "EndDate must be on or after StartDate.",
                [nameof(EndDate)]);
    }
}
```

Behavior difference:
- **Controllers (`[ApiController]`):** DataAnnotations run **automatically**; invalid requests return `400 Bad Request` with `ValidationProblemDetails` before your action runs.
- **Minimal APIs:** DataAnnotations were **not** automatic in .NET 8/9 — you used an endpoint filter or FluentValidation. In **.NET 10+**, built-in DataAnnotations validation is available via `builder.Services.AddValidation()`.

### Option B: FluentValidation

FluentValidation keeps validation rules decoupled from DTOs, is easy to unit test, and supports rich conditional rules:

```csharp
public sealed class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.CustomerId).NotEmpty();
        RuleFor(x => x.Items).NotEmpty().Must(items => items.Count <= 100)
            .WithMessage("An order cannot contain more than 100 items.");
        RuleFor(x => x.Notes).MaximumLength(500);
    }
}
```

In Minimal APIs, plug it in cleanly with an `IEndpointFilter`:

```csharp
public sealed class ValidationFilter<T>(IValidator<T> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var argument = context.Arguments.OfType<T>().FirstOrDefault();
        if (argument is null)
            return TypedResults.Problem("Request payload is missing.", statusCode: 400);

        var result = await validator.ValidateAsync(argument, context.HttpContext.RequestAborted);
        if (!result.IsValid)
            return TypedResults.ValidationProblem(result.ToDictionary());

        return await next(context);
    }
}

// Usage
app.MapPost("/api/orders", CreateOrder)
   .AddEndpointFilter<ValidationFilter<CreateOrderRequest>>();
```

### Standard Error Response (`ValidationProblemDetails`)

Always return field-level errors using RFC 9457 **`ValidationProblemDetails`** instead of ad-hoc JSON shapes:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "CustomerId": ["The CustomerId field is required."],
    "Items": ["An order cannot contain more than 100 items."]
  },
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00"
}
```

> Tip: To customize the automatic `400` response in Controllers, configure `ApiBehaviorOptions.InvalidModelStateResponseFactory` rather than scattering `if (!ModelState.IsValid)` checks in every action.

---

## 4. JSON Serialization (`System.Text.Json`)

ASP.NET Core uses **`System.Text.Json`** by default — designed for high throughput, low memory allocation, and direct UTF-8 processing.

### Critical Gotcha: Controllers vs Minimal APIs Have Separate Options!

Configuring JSON for Controllers does **not** automatically affect Minimal APIs (and vice versa):

```csharp
// For Controllers (MVC)
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
        options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
    });

// For Minimal APIs (and Results.* / TypedResults.*)
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    options.SerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
    options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
```

> If you use both Controllers and Minimal APIs in the same app, extract a shared helper method to configure both identically.

### Key `JsonSerializerOptions` Settings

ASP.NET Core applies `JsonSerializerDefaults.Web` automatically:
- `PropertyNamingPolicy = JsonNamingPolicy.CamelCase`
- `PropertyNameCaseInsensitive = true`
- `NumberHandling = JsonNumberHandling.AllowReadingFromString`

Other settings you'll frequently configure:

| Option | Effect | Notes |
|---|---|---|
| `DefaultIgnoreCondition = WhenWritingNull` | Omits `null` properties from JSON responses | Smaller payloads; verify clients handle omitted vs `null` fields |
| `Converters.Add(new JsonStringEnumConverter())` | Serializes enums as `"Pending"` instead of `0` | Much safer for API evolution (reordering enum values won't break clients) |
| `UnmappedMemberHandling = Disallow` | Rejects unknown JSON fields with `400` (.NET 8+) | Strict contract checking; can break forward compatibility if overused |
| `ReferenceHandler = IgnoreCycles` | Prevents crash on circular object graphs | Last-resort crutch — prefer mapping to acyclic DTOs |
| `WriteIndented = true` | Pretty-prints JSON | Only for debugging/Development; wastes bandwidth in production |

### Required Properties (`required` vs `[JsonRequired]` vs `[Required]`)

| Mechanism | Checked By | What Happens If Omitted in JSON |
|---|---|---|
| C# `required` keyword | Compiler + `System.Text.Json` | Deserialization throws → `400 Bad Request` |
| `[JsonRequired]` | `System.Text.Json` | Deserialization throws → `400 Bad Request` |
| `[Required]` | Model Validation (DataAnnotations) | Deserializes as default/`null`, then validation adds error to `errors` dictionary |

### Custom `JsonConverter<T>`

Use custom converters when a type needs a specific wire format:

```csharp
public sealed class TrimmedStringConverter : JsonConverter<string>
{
    public override string? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
        => reader.GetString()?.Trim();

    public override void Write(Utf8JsonWriter writer, string value, JsonSerializerOptions options)
        => writer.WriteStringValue(value);
}
```

### Polymorphic JSON (.NET 7+)

```csharp
[JsonPolymorphic(TypeDiscriminatorPropertyName = "type")]
[JsonDerivedType(typeof(CardPayment), "card")]
[JsonDerivedType(typeof(BankTransferPayment), "bank")]
public abstract record PaymentMethod;
```

### Source Generation (Performance & Native AOT)

By default, `System.Text.Json` uses **reflection** at runtime to inspect types. With **source generation**, serialization code is generated at compile time — faster startup, lower memory, and required for **Native AOT**:

```csharp
[JsonSerializable(typeof(OrderDto))]
[JsonSerializable(typeof(CreateOrderRequest))]
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
public partial class AppJsonSerializerContext : JsonSerializerContext;

// Register for Minimal APIs
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonSerializerContext.Default);
});
```

### Content Negotiation Note

- **Controllers** support full HTTP content negotiation (`Accept` / `Content-Type`) via input/output formatters (e.g., adding XML with `AddXmlSerializerFormatters()`).
- **Minimal APIs** are JSON-centric by default; non-JSON responses are returned explicitly (e.g., `TypedResults.Text(...)`, `TypedResults.File(...)`, or custom `IResult`).

---

## 5. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Calling `AddJsonOptions()` and expecting Minimal APIs to pick it up | Minimal APIs keep default JSON settings (e.g., enums stay numeric) | Configure `ConfigureHttpJsonOptions()` for Minimal APIs (or share a helper for both) |
| Binding JSON directly to EF Core entity classes | Over-posting vulnerability & unintended DB changes | Always bind to dedicated Request DTOs |
| Assuming Minimal APIs auto-validate DataAnnotations on .NET 8/9 | Invalid DTOs pass straight into handlers | Add an endpoint filter (or FluentValidation), or use `AddValidation()` on .NET 10+ |
| Returning `ReferenceHandler.IgnoreCycles` to hide EF navigation cycles | Bloated payloads, leaked schema/sensitive fields | Project queries into explicit Response DTOs |
| Serializing enums as integers (`0`, `1`, `2`) in public APIs | Confusing payloads; reordering breaks clients | Use `JsonStringEnumConverter` (or string constants) |
| Turning on `UnmappedMemberHandling.Disallow` blindly | Breaks clients sending newer optional fields during rolling upgrades | Keep default `Skip` unless strict rejection is required |
| Leaving non-nullable `string Notes` when the field is optional | Unexpected `400` validation errors from implicit `[Required]` | Mark optional properties as nullable (`string? Notes`) |
| Putting two `[FromBody]` parameters on one endpoint | Runtime error (`InvalidOperationException`) | Combine them into a single request DTO |

---

## 6. Summary

- **Model binding** maps route, query, header, form, and body data into typed parameters — always bind to **DTOs**, never directly to database entities.
- **Validation** catches structural errors at the HTTP boundary and returns **RFC 9457 `ValidationProblemDetails`**. Controllers auto-validate DataAnnotations via `[ApiController]`; Minimal APIs use endpoint filters, FluentValidation, or `.NET 10` `AddValidation()`.
- **`System.Text.Json`** powers serialization — remember that **Controllers (`AddJsonOptions`)** and **Minimal APIs (`ConfigureHttpJsonOptions`)** are configured separately.
- Use **string enums**, **acyclic DTOs**, and **source generation (`JsonSerializerContext`)** when targeting high throughput or Native AOT.

---

## References

- [Microsoft Learn — Model Binding in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/model-binding)
- [Microsoft Learn — Parameter Binding in Minimal APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/parameter-binding)
- [Microsoft Learn — Model Validation in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/validation)
- [Microsoft Learn — System.Text.Json overview & Source Generation](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/overview)
- [Microsoft Learn — Configure JSON options in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/web-api/json)
