---
name: aspnet
description: >-
  Boas práticas de ASP.NET Core (.NET 8/9+): async com CancellationToken,
  IHttpClientFactory, EF Core (AsNoTracking, projeções, split queries), Options
  Pattern validado e IExceptionHandler. Use esta skill em projetos .NET/C#.
---

# ASP.NET Core (.NET 8+)

Diretrizes de engenharia para APIs .NET de alta performance, sem thread pool starvation e com acesso a dados eficiente.

## 1. Async/Await e Thread Pool

- Propague `CancellationToken` de todos os endpoints até EF Core (`ToListAsync(ct)`), Dapper e `HttpClient` para cancelar trabalho inútil quando o cliente desconectar.
- **Nunca** bloqueie código assíncrono com `.Result`, `.Wait()` ou `.GetAwaiter().GetResult()` (causa *thread pool starvation* e deadlocks).
- Use `IHttpClientFactory` (ou Typed Clients com `Microsoft.Extensions.Http.Resilience` / Polly) — nunca instancie `new HttpClient()` por requisição (esgota sockets / `TIME_WAIT`).

## 2. Entity Framework Core de Alta Performance

- Use `.AsNoTracking()` em toda consulta somente leitura (ou `QueryTrackingBehavior.NoTracking` globalmente no `DbContext` de leitura).
- Projete DTOs diretamente no SQL com `.Select(x => new Dto(...))` em vez de carregar entidades inteiras na memória.
- Em múltiplos `.Include()` em coleções (`1:N`), evite explosão cartesiana usando `.AsSplitQuery()` quando apropriado.
- Evite `IEnumerable` antes de filtrar (`.Where(...)` deve rodar em `IQueryable` no banco, nunca após `ToListAsync()`).

```csharp
var orders = await db.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == customerId)
    .Select(o => new OrderSummaryDto(o.Id, o.Total, o.CreatedAt))
    .ToListAsync(ct);
```

## 3. Configuração, DI e Erros

- Valide configurações no startup com Options Pattern:
  `builder.Services.AddOptions<MyOptions>().BindConfiguration("MySection").ValidateDataAnnotations().ValidateOnStart();`
- Centralize erros com `IExceptionHandler` retornando `ProblemDetails` (RFC 7807) sem vazar stack traces em produção.
- Nunca injete `DbContext` (`Scoped`) em serviços `Singleton`.

## Checklist de Validação

- [ ] Zero usos de `.Result` / `.Wait()` e `new HttpClient()` manual?
- [ ] `CancellationToken` propagado ponta a ponta?
- [ ] Consultas de leitura usam `AsNoTracking()` e projeção `.Select()`?
