---
name: vmware
description: >-
  Boas práticas de VMware (vSphere/ESXi): right-sizing de vCPU/RAM (CPU Ready),
  drivers paravirtualizados (VMXNET3, PVSCSI), VMware Tools, política rígida
  de snapshots e segmentação de VLANs. Use esta skill ao operar VMs VMware.
---

# VMware (vSphere / ESXi)

Diretrizes operacionais para máxima estabilidade, baixa latência de I/O e segurança em ambientes vSphere/ESXi.

## 1. Dimensionamento (Right-Sizing)

- **Menos vCPUs pode ser mais rápido**: alocar vCPUs em excesso aumenta a contenção de co-scheduling no hipervisor (**CPU Ready Time** elevado). Comece pequeno e escale baseado em métricas reais.
- Evite overcommit agressivo de memória em hosts de produção (previne *ballooning* e *hypervisor swapping*); configure reserva de memória apenas para workloads críticos (bancos de dados).
- Mantenha **`open-vm-tools`** (Linux) ou **VMware Tools** (Windows) atualizado para drivers otimizados, quiescing de filesystem e shutdown gracioso.

## 2. Storage, Drivers e Snapshots

- Use **VMXNET3** para adaptadores de rede e **PVSCSI** (*Paravirtual SCSI*) para discos de alta performance em vez de E1000/LSI Logic.
- **Regra absoluta de Snapshots**: snapshot não é backup! Não mantenha snapshots por mais de **24-72 horas** (crescem rapidamente, degradam IOPS na cadeia de delta disks e podem travar a VM se o datastore encher).
- Mantenha pelo menos 15-20% de espaço livre em datastores *Thin Provisioned* e habilite UNMAP/TRIM quando suportado.

## 3. Rede e Hardening

- Isole tráfegos em Port Groups / VLANs distintas: Management (ESXi/vCenter), vMotion, Storage (NFS/iSCSI) e Produção.
- Padronize criação via **Golden Templates** endurecidos com `cloud-init`/Guest Customization e restrinja acesso ao vCenter/ESXi apenas via bastion/VPN.

## Checklist de Validação

- [ ] A VM usa `VMXNET3`, `PVSCSI` e `open-vm-tools`/VMware Tools?
- [ ] Não existem snapshots esquecidos ou cadeias longas de delta disks?
- [ ] CPU Ready (`%RDY`) e latência de datastore estão dentro dos limites saudáveis?
