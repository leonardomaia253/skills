---
name: jenkins
description: >-
  Boas práticas de Jenkins: Declarative Pipelines (Jenkinsfile), agentes
  efêmeros (Docker/Kubernetes), Shared Libraries versionadas, Credentials
  Plugin, timeouts e cleanWs. Use esta skill ao construir pipelines Jenkins.
---

# Jenkins: Pipelines CI/CD Resilientes

Padrões de engenharia para pipelines Jenkins seguros, rápidos, sem acúmulo de lixo em disco e sem gargalos no controller.

## 1. Pipeline as Code e Isolamento de Agentes

- Use exclusivamente **Declarative Pipeline** versionado em `Jenkinsfile` no repositório (nunca jobs Freestyle manuais).
- **Regra de segurança e estabilidade**: configure `0` executores no nó `built-in` (controller) — execute builds apenas em **agentes efêmeros** (Docker ou Kubernetes Pod Agents) para garantir isolamento e reprodutibilidade.
- Extraia lógica comum entre repositórios para **Shared Libraries** versionadas por tag semântica (`@Library('my-lib@v2.1.0') _`).

## 2. Confiabilidade, Velocidade e Limpeza

- Configure sempre `options` globais no `Jenkinsfile`:

```groovy
options {
  timeout(time: 30, unit: 'MINUTES')
  disableConcurrentBuilds(abortPrevious: true)
  buildDiscarder(logRotator(numToKeepStr: '20', artifactNumToKeepStr: '10'))
  timestamps()
}
```

- Execute etapas independentes (lint, testes unitários, SAST) em **`parallel`**.
- Limpe sempre o workspace com `post { always { cleanWs() } }` para evitar contaminação entre builds e disco cheio nos agentes.

## 3. Segurança e Credenciais

- **Nunca** armazene tokens ou senhas no `Jenkinsfile` nem passe segredos via interpolação de string Groovy `"$SECRET"` em `sh` (risco de vazamento e injection — use **aspas simples** `sh 'curl -H "Authorization: Bearer $TOKEN" ...'` dentro de `withCredentials` para que a variável seja expandida pelo shell e mascarada pelo Jenkins!).
- Use **Multibranch Pipeline** com Script Security Sandbox ativo e proteção de branch para alterações no `Jenkinsfile`.

## Checklist de Validação

- [ ] O build roda em agente externo/efêmero (nunca no controller)?
- [ ] `timeout`, `buildDiscarder` e `cleanWs()` estão configurados?
- [ ] Segredos usam `withCredentials` + aspas simples no `sh` (sem interpolação Groovy)?
