---
title: "VCF Automation: del catálogo de demo al catálogo que los equipos usan a diario"
description: "VCF Automation: cómo pasar de la demo a un catálogo que se usa a diario, con VMs completas, acciones Day-2 y blueprints con Salt, Ansible y Terraform."
date: 2026-12-07T13:33:09+01:00
translationKey: "catalogo-vcf-automation-uso-diario"
image: "diagrama.png"
tags: [VMware, VCF, VCFAutomation, NSX, PlatformEngineering]
---

Una demo de VCF Automation impresiona enseguida. Que los equipos pidan sus máquinas desde el catálogo todos los días es otra historia.

![Diagrama de un blueprint de VCF Automation con VMs, Salt, Ansible, Terraform y NSX en una sola petición](diagrama.png)

Después de la primera demo, lo que suele frenar no es la herramienta, sino todo lo que le falta a la VM para ser útil. Si sale sin los discos formateados ni los agentes de backup, monitorización o seguridad, y luego hay que abrir tickets para pedir la IP, las reglas de firewall y terminar la configuración, el catálogo se queda en escaparate.

Mi recomendación para empezar es un solo elemento de catálogo: la VM que más se pide, pero completa. Discos ya formateados, agentes instalados y acciones Day-2 (ampliar disco, cambiar tamaño) desde el mismo portal. Si así se ahorran días de espera, el valor se nota de por sí.

El siguiente paso es pasar de la VM a la aplicación entera. Y aquí conviene aclarar algo: Salt, Ansible y Terraform no se ejecutan aparte, después del despliegue. VCF Automation tiene integraciones con las tres, y cada una se añade como un componente más dentro del blueprint de la aplicación, enlazado a sus VMs. Quien pide desde el catálogo hace una sola petición y la configuración forma parte del propio despliegue.

- Salt (SaltStack): es open source y VMware tiene su versión con interfaz gráfica. En el blueprint, el componente de Salt instala el minion en la VM, aplica los state files (sistema operativo, agentes) y la mantiene en el estado definido, sin cambios no controlados.
- Ansible: se integra tanto Ansible open source como Ansible Automation Platform. El componente se enlaza a la VM y lanza los playbooks que ya existen para el middleware o la aplicación.
- Terraform: una configuración de Terraform guardada en Git entra en el blueprint como un recurso más, junto a las VMs, para los equipos que ya definen su infraestructura como código.
- NSX: la IP se asigna al desplegar y las reglas de firewall se crean con la propia aplicación, a partir de los grupos de seguridad definidos en el mismo blueprint. Ni ticket de red ni ticket de firewall.

Con eso, alguien pide una aplicación de tres capas desde el catálogo y recibe sus VMs configuradas, con su direccionamiento y sus reglas de firewall, listas para usar. Todo sale de un único blueprint, no de varias herramientas encadenadas a mano.

Después vienen los blueprints en Git, para versionarlos y revisarlos como código, y la integración con Service Management, para que las aprobaciones y los cambios sigan el proceso de siempre en toda la flota.

Y con infraestructura no basta: hacen falta seguridad, redes, operaciones, los equipos de aplicaciones que lo van a usar y quien lleva el ITSM. Cada integración tiene un dueño, y si no participan desde el principio, el catálogo no pasa de la demo.

¿Qué fue lo primero que publicasteis en vuestro catálogo? ¿Y qué tenéis ya dentro del blueprint: Salt, Ansible o Terraform?
