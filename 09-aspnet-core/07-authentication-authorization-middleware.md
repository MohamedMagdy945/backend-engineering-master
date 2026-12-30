# Authentication & Authorization Middleware (Schemes & Policies)

## 1. Authentication vs Authorization

ASP.NET Core separates identity verification from access control into two distinct middleware stages:

| Stage | Question | Middleware | Result on Failure |
|---|---|---|---|
| **Authentication (AuthN)** | *"Who are you?"* | `UseAuthentication()` | Leaves `User` anonymous (or **`401 Unauthorized`** on challenge) |
| **Authorization (AuthZ)** | *"Are you allowed to do this?"* | `UseAuthorization()` | **`403 Forbidden`** (authenticated, lacks permission) or **`401`** (unauthenticated) |

```text
Incoming Request
       │
       ▼
  UseRouting()           ← matches Endpoint & reads [Authorize] / [AllowAnonymous]
       │
       ▼
  UseCors()              ← allows preflight OPTIONS before auth runs
       │
       ▼
  UseAuthentication()    ← invokes Auth Scheme Handler → populates HttpContext.User
       │
       ▼
  UseAuthorization()     ← evaluates Policies / Roles / Requirements against User
       │
       ▼
  Endpoint Handler
```

> Middleware Order Rule: `UseAuthentication()` **must** run before `UseAuthorization()`, and both must run after routing (explicit or implicit `WebApplication` routing) and **before** endpoints execute.

---

## 2. Authentication Schemes & Handlers

A **scheme** is a named configuration that knows how to extract and validate credentials (for example, `Bearer` JWTs or encrypted cookies).

### Common Built-In Schemes

| Scheme | Constant | Typical Use |
|---|---|---|
| **JWT Bearer** | `JwtBearerDefaults.AuthenticationScheme` (`"Bearer"`) | Stateless APIs, SPAs, mobile apps, service-to-service |
| **Cookies** | `CookieAuthenticationDefaults.AuthenticationScheme` (`"Cookies"`) | Server-rendered web apps, BFF (Backend-for-Frontend) |
| **OpenID Connect** | `OpenIdConnectDefaults.AuthenticationScheme` | Interactive login with external IdPs (Entra ID, Keycloak, Auth0) |

### Configuring JWT Bearer Authentication

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // Keep original JWT claim names like "sub", "role", "email" (optional)
        options.MapInboundClaims = false;

        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],

            ValidateAudience = true,
            ValidAudience = builder.Configuration["Jwt:Audience"],

            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30), // default is 5 minutes!

            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:SigningKey"]!)),

            NameClaimType = "sub",
            RoleClaimType = "role"
        };
    });

builder.Services.AddAuthorization();
```

> Watch out for `ClockSkew`: The default `TokenValidationParameters.ClockSkew` is **5 minutes**, meaning expired tokens remain accepted for 5 extra minutes unless you lower it (e.g., `TimeSpan.FromSeconds(30)` or `TimeSpan.Zero`).

### Multiple Schemes & Policy Schemes

An API can support multiple schemes at once (for example, JWT for customers and API keys for partners):

```csharp
builder.Services
    .AddAuthentication(options =>
    {
        options.DefaultScheme = "SmartAuth";
        options.DefaultChallengeScheme = "SmartAuth";
    })
    .AddJwtBearer("Bearer", _ => { /* JWT config */ })
    .AddScheme<ApiKeyOptions, ApiKeyAuthHandler>("ApiKey", _ => { })
    .AddPolicyScheme("SmartAuth", "Bearer or ApiKey", options =>
    {
        options.ForwardDefaultSelector = context =>
            context.Request.Headers.ContainsKey("X-Api-Key")
                ? "ApiKey"
                : "Bearer";
    });
```

Or specify a scheme on an endpoint directly: `[Authorize(AuthenticationSchemes = "ApiKey")]`.

### Custom `AuthenticationHandler<TOptions>`

When built-in schemes don't cover a mechanism (like HMAC signatures or custom API keys), inherit from `AuthenticationHandler<TOptions>`:

```csharp
public sealed class ApiKeyAuthHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue("X-Api-Key", out var providedKey))
            return Task.FromResult(AuthenticateResult.NoResult());

        if (!IsValidKey(providedKey.ToString()))
            return Task.FromResult(AuthenticateResult.Fail("Invalid API key."));

        var claims = new[] { new Claim(ClaimTypes.Name, "PartnerClient") };
        var identity = new ClaimsIdentity(claims, Scheme.Name);
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, Scheme.Name);

        return Task.FromResult(AuthenticateResult.Success(ticket));
    }

    private static bool IsValidKey(string key) => /* constant-time comparison */ false;
}
```

> Return `NoResult()` when the credential isn't present (so another scheme can try or anonymous endpoints can proceed), and `Fail(...)` when a credential *was* provided but is invalid.

---

## 3. `ClaimsPrincipal`, `ClaimsIdentity` & Claims

Once authenticated, `HttpContext.User` holds a **`ClaimsPrincipal`**:

```text
ClaimsPrincipal (HttpContext.User)
   └── ClaimsIdentity (AuthenticationType = "Bearer", IsAuthenticated = true)
          ├── Claim("sub", "u_94812")
          ├── Claim("email", "sara@example.com")
          ├── Claim("role", "Admin")
          └── Claim("tenant_id", "t_01")
```

- `User.Identity?.IsAuthenticated` — whether authentication succeeded.
- `User.FindFirstValue("sub")` — read a claim safely.
- `User.IsInRole("Admin")` — checks the claim matching `RoleClaimType`.
- **`MapInboundClaims`**: By default in `JwtBearerHandler`, JWT claim names like `sub` are remapped to long Microsoft URI types (`ClaimTypes.NameIdentifier`). Set `MapInboundClaims = false` if you want standard JWT claim names consistently across your app.

---

## 4. Authorization: Roles, Claims & Policies

### Applying Authorization

```csharp
// Controllers
[Authorize]                                  // must be authenticated
[Authorize(Roles = "Admin,Support")]         // Admin OR Support
[Authorize(Policy = "CanDeleteOrders")]      // named policy
[AllowAnonymous]                             // explicitly bypasses auth

// Minimal APIs
app.MapDelete("/api/orders/{id:guid}", DeleteOrder)
   .RequireAuthorization("CanDeleteOrders");

app.MapGet("/health/live", () => Results.Ok())
   .AllowAnonymous();
```

### Default Policy vs Fallback Policy

| Policy | Applies To | Typical Use |
|---|---|---|
| **`DefaultPolicy`** | Endpoints with `[Authorize]` / `.RequireAuthorization()` (no policy name) | Require authenticated user (default) |
| **`FallbackPolicy`** | Endpoints with **no** auth metadata at all | Secure-by-default: require login everywhere unless explicitly marked `[AllowAnonymous]` |

```csharp
builder.Services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build())
    .AddPolicy("CanDeleteOrders", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("permission", "orders:delete"))
    .AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));
```

> Watch out: When you set a `FallbackPolicy`, remember to mark login, registration, OpenAPI, and `/health/*` endpoints with `.AllowAnonymous()` so they aren't accidentally blocked with `401`.

### Custom Requirements & Handlers (Policy-Based Auth)

For rules beyond simple roles/claims (e.g., minimum account age, active subscription, tenant isolation), pair an **`IAuthorizationRequirement`** with an **`AuthorizationHandler<TRequirement>`**:

```csharp
public sealed record ActiveTenantRequirement : IAuthorizationRequirement;

public sealed class ActiveTenantHandler : AuthorizationHandler<ActiveTenantRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ActiveTenantRequirement requirement)
    {
        if (context.User.HasClaim("tenant_status", "active"))
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}

// Register
builder.Services.AddSingleton<IAuthorizationHandler, ActiveTenantHandler>();
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("ActiveTenant", p => p.AddRequirements(new ActiveTenantRequirement()));
```

### Resource-Based Authorization (Preventing IDOR)

Policies on attributes run **before** your handler loads data from the database. To verify *"Does this user own order #42?"*, use **`IAuthorizationService`**:

```csharp
public sealed class OrderOwnerHandler : AuthorizationHandler<SameOwnerRequirement, Order>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        SameOwnerRequirement requirement,
        Order resource)
    {
        var userId = context.User.FindFirstValue("sub");
        if (userId == resource.OwnerId.ToString())
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}

// Inside your endpoint after loading `order`
var authResult = await authorizationService.AuthorizeAsync(user, order, "SameOwner");
if (!authResult.Succeeded)
    return TypedResults.Forbid();
```

---

## 5. Returning `ProblemDetails` on `401` / `403`

With `AddProblemDetails()` + `app.UseStatusCodePages()`, empty `401`/`403` challenges automatically format as `application/problem+json`. Avoid revealing sensitive reasons (like *"user exists, wrong password"*) in challenge responses.

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Calling `UseAuthorization()` before `UseAuthentication()` | `HttpContext.User` is always anonymous → every `[Authorize]` returns `401` | Always place `UseAuthentication()` **before** `UseAuthorization()` |
| Leaving `JwtBearer` default `ClockSkew` (5 min) | Expired tokens keep working for 5 extra minutes | Set `ClockSkew` explicitly (e.g., 30s or `Zero`) |
| Checking only `[Authorize]` on `/orders/{id}` | Any logged-in user can read/edit another user's order (IDOR) | Add resource-based authorization or tenant/owner filtering |
| Setting `FallbackPolicy` without `.AllowAnonymous()` on `/health` or `/login` | Health probes and login fail with `401` | Explicitly mark public endpoints with `.AllowAnonymous()` |
| Returning `Fail()` instead of `NoResult()` in a custom handler | Breaks multi-scheme fallback chains | Return `NoResult()` when the scheme's header/cookie is absent |
| Confusing `401` and `403` | Clients/UI can't tell whether to prompt login or show "access denied" | `401` = unauthenticated, `403` = authenticated without permission |
| Putting `UseCors()` after `UseAuthorization()` | Browser preflight `OPTIONS` requests get blocked with `401` | Place `UseCors()` **before** `UseAuthentication()` / `UseAuthorization()` |

---

## 7. Summary

- **`UseAuthentication()`** verifies credentials via **schemes & handlers** and populates `HttpContext.User` (`ClaimsPrincipal`).
- **`UseAuthorization()`** evaluates roles, claims, and **policies** (including custom `IAuthorizationRequirement` handlers) against endpoint metadata.
- Use **`FallbackPolicy`** for secure-by-default APIs, and **`IAuthorizationService`** for **resource-based authorization** to prevent IDOR.
- Keep middleware order strict: `UseRouting()` → `UseCors()` → `UseAuthentication()` → `UseAuthorization()` → endpoints.

---

## References

- [Microsoft Learn — Overview of ASP.NET Core Authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/)
- [Microsoft Learn — Policy-based authorization in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/policies)
- [Microsoft Learn — Resource-based authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resourcebased)
- [Microsoft Learn — Authorize with a specific scheme](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/limitingidentitybyscheme)
