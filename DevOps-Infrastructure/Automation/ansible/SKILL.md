---
name: ansible
description: >-
  Boas práticas de Ansible: idempotência estrita, FQCN em módulos nativos,
  Roles modulares, handlers, Ansible Vault, ansible-lint e dry-run com
  --check --diff. Use esta skill ao automatizar infraestrutura com Ansible.
---

# Ansible: Automação Idempotente

Padrões de engenharia para playbooks e roles Ansible previsíveis, seguros e auditáveis.

## 1. Idempotência e Módulos Nativos (FQCN)

- Use sempre **FQCN** (*Fully Qualified Collection Name*, ex.: `ansible.builtin.apt`, `ansible.builtin.template`, `ansible.builtin.systemd_service`) e evite `shell`/`command` quando existir módulo nativo.
- Quando `command`/`shell` for inevitável, garanta idempotência com `creates:`, `removes:`, `changed_when:` e `failed_when:`.
- Use **`handlers` (`notify`)** para recarregar/reiniciar serviços apenas quando houver alteração real de configuração, e `validate:` no módulo `template`/`copy` (ex.: `validate: "nginx -t -c %s"`).

```yaml
- name: Renderizar configuração do NGINX com validação prévia
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/nginx/conf.d/app.conf
    mode: "0644"
    validate: "nginx -t -c %s"
  notify: Reload nginx
```

## 2. Estrutura, Inventários e Variáveis

- Organize código reutilizável em **Roles** (`defaults/main.yml` para valores padrão facilmente sobrescrevíveis; evite `vars/main.yml` sem necessidade).
- Separe inventários por ambiente (`inventories/staging/`, `inventories/prod/`) com `group_vars` e `host_vars`.
- Nunca desative `gather_facts` se precisar de fatos do sistema, mas use fact caching em frotas grandes para acelerar execução.

## 3. Segurança e Validação Contínua

- Criptografe segredos com **Ansible Vault** (`ansible-vault encrypt`) e marque tasks sensíveis com `no_log: true` para não vazar tokens no stdout.
- Rode **`ansible-lint`**, `--syntax-check` e **`--check --diff`** (dry-run) antes de aplicar em produção.

## Checklist de Validação

- [ ] `ansible-lint` e `ansible-playbook --syntax-check` passam sem erros?
- [ ] Rodar o playbook duas vezes seguidas resulta em `changed=0` na segunda execução?
- [ ] Segredos usam Ansible Vault e tasks sensíveis têm `no_log: true`?
