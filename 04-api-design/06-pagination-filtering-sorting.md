# Pagination, Filtering & Sorting

## 1. Why They Matter

Collections grow. An endpoint that returns 50 rows today may return 5 million next year.

```http
GET /v1/orders      → returns ALL orders ❌
```

Returning everything causes:

- **Slow queries** and high database load
- **Huge payloads** and high memory usage on server and client
- **Timeouts** and poor user experience
- An easy **denial-of-service** vector

Pagination, filtering, and sorting let clients ask for **exactly the slice of data they need**:

```http
GET /v1/orders?status=paid&sort=-createdAt&limit=20
```

| Concern | Question It Answers |
|---|---|
| **Filtering** | *Which* items? |
| **Sorting** | In *what order*? |
| **Pagination** | *How many* and *which page*? |

> Note: Every collection endpoint should be paginated **from day one**. Adding pagination later is a breaking change for clients that expect the full list.

---

## 2. Pagination Strategies

### 2.1 Offset Pagination

The client says how many items to skip and how many to take.

```http
GET /v1/products?offset=40&limit=20
```

or the page-number variant:

```http
GET /v1/products?page=3&pageSize=20
```

```text
offset = (page - 1) × pageSize   →   (3 - 1) × 20 = 40
```

**SQL**
```sql
SELECT id, name, price
FROM products
ORDER BY id
OFFSET 40 ROWS FETCH NEXT 20 ROWS ONLY;   -- SQL Server
-- LIMIT 20 OFFSET 40;                     -- PostgreSQL / MySQL
```

**Response**
```json
{
  "data": [ { "id": 41, "name": "Laptop" }, "..." ],
  "page": 3,
  "pageSize": 20,
  "totalCount": 1350,
  "totalPages": 68
}
```

**Pros**

- Simple to implement and understand
- Jump to any page directly ("go to page 37")
- Easy to show "Page 3 of 68"

**Cons**

- **Slow on deep pages:** the database still reads and discards all skipped rows
- **Inconsistent results** when data changes between requests:

```text
Page 1 shows items 1–20
→ a new item is inserted at the top
Page 2 now starts with old item 20 → item 20 appears twice ❌

Page 1 shows items 1–20
→ item 5 is deleted
Page 2 now starts with old item 22 → item 21 is skipped ❌
```

- `COUNT(*)` for `totalCount` can be expensive on large tables

---

### 2.2 Cursor (Keyset) Pagination

Instead of "skip N rows", the client says "give me items **after this one**".

```http
GET /v1/orders?limit=20
```

```json
{
  "data": [ "... 20 orders ..." ],
  "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI2LTEyLTEwVDA5OjMwOjAwWiIsImlkIjoxMDF9",
  "hasMore": true
}
```

```http
GET /v1/orders?limit=20&cursor=eyJjcmVhdGVkQXQiOiIyMDI2LTEyLTEwVDA5OjMwOjAwWiIsImlkIjoxMDF9
```

The cursor is an **opaque token** (often Base64-encoded JSON) holding the sort key(s) of the last item:

```json
{ "createdAt": "2026-12-10T09:30:00Z", "id": 101 }
```

**SQL**
```sql
SELECT id, created_at, total
FROM orders
WHERE (created_at, id) < ('2026-12-10T09:30:00Z', 101)   -- row-value comparison
ORDER BY created_at DESC, id DESC
LIMIT 21;   -- fetch one extra row to know if there is a next page
```

For databases without row-value comparisons (e.g., SQL Server):

```sql
WHERE created_at < @createdAt
   OR (created_at = @createdAt AND id < @id)
```

**Pros**

- **Fast at any depth:** uses an index seek instead of scanning skipped rows
- **Stable:** inserts and deletes don't cause duplicates or gaps
- Ideal for infinite scroll, feeds, and syncing large datasets

**Cons**

- Can't jump to an arbitrary page
- Usually no `totalCount`
- Sort order is tied to the cursor; changing sort means starting over
- Requires a **unique, deterministic sort key** (add `id` as a tie-breaker)

---

### 2.3 Why Cursor Pagination Is Faster

```text
Offset (page 5,000, pageSize 20):
  Read 100,000 rows → discard 99,980 → return 20      ← O(offset + limit)

Cursor:
  Seek index to (createdAt, id) → read 20 → return 20  ← O(limit)
```

Required index:

```sql
CREATE INDEX ix_orders_created_at_id ON orders (created_at DESC, id DESC);
```

---

### 2.4 Comparison

| Aspect | Offset / Page | Cursor / Keyset |
|---|---|---|
| Jump to page N | ✅ Yes | ❌ No |
| Total count / page count | ✅ Easy | ⚠️ Usually omitted |
| Performance on deep pages | ❌ Degrades | ✅ Constant |
| Consistency during writes | ❌ Duplicates / gaps | ✅ Stable |
| Implementation complexity | Low | Medium |
| Best for | Admin tables, small datasets, numbered pages | Feeds, infinite scroll, large datasets, public APIs, data sync |

---

## 3. Pagination Response Design

### Envelope with Metadata

**Offset**
```json
{
  "data": [ "..." ],
  "page": 3,
  "pageSize": 20,
  "totalCount": 1350,
  "totalPages": 68
}
```

**Cursor**
```json
{
  "data": [ "..." ],
  "nextCursor": "eyJpZCI6MTIwfQ",
  "prevCursor": "eyJpZCI6MTAxfQ",
  "hasMore": true
}
```

### Navigation Links

Links free clients from building URLs themselves:

```json
{
  "data": [ "..." ],
  "links": {
    "self":  "/v1/orders?limit=20&cursor=eyJpZCI6MTAwfQ",
    "next":  "/v1/orders?limit=20&cursor=eyJpZCI6MTIwfQ",
    "prev":  "/v1/orders?limit=20&cursor=eyJpZCI6ODB9"
  }
}
```

or via the standard `Link` header (used by GitHub):

```http
Link: </v1/orders?page=4&pageSize=20>; rel="next",
      </v1/orders?page=68&pageSize=20>; rel="last"
```

### Page Size Rules

| Rule | Example |
|---|---|
| Have a **default** page size | `limit` defaults to `20` |
| Enforce a **maximum** | `limit` capped at `100` |
| Reject or clamp invalid values | `limit=-5` → `400`, or clamp to `1` |
| Last page has `hasMore: false` / no `next` link | |
| Empty results return `data: []`, not `404` | |

```http
GET /v1/orders?limit=10000
```

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/validation-error",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": { "limit": ["limit must be between 1 and 100."] }
}
```

---

## 4. Filtering

### Simple Equality Filters

Use query parameters named after resource fields:

```http
GET /v1/orders?status=paid
GET /v1/orders?status=paid&customerId=7
```

Multiple parameters are combined with **AND**.

### Multiple Values (OR within a field)

```http
GET /v1/orders?status=paid,shipped
GET /v1/orders?status=paid&status=shipped
```

Both mean: `status IN ('paid', 'shipped')`. Pick one style.

### Ranges and Comparisons

Several common conventions:

| Style | Example |
|---|---|
| Prefixed parameter names | `?minPrice=100&maxPrice=500` |
| Suffixed names | `?createdAfter=2026-01-01&createdBefore=2026-12-31` |
| Bracket operators | `?price[gte]=100&price[lte]=500` |
| Colon operators | `?price=gte:100&price=lte:500` |

```http
GET /v1/products?category=laptops&minPrice=500&maxPrice=1500&inStock=true
```

Common operators:

| Operator | Meaning |
|---|---|
| `eq` | equal |
| `ne` | not equal |
| `gt` / `gte` | greater than / or equal |
| `lt` / `lte` | less than / or equal |
| `in` | one of a list |
| `contains` / `startsWith` | text matching |

### Text Search

Use a dedicated parameter for free-text search:

```http
GET /v1/products?q=wireless+mouse
```

`q` searches across several fields (name, description, brand), while field filters target one field exactly.

### Filtering Rules

- **Allow-list** the fields that can be filtered; reject unknown ones
- Only allow filters on **indexed** columns (or accept slow queries knowingly)
- **Validate types**: `minPrice=abc` → `400`
- **Never** build SQL by concatenating parameter values → SQL injection

```csharp
❌ var sql = $"SELECT * FROM orders WHERE status = '{status}'";
✅ query = query.Where(o => o.Status == status);   // parameterized by EF Core
```

---

## 5. Sorting

### Syntax

The most common convention: a `sort` parameter with a `-` prefix for descending.

```http
GET /v1/products?sort=price          → price ascending
GET /v1/products?sort=-price         → price descending
GET /v1/products?sort=-rating,price  → rating desc, then price asc
```

Alternatives:

```http
GET /v1/products?sort=price:desc
GET /v1/products?sortBy=price&order=desc
```

### Sorting Rules

- **Allow-list** sortable fields (and back them with indexes)
- Always have a **default sort** (e.g., `-createdAt`)
- Always add a **unique tie-breaker** (usually `id`) so order is deterministic:

```sql
ORDER BY price ASC, id ASC
```

Without a tie-breaker, items with equal prices may appear in a different order on each request → duplicates or gaps between pages.

---

## 6. Putting It Together

```http
GET /v1/products?category=laptops&minPrice=500&inStock=true&sort=-rating,price&limit=20&cursor=eyJyIjo0LjUsInAiOjk5OSwiaWQiOjQyfQ
```

```text
Filter    → category = laptops AND price >= 500 AND inStock = true
Sort      → rating DESC, price ASC, id ASC (tie-breaker)
Paginate  → 20 items after the cursor position
```

```json
{
  "data": [
    { "id": 57, "name": "UltraBook Pro", "price": "1299.00", "rating": 4.5 },
    { "id": 63, "name": "DevBook 14",    "price": "1450.00", "rating": 4.5 }
  ],
  "nextCursor": "eyJyIjo0LjUsInAiOjE0NTAsImlkIjo2M30",
  "hasMore": true
}
```

**Order of operations:** filter → sort → paginate. Pagination is always applied **last**.

---

## 7. ASP.NET Core Implementation

### Query Model

```csharp
public sealed class ProductQuery
{
    public string? Category { get; init; }
    public decimal? MinPrice { get; init; }
    public decimal? MaxPrice { get; init; }
    public bool? InStock { get; init; }
    public string? Q { get; init; }
    public string Sort { get; init; } = "-createdAt";

    [Range(1, 100)]
    public int Limit { get; init; } = 20;

    public string? Cursor { get; init; }
}
```

### Offset Pagination Example

```csharp
public record PagedResponse<T>(
    IReadOnlyList<T> Data, int Page, int PageSize, int TotalCount)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
}

[HttpGet]
public async Task<ActionResult<PagedResponse<ProductSummary>>> GetProducts(
    [FromQuery, Range(1, int.MaxValue)] int page = 1,
    [FromQuery, Range(1, 100)] int pageSize = 20,
    [FromQuery] string? category = null)
{
    var query = _db.Products.AsNoTracking();

    if (category is not null)
        query = query.Where(p => p.Category == category);

    var total = await query.CountAsync();

    var items = await query
        .OrderBy(p => p.Name).ThenBy(p => p.Id)        // deterministic order
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(p => new ProductSummary(p.Id, p.Name, p.Price))
        .ToListAsync();

    return Ok(new PagedResponse<ProductSummary>(items, page, pageSize, total));
}
```

### Cursor Pagination Example

```csharp
public record CursorResponse<T>(IReadOnlyList<T> Data, string? NextCursor, bool HasMore);

record OrderCursor(DateTimeOffset CreatedAt, int Id);

[HttpGet]
public async Task<ActionResult<CursorResponse<OrderSummary>>> GetOrders(
    [FromQuery, Range(1, 100)] int limit = 20,
    [FromQuery] string? cursor = null)
{
    var query = _db.Orders.AsNoTracking();

    if (cursor is not null)
    {
        var c = DecodeCursor(cursor);   // Base64 → OrderCursor; invalid → 400
        query = query.Where(o =>
            o.CreatedAt < c.CreatedAt ||
            (o.CreatedAt == c.CreatedAt && o.Id < c.Id));
    }

    var items = await query
        .OrderByDescending(o => o.CreatedAt).ThenByDescending(o => o.Id)
        .Take(limit + 1)                // one extra to detect the next page
        .Select(o => new OrderSummary(o.Id, o.CreatedAt, o.Total))
        .ToListAsync();

    var hasMore = items.Count > limit;
    if (hasMore) items.RemoveAt(limit);

    var next = hasMore
        ? EncodeCursor(new OrderCursor(items[^1].CreatedAt, items[^1].Id))
        : null;

    return Ok(new CursorResponse<OrderSummary>(items, next, hasMore));
}

static string EncodeCursor(OrderCursor c) =>
    Convert.ToBase64String(JsonSerializer.SerializeToUtf8Bytes(c));

static OrderCursor DecodeCursor(string s) =>
    JsonSerializer.Deserialize<OrderCursor>(Convert.FromBase64String(s))!;
```

### Safe Dynamic Sorting (Allow-list)

```csharp
static IQueryable<Product> ApplySort(IQueryable<Product> q, string sort) => sort switch
{
    "price"      => q.OrderBy(p => p.Price).ThenBy(p => p.Id),
    "-price"     => q.OrderByDescending(p => p.Price).ThenBy(p => p.Id),
    "name"       => q.OrderBy(p => p.Name).ThenBy(p => p.Id),
    "-createdAt" => q.OrderByDescending(p => p.CreatedAt).ThenBy(p => p.Id),
    _ => throw new ValidationException($"Unsupported sort field '{sort}'.")  // → 400
};
```

---

## 8. Common Mistakes

| Mistake | Problem | Fix |
|---|---|---|
| No pagination on a collection | Unbounded queries and payloads | Paginate every collection with a default limit |
| No maximum page size | `limit=1000000` overloads the server | Cap at e.g. 100 |
| Sorting without a tie-breaker | Duplicates / gaps between pages | Always add `id` |
| Deep offset pagination on huge tables | Slow queries | Use cursor pagination |
| Exposing raw cursor values (`?afterId=101`) | Clients depend on internals | Use opaque, encoded cursors |
| Filtering / sorting on unindexed columns | Full table scans | Allow-list fields backed by indexes |
| Building SQL from query strings | SQL injection | Use parameterized queries / LINQ |
| Returning `404` for an empty page | Misleading | Return `200` with `data: []` |
| Running `COUNT(*)` on every request | Expensive on large tables | Make total optional, cache it, or omit it |

---

## 9. Checklist

| ✔ | Rule |
|---|---|
| ☐ | Every collection endpoint is paginated |
| ☐ | Default and maximum page sizes are enforced |
| ☐ | Cursor pagination for large or fast-changing datasets |
| ☐ | Cursors are opaque and validated |
| ☐ | Sorting always includes a unique tie-breaker |
| ☐ | Filterable and sortable fields are allow-listed and indexed |
| ☐ | Invalid parameters return `400` with problem details |
| ☐ | Responses include paging metadata or links |
| ☐ | Filter → sort → paginate, in that order |
| ☐ | The same parameter conventions are used across the API |

---

## 10. Summary

- **Filtering** chooses which items, **sorting** chooses their order, **pagination** limits how many come back — applied in that order.
- **Offset pagination** is simple and supports page numbers, but slows down on deep pages and is unstable when data changes.
- **Cursor (keyset) pagination** is fast at any depth and stable during writes; prefer it for large datasets, feeds, and public APIs.
- Always enforce a **default and maximum page size**, and return paging **metadata or links**.
- Use clear, consistent query conventions: field filters, `q` for search, `sort=-field` for descending.
- **Allow-list and index** filter/sort fields, add an **`id` tie-breaker**, and never build SQL from raw input.
