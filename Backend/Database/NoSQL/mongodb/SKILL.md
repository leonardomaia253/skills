---
name: mongodb
description: >-
  Boas práticas de MongoDB: modelagem orientada a acesso, prevenção de
  Unbounded Arrays, regra ESR para índices compostos, Aggregation Pipeline
  e explain("executionStats"). Use esta skill em projetos MongoDB.
---

# MongoDB: Modelagem e Índices ESR

Padrões de engenharia para evitar degradação de memória, estouro de documentos e collection scans no MongoDB.

## 1. Modelagem Orientada ao Acesso

- Modele pensando nas **queries reais** da aplicação: dados lidos e atualizados juntos devem ser **embedded**; dados com cardinalidade ilimitada devem ser **referenced**.
- **Evite o antipadrão *Unbounded Arrays***: nunca adicione itens indefinidamente em um array dentro de um documento (causa realocação constante em disco, degrada índices multikey e pode atingir o limite de **16 MB**). Use o *Bucket Pattern* ou coleção separada com referência.
- Sempre aplique **projeções** (`{ _id: 1, name: 1 }`) para não trafegar documentos inteiros pela rede.

## 2. Regra ESR para Índices Compostos

- Ordene campos de índices compostos estritamente como **E -> S -> R**:
  1. **E (Equality)**: correspondências exatas (`tenantId: 1`, `status: 1`).
  2. **S (Sort)**: ordenação (`createdAt: -1`).
  3. **R (Range)**: intervalos (`total: 1` para `$gt`/`$lt`).

```javascript
// Query: find({ tenantId: 't1', status: 'PAID', total: { $gte: 100 } }).sort({ createdAt: -1 })
// Índice ESR ótimo:
db.orders.createIndex({ tenantId: 1, status: 1, createdAt: -1, total: 1 });
```

- Valide com `.explain("executionStats")`: garanta `stage: "IXSCAN"`, ausência de `COLLSCAN` e razão baixa entre `totalKeysExamined` / `totalDocsExamined` vs `nReturned`.

## 3. Aggregation Pipeline e Transações

- Coloque `$match` e `$project` o **mais cedo possível** no pipeline para aproveitar índices e reduzir dados antes de `$group`, `$unwind` ou `$lookup`.
- Use paginação baseada em cursor (`_id` ou campo indexado) em vez de `$skip` alto.
- Reserve transações multi-documento apenas para invariantes estritas (elas têm custo de lock e cache WiredTiger).

## Checklist de Validação

- [ ] Nenhum array em documento cresce sem limite definido?
- [ ] Índices compostos seguem a ordem ESR (Equality, Sort, Range)?
- [ ] `explain("executionStats")` confirma `IXSCAN` e `totalDocsExamined` próximo de `nReturned`?
