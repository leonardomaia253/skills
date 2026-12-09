---
name: elasticsearch
description: >-
  Boas práticas de Elasticsearch (8.x): mappings estritos (keyword vs text),
  bool filter vs must, search_after com PIT, dimensionamento de shards,
  Aliases e Data Streams/ILM. Use esta skill ao operar Elasticsearch.
---

# Elasticsearch: Mappings, Busca e Cluster

Diretrizes para relevância precisa, baixa latência de busca e estabilidade de memória JVM no Elasticsearch.

## 1. Mappings Estritos (`keyword` vs `text`)

- Desabilite *dynamic mapping* livre em produção (`"dynamic": "strict"` ou `"false"`) para evitar **mapping explosion** (centenas/milhares de campos estouram o cluster state e a heap).
- Use **`keyword`** para IDs, status, tags, filtros exatos, ordenação e agregações; use **`text`** exclusivamente para busca full-text analisada.
- Desative `norms: false` e `doc_values: false` onde não forem usados para economizar disco e memória.

## 2. Queries Rápidas (`filter` vs `must` e `search_after`)

- Coloque todos os filtros binários (datas, `tenant_id`, `status`, ranges) dentro de **`bool.filter`** — não calcula `_score` e entra automaticamente no *Query Cache* do Elasticsearch.
- **Nunca** faça paginação profunda com `from` + `size` > 10.000 (custo $O(N)$ em todos os shards). Use **Point in Time (PIT) + `search_after`** ordenando por um tie-breaker único:

```json
{
  "size": 50,
  "query": {
    "bool": {
      "must": [{ "match": { "title": "kubernetes" } }],
      "filter": [{ "term": { "status": "published" } }]
    }
  },
  "sort": [{ "created_at": "desc" }, { "_shard_doc": "asc" }]
}
```

## 3. Shards, Aliases e ILM

- Alvo ideal por shard: **10 GB a 50 GB** (máximo ~20 shards por GB de heap JVM). *Oversharding* (muitos shards pequenos) é a causa #1 de instabilidade em clusters.
- Sempre consulte e escreva via **Aliases** (ou **Data Streams** para séries temporais) para permitir reindexação zero-downtime.
- Configure **ILM** para `rollover` automático e transição `hot -> warm -> cold -> delete`.

## Checklist de Validação

- [ ] Mappings são explícitos (`dynamic: false/strict`) separando `keyword` e `text`?
- [ ] Filtros exatos estão no bloco `filter` (e não em `must`)?
- [ ] Paginação profunda usa `PIT + search_after` e shards estão entre 10-50 GB?
