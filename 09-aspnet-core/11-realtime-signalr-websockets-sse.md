# Real-Time Communication (SignalR, WebSockets & SSE)

## 1. Comparing Real-Time Options

Standard HTTP is request/response — the client asks, the server answers. When the server needs to **push updates immediately** (chat, live dashboards, notifications, order tracking), choose the simplest transport that fits:

| Mechanism | Direction | Protocol | Auto-Reconnect | Best For |
|---|---|---|---|---|
| **Short Polling** | Client pulls periodically | HTTP | N/A | Very low-frequency updates; simplest fallback |
| **Server-Sent Events (SSE)** | **Server → Client** (one-way) | HTTP (`text/event-stream`) | **Built-in** (`EventSource`) | Notifications, live feeds, AI token streaming, order status |
| **WebSockets** | **Full-duplex** (two-way) | TCP upgrade (`ws://` / `wss://`) | Manual | Low-level binary/custom protocols, multiplayer games |
| **SignalR** | **Full-duplex** (high-level RPC) | WebSockets (+ SSE / Long Polling fallback) | **Built-in** | Chat, dashboards, collaborative apps in .NET |

```text
Need server → client only? ────────────► SSE (simplest, standard HTTP)
Need two-way in .NET app? ─────────────► SignalR (hubs, groups, auth, fallback)
Need raw binary / custom protocol? ────► WebSockets
```

---

## 2. Server-Sent Events (SSE)

SSE keeps a single standard HTTP response open and streams UTF-8 text events formatted as `data: ...\n\n`.

### .NET 10 Built-In `TypedResults.ServerSentEvents`

```csharp
app.MapGet("/api/notifications/stream", (CancellationToken ct) =>
{
    async IAsyncEnumerable<string> StreamNotifications(
        [EnumeratorCancellation] CancellationToken token)
    {
        while (!token.IsCancellationRequested)
        {
            yield return $"Notification at {DateTimeOffset.UtcNow:O}";
            await Task.Delay(TimeSpan.FromSeconds(5), token);
        }
    }

    return TypedResults.ServerSentEvents(StreamNotifications(ct), eventType: "notification");
});
```

### Manual Streaming (Works on .NET 8 / 9 Too)

```csharp
app.MapGet("/api/orders/{id:guid}/events", async (
    Guid id,
    HttpContext context,
    CancellationToken ct) =>
{
    context.Response.ContentType = "text/event-stream";
    context.Response.Headers.CacheControl = "no-cache";

    await foreach (var status in orderEvents.SubscribeAsync(id, ct))
    {
        await context.Response.WriteAsync($"event: status\n", ct);
        await context.Response.WriteAsync($"data: {status}\n\n", ct);
        await context.Response.Body.FlushAsync(ct);
    }
});
```

### Proxy & Timeout Notes

- Disable proxy buffering for SSE routes (e.g., `proxy_buffering off;` and `X-Accel-Buffering: no` in Nginx), or events will sit buffered instead of arriving live.
- Send periodic heartbeat comments (e.g., `: ping\n\n`) so load balancers don't close idle connections.

---

## 3. WebSockets

WebSockets upgrade an HTTP/1.1 (or HTTP/2 extended CONNECT) request into a persistent, **bidirectional** socket connection.

```csharp
app.UseWebSockets(new WebSocketOptions
{
    KeepAliveInterval = TimeSpan.FromMinutes(2)
});

app.Map("/ws", async context =>
{
    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = StatusCodes.Status400BadRequest;
        return;
    }

    using var socket = await context.WebSockets.AcceptWebSocketAsync();
    var buffer = new byte[4 * 1024];

    while (socket.State == WebSocketState.Open)
    {
        var result = await socket.ReceiveAsync(buffer, context.RequestAborted);
        if (result.MessageType == WebSocketMessageType.Close)
        {
            await socket.CloseAsync(WebSocketCloseStatus.NormalClosure, "Closed", CancellationToken.None);
            break;
        }

        // Echo message back
        await socket.SendAsync(buffer[..result.Count], result.MessageType, result.EndOfMessage, context.RequestAborted);
    }
});
```

With raw WebSockets, **you** must build message framing, routing, groups, reconnection, serialization, and multi-server pub/sub yourself — which is why most ASP.NET Core teams use **SignalR**.

---

## 4. SignalR

**SignalR** is ASP.NET Core's high-level real-time framework. It prefers **WebSockets** and automatically falls back to **SSE** or **Long Polling** when WebSockets are blocked.

### Strongly Typed Hubs

Define a client contract interface so server-to-client method names are compile-time checked instead of magic strings:

```csharp
public interface IOrderClient
{
    Task OrderStatusChanged(Guid orderId, string status);
}

[Authorize]
public sealed class OrderHub : Hub<IOrderClient>
{
    public async Task JoinOrderGroup(Guid orderId)
    {
        // Always authorize that Context.User can access this order!
        await Groups.AddToGroupAsync(Context.ConnectionId, $"order:{orderId}");
    }

    public async Task LeaveOrderGroup(Guid orderId)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, $"order:{orderId}");
    }
}
```

Register and map in `Program.cs`:

```csharp
builder.Services.AddSignalR();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapHub<OrderHub>("/hubs/orders");
```

### Sending Messages from Outside a Hub (`IHubContext`)

Hubs are transient and scoped to a single connection invocation. To broadcast updates from a Controller, Minimal API, or `BackgroundService`, inject **`IHubContext<OrderHub, IOrderClient>`**:

```csharp
public sealed class OrderNotificationService(
    IHubContext<OrderHub, IOrderClient> hubContext)
{
    public Task NotifyAsync(Guid orderId, string newStatus, CancellationToken ct) =>
        hubContext.Clients
            .Group($"order:{orderId}")
            .OrderStatusChanged(orderId, newStatus);
}
```

### Authenticating SignalR Connections (JWT Gotcha)

Browser WebSocket APIs **cannot** send custom `Authorization: Bearer ...` headers during the handshake. SignalR clients pass the token via the **`access_token` query string parameter**, so you must tell `JwtBearerEvents` to read it for your hub path:

```csharp
options.Events = new JwtBearerEvents
{
    OnMessageReceived = context =>
    {
        var accessToken = context.Request.Query["access_token"];
        var path = context.HttpContext.Request.Path;

        if (!string.IsNullOrEmpty(accessToken) && path.StartsWithSegments("/hubs"))
        {
            context.Token = accessToken;
        }

        return Task.CompletedTask;
    }
};
```

> Security Note: Query-string tokens can end up in reverse proxy / server access logs. Ensure access logs scrub `access_token` and use HTTPS (`wss://`) exclusively.

### Scaling Out Across Multiple Instances

In-memory SignalR state (connections and groups) lives on a **single server**. When running 2+ replicas behind a load balancer:

```text
          ┌──► API Pod 1 (Client A connected)
Load      │         ▲
Balancer ─┤         │  Redis Backplane (pub/sub)
          │         ▼
          └──► API Pod 2 (Client B connected)
```

1. Add a backplane such as **Redis** (`AddStackExchangeRedis(...)`) or offload connections entirely to **Azure SignalR Service**.
2. Enable **sticky sessions** (session affinity) if fallback transports (SSE / Long Polling) are allowed — pure WebSockets don't strictly need stickiness once upgraded, though negotiation calls do unless skipped.

---

## 5. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Running multiple SignalR pods with no backplane | Users on Pod 1 never receive broadcasts triggered on Pod 2 | Add Redis backplane or Azure SignalR Service |
| Storing `Hub` instances in a field or singleton | `ObjectDisposedException` / broken lifetime | Inject `IHubContext<THub, TClient>` instead |
| Leaving Nginx proxy buffering on for SSE | Events arrive in delayed chunks or stall | Set `X-Accel-Buffering: no` / disable buffering |
| Allowing unverified `JoinGroup(orderId)` calls | Any authenticated user can eavesdrop on another user's events | Verify ownership/tenant inside the hub method before adding to the group |
| Passing JWT in query string without scrubbing access logs | Bearer tokens leak into plaintext log files | Scrub `access_token` from proxy/app request logs |
| Using WebSockets for simple one-way notifications | Unnecessary complexity & connection state | Use **SSE** when only server → client streaming is needed |

---

## 6. Summary

- **SSE** is the simplest choice for **one-way** server → client live feeds over standard HTTP (built-in `TypedResults.ServerSentEvents` in .NET 10).
- **WebSockets** give you raw, **full-duplex** transport when you need total protocol control.
- **SignalR** builds on WebSockets with automatic fallbacks, **strongly typed hubs**, **groups**, **`IHubContext`**, and **Redis/Azure backplane** scale-out.
- Always authorize group joins, protect `access_token` query strings in logs, and disable reverse-proxy buffering for streaming endpoints.

---

## References

- [Microsoft Learn — Overview of ASP.NET Core SignalR](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction)
- [Microsoft Learn — Authentication and authorization in ASP.NET Core SignalR](https://learn.microsoft.com/en-us/aspnet/core/signalr/authn-and-authz)
- [Microsoft Learn — Redis backplane for SignalR scale-out](https://learn.microsoft.com/en-us/aspnet/core/signalr/redis-backplane)
- [Microsoft Learn — WebSockets support in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/websockets)
