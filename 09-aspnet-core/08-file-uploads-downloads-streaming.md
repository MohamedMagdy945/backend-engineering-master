# File Uploads, Downloads & Response Streaming

## 1. Choosing the Right File Handling Strategy

How you handle files in ASP.NET Core has a direct impact on memory usage, disk pressure, and API scalability:

| Strategy | Best For | Memory / Scaling Impact |
|---|---|---|
| **Buffered (`IFormFile`)** | Small to medium files (e.g., avatars, receipts, < 20–50 MB) | Buffered in memory up to threshold, then spooled to temp disk |
| **Streaming Multipart (`MultipartReader`)** | Large direct uploads to the API server | Constant small memory footprint; skips `IFormFile` buffering |
| **Pre-Signed URLs (Direct to Object Storage)** | Large files in production (videos, backups, archives) | **Best at scale** — bytes go Client ↔ S3/Blob directly, bypassing your API |
| **Streamed Downloads (`File(stream, ...)`)** | Large downloads & dynamic exports | Streams chunks directly to Kestrel without loading whole file into RAM |

```text
Small/Medium Upload:   Client ──► Kestrel ──► IFormFile ──► Storage
Large Upload (Scale):  Client ──(1) request upload URL──► API
                       Client ──(2) PUT file directly──► S3 / Azure Blob
                       Client ──(3) confirm upload────► API
```

---

## 2. File Uploads with `IFormFile`

### Minimal API Example

```csharp
app.MapPost("/api/documents", async (
    IFormFile file,
    IFileStorage storage,
    CancellationToken ct) =>
{
    if (file.Length == 0)
        return TypedResults.BadRequest("File is empty.");

    await using var stream = file.OpenReadStream();
    var savedKey = await storage.SaveAsync(stream, file.FileName, ct);

    return TypedResults.Created($"/api/documents/{savedKey}", new { key = savedKey });
})
.DisableAntiforgery(); // Required for non-browser API uploads when using IFormFile in .NET 8+
```

> **.NET 8+ Antiforgery Note:** Minimal API endpoints accepting `IFormFile` automatically add antiforgery validation metadata. For stateless JWT/API-key endpoints that don't use cookies, call `.DisableAntiforgery()` (or leave it enabled for cookie-authenticated browser apps and send the antiforgery token).

### Controller Example

```csharp
[HttpPost("documents")]
[RequestSizeLimit(10 * 1024 * 1024)]                // Kestrel request body limit: 10 MB
[RequestFormLimits(MultipartBodyLengthLimit = 10 * 1024 * 1024)]
public async Task<IActionResult> Upload(IFormFile file, CancellationToken ct)
{
    if (file.Length == 0)
        return BadRequest("File is empty.");

    await using var stream = file.OpenReadStream();
    var key = await _storage.SaveAsync(stream, file.FileName, ct);

    return CreatedAtAction(nameof(Download), new { key }, new { key });
}
```

### Understanding Upload Size Limits

Two **separate** limits apply to `multipart/form-data` uploads — raising only one often still fails:

| Limit | Default | Where to Configure |
|---|---|---|
| **Kestrel `MaxRequestBodySize`** | `30_000_000` bytes (~28.6 MiB) | `ConfigureKestrel` globally or `[RequestSizeLimit]` per endpoint |
| **`FormOptions.MultipartBodyLengthLimit`** | `128 MB` (`134_217_728` bytes) | `Configure<FormOptions>` or `[RequestFormLimits]` |
| **Reverse proxy limit** | e.g., Nginx `client_max_body_size` = `1m` | Reverse proxy config (`nginx.conf`, ingress annotations) |

> Keep global limits **conservative** and raise them only on specific upload endpoints.

---

## 3. Streaming Large Multipart Uploads (`MultipartReader`)

When you must accept very large uploads through ASP.NET Core without buffering to disk via `IFormFile`, use `MultipartReader` and disable MVC form value providers:

```csharp
using Microsoft.AspNetCore.WebUtilities;
using Microsoft.Net.Http.Headers;

app.MapPost("/api/uploads/stream", async (HttpRequest request, IFileStorage storage, CancellationToken ct) =>
{
    if (!MediaTypeHeaderValue.TryParse(request.ContentType, out var mediaType) ||
        !mediaType.MediaType.Equals("multipart/form-data", StringComparison.OrdinalIgnoreCase))
    {
        return TypedResults.StatusCode(StatusCodes.Status415UnsupportedMediaType);
    }

    var boundary = HeaderUtilities.RemoveQuotes(mediaType.Boundary).Value;
    if (string.IsNullOrWhiteSpace(boundary))
        return TypedResults.BadRequest("Missing multipart boundary.");

    var reader = new MultipartReader(boundary, request.Body);
    while (await reader.ReadNextSectionAsync(ct) is { } section)
    {
        if (!ContentDispositionHeaderValue.TryParse(section.ContentDisposition, out var cd) ||
            !cd.IsFileDisposition())
        {
            continue;
        }

        // Stream directly to disk / object storage with low memory usage
        var key = await storage.SaveAsync(section.Body, cd.FileName.Value ?? "upload", ct);
        return TypedResults.Ok(new { key });
    }

    return TypedResults.BadRequest("No file section found.");
});
```

---

## 4. Upload Security Checklist

Accepting user-uploaded files is a high-risk attack surface. Always enforce:

- **Never trust `file.FileName`:** Strip paths or ignore it completely — generate a random storage key (e.g., `Guid.NewGuid() + validatedExtension`) to prevent **path traversal** (`../../appsettings.json`).
- **Never trust `file.ContentType` alone:** It's client-supplied. Verify the **file signature (magic bytes)** for allowed formats (PDF, PNG, JPEG, etc.).
- **Allowlist extensions** (`.pdf`, `.png`, `.jpg`) rather than blocklisting (`.exe`, `.php`).
- **Store outside `wwwroot`:** Uploaded files should never be directly executable or publicly browsable unless intended.
- **Set strict size & count limits** on both Kestrel and your reverse proxy.
- **Scan for malware** asynchronously for untrusted public uploads before exposing them to other users.
- **Force safe download headers:** `Content-Disposition: attachment` + `X-Content-Type-Options: nosniff`.

---

## 5. File Downloads & Range Requests

### Always Stream — Don't Buffer Whole Files into `byte[]`

```csharp
// Good: streams file chunks directly to the HTTP response
app.MapGet("/api/documents/{key}", async Task<Results<FileStreamHttpResult, NotFound>> (
    string key,
    IFileStorage storage,
    CancellationToken ct) =>
{
    var file = await storage.OpenReadAsync(key, ct);
    if (file is null)
        return TypedResults.NotFound();

    return TypedResults.File(
        file.Stream,
        contentType: file.ContentType,
        fileDownloadName: file.SafeDownloadName,
        enableRangeProcessing: true); // Supports 206 Partial Content & video/audio seeking
});
```

```csharp
// Bad: loads entire 500 MB file into RAM before sending a single byte
var bytes = await File.ReadAllBytesAsync(path);
return Results.File(bytes, "application/pdf");
```

### Key Download Details

| Feature | Behavior |
|---|---|
| `fileDownloadName` | Sets `Content-Disposition: attachment; filename="..."` (prompts browser download) |
| Omit `fileDownloadName` | Allows inline rendering (e.g., images, PDFs) — only safe for trusted/sanitized content |
| `enableRangeProcessing: true` | Responds with `Accept-Ranges: bytes` and `206 Partial Content` for seeking & resumable downloads |
| `TypedResults.PhysicalFile(...)` | Efficiently streams local files using OS optimizations (note: still validate paths strictly!) |

> Lifetime Note: When you pass a `Stream` to `TypedResults.File(stream, ...)` or `ControllerBase.File(stream, ...)`, ASP.NET Core **disposes the stream automatically** after sending the response. Do **not** wrap it in `using` inside the endpoint handler, or it will be closed before Kestrel reads it!

---

## 6. Dynamic Response Streaming

For large generated outputs (CSV exports, NDJSON logs, streaming database rows), write directly to the response stream instead of building the full file in memory first:

```csharp
app.MapGet("/api/orders/export", (AppDbContext db, CancellationToken ct) =>
{
    return Results.Stream(async stream =>
    {
        await using var writer = new StreamWriter(stream, leaveOpen: true);
        await writer.WriteLineAsync("Id,CustomerId,Total");

        await foreach (var order in db.Orders
            .AsNoTracking()
            .Select(o => new { o.Id, o.CustomerId, o.Total })
            .AsAsyncEnumerable()
            .WithCancellation(ct))
        {
            await writer.WriteLineAsync($"{order.Id},{order.CustomerId},{order.Total}");
        }

        await writer.FlushAsync(ct);
    }, contentType: "text/csv", fileDownloadName: "orders.csv");
});
```

For JSON arrays, returning **`IAsyncEnumerable<OrderDto>`** directly streams items incrementally with `System.Text.Json`:

```csharp
app.MapGet("/api/orders/stream", (AppDbContext db, CancellationToken ct) =>
    db.Orders
      .AsNoTracking()
      .Select(o => new OrderDto(o.Id, o.Total))
      .AsAsyncEnumerable());
```

---

## 7. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Disposing the `Stream` with `using` before returning `Results.File(stream, ...)` | `ObjectDisposedException` when Kestrel tries to read it | Let ASP.NET Core own and dispose the returned `Stream` |
| Using `File.ReadAllBytesAsync` for large downloads | Massive RAM spikes and OutOfMemory crashes under concurrency | Return a `Stream` via `TypedResults.File(stream, ...)` |
| Using `file.FileName` directly in `Path.Combine` | Path traversal vulnerability (arbitrary file write) | Generate a UUID key and validate allowed extensions |
| Trusting `file.ContentType` from the client | Attackers upload executables/HTML disguised as images | Inspect magic bytes / file headers on the server |
| Raising Kestrel's body limit but forgetting Nginx or `FormOptions` | Uploads still fail with `413` | Align Kestrel, `FormOptions`, and reverse proxy limits |
| Forgetting `.DisableAntiforgery()` on Minimal API `IFormFile` endpoints | Unexpected `400` antiforgery failure for API clients | Add `.DisableAntiforgery()` for stateless non-cookie APIs |
| Routing 2 GB video uploads through your API server | Saturates CPU, memory, and bandwidth | Issue **pre-signed URLs** to upload directly to object storage |

---

## 8. Summary

- Choose **`IFormFile`** for small/medium uploads, **`MultipartReader`** for direct streaming, and **pre-signed URLs** to object storage for large production uploads.
- Keep upload **limits aligned** across Kestrel, `FormOptions`, and your reverse proxy — and validate filenames, extensions, and magic bytes.
- Stream downloads with **`TypedResults.File(stream, ...)`** (without prematurely disposing the stream) and enable **range processing** for resumable/media downloads.
- Use **`Results.Stream(...)`** or **`IAsyncEnumerable<T>`** for large dynamic exports so memory stays flat.

---

## References

- [Microsoft Learn — Upload files in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads)
- [Microsoft Learn — Minimal APIs file uploads & antiforgery](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/parameter-binding#parameter-binding-for-form-values)
- [Microsoft Learn — Streaming & Results.Stream](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/responses#stream)
