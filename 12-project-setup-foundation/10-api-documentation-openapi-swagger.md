# API Documentation (OpenAPI / Swagger)

## 1. Setup in .NET 9+ (Built-In OpenAPI)

```bash
dotnet add src/MyApp.Api package Microsoft.AspNetCore.OpenApi
dotnet add src/MyApp.Api package Scalar.AspNetCore   # modern interactive UI (optional)
```

*(Alternatively, `Swashbuckle.AspNetCore` is widely used for classic Swagger UI.)*

```csharp
// Program.cs
builder.Services.AddOpenApi("v1", options =>
{
    options.AddDocumentTransformer((doc, ctx, ct) =>
    {
        doc.Info.Title = "MyApp API";
        doc.Info.Version = "v1";
        return Task.CompletedTask;
    });
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();                 // serves /openapi/v1.json
    app.MapScalarApiReference();      // serves /scalar/v1
}
```

---

## 2. Adding Bearer Auth to the OpenAPI Spec

Using a document transformer, declare JWT Bearer auth so the UI displays an "Authorize" button (full OpenAPI concepts are covered in *API Contracts & OpenAPI Specification*):

```csharp
options.AddDocumentTransformer((doc, ctx, ct) =>
{
    doc.Components ??= new();
    doc.Components.SecuritySchemes["Bearer"] = new OpenApiSecurityScheme
    {
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT"
    };
    return Task.CompletedTask;
});
```

---

## 3. Enriching Endpoint Metadata

```csharp
// Minimal API
app.MapPost("/v1/orders", CreateOrder)
    .WithName("CreateOrder")
    .WithSummary("Create a new order")
    .WithTags("Orders")
    .Produces<OrderResponse>(StatusCodes.Status201Created)
    .ProducesValidationProblem()
    .ProducesProblem(StatusCodes.Status409Conflict);
```

Enable XML doc comments in `MyApp.Api.csproj` when using Controllers so `/// <summary>` text appears automatically:

```xml
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <NoWarn>$(NoWarn);1591</NoWarn>
</PropertyGroup>
```

---

## 4. Production & CI Tips

- **Protect or disable** the interactive UI in `Production` for internal APIs.
- With **API versioning**, register one document per version (`/openapi/v1.json`, `/openapi/v2.json`).
- Generate `openapi.json` at **build time** (via `Microsoft.Extensions.ApiDescription.Server`) so CI can lint (Spectral) and diff (`oasdiff`) every PR.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Leaving Swagger/Scalar wide open in production by accident | Gate with `IsDevelopment()` or require auth |
| Endpoints missing `Produces` / `ProducesProblem` metadata | Document success and error responses explicitly |
| Exposing internal/admin endpoints in public specs | Use `[ApiExplorerSettings(IgnoreApi = true)]` / `.ExcludeFromDescription()` |
| Using only untyped `IResult` returns | Return `TypedResults` so schemas are inferred accurately |
