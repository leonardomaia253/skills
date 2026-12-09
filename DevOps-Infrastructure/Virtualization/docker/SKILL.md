---
name: docker
description: >-
  Boas práticas de Docker: Multi-Stage Builds, imagens Distroless/Slim com
  tag fixa, usuário non-root, cache de camadas (BuildKit mounts), .dockerignore
  e sinais SIGTERM (PID 1). Use esta skill ao criar Dockerfiles e Compose.
---

# Docker: Imagens Seguras e Enxutas

Padrões de engenharia para construir containers mínimos, imutáveis, rápidos no CI e seguros em produção.

## 1. Multi-Stage Builds e Cache (BuildKit)

- Use **Multi-Stage Builds**: compile/instale no estágio `builder` e copie apenas o artefato final para a imagem de runtime (`slim`, `alpine` ou `distroless`).
- Fixe versões da imagem base (ex.: `node:22.11-bookworm-slim` ou por `@sha256:...`); nunca use `:latest`.
- Ordene camadas por frequência de mudança: copie `package*.json` / `go.mod` / `requirements.txt` antes de `COPY . .`.
- Crie `.dockerignore` bloqueando `.git`, `.env*`, `node_modules`, `dist`, `coverage`.

```dockerfile
FROM node:22-bookworm-slim AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:22-bookworm-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN useradd --system --uid 10001 appuser
COPY --from=builder --chown=appuser:appuser /app/dist ./dist
COPY --from=builder --chown=appuser:appuser /app/node_modules ./node_modules
USER 10001
CMD ["node", "dist/server.js"]
```

## 2. Segurança e Ciclo de Vida (PID 1)

- Rode sempre com usuário **não-root** (`USER 10001`).
- Nunca grave segredos na imagem (`ENV`, `ARG`, `COPY .env`). Para tokens necessários apenas no build (ex.: registry privado), use BuildKit secret mount (`RUN --mount=type=secret,id=npmrc ...`).
- Use formato JSON array no `CMD`/`ENTRYPOINT` (`["node", "dist/server.js"]`) — formato shell (`CMD node ...`) cria `/bin/sh -c` como PID 1 e impede a aplicação de receber `SIGTERM` no shutdown.

## 3. Docker Compose e Produção

- Use `depends_on` com `condition: service_healthy` + `healthcheck` real.
- Configure `logging: { driver: "json-file", options: { max-size: "10m", max-file: "3" } }` para não esgotar o disco do host.

## Checklist de Validação

- [ ] A imagem final roda como usuário non-root e sem ferramentas de build?
- [ ] Existe `.dockerignore` e zero segredos nas camadas (`docker history`)?
- [ ] `CMD`/`ENTRYPOINT` usa formato JSON array para propagar `SIGTERM`?
