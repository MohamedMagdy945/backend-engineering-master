# RESTful API Principles

## 1. What Is REST?

REST (Representational State Transfer) is an **architectural style** for designing networked applications. It was defined by Roy Fielding in his 2000 doctoral dissertation.

REST is **not** a protocol, a standard, or a library. It is a set of **constraints**. An API that follows these constraints is called **RESTful**.

```text
REST  = the architectural style (a set of constraints)
HTTP  = the protocol most commonly used to implement it
JSON  = the format most commonly used for representations
```

> Note: An API that uses HTTP and JSON is not automatically RESTful. What makes it RESTful is following the constraints described below.

---

## 2. Core Concepts

### Resource

A **resource** is any piece of information that can be named: a user, an order, a product, a list of invoices.

```text
User #10           → resource
All orders         → resource (a collection)
Orders of user #10 → resource
```

### Resource Identifier (URI)

Every resource is identified by a **URI**.

```http
/users          → collection of users
/users/10       → user with ID 10
/users/10/orders → orders belonging to user 10
```

### Representation

A client never receives the resource itself — it receives a **representation** of its current state, in a format such as JSON or XML.

```http
GET /users/10
Accept: application/json
```

```json
{
  "id": 10,
  "name": "Ahmed",
  "email": "ahmed@example.com"
}
```

The same resource could be represented as XML, CSV, or HTML depending on content negotiation.

### State Transfer

The client changes a resource by **transferring a representation** of the desired state to the server:

```http
PUT /users/10
Content-Type: application/json

{
  "name": "Ahmed Ali",
  "email": "ahmed@example.com"
}
```

That is where the name comes from: **Re**presentational **S**tate **T**ransfer.

---

## 3. The Six REST Constraints

| # | Constraint | Main Benefit |
|---|---|---|
| 1 | Client–Server | Separation of concerns, independent evolution |
| 2 | Stateless | Scalability, reliability |
| 3 | Cacheable | Performance, reduced server load |
| 4 | Uniform Interface | Simplicity, decoupling |
| 5 | Layered System | Flexibility, security, scalability |
| 6 | Code on Demand (optional) | Extensibility of clients |

---

### 3.1 Client–Server

The client and the server are separate components with separate responsibilities.

```text
┌─────────────┐          ┌─────────────┐
│   Client    │  ─────►  │   Server    │
│ UI, UX      │  ◄─────  │ Data, Logic │
└─────────────┘          └─────────────┘
```

- **Client:** user interface, user experience
- **Server:** data storage, business rules, security

**Benefit:** the frontend and backend can evolve independently, and the same server can serve web, mobile, and other services.

---

### 3.2 Stateless

Each request must contain **all the information** the server needs to process it. The server does **not** store client session state between requests.

**Stateless (RESTful)**
```http
GET /orders?page=2
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

The token and the page number travel with the request.

**Stateful (not RESTful)**
```text
Request 1: "Log me in"         → server stores session in memory
Request 2: "Give me next page" → server must remember "next" relative to what
```

**Benefits**

- Any server instance can handle any request → easy horizontal scaling
- No session memory to lose when a server crashes
- Easier to load-balance

```text
             ┌──► Server A
Client ──► LB ├──► Server B   ← any server can answer, no sticky sessions
             └──► Server C
```

> Note: Statelessness refers to **session state**. The server still stores **resource state** (users, orders) in a database.

---

### 3.3 Cacheable

Responses must declare whether they can be cached and for how long.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=3600
ETag: "a1b2c3"

{ "id": 25, "name": "Laptop", "price": 999 }
```

Later, the client can revalidate cheaply:

```http
GET /products/25
If-None-Match: "a1b2c3"
```

```http
HTTP/1.1 304 Not Modified
```

**Benefit:** fewer requests reach the server, lower latency, less bandwidth.

---

### 3.4 Uniform Interface

This is the central constraint of REST. All resources are accessed in the **same consistent way**. It has four sub-constraints:

#### a) Identification of Resources

Each resource has a unique URI.

```http
/products/25
```

#### b) Manipulation Through Representations

The client modifies a resource by sending a representation of it.

```http
PATCH /products/25
Content-Type: application/json

{ "price": 899 }
```

#### c) Self-Descriptive Messages

Each message contains enough information to describe how to process it: method, headers, media type, status code.

```http
POST /orders
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token>
```

```http
HTTP/1.1 201 Created
Location: /orders/101
Content-Type: application/json
```

#### d) HATEOAS (Hypermedia as the Engine of Application State)

Responses include **links** that tell the client what it can do next.

```json
{
  "id": 101,
  "status": "pending",
  "total": 150.0,
  "_links": {
    "self":    { "href": "/orders/101" },
    "pay":     { "href": "/orders/101/payment", "method": "POST" },
    "cancel":  { "href": "/orders/101", "method": "DELETE" }
  }
}
```

After the order is paid, the `pay` link disappears — the server drives which actions are available.

> Note: HATEOAS is the least adopted REST constraint. Most real-world "REST APIs" skip it and rely on documentation (OpenAPI) instead.

---

### 3.5 Layered System

The client cannot tell whether it is connected directly to the server or to an intermediary.

```text
Client ──► CDN ──► Load Balancer ──► API Gateway ──► Service ──► Database
```

Each layer only knows about the layer it talks to.

**Benefits**

- Add caching, security, or load balancing without changing the client
- Hide internal infrastructure
- Scale layers independently

---

### 3.6 Code on Demand (Optional)

The server can extend client functionality by sending executable code, for example JavaScript.

```html
<script src="https://example.com/widget.js"></script>
```

This is the only **optional** constraint and is rarely relevant to backend APIs.

---

## 4. Using HTTP Correctly in REST

REST relies on HTTP semantics instead of inventing its own.

### Methods Express the Action

| Operation | Method | URI | Success Status |
|---|---|---|---|
| List users | `GET` | `/users` | `200 OK` |
| Get one user | `GET` | `/users/10` | `200 OK` |
| Create user | `POST` | `/users` | `201 Created` |
| Replace user | `PUT` | `/users/10` | `200 OK` / `204 No Content` |
| Update part of user | `PATCH` | `/users/10` | `200 OK` / `204 No Content` |
| Delete user | `DELETE` | `/users/10` | `204 No Content` |

### Status Codes Express the Result

| Situation | Status |
|---|---|
| Invalid input | `400 Bad Request` |
| Not authenticated | `401 Unauthorized` |
| Not allowed | `403 Forbidden` |
| Resource does not exist | `404 Not Found` |
| State conflict (e.g., duplicate email) | `409 Conflict` |
| Validation failed on valid syntax | `422 Unprocessable Content` |
| Server error | `500 Internal Server Error` |

### Common Mistakes

**Verbs in URLs**
```http
❌ POST /createUser
❌ GET  /getUserById?id=10
❌ POST /deleteUser/10

✅ POST   /users
✅ GET    /users/10
✅ DELETE /users/10
```

**Always returning `200 OK`**
```http
❌ HTTP/1.1 200 OK
   { "success": false, "error": "User not found" }

✅ HTTP/1.1 404 Not Found
   { "title": "User not found", "status": 404 }
```

**Using `GET` to change state**
```http
❌ GET /users/10/delete
✅ DELETE /users/10
```

`GET` must be **safe**: crawlers, prefetchers, and caches may call it at any time.

---

## 5. Richardson Maturity Model

A practical way to measure how RESTful an API is.

```text
Level 3 ─ Hypermedia Controls (HATEOAS)        ◄── "Glory of REST"
Level 2 ─ HTTP Verbs + Status Codes            ◄── most real APIs
Level 1 ─ Resources (multiple URIs)
Level 0 ─ The Swamp of POX (one endpoint, one method)
```

### Level 0 — Single Endpoint

```http
POST /api
{ "action": "getUser", "id": 10 }

POST /api
{ "action": "deleteUser", "id": 10 }
```

HTTP is used only as a transport tunnel.

### Level 1 — Resources

```http
POST /users/10
{ "action": "get" }

POST /users/10
{ "action": "delete" }
```

Separate URIs, but still only `POST`.

### Level 2 — HTTP Verbs

```http
GET    /users/10
DELETE /users/10
```

Correct methods and status codes. **This is the level most production APIs target.**

### Level 3 — Hypermedia

```json
{
  "id": 10,
  "name": "Ahmed",
  "_links": {
    "self":   { "href": "/users/10" },
    "orders": { "href": "/users/10/orders" }
  }
}
```

The client discovers actions from links in responses.

---

## 6. Example: A RESTful ASP.NET Core Controller

```csharp
[ApiController]
[Route("users")]
public class UsersController : ControllerBase
{
    private readonly IUserService _users;

    public UsersController(IUserService users) => _users = users;

    [HttpGet]
    public async Task<ActionResult<IEnumerable<UserDto>>> GetAll()
        => Ok(await _users.GetAllAsync());

    [HttpGet("{id:int}")]
    public async Task<ActionResult<UserDto>> GetById(int id)
    {
        var user = await _users.GetByIdAsync(id);
        return user is null ? NotFound() : Ok(user);
    }

    [HttpPost]
    public async Task<ActionResult<UserDto>> Create(CreateUserRequest request)
    {
        var user = await _users.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = user.Id }, user);
        // → 201 Created + Location: /users/{id}
    }

    [HttpPut("{id:int}")]
    public async Task<IActionResult> Replace(int id, UpdateUserRequest request)
    {
        var updated = await _users.ReplaceAsync(id, request);
        return updated ? NoContent() : NotFound();
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var deleted = await _users.DeleteAsync(id);
        return deleted ? NoContent() : NotFound();
    }
}
```

What makes it RESTful:

- Resource-based route: `/users`, `/users/{id}`
- HTTP methods define the action
- Meaningful status codes: `200`, `201`, `204`, `404`
- `Location` header on creation
- No server-side session; authentication would come from a token per request

---

## 7. Benefits and Trade-offs

### Benefits

- **Simple and familiar:** built on standard HTTP
- **Scalable:** statelessness enables horizontal scaling
- **Cacheable:** leverages browsers, CDNs, and proxies
- **Decoupled:** client and server evolve independently
- **Universal tooling:** `curl`, Postman, browsers, OpenAPI

### Trade-offs

- **Over-fetching / under-fetching:** fixed response shapes
- **Chatty for complex screens:** multiple round trips
- **Not ideal for actions** that do not map cleanly to resources (e.g., "recalculate", "approve")
- **HATEOAS** adds complexity and is rarely consumed by clients

> Tip: For actions that are not pure CRUD, model them as sub-resources or state changes:
> ```http
> POST /orders/101/cancellation
> POST /invoices/55/approval
> ```

---

## 8. Summary

- REST is an **architectural style** defined by a set of constraints, not a protocol.
- A **resource** is identified by a URI and exchanged as a **representation** (usually JSON).
- The six constraints: **Client–Server, Stateless, Cacheable, Uniform Interface, Layered System, Code on Demand (optional)**.
- **Uniform Interface** is the heart of REST: resource identification, manipulation via representations, self-descriptive messages, and HATEOAS.
- Use **HTTP methods** for actions and **status codes** for outcomes; keep verbs out of URLs.
- The **Richardson Maturity Model** describes REST maturity; most production APIs sit at **Level 2**.
