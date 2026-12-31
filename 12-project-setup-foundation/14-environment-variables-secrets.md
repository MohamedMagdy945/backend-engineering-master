# Environment Variables & Secrets

## 1. The Golden Rule

**Never commit secrets to Git** — no connection passwords, JWT signing keys, API keys, or certificates in `appsettings.json` or source code.

---

## 2. Where Secrets Live per Environment

| Environment | Tool |
|---|---|
| **Local Development** | .NET **User Secrets** (stored outside the repo) |
| **Docker / CI** | Environment variables / CI secret store (GitHub Actions Secrets) |
| **Production (Cloud)** | **Azure Key Vault**, **AWS Secrets Manager**, **GCP Secret Manager**, HashiCorp Vault |

---

## 3. Local Development With User Secrets

```bash
cd src/MyApp.Api

# Creates <UserSecretsId> in MyApp.Api.csproj (once)
dotnet user-secrets init

# Set secrets (stored in OS user profile, NEVER in repo)
dotnet user-secrets set "ConnectionStrings:Database" "Host=localhost;Database=myapp;Username=postgres;Password=devpass"
dotnet user-secrets set "Jwt:SecretKey" "replace-with-a-random-64-char-secret-key"

# Inspect / remove
dotnet user-secrets list
dotnet user-secrets remove "Jwt:SecretKey"
```

ASP.NET Core loads User Secrets automatically **only when `ASPNETCORE_ENVIRONMENT=Development`**.

---

## 4. Environment Variables (Nested Keys)

Use double underscore **`__`** to replace `:` in JSON paths (works on Linux, macOS, Windows, and Docker):

```text
appsettings.json:   ConnectionStrings:Database
Env var:            ConnectionStrings__Database

appsettings.json:   Jwt:SecretKey
Env var:            Jwt__SecretKey

appsettings.json:   Cors:AllowedOrigins:0
Env var:            Cors__AllowedOrigins__0
```

In Docker Compose, pass an untracked `.env` file (add `.env` to `.gitignore`, commit a `.env.example` with placeholder keys only):

```yaml
services:
  api:
    env_file: .env
```

---

## 5. Production Secret Hygiene

- **Fail fast** at startup if a required secret is missing (use `Options` + `.ValidateOnStart()`).
- **Least privilege** — separate secrets per environment (Dev, Staging, Prod).
- **Rotate** compromised keys immediately — removing a secret from Git history does not undo exposure.
- Add **secret scanning** (e.g., GitHub Secret Scanning, `gitleaks`) to CI/pre-commit hooks.
- Never log `IConfiguration` dumps or print secrets on startup.

---

## 6. Common Mistakes

| Mistake | Fix |
|---|---|
| Committing `appsettings.Development.json` with real keys | Use `dotnet user-secrets` locally |
| Using single underscore `_` instead of `__` for nested keys | Use double underscore (`Jwt__SecretKey`) |
| Sharing prod secrets across dev/staging | Use unique secrets per environment |
| Falling back to hardcoded `"secret123"` when missing | Fail fast on startup with `ValidateOnStart()` |
| Committing `.env` to Git | Ignore `.env`; commit `.env.example` without values |
