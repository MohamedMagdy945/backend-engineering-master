# Project References & Dependency Direction

## 1. The Rule

Dependencies always point **inward** toward business logic. `Domain` depends on nothing.

```text
          ┌──────────────────┐
          │    MyApp.Api     │
          └────┬────────┬────┘
               │        │
               ▼        ▼
┌───────────────────┐  ┌──────────────────┐
│ MyApp.Application │◄─┤MyApp.Infrastruct.│
└─────────┬─────────┘  └────────┬─────────┘
          │                     │
          ▼                     │
  ┌───────────────┐             │
  │ MyApp.Domain  │◄────────────┘
  └───────────────┘
```

| Project | References |
|---|---|
| `MyApp.Domain` | *(none)* |
| `MyApp.Application` | `Domain` |
| `MyApp.Infrastructure` | `Application` *(and transitively `Domain`)* |
| `MyApp.Api` | `Application`, `Infrastructure` *(only for DI wiring)* |
| `MyApp.UnitTests` | `Domain`, `Application` |
| `MyApp.IntegrationTests` | `Api` |

---

## 2. Adding References With the CLI

```bash
dotnet add src/MyApp.Application    reference src/MyApp.Domain
dotnet add src/MyApp.Infrastructure reference src/MyApp.Application
dotnet add src/MyApp.Api            reference src/MyApp.Application src/MyApp.Infrastructure

dotnet add tests/MyApp.UnitTests        reference src/MyApp.Domain src/MyApp.Application
dotnet add tests/MyApp.IntegrationTests reference src/MyApp.Api
```

---

## 3. Why `Api` References `Infrastructure`

`MyApp.Api` is the **composition root** — it calls `builder.Services.AddInfrastructure(configuration)` in `Program.cs`.

- Endpoints/controllers should **never** import `Infrastructure` types (like `AppDbContext`) directly.
- They depend only on `Application` services, handlers, and interfaces.

> Tip: In .NET, project references are **transitive**. To prevent `Api` code from accidentally calling `Infrastructure` internals, mark implementation classes `internal` (expose only the `AddInfrastructure(...)` extension method as `public`).

---

## 4. Enforcing Boundaries With Tests

Use `NetArchTest.Rules` in a unit test so broken dependencies fail CI:

```csharp
[Fact]
public void Domain_Should_Not_Depend_On_Other_Layers()
{
    var result = Types.InAssembly(typeof(DomainMarker).Assembly)
        .ShouldNot()
        .HaveDependencyOnAny("MyApp.Application", "MyApp.Infrastructure", "MyApp.Api")
        .GetResult();

    Assert.True(result.IsSuccessful);
}
```

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| `Domain` referencing `Infrastructure` or EF Core | Keep `Domain` pure; put EF config in `Infrastructure` |
| `Application` referencing `Api` or `Microsoft.AspNetCore.*` | Pass primitives/interfaces into `Application` |
| Making `Infrastructure` classes `public` everywhere | Make them `internal`; expose via DI extensions |
| Circular project references | Extract shared abstractions inward to `Application` or `Domain` |
