---
title: "SRM ya viene incluido en VCF y VVF: tres formas de replicar y casos de uso"
description: "SRM viene incluido en VCF y VVF: las tres formas de replicar (vSphere Replication, vSAN y cabina con SRA) y casos de uso de DR."
date: 2026-12-02T17:09:55+01:00
translationKey: "srm-incluido-en-vcf-y-vvf"
image: "diagrama.png"
tags: [VMware, VCF, SRM, DisasterRecovery, vSAN]
---

Desde el 2 de noviembre, SRM ya no se vende por separado: viene incluido en las suscripciones de VCF y VVF. Para muchos clientes, el DR orquestado deja de ser un «proyecto pendiente» y pasa a ser algo que ya tienen.

SRM (hoy dentro de Protection and Recovery) no es nada nuevo: lleva muchos años en producción en entornos grandes y exigentes. Lo que cambia es que ya no hace falta justificar una licencia aparte para usarlo.

Además, se adapta al almacenamiento que ya tengáis. Hay tres formas de replicar, y os dejo un esquema con las tres:

![Esquema de las tres formas de replicar con SRM](diagrama.png)

- Enhanced replication (vSphere Replication): de ESX a ESX, sin depender de la cabina.
- vSAN native replication: entre clusters vSAN ESA, la hace el propio vSAN.
- Array-based replication con SRA: SRM orquesta la replicación de la cabina a través del adaptador del fabricante.

En los tres casos, SRM pone lo mismo encima: recovery plans, pruebas y failover.

Los casos de uso más habituales:

- DR entre CPDs con recovery plans: orden de arranque, prioridades y re-IP automatizados.
- DR hacia VMware en nube pública (Azure VMware Solution, Google Cloud VMware Engine o VMware en AWS), si ya trabajáis con alguno. Antes conviene revisar qué soporta cada proveedor y con qué versiones.
- Pruebas de DR en red aislada sin parar producción, con su informe para auditoría.
- Migraciones planificadas de CPD con la misma herramienta.

Si ya tenéis suscripción activa a VCF o VVF, hay dos caminos: esperar a la 9.1.3 (prevista entre febrero y abril de 2027), que incluirá el entitlement de forma automática, o descargar ya del Support Portal una clave temporal (hasta 10.000 VMs protegidas, caduca el 2 de mayo de 2027). Ojo: las licencias perpetuas de VCF no entran.

¿Qué workloads protegeríais primero, y con qué replicación?

Fuente: [knowledge.broadcom.com](https://knowledge.broadcom.com/external/article/461219/access-to-vmware-site-recovery-manager-f.html)

*Publicado también en [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533921621682774016/).*
