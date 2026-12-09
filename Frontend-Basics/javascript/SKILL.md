---
name: javascript
description: >-
  Boas práticas de JavaScript moderno (ES2023+): imutabilidade, async/await
  com AbortController, segurança contra XSS, tratamento de erros tipado e
  prevenção de memory leaks. Use esta skill ao escrever ou revisar JS vanilla.
---

# JavaScript Moderno (ES2023+)

Padrões de produção para JavaScript assíncrono, seguro, imutável e livre de vazamentos de memória.

## 1. Declarações, Imutabilidade e Controle de Fluxo

- Use `const` por padrão; `let` apenas para reatribuição explícita; nunca `var`.
- Prefira métodos imutáveis (`toSorted`, `toReversed`, `with`, `map`, `filter`) em vez de mutações in-place (`sort`, `reverse`, `splice`).
- Use `===` / `!==` sempre, Optional Chaining (`?.`) e Nullish Coalescing (`??`) para não tratar `0`, `false` ou `""` como ausentes.
- Aplique *early return* e objetos de despacho (`Map` ou dicionário) no lugar de cadeias longas de `if/else` ou `switch`.

## 2. Assincronicidade, Concorrência e Cancelamento

- O `fetch` **não rejeita** em HTTP 4xx/5xx; sempre valide `if (!res.ok)` e lance um erro contextualizado.
- Sempre passe `AbortSignal` (`AbortController` ou `AbortSignal.timeout(5000)`) para cancelar requisições obsoletas (ex.: busca incremental) e evitar race conditions.
- Execute I/O independente em paralelo com `Promise.all` (falha rápida) ou `Promise.allSettled` (tolerante a falhas parciais) — nunca faça `await` sequencial dentro de `for` sem necessidade de ordem.

```javascript
async function fetchJson(url, { signal, timeoutMs = 5000 } = {}) {
  const combined = signal
    ? AbortSignal.any([signal, AbortSignal.timeout(timeoutMs)])
    : AbortSignal.timeout(timeoutMs);

  const res = await fetch(url, { signal: combined });
  if (!res.ok) throw new Error(`HTTP ${res.status} ao acessar ${url}`);
  return res.json();
}
```

## 3. Segurança no DOM e Prevenção de Memory Leaks

- Use `textContent` ou APIs de criação de nós (`document.createElement`) para dados dinâmicos; nunca interpole entrada externa em `innerHTML`, `outerHTML` ou `insertAdjacentHTML` (risco de XSS).
- Use **Event Delegation** no contêiner pai para listas dinâmicas em vez de anexar centenas de listeners individuais.
- Sempre remova listeners (`AbortController` no `addEventListener(event, fn, { signal })`), `setInterval` e `MutationObserver` ao destruir componentes/views.
- Use `structuredClone()` para cópia profunda segura em vez de `JSON.parse(JSON.stringify(...))` (que perde `Date`, `Map`, `Set` e `undefined`).

## Checklist de Validação

- [ ] Toda chamada `fetch` verifica `res.ok`, possui timeout e trata `AbortError`?
- [ ] Nenhum dado não confiável chega a `innerHTML` ou `eval`/`new Function`?
- [ ] Loops assíncronos independentes usam `Promise.all`/`allSettled` em vez de `await` serial?
- [ ] Listeners e timers possuem cleanup explícito?
