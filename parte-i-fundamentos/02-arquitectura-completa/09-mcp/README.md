# 2.9 MCP

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.9

---

MCP — Model Context Protocol — es el estándar que define cómo un LLM se conecta con herramientas externas. Es el protocolo que hace que los agentes funcionen de manera consistente, sin importar qué modelo uses o qué herramienta quieras conectar.

---

## El problema que MCP resuelve

Antes de MCP, cada integración era custom. Si querías que tu LLM pudiera buscar en Google, tenías que implementar esa integración específica para tu stack específico. Si querías conectar con Notion, otra integración custom. Con GitHub, otra. Cada tool tenía su propio formato, su propia autenticación, su propio manejo de errores.

MCP estandariza todo eso. Define un protocolo común para que cualquier herramienta pueda comunicarse con cualquier LLM — igual que HTTP estandarizó cómo los servidores web se comunican con los browsers.

```
Sin MCP:
  LLM ←→ integración custom para Notion
  LLM ←→ integración custom para GitHub
  LLM ←→ integración custom para tu filesystem
  (cada una diferente, mantenimiento multiplicado)

Con MCP:
  LLM ←→ protocolo MCP ←→ MCP server de Notion
                        ←→ MCP server de GitHub
                        ←→ MCP server del filesystem
  (una sola interfaz estándar para todo)
```

---

## Cómo funciona

Un **MCP server** es un proceso que expone herramientas a través del protocolo MCP. Puede correr localmente (en tu máquina) o en un servidor remoto.

El LLM (o más precisamente, el cliente MCP que lo orquesta) se conecta al server y puede:
- Descubrir qué herramientas están disponibles y qué hacen
- Llamar esas herramientas con parámetros específicos
- Recibir los resultados de vuelta en formato estándar

```
Cliente MCP (tu backend / Claude / Cursor)
    │
    ├── MCP server: filesystem
    │     herramientas: read_file, write_file, list_directory
    │
    ├── MCP server: GitHub
    │     herramientas: list_repos, create_issue, read_file
    │
    └── MCP server: ChromaDB
          herramientas: query_collection, add_document
```

---

## Los MCP servers más útiles para AItooling

| Server | Qué permite |
|---|---|
| `filesystem` | Leer y escribir archivos locales |
| `github` | Interactuar con repos, issues, PRs |
| `brave-search` | Búsqueda web sin API key de Google |
| `puppeteer` | Navegar y scrape páginas web |
| `postgres` | Consultar y modificar bases de datos |
| `slack` | Leer y enviar mensajes en Slack |
| `google-drive` | Acceder a documentos de Drive |
| `memory` | Memoria persistente con grafo de conocimiento |

Anthropic mantiene un repositorio oficial de MCP servers. La comunidad ha construido cientos más.

---

## MCP en tu stack AItooling

En la práctica, MCP es lo que conecta tu LLM con el mundo real. Con los servers correctos instalados:

- Le pides al asistente que lea un archivo de tu sistema → usa el MCP server de filesystem
- Le pides que busque información actualizada → usa el MCP server de búsqueda web
- Le pides que cree un issue en GitHub → usa el MCP server de GitHub
- Le pides que consulte tu base de conocimiento → usa tu MCP server custom de ChromaDB

Todo esto sin salir de la conversación. El LLM orquesta las herramientas, tú ves el resultado.

---

## La limitación importante

MCP da acceso, no juicio. Si le das al LLM acceso a escribir en tu filesystem y a enviar emails, puede hacerlo — incluyendo en casos donde no debería. La configuración de permisos y los puntos de confirmación humana no son opcionales cuando los agentes tienen acceso a herramientas con efectos reales.

La Parte VI cubre la seguridad de agentes en detalle.

---

*← Anterior: [2.8 Agentes](../08-agentes/README.md)*
*→ Siguiente: [2.10 Deep Research](../10-deep-research/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
