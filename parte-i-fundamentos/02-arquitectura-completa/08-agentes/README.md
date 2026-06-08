# 2.8 Agentes

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.8

---

Un agente es un LLM con herramientas. En lugar de solo generar texto como respuesta, puede ejecutar acciones: buscar en la web, leer archivos, llamar APIs, escribir y correr código, actualizar bases de datos.

La diferencia es fundamental:

```
LLM sin herramientas:
  Tú: "¿Cuál es el precio actual de las acciones de Apple?"
  LLM: "No tengo acceso a datos en tiempo real, pero en mi training..."

LLM con herramienta de búsqueda web (agente):
  Tú: "¿Cuál es el precio actual de las acciones de Apple?"
  Agente: [llama herramienta: web_search("AAPL stock price")]
          [recibe resultado: $213.49]
          "El precio actual de Apple es $213.49."
```

---

## Cómo funciona un agente

El ciclo de un agente es: pensar → actuar → observar → repetir.

```
1. PENSAR
   El LLM recibe el mensaje del usuario y decide:
   ¿Necesito usar alguna herramienta para responder esto?
   ¿Cuál? ¿Con qué parámetros?

2. ACTUAR
   Llama a la herramienta (búsqueda web, API, ejecutor de código...)
   El resultado llega de vuelta al LLM como nuevo contexto

3. OBSERVAR
   El LLM ve el resultado y decide:
   ¿Tengo suficiente información para responder?
   ¿Necesito otra herramienta?

4. RESPONDER (cuando tiene suficiente información)
   Genera la respuesta final para el usuario
```

Este ciclo puede repetirse múltiples veces en una sola consulta. Un agente de investigación puede hacer 10 búsquedas, leer 5 páginas, y sintetizar todo antes de responder.

---

## Qué tipos de herramientas existen

| Herramienta | Qué permite |
|---|---|
| Búsqueda web | Acceder a información actual |
| Ejecutor de código | Correr Python, hacer cálculos, analizar datos |
| Lector de archivos | Leer PDFs, CSVs, documentos locales |
| APIs externas | Conectar con cualquier servicio (email, calendario, CRM) |
| ChromaDB | Consultar tu base de conocimiento personal |
| Navegador web | Interactuar con páginas, no solo leerlas |
| Terminal | Ejecutar comandos del sistema |

---

## Agentes en el contexto de AItooling

En un sistema AItooling maduro, los agentes son los brazos del sistema — ejecutan trabajo, no solo generan texto.

**Casos de uso donde los agentes brillan:**

- **Investigación automatizada:** el agente busca en múltiples fuentes, lee los artículos relevantes, y produce un resumen estructurado
- **Pipeline de contenido:** recibe una idea → investiga → escribe borrador → formatea → guarda en el lugar correcto
- **CRM personal:** cuando mencionas a alguien, el agente busca en tu base de contactos y recupera el contexto de tu relación
- **Monitoreo:** corre en background, detecta eventos relevantes (nuevo artículo de alguien que sigues, cambio en un competidor), y te notifica con contexto

**Donde los agentes fallan:**

- Tareas con alta ambigüedad y muchos casos edge
- Flujos que requieren juicio humano en puntos críticos
- Cuando el costo del error es alto y no hay revisión antes de ejecutar

---

## La diferencia entre un agente simple y un sistema de agentes

Un agente simple es un LLM con un set de herramientas. Funciona bien para tareas lineales.

Un sistema de agentes (multi-agent) tiene agentes especializados que se coordinan:

```
Agente Orquestador
  ├── Agente Investigador    (búsqueda web, lectura de documentos)
  ├── Agente Analista        (análisis de datos, cálculos)
  └── Agente Escritor        (redacción, formateo, edición)
```

El orquestador recibe la tarea, la descompone, delega a los agentes especializados, y sintetiza los resultados. Los bloques de Agentes (Parte VI) cubren esto en profundidad.

---

*← Anterior: [2.7 Memoria](../07-memoria/README.md)*
*→ Siguiente: [2.9 MCP](../09-mcp/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
