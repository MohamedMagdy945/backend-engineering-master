# Resource Modeling & URL Design

## 1. What Is Resource Modeling?

Resource modeling is the process of deciding **which things your API exposes** and **how they relate to each other**.

It happens **before** writing URLs. Good URLs are a result of a good resource model, not the other way around.

```text
Business domain        →  Resource model        →  URL design
(orders, customers,       (Order, Customer,         /customers/7
 products, payments)       Product, Payment)        /orders/101
```

> Note: A resource is **not** the same as a database table. Resources are designed for **API consumers**; tables are designed for **storage**. One resource may combine several tables, and one table may never be exposed at all.

---

## 2. Identifying Resources

### Start From the Domain, Not the Database

Ask: *What are the nouns that consumers care about?*

**Example — an e-commerce system**

| Domain Concept                 | Resource                  | Kind                   |
| ------------------------------ | ------------------------- | ---------------------- |
| Customers                      | `/customers`              | Collection             |
| One customer                   | `/customers/{id}`         | Single item            |
| Products                       | `/products`               | Collection             |
| Orders                         | `/orders`                 | Collection             |
| Items in an order              | `/orders/{id}/items`      | Sub-collection         |
| Shipping address of a customer | `/customers/{id}/address` | Singleton sub-resource |

### Types of Resources

| Type | Description | Example |
|---|---|---|
| **Collection** | A list of resources of the same type | `/products` |
| **Item (document)** | A single resource in a collection | `/products/25` |
| **Singleton** | A resource that exists at most once in its context | `/users/10/profile` |
| **Sub-collection** | A collection that belongs to a parent | `/orders/101/items` |

---

## 3. URL Design Rules

### Rule 1: Use Nouns, Not Verbs

The HTTP method is the verb; the URL is the noun.

```http
❌ GET  /getProducts
❌ POST /createOrder
❌ POST /products/25/delete

✅ GET    /products
✅ POST   /orders
✅ DELETE /products/25
```

### Rule 2: Use Plural Nouns for Collections

Keep one consistent style. Plural is the most common convention.

```http
✅ /users
✅ /users/10

❌ /user
❌ /user/10
```

Plural reads naturally in both cases: "the users collection" and "user 10 from the users collection".

### Rule 3: Use Lowercase and Hyphens (kebab-case)

```http
✅ /order-items
✅ /shipping-addresses

❌ /orderItems
❌ /Order_Items
❌ /shipping_addresses
```

URL paths are case-sensitive, and hyphens are the most readable separator.

### Rule 4: Identify Items by Stable IDs

```http
✅ /products/25
✅ /products/9f8c2a1e-7b3d-4c1a-a0e2-5d3f1b9c8e77
✅ /articles/rest-api-design      ← slug, if it is stable

❌ /products/laptop-dell-15inch-black   ← name may change
```

| ID Type | Pros | Cons |
|---|---|---|
| Integer (`25`) | Short, readable | Guessable, leaks counts |
| UUID / GUID | Not guessable, globally unique | Long |
| Slug (`rest-api-design`) | SEO-friendly, readable | Must be unique and stable |

### Rule 5: No Trailing Slashes or File Extensions

```http
✅ /users/10
❌ /users/10/
❌ /users/10.json
```

Use the `Accept` header for format instead of extensions:

```http
GET /users/10
Accept: application/json
```

### Rule 6: Keep URLs Free of Implementation Details

```http
❌ /api/UsersController/GetById?id=10
❌ /cgi-bin/users.php?id=10
❌ /users-table/10

✅ /users/10
```

Changing your framework or database should not change your URLs.

---

## 4. Modeling Relationships

### Nested Resources (Ownership / Containment)

Use nesting when the child **belongs to** the parent and does not make sense alone.

```http
GET  /orders/101/items        → items of order 101
POST /orders/101/items        → add an item to order 101
GET  /orders/101/items/3      → item 3 of order 101
```

### Don't Nest Too Deep

```http
❌ /customers/7/orders/101/items/3/product/reviews
```

**Guideline:** at most **one level** of nesting (`/parent/{id}/children`). If a child has its own identity, give it a top-level URL.

```http
✅ /customers/7/orders     → orders of customer 7
✅ /orders/101             → order 101 directly
✅ /orders/101/items       → items of order 101
✅ /products/25/reviews    → reviews of product 25
```

### Nesting vs. Filtering

Both can express a relationship:

```http
GET /customers/7/orders
GET /orders?customerId=7
```

| Use Nesting When                          | Use Filtering When                                        |
| ----------------------------------------- | --------------------------------------------------------- |
| The child is owned by the parent          | The relationship is one of many possible filters          |
| The child cannot exist without the parent | You need to combine filters (`?customerId=7&status=paid`) |
| Access is always through the parent       | The resource is independent                               |

A common approach: support both — nesting for the main ownership path, query parameters for searching.

### Many-to-Many Relationships

Example: students and courses.

```http
GET  /students/5/courses       → courses student 5 is enrolled in
GET  /courses/12/students      → students enrolled in course 12
```

If the relationship itself has data (enrollment date, grade), model it as its **own resource**:

```http
POST /enrollments
{
  "studentId": 5,
  "courseId": 12
}

GET /enrollments/77
{
  "id": 77,
  "studentId": 5,
  "courseId": 12,
  "enrolledAt": "2026-09-01",
  "grade": "A"
}
```

---

## 5. Path Parameters vs. Query Parameters

| Use | Path Parameter | Query Parameter |
|---|---|---|
| Purpose | **Identify** a resource | **Filter, sort, paginate, or shape** a collection |
| Required? | Yes | Usually optional |
| Example | `/users/10` | `/users?role=admin&sort=name&page=2` |

```http
✅ GET /products/25                       ← identify
✅ GET /products?category=laptops         ← filter
✅ GET /products?sort=-price&limit=20     ← sort + limit

❌ GET /products?id=25                    ← identity belongs in the path
❌ GET /products/category/laptops         ← filter disguised as a path
```

---

## 6. Modeling Actions That Aren't CRUD

Some operations don't map cleanly to create/read/update/delete: cancel, approve, publish, send, recalculate.

### Option A: Model the Action as a State Change

```http
PATCH /orders/101
{ "status": "cancelled" }
```

Good when the action is just a field change with simple rules.

### Option B: Model the Action as a Sub-Resource (a Noun)

```http
POST /orders/101/cancellation
POST /invoices/55/approval
POST /articles/9/publication
```

Good when the action has its own data, rules, or history (who cancelled, why, when).

```http
POST /orders/101/cancellation
Content-Type: application/json

{ "reason": "Customer changed mind" }
```

```http
HTTP/1.1 201 Created
Location: /orders/101/cancellation
```

### Option C: Controller-Style Action Endpoint (Pragmatic)

```http
POST /orders/101/actions/cancel
POST /reports/42:recalculate      ← Google API style
```

Acceptable when A and B feel forced. Use it consistently and sparingly.

| Option | Best For |
|---|---|
| State change (`PATCH`) | Simple status transitions |
| Sub-resource noun (`POST /…/cancellation`) | Actions with data, rules, or audit history |
| Action endpoint | Operations that truly are procedures |

---

## 7. Special Cases

### Current User (`me`)

```http
GET /users/me
GET /users/me/orders
```

The server resolves `me` from the authentication token.

### Search Across Resources

```http
GET /search?q=laptop&type=products
```

### Bulk Operations

```http
POST /products/bulk
[
  { "name": "Mouse", "price": 20 },
  { "name": "Keyboard", "price": 45 }
]
```

or

```http
DELETE /products?ids=1,2,3
```

### API Prefix and Version

A common top-level structure:

```http
https://api.example.com/v1/orders/101
https://example.com/api/v1/orders/101
```

(Versioning strategies are covered in the *API Versioning* document.)

---

## 8. Full Example: Online Store API

```text
/v1
├── /customers
│   ├── GET     /customers                 list customers
│   ├── POST    /customers                 create customer
│   ├── GET     /customers/{id}            get customer
│   ├── PATCH   /customers/{id}            update customer
│   ├── GET     /customers/{id}/orders     orders of a customer
│   └── GET     /customers/me              current customer
│
├── /products
│   ├── GET     /products?category=&sort=&page=
│   ├── GET     /products/{id}
│   ├── GET     /products/{id}/reviews
│   └── POST    /products/{id}/reviews
│
├── /orders
│   ├── POST    /orders                    place order
│   ├── GET     /orders/{id}
│   ├── GET     /orders/{id}/items
│   ├── POST    /orders/{id}/items
│   ├── DELETE  /orders/{id}/items/{itemId}
│   └── POST    /orders/{id}/cancellation
│
└── /payments
    ├── POST    /payments
    └── GET     /payments/{id}
```

### ASP.NET Core Routing Example

```csharp
[ApiController]
[Route("v1/orders")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId:int}")]
    public IActionResult GetOrder(int orderId) => Ok();

    [HttpGet("{orderId:int}/items")]
    public IActionResult GetItems(int orderId) => Ok();

    [HttpPost("{orderId:int}/items")]
    public IActionResult AddItem(int orderId, AddItemRequest request)
        => CreatedAtAction(nameof(GetItems), new { orderId }, null);

    [HttpPost("{orderId:int}/cancellation")]
    public IActionResult Cancel(int orderId, CancelOrderRequest request)
        => Created($"/v1/orders/{orderId}/cancellation", null);
}

[ApiController]
[Route("v1/customers/{customerId:int}/orders")]
public class CustomerOrdersController : ControllerBase
{
    [HttpGet]
    public IActionResult GetCustomerOrders(int customerId) => Ok();
}
```

---

## 9. URL Design Checklist

| ✔   | Rule                                                            |
| --- | --------------------------------------------------------------- |
| ☐   | Resources are nouns, actions come from HTTP methods             |
| ☐   | Collections use plural nouns                                    |
| ☐   | Paths are lowercase kebab-case                                  |
| ☐   | Items are identified by stable IDs                              |
| ☐   | Nesting is at most one level deep                               |
| ☐   | Path = identity, query = filter / sort / paginate               |
| ☐   | No file extensions, trailing slashes, or implementation details |
| ☐   | Non-CRUD actions use a consistent pattern                       |
| ☐   | The same conventions are applied across the entire API          |

---

## 10. Summary

- **Resource modeling** comes first: identify the domain nouns consumers care about, not database tables.
- Resources come in four shapes: **collection, item, singleton, sub-collection**.
- URLs use **plural nouns, lowercase kebab-case, and stable IDs** — no verbs, extensions, or implementation details.
- Use **nesting for ownership**, but keep it shallow; use **query parameters** for filtering.
- Relationships with their own data become **their own resources** (e.g., `/enrollments`).
- Model non-CRUD actions as **state changes** or **sub-resource nouns**; use action endpoints only when necessary.
- **Consistency** across the whole API matters more than any single rule.
