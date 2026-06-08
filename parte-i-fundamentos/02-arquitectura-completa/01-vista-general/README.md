# 2.1 Vista general

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.1

---

Un sistema AItooling no es una aplicación — es una arquitectura de capas. Cada capa tiene una responsabilidad específica, y el valor del sistema viene de cómo se conectan, no de ninguna pieza individual.

Antes de entrar al detalle de cada componente, necesitas el mapa completo. Si entiendes cómo fluye una petición de principio a fin, todas las decisiones técnicas que siguen tendrán contexto.

---

## El diagrama completo

```
┌─────────────────────────────────────────────────┐
│                   USUARIO                        │
└─────────────────────┬───────────────────────────┘
                      │ mensaje / consulta
                      ▼
┌─────────────────────────────────────────────────┐
│                  FRONTEND                        │
│         Open WebUI / interfaz web                │
│  - Envía el mensaje al backend                   │
│  - Muestra la respuesta en streaming             │
└─────────────────────┬───────────────────────────┘
                      │ API request
                      ▼
┌─────────────────────────────────────────────────┐
│                  BACKEND                         │
│      Orquestador central del sistema             │
│  - Recibe la consulta                            │
│  - Decide qué contexto recuperar                 │
│  - Construye el prompt final                     │
│  - Llama al LLM                                  │
│  - Guarda el resultado en memoria                │
└──────┬──────────────┬──────────────┬────────────┘
       │              │              │
       ▼              ▼              ▼
┌──────────┐  ┌──────────────┐  ┌───────────────┐
│   LLM    │  │  RETRIEVAL   │  │   AGENTES     │
│          │  │              │  │               │
│ Ollama   │  │ Embeddings   │  │ Herramientas  │
│ OpenRouter│  │ ChromaDB     │  │ MCP servers   │
│ OpenAI   │  │ RAG pipeline │  │ Deep Research │
└──────────┘  └──────────────┘  └───────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│                  MEMORIA                         │
│  - Memoria de corto plazo (contexto activo)      │
│  - Memoria de largo plazo (ChromaDB)             │
│  - Memoria estructurada (metadatos, CRM, notas)  │
└─────────────────────────────────────────────────┘
```

---

## Qué hace cada capa

### Frontend
Es la interfaz con la que interactúas. Recibe tu mensaje, lo envía al backend, y muestra la respuesta. En la mayoría de los stacks de AItooling self-hosted, esto es **Open WebUI** — una aplicación web que funciona en tu propio servidor y se conecta a cualquier LLM compatible con la API de OpenAI.

No hay lógica de negocio aquí. El frontend es una ventana, no un cerebro.

### Backend
Es el orquestador. Cuando llega tu mensaje, el backend decide:
- ¿Necesito recuperar contexto de la base de conocimiento?
- ¿Qué herramientas o agentes debo activar?
- ¿Cómo construyo el prompt final para el LLM?
- ¿Qué guardo en memoria después de la respuesta?

En stacks simples, Open WebUI hace también de backend ligero. En stacks avanzados, hay un servidor dedicado (FastAPI, n8n, o un framework de agentes) que orquesta todo.

### LLMs
El modelo de lenguaje que genera la respuesta. Puede ser local (Ollama corriendo en tu máquina) o remoto (OpenRouter, OpenAI API). El backend le envía un prompt y recibe texto de vuelta.

El LLM no tiene memoria propia. No sabe nada de conversaciones anteriores. Todo el contexto que necesita tiene que estar en el prompt que le envías.

### Retrieval (Embeddings + ChromaDB)
Cuando el backend necesita contexto — notas, documentos, conversaciones pasadas — lo recupera de ChromaDB. Para eso, convierte tu consulta en un **embedding** (un vector numérico que representa el significado semántico del texto), busca los vectores más similares en la base de datos, y devuelve los fragmentos relevantes.

Este proceso se llama RAG — Retrieval-Augmented Generation. Lo cubrimos en profundidad en la Parte IV.

### Agentes y MCP
Los agentes son LLMs con herramientas. En lugar de solo generar texto, pueden ejecutar acciones: buscar en la web, leer archivos, llamar APIs, escribir código y ejecutarlo. Los MCP servers (Model Context Protocol) son la capa estándar que conecta el LLM con esas herramientas externas.

### Memoria
La capa que le da continuidad al sistema. Sin memoria, cada conversación empieza de cero. Con memoria, el sistema sabe quién eres, en qué proyectos trabajas, qué decidiste la semana pasada, y qué aprendiste hace seis meses.

---

## El flujo de una consulta real

Para hacer esto concreto, sigamos una consulta de principio a fin:

```
Tú escribes: "¿Cuál era el argumento principal del libro que
              resumí la semana pasada sobre sistemas distribuidos?"

1. Frontend envía el mensaje al backend

2. Backend convierte la consulta en un embedding y busca
   en ChromaDB documentos similares
   → Encuentra el resumen del libro que subiste hace 7 días

3. Backend construye el prompt:
   [Sistema: eres un asistente con acceso a la base de conocimiento del usuario]
   [Contexto recuperado: {resumen del libro}]
   [Usuario: ¿Cuál era el argumento principal?]

4. Backend envía el prompt al LLM (Ollama local o OpenRouter)

5. LLM genera la respuesta basada en el contexto real del libro

6. Backend guarda la conversación en memoria

7. Frontend muestra la respuesta en streaming
```

El resultado: una respuesta fundamentada en tu propio conocimiento, no en lo que el modelo tiene en su training data.

---

## Por qué cada capa existe separada

Podrías pensar que esto es sobreingeniería. ¿Por qué no usar directamente ChatGPT?

La respuesta es control y acumulación:

| Con ChatGPT | Con AItooling propio |
|---|---|
| Tus datos en servidores de OpenAI | Tus datos en tu máquina |
| Sin memoria entre sesiones | Memoria persistente que creces tú |
| Un solo modelo disponible | Cualquier modelo, local o remoto |
| Sin acceso a tu knowledge base | RAG sobre tu propio conocimiento |
| Sin automatizaciones propias | Agentes y flujos que tú defines |
| Costo por token siempre | Costo cero para modelos locales |

La arquitectura por capas te da esa flexibilidad. Cada capa es reemplazable: puedes cambiar el LLM sin tocar el frontend, mejorar el retrieval sin cambiar los agentes, agregar herramientas sin reconstruir el sistema.

---

Los subtemas que siguen entran al detalle de cada capa: qué es, cómo funciona internamente, cómo se configura, y cuándo usar qué alternativa.

---

*← Inicio del capítulo: [Capítulo 2](../README.md)*
*→ Siguiente: [2.2 Frontend](../02-frontend/README.md)*
