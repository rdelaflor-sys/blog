---
title: "VCF 9.1: restaurar una instancia completa con VCF Recovery Coordinator y credenciales"
description: "VCF Recovery Coordinator en VCF 9.1: restaurar una instancia completa desde backup con PowerShell, requisitos y copia de la base de credenciales."
date: 2026-12-10T13:58:18+01:00
translationKey: "vcf-recovery-coordinator-restaurar-instancia"
image: "diagrama.png"
tags: [VMware, VCF, Backup, Ransomware, PowerShell]
---

Fallo total, ransomware o corrupción del datastore: para esos tres casos VCF 9.1 trae una guía para reconstruir la instancia completa desde backup.

La guía VCF Instance Backup and Restore cubre el management domain y los workload domains, a mano o con PowerShell. A mi entender, lo más importante es el VCF Recovery Coordinator.

Qué es: una interfaz en PowerShell que te guía en la recuperación de principio a fin, como un único flujo. Se instala con el módulo VCF.RecoveryCoordinator y se arranca con Start-VCFRecoveryCoordinator.

Cómo funciona:

- Eliges el tipo de recuperación, el plan y el origen de los datos: el backup de SDDC Manager o un fichero con lo extraído en una ejecución anterior.
- Lee los datos de SDDC Manager y te enseña los domains o clusters que puedes recuperar. Eliges el que necesitas.
- Le das las variables (con un fichero o rellenándolas en la interfaz) y revisas la lista ordenada de tareas antes de pulsar Run Plan.
- Incluye solo las tareas que aplican y las ordena para tardar lo menos posible, en paralelo siempre que se puede.
- Usando ficheros de respuestas puede ir desatendido en los pasos que normalmente te pedirían una decisión.
- Lo sigues en directo: una consola de PowerShell por hilo, donde también respondes a lo que pregunte, y un registro de avisos con hora.
- Si algo falla, se para; lo corriges y sigue.
- Save & Exit guarda la sesión y Resume la retoma, así que una recuperación larga no tiene que hacerse de una sentada.

Requisitos que conviene tener listos: Windows 2022 como mínimo (16 GB de RAM recomendados), PowerShell 7.5.x, OVF Tool, OpenSSL y los módulos VCF.PowerCLI (9.1.0 o posterior), Posh-SSH 3.0.8 y VCF.RecoveryCoordinator.

Lo que no hace por ti:

- Desde VCF 9.1.1, el backup de SDDC Manager no incluye la base de datos de credenciales. Hay que copiarla con la credentials API y guardarla en un sitio seguro.
- Backups programados de VCF Management Services y VCF Automation; sin ellos faltan datos.
- Documentación de diseño de bajo nivel: diagramas, vmnics por puerto de switch, IPs, configuración de cada vCenter… Es obligatoria si la recuperación es manual, y útil aunque uséis el Coordinator.

![Diagrama del flujo de recuperación de una instancia VCF 9.1 con VCF Recovery Coordinator](diagrama.png)

![Interfaz de VCF Recovery Coordinator en PowerShell con el plan de tareas de recuperación](fb0dd80e-b6d6-4619-8fdd-f2dfba533995.original.webp)

Revisad vuestro plan de backup con esta guía en la mano y tened preparado el equipo desde el que lanzaríais el Coordinator antes de necesitarlo.

¿Alguien lo ha probado ya en laboratorio?

Fuente: [techdocs.broadcom.com](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/fleet-management/-vmware-cloud-foundation-instance-recovery.html)
