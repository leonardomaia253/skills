---
name: mssql
description: >-
  Boas práticas de Microsoft SQL Server (T-SQL): queries sargables, Covering
  Indexes (INCLUDE), prevenção de parameter sniffing, RCSI no lugar de NOLOCK
  e análise de Execution Plans. Use esta skill ao otimizar SQL Server.
---

# Microsoft SQL Server (MSSQL)

Diretrizes avançadas de T-SQL, indexação e controle de concorrência para SQL Server em produção.

## 1. Queries SARGables e T-SQL Seguro

- Mantenha predicados **SARGables** (*Search ARGument ABLE*): nunca envolva a coluna indexada em funções ou conversões implícitas no `WHERE`/`JOIN`.

```sql
-- Errado: impede Index Seek (Table/Index Scan)
WHERE YEAR(created_at) = 2026 AND CAST(code AS VARCHAR(20)) = 'ABC'

-- Correto: SARGable, permite Index Seek
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01' AND code = N'ABC'
```

- Evite `SELECT *` e use `SET NOCOUNT ON;` no início de stored procedures e triggers.
- Atenção à correspondência de tipos (`VARCHAR` vs `NVARCHAR`): passar parâmetro `NVARCHAR` contra coluna `VARCHAR` causa *implicit conversion* que invalida índices.

## 2. Indexação e Planos de Execução

- **Clustered Index**: escolha coluna estreita, única, estática e crescente (`INT`/`BIGINT IDENTITY` ou `NEWSEQUENTIALID()`) — evite `NEWID()` aleatório como Clustered Index (causa fragmentação severa de páginas).
- Use **Covering Indexes** (`CREATE INDEX ... ON tbl(col1) INCLUDE (col2, col3)`) para eliminar *Key Lookups* em consultas frequentes.
- Inspecione `SET STATISTICS IO, TIME ON;` e o plano real buscando `Index Seek` e verificando `Logical Reads`.

## 3. Concorrência, RCSI e Parameter Sniffing

- **Nunca use `WITH (NOLOCK)`** em dados críticos (pode ler linhas fantasma, pular linhas movidas por page splits ou ler dados não commitados). Habilite `READ_COMMITTED_SNAPSHOT` (RCSI) no banco para que leituras não bloqueiem escritas com segurança.
- Mantenha transações curtas com `SET XACT_ABORT ON;` para garantir rollback automático em timeouts/erros.
- Para **Parameter Sniffing** em SPs com dados assimétricos, use variáveis locais apenas quando quiser plano médio, ou `OPTION (RECOMPILE)` em relatórios ad-hoc pouco frequentes.

## Checklist de Validação

- [ ] Todos os filtros `WHERE`/`JOIN` são SARGables e sem conversão implícita `VARCHAR`/`NVARCHAR`?
- [ ] `WITH (NOLOCK)` foi evitado em regras de negócio (preferindo RCSI)?
- [ ] `SET STATISTICS IO ON` mostra baixo número de Logical Reads e ausência de Key Lookups críticos?
