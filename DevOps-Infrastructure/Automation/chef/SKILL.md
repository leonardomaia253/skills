---
name: chef
description: >-
  Boas práticas de Chef Infra: resources nativos idempotentes, Policyfiles,
  Custom Resources, guardas only_if/not_if, segredos fora de attributes e
  testes com Cookstyle + Test Kitchen/InSpec. Use esta skill em cookbooks Chef.
---

# Chef Infra: Cookbooks Testáveis e Seguros

Diretrizes para manter cookbooks Chef modulares, idempotentes e validados automaticamente antes do deploy.

## 1. Resources Nativos, Guardas e Convergência

- Prefira **resources nativos** (`package`, `template`, `remote_file`, `systemd_unit`, `service`, `directory`), que implementam idempotência por padrão.
- Todo bloco imperativo (`execute`, `bash`, `powershell_script`) **deve** ter guarda `only_if` ou `not_if` (ou `creates`) para não rodar em toda convergência.
- Use `notifies :restart, 'service[nginx]', :delayed` para agrupar reinícios ao final do run.

## 2. Arquitetura Moderna (Policyfile & Custom Resources)

- Use **`Policyfile.rb`** (`chef install` / `chef update`) em vez de workflows legados com Berkshelf + Environments/Roles soltos, garantindo lock determinístico de versões (`Policyfile.lock.json`).
- Encapsule abstrações reutilizáveis em **Custom Resources** (`resources/*.rb`) com propriedades tipadas (`property :port, Integer, required: true`).
- Defina valores padrão com `default['cookbook']['attr']` em `attributes/default.rb`; evite `override`/`force_override` dentro de receitas para não tornar a precedência opaca.

## 3. Segredos e Pipeline de Qualidade

- **Nunca** coloque senhas em `attributes/` ou receitas (atributos de nós ficam visíveis em texto plano no Chef Server). Use **Chef Vault**, Encrypted Data Bags ou busca em cofre externo (HashiCorp Vault/AWS Secrets Manager) marcando `sensitive true` no resource.
- Valide estilo e deprecações com **`cookstyle`** e teste em containers/VMs efêmeros com **Test Kitchen (`kitchen test`)** + **InSpec**.

## Checklist de Validação

- [ ] Todo `execute`/`bash` possui guarda `only_if` ou `not_if`?
- [ ] Resources que manipulam segredos definem `sensitive true`?
- [ ] `cookstyle` e `kitchen verify` (InSpec) passam sem falhas?
