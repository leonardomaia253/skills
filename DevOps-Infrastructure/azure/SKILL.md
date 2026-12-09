---
name: azure
description: >-
  Boas práticas de Microsoft Azure: Managed Identities, RBAC com menor
  privilégio, Azure Key Vault, Private Endpoints, Bicep/Terraform, Resource
  Locks e Azure Policy. Use esta skill ao arquitetar ou operar no Azure.
---

# Microsoft Azure

Diretrizes baseadas no Azure Well-Architected Framework para segurança por identidade, isolamento de rede e governança.

## 1. Identidade e Segredos (Entra ID)

- Use **Managed Identities** (preferencialmente User-Assigned em infra reutilizável ou System-Assigned) para autenticar App Service, AKS, Container Apps e Functions no Azure SQL, Storage, Service Bus e Key Vault — **zero segredos em connection strings**.
- Atribua **RBAC** no menor escopo possível (Resource ou Resource Group), evitando `Owner`/`Contributor` amplos na Subscription.
- Centralize segredos e certificados no **Azure Key Vault** usando modelo de permissão **Azure RBAC** (não Access Policies legadas) e com `Soft Delete` + `Purge Protection` ativos.

## 2. Rede, IaC e Proteção

- Isole PaaS (Azure SQL, Cosmos DB, Storage, ACR, Key Vault) usando **Private Endpoints** e Private DNS Zones, desabilitando acesso de rede pública.
- Provisione infraestrutura declarativamente com **Bicep** ou **Terraform** (armazenando state remoto em Storage com lock e RBAC).
- Aplique **Resource Locks** (`CanNotDelete`) em Resource Groups de bancos e redes de produção.

## 3. Governança e Custos

- Use **Azure Policy** para impor guardrails (ex.: apenas HTTPS, regiões permitidas, tags obrigatórias, bloqueio de IPs públicos).
- Configure **Azure Monitor / Log Analytics** com retenção definida e **Cost Management Budgets** com alertas.

## Checklist de Validação

- [ ] Conexões entre serviços Azure usam Managed Identities sem senhas?
- [ ] Serviços de dados usam Private Endpoints com acesso público desativado?
- [ ] Recursos críticos de produção possuem Resource Locks (`CanNotDelete`)?
