---
name: material-ui
description: >-
  Boas práticas de Material UI (MUI v5/v6+): ThemeProvider e createTheme com
  CSS variables, sx vs styled(), Grid/Stack, performance do Emotion e tree
  shaking. Use esta skill ao desenvolver interfaces React com MUI.
---

# Material UI (MUI)

Padrões de engenharia para temas consistentes, zero conflitos de CSS e alta performance de renderização no MUI.

## 1. Tema Centralizado e CSS Variables

- Crie o tema fora do componente (ou memoizado com `useMemo`) e envolva a raiz com `<ThemeProvider>` + `<CssBaseline />`.
- No MUI v6+, habilite `cssVariables: true` no `createTheme` para evitar flash de tema claro/escuro (SSR) e reduzir recálculos de estilo.
- Use tokens semânticos (`color: 'text.secondary'`, `bgcolor: 'background.paper'`, `p: 2`) em vez de cores hex ou pixels fixos, garantindo suporte automático a Dark Mode.

```tsx
const theme = createTheme({
  cssVariables: true,
  components: {
    MuiButton: {
      defaultProps: { disableElevation: true },
      styleOverrides: { root: { textTransform: 'none', borderRadius: 8 } },
    },
  },
});
```

## 2. Estilização: `sx` vs `styled()` vs Performance

- Use **`sx`** para ajustes pontuais e responsivos (`sx={{ p: { xs: 2, md: 3 }, gap: 2 }}`).
- Use **`styled()`** (`@mui/material/styles`) para componentes reutilizáveis com variantes; sempre use `shouldForwardProp` para não vazar props customizadas para o DOM HTML.
- **Armadilha de performance**: em listas/tabelas com dezenas ou centenas de itens, evite `sx` dinâmico com callbacks pesados em cada célula (gera injeção de CSS Emotion por item); prefira `styled()` estático ou classes CSS.

## 3. Layout, Semântica e Tree Shaking

- Use **`Stack`** para layouts em fila/coluna com `spacing` e `direction` responsivos.
- Use **`Grid`** (`Grid2` / `@mui/material/Grid` moderno) com `size={{ xs: 12, md: 6 }}` e `spacing`.
- Preserve a semântica HTML com a prop `component` (`<Typography variant="h4" component="h1">`, `<Box component="main">`).
- Para builds rápidos e tree shaking garantido sem depender de plugins Babel, prefira imports de caminho direto quando necessário (`import Button from '@mui/material/Button'`).

## Checklist de Validação

- [ ] `createTheme` não é recriado a cada render do componente raiz?
- [ ] Nenhuma cor fixa quebra o modo escuro/claro do tema?
- [ ] Listas grandes evitam `sx` complexo repetido por linha?
- [ ] Níveis de heading e landmarks usam `component="..."` semanticamente corretos?
