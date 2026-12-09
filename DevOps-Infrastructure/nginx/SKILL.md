---
name: nginx
description: >-
  Boas práticas de NGINX: reverse proxy com keepalive e X-Forwarded-*, TLS
  1.2/1.3, headers de segurança, rate limiting, compressão e validação com
  nginx -t. Use esta skill ao configurar NGINX em produção.
---

# NGINX: Reverse Proxy Seguro e Rápido

Padrões de configuração para NGINX em produção com segurança TLS, baixa latência e proteção contra sobrecarga.

## 1. Reverse Proxy e Upstreams

- Reutilize conexões com o backend usando `keepalive 32;` no bloco `upstream` combinado com `proxy_http_version 1.1;` e `proxy_set_header Connection "";` (ou `$connection_upgrade` para WebSockets).
- Repasse sempre os headers de origem e defina timeouts explícitos:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_connect_timeout 5s;
proxy_read_timeout 60s;
```

- Defina `client_max_body_size` adequado (ex.: `10m`) para evitar uploads gigantes exaurindo disco/memória.

## 2. Segurança, TLS e Rate Limiting

- Oculte versão com `server_tokens off;`.
- Force HTTPS (`return 301 https://$host$request_uri;`), habilite apenas `ssl_protocols TLSv1.2 TLSv1.3;` com cifras modernas e OCSP Stapling.
- Adicione headers de segurança: `Strict-Transport-Security`, `X-Content-Type-Options "nosniff"`, `Referrer-Policy` e `Content-Security-Policy` (atenção: headers em blocos `location` filhos sobrescrevem `add_header` do bloco `server`!).
- Proteja endpoints críticos (`/api/auth`, `/login`) com `limit_req_zone` e `limit_req ... burst=10 nodelay;`.

## 3. Cache, Compressão e Validação

- Ative `gzip on` (ou `brotli`) apenas para conteúdo textual (`application/json`, `text/css`, `application/javascript`, `image/svg+xml`).
- Assets com hash (`app.a1b2c3.js`): `Cache-Control "public, max-age=31536000, immutable"`. HTML/entrypoints: `Cache-Control "no-cache"`.
- **Sempre** execute `nginx -t` antes de `systemctl reload nginx`.

## Checklist de Validação

- [ ] `nginx -t` retorna `syntax is ok` e `test is successful`?
- [ ] `server_tokens off`, TLS 1.2/1.3 e `limit_req` em rotas sensíveis estão ativos?
- [ ] `add_header` não foi acidentalmente anulado dentro de blocos `location`?
