---
title: "Hardening de vSphere continuo con Security Posture Management y Salt en VCF 9.1"
description: "Security Posture Management y Salt en VCF 9.1: cómo evaluar, ver y corregir el hardening de hosts ESX y vCenter de forma continua y segura."
date: 2026-12-22T09:37:12+01:00
translationKey: "hardening-vsphere-continuo-vcf-9-1"
image: "diagrama.png"
tags: [VMware, VCF, vSphere, Hardening, Security]
---

¿Cómo demuestras hoy que tus hosts ESX y tu vCenter siguen cumpliendo la guía de hardening? Si la respuesta es «una hoja de cálculo y un script que pasamos de vez en cuando», no eres el único.

![Diagrama del ciclo evaluar, ver y corregir de Security Posture Management y Salt sobre hosts ESX y vCenter en VCF 9.1](diagrama.png)

Es un patrón muy común. Se descarga la vSphere Security Configuration Guide, se revisa una vez, se aplica lo que se puede y se documenta en un Excel. Luego llegan las actualizaciones, los hosts nuevos y el cambio rápido para resolver una incidencia, y nadie vuelve a comprobarlo hasta la siguiente auditoría.

El problema no es la guía, es el método: una foto puntual de algo que cambia cada semana.

En VCF 9.1, Security Posture Management y Salt cambian el planteamiento:

- Evaluar: la configuración de hosts y vCenter se compara de forma periódica y programada con una línea base de hardening, no una vez al año.
- Ver: queda claro qué falla y dónde, en lugar de estar repartido entre CSV y scripts de distintas personas.
- Corregir: Salt aplica el estado deseado sobre lo que no cumple cuando tú lo decides, o automatizado por API.

Para un equipo de operación, la pregunta deja de ser «¿estamos bien?» y pasa a ser «¿qué hacemos con lo que se ha salido?». Ajustes como SSH, Lockdown Mode, syslog o NTP ya no dependen de que alguien se acuerde de revisarlos después de un parche.

Mi recomendación: empezar solo detectando y avisando. Ver el estado real durante unas semanas y separar las excepciones justificadas de los errores. Después, empezar a corregir por bloques y automatizarlo por API cuando haya confianza, empezando por los ajustes con menos riesgo.

Lo que suele frenar no es la herramienta. Es el miedo a que una corrección automática rompa algo en producción y la duda de quién responde de ese cambio. Eso se resuelve con proceso, no con más scripts.

¿Cómo lo comprobáis hoy y cada cuánto? ¿Qué ajuste veis que se pierde más después de una actualización? ¿Corregiríais de forma automática o solo avisaríais?

La documentación oficial explica cómo evaluar y corregir con Security Posture Management: https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/security-and-compliance/security-posture-management/compliance-assessment-and-reporting-using-security-posture-`management.html`

Y si queréis ver la API de Salt que hay detrás, en el blog de VCF hay un ejemplo con NTP: https://blogs.vmware.com/cloud-foundation/2026/11/25/using-the-salt-api-behind-vcf-security-posture-management/
