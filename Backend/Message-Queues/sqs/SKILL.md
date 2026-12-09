---
name: sqs
description: >-
  Boas práticas de Amazon SQS: Standard vs FIFO, Long Polling, Visibility
  Timeout dinâmico, ReportBatchItemFailures (Lambda), DLQ e Claim-Check
  Pattern (>256 KB). Use esta skill ao integrar SQS na AWS.
---

# Amazon SQS: Filas Resilientes na AWS

Diretrizes para mensageria confiável, econômica e sem reprocessamentos acidentais com Amazon SQS.

## 1. Standard vs FIFO e Payload Limits

- Prefira **Standard Queues** por padrão (throughput ilimitado, menor custo, entrega *at-least-once*). Use **FIFO** (`.fifo`) apenas quando ordenação estrita (`MessageGroupId`) ou deduplicação exata (`MessageDeduplicationId`) forem indispensáveis.
- Para payloads maiores que **256 KB**, aplique o **Claim-Check Pattern**: salve o payload no S3 e envie apenas a referência (`s3://bucket/key`) na mensagem SQS.

## 2. Long Polling, Visibility Timeout e Batching

- Sempre habilite **Long Polling** (`ReceiveMessageWaitTimeSeconds = 20`) para eliminar requisições vazias e reduzir custos.
- Configure o **Visibility Timeout** >= 6x o tempo máximo do worker/Lambda (ou renove com `ChangeMessageVisibility` em jobs longos) para evitar que outro consumidor pegue a mesma mensagem ainda em execução.
- Use `SendMessageBatch` e `DeleteMessageBatch` (até 10 mensagens por chamada).
- Ao consumir SQS com **AWS Lambda**, ative **`ReportBatchItemFailures`** (`FunctionResponseTypes: ["ReportBatchItemFailures"]`) e retorne apenas os `itemIdentifier` que falharam — caso contrário, 1 erro no lote reprocessa todas as outras 9 mensagens bem-sucedidas!

## 3. DLQ e Idempotência

- Toda fila de produção deve ter uma **DLQ** (`maxReceiveCount`: 3 a 5) com alarme no CloudWatch (`ApproximateNumberOfMessagesVisible > 0`).
- Todo consumidor deve ser **idempotente** (chave única no DynamoDB/RDS).

## Checklist de Validação

- [ ] Long Polling (20s) e DLQ com alarme estão configurados?
- [ ] Integrações Lambda retornam `batchItemFailures` parciais?
- [ ] `VisibilityTimeout` supera confortavelmente o timeout máximo do consumidor?
