---
title: "VMSA-2026-0013 y 0012: cómo parchear vSphere Supervisor, VKS, VKr y DSM"
description: "VMSA-2026-0013 en vSphere Supervisor y VKS: inventario, responsable, workaround y orden de actualización durante la congelación de cambios de Navidad."
date: 2026-12-18T12:07:15+01:00
translationKey: "vmsa-2026-0013-parchear-supervisor-vks"
image: "diagrama.png"
tags: [VMware, VCF, vSphere, Kubernetes, VKS]
---

Dos VMSA críticas en plena congelación de cambios de Navidad, y para una de ellas, la 0013, todavía no hay parche: solo un workaround. Así priorizaría yo la 0012 y la 0013.

![Diagrama con vCenter, Supervisor, VKS, VKr y DSM y el orden en que se actualizan](diagrama.png)

ESX y vCenter se parchean con procesos ya rodados. El Supervisor, las VKr y DSM se quedan en tierra de nadie: infraestructura cree que son cosa de plataforma, y plataforma cree que son cosa de infraestructura. Mientras tanto, nadie los actualiza con la misma urgencia. Y si no hay un responsable claro, tampoco hay nadie que aplique un workaround.

Lo que revisaría esta semana:

1. Inventario. Versión del Supervisor, de VKS, la VKr de cada cluster y la de DSM. Lo que no está en el inventario no entra en ningún ciclo de parches ni recibe ningún workaround.

2. Un responsable con nombre. Quién tiene cada componente y quién decide cuándo se actualiza. Si la respuesta es «depende», no lo tiene nadie.

3. No es un vCenter. Parchear vCenter es actualizar un appliance. Actualizar el Supervisor o una VKr implica rolling updates de nodos, y eso afecta a las aplicaciones: réplicas, PodDisruptionBudgets y espacio para los nodos nuevos. Hay que hablarlo antes con los equipos de aplicaciones.

4. Orden. Primero leer la VMSA: versiones afectadas, workaround y, cuando las haya, versiones corregidas. Para la 0013, hoy lo que se puede aplicar es el workaround. Cuando salga el parche, revisar la Interoperability Matrix y seguir este orden: vCenter si hace falta, el Supervisor, VKS y las VKr cluster a cluster, empezando por los que no son de producción. DSM, según su propia documentación.

5. Comprobaciones. Antes: salud del Supervisor y de los clusters, capacidad libre para el rolling update y backup. Después: estado de los nodos y de las aplicaciones, no solo «upgrade completado». Con el workaround, lo mismo: comprobar que está aplicado en todos los entornos afectados y que nada ha dejado de funcionar.

6. Dos críticas (0012 y 0013) en plena congelación de Navidad. No hace falta decidir entre todo o nada. Mira la exposición real de cada una: quién puede llegar a esas interfaces. Aplica los workarounds que publique cada VMSA y pide una excepción acotada para lo que esté más expuesto. En la 0013 no hay parche todavía,  así que el workaround es lo que entra en esa excepción. Lo que se aplace, con el riesgo aceptado por escrito y una fecha.

Y que el workaround no se quede como solución definitiva: cuando salga el parche de la 0013, hay que planificarlo como cualquier otro.

La congelación de cambios está para proteger la estabilidad, no para dejar abierta una vulnerabilidad crítica sin que nadie lo haya decidido.

¿En vuestros entornos quién es el responsable del Supervisor?

VMSA-2026-0013: https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/40167
