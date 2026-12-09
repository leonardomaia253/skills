---
name: ruby-on-rails
description: >-
  Boas práticas de Ruby on Rails (7/8): ActiveRecord sem N+1, migrations
  zero-downtime (strong_migrations), Service Objects, transação limpa e
  jobs idempotentes. Use esta skill ao desenvolver ou revisar apps Rails.
---

# Ruby on Rails: Escala e Zero-Downtime

Diretrizes para manter aplicações Rails rápidas, seguras e seguras para deploy contínuo sem indisponibilidade.

## 1. ActiveRecord e Performance de Queries

- Elimine queries **N+1** com `includes`/`preload` e ative **Bullet** (ou `strict_loading`) em desenvolvimento/testes para detectar N+1 automaticamente.
- Use `find_each` / `in_batches` para processar grandes volumes sem estourar RAM.
- Prefira `exists?` em vez de `present?` ou `count > 0` (que carregam registros ou contam tudo).
- Use `update_all` / `insert_all` para atualizações em massa quando não precisar de validações/callbacks individuais.

## 2. Arquitetura e Limites de Transação

- Mantenha controllers enxutos e modelos livres de callbacks acoplados a I/O externo (`after_save` disparando HTTP/e-mail).
- **Regra crítica**: nunca faça chamadas HTTP externas ou enfileire jobs síncronos dentro de `ActiveRecord::Base.transaction` antes do commit (se o banco fizer rollback, o job já rodou; ou a conexão fica presa esperando a rede). Use `after_commit` ou enfileire fora da transação.
- Sempre filtre parâmetros com **Strong Parameters** (`params.expect(...)` no Rails 8 ou `params.require(...).permit(...)`).

## 3. Migrations Zero-Downtime e Background Jobs

- Use `algorithm: :concurrently` (Postgres) ao criar índices e `disable_ddl_transaction!`.
- Ao remover colunas em produção, use `self.ignored_columns += ["legacy_col"]` em um deploy antes de rodar `remove_column` no próximo.
- Garanta **idempotência** em jobs (Sidekiq/Solid Queue): passe IDs primitivos (não objetos) e trate execuções duplicadas sem efeito colateral.

## Checklist de Validação

- [ ] N+1 prevenido (`includes`/`strict_loading`) em todas as listagens?
- [ ] Nenhuma chamada HTTP/externa ocorre dentro de blocos `transaction`?
- [ ] Migrations em tabelas grandes usam criação concorrente de índices sem lock?
