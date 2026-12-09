---
name: mysql
description: >-
  Boas práticas de MySQL 8.x (InnoDB): Clustered PK, índices compostos
  (regra do prefixo), Keyset Pagination, utf8mb4, prevenção de deadlocks e
  EXPLAIN ANALYZE. Use esta skill ao modelar ou otimizar MySQL.
---

# MySQL 8.x (InnoDB)

Padrões de engenharia para modelagem física, indexação eficiente e alta concorrência no MySQL InnoDB.

## 1. Modelagem Física (InnoDB)

- Use sempre **InnoDB** com `utf8mb4` (suporte completo a Unicode 4 bytes) e `PRIMARY KEY` explícita, curta e monotônica (`BIGINT UNSIGNED AUTO_INCREMENT` ou UUIDv7 ordenado) — no InnoDB, todos os índices secundários armazenam a PK como ponteiro; PKs largas inflam todos os índices.
- Evite `TEXT`/`BLOB` em tabelas de leitura intensa se não forem necessários na maioria das queries (considere tabela satélite 1:1 ou Object Storage).

## 2. Índices Compostos e Paginação Eficiente

- Em índice composto `(tenant_id, status, created_at)`, coloque colunas de **igualdade (`=`) primeiro** e colunas de **range (`>`, `<`, `BETWEEN`) por último**; colunas após um range não usam a B-Tree para busca.
- **Nunca** use `OFFSET` alto em tabelas grandes (`LIMIT 20 OFFSET 500000` lê e descarta 500k linhas). Use **Keyset (Cursor) Pagination**:

```sql
-- Correto: O(log N) constante independente da página
SELECT id, total, created_at
FROM orders
WHERE tenant_id = ? AND id < ?
ORDER BY id DESC
LIMIT 20;
```

- Valide planos reais com `EXPLAIN ANALYZE` observando `Table scan`, `Using filesort` e `Using temporary`.

## 3. Transações, Locks e Operação

- Mantenha transações curtas e acesse tabelas/linhas sempre na **mesma ordem determinística** para minimizar deadlocks (trate erro `1213` com retry exponencial curto na aplicação).
- Prefira `INSERT ... ON DUPLICATE KEY UPDATE` atômico em vez de `SELECT` + `INSERT/UPDATE` sujeito a race condition.
- Para alterações de schema em produção sem travar a tabela, use `ALGORITHM=INSTANT` (MySQL 8+) quando suportado ou ferramentas como `gh-ost` / `pt-online-schema-change`.

## Checklist de Validação

- [ ] Todas as tabelas usam InnoDB, `utf8mb4` e PK curta/monotônica?
- [ ] Paginações profundas usam Keyset Pagination em vez de `OFFSET` alto?
- [ ] Queries críticas foram checadas com `EXPLAIN ANALYZE`?
