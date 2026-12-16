---
title: "Chained upgrades en VKS 3.8: actualizar Kubernetes hasta N+3 en una sola petición"
description: "Chained upgrades en VKS 3.8: cómo actualizar Kubernetes hasta tres minors con una sola petición, con validación previa y add-ons al día en cada salto."
date: 2026-12-16T16:57:15+01:00
translationKey: "chained-upgrades-vks-3-8-kubernetes"
image: "diagrama.png"
tags: [VMware, VCF, VKS, Kubernetes]
---

Kubernetes saca una minor cada cuatro meses, más o menos. Un cluster que pasa un año sin actualizarse va tres versiones por detrás, y en entornos grandes ponerse al día es un proyecto en sí mismo.

![Diagrama de un chained upgrade en VKS 3.8: saltos sucesivos de versión de Kubernetes con actualización de add-ons tras cada uno](diagrama.png)

Cada salto es una actualización distinta: planificar, probar, conseguir la ventana, esperar a que se sustituyan los nodos y comprobar que todo está bien antes del siguiente. Con tres versiones de retraso, tres veces.

En VKS 3.8 llegan los chained upgrades: eliges la versión final y VKS se encarga del resto desde una sola petición.

- Calcula y ejecuta en orden los saltos intermedios (hasta N+3, sin saltarse ninguna minor).
- Actualiza los add-ons de VKS después de cada salto.
- Antes de tocar nada valida la ruta, el cluster template y los add-ons, y avisa de lo que puede bloquear el drain, como un PodDisruptionBudget que no permite interrupciones.
- Se detiene si un add-on no está sano.

Para quien tiene muchos clusters o ventanas de mantenimiento difíciles de conseguir, es pasar de una cadena de proyectos a una sola petición planificada.

Lo que no cambia: la compatibilidad de las aplicaciones y de los operators de terceros sigue siendo cosa del equipo de plataforma, así que ensayarlo fuera de producción sigue siendo imprescindible.

En el blog lo veréis con una demo de 1.35 a 1.37: https://blogs.vmware.com/cloud-foundation/2026/12/14/chained-upgrades-in-vmware-vsphere-kubernetes-service-3-8/

Fuente: [www.youtube.com](https://www.youtube.com/watch?v=ItialHpsDkY)

Fuente: [techdocs.broadcom.com](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-release-notes.html)
