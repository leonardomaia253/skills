---
name: bootstrap
description: >-
  Boas práticas de Bootstrap 5: sistema de Grid responsivo, utilitários,
  customização enxuta via Sass (tree-shaking de CSS), CSS Variables, dark mode
  e acessibilidade. Use esta skill ao construir interfaces com Bootstrap.
---

# Bootstrap 5: Arquitetura e Customização

Diretrizes para extrair o máximo do Bootstrap 5 sem inflar o bundle CSS nem criar conflitos de especificidade.

## 1. Grid, Espaçamento e Utilitários

- Mantenha estritamente a estrutura `.container` (ou `.container-fluid`) -> `.row` -> `.col-*`. Nunca aninhe `.row` diretamente dentro de `.row` sem uma `.col-*` intermediária.
- Use gutters responsivos (`g-3`, `gx-md-4`) em vez de margens manuais nas colunas.
- Para alinhamentos unidimensionais simples (navbars, cards, grupos de botões), use utilitários Flex (`d-flex`, `align-items-center`, `gap-2`) sem criar um grid completo.

## 2. Customização Profissional via Sass (Bundle Enxuto)

- Em produção, **não** importe o `bootstrap.css` inteiro se usar apenas parte dos componentes. Importe apenas os parciais necessários no seu `custom.scss`:

```scss
// 1. Funções primeiro
@import "bootstrap/scss/functions";
// 2. Suas variáveis sobrescritas antes de defaults
$primary: #0f62fe;
$enable-negative-margins: true;
// 3. Variáveis, maps, mixins e utilitários obrigatórios
@import "bootstrap/scss/variables";
@import "bootstrap/scss/variables-dark";
@import "bootstrap/scss/maps";
@import "bootstrap/scss/mixins";
@import "bootstrap/scss/utilities";
// 4. Apenas os componentes usados + utilities API
@import "bootstrap/scss/grid";
@import "bootstrap/scss/buttons";
@import "bootstrap/scss/utilities/api";
```

- Nunca sobrescreva estilos do Bootstrap usando `!important` ou editando arquivos em `node_modules`.
- Aproveite **CSS Variables** (`--bs-primary`, `--bs-body-bg`) e `data-bs-theme="dark"` para temas dinâmicos em runtime.

## 3. JavaScript e Frameworks SPA

- Em React/Vue/Angular, **não** importe `bootstrap.bundle.min.js` manipulando o DOM por fora do Virtual DOM; controle estado (`show`, foco, `aria-expanded`) pelo framework ou use wrappers dedicados.
- Em HTML estático, use `<button type="button" data-bs-toggle="modal" data-bs-target="#meuModal">` em vez de `<a href="#">` para ações sem URL.

## Checklist de Validação

- [ ] A hierarquia `.container > .row > .col-*` está íntegra em todas as seções?
- [ ] Apenas os componentes Sass necessários estão importados no bundle final?
- [ ] Todos os triggers interativos sem navegação usam `<button>` com `aria-*` corretos?
