# Database & EF Core Setup

## 1. Packages (`Infrastructure` Project)

```bash
dotnet add src/MyApp.Infrastructure package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add src/MyApp.Infrastructure package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef
```

*(Swap `Npgsql.EntityFrameworkCore.PostgreSQL` for `Microsoft.EntityFrameworkCore.SqlServer` if using SQL Server.)*

---

## 2. `DbContext` & Entity Configuration

Keep `AppDbContext` in `Infrastructure`, implement an `IAppDbContext` abstraction in `Application` if you want handlers decoupled without a generic repository per entity:

```csharp
// Application/Abstractions/IAppDbContext.cs
public interface IAppDbContext
{
    DbSet<Order> Orders { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

// Infrastructure/Persistence/AppDbContext.cs
public sealed class AppDbContext(DbContextOptions<AppDbContext> options)
    : DbContext(options), IAppDbContext
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

Use separate `IEntityTypeConfiguration<T>` classes instead of polluting Domain entities with EF attributes:

```csharp
internal sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("orders");
        builder.HasKey(o => o.Id);
        builder.Property(o => o.Total).HasPrecision(18, 2);
        builder.HasIndex(o => o.UserId);
    }
}
```

---

## 3. Registration in DI

```csharp
services.AddDbContext<AppDbContext>((sp, options) =>
{
    var connectionString = configuration.GetConnectionString("Database")
        ?? throw new InvalidOperationException("ConnectionStrings:Database is missing.");

    options.UseNpgsql(connectionString, npgsql =>
        npgsql.EnableRetryOnFailure(maxRetryCount: 3));
});

services.AddScoped<IAppDbContext>(sp => sp.GetRequiredService<AppDbContext>());
```

---

## 4. Migrations Workflow

```bash
# Create migration
dotnet ef migrations add InitialCreate \
  --project src/MyApp.Infrastructure \
  --startup-project src/MyApp.Api \
  --output-dir Persistence/Migrations

# Apply locally
dotnet ef database update \
  --project src/MyApp.Infrastructure \
  --startup-project src/MyApp.Api

# Production: generate idempotent SQL script in CI
dotnet ef migrations script --idempotent \
  --project src/MyApp.Infrastructure \
  --startup-project src/MyApp.Api \
  -o migrate.sql
```

> Production note: Avoid calling `db.Database.Migrate()` blindly on startup when running **multiple replicas** — concurrent instances can race. Prefer running a migration job or idempotent SQL script during deployment (safe to auto-migrate only in `Development`).

---

## 5. Practical Defaults

- Use `.AsNoTracking()` for read-only queries.
- Always pass `CancellationToken` to `ToListAsync(ct)`, `FirstOrDefaultAsync(ct)`, `SaveChangesAsync(ct)`.
- Set explicit decimal precision, max string lengths, and indexes on foreign keys/filter columns.
- Never log sensitive query parameters (`EnableSensitiveDataLogging()`) in `Production`.

---

## 6. Common Mistakes

| Mistake | Fix |
|---|---|
| Putting `[Table]` / `[Column]` attributes on Domain entities | Use `IEntityTypeConfiguration<T>` in `Infrastructure` |
| Auto-migrating on startup in multi-replica production | Run idempotent SQL / migration step in CI/CD |
| Missing `AsNoTracking()` on read queries | Default reads to `AsNoTracking()` |
| Creating a generic `IRepository<T>` wrapping `DbSet<T>` | Use `IAppDbContext` or focused query/repo abstractions |
| Sharing one `DbContext` across parallel tasks | One `DbContext` per unit of work / request (not thread-safe) |
