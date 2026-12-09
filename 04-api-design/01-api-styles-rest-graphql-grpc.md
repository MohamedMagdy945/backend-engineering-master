# API Styles (REST, GraphQL, gRPC)

## 1. What Is an API?

An API (Application Programming Interface) is a contract that defines how one piece of software can communicate with another.

In backend engineering, an API usually means a **network API**: a server exposes operations or data, and clients (browsers, mobile apps, other services) call them over the network.

```text
Client (Web / Mobile / Service)
        │
        │  Request
        ▼
   ┌──────────┐
   │   API    │  ← the contract: what you can ask for and how
   └──────────┘
        │
        ▼
 Business Logic + Database
```

An API defines:

- **What** can be requested (resources, operations, fields)
- **How** to request it (protocol, URL or method name, message format)
- **What** comes back (response shape, status, errors)

---

## 2. What Is an API Style?

An API style is the overall approach used to design that contract.

The three most common styles in modern backends are:

| Style | Core Idea | Typical Transport | Typical Format |
|---|---|---|---|
| **REST** | Expose **resources** and manipulate them with HTTP methods | HTTP/1.1, HTTP/2 | JSON |
| **GraphQL** | Expose a **typed schema**; the client asks for exactly the data it needs | HTTP (usually one endpoint) | JSON |
| **gRPC** | Call **remote procedures** as if they were local functions | HTTP/2 | Protocol Buffers (binary) |

> Note: These are not competing "protocols" in the strict sense. REST is an architectural style, GraphQL is a query language and runtime, and gRPC is an RPC framework. They solve the same problem — client/server communication — in different ways.

---

## 3. REST (Representational State Transfer)

### Core Idea

REST models the system as a set of **resources** identified by URLs. Clients interact with those resources using standard HTTP methods.

```http
GET    /users/10        → read user 10
POST   /users           → create a user
PUT    /users/10        → replace user 10
PATCH  /users/10        → partially update user 10
DELETE /users/10        → delete user 10
```

### Example

**Request**
```http
GET /users/10
Accept: application/json
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 10,
  "name": "Ahmed",
  "email": "ahmed@example.com",
  "createdAt": "2026-01-15T10:00:00Z"
}
```

### Key Characteristics

- **Resource-oriented:** nouns in URLs (`/orders`, `/users/10`), verbs come from HTTP methods
- **Uses HTTP semantics:** methods, status codes, headers, caching
- **Stateless:** each request carries everything the server needs
- **Cacheable:** `GET` responses can be cached by browsers, CDNs, and proxies
- **Server decides the response shape:** the client receives the full representation

### Common Problems

**Over-fetching** — the client gets more data than it needs:

```text
Mobile app needs only the user's name
GET /users/10 → returns id, name, email, address, preferences, ...
```

**Under-fetching** — the client needs several round trips:

```text
GET /users/10            → user
GET /users/10/orders     → orders
GET /orders/55/items     → items of one order
```

### When to Use REST

- Public APIs consumed by many unknown clients
- CRUD-style business applications
- When HTTP caching matters
- When simplicity and wide tooling support matter most

---

## 4. GraphQL

### Core Idea

GraphQL exposes a **strongly typed schema**. The client sends a **query** describing exactly which fields it wants, and the server returns data in that same shape.

Usually there is a **single endpoint**:

```http
POST /graphql
```

### Schema Example

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  orders: [Order!]!
}

type Order {
  id: ID!
  total: Float!
}

type Query {
  user(id: ID!): User
}

type Mutation {
  createUser(name: String!, email: String!): User!
}
```

### Query Example

**Request**
```http
POST /graphql
Content-Type: application/json

{
  "query": "{ user(id: 10) { name orders { id total } } }"
}
```

**Response**
```json
{
  "data": {
    "user": {
      "name": "Ahmed",
      "orders": [
        { "id": "55", "total": 120.5 },
        { "id": "56", "total": 40.0 }
      ]
    }
  }
}
```

One request returned the user **and** their orders — and only the requested fields.

### Operation Types

| Operation | Purpose | REST Equivalent |
|---|---|---|
| `query` | Read data | `GET` |
| `mutation` | Change data | `POST` / `PUT` / `PATCH` / `DELETE` |
| `subscription` | Receive real-time updates | WebSockets / SSE |

### Key Characteristics

- **Client-driven:** the client chooses the response shape
- **No over/under-fetching:** one request, exactly the needed fields
- **Strongly typed schema:** acts as self-documentation and enables tooling
- **Single endpoint:** evolution happens by adding fields, not new URLs

### Common Problems

- **HTTP caching is harder:** most requests are `POST /graphql`
- **N+1 query problem:** resolving `orders` for each user can trigger one DB query per user (solved with batching, e.g. DataLoader)
- **Expensive queries:** clients can request deeply nested data; servers need depth/complexity limits
- **Errors usually return `200 OK`** with an `errors` array, so HTTP status codes carry less meaning

```json
{
  "data": null,
  "errors": [
    { "message": "User not found", "path": ["user"] }
  ]
}
```

### When to Use GraphQL

- Frontends (especially mobile) with varied data needs
- Aggregating data from multiple backend services into one API (BFF / gateway)
- Rapidly evolving UIs where adding new endpoints for each screen is costly

---

## 5. gRPC (Google Remote Procedure Call)

### Core Idea

gRPC lets a client call a method on a remote server **as if it were a local function**. The contract is defined in a `.proto` file using **Protocol Buffers**, and client/server code is generated from it.

### Contract Example (`user.proto`)

```protobuf
syntax = "proto3";

service UserService {
  rpc GetUser (GetUserRequest) returns (UserResponse);
  rpc CreateUser (CreateUserRequest) returns (UserResponse);
}

message GetUserRequest {
  int32 id = 1;
}

message CreateUserRequest {
  string name = 1;
  string email = 2;
}

message UserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

### Calling It (generated client, C#)

```csharp
var client = new UserService.UserServiceClient(channel);

var user = await client.GetUserAsync(new GetUserRequest { Id = 10 });

Console.WriteLine(user.Name);
```

The developer calls `GetUserAsync` like a normal method. Serialization, HTTP/2 transport, and deserialization are handled by the generated code.

### Communication Patterns

| Pattern | Description | Example |
|---|---|---|
| **Unary** | One request → one response | Get a user |
| **Server streaming** | One request → stream of responses | Stream live prices |
| **Client streaming** | Stream of requests → one response | Upload sensor readings |
| **Bidirectional streaming** | Both sides stream simultaneously | Chat, real-time sync |

### Key Characteristics

- **Contract-first:** `.proto` is the single source of truth
- **Binary format (Protobuf):** smaller and faster to serialize than JSON
- **HTTP/2:** multiplexing, header compression, native streaming
- **Code generation:** strongly typed clients/servers in many languages
- **Built-in deadlines and cancellation**

### Common Problems

- **Limited browser support:** browsers cannot speak raw gRPC; needs gRPC-Web or a proxy
- **Not human-readable:** binary payloads are harder to inspect with `curl` or browser tools
- **Tighter coupling:** clients must share and regenerate from the `.proto` contract

### When to Use gRPC

- Internal service-to-service communication (microservices)
- Low-latency, high-throughput systems
- Streaming scenarios
- Polyglot environments that benefit from generated clients

---

## 6. Side-by-Side Comparison

Fetching a user's name and their order totals:

**REST**
```http
GET /users/10
GET /users/10/orders
```

**GraphQL**
```graphql
{ user(id: 10) { name orders { total } } }
```

**gRPC**
```csharp
var user   = await client.GetUserAsync(new GetUserRequest { Id = 10 });
var orders = await client.GetUserOrdersAsync(new GetUserOrdersRequest { UserId = 10 });
```

### Comparison Table

| Aspect | REST | GraphQL | gRPC |
|---|---|---|---|
| Design focus | Resources | Data graph / schema | Procedures (methods) |
| Endpoint(s) | Many URLs | Usually one (`/graphql`) | Service methods |
| Data format | JSON (usually) | JSON | Protobuf (binary) |
| Transport | HTTP/1.1 or HTTP/2 | HTTP | HTTP/2 |
| Response shape | Defined by server | Defined by client | Defined by `.proto` |
| Contract | OpenAPI (optional) | Schema (required) | `.proto` (required) |
| HTTP caching | Excellent | Difficult | Not applicable |
| Streaming | Limited (SSE / WebSockets) | Subscriptions | Native |
| Browser support | Native | Native | Needs gRPC-Web |
| Performance | Good | Good | Excellent |
| Learning curve | Low | Medium | Medium |
| Best fit | Public & CRUD APIs | Flexible frontends | Internal microservices |

---

## 7. Choosing an API Style

```text
Who consumes the API?
│
├── External / public clients ──────────────► REST
│
├── Frontend(s) with varied data needs ─────► GraphQL
│
└── Internal services
    ├── Need high performance / streaming ──► gRPC
    └── Simple integration is enough ───────► REST
```

### Combining Styles

Real systems often use more than one style:

```text
Browser / Mobile
      │  REST or GraphQL
      ▼
┌──────────────┐
│ API Gateway  │
│   / BFF      │
└──────────────┘
      │  gRPC
      ▼
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Users   │  │ Orders  │  │ Payment │
│ Service │  │ Service │  │ Service │
└─────────┘  └─────────┘  └─────────┘
```

- **Edge (public-facing):** REST or GraphQL — easy for browsers and third parties
- **Internal (service-to-service):** gRPC — fast, typed, efficient

---

## 8. Summary

- An **API** is a contract for communication between software components.
- **REST** models resources with URLs and HTTP methods; simple, cacheable, and universal.
- **GraphQL** lets clients request exactly the data they need through a typed schema; flexible but harder to cache and secure.
- **gRPC** calls remote methods using Protobuf over HTTP/2; fast and strongly typed, best for internal services.
- There is no single "best" style. Choose based on **who the consumer is**, **performance needs**, and **how the data is used** — and combine styles when it makes sense.
