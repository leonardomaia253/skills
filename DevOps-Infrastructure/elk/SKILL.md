---
name: elk
description: >-
  Boas práticas da Stack ELK (Elasticsearch, Logstash, Kibana / Beats): logs
  JSON no padrão ECS, prevenção de mapping explosion, Filebeat/Logstash com
  persistent queues, Data Streams e ILM. Use esta skill ao operar ELK.
---

# Stack ELK: Observabilidade de Logs em Escala

Diretrizes para ingestão resiliente, baixo custo de CPU/disco e buscas rápidas na stack ELK.

## 1. Logs Estruturados na Origem (ECS)

- Emita logs da aplicação já em **JSON** (elimina 80%+ do custo de CPU de parsing `grok` no Logstash).
- Adote o **Elastic Common Schema (ECS)** (`@timestamp`, `log.level`, `service.name`, `trace.id`, `event.duration`) para correlacionar logs entre serviços e traces APM.
- **Nunca** envie PII não mascarado, tokens Bearer, senhas ou payloads de cartão para os logs.

## 2. Coleta e Pipelines (Filebeat & Logstash)

- Use **Filebeat** (ou Elastic Agent) nos hosts/DaemonSets para leitura resiliente de arquivos com controle de estado (`registry`) e *backpressure*.
- No Logstash:
  - Prefira `dissect` em vez de `grok` quando o formato tiver delimitadores fixos; quando usar `grok`, sempre ancore padrões com `^` e evite múltiplos `GREEDYDATA`.
  - Habilite **Persistent Queues** (`queue.type: persisted`) para absorver picos ou indisponibilidade temporária do Elasticsearch sem perder eventos.
  - Configure uma Dead Letter Queue no Logstash para eventos rejeitados por erro de tipo.

## 3. Elasticsearch: Mappings, Data Streams e ILM

- Use **Index Templates** com **Data Streams** e **ILM** (`rollover` a cada 30-50 GB por shard ou 1 dia, seguido de fases `warm`/`cold`/`delete`).
- Previna **mapping explosion** restringindo criação dinâmica de campos (`index.mapping.total_fields.limit` e `dynamic: false` em subobjetos de metadata livre).

## Checklist de Validação

- [ ] Logs saem da aplicação em JSON estruturado (ECS) sem dados sensíveis?
- [ ] Index Template e política ILM de rollover/expiração estão ativos?
- [ ] Logstash usa `dissect`/JSON nativo e Persistent Queues?
