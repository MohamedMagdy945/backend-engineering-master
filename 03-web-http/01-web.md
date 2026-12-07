# The Web: What It Is, How It Works, and Its Main Concepts

---

## What is the Web?

The **World Wide Web (WWW)** is a system of linked documents and resources that you reach over the **Internet** using a browser or any other client.

People often use "web" and "Internet" as if they meant the same thing, but they are different:

| Internet                                         | Web                                                  |
|--------------------------------------------------|------------------------------------------------------|
| The global network of connected computers        | A service that runs **on top of** the Internet       |
| Hardware, cables, routers, IP, TCP/UDP           | Pages, APIs, and resources identified by URLs        |
| Carries many services: email, SSH, FTP, games... | Uses HTTP/HTTPS to exchange resources                |
| Started in the late 1960s (ARPANET)              | Invented by Tim Berners-Lee in 1989 at CERN          |

In short: **the Internet is the road system, the web is one kind of traffic on it.**

The web is built on three core inventions:

1. **URL:** a unique address for every resource.
2. **HTTP:** the protocol used to request and send resources.
3. **HTML:** the language used to describe documents and link them together.

---

## Why Does the Web Matter for Backend Engineers?

Almost everything a backend engineer builds is reached through the web:

- Websites and web applications.
- REST, GraphQL, and other HTTP APIs used by mobile and frontend apps.
- Webhooks and service-to-service calls between microservices.
- Files, images, and video served through CDNs.

Knowing what happens between "the user clicks a link" and "your code runs" helps you debug slow requests, design APIs, choose caching, and secure your system.

---

## Main Building Blocks

### 1. Client

The program that **starts** the conversation and asks for resources.

- Browsers (Chrome, Firefox, Safari).
- Mobile and desktop apps.
- Command-line tools (`curl`, `wget`, Postman).
- Other servers (a backend calling another API).

### 2. Server

A machine (or process) that **listens** for requests and returns responses.

- **Web server:** serves static files and forwards requests (Nginx, Apache, IIS, Caddy).
- **Application server:** runs your backend code (ASP.NET Core / Kestrel, Node.js, Spring Boot, Django).
- **Database server:** stores data the application reads and writes.

### 3. Resource

Anything that can be identified and returned: an HTML page, an image, a JSON object, a file, a video stream.

### 4. URL (Uniform Resource Locator)

The address of a resource. Every part has a job:

```
https://shop.example.com:443/products/42?color=red#reviews
└─┬─┘   └──────┬───────┘└┬┘└────┬─────┘└───┬───┘└──┬──┘
scheme       host      port   path       query   fragment
```

| Part         | Meaning                                                              |
|--------------|----------------------------------------------------------------------|
| **Scheme**   | Protocol to use (`http`, `https`, `ws`, `wss`, `ftp`)                |
| **Host**     | Domain name or IP address of the server                              |
| **Port**     | Network port (defaults: `80` for HTTP, `443` for HTTPS)              |
| **Path**     | Location of the resource on the server                               |
| **Query**    | Extra parameters as `key=value` pairs separated by `&`               |
| **Fragment** | Part of the page to jump to; handled by the browser, **never sent** to the server |

> **URI vs URL vs URN:** a URI is any identifier of a resource. A URL is a URI that also tells you *where* and *how* to get it. A URN is a name only (for example `urn:isbn:9780132350884`).

### 5. Domain Name and DNS

Humans remember names (`example.com`), computers use IP addresses (`93.184.215.14`). **DNS (Domain Name System)** is the Internet's phone book that turns one into the other.

Common DNS record types:

| Record  | Purpose                                         |
|---------|-------------------------------------------------|
| `A`     | Domain → IPv4 address                           |
| `AAAA`  | Domain → IPv6 address                           |
| `CNAME` | Domain → another domain (alias)                 |
| `MX`    | Mail servers for the domain                     |
| `TXT`   | Free text (domain verification, SPF, DKIM)      |
| `NS`    | Name servers responsible for the domain         |

```bash
nslookup example.com
dig example.com A +short
```

### 6. IP Address and Port

- **IP address:** identifies a machine on the network (IPv4 `192.168.1.10`, IPv6 `2001:db8::1`).
- **Port:** identifies a specific program on that machine (`443` for HTTPS, `5432` for PostgreSQL).

Together, `IP:port` is the exact destination of a connection.

### 7. Protocols

The web is a stack of protocols, each layer relying on the one below it:

```
+--------------------------------------------+
| Application   HTTP / HTTPS / WebSocket     |  what the message means
+--------------------------------------------+
| Security      TLS                          |  encryption and identity
+--------------------------------------------+
| Transport     TCP  (or QUIC over UDP)      |  reliable delivery, ports
+--------------------------------------------+
| Network       IP                           |  addressing and routing
+--------------------------------------------+
| Link          Ethernet / Wi-Fi             |  local physical delivery
+--------------------------------------------+
```

### 8. HTTP and HTTPS

- **HTTP** defines the format of requests and responses (method, URL, headers, body, status code).
- **HTTPS** is HTTP inside a **TLS** encrypted connection. It provides:
  - **Confidentiality:** nobody in the middle can read the data.
  - **Integrity:** nobody can change the data without detection.
  - **Authentication:** the certificate proves you are talking to the real server.

Today HTTPS should be the default for every site and API.

### 9. Request and Response

```http
GET /products/42 HTTP/1.1
Host: shop.example.com
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=60

{"id": 42, "name": "Laptop", "price": 999}
```

- **Request:** method, path, headers, optional body.
- **Response:** status code, headers, optional body.

These are covered in detail in the next files of this folder.

---

## How the Web Works: What Happens When You Type a URL

Take `https://shop.example.com/products/42` typed into a browser.

```
 Browser                DNS Resolver         Server (shop.example.com)
    |                        |                          |
    | 1. Parse URL           |                          |
    | 2. Check caches        |                          |
    |----- 3. DNS query ---->|                          |
    |<---- IP address -------|                          |
    |                                                   |
    |============ 4. TCP handshake (SYN, SYN-ACK, ACK) =|
    |============ 5. TLS handshake (certificate, keys) =|
    |                                                   |
    |------------- 6. HTTP request (GET /products/42) ->|
    |                                    7. Server processes
    |<------------ 8. HTTP response (200 + HTML) -------|
    |                                                   |
    | 9. Render page, fetch CSS/JS/images (more requests)
```

### Step by step

1. **Parse the URL:** the browser extracts scheme, host, port, and path. If the text is not a valid URL, it is sent to a search engine instead.
2. **Check caches:** the browser looks in its own cache for the page and for the DNS result. A cache hit can skip several steps.
3. **DNS lookup:** if the IP is unknown, the browser asks the OS, which asks a **DNS resolver** (usually your ISP or `1.1.1.1` / `8.8.8.8`). The resolver walks the hierarchy: **root servers → `.com` servers → `example.com` name servers**, then returns the IP and caches it for its **TTL**.
4. **TCP connection:** the browser opens a connection to `IP:443` with the three-way handshake (`SYN`, `SYN-ACK`, `ACK`).
5. **TLS handshake:** client and server agree on encryption, the server sends its certificate, and the browser verifies it against trusted Certificate Authorities. (With HTTP/3, steps 4 and 5 are combined in QUIC.)
6. **Send HTTP request:** the browser sends `GET /products/42` with headers like `Host`, `User-Agent`, `Accept`, and `Cookie`.
7. **Server processing:** the request usually passes through several layers:
   ```
   CDN → Load Balancer → Reverse Proxy / Web Server → Application → Database / Cache
   ```
   The application runs routing, authentication, business logic, and data access, then builds a response.
8. **HTTP response:** the server returns a status code (`200 OK`), headers (`Content-Type`, `Cache-Control`, `Set-Cookie`), and the body (HTML, JSON...).
9. **Render the page:** the browser parses HTML into the **DOM**, CSS into the **CSSOM**, runs JavaScript, and lays out and paints the page. Every linked CSS, JS, image, and font triggers more HTTP requests (often reusing the same connection).

---

## Key Concepts

### Client-Server Model

Responsibilities are split: the **client** handles presentation and user interaction, the **server** handles data, business rules, and security. The client always starts; the server only responds.

### Statelessness

HTTP does not remember previous requests. Each request must carry everything the server needs. State is added on top using:

- **Cookies and sessions** (stored on the server, referenced by an ID in a cookie).
- **Tokens** such as JWT sent in the `Authorization` header.

Statelessness is what makes horizontal scaling easy: any server instance can handle any request.

### Static vs Dynamic Content

| Static                                      | Dynamic                                              |
|---------------------------------------------|------------------------------------------------------|
| Same file for every user (CSS, images, JS)  | Generated per request (user dashboard, search result)|
| Served directly by web server or CDN        | Produced by application code, often using a database |
| Easy to cache                               | Caching needs more care                              |

### Rendering Models

- **Server-Side Rendering (SSR):** the server builds full HTML (classic MVC, Razor Pages, Next.js SSR).
- **Client-Side Rendering (CSR) / SPA:** the server sends a small HTML shell and JavaScript; the browser fetches JSON from APIs and builds the UI (React, Angular, Vue).
- **Static Site Generation (SSG):** HTML is built once at deploy time and served as static files.

As a backend engineer, in SSR you return HTML; in CSR you mainly return **JSON APIs**.

### Web Page vs Web Application vs Web API

- **Web page / site:** mostly content to read.
- **Web application:** interactive software in the browser (Gmail, online banking).
- **Web API:** endpoints that return data (usually JSON) for other programs, not humans.

### Origin and Same-Origin Policy

An **origin** is the combination of **scheme + host + port**.

```
https://app.example.com:443   ← one origin
http://app.example.com:80     ← different (scheme)
https://api.example.com:443   ← different (host)
```

Browsers block scripts on one origin from reading responses from another origin. **CORS (Cross-Origin Resource Sharing)** headers let a server explicitly allow specific origins, for example a frontend on `app.example.com` calling an API on `api.example.com`.

### Caching

Storing copies of responses closer to the user to avoid repeated work:

- **Browser cache:** controlled by `Cache-Control`, `ETag`, `Last-Modified`.
- **CDN cache:** edge servers around the world.
- **Server-side cache:** Redis or in-memory caches inside your backend.

### Intermediaries

Requests rarely go straight from browser to application:

| Component           | Role                                                                     |
|---------------------|--------------------------------------------------------------------------|
| **Forward proxy**   | Sits in front of **clients** (corporate proxy, filtering)                |
| **Reverse proxy**   | Sits in front of **servers**; TLS termination, routing, compression (Nginx) |
| **Load balancer**   | Distributes requests across many server instances                        |
| **CDN**             | Global network of caches serving content from the nearest location       |
| **API gateway**     | Single entry point for APIs; auth, rate limiting, routing to services    |

### Web Standards and Who Defines Them

- **IETF:** network and HTTP protocols, published as **RFCs** (e.g. RFC 9110 for HTTP semantics).
- **W3C and WHATWG:** HTML, CSS, DOM, and browser APIs.
- **IANA:** registries for ports, status codes, media types, and root DNS.
- **ECMA:** the JavaScript language (ECMAScript).

---

## Other Web Communication Styles

Plain request/response is not the only option:

| Style                         | How it works                                         | Typical use                     |
|-------------------------------|------------------------------------------------------|---------------------------------|
| **Request/Response (HTTP)**   | Client asks, server answers                          | Pages, REST APIs                |
| **Polling / Long polling**    | Client asks repeatedly, or server holds the request until data is ready | Simple near-real-time updates |
| **Server-Sent Events (SSE)**  | One long HTTP response streaming events to client    | Notifications, live feeds       |
| **WebSocket**                 | Full two-way connection after an HTTP upgrade        | Chat, games, live collaboration |
| **Webhooks**                  | Server calls *your* URL when an event happens        | Payment and Git events          |
| **gRPC**                      | Binary RPC over HTTP/2                               | Service-to-service calls        |

---

## Quick Recap

- The **Internet** is the network; the **web** is a service on top of it built on **URL + HTTP + HTML**.
- A **client** sends a request to a **server**, which returns a response.
- **DNS** turns names into IP addresses; **TCP/QUIC** carries the data; **TLS** secures it; **HTTP** gives it meaning.
- HTTP is **stateless**; cookies, sessions, and tokens add state.
- Real systems include **CDNs, load balancers, reverse proxies, and gateways** between the user and your code.
- **Origin**, **CORS**, and **caching** are core concepts every backend engineer meets daily.

