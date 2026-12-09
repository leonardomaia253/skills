---
name: go
description: >-
  Boas práticas de Go (1.22+): tratamento de erros com %w/errors.Is,
  context.Context, concorrência sem goroutine leaks (errgroup), timeouts
  HTTP e detecção de race conditions (-race). Use esta skill em projetos Go.
---

# Go (Golang): Concorrência e Confiabilidade

Diretrizes idiomáticas para serviços Go de baixa latência, resilientes e livres de *data races* ou *goroutine leaks*.

## 1. Tratamento de Erros e `context.Context`

- Nunca ignore erros com `_` sem comentário explícito; envolva erros com contexto usando `fmt.Errorf("fetch user %s: %w", id, err)` e inspecione com `errors.Is` / `errors.As`.
- Propague `ctx context.Context` como **primeiro parâmetro** em toda operação de I/O, banco e rede; nunca armazene `context.Context` dentro de uma struct.
- Em handlers HTTP, use `r.Context()` para que o cancelamento do cliente interrompa queries no banco automaticamente.

## 2. Concorrência sem Vazamentos (Goroutine Leaks)

- **Regra de ouro**: nunca inicie uma goroutine sem garantir como ela termina. Use `errgroup.WithContext(ctx)` para coordenar tarefas paralelas com cancelamento automático no primeiro erro.
- Sempre proteja slices/maps compartilhados com `sync.Mutex`/`sync.RWMutex` ou channels com dono único; **nunca** confie em inspeção visual — rode `go test -race ./...`.

```go
g, ctx := errgroup.WithContext(parentCtx)
for _, id := range ids {
    g.Go(func() error {
        return processItem(ctx, id)
    })
}
if err := g.Wait(); err != nil {
    return fmt.Errorf("batch failed: %w", err)
}
```

## 3. Rede, Timeouts e Design

- `http.DefaultClient` e `&http.Server{}` padrão **não possuem timeout**. Sempre configure `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout` no servidor e `Timeout` no `http.Client`.
- Aceite interfaces pequenas no consumidor; retorne structs concretas no produtor.
- Rode `golangci-lint` e `go vet ./...` no pipeline de CI.

## Checklist de Validação

- [ ] `go test -race ./...` e `go vet ./...` passam sem avisos?
- [ ] `http.Server` e `http.Client` têm timeouts explícitos configurados?
- [ ] Toda goroutine possui mecanismo claro de término/cancelamento via `ctx`?
