# 9.3 Routing

> Parte III — Modelos · Capítulo 9 · Subtema 9.3

---

El routing es la lógica que decide qué modelo recibe cada request. OpenRouter tiene routing automático incorporado, pero para AItooling avanzado necesitas entender cómo funciona y cuándo conviene implementar tu propio routing en el backend.

---

## Routing automático de OpenRouter

OpenRouter tiene un modelo especial llamado `auto` que selecciona el mejor modelo disponible para cada request según el prompt y el contexto:

```python
response = client.chat.completions.create(
    model="openrouter/auto",
    messages=[{"role": "user", "content": tu_prompt}]
)
```

`openrouter/auto` evalúa el prompt y elige entre los modelos disponibles considerando capacidad, latencia y precio. Es útil para prototipado, pero para producción preferirás tener control explícito sobre qué modelo se usa en cada situación.

---

## Routing por fallback

OpenRouter soporta fallback entre modelos — si el primero falla (por rate limit, downtime, o error), intenta el siguiente:

```python
response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4-5",
    messages=mensajes,
    extra_body={
        "route": "fallback",
        "models": [
            "anthropic/claude-sonnet-4-5",   # primer intento
            "openai/gpt-4o",                  # fallback 1
            "deepseek/deepseek-chat"           # fallback 2
        ]
    }
)
```

Esto es especialmente útil en automatizaciones donde un fallo del modelo primario no debe detener el proceso completo.

---

## Routing propio en el backend

Para la mayoría de los casos de AItooling, el routing más poderoso es el que tú implementas en tu backend — basado en el tipo de tarea, no solo en el prompt.

```python
from openai import OpenAI
from enum import Enum

class TipoTarea(Enum):
    CONVERSACION_SIMPLE = "conversacion_simple"
    CODING = "coding"
    ANALISIS_LARGO = "analisis_largo"
    DECISION_CRITICA = "decision_critica"
    VISION = "vision"
    VOLUMEN_ALTO = "volumen_alto"

MODELO_POR_TAREA = {
    TipoTarea.CONVERSACION_SIMPLE: "llama3.1:8b",          # local, gratis
    TipoTarea.CODING:              "qwen2.5-coder:7b",      # local, gratis
    TipoTarea.ANALISIS_LARGO:      "anthropic/claude-sonnet-4-5",
    TipoTarea.DECISION_CRITICA:    "anthropic/claude-opus-4-5",
    TipoTarea.VISION:              "openai/gpt-4o",
    TipoTarea.VOLUMEN_ALTO:        "deepseek/deepseek-chat",
}

def get_cliente(tarea: TipoTarea) -> OpenAI:
    modelo = MODELO_POR_TAREA[tarea]

    if modelo.startswith(("llama", "qwen", "deepseek-r1", "nomic")):
        # Modelo local via Ollama
        return OpenAI(
            base_url="http://localhost:11434/v1",
            api_key="ollama"
        ), modelo
    else:
        # Modelo remoto via OpenRouter
        return OpenAI(
            base_url="https://openrouter.ai/api/v1",
            api_key="sk-or-v1-tu-key"
        ), modelo

def completar(tarea: TipoTarea, mensajes: list) -> str:
    cliente, modelo = get_cliente(tarea)
    response = cliente.chat.completions.create(
        model=modelo,
        messages=mensajes
    )
    return response.choices[0].message.content
```

Con este router, el código que llama al modelo no necesita saber si el modelo es local o remoto — solo declara el tipo de tarea.

---

## Routing basado en longitud del contexto

Un patrón útil: usar el modelo local para contextos cortos y escalar a remoto cuando el contexto crece:

```python
def elegir_modelo_por_contexto(mensajes: list, umbral_tokens: int = 4000) -> str:
    # Estimación rápida de tokens (1 palabra ≈ 1.3 tokens)
    total_palabras = sum(
        len(m["content"].split())
        for m in mensajes
        if isinstance(m.get("content"), str)
    )
    tokens_estimados = int(total_palabras * 1.3)

    if tokens_estimados < umbral_tokens:
        return "llama3.1:8b"           # local para contextos cortos
    elif tokens_estimados < 50_000:
        return "anthropic/claude-sonnet-4-5"   # remoto para contextos medios
    else:
        return "google/gemini-pro-1.5"  # el único que maneja 50K+ bien
```

---

## Load balancing entre proveedores

Si usas el mismo modelo de diferentes proveedores (por ejemplo, Llama 3.1 70B está disponible tanto en OpenRouter como directamente en Groq), puedes distribuir la carga para evitar rate limits:

```python
import random

PROVEEDORES_LLAMA70B = [
    "meta-llama/llama-3.1-70b-instruct",          # via OpenRouter
    "groq/llama-3.1-70b-versatile",               # via Groq (más rápido)
]

def elegir_proveedor() -> str:
    return random.choice(PROVEEDORES_LLAMA70B)
```

Esto es útil en automatizaciones de alto volumen donde un solo proveedor podría ser insuficiente.

---

*← Anterior: [9.2 Modelos premium](../02-modelos-premium/README.md)*
*→ Siguiente: [9.4 Costos](../04-costos/README.md)*
*↑ Volver al capítulo: [Capítulo 9](../README.md)*
