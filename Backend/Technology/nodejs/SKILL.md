---
name: nodejs
description: >-
  Boas práticas de Node.js (20/22 LTS): Event Loop não-bloqueante, Streams com
  pipeline, validação por schema, segurança de APIs, logs estruturados e
  graceful shutdown. Use esta skill ao construir serviços backend em Node.js.
---

# Node.js: Resiliência, Segurança e Performance

Padrões de produção para serviços Node.js de alta concorrência sem bloqueio do Event Loop.

## 1. Event Loop, CPU e Streams

- **Regra de ouro**: o Event Loop é single-thread. Nunca execute `*Sync` (`fs.readFileSync`, `crypto.pbkdf2Sync`) ou `JSON.parse`/`regex` gigantes em rotas de requisição (previna ReDoS).
- Para arquivos/payloads grandes, use `stream/promises.pipeline()` com *backpressure* automático em vez de carregar buffers inteiros na RAM.
- Delegue tarefas pesadas de CPU (criptografia, imagem, PDF) para `worker_threads` ou filas assíncronas.

## 2. Tratamento de Erros e Graceful Shutdown

- Centralize erros operacionais vs bugs de programação em um handler global; nunca retorne `err.stack` ao cliente em produção.
- Implemente **Graceful Shutdown** ao receber `SIGTERM`/`SIGINT`:

```javascript
async function shutdown(signal) {
  logger.info({ signal }, 'Iniciando graceful shutdown');
  server.close(async () => {
    await dbPool.end();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 10_000).unref();
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

## 3. Segurança, Validação e Observabilidade

- Valide entrada (`body`, `query`, `params`) na borda da API com **Zod** / **Ajv** descartando campos extras não declarados.
- Configure `helmet`, CORS com allowlist explícita, rate limiting e limite de payload (`100kb` padrão).
- Use **Pino** para logs JSON estruturados e `AsyncLocalStorage` para propagar `requestId`/`traceId` automaticamente sem passar `req` por todas as camadas.

## Checklist de Validação

- [ ] Zero chamadas `*Sync` no caminho de requisições HTTP?
- [ ] Todos os endpoints validam entrada por schema estrito?
- [ ] `SIGTERM` fecha servidor HTTP + pools de banco com timeout de fallback?
