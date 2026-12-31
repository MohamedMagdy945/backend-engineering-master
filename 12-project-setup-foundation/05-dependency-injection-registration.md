# Dependency Injection Registration

## 1. Keep `Program.cs` Clean With Extension Methods

Each layer exposes **one** registration extension method. `Program.cs` only composes them:

```csharp
// Program.cs
builder.Services
    .AddApplication()
    .AddInfrastructure(builder.Configuration)
    .AddApi(builder.Configuration);
```

### `Application/DependencyInjection.cs`

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddValidatorsFromAssembly(typeof(DependencyInjection).Assembly);
        services.AddScoped<IOrderService, OrderService>();
        return services;
    }
}
```

### `Infrastructure/DependencyInjection.cs`

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services, IConfiguration configuration)
    {
        var connectionString = configuration.GetConnectionString("Database")
            ?? throw new InvalidOperationException("Database connection string is missing.");

        services.AddDbContext<AppDbContext>(o => o.UseNpgsql(connectionString));
        services.AddScoped<IAppDbContext>(sp => sp.GetRequiredService<AppDbContext>());
        services.AddSingleton(TimeProvider.System);
        return services;
    }
}
```

---

## 2. Service Lifetimes

| Lifetime | Created | Use For |
|---|---|---|
| `Transient` | Every injection | Stateless, lightweight helpers/validators |
| `Scoped` | Once per HTTP request | `DbContext`, repositories, unit of work, request services |
| `Singleton` | Once per app lifetime | Caches, `TimeProvider`, stateless thread-safe helpers |

```text
Rule: Never inject a shorter lifetime into a longer one (captive dependency).
  Singleton ──► Scoped     ❌ (broken! captured DbContext)
  Scoped    ──► Singleton  ✅
  Scoped    ──► Transient  ✅
```

ASP.NET Core enables **`ValidateScopes`** and **`ValidateOnBuild`** in `Development` automatically — catching captive dependencies and missing registrations at startup. Consider turning them on in CI/Production too:

```csharp
builder.Host.UseDefaultServiceProvider(o =>
{
    o.ValidateScopes = true;
    o.ValidateOnBuild = true;
});
```

---

## 3. Useful Registration Tricks

```csharp
// Don't overwrite if already registered (great for libraries/tests)
services.TryAddScoped<IEmailSender, SmtpEmailSender>();

// Keyed services (.NET 8+) for multiple implementations
services.AddKeyedScoped<IPaymentGateway, StripeGateway>("stripe");
services.AddKeyedScoped<IPaymentGateway, PayPalGateway>("paypal");
```

---

## 4. Common Mistakes

| Mistake | Fix |
|---|---|
| Dumping 150 lines of `AddScoped` inside `Program.cs` | Split into `AddApplication`, `AddInfrastructure`, `AddApi` |
| Injecting `DbContext` (Scoped) into a Singleton | Use `IServiceScopeFactory` or `IDbContextFactory<T>` |
| Using Service Locator (`serviceProvider.GetService<T>()`) in business code | Use constructor injection |
| Creating `new HttpClient()` per call | Use `IHttpClientFactory` |
| Making every class have an `IFoo` interface blindly | Add interfaces only for real boundaries/testability |
