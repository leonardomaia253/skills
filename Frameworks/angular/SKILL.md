---
name: angular
description: >-
  Boas práticas de Angular moderno (17/18/19+): Standalone Components, Signals,
  @if/@for/@defer, RxJS interop (toSignal, takeUntilDestroyed), inject() e
  ChangeDetection OnPush. Use esta skill em projetos Angular.
---

# Angular Moderno: Signals, RxJS e OnPush

Diretrizes para aplicações Angular reativas, com bundle enxuto e zero vazamentos de memória.

## 1. Arquitetura Standalone e Template Moderno

- Use **Standalone Components** por padrão e lazy loading via `loadComponent` / `loadChildren`.
- Use o controle de fluxo nativo (`@if`, `@for (...; track item.id)`, `@switch`) e **`@defer (on viewport)`** para adiar carregamento de blocos pesados no bundle inicial.
- Use `inject()` em vez de injeção no `constructor` para compor serviços de forma limpa inclusive em funções utilitárias e guards.

## 2. Signals + RxJS (Fronteira Clara)

- **Signals** (`signal`, `computed`, `effect`) para estado síncrono de UI, inputs (`input()`, `model()`) e estado derivado sem subscriptions.
- **RxJS** para fluxos assíncronos orientados a eventos/tempo (HTTP, `debounceTime`, `switchMap` para buscas, `exhaustMap` para submits evitando duplo clique).
- Converta Observables para Signals com `toSignal()` ou consuma com `async` pipe. Se precisar de `.subscribe()`, **sempre** use `takeUntilDestroyed()` (`@angular/core/rxjs-interop`).

```ts
// Busca cancelável sem memory leak
private readonly searchService = inject(SearchService);
readonly query = signal('');
readonly results = toSignal(
  toObservable(this.query).pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((q) => this.searchService.search(q))
  ),
  { initialValue: [] }
);
```

## 3. Change Detection e Formulários

- Configure `changeDetection: ChangeDetectionStrategy.OnPush` em **todos** os componentes.
- Nunca chame métodos no template (`{{ formatPrice(item) }}`); use `computed()` ou Pipes puros.
- Use **Reactive Forms** fortemente tipados (`NonNullableFormBuilder`) para formulários complexos.

## Checklist de Validação

- [ ] Todos os componentes usam `ChangeDetectionStrategy.OnPush`?
- [ ] Todo `@for` usa `track` por ID único (não `$index` em listas mutáveis)?
- [ ] Toda subscription manual usa `takeUntilDestroyed()`?
- [ ] Submits de formulário usam `exhaustMap` (e buscas usam `switchMap`)?
