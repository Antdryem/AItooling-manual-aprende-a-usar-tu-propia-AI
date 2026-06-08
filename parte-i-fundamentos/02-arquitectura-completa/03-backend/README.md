# 2.3 Backend

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.3

---

El backend es el cerebro del sistema. No genera respuestas — eso lo hace el LLM. No muestra nada — eso lo hace el frontend. El backend decide: qué contexto recuperar, qué herramientas activar, cómo construir el prompt, qué guardar después.

Es el orquestador. Todo pasa por él.

---

## Qué hace exactamente

Cuando llega un mensaje del frontend, el backend ejecuta esta secuencia:

```
1. Recibe la consulta del usuario

2. Decide si necesita contexto externo
   → ¿Hay documentos relevantes en ChromaDB?
   → ¿Hay memoria de conversaciones anteriores que aplique?
   → ¿Necesita llamar a alguna herramienta antes de responder?

3. Construye el prompt final
   [system prompt] + [contexto recuperado] + [historial] + [mensaje del usuario]

4. Llama al LLM con ese prompt

5. Recibe la respuesta (en streaming o completa)

6. Decide qué guardar
   → ¿Esta conversación merece indexarse en ChromaDB?
   → ¿Hay información nueva sobre el usuario que actualizar en memoria?

7. Retorna la respuesta al frontend
```

---

## Tres configuraciones posibles según tu nivel de stack

### Nivel 1: Open WebUI como backend ligero

En la instalación básica, Open WebUI hace de frontend y de backend ligero al mismo tiempo. Maneja el historial de conversaciones, tiene RAG básico integrado, y llama directamente a Ollama o a una API compatible.

**Cuándo usar esto:** Cuando estás empezando, cuando el caso de uso es conversacional sin automatizaciones complejas, o cuando no necesitas agentes.

**Limitación:** Poca flexibilidad para lógica de negocio personalizada. El RAG integrado de Open WebUI es básico — funciona, pero no es configurable en profundidad.

### Nivel 2: Backend propio en FastAPI o similar

Un servidor Python que expone endpoints REST. Tú defines exactamente qué ocurre con cada mensaje: cómo se hace el retrieval, qué agentes se activan, qué se guarda.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class ChatRequest(BaseModel):
    message: str
    conversation_id: str

@app.post("/chat")
async def chat(request: ChatRequest):
    # 1. Recuperar contexto relevante de ChromaDB
    context = retrieval_pipeline.query(request.message)

    # 2. Construir prompt con contexto
    prompt = build_prompt(request.message, context)

    # 3. Llamar al LLM
    response = llm_client.complete(prompt)

    # 4. Guardar en memoria
    memory.save(request.conversation_id, request.message, response)

    return {"response": response}
```

**Cuándo usar esto:** Cuando necesitas control fino sobre el RAG, cuando tienes lógica de negocio específica, o cuando construyes flujos multi-paso.

### Nivel 3: n8n u orquestador de flujos

n8n es una herramienta de automatización visual (como Zapier, pero self-hosted y con nodos de IA). Puedes construir flujos complejos sin código: "cuando llega un email → extraer información → actualizar ChromaDB → notificar al sistema".

**Cuándo usar esto:** Para automatizaciones que conectan múltiples servicios externos, cuando el trigger no es una conversación sino un evento (email, webhook, horario).

---

## La API de OpenAI como estándar de facto

Una cosa que simplifica mucho el backend: casi todas las herramientas del ecosistema (Ollama, OpenRouter, LM Studio, vLLM) exponen la misma API que OpenAI. Esto significa que tu backend puede hablar con cualquier LLM usando el mismo código:

```python
from openai import OpenAI

# Conectando a Ollama local — misma API, diferente base_url
client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama"  # Ollama no requiere key real, pero el campo es obligatorio
)

# Conectando a OpenRouter — misma interfaz
client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="tu-api-key-de-openrouter"
)

# La llamada es idéntica en ambos casos
response = client.chat.completions.create(
    model="llama3.2",  # o "anthropic/claude-3-5-sonnet" en OpenRouter
    messages=[{"role": "user", "content": "Hola"}]
)
```

Esto te da portabilidad: puedes cambiar de modelo o de proveedor sin reescribir tu backend.

---

## Errores comunes en el backend

**Poner demasiada lógica en el frontend.** Open WebUI tiene opciones de configuración tentadoras — system prompts, RAG, tools. Es fácil empezar a construir lógica ahí. El problema: esa configuración es difícil de versionar, difícil de testear, y difícil de mantener. La lógica va en el backend, no en la UI.

**No manejar errores del LLM.** Los LLMs fallan: timeouts, rate limits, respuestas malformadas. Un backend sin manejo de errores convierte cada fallo del modelo en una experiencia rota para el usuario.

**No guardar nada.** El backend es quien decide qué persiste. Si no implementas la capa de guardado, cada conversación desaparece. Todo el valor de la memoria a largo plazo depende de que el backend haga ese trabajo.

---

*← Anterior: [2.2 Frontend](../02-frontend/README.md)*
*→ Siguiente: [2.4 LLMs](../04-llms/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
