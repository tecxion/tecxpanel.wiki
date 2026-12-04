# Integración con IA (MCP) 🔴

Puedes dejar que una IA como **Claude** consulte (y, si quieres, gestione) tu servidor **sin darle tu contraseña ni acceso SSH**. Funciona mediante **tokens de API** y un pequeño programa, el **servidor MCP**, que se ejecuta en **tu ordenador** (no en el VPS).

> En el panel, el botón **ⓘ** de la barra superior abre un resumen de esta guía.

## 1. Crear un token

**Ajustes → Tokens de API → Crear token**. Te pide tu contraseña (y el código 2FA si lo tienes). El token se muestra **una sola vez**: cópialo. El panel solo guarda una huella (hash) del token.

| Ámbito | Qué permite | Caducidad |
|---|---|---|
| **Solo lectura** (por defecto) | Ver estado, historial de CPU/RAM/disco, apps y sus versiones, contenedores, logs, SSL y copias. | 30 / 90 / 365 días |
| **Lectura y acciones** | Lo anterior + reiniciar apps y contenedores, crear copias completas y renovar SSL. | 30 / 90 / 365 días |
| **Control total** | Casi todo el panel, incluida la **ejecución de comandos como root**. | 7 / 30 días |

Para crear un token de **Control total** hay que encender antes el interruptor **«Control total de IA»** en Ajustes (apagado por defecto). Apagarlo **anula al instante** todos los tokens de control total.

> ⚠️ Un token de control total equivale a darle **root** a la IA. Úsalo solo cuando lo necesites y revócalo después. Lo que ya haya hecho no se deshace al revocarlo.

Ningún token puede crear, ver ni borrar otros tokens. Cada acción que no sea de lectura queda en la **auditoría** como `apitoken.call`.

## 2. Instalar el servidor MCP en tu ordenador

Necesitas **Node.js 18 o superior**. Descarga el repositorio y, en la carpeta `mcp`:

```bash
cd mcp && npm install
npm run setup                                   # Claude Desktop (te pregunta URL y token)
npm run setup -- --code --url https://TU-PANEL  # Claude Code
npm run setup -- --both --write                 # ambos, con acciones
npm run setup -- --code --admin                 # con control total y comandos
```

El instalador comprueba el token, hace una copia de tu configuración y no toca otros servidores MCP que tengas. Por defecto instala solo lectura.

La URL del panel debe ser **HTTPS**, y un token solo vale para el panel donde se creó.

## 3. Úsalo

Pídele a Claude cosas como *"¿cómo está mi servidor?"*, *"¿qué certificados caducan pronto?"*, *"enséñame los últimos errores de la app tienda"* o, con acciones, *"reinicia la app tienda"*.

Con control total, la herramienta `ejecutar_comando` funciona como una terminal: hasta 110 segundos por comando y devuelve los últimos 64 KB de salida.

Guía técnica completa: [`mcp/README.md`](https://github.com/tecxion/tecxpanel/blob/main/mcp/README.md).

## Asistente IA dentro del panel (2.17)

Chat en el propio panel (**Asistente IA**, en el menú) que consulta tu servidor con las mismas herramientas que el servidor MCP: estado, historial de CPU/RAM/disco, sitios, apps, contenedores, logs, certificados y copias. Usa Claude con tu propia clave de API de Anthropic, guardada cifrada. Para **reiniciar** una app o un contenedor, **crear una copia** o **renovar un certificado** te pide permiso con un botón; nunca ejecuta comandos de shell.

1. Crea una clave en [console.anthropic.com](https://console.anthropic.com/settings/keys).
2. En el panel abre **Asistente IA**, pega la clave y elige el modelo (Opus es el más capaz; Haiku, el más barato).
3. Pregunta en lenguaje normal: «¿qué contenedores están parados?», «¿caduca algún certificado este mes?».

> Lo que el asistente consulta (incluidos logs) se envía a Anthropic para responder. El consumo se cobra en tu cuenta de Anthropic.
