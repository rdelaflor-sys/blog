---
title: "vSphere HA en clusters vSAN: qué cambia y qué reviso siempre"
description: "vSphere HA en vSAN: red de heartbeats, isolation address, heartbeat datastores y respuesta ante aislamiento. Lo que reviso antes de producción."
date: 2026-12-04T13:09:14+01:00
translationKey: "vsphere-ha-en-clusters-vsan"
image: "diagrama.png"
tags: [VMware, vSAN, vSphere, VCF]
---

En un cluster vSAN, vSphere HA no funciona igual que con cabina. Si dejas los valores por defecto, puede que lo descubras en producción.

![vSphere HA en un cluster vSAN](diagrama.png)

Lo que reviso siempre:

- Red: los heartbeats de HA van por la red de vSAN. Para cambiar esa red, desactiva HA antes y vuelve a activarlo después.
- Isolation address: no dejes la puerta de enlace por defecto. Pon `das.isolationaddress0` con una IP que responda en la red de vSAN y configura `das.usedefaultisolationaddress=false`.
- Heartbeat datastores: el datastore vSAN no vale. Si no hay otro almacenamiento compartido, HA depende solo de la red.
- Response for Host Isolation: «Power off and restart VMs». El host aislado pierde el acceso a los objetos de vSAN y sus VMs no pueden seguir escribiendo.
- Provoca un aislamiento antes de pasar a producción y revisa la secuencia completa: qué hace HA, qué hace vSAN y dónde arrancan las VMs.

Aislamiento: un host se queda solo y no llega ni a la isolation address. Partición: grupos de hosts que se ven entre sí, pero no con el resto.

¿Qué ajuste de HA os encontráis mal configurado más a menudo?
