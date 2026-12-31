# Authentication & Authorization Setup

## 1. Two Separate Steps

```text
Request ──► UseAuthentication() ──► "Who are you?"   (populates HttpContext.User)
        ──► UseAuthorization()  ──► "Are you allowed?" (evaluates roles/policies)
        ──► Endpoint
```

*(This note covers initial project wiring; concepts and crypto live in `17-security-identity/`.)*

---

## 2. Package (`Api` Project)

```bash
dotnet add src/MyApp.Api package Microsoft.AspNetCore.Authentication.JwtBearer
```

---

## 3. JWT Bearer Registration

```csharp
var jwt = builder.Configuration.GetSection("Jwt").Get<JwtOptions>()
    ?? throw new InvalidOperationException("Jwt configuration is missing.");

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.MapInboundClaims = false; // keep standard JWT names ("sub", "role")
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = jwt.Issuer,
            ValidateAudience = true,
            ValidAudience = jwt.Audience,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.SecretKey)),
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30) // default is 5 minutes!
        };
    });
```

---

## 4. Authorization Policies (Fail Closed)

```csharp
builder.Services.AddAuthorizationBuilder()
    // Optional: require auth on EVERY endpoint unless marked [AllowAnonymous]
    .SetFallbackPolicy(new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build())
    .AddPolicy("AdminOnly", policy =>
        policy.RequireRole("admin"))
    .AddPolicy("CanManageOrders", policy =>
        policy.RequireClaim("permission", "orders:write"));
```

Pipeline order in `Program.cs`:

```csharp
app.UseAuthentication(); // FIRST
app.UseAuthorization();  // SECOND
```

Usage:

```csharp
// Minimal API
app.MapGet("/v1/orders", GetOrders).RequireAuthorization("CanManageOrders");
app.MapPost("/v1/auth/login", Login).AllowAnonymous();

// Controller
[Authorize(Policy = "AdminOnly")]
[HttpDelete("{id:guid}")]
public async Task<IActionResult> Delete(Guid id) => ...
```

---

## 5. `ICurrentUser` Abstraction

Keep `HttpContext` out of `Application`/`Domain` layers by wrapping claims behind a small interface:

```csharp
// Application
public interface ICurrentUser
{
    Guid? UserId { get; }
    bool IsAuthenticated { get; }
}

// Api
internal sealed class HttpCurrentUser(IHttpContextAccessor accessor) : ICurrentUser
{
    public Guid? UserId =>
        Guid.TryParse(accessor.HttpContext?.User.FindFirstValue("sub"), out var id)
            ? id
            : null;

    public bool IsAuthenticated =>
        accessor.HttpContext?.User.Identity?.IsAuthenticated is true;
}
```

Register `builder.Services.AddHttpContextAccessor();` and `builder.Services.AddScoped<ICurrentUser, HttpCurrentUser>();`.

---

## 6. Common Mistakes

| Mistake | Fix |
|---|---|
| `UseAuthorization()` before `UseAuthentication()` | Always call `UseAuthentication()` first |
| Leaving default 5-minute `ClockSkew` | Lower to 0–30 seconds |
| Forgetting `MapInboundClaims = false` | Claim `"sub"` gets remapped to long URI names |
| Relying only on `[Authorize(Roles = ...)]` for ownership | Also check resource ownership in the handler |
| Forgetting to mark new endpoints `[Authorize]` | Set a `FallbackPolicy` so endpoints fail closed |
