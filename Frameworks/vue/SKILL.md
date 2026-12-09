---
name: vue
description: >-
  Boas práticas de Vue 3: Composition API com <script setup lang="ts">,
  reatividade correta (ref/shallowRef/computed/toRefs), defineModel, Pinia e
  prevenção de vazamentos em watchers. Use esta skill em projetos Vue 3.
---

# Vue 3: Composition API e Reatividade

Padrões de engenharia para código Vue 3 tipado, idiomático, modular e livre de armadilhas de reatividade.

## 1. Reatividade Previsível

- Use `ref()` como padrão (funciona para primitivos e objetos); use `shallowRef()` para estruturas grandes imutáveis (ex.: tabelas extensas, instâncias de gráficos/mapas) evitando proxy profundo custoso.
- Ao desestruturar `reactive()` ou uma store **Pinia**, use `toRefs()` ou `storeToRefs(store)` para não perder a reatividade.
- Use `computed()` para qualquer estado derivado (puro e sem efeitos colaterais). Prefira `watch(source, cb)` explícito em vez de `watchEffect` quando quiser controle exato sobre o que dispara o efeito.

```ts
// Correto: storeToRefs preserva reatividade de estado/getters; actions são desestruturadas direto
const { items, total } = storeToRefs(cartStore);
const { addItem } = cartStore;
```

## 2. Componentes, Contratos e Composables

- Use `<script setup lang="ts">` com `defineProps<{ ... }>()` e `defineEmits<{ ... }>()` baseados em tipos TypeScript.
- Use `defineModel<T>()` (Vue 3.4+) para `v-model` bidirecional limpo sem boilerplate manual de `modelValue` + `update:modelValue`.
- Nunca mute props diretamente no filho.
- Extraia lógica reutilizável com estado/efeitos para **Composables** (`useDebounce`, `useFetch`) que limpam listeners em `onUnmounted` ou `onScopeDispose`.

## 3. Templates, Rotas e Performance

- Nunca combine `v-if` e `v-for` no mesmo elemento (`v-if` roda antes no Vue 3 e não enxerga a variável do loop); filtre antes via `computed` ou use `<template v-for>`.
- Sempre passe `:key` única e primitiva no `v-for`.
- Use `defineAsyncComponent` e dynamic imports nas rotas do `vue-router` para dividir o bundle por rota.

## Checklist de Validação

- [ ] Stores Pinia usam `storeToRefs()` ao desestruturar estado?
- [ ] Nenhum `v-if` divide o mesmo elemento com `v-for`?
- [ ] Watchers/listeners em composables têm cleanup em `onUnmounted`/`onScopeDispose`?
