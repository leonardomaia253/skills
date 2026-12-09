---
name: kubernetes
description: >-
  Boas práticas de Kubernetes (K8s): requests/limits (evitando CPU throttling),
  readiness/liveness/startup probes, Pod Security (non-root, readOnlyRootFS),
  RBAC, NetworkPolicies, PDB e HPA. Use esta skill ao operar Kubernetes.
---

# Kubernetes (K8s): Produção Resiliente e Segura

Padrões de engenharia para workloads confiáveis, seguros e sem degradação silenciosa no Kubernetes.

## 1. Recursos, Probes e Disponibilidade

- Defina sempre **`requests`** (CPU e memória) para o Scheduler alocar corretamente e **`limits.memory`** igual ou próximo ao esperado (evita OOMKill em cascata no nó). *Dica sênior*: avalie omitir `limits.cpu` (ou dimensionar com folga) se observar *CPU throttling* causando picos de latência p99.
- Configure as 3 probes corretamente:
  - **`startupProbe`**: protege apps de inicialização lenta.
  - **`readinessProbe`**: controla se o Pod recebe tráfego do Service (pode checar dependências essenciais).
  - **`livenessProbe`**: reinicia o container apenas se o processo local travar (**nunca** dependa de banco/API externa na `livenessProbe`, senão uma queda do banco reinicia todos os Pods em loop!).
- Configure **`PodDisruptionBudget` (PDB)** (`minAvailable` ou `maxUnavailable`) e `topologySpreadConstraints` para sobreviver a upgrades de nós sem indisponibilidade.

## 2. Segurança de Pod e Rede (Zero Trust)

- Aplique `securityContext` restritivo:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

- Use ServiceAccounts dedicadas por workload com `automountServiceAccountToken: false` quando o Pod não consultar a API do K8s.
- Aplique **NetworkPolicies** (*default-deny* ingress/egress liberando apenas fluxos necessários) e **RBAC** com menor privilégio.
- Nunca armazene segredos em texto claro no Git; use **External Secrets Operator** ou **Sealed Secrets**.

## 3. Deploy e Shutdown Gracioso

- Use tags imutáveis/digests (nunca `:latest`).
- Alinhe `terminationGracePeriodSeconds` e `preStop` hook (`sleep 5`) para dar tempo do kube-proxy/Ingress remover o Pod dos endpoints antes do processo fechar conexões.

## Checklist de Validação

- [ ] `livenessProbe` não depende de serviços externos e `readinessProbe` está configurada?
- [ ] `securityContext` impõe `runAsNonRoot: true`, `readOnlyRootFilesystem: true` e `drop: ["ALL"]`?
- [ ] Há `PodDisruptionBudget`, `requests`/`limits` e tags de imagem imutáveis?
