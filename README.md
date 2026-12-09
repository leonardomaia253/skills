<div align="center">
  <img src="./assets/hero-banner.svg" alt="Dev Skills Repository Banner" width="100%" />

  <br /><br />

  [![Skills](https://img.shields.io/badge/Skills-38%20Prontas-10b981?style=for-the-badge)](./README.md#catálogo-de-skills)
  [![Áreas](https://img.shields.io/badge/Áreas-Frontend%20%7C%20Backend%20%7C%20DevOps-38bdf8?style=for-the-badge)](./README.md#estrutura-do-repositório)
  [![Padrão](https://img.shields.io/badge/Padrão-SKILL.md%20(YAML)-818cf8?style=for-the-badge)](./README.md#como-usar-no-dia-a-dia)
</div>

---

## 🎯 Finalidade do Projeto

Este projeto é um **acervo aberto e modular de Skills** criado para **auxiliar desenvolvedores no dia-a-dia** — tanto como guia rápido de boas práticas de engenharia quanto como base de conhecimento plug-and-play para agentes de IA (como o **Antigravity**).

Cada `SKILL.md` foi escrita com foco em **produção**:
- ✅ **Padrões modernos** e exemplos práticos (*Certo vs Errado*).
- 🛡️ **Segurança, performance e resiliência** (prevenção de armadilhas reais como N+1, memory leaks, CPU throttling, XSS, tombstones e deadlocks).
- 📋 **Checklists de validação** objetivos para revisar PRs, arquiteturas e deploys antes de ir para produção.

---

## ⚡ Como Funciona

<div align="center">
  <img src="./assets/how-it-works.svg" alt="Fluxo animado de uso das skills" width="100%" />
</div>

Graças ao carregamento progressivo (**Progressive Disclosure**), o agente lê apenas o `name` e `description` do cabeçalho YAML de cada `SKILL.md` e só carrega o conteúdo completo quando a tarefa realmente envolve aquela tecnologia — mantendo o contexto leve e respostas precisas.

---

## 🚀 Como Usar no Dia-a-Dia

### 1. Clonar o repositório

```bash
git clone https://github.com/leonardomaia253/skills.git
```

### 2. Instalar as skills que você precisa

Escolha uma das 3 formas abaixo conforme o seu fluxo de trabalho:

#### Opção A — Por Projeto (Recomendado para times)
Copie as pastas das skills usadas no projeto para `.agents/skills/` na raiz do repositório e versione no Git com sua equipe:

```bash
# Exemplo Linux / macOS
mkdir -p .agents/skills
cp -r /caminho/para/skills/Frameworks/react .agents/skills/
cp -r /caminho/para/skills/Backend/Database/RDBMS/postgres .agents/skills/
cp -r /caminho/para/skills/DevOps-Infrastructure/Virtualization/docker .agents/skills/
```

```powershell
# Exemplo Windows (PowerShell)
New-Item -ItemType Directory -Force -Path .agents/skills | Out-Null
Copy-Item -Recurse C:\caminho\para\skills\Frameworks\react .agents/skills\
Copy-Item -Recurse C:\caminho\para\skills\Backend\Database\RDBMS\postgres .agents/skills\
Copy-Item -Recurse C:\caminho\para\skills\DevOps-Infrastructure\Virtualization\docker .agents/skills\
```

Estrutura final no seu projeto:
```text
seu-projeto/
├── .agents/
│   └── skills/
│       ├── react/SKILL.md
│       ├── postgres/SKILL.md
│       └── docker/SKILL.md
└── src/
```

#### Opção B — Global (Em todos os seus projetos)
Copie as skills para o diretório global do seu agente para deixá-las disponíveis automaticamente em qualquer workspace:

```bash
# Antigravity
mkdir -p ~/.gemini/config/skills
cp -r /caminho/para/skills/Backend/Technology/nodejs ~/.gemini/config/skills/

# Claude Code
mkdir -p ~/.claude/skills
cp -r /caminho/para/skills/Backend/Technology/nodejs ~/.claude/skills/

# Codex
mkdir -p ~/.codex/skills
cp -r /caminho/para/skills/Backend/Technology/nodejs ~/.codex/skills/
```

#### Opção C — Uso Direto por Devs (Checklist de Code Review)
Mesmo sem agente de IA, abra o `SKILL.md` da tecnologia antes de abrir um Pull Request ou configurar um ambiente e valide o **Checklist de Validação** no final de cada arquivo.

---

## 🤖 Compatibilidade Multi-Agente

Todas as skills seguem o padrão aberto `<skill>/SKILL.md` com frontmatter YAML (`name` e `description`), sem depender de ferramentas exclusivas de um único agente. Isso permite usá-las em múltiplas ferramentas:

| Agente / Ferramenta | Caminho no Projeto (Workspace) | Caminho Global (Máquina) | Compatibilidade |
| :--- | :--- | :--- | :--- |
| **Antigravity** | `.agents/skills/<skill>/SKILL.md` | `~/.gemini/config/skills/<skill>/SKILL.md` | ✅ Nativo (`SKILL.md`) |
| **Claude Code** | `.claude/skills/<skill>/SKILL.md` | `~/.claude/skills/<skill>/SKILL.md` | ✅ Nativo (`SKILL.md`) |
| **Codex** | `.agents/skills/<skill>/SKILL.md` | `~/.codex/skills/<skill>/SKILL.md` | ✅ Nativo (`SKILL.md`) |
| **Cursor / Windsurf / Copilot / Gemini CLI** | `.cursor/rules/`, `AGENTS.md`, `GEMINI.md` ou `@SKILL.md` | Regras globais / `GEMINI.md` | ✅ Portável (Markdown puro) |

---

## 💬 Exemplos Práticos de Prompts

Depois de adicionar as skills no seu projeto, basta pedir tarefas normalmente:

| Cenário no dia-a-dia | Skill ativada automaticamente | O que ela garante |
| :--- | :--- | :--- |
| *"Crie uma migration para indexar `orders` sem travar produção"* | `postgres` | `CREATE INDEX CONCURRENTLY`, `lock_timeout` e tipos corretos (`TIMESTAMPTZ`, `NUMERIC`) |
| *"Refatore esse componente que está re-renderizando demais"* | `react` | Remove estado derivado em `useEffect`, aplica `AbortController` e composição |
| *"Monte o Dockerfile e deploy no Kubernetes dessa API"* | `docker` + `kubernetes` | Multi-stage build, `USER` non-root, `readOnlyRootFilesystem`, probes e PDB |
| *"Configure o consumidor Kafka para não perder mensagens"* | `kafka` | `enable.auto.commit=false`, idempotência, `acks=all` e Dead Letter Topic |

---

## 📂 Estrutura do Repositório

```text
.
├── assets/                          # SVGs animados usados na documentação
├── Frontend-Basics/                 # HTML, CSS, JavaScript
├── Frameworks/                      # React, Vue, Angular, Webpack
├── Styles/                          # Bootstrap, Material UI
├── Backend/
│   ├── Technology/                  # PHP, Node.js, Ruby on Rails, Python, Go, Java, ASP.NET
│   ├── Database/
│   │   ├── RDBMS/                   # MSSQL, MySQL, PostgreSQL
│   │   └── NoSQL/                   # MongoDB, Cassandra, CouchDB, Elasticsearch
│   └── Message-Queues/              # Kafka, Amazon SQS, ZeroMQ, RabbitMQ
└── DevOps-Infrastructure/           # AWS, Azure, NGINX, Stack ELK
    ├── Virtualization/              # Docker, VMware, Kubernetes, Vagrant
    └── Automation/                  # Ansible, Chef, Jenkins
```

---

## 📚 Catálogo de Skills

<details open>
<summary><strong>🎨 Frontend-Basics, Frameworks & Styles (9 skills)</strong></summary>

| Área | Skill | Foco principal | Link |
| :--- | :--- | :--- | :--- |
| Frontend | `html` | Semântica HTML5, WCAG 2.2 AA, formulários e Core Web Vitals | [SKILL.md](./Frontend-Basics/html/SKILL.md) |
| Frontend | `css` | `@layer`, Grid/Flexbox, Container Queries, GPU animations | [SKILL.md](./Frontend-Basics/css/SKILL.md) |
| Frontend | `javascript` | Imutabilidade, `AbortSignal`, DOM seguro e cleanup | [SKILL.md](./Frontend-Basics/javascript/SKILL.md) |
| Frameworks | `react` | Estado sem redundância, `useEffect` limpo, Error Boundaries | [SKILL.md](./Frameworks/react/SKILL.md) |
| Frameworks | `vue` | `<script setup>`, `shallowRef`, `storeToRefs`, `defineModel` | [SKILL.md](./Frameworks/vue/SKILL.md) |
| Frameworks | `angular` | Standalone, Signals, `toSignal`, `OnPush`, `takeUntilDestroyed` | [SKILL.md](./Frameworks/angular/SKILL.md) |
| Frameworks | `webpack` | Multi-env, Asset Modules, cache em disco, Tree Shaking | [SKILL.md](./Frameworks/webpack/SKILL.md) |
| Styles | `bootstrap` | Grid, tree shaking via Sass, CSS Variables e acessibilidade | [SKILL.md](./Styles/bootstrap/SKILL.md) |
| Styles | `material-ui` | `cssVariables`, `sx` vs `styled()`, `Stack`/`Grid` | [SKILL.md](./Styles/material-ui/SKILL.md) |

</details>

<details open>
<summary><strong>⚙️ Backend — Technology (7 skills)</strong></summary>

| Linguagem / Stack | Skill | Foco principal | Link |
| :--- | :--- | :--- | :--- |
| PHP 8.2+ | `php` | `strict_types`, `readonly`/`enum`, PDO real, PHPStan | [SKILL.md](./Backend/Technology/php/SKILL.md) |
| Node.js | `nodejs` | Event Loop livre, Streams `pipeline`, Zod e graceful shutdown | [SKILL.md](./Backend/Technology/nodejs/SKILL.md) |
| Ruby on Rails | `ruby-on-rails` | Zero N+1, migrations zero-downtime, transações limpas | [SKILL.md](./Backend/Technology/ruby-on-rails/SKILL.md) |
| Python 3.11+ | `python` | Type hints, `asyncio`/FastAPI sem bloqueio, Pydantic v2, Ruff | [SKILL.md](./Backend/Technology/python/SKILL.md) |
| Go | `go` | Erros `%w`, `context.Context`, `errgroup`, `-race`, timeouts | [SKILL.md](./Backend/Technology/go/SKILL.md) |
| Java / Spring | `java` | Records, Virtual Threads, `open-in-view=false`, JPA `LAZY` | [SKILL.md](./Backend/Technology/java/SKILL.md) |
| ASP.NET Core | `aspnet` | `CancellationToken`, `AsNoTracking`, `IHttpClientFactory` | [SKILL.md](./Backend/Technology/aspnet/SKILL.md) |

</details>

<details open>
<summary><strong>🗄️ Backend — Databases (7 skills)</strong></summary>

| Tipo | Skill | Foco principal | Link |
| :--- | :--- | :--- | :--- |
| RDBMS | `mssql` | Queries SARGables, Covering Indexes, RCSI vs `NOLOCK` | [SKILL.md](./Backend/Database/RDBMS/mssql/SKILL.md) |
| RDBMS | `mysql` | InnoDB, PK monotônica, Keyset Pagination, `EXPLAIN ANALYZE` | [SKILL.md](./Backend/Database/RDBMS/mysql/SKILL.md) |
| RDBMS | `postgres` | `TIMESTAMPTZ`, `JSONB`/GIN, `CONCURRENTLY`, PgBouncer | [SKILL.md](./Backend/Database/RDBMS/postgres/SKILL.md) |
| NoSQL | `mongodb` | Embedding vs Referencing, regra ESR, anti-Unbounded Arrays | [SKILL.md](./Backend/Database/NoSQL/mongodb/SKILL.md) |
| NoSQL | `cassandra` | Query-first, bucketing anti-hotspot, anti-tombstones | [SKILL.md](./Backend/Database/NoSQL/cassandra/SKILL.md) |
| NoSQL | `couchdb` | `_id` ordenáveis, MVCC `_rev`, Views `emit(key, null)` | [SKILL.md](./Backend/Database/NoSQL/couchdb/SKILL.md) |
| NoSQL | `elasticsearch` | `keyword` vs `text`, `filter`, `PIT + search_after`, ILM | [SKILL.md](./Backend/Database/NoSQL/elasticsearch/SKILL.md) |

</details>

<details open>
<summary><strong>📨 Backend — Message Queues (4 skills)</strong></summary>

| Broker / Serviço | Skill | Foco principal | Link |
| :--- | :--- | :--- | :--- |
| Apache Kafka | `kafka` | `acks=all`, Outbox Pattern, commit manual, DLT | [SKILL.md](./Backend/Message-Queues/kafka/SKILL.md) |
| Amazon SQS | `sqs` | Standard vs FIFO, Long Polling, `ReportBatchItemFailures` | [SKILL.md](./Backend/Message-Queues/sqs/SKILL.md) |
| ZeroMQ | `zeromq` | `ROUTER/DEALER`, thread-safety, `HWM`, `ZMQ_LINGER` | [SKILL.md](./Backend/Message-Queues/zeromq/SKILL.md) |
| RabbitMQ | `rabbitmq` | Quorum Queues, `basicQos`, ACK manual e DLX | [SKILL.md](./Backend/Message-Queues/rabbitmq/SKILL.md) |

</details>

<details open>
<summary><strong>☁️ DevOps, Infrastructure, Virtualization & Automation (11 skills)</strong></summary>

| Categoria | Skill | Foco principal | Link |
| :--- | :--- | :--- | :--- |
| Cloud | `aws` | IAM Roles/OIDC, VPC privada, Secrets Manager, FinOps | [SKILL.md](./DevOps-Infrastructure/aws/SKILL.md) |
| Cloud | `azure` | Managed Identities, RBAC, Key Vault, Private Endpoints | [SKILL.md](./DevOps-Infrastructure/azure/SKILL.md) |
| Web / Proxy | `nginx` | Keepalive, TLS 1.2/1.3, headers de segurança, `limit_req` | [SKILL.md](./DevOps-Infrastructure/nginx/SKILL.md) |
| Logging | `elk` | JSON (ECS), `dissect`, Persistent Queues, Data Streams | [SKILL.md](./DevOps-Infrastructure/elk/SKILL.md) |
| Virtualization | `docker` | Multi-stage, usuário non-root, `.dockerignore`, PID 1 | [SKILL.md](./DevOps-Infrastructure/Virtualization/docker/SKILL.md) |
| Virtualization | `vmware` | Right-sizing, `VMXNET3`/`PVSCSI`, snapshots < 72h | [SKILL.md](./DevOps-Infrastructure/Virtualization/vmware/SKILL.md) |
| Virtualization | `kubernetes` | Probes, `securityContext` restritivo, RBAC, NetworkPolicies | [SKILL.md](./DevOps-Infrastructure/Virtualization/kubernetes/SKILL.md) |
| Virtualization | `vagrant` | Box versionada, provisionamento idempotente, `private_network` | [SKILL.md](./DevOps-Infrastructure/Virtualization/vagrant/SKILL.md) |
| Automation | `ansible` | FQCN, handlers, `validate:`, Ansible Vault, `--check --diff` | [SKILL.md](./DevOps-Infrastructure/Automation/ansible/SKILL.md) |
| Automation | `chef` | `Policyfile.rb`, guardas `only_if`/`not_if`, Cookstyle, InSpec | [SKILL.md](./DevOps-Infrastructure/Automation/chef/SKILL.md) |
| Automation | `jenkins` | `Jenkinsfile` declarativo, agentes efêmeros, `withCredentials` | [SKILL.md](./DevOps-Infrastructure/Automation/jenkins/SKILL.md) |

</details>

---

## 🤝 Contribuindo

Quer adicionar uma nova área (ex.: Testes, Segurança, Mobile, IA/MLOps) ou aprimorar alguma skill?
1. Crie uma pasta `<Categoria>/<nome-da-skill>/SKILL.md` com `name` e `description` no frontmatter YAML.
2. Mantenha o conteúdo objetivo, prático e com checklist de validação.
3. Abra um Pull Request!
