---
name: react
description: >-
  Boas práticas de React moderno (18/19+): modelagem de estado sem redundância,
  Hooks e useEffect sem anti-padrões, composição, Error Boundaries, performance
  e React Query/TanStack para server state. Use esta skill em projetos React.
---

# React Moderno: Arquitetura e Performance

Diretrizes de engenharia para evitar re-renders desnecessários, efeitos frágeis e bugs de sincronização de estado no React.

## 1. Modelagem de Estado (Sem Estado Redundante)

- **Nunca duplique estado derivado**: se algo pode ser calculado durante a renderização a partir de `props` ou `state`, calcule inline (ou com `useMemo` apenas se for O(n log n)+ pesado). Não use `useState` + `useEffect` para sincronizar valores derivados.
- Separe **Client State** (UI local, modais, filtros -> `useState`/`useReducer`/Zustand) de **Server State** (cache, retry, invalidação, loading -> TanStack Query / SWR).
- Use `key` baseada em ID único e estável em listas; para resetar intencionalmente o estado de um formulário/componente quando o item muda, passe `key={selectedId}` no componente.

```tsx
// Errado: estado derivado via useEffect causa render extra e flash de UI
const [fullName, setFullName] = useState('');
useEffect(() => setFullName(`${first} ${last}`), [first, last]);

// Correto: cálculo direto na renderização
const fullName = `${first} ${last}`;
```

## 2. `useEffect` Apenas para Sincronização Externa

- Use `useEffect` apenas para conectar a sistemas externos (DOM manual, WebSockets, listeners globais, timers). Ações disparadas pelo usuário pertencem aos **event handlers**.
- Sempre implemente cleanup (`AbortController` em fetches, `clearInterval`, `removeEventListener`) para evitar race conditions em StrictMode e desmontagens rápidas.
- Nunca defina componentes dentro de outros componentes (remonta o subtree e perde estado/foco a cada render).

## 3. Composição, Resiliência e Performance

- Prefira **composição** (`children`, slots via props) para evitar *prop drilling* e evitar que mudanças de estado no pai re-renderizem filhos pesados.
- Envolva áreas independentes da UI com **Error Boundaries** e `<Suspense>` com fallbacks significativos.
- Use `React.lazy()` para code splitting de rotas e modais pesados.
- Para listas com >100 itens complexos, use virtualização (`@tanstack/react-virtual`).

## Checklist de Validação

- [ ] Existe algum `useEffect` apenas copiando props/state para outro `useState`?
- [ ] Requisições dentro de efeitos usam `AbortController` no cleanup?
- [ ] Server state usa cache/invalidação adequada (sem `useEffect` manual frágil)?
- [ ] Listas possuem `key` estável (não índice) e componentes não são declarados dentro de outros?
