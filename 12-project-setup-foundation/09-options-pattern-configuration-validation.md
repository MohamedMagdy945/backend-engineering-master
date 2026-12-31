# Options Pattern & Configuration Validation

## 1. Why Use the Options Pattern?

Never sprinkle raw `configuration["Jwt:Secret"]` strings across the codebase — bind sections to **strongly typed classes** and **fail fast at startup** if something is missing or invalid.

---

## 2. Define a Strongly Typed Options Class

```csharp
public sealed class JwtOptions
{
    public const string SectionName = "Jwt";

    [Required, MinLength(1)]
    public required string Issuer { get; init; }

    [Required, MinLength(1)]
    public required string Audience { get; init; }

    [Required, MinLength(32)]
    public required string SecretKey { get; init; }

    [Range(1, 1440)]
    public int AccessTokenMinutes { get; init; } = 15;
}
```

Matching `appsettings.json`:

```json
{
  "Jwt": {
    "Issuer": "https://api.example.com",
    "Audience": "https://app.example.com",
    "AccessTokenMinutes": 15
  }
}
```

*(Supply `Jwt:SecretKey` via User Secrets locally or env var `Jwt__SecretKey` in production.)*

---

## 3. Bind & Validate on Startup

```csharp
builder.Services
    .AddOptions<JwtOptions>()
    .BindConfiguration(JwtOptions.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();   // crashes immediately on boot if invalid!
```

For cross-field rules that DataAnnotations can't express, add `.Validate(...)` or implement `IValidateOptions<T>`:

```csharp
builder.Services
    .AddOptions<CorsOptions>()
    .BindConfiguration("Cors")
    .Validate(o => o.AllowedOrigins.Length > 0, "At least one CORS origin is required.")
    .ValidateOnStart();
```

---

## 4. `IOptions` vs. `IOptionsSnapshot` vs. `IOptionsMonitor`

| Interface | Lifetime | Picks Up File Reloads? | Use For |
|---|---|---|---|
| `IOptions<T>` | Singleton | No | Static startup settings (JWT, DB, SMTP) |
| `IOptionsSnapshot<T>` | Scoped | Yes (per request) | Request-scoped settings that may change |
| `IOptionsMonitor<T>` | Singleton | Yes (live + `OnChange`) | Singletons / background services needing live reload |

```csharp
public sealed class TokenService(IOptions<JwtOptions> options)
{
    private readonly JwtOptions _jwt = options.Value;
}
```

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Reading `IConfiguration["Key"]` inside services | Bind to typed `Options` and inject `IOptions<T>` |
| Omitting `.ValidateOnStart()` | Invalid config won't fail until a user hits that code path |
| Injecting `IOptionsSnapshot<T>` into a Singleton | Throws scoped-in-singleton error — use `IOptionsMonitor<T>` |
| Putting secrets inside `appsettings.json` | Provide them via User Secrets / env vars / Key Vault |
| Weak default values like `SecretKey = "dev-secret"` | Make secrets `required` with no unsafe fallback |
