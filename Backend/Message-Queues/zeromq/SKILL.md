---
name: zeromq
description: >-
  Boas práticas de ZeroMQ (ØMQ): escolha de padrões (PUSH/PULL, PUB/SUB,
  ROUTER/DEALER), thread-safety de sockets, High Water Mark (HWM), ZMQ_LINGER
  e framing/heartbeats. Use esta skill ao construir IPC/rede com ZeroMQ.
---

# ZeroMQ (ØMQ): Baixa Latência sem Broker

Padrões de engenharia para evitar deadlocks, travamentos no shutdown e perda silenciosa de mensagens no ZeroMQ.

## 1. Escolha Correta do Padrão

- **`PUSH` / `PULL`**: distribuição de tarefas (fair-queueing) e pipelines paralelos.
- **`PUB` / `SUB`**: broadcast de alta velocidade. Sempre configure `ZMQ_SUBSCRIBE` (vazio `""` para tudo ou prefixo) e trate o **slow joiner problem** (assinantes demoram ms para completar handshake TCP e perdem mensagens iniciais).
- **`ROUTER` / `DEALER`**: use em arquiteturas cliente-servidor assíncronas; evite `REQ`/`REP` em produção pois trava na máquina de estados estrita (`send -> recv -> send`) se qualquer pacote falhar.

## 2. Regras Críticas de Segurança e Memória

- **Sockets ZeroMQ nunca são thread-safe**: um socket pertence exclusivamente a uma thread. Compartilhe apenas o `zmq_ctx_t` entre threads e comunique-se via `inproc://`.
- Defina **`ZMQ_SNDHWM` e `ZMQ_RCVHWM`** (*High Water Mark*) explicitamente para limitar a fila em memória caso o peer fique lento (evita OOM).
- Defina **`ZMQ_LINGER`** (ex.: `0` ou `1000` ms) antes de fechar sockets — sem isso, `zmq_ctx_term()` pode bloquear eternamente esperando peers offline.

## 3. Confiabilidade e Framing

- ZeroMQ entrega frames completos ou nada, mas **não persiste em disco** e descarta se o peer cair: para confiabilidade, implemente timeouts com `zmq_poll`, IDs de correlação, retries idempotentes (*Lazy Pirate* / *Majordomo Pattern*) e heartbeats.

## Checklist de Validação

- [ ] Cada socket é criado e acessado por apenas uma única thread?
- [ ] `ZMQ_SNDHWM`, `ZMQ_RCVHWM` e `ZMQ_LINGER` estão configurados?
- [ ] Fluxos assíncronos usam `ROUTER`/`DEALER` (e não `REQ`/`REP` síncrono)?
