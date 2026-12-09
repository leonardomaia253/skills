---
name: couchdb
description: >-
  Boas práticas de Apache CouchDB: design de _id ordenáveis, controle MVCC
  (_rev e 409 Conflict), Views MapReduce enxutas, Mango Indexes, replicação e
  compaction. Use esta skill ao trabalhar com CouchDB ou PouchDB.
---

# Apache CouchDB: Documentos e Replicação

Padrões de engenharia para evitar conflitos excessivos, inchaço de disco e views lentas no CouchDB.

## 1. Design de Documentos, `_id` e MVCC (`_rev`)

- Use `_id` prefixados por tipo e ordenáveis (ex.: `order:01J9Z...` com ULID/UUIDv7) para aproveitar a B-Tree nativa do `_all_docs` em buscas por intervalo (`startkey`/`endkey`) sem criar views extras.
- O CouchDB usa MVCC com `_rev`: nunca atualize o mesmo documento em alta concorrência (causa `409 Conflict` em cascata); modele eventos/atualizações como documentos *append-only* quando houver alta taxa de escrita.
- Sempre trate `409 Conflict` na aplicação com leitura atualizada + merge + retry (ou fila).

## 2. Views MapReduce vs Mango Queries

- Use **Mango Queries** (`_find`) apenas quando houver um índice explícito criado via `_index` (verifique com `_explain` se o índice está sendo usado e não `all_docs` scan).
- Em **Views MapReduce**, nunca faça `emit(doc.key, doc)` — emitir o documento inteiro duplica todo o armazenamento na B-Tree da view! Emita `emit(doc.key, null)` (ou apenas os campos agregáveis) e use `?include_docs=true` na leitura.
- Prefira reducers nativos em Erlang (`_count`, `_sum`, `_stats`) em vez de reducers JavaScript customizados (muito mais lentos).

## 3. Replicação, Conflitos e Compaction

- Em replicação multi-master (CouchDB <-> PouchDB), implemente um job/rotina de resolução de conflitos (`_all_docs?conflicts=true`) removendo revisões perdedoras (`_rev`) para não degradar o desempenho das views.
- Garanta que o daemon de **auto-compaction** (`smoosh` no CouchDB 3+) esteja ativo para compactar bancos e views, pois cada atualização cria uma nova revisão em append-only.

## Checklist de Validação

- [ ] Views MapReduce usam `emit(key, null)` + `include_docs=true` e reducers nativos (`_count`/`_sum`)?
- [ ] Todas as Mango Queries têm índice verificado via `_explain`?
- [ ] Tratamento de `409 Conflict` e resolução de conflitos de replicação estão implementados?
