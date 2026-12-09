---
name: css
description: >-
  Boas práticas de CSS moderno: Flexbox, CSS Grid, Custom Properties, Cascade
  Layers (@layer), Container Queries, especificidade baixa e animações compostas.
  Use esta skill ao estruturar arquitetura CSS, layouts responsivos ou temas.
---

# CSS Moderno e Arquitetura Escalável

Diretrizes para escrever CSS previsível, com especificidade controlada, responsivo por contexto e sem gargalos de renderização.

## 1. Arquitetura e Controle de Especificidade

- Organize a cascata com `@layer` (`@layer reset, tokens, base, components, utilities;`) para eliminar guerras de especificidade e `!important`.
- Use `:where(...)` para seletores base/reset (especificidade `0,0,0`) e `:is(...)` para agrupar seletores complexos.
- Centralize tokens de design em `:root` com Custom Properties (`--color-surface`, `--space-4`, `--z-modal`). Evite `z-index` arbitrários (`99999`).

```css
@layer reset {
  :where(*, *::before, *::after) { box-sizing: border-box; }
}
```

## 2. Layout Moderno: Grid, Flexbox e Container Queries

- **Flexbox** para eixos únicos (toolbars, alinhamento de ícone + texto); **CSS Grid** para grades bidimensionais (`grid-template-columns: repeat(auto-fit, minmax(min(280px, 100%), 1fr))`).
- Use `gap` em Flex e Grid em vez de margens negativas ou seletores `:not(:last-child)`.
- Prefira **Container Queries** (`container-type: inline-size` + `@container`) para componentes reutilizáveis que mudam de layout conforme o espaço do pai, não da viewport.
- Use propriedades lógicas (`margin-inline`, `padding-block`, `inset-inline-start`) para suporte natural a RTL/LTR.

## 3. Responsividade Fluida e Viewport Segura

- Adote **Mobile-First** com `min-width`.
- Use `clamp(min, preferido, max)` para tipografia e espaçamentos fluidos sem dezenas de breakpoints.
- Substitua `100vh` por `100dvh` (ou `min-height: 100svh`) para evitar cortes causados pela barra dinâmica em navegadores mobile.

## 4. Performance de Renderização e Acessibilidade

- **Regra dos 60/120fps**: anime exclusivamente `transform` e `opacity` (camada compositora da GPU). Nunca anime `width`, `height`, `top`, `left` ou `box-shadow` em loop.
- Use `content-visibility: auto` com `contain-intrinsic-size` em listas/seções longas fora da tela para acelerar o rendering inicial.
- Respeite preferências do SO com `@media (prefers-reduced-motion: reduce)` e mantenha `:focus-visible` sempre nítido (contraste mínimo 3:1).

## Checklist de Validação

- [ ] A especificidade está controlada (sem `#id` em estilos e sem `!important` fora de utilities)?
- [ ] Não há overflow horizontal entre `320px` e `1440px+`?
- [ ] Animações respeitam `prefers-reduced-motion` e usam apenas `transform`/`opacity`?
