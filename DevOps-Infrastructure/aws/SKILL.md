---
name: aws
description: >-
  Boas práticas de AWS (Well-Architected): IAM com menor privilégio, Roles/OIDC
  sem Access Keys, VPC privada, Secrets Manager, IaC, Tagging, FinOps e
  CloudWatch/CloudTrail. Use esta skill ao arquitetar ou operar na AWS.
---

# Amazon Web Services (AWS)

Padrões de engenharia em nuvem para segurança zero-trust, alta disponibilidade e previsibilidade de custos na AWS.

## 1. Identidade, Acesso e Segredos

- **Zero Access Keys estáticas**: workloads em EC2/ECS/EKS/Lambda usam **IAM Roles**; pipelines CI/CD (GitHub Actions/GitLab) usam **OIDC Federation**.
- Aplique menor privilégio em políticas IAM (restrinja `Action` e `Resource` por ARN específico e use `Condition` quando aplicável).
- Ative **S3 Block Public Access** no nível da conta, criptografia SSE-S3/KMS, **CloudTrail** multi-região e **GuardDuty**.
- Armazene credenciais e API keys no **AWS Secrets Manager** (com rotação automática para RDS) ou **SSM Parameter Store (`SecureString`)**.

## 2. Rede, Resiliência e IaC

- Provisione 100% da infraestrutura com **IaC** (Terraform / AWS CDK / CloudFormation) versionado em Git com `plan` em Pull Requests.
- Coloque RDS, ElastiCache e instâncias/containers de aplicação em **subnets privadas**; exponha apenas ALB/NLB/API Gateway/CloudFront em subnets públicas e use **VPC Endpoints** (Gateway para S3/DynamoDB) para reduzir tráfego NAT Gateway.
- Implantações críticas devem rodar em **Multi-AZ**.

## 3. FinOps e Observabilidade

- Imponha **Tags** obrigatórias (`Environment`, `Service`, `Owner`, `CostCenter`) via SCP/Tag Policies.
- Configure **AWS Budgets** com alertas de anomalia de custo.
- Defina **retenção explícita** em todo CloudWatch Log Group (ex.: 30/90 dias) e **Lifecycle Rules** no S3.

## Checklist de Validação

- [ ] Zero IAM Access Keys estáticas em uso para apps ou CI/CD?
- [ ] Bancos e workloads internos estão em subnets privadas sem IP público?
- [ ] Toda infraestrutura está em IaC e Log Groups têm retenção definida?
