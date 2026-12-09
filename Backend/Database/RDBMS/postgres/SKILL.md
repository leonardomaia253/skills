---
name: postgres
description: >-
  Boas práticas de PostgreSQL: tipos corretos (TIMESTAMPTZ, NUMERIC, JSONB),
  índices (B-Tree, GIN, parciais), EXPLAIN (ANALYZE, BUFFERS), migrations
  zero-downtime e PgBouncer. Use esta skill ao operar PostgreSQL.
---

# PostgreSQL: Performance e Zero-Downtime

Diretrizes de engenharia para modelagem precisa, tuning de queries e alterações de schema seguras em produção.

## 1. Tipos de Dados e Modelagem

- Datas/horas: sempre `TIMESTAMPTZ` (armazena UTC internamente e converte por sessão); nunca `TIMESTAMP` sem timezone.
- Dinheiro/precisão exata: sempre `NUMERIC(p, s)`; nunca `FLOAT`/`DOUBLE PRECISION`.
- Strings: use `TEXT` (ou `CHECK (length(col) <= N)` se precisar de limite); no Postgres `VARCHAR(255)` não tem vantagem de espaço ou velocidade sobre `TEXT`.
- Dados semiestruturados: use `JSONB` com índice **GIN** (`jsonb_path_ops` quando só usar `@>`), nunca `JSON`.

## 2. Indexação e `EXPLAIN (ANALYZE, BUFFERS)`

- Analise queries reais com `EXPLAIN (ANALYZE, BUFFERS)` verificando `Shared Hit/Read`, `Seq Scan` e discrepâncias entre `rows` estimadas vs reais (se discrepante, rode `ANALYZE tabela` ou ajuste `autovacuum`).
- Use **índices parciais** (`CREATE INDEX CONCURRENTLY idx_active ON orders (customer_id) WHERE status = 'pending';`) para manter o índice pequeno e no cache de memória.
- Use **covering indexes** (`INCLUDE`) para habilitar `Index Only Scan` (lembrando que `Heap Fetches` altos indicam necessidade de `VACUUM`).

## 3. Migrations Zero-Downtime e Pooling

- **Nunca** rode `CREATE INDEX` sem `CONCURRENTLY` em tabelas de produção (bloqueia escritas).
- Antes de qualquer DDL (`ALTER TABLE`), configure timeouts curtos na sessão para não derrubar a aplicação por fila de `AccessExclusiveLock`:

```sql
SET lock_timeout = '2s';
SET statement_timeout = '10s';
```

- Em arquiteturas com muitas conexões (containers/serverless), coloque **PgBouncer** (`pool_mode = transaction`) na frente do Postgres para evitar saturação de processos e memória.

## Checklist de Validação

- [ ] `TIMESTAMPTZ`, `NUMERIC` e `JSONB` estão sendo usados nos tipos apropriados?
- [ ] Índices novos em produção usam `CREATE INDEX CONCURRENTLY`?
- [ ] Migrations definem `lock_timeout` curto para proteger a disponibilidade?
