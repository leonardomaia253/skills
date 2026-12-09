---
name: rabbitmq
description: >-
  Boas práticas de RabbitMQ: Exchanges (direct, topic, fanout), Quorum Queues,
  ACK manual, basicQos (prefetch), Dead Letter Exchanges (DLX) e reuso de
  conexões/canais. Use esta skill ao integrar RabbitMQ.
---

# RabbitMQ: Roteamento e Controle de Fluxo

Diretrizes para mensageria confiável, sem saturação de memória e sem loops infinitos no RabbitMQ.

## 1. Conexões, Canais e Topologia

- **Conexões TCP são caras**: mantenha uma `Connection` de longa duração por processo e abra `Channel`s separados por thread/consumer (canais não são thread-safe). Nunca abra e feche conexão por mensagem publicada.
- Use **Quorum Queues** (`x-queue-type: quorum`) para filas críticas em cluster (substituem as antigas mirrored queues com consenso Raft seguro).
- Declare filas duráveis (`durable: true`) e publique com `delivery_mode: 2` (persistente) + **Publisher Confirms** para garantir gravação em disco.

## 2. Prefetch (`basicQos`), ACK Manual e DLX

- Nunca use `autoAck: true` em processamento real; envie `basicAck` apenas **após** concluir o trabalho.
- Sempre configure **`basicQos` (prefetch count)** (ex.: `10`-`50` para I/O rápido, `1`-`5` para jobs pesados) para distribuir carga entre workers e impedir OOM no consumidor.
- **Nunca faça `requeue: true`** em erros permanentes de payload/negócio (gera loop infinito em 100% de CPU). Use `basicNack(..., requeue: false)` roteando para uma **Dead Letter Exchange (DLX)** com TTL ou fila de quarentena.

## 3. Heartbeats e Backpressure

- Mantenha `heartbeat` habilitado (ex.: `60s`) e não bloqueie o loop de I/O do cliente com tarefas síncronas longas (senão o RabbitMQ derruba a conexão por missed heartbeats).

## Checklist de Validação

- [ ] Conexões TCP são reutilizadas (sem abrir/fechar por mensagem)?
- [ ] `basicQos` (prefetch) e `autoAck: false` estão configurados?
- [ ] Erros permanentes vão para DLX via `requeue: false` (sem loop infinito)?
