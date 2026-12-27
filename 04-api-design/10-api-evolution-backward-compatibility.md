# API Evolution & Backward Compatibility

## 1. Why API Evolution Matters

Once an API is published, you don't control when clients upgrade — mobile apps and partner integrations stay on old versions for months or years.

```text
Day 1:   Server v1  ◄──  Client A (v1)
Day 90:  Server v2  ◄──  Client A (still v1!)   ✅ must keep working
                    ◄──  Client B (v2)          ✅ gets new features
```

The goal is to evolve continuously **without breaking existing clients**, keeping major version bumps (see _API Versioning_) rare.

> **Hyrum's Law:** With enough users, every observable behavior of an API — even undocumented quirks, ordering, and error wording — becomes depended on by someone.

---

## 2. Types of Compatibility

- **Backward compatibility** — a **new server** works with **old clients**. _(Most critical: servers deploy first.)_
- **Forward compatibility** — an **old client** handles responses from a **new server** (ignores unknown fields).

| Kind           | Meaning                                   | Example Breakage                          |
| -------------- | ----------------------------------------- | ----------------------------------------- |
| **Wire**       | Requests/responses still parse            | Renaming a field, `99` → `"99"`           |
| **Source**     | Recompiling against a new SDK still works | Renaming `operationId`, reordering params |
| **Behavioral** | Same request still means the same thing   | Dollars → cents, changing default sort    |

> Note: **Behavioral** breaks are the most dangerous — schema diffs can't detect them.

---

## 3. Tolerant Reader & Postel's Law

> **Postel's Law:** _"Be conservative in what you send, be liberal in what you accept."_

Clients should follow the **Tolerant Reader** pattern — read only what they need and ignore the rest:

```text
Server sends:  { "id": 101, "total": 99.50, "loyaltyPoints": 50 }
Old client:    reads id, total; ignores loyaltyPoints  ✅
```

Document that clients must:

- **Ignore unknown JSON fields** in responses
- **Not rely on JSON key ordering**
- **Handle unknown enum values** gracefully (fallback instead of throwing)
- **Branch on `status` / `type` URI**, never human-readable `detail` text

```csharp
// ✅ Tolerant (default in System.Text.Json)
var ok = new JsonSerializerOptions { UnmappedMemberHandling = JsonUnmappedMemberHandling.Skip };

// ❌ Breaks whenever the server adds any field
var brittle = new JsonSerializerOptions { UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow };
```

---

## 4. Subtle Breaking Changes to Watch Out For

For the full breaking vs. non-breaking table, see _API Versioning_. These are the **tricky** cases people miss:

| Change                                                | Why It Trips People Up                                |
| ----------------------------------------------------- | ----------------------------------------------------- |
| Adding a new **response enum value**                  | Strict `switch`/deserializers crash on unknown values |
| Non-nullable field becoming **`null`**                | Clients throw null-reference errors                   |
| Replacing a bare array with an object (or vice versa) | Completely different JSON root shape                  |
| Tightening validation (max length `100 → 50`)         | Previously valid requests start failing               |
| Changing **units or format**                          | Dollars → cents, UTC → local time                     |
| Changing default sort or page size                    | Silently alters results                               |
| Changing Problem Details `type` URI                   | Breaks programmatic error handling                    |

---

## 5. Expand-and-Contract (Parallel Change)

When you must rename, split, or retype a field **without** a new API version, use three phases:

```text
1. EXPAND     Add new field alongside old (both work)
2. MIGRATE    Move clients to new field; monitor usage
3. CONTRACT   Deprecate, confirm zero usage, remove old field
```

### Example: `fullName` → `firstName` + `lastName`

**Expand** — return both, accept either on writes:

```json
{
  "id": "usr_42",
  "fullName": "Jane Doe",
  "firstName": "Jane",
  "lastName": "Doe"
}
```

- Mark `fullName` with `deprecated: true` in OpenAPI.
- Keep your **domain model clean** — map the deprecated field only in the API DTO:

```csharp
public sealed record User(Guid Id, string FirstName, string LastName);

public sealed record UserResponse(
    Guid Id,
    [property: Obsolete("Use firstName and lastName.")] string FullName,
    string FirstName,
    string LastName);
```

**Migrate** — track who still sends/uses `fullName` and guide them over.

**Contract** — remove `fullName` once usage drops to zero:

```json
{ "id": "usr_42", "firstName": "Jane", "lastName": "Doe" }
```

---

## 6. Practical Evolution Patterns

### Primitive → Object

Don't change `"total": 149.90` into an object in place — add a new field instead:

```json
{
  "total": 149.9,
  "totalMoney": { "amount": "149.90", "currency": "USD" }
}
```

### Evolving Enums

- Use descriptive **strings**, not integers (`"shipped"`, not `2`).
- Document response enums as **extensible** — new values may appear later.
- In strongly typed clients, map unknown values to an `Unknown` fallback.

### Tightening Validation

Log violations **first** to see if real clients exceed the new limit. Warn them, then enforce (or apply the stricter rule only in `/v2`).

### New Endpoint vs. Overloaded Flags

```text
❌ POST /v1/orders  { "isBulk": true, "orders": [...] }
✅ POST /v1/orders/bulk
```

---

## 7. Designing APIs That Are Easy to Evolve

| Design Choice     | Hard to Evolve ❌            | Easy to Evolve ✅                          |
| ----------------- | ---------------------------- | ------------------------------------------ |
| List response     | `[ ... ]` (bare array)       | `{ "data": [...], "nextCursor": "..." }`   |
| Mutation response | `true` / `"ok"`              | `{ "id": "...", "status": "..." }`         |
| Money             | `19.99` (float, no currency) | `{ "amount": "19.99", "currency": "USD" }` |
| Timestamps        | Local / custom string        | ISO 8601 UTC (`2026-02-01T14:30:00Z`)      |
| IDs               | Exposed DB auto-increment    | Opaque string / UUID                       |
| Enums             | Integers (`0, 1, 2`)         | Strings (`"pending"`)                      |
| Payloads          | Serialized DB entities       | Dedicated API DTOs                         |
| Errors            | `{ "error": "bad" }`         | RFC 9457 `ProblemDetails`                  |

---

## 8. Catching Breaking Changes Automatically

- **OpenAPI diffing in CI (`oasdiff`)** — fails the PR on removed routes, renamed fields, type changes, new required fields, or tighter constraints:

```bash
oasdiff breaking openapi-base.yaml openapi-pr.yaml
```

- **Consumer-driven contract tests (Pact)** — verifies you don't break fields real consumers actually read.
- **Golden payload tests** — replay saved historical client requests against the new server build.
- **Deprecation telemetry** — log `client_id` whenever a deprecated endpoint or request field is used so you know when removal is safe.

> Note: Servers can't see which **response** fields a client reads — coordinate directly with consumers before removing response fields.

---

## 9. Evolution vs. Versioning

Decide in this order:

```text
Need to change the API
├── Additive (optional field / new endpoint)?   ──► Just add it. ✅
├── Can use Expand-and-Contract?                ──► Expand → migrate → contract. ✅
└── Truly incompatible contract?                ──► New major version (/v2).
```

For retiring old endpoints or versions (with `Deprecation` / `Sunset` / `Link` headers, migration guides, brownouts, and `410 Gone`), see _API Versioning_.

---

## 10. Common Mistakes

| Mistake                                | Fix                                             |
| -------------------------------------- | ----------------------------------------------- |
| Renaming/removing a field in place     | Use **Expand-and-Contract**                     |
| Returning bare JSON arrays for lists   | Wrap in `{ "data": [...], ... }`                |
| Rejecting unknown response fields      | Follow **Tolerant Reader**                      |
| Ignoring behavioral/unit changes       | Review semantics, not just schemas              |
| Removing deprecated items blindly      | Measure usage per client first                  |
| Bumping to `/v2` for every small tweak | Prefer additive changes and expand-and-contract |

---

## 11. Summary

- **Backward compatibility** keeps old clients working on new servers; **Hyrum's Law** warns clients rely on _all_ observable behavior.
- Follow the **Tolerant Reader** pattern (ignore unknown fields, handle unknown enums, don't parse error prose).
- Use **Expand-and-Contract** to replace fields safely: _expand_ → _migrate_ → _contract_.
- Design for evolution early: object envelopes, opaque IDs, string enums, explicit money, UTC timestamps, dedicated DTOs, RFC 9457 errors.
- Catch regressions in CI with **`oasdiff breaking`**, **Pact**, **golden payloads**, and **usage telemetry**.
- Reach for a new major version only when additive evolution and expand-and-contract cannot work.
