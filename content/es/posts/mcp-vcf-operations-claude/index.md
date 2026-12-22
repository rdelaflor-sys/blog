---
title: "Hablar con VCF Operations desde Claude con un servidor MCP, paso a paso"
description: "Cómo conectar VCF Operations 9.1 a un asistente de IA con un servidor MCP de la comunidad, en solo lectura y con TLS verificado."
date: 2026-12-22T12:26:28+01:00
translationKey: "mcp-vcf-operations-claude"
image: "diagrama.png"
tags: [VMware, VCF, VCF Operations, MCP, IA, Home lab]
---

Quería preguntarle cosas a mi VCF Operations en lenguaje normal: qué alertas tengo, qué host va justo de memoria, cuánto me queda de capacidad.

VCF 9.1.1 ya trae un asistente de IA, en Tech Preview. Pero funciona con Google Gemini o con modelos en VCF Private AI Services, y necesita VCF Management Services. En mi laboratorio no me cabe.

La alternativa es un servidor MCP. Os cuento cómo lo he montado.

## Qué es un MCP, en dos líneas

MCP (Model Context Protocol) es una forma estándar de darle herramientas a un modelo de IA. El servidor MCP traduce: el modelo pide «lista de alertas» y él llama a la API de VCF Operations.

El modelo no entra en tu entorno. Solo puede usar las herramientas que el servidor le ofrece.

![Diagrama: Claude Code habla con el servidor MCP y este con la API de VCF Operations](diagrama.png)

## Qué he usado

- VCF Operations 9.1.2, en mi home lab.
- [VMware-Aria](https://github.com/vmware-skills/VMware-Aria) 2.5.0, un proyecto de la comunidad con licencia MIT. **No es de VMware ni de Broadcom.**
- Claude Code como cliente. Vale cualquiera que hable MCP.
- Un PC con Linux que llega a VCF Operations por el 443.

Hay más proyectos. Elegí este porque conoce la API de la versión 9.1 y porque tiene un modo de solo lectura.

## Paso 1. Un usuario de solo lectura

Es el paso más importante. El límite de verdad lo ponen los permisos de la cuenta, no la IA.

En VCF Operations: **Operate > Administration > Control Panel > Access Control**. Creo una cuenta local, `mcp-lectura`, y dejo sin marcar «Require password change at next login».

![Alta del usuario mcp-lectura en Access Control](capturas/01-usuario.png)

Más abajo, en **Assign Roles and Scope**, el rol **ReadOnly** y el ámbito **All Objects**.

![Rol ReadOnly asignado a todos los objetos](capturas/02-rol.png)

## Paso 2. Instalar el servidor MCP

Uso [uv](https://docs.astral.sh/uv/), un instalador de programas de Python. Yo no lo conocía. Mete cada herramienta en su propia carpeta, sin sudo y sin tocar el Python del sistema.

Si no lo tenéis, se instala así:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Y con él, el servidor MCP:

```bash
uv tool install vmware-aria==2.5.0
```

No hay que descargar nada de GitHub antes. `uv` baja el paquete ya preparado de PyPI, el almacén público de paquetes de Python, junto con lo que necesita. GitHub sirve para ver el código y la documentación. Fijo la versión para saber qué estoy ejecutando.

![Instalación de vmware-aria con uv](capturas/03-instalacion.png)

## Paso 3. Confiar en el certificado, no desactivarlo

VCF Operations viene con un certificado firmado por su propia CA. Lo fácil es desactivar la verificación, pero entonces mandas usuario y clave a quien conteste. Mejor guardar esa CA:

```bash
mkdir -p -m 700 ~/.vmware-aria
openssl s_client -connect vcfops.lab.lan:443 -showcerts </dev/null 2>/dev/null \
  | awk '/BEGIN CERT/{n++} n==2' | sed -n '/BEGIN/,/END/p' > ~/.vmware-aria/vcfops-ca.pem
```

El segundo certificado de la cadena es la CA. Comprobad la huella con la que veis en el navegador antes de fiaros:

```bash
openssl x509 -in ~/.vmware-aria/vcfops-ca.pem -noout -subject -fingerprint -sha256
```

Importante: usad el nombre (FQDN) que aparece en el certificado.

## Paso 4. Configurar la conexión

```bash
export SSL_CERT_FILE=~/.vmware-aria/vcfops-ca.pem
vmware-aria init
```

El asistente pregunta nombre, servidor, usuario y clave. La clave no se ve al escribirla. La guarda en `~/.vmware-aria/.env`, solo legible por mi usuario, pero **codificada, no cifrada**: otro motivo para que la cuenta sea de solo lectura.

![Asistente vmware-aria init con la conexión correcta](capturas/04-init.png)

A mí me falló a la primera, con un 401: había puesto el usuario en el asistente antes de crearlo en VCF Operations. En la tabla se ve claramente que es un error de usuario y no de acceso.

![El primer intento: la red responde, pero falla la autenticación con un 401](capturas/04b-error-401.png)

## Paso 5. Probar sin IA

Antes de meter la IA, compruebo que los datos llegan:

```bash
vmware-aria doctor
vmware-aria alert list
```

![Resultado de vmware-aria doctor, todo en PASS](capturas/05-doctor.png)

Si esto falla, el problema es de red, certificado o permisos, no del modelo.

## Paso 6. Conectarlo a Claude Code

```bash
claude mcp add vmware-aria -s user \
  -e SSL_CERT_FILE=$HOME/.vmware-aria/vcfops-ca.pem \
  -- $HOME/.local/bin/vmware-aria mcp --expose read
```

El proyecto trae 46 herramientas: 36 leen y 10 escriben. Con `--expose read` solo se ofrecen las 36 de lectura. Es la segunda barrera; la primera es la cuenta de solo lectura.

Dentro de Claude Code, `/mcp` tiene que mostrar el servidor con 36 herramientas:

![El servidor MCP conectado en Claude Code con 36 herramientas](capturas/06-claude.png)

## Paso 7. Preguntar

Abro una sesión nueva de Claude Code y pregunto.

**«¿Qué alertas activas tengo y cuál miro primero?»**

Encontró 8 alertas y me dijo que empezara por la CPU del NUC. Es el host físico, y los dos ESXi anidados del clúster vSAN corren encima. Para él, lo más probable es que las otras cinco alertas de hoy vengan de ahí.

Me ahorra ir una por una. Pero «lo más probable» no me basta, así que sigo preguntando.

![Pregunta sobre las alertas activas y respuesta de Claude](capturas/07-alertas.png)

**«¿Por qué tiene contención? Compruébalo con métricas»**

Aquí es donde me convenció. Miró el host y sus VMs una por una y volvió con esto:

- El NUC tiene 2 núcleos y 10 vCPUs encendidas.
- La demanda de CPU es del 98 % de media. Ni en calma baja del 89 %.
- Los picos, de hasta el 160 %, los provocan esx01 y esx02.
- La memoria no es la causa.

Lo que no podía saber es qué pasaba en esos hosts, y me lo dijo. Era yo, arrancando unas VMs de prueba con tan poca memoria que se reiniciaban sin parar.

Para mí ese es el reparto: la IA junta los datos en menos de un minuto y yo pongo el contexto.

**«Cancela esa alerta»**

No pudo. Me dijo que el servidor no le ofrece herramientas de escritura. Y si se las ofreciera, tampoco: la misma operación contra la API con ese usuario devuelve un 403.

### Contrastar siempre

Comparé el dato con la gráfica del host en VCF Operations: 160,32 % a las 11:28. Coincide con lo que me dijo Claude.

![La demanda de CPU del NUC en VCF Operations](capturas/08-contraste.png)

## Lo que hay que tener claro

- **Los datos salen.** Si usáis un modelo en la nube, los nombres, IP y alertas que consulte viajan al proveedor. En un laboratorio me vale. En una empresa hay que preguntarlo antes.
- **Es de la comunidad.** Sin soporte de Broadcom. Antes de instalarlo le pedí a Claude que revisara el código: solo se conecta al servidor que le configuras.
- **La IA se puede equivocar.** Contrastad con la interfaz antes de tocar nada.

## Lo siguiente

Quiero repetirlo con un modelo local, para que no salga nada de casa. El servidor MCP será el mismo; cambia quién pregunta.

¿Lo habéis probado ya? ¿Qué le preguntaríais a vuestro VCF Operations?

---

Más información:

- Asistente de IA de VCF 9.1.1, por William Lam: https://williamlam.com/2026/09/vcf-9-1-1-enabling-the-the-new-ai-assistant-for-vcf-in-vcf-operations.html
- Proyecto VMware-Aria: https://github.com/vmware-skills/VMware-Aria
