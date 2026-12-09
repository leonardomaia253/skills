---
name: vagrant
description: >-
  Boas práticas de Vagrant: Vagrantfile reproduzível com box versionada,
  provisionamento idempotente (Shell/Ansible), private_network segura,
  otimização de synced_folder e limpeza. Use esta skill em ambientes Vagrant.
---

# Vagrant: Ambientes Locais Reproduzíveis

Diretrizes para manter ambientes Vagrant rápidos, consistentes entre máquinas da equipe e fáceis de recriar do zero.

## 1. `Vagrantfile` Determinístico

- Fixe explicitamente a box e sua versão (`config.vm.box = "bento/ubuntu-24.04"` e `config.vm.box_version = "202404.26.0"`).
- Defina limites explícitos de CPU e RAM no bloco do provider (`vb.memory`, `vb.cpus`) compatíveis com máquinas de desenvolvimento.
- Desative checagem de update em toda subida (`config.vm.box_check_update = false`) para acelerar `vagrant up`.

## 2. Provisionamento Idempotente

- Escreva provisioners (`shell` ou `ansible`) **100% idempotentes**: rodar `vagrant provision` várias vezes deve produzir exatamente o mesmo estado sem erros de "arquivo/usuário já existe".
- Prefira **Ansible** (`ansible` / `ansible_local`) em ambientes com múltiplos serviços; em scripts shell, use `set -euo pipefail`.
- Nunca inclua chaves privadas ou credenciais reais no `Vagrantfile`.

## 3. Rede e Performance de Synced Folders

- Use `config.vm.network "private_network"` (IP estático local ou DHCP) em vez de `public_network` para não expor serviços locais na rede externa.
- O compartilhamento padrão de pastas (VirtualBox vboxsf) é lento para milhares de arquivos pequenos (`node_modules`, `vendor`, `.git`). Use `type: "nfs"` / `smb`, `rsync` com `--exclude`, ou mantenha dependências dentro da VM.

## Checklist de Validação

- [ ] `box` e `box_version` estão fixadas no `Vagrantfile`?
- [ ] `vagrant provision` repetido executa sem falhas (idempotência)?
- [ ] `vagrant destroy -f && vagrant up` sobe o ambiente completo do zero?
