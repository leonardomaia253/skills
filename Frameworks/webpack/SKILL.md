---
name: webpack
description: >-
  Boas práticas de Webpack 5: separação dev/prod, Asset Modules, cache em
  disco, splitChunks estratégico, Tree Shaking real e análise de bundle. Use
  esta skill ao configurar ou otimizar builds Webpack.
---

# Webpack 5: Build Rápido e Bundle Otimizado

Padrões de engenharia para builds reproduzíveis, rápidos no feedback local e altamente otimizados em produção.

## 1. Configuração Modular (`common`, `dev`, `prod`)

- Separe `webpack.common.js`, `webpack.dev.js` e `webpack.prod.js` com `webpack-merge`.
- **Dev**: `mode: 'development'`, `devtool: 'eval-cheap-module-source-map'`, `devServer: { hot: true, historyApiFallback: true }`.
- **Prod**: `mode: 'production'`, `devtool: 'source-map'` (ou `hidden-source-map` para enviar só ao Sentry/Datadog), `output: { clean: true, filename: '[name].[contenthash].js' }`.

## 2. Cache, Loaders e Asset Modules

- Habilite cache persistente em disco no Webpack 5 (reduz rebuilds em até 80%+):
  `cache: { type: 'filesystem' }`.
- Restrinja `babel-loader`/`ts-loader` estritamente com `include: path.resolve(__dirname, 'src')` (melhor que só `exclude`).
- Use **Asset Modules** nativos (`type: 'asset'`, `'asset/resource'`, `'asset/inline'`) no lugar dos pacotes obsoletos `file-loader`/`url-loader`.
- Em produção, use `MiniCssExtractPlugin.loader` em vez de `style-loader` para extrair CSS em arquivos cacheados e evitar FOUC.

## 3. Tree Shaking e Code Splitting Reais

- Para o **Tree Shaking** funcionar de verdade:
  1. Preserve ES Modules (`modules: false` no `@babel/preset-env`).
  2. Configure `"sideEffects": ["*.css", "*.scss"]` (ou `false`) no `package.json`.
  3. Evite *barrel files* (`index.ts` re-exportando tudo) quando estiverem puxando módulos pesados sem necessidade.
- Use `optimization.runtimeChunk: 'single'` e `splitChunks: { chunks: 'all' }` para que atualizações de código da app não invalidem o hash do chunk de `vendors`.
- Audite periodicamente com `webpack-bundle-analyzer`.

## Checklist de Validação

- [ ] `output.clean: true` e `[contenthash]` estão ativos em produção?
- [ ] `cache: { type: 'filesystem' }` e `include: src` estão configurados?
- [ ] `sideEffects` e `modules: false` estão corretos para Tree Shaking?
- [ ] `historyApiFallback: true` está ativo no `devServer` para SPAs?
