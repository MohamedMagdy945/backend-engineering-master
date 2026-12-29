# Hosting Model & Kestrel (WebApplication, Forwarded Headers)

## 1. What Is the Hosting Model?

Every ASP.NET Core application needs a **host** and a **web server** before it can handle a single HTTP request:

- The **host** manages the application lifecycle: configuration, logging, dependency injection (DI), environment settings, background services, and graceful shutdown.
- The **web server** opens network sockets, parses raw TCP/QUIC bytes into HTTP requests, passes them into your ASP.NET Core pipeline as an `HttpContext`, and writes HTTP responses back onto the wire.

```text
Client (Browser / Mobile / Service)
            │
            │  HTTP/1.1, HTTP/2, HTTP/3 (TCP / TLS / QUIC)
            ▼
   ┌─────────────────┐
   │  Reverse Proxy  │  (Nginx, YARP, Caddy, ALB, IIS Out-of-Process)
   └────────┬────────┘
            │  Forwarded HTTP + X-Forwarded-* headers
            ▼
   ┌─────────────────┐
   │     Kestrel     │  ← ASP.NET Core's built-in web server
   └────────┬────────┘
            │  HttpContext
            ▼
   ┌─────────────────┐
   │ Middleware &    │  ← Your ASP.NET Core app
   │ Endpoints       │
   └─────────────────┘
```

In ASP.NET Core, both the host and the server are wired together through **`WebApplication`** (the minimal hosting model introduced in .NET 6 and the standard in modern .NET).

---

## 2. `WebApplication` & the Two-Phase Startup

An ASP.NET Core app starts in **two distinct phases**:

1. **Build phase (`builder`)** — configure the host, logging, configuration sources, Kestrel, and register services in the DI container.
2. **Run phase (`app`)** — configure the HTTP middleware pipeline, map endpoints, and start listening for requests.

```csharp
var builder = WebApplication.CreateBuilder(args);

// Phase 1: Register services & configure the host
builder.Services.AddControllers();
builder.Services.AddProblemDetails();

var app = builder.Build();

// Phase 2: Configure the HTTP request pipeline
app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### What `WebApplication.CreateBuilder(args)` Sets Up Automatically

| Concern | Default Setup |
|---|---|
| **Server** | Kestrel configured from the `"Kestrel"` config section and environment variables |
| **Configuration** | `appsettings.json`, `appsettings.{Environment}.json`, User Secrets (in Development), environment variables, command-line args |
| **Logging** | Console, Debug, EventSource (and EventLog on Windows) |
| **DI Container** | `Microsoft.Extensions.DependencyInjection` with scope validation and `ValidateOnBuild` enabled in Development |
| **Environment** | Reads `ASPNETCORE_ENVIRONMENT` (falls back to `DOTNET_ENVIRONMENT`, then `Production`) |
| **Hosting** | Registers `IHostApplicationLifetime`, content root, web root (`wwwroot`), and IIS integration |

### Builder Variants

| Method | Purpose |
|---|---|
| `WebApplication.CreateBuilder(args)` | Standard full-featured default for most Web APIs and web apps |
| `WebApplication.CreateSlimBuilder(args)` | Lightweight defaults tuned for Native AOT and lower startup/memory overhead (no IIS/EventLog/HTTPS by default) |
| `WebApplication.CreateEmptyBuilder(options)` | Bare-bones host where you explicitly opt in to every feature (Kestrel, routing, config, etc.) |

> Notice: `builder.Build()` locks the DI container (`IServiceCollection`). You cannot register new services after calling `builder.Build()`.

---

## 3. Environments & URLs

ASP.NET Core uses the environment name to toggle behavior (error details, config files, DI validation):

- `Development` — local dev; loads `appsettings.Development.json` and User Secrets
- `Staging` — pre-production mirror
- `Production` — default if unset; safe defaults, no developer exception page

How listening URLs are resolved (highest to lowest precedence):

1. Explicit `ConfigureKestrel(options => options.Listen(...))`
2. `UseUrls(...)` or `--urls` CLI flag
3. `ASPNETCORE_URLS` (or `ASPNETCORE_HTTP_PORTS` / `ASPNETCORE_HTTPS_PORTS`) environment variables
4. `"Kestrel": { "Endpoints": ... }` in `appsettings.json`
5. `Properties/launchSettings.json` *(used only by `dotnet run` / IDEs in local dev — never published)*

```csharp
// Example: check environment safely
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}
```

---

## 4. Kestrel (The Built-In Web Server)

**Kestrel** is ASP.NET Core's cross-platform, high-performance web server built on top of managed socket I/O and `System.IO.Pipelines`.

### Key Capabilities

- Supports **HTTP/1.1**, **HTTP/2**, and **HTTP/3** (over QUIC)
- Runs on **Linux, Windows, and macOS**
- Handles **TLS/HTTPS** directly (or sits behind a TLS-terminating reverse proxy)
- Exposes **limits and timeouts** to protect the process from slow/oversized requests

### Configuring Kestrel in Code vs Configuration

In `Program.cs`:

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    // Hide the "Server: Kestrel" response header
    options.AddServerHeader = false;

    // Request & connection limits
    options.Limits.MaxRequestBodySize = 10 * 1024 * 1024; // 10 MB (default is 30_000_000 bytes ≈ 28.6 MiB)
    options.Limits.MaxConcurrentConnections = 1_000;
    options.Limits.KeepAliveTimeout = TimeSpan.FromMinutes(2);
    options.Limits.RequestHeadersTimeout = TimeSpan.FromSeconds(30);

    // Explicit endpoint binding
    options.ListenAnyIP(8080);
});
```

In `appsettings.json`:

```json
{
  "Kestrel": {
    "AddServerHeader": false,
    "Endpoints": {
      "Http": {
        "Url": "http://0.0.0.0:8080",
        "Protocols": "Http1AndHttp2"
      }
    },
    "Limits": {
      "MaxRequestBodySize": 10485760,
      "KeepAliveTimeout": "00:02:00"
    }
  }
}
```

### Notable Defaults to Know

| Setting | Default | Why It Matters |
|---|---|---|
| `MaxRequestBodySize` | `30_000_000` bytes (~28.6 MiB) | Larger file uploads fail with `413 Payload Too Large` unless raised |
| `MaxRequestHeadersTotalSize` | `32 KB` | Huge cookies or JWTs can trigger `431 Request Header Fields Too Large` |
| `KeepAliveTimeout` | `130 s` | Keep aligned with your reverse proxy / load balancer idle timeout |
| `RequestHeadersTimeout` | `30 s` | Protects against slowloris-style stalled header sends |
| `MinRequestBodyDataRate` | `240 bytes/s` (5s grace) | Drops clients trickling request bodies too slowly |
| `AddServerHeader` | `true` | Adds `Server: Kestrel`; commonly disabled in hardened APIs |

> Tip: When running behind a reverse proxy (like Nginx or an ALB), align `KeepAliveTimeout` so Kestrel's timeout is slightly **longer** than the proxy's upstream keep-alive timeout. Otherwise the proxy may reuse a connection Kestrel just closed, causing intermittent `502 Bad Gateway` errors.

---

## 5. Hosting Deployments: Direct vs Reverse Proxy vs IIS

| Deployment Model | How It Works | When to Use |
|---|---|---|
| **Kestrel directly (edge)** | Kestrel binds directly to port 80/443 and terminates TLS | Simple containers/services when an external cloud LB already handles DDoS/WAF, or internal-only APIs |
| **Reverse proxy → Kestrel** | Nginx / Caddy / HAProxy / YARP / ALB terminates TLS and forwards to Kestrel | **Most production Linux & container deployments** — centralizes TLS, routing, rate limits, buffering, and static edge caching |
| **IIS In-Process (Windows)** | App runs inside `w3wp.exe` using `IISHttpServer` instead of Kestrel | Windows Server / IIS environments needing lowest intra-host overhead |
| **IIS Out-of-Process (Windows)** | IIS proxies via ANCM to a separate Kestrel process | Windows/IIS when process isolation or Kestrel-specific features are required |

```text
IIS In-Process:     Client ──► IIS (w3wp.exe + IISHttpServer + App)
IIS Out-of-Process: Client ──► IIS (ANCM) ──► dotnet.exe (Kestrel + App)
Linux / Docker:     Client ──► Nginx / ALB ──► dotnet (Kestrel + App)
```

---

## 6. Forwarded Headers (Behind a Reverse Proxy)

### The Problem

When a reverse proxy terminates HTTPS and forwards plain HTTP to Kestrel:

```text
Client (IP: 203.0.113.42)
   │  HTTPS GET https://api.example.com/login
   ▼
Reverse Proxy (IP: 10.0.1.5)
   │  HTTP  GET http://10.0.1.10:8080/login
   │  X-Forwarded-For: 203.0.113.42
   │  X-Forwarded-Proto: https
   │  X-Forwarded-Host: api.example.com
   ▼
Kestrel (IP: 10.0.1.10)
```

Without Forwarded Headers middleware, ASP.NET Core sees the **proxy connection**, not the real client:

| Property | Without `UseForwardedHeaders` | With `UseForwardedHeaders` |
|---|---|---|
| `HttpContext.Connection.RemoteIpAddress` | `10.0.1.5` (proxy IP) | `203.0.113.42` (real client IP) |
| `HttpContext.Request.Scheme` | `http` | `https` |
| `HttpContext.Request.Host` | `10.0.1.10:8080` | `api.example.com` |

Getting these wrong breaks:

- **HTTPS redirection** (causes infinite redirect loops)
- **Rate limiting by IP** (every user shares the proxy's bucket)
- **OAuth / OpenID Connect redirect URIs** (generated with `http://` instead of `https://`)
- **Audit logs & geolocation** (always logs the proxy IP)
- **Secure cookies & HSTS checks** (`Request.IsHttps` is `false`)

### Configuring `ForwardedHeadersMiddleware`

```csharp
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders =
        ForwardedHeaders.XForwardedFor |
        ForwardedHeaders.XForwardedProto |
        ForwardedHeaders.XForwardedHost;

    // Default is 1 (one proxy hop). Increase only if you have multiple trusted proxies (e.g., CDN -> LB -> Nginx).
    options.ForwardLimit = 1;

    // Trust only your known reverse proxy IP(s) or subnet(s)
    options.KnownProxies.Add(IPAddress.Parse("10.0.1.5"));
    // Or trust an internal CIDR range (e.g., Docker / VPC subnet):
    // options.KnownIPNetworks.Add(new System.Net.IPNetwork(IPAddress.Parse("10.0.0.0"), 8));
    // Note: on .NET 9 and earlier, use options.KnownNetworks.Add(new IPNetwork(...)) from Microsoft.AspNetCore.HttpOverrides
});

var app = builder.Build();

// MUST run BEFORE middleware that depends on scheme, host, or client IP
app.UseForwardedHeaders();

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();
app.MapControllers();

app.Run();
```

### Security Warning: Never Blindly Trust Everyone

By default, ASP.NET Core only trusts forwarded headers coming from **loopback** (`127.0.0.1` / `::1`).

- If you run in Docker/Kubernetes where the proxy has a private IP, add that proxy's IP/subnet to `KnownProxies` / `KnownIPNetworks`.
- Calling `options.KnownProxies.Clear()` and `options.KnownIPNetworks.Clear()` makes the app trust `X-Forwarded-*` from **any** caller. If an attacker can reach Kestrel directly (bypassing the proxy), they can spoof their IP address to bypass rate limiting or IP allowlists, and spoof `X-Forwarded-Host` for phishing/password-reset poisoning.
- Also configure `AllowedHosts` in `appsettings.json` (`HostFilteringOptions`) and/or `ForwardedHeadersOptions.AllowedHosts` so unexpected `Host` headers are rejected.

### Ordering Rule

```text
Incoming Request
      │
      ▼
1. UseForwardedHeaders()        ← Rewrites RemoteIpAddress, Scheme, Host first
      │
      ▼
2. UseExceptionHandler()        ← Logs/handles errors with the real client info
      │
      ▼
3. UseHsts() / UseHttpsRedirection()
      │
      ▼
4. UseRateLimiter()             ← Limits real client IPs, not the proxy
      │
      ▼
5. UseAuthentication() / UseAuthorization()
      │
      ▼
6. MapControllers() / MapGet()
```

### Container / Platform Shortcut

On platforms like Azure App Service or behind a proxy on the same host, setting the environment variable `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` automatically registers `UseForwardedHeaders()` with `XForwardedFor | XForwardedProto`. Note that this does **not** configure `KnownProxies` for arbitrary remote subnets, and it is still recommended to configure `ForwardedHeadersOptions` explicitly in production.

---

## 7. Graceful Shutdown & Host Lifetime

When a container orchestrator (Docker, Kubernetes) or `systemd` stops your service, it sends `SIGTERM` (instead of immediately killing the process):

1. Kestrel stops accepting **new** connections.
2. In-flight HTTP requests are given time to finish.
3. Hosted services (`IHostedService` / `BackgroundService`) have `StopAsync` called.
4. Once `HostOptions.ShutdownTimeout` (default **30 seconds**) expires, remaining work is forcefully aborted.

```csharp
builder.Services.Configure<HostOptions>(options =>
{
    options.ShutdownTimeout = TimeSpan.FromSeconds(15);
});
```

You can also hook into lifecycle events via `IHostApplicationLifetime` (`ApplicationStarted`, `ApplicationStopping`, `ApplicationStopped`).

---

## 8. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Putting `UseForwardedHeaders()` after `UseHttpsRedirection()` or `UseRateLimiter()` | Redirect loops, wrong IP in rate limiter/logs | Place `UseForwardedHeaders()` at the very top of the pipeline |
| Clearing `KnownProxies` & `KnownIPNetworks` on a publicly reachable app | IP & Host header spoofing | Restrict to explicit proxy IPs / private CIDR subnets |
| Ignoring `ForwardLimit` behind CDN → Load Balancer → Nginx | Reads the wrong hop's IP | Match `ForwardLimit` to the exact number of trusted proxies |
| Kestrel `KeepAliveTimeout` shorter than proxy timeout | Random `502 Bad Gateway` under load | Keep Kestrel's keep-alive slightly longer than the proxy's |
| Relying on `launchSettings.json` in production | File is not used after publish; unexpected port binding | Configure URLs via `ASPNETCORE_URLS` or `"Kestrel"` config |
| Leaving default `MaxRequestBodySize` for large uploads | Unexpected `413` errors | Raise selectively on upload endpoints (`[RequestSizeLimit]`) rather than globally |

---

## 9. Summary

- **`WebApplication`** unifies host setup (config, DI, logging, lifecycle) and the HTTP pipeline in a two-phase startup: `builder` (register) → `Build()` → `app` (middleware & endpoints).
- **Kestrel** is ASP.NET Core's cross-platform, high-performance HTTP/1.1, HTTP/2, and HTTP/3 server with configurable endpoints, TLS, timeouts, and body/connection limits.
- In production, Kestrel typically runs **behind a reverse proxy** (Nginx, YARP, ALB, Caddy) — or under **IIS** on Windows.
- **`UseForwardedHeaders()`** must run first in the pipeline so the app sees the real client IP, scheme, and host, while trusting **only known proxy IPs/subnets**.
- Plan for **graceful shutdown** (`ShutdownTimeout`) and align keep-alive timeouts with your reverse proxy to prevent dropped requests during deploys and traffic spikes.

---

## References

- [Microsoft Learn — ASP.NET Core Fundamentals & WebApplication](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/)
- [Microsoft Learn — Kestrel Web Server Implementation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel)
- [Microsoft Learn — Configure ASP.NET Core to Work with Proxy Servers and Load Balancers](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer)
- [Microsoft Learn — ASP.NET Core Hosting and Deployment](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/)
