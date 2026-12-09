---
name: kafka
description: >-
  Boas práticas de Apache Kafka: particionamento por chave, acks=all e
  idempotência, Outbox Pattern, commit manual de offsets, Dead Letter Topics
  e Schema Registry. Use esta skill ao projetar sistemas orientados a eventos.
---

# Apache Kafka: Streaming Confiável

Padrões de engenharia para garantir entrega confiável, ordenação por entidade e zero perda de eventos no Kafka.

## 1. Tópicos, Partições e Contratos

- Escolha a **key** da mensagem (ex.: `order_id`) para garantir ordenação estrita por entidade dentro da mesma partição.
- O paralelismo máximo de um Consumer Group é limitado ao **número de partições** do tópico (consumidores extras ficam ociosos).
- Valide schemas com **Schema Registry** (Avro/Protobuf/JSON Schema) e regra de compatibilidade `BACKWARD` ou `FULL` para nunca quebrar consumidores em deploys independentes.

## 2. Producers e Transacionalidade (Outbox Pattern)

- Configure `acks=all`, `enable.idempotence=true` e `min.insync.replicas=2` (em tópico com `replication.factor=3`).
- Para consistência entre banco relacional e Kafka sem 2PC, use o **Transactional Outbox Pattern** (grave evento na tabela `outbox` na mesma transação SQL e publique via Debezium CDC ou worker).
- Habilite compressão (`lz4` ou `zstd`) e `linger.ms` (ex.: `5-20ms`) para maximizar throughput.

## 3. Consumers Resilientes e Dead Letter Topics

- Desative `enable.auto.commit=false` e faça **commit manual somente após** persistir/processar a mensagem com sucesso.
- Garanta **idempotência** no consumidor (tabela de `processed_events` ou `UPSERT`), pois a semântica padrão é *at-least-once*.
- Se o processamento for pesado, não exceda `max.poll.interval.ms` (evita rebalanceamentos em cascata — reduza `max.poll.records` ou processe assincronamente com pause/resume).
- Implemente **Retry Topics** com backoff e um **Dead Letter Topic (DLT)** para *poison pills* (erros de deserialização ou regra inválida).

## Checklist de Validação

- [ ] Producers usam `acks=all`, `enable.idempotence=true` e compressão?
- [ ] Consumers são idempotentes e fazem commit manual pós-processamento?
- [ ] Mensagens inválidas (*poison pills*) vão para DLT sem travar a partição?
