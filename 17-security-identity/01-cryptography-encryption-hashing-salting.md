# Cryptography: Encryption vs Hashing vs Salting

## 1. Quick Comparison

People often mix up **encoding**, **hashing**, **salting**, and **encryption**. They solve different problems:

| Concept | Reversible? | Needs a Key? | Purpose | Examples |
|---|---|---|---|---|
| **Encoding** | ✅ Yes (by anyone) | ❌ No | Format data for transport | Base64, URL encoding |
| **Hashing** | ❌ No (one-way) | ❌ No | Integrity checks, passwords | SHA-256, Argon2id, bcrypt |
| **Salting** | — | — | Makes password hashes unique | Random bytes per user |
| **Encryption** | ✅ Yes (with key) | ✅ Yes | Confidentiality (hide data) | AES-256-GCM, RSA, ECC |
| **Signing / HMAC** | ❌ No | ✅ Yes | Integrity + authenticity | HMAC-SHA256, ECDSA |

```text
Need to read it later?        ──► Encryption  (two-way)
Only need to verify a match?  ──► Hashing     (one-way) + Salt for passwords
Only need safe formatting?    ──► Encoding    (NOT security)
Need to prove who sent it?    ──► Signature / HMAC
```

---

## 2. Encoding (Not Security)

Encoding transforms data so systems can safely transport or display it. Anyone can reverse it — it provides **zero confidentiality**.

```text
"admin:secret"  ──Base64──►  "YWRtaW46c2VjcmV0"  ──Base64 decode──►  "admin:secret"
```

> Note: Never treat Base64 (e.g., JWT payloads or Basic Auth headers) as hidden or encrypted.

---

## 3. Hashing (One-Way)

A hash function turns any input into a **fixed-size fingerprint**.

```text
"hello"   ──SHA-256──►  2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
"hello!"  ──SHA-256──►  ce06092fb948d9ffac7d1a376e404b26b7575bcc11ee05a4615fef4fec3a308b
```

Key properties:

- **One-way** — you can't reverse a hash back into the original input.
- **Deterministic** — same input always produces the same hash.
- **Avalanche effect** — a tiny change produces a completely different hash.
- **Collision-resistant** — practically impossible to find two inputs with the same hash.

### Fast vs. Slow Hashes (Critical Distinction)

| Type | Algorithms | Use For |
|---|---|---|
| **Fast hashes** | SHA-256, SHA-512 | File checksums, ETags, digital signatures, API key lookup |
| **Slow (memory-hard) hashes** | **Argon2id**, **bcrypt**, **scrypt**, PBKDF2 | **Passwords** (slows down brute-force attacks) |
| **Broken — avoid** | MD5, SHA-1 | Nothing security-related |

> Note: Using plain SHA-256 for passwords lets an attacker test **billions** of guesses per second on a GPU. Always use a **password-hashing algorithm** (Argon2id is the modern default).

---

## 4. Salting (and Pepper)

### Why Hashing Alone Fails for Passwords

If two users share the same password, plain hashes match — and attackers can look up precomputed hashes in **rainbow tables**.

```text
Alice: "password123" ──► hash("password123") = e99a18...
Bob:   "password123" ──► hash("password123") = e99a18...   ❌ identical
```

### How Salting Fixes It

Generate a **unique random salt** per user, hash `password + salt`, and store the salt right next to the hash (it is **not** a secret).

```text
Alice: salt = r8K2... ──► Argon2id("password123" + r8K2...) = $argon2id$...r8K2...$x9A1...
Bob:   salt = mP4z... ──► Argon2id("password123" + mP4z...) = $argon2id$...mP4z...$q3W7...  ✅ unique
```

To verify on login:

1. Read the stored salt + hash for the user.
2. Hash the entered password with **that same salt**.
3. Compare using a **constant-time** check.

*(Modern libraries like Argon2id and bcrypt generate and embed the salt automatically.)*

> **Pepper** (optional): a secret value stored in app config/vault (not the DB) mixed into every password hash. Protects even if the DB leaks alone.

---

## 5. Encryption (Two-Way With Keys)

Encryption scrambles plaintext into ciphertext that can be decrypted **only with the right key**.

```text
"secret data" ──Encrypt(key)──► ciphertext ──Decrypt(key)──► "secret data"
```

### Symmetric vs. Asymmetric

| Aspect | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | **One** shared secret key | Key **pair**: public + private |
| **Speed** | Very fast | Much slower |
| **Key sharing** | Hard (both sides need the secret safely) | Easy (share public key openly) |
| **Algorithms** | **AES-256-GCM**, ChaCha20-Poly1305 | **RSA**, **ECDSA / Ed25519**, X25519 |
| **Best for** | Data at rest, DB columns, TLS bulk traffic | Key exchange, digital signatures, JWTs |

### Hybrid Encryption (How TLS Works)

Real systems combine both: use **asymmetric** encryption once to securely agree on a temporary **symmetric** key, then use fast **symmetric** encryption for all actual data.

---

## 6. Digital Signatures & HMAC

Encryption hides data; **signatures/HMACs** prove data wasn't altered and came from the expected sender.

| Mechanism | Key Type | Example Use |
|---|---|---|
| **HMAC-SHA256** | Shared secret (both sides know it) | Webhook verification, `HS256` JWTs |
| **Digital Signature** (RSA / Ed25519 / ECDSA) | Private key signs, public key verifies | `RS256` / `ES256` JWTs, TLS certificates, software releases |

---

## 7. Quick .NET Examples

### Fast Hash (SHA-256)

```csharp
byte[] hash = SHA256.HashData(Encoding.UTF8.GetBytes("hello"));
string hex = Convert.ToHexString(hash);
```

### Password Hashing (built-in ASP.NET Core `PasswordHasher<T>`)

Uses PBKDF2 with a random per-user salt automatically:

```csharp
var hasher = new PasswordHasher<User>();

string storedHash = hasher.HashPassword(user, plainPassword);
var result = hasher.VerifyHashedPassword(user, storedHash, loginPassword);
bool isValid = result is PasswordVerificationResult.Success
                      or PasswordVerificationResult.SuccessRehashNeeded;
```

### Constant-Time Comparison

Prevents **timing attacks** when comparing API keys, HMACs, or tokens:

```csharp
bool match = CryptographicOperations.FixedTimeEquals(expectedBytes, actualBytes);
```

### Random Keys / Tokens

Use a cryptographic RNG — never `System.Random`:

```csharp
byte[] key = RandomNumberGenerator.GetBytes(32); // 256-bit key
```

---

## 8. Common Mistakes

| Mistake | Fix |
|---|---|
| Treating Base64 as encryption | Use AES-256-GCM / ChaCha20-Poly1305 |
| Hashing passwords with MD5, SHA-1, or plain SHA-256 | Use **Argon2id**, **bcrypt**, or PBKDF2 |
| Encrypting passwords instead of hashing them | Always **hash** passwords (you shouldn't need to read them) |
| Using one static salt for all users | Generate a **unique random salt** per user |
| Comparing hashes/tokens with `==` | Use `CryptographicOperations.FixedTimeEquals` |
| Rolling your own crypto or using `System.Random` | Use proven libraries and `RandomNumberGenerator` |
| Hardcoding encryption keys in code or Git | Store keys in a secrets manager / KMS |

---

## 9. Summary

- **Encoding** (Base64) is for formatting, **not** security.
- **Hashing** is one-way: use fast hashes (SHA-256) for integrity, and **slow salted hashes** (Argon2id / bcrypt / PBKDF2) for passwords.
- **Salting** adds unique random bytes per user so identical passwords produce different hashes and rainbow tables fail.
- **Encryption** is two-way with keys: **symmetric** (AES-256-GCM) for fast bulk data, **asymmetric** (RSA/ECC) for key exchange and signatures — real systems like TLS combine both.
- **HMAC & digital signatures** prove integrity and authenticity without necessarily hiding the payload.
- Never roll your own crypto, always use `RandomNumberGenerator`, and compare secrets in constant time.
