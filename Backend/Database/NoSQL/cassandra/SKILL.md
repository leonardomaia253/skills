---
name: cassandra
description: >-
  Boas práticas de Apache Cassandra: modelagem query-first, Partition Key
  com bucketing anti-hotspot, Clustering Columns, prevenção de tombstones e
  LOCAL_QUORUM. Use esta skill ao projetar tabelas no Cassandra.
---

# Apache Cassandra: Escala Distribuída

Diretrizes para modelagem sem hotspots, latência previsível e operação saudável de compactação no Cassandra.

## 1. Modelagem Query-First e Partition Key

- Crie **uma tabela por consulta**; desnormalização é esperada e necessária. Nunca use `ALLOW FILTERING` em produção.
- A **Partition Key** determina o nó e a distribuição dos dados. Evite chaves com baixa cardinalidade (`status`, `country`) que geram *hot partitions*.
- Para séries temporais ou logs, use **bucketing** na Partition Key para limitar o tamanho da partição (meta: **< 100 MB** e < 100k linhas por partição):

```sql
-- Correto: bucket por dia evita partições infinitas por sensor
CREATE TABLE sensor_readings (
  sensor_id uuid,
  bucket_date date,
  recorded_at timestamp,
  value double,
  PRIMARY KEY ((sensor_id, bucket_date), recorded_at)
) WITH CLUSTERING ORDER BY (recorded_at DESC)
  AND compaction = { 'class': 'TimeWindowCompactionStrategy', 'compaction_window_unit': 'DAYS', 'compaction_window_size': 1 };
```

## 2. Prevenção de Tombstones

- **Tombstones** (marcadores de exclusão) causam lentidão severa em leituras e `TombstoneOverwhelmingException`:
  - **Nunca** insira `NULL` explicitamente em `INSERT`/`UPDATE` (omitindo a coluna ou usando `UNSET` em prepared statements).
  - Evite `DELETE` em massa; prefira `TTL` no nível da tabela/insert combinado com `TWCS` para dados expirados.
  - Evite sobrescrever coleções (`list`, `set`, `map`) inteiras repetidamente (gera tombstones internos).

## 3. Consistência e Queries

- Use `LOCAL_QUORUM` para leituras e escritas em arquiteturas multi-AZ com `Replication Factor = 3` (garante consistência forte local sem latência cross-region).
- Evite `LOGGED BATCH` para inserir dados em partições diferentes (sobrecarrega o nó coordenador); use `UNLOGGED BATCH` apenas para a **mesma Partition Key** ou faça escritas assíncronas paralelas.

## Checklist de Validação

- [ ] Todas as queries usam a Partition Key completa sem `ALLOW FILTERING`?
- [ ] Partições têm tamanho limitado (ex.: bucketing) e permanecem abaixo de 100 MB?
- [ ] Prepared statements usam `UNSET` em vez de `NULL` para evitar tombstones?
