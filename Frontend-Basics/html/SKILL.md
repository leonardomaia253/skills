---
name: html
description: >-
  Boas práticas de HTML5 semântico, acessibilidade (WCAG 2.2 AA / WAI-ARIA),
  formulários resilientes, SEO técnico e Core Web Vitals (LCP/CLS). Use esta
  skill ao criar, revisar ou refatorar estruturas de marcação HTML.
---

# HTML5 Semântico, Acessível e Performático

Padrões de engenharia para marcação HTML resiliente, navegável por teclado/leitores de tela e otimizada para Core Web Vitals.

## 1. Semântica e Estrutura de Landmarks

- Use landmarks HTML5 (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`) e garanta **apenas um `<main>` visível** por documento.
- Mantenha hierarquia sequencial de headings (`<h1>` -> `<h2>` -> `<h3>`) sem pular níveis por estética (estilize com CSS, não trocando `<h2>` por `<h4>`).
- **Regra de ouro de interação**: `<a href="...">` navega; `<button type="...">` executa ações. Nunca use `<div>` ou `<span>` com `onclick`.

```html
<!-- Errado: div clicável sem semântica, foco ou suporte a teclado -->
<div class="btn" onclick="save()">Salvar</div>

<!-- Correto: botão nativo com type explícito -->
<button type="button" class="btn">Salvar</button>
```

## 2. Acessibilidade (WCAG 2.2 AA & WAI-ARIA)

- Defina `<html lang="pt-BR">` para pronúncia correta em leitores de tela.
- Toda `<img>` informativa exige `alt` descritivo; imagens puramente decorativas exigem `alt=""` (nunca omita o atributo `alt`).
- Todo controle de formulário precisa de `<label for="id">` explícito; use `aria-describedby` para associar mensagens de erro ou ajuda.
- **Primeira Regra do ARIA**: nunca use `role` ou `aria-*` quando existir elemento HTML nativo equivalente. Use `aria-live="polite"` para notificações dinâmicas (toasts/status) sem roubar foco.

## 3. Formulários Resilientes

- Use `type` semântico (`email`, `tel`, `url`, `search`, `number`) e `inputmode` (`numeric`, `decimal`) para acionar o teclado correto no mobile.
- Sempre defina `autocomplete` padrão (`name`, `email`, `current-password`, `new-password`, `one-time-code`).
- Agrupe controles relacionados com `<fieldset>` e `<legend>`.

## 4. Core Web Vitals (LCP & CLS) e Segurança

- **Evite CLS**: defina `width` e `height` (ou `aspect-ratio` via CSS) em toda `<img>`, `<video>` e `<iframe>`.
- **Otimize LCP**: na imagem principal acima da dobra (*hero*), use `fetchpriority="high"` e **não** use `loading="lazy"`; use `loading="lazy"` e `decoding="async"` apenas nas imagens abaixo da dobra.
- Scripts não críticos devem usar `defer` ou `type="module"` para não bloquear o parser.
- Links externos com `target="_blank"` devem incluir `rel="noopener noreferrer"` para evitar *tabnabbing* em navegadores legados.

## Checklist de Validação

- [ ] Navegação completa funciona via `Tab`, `Shift+Tab`, `Enter`, `Space` e `Esc`?
- [ ] Imagens acima da dobra têm dimensões explícitas e `fetchpriority="high"` (sem `loading="lazy"`)?
- [ ] Todos os inputs têm `<label for>` e mensagens de erro ligadas por `aria-describedby`?
- [ ] Nenhum `<button>` dentro de `<form>` está sem `type="button"` quando não deve submeter?
