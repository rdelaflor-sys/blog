---
title: "VMware HyperArmor: virtual patching en ESX mientras llega el parche de la VMSA"
description: "VMware HyperArmor: qué hace el virtual patching, la positive security y el MFA en SSH de ESX, qué no cubre y por qué no sustituye al parche de la VMSA."
date: 2026-12-14T14:38:13+01:00
translationKey: "hyperarmor-virtual-patching-no-sustituye-parche"
image: "diagrama.png"
tags: [VMware, VCF, HyperArmor, vSphere, Ciberseguridad]
---

«Ya tenemos HyperArmor, el parche puede esperar.» No quiero oír esta frase cuando salga la próxima VMSA crítica. Os cuento qué hace, qué no hace y para qué sirve de verdad.

![Diagrama de VMware HyperArmor en el host ESX: virtual patching, positive security y MFA en SSH hasta aplicar el parche](diagrama.png)

Qué hace HyperArmor, con mis palabras:

- Virtual patching en el host ESX: intercepta en tiempo real lo que intenta ejecutarse y bloquea la explotación de la vulnerabilidad sin reiniciar el host.
- Positive security: un ESX ejecuta pocos procesos y muy predecibles. HyperArmor toma eso como base y bloquea cualquier ejecutable, script o escritura no autorizados.
- MFA en SSH: después de la contraseña pide un código TOTP ligado a otra identidad. Con una contraseña robada ya no se llega a la línea de comandos.

A un responsable de seguridad que no conoce vSphere se lo explicaría así: la cerradura de la puerta trasera está rota y el cerrajero no viene hasta la semana que viene. Mientras tanto, pones a alguien en la puerta con una lista y solo entra quien está en ella. Es muchísimo mejor que dejarla abierta, pero la cerradura sigue rota.

Qué no hace:

- No corrige el código vulnerable. El fallo sigue ahí; lo que se bloquea es la forma de aprovecharlo.
- Protege el host ESX. Si la VMSA afecta a otro componente, hay que mirarlo aparte.
- No sustituye a las otras capas: vDefend en la red y VMware Live Recovery para recuperarse.

Dónde lo veo útil de verdad:

- En el tiempo que pasa desde que se publica la VMSA hasta que el parche está validado y desplegado en producción.
- Con ventanas de mantenimiento lejanas o congeladas.
- En hosts que no se pueden tocar cuando a uno le gustaría.

A quien piense que el parche puede esperar le diría que el virtual patching sirve para ganar tiempo, no para quedarse a vivir en él. Cada semana sin parchear es apostar a que nadie encuentre otro camino hacia el mismo fallo. Además, con vSphere live patching, cuando el parche lo admite, se aplica sin evacuar las VMs. Así que «no puedo parar el host» ya pesa menos que antes.

Mi regla: HyperArmor para el mientras tanto y el parche en cuanto esté validado. Las dos cosas, no una u otra.

¿Cómo lo estáis planteando en vuestros equipos?

Anuncio en el blog de VCF: https://blogs.vmware.com/cloud-foundation/2026/10/13/proactive-hypervisor-defense-introducing-vmware-hyperarmor/
Primeros pasos, de Stephan McTighe: https://stephanmctighe.com/posts/getting-started-with-vmware-hyperarmor/
Documentación de HyperArmor 1.0: https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/pdf/vmware/vcf/hyper-armor/vmware-cloud-foundation-hyperarmor-1-0.pdf
