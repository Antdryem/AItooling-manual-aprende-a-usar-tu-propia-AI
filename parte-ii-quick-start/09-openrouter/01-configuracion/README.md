# 9.1 Configuración

> Parte III — Modelos · Capítulo 9 · Subtema 9.1

---

OpenRouter es un agregador de APIs de LLMs. En lugar de tener una API key de OpenAI, otra de Anthropic, otra de Google, y gestionar créditos en cuatro lugares distintos — tienes una sola key de OpenRouter que da acceso a todos. La API es compatible con el formato de OpenAI, lo que significa que se integra con cualquier cliente que ya uses sin cambios de código.

---

## Crear la cuenta y obtener la API key

1. Ve a `https://openrouter.ai` y crea una cuenta
2. En el dashboard, ve a **Keys → Create Key**
3. Dale un nombre descriptivo: `aitooling-personal` o `open-webui`
4. Copia la key — empieza con `sk-or-v1-...`
5. Agrega créditos en **Credits → Add Credits** — $5–10 es suficiente para empezar

La key no tiene fecha de expiración por default. Los créditos no vencen.

---

## Conectar OpenRouter a Open WebUI

Esta es la integración principal — todos los modelos de OpenRouter aparecen en el selector de Open WebUI junto a tus modelos locales de Ollama.

Ve a **Admin Panel → Settings → Connections**:

```
OpenAI API
  URL:     https://openrouter.ai/api/v1
  API Key: sk-or-v1-tu-key-aqui
```

Haz clic en verificar (el ícono de check). Si la conexión es exitosa, verás una lista de modelos disponibles. Guarda.

Desde ese momento, el selector de modelos en Open WebUI muestra tanto tus modelos locales de Ollama como todos los modelos disponibles en OpenRouter.

---

## Usar OpenRouter directamente desde código

La API es idéntica a la de OpenAI — solo cambia la `base_url` y la key:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="sk-or-v1-tu-key-aqui",
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4-5",
    messages=[
        {"role": "user", "content": "Explica qué es el KV cache en un LLM"}
    ]
)

print(response.choices[0].message.content)
```

El `model` usa el formato `proveedor/nombre-del-modelo`. La lista completa está en `https://openrouter.ai/models`.

---

## Headers opcionales pero útiles

OpenRouter acepta headers adicionales que ayudan con el debugging y el tracking:

```python
client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="sk-or-v1-tu-key-aqui",
    default_headers={
        # Identifica tu aplicación en el dashboard de OpenRouter
        "HTTP-Referer": "https://tu-app.com",
        "X-Title": "Mi AItooling Personal",
    }
)
```

Con `X-Title` configurado, el dashboard de OpenRouter muestra cuántos tokens consume cada aplicación por separado — útil si tienes varias integraciones con la misma key.

---

## Límites de rate y manejo de errores

OpenRouter tiene rate limits por modelo que varían según el proveedor. Para uso personal, rara vez los alcanzarás. Cuando ocurre, el error es un 429 con un header `Retry-After`.

Manejo básico en Python:

```python
import time
from openai import RateLimitError

def llamar_con_retry(client, modelo, mensajes, max_reintentos=3):
    for intento in range(max_reintentos):
        try:
            return client.chat.completions.create(
                model=modelo,
                messages=mensajes
            )
        except RateLimitError as e:
            if intento == max_reintentos - 1:
                raise
            espera = 2 ** intento  # backoff exponencial: 1s, 2s, 4s
            print(f"Rate limit alcanzado. Esperando {espera}s...")
            time.sleep(espera)
```

---

## Verificar que funciona

```python
# Test rápido de conectividad
client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="sk-or-v1-tu-key-aqui",
)

response = client.chat.completions.create(
    model="meta-llama/llama-3.2-3b-instruct:free",  # modelo gratuito para pruebas
    messages=[{"role": "user", "content": "responde solo: OK"}],
    max_tokens=10
)

print(response.choices[0].message.content)  # Debe imprimir: OK
print(f"Tokens usados: {response.usage.total_tokens}")
```

OpenRouter tiene varios modelos con tier gratuito (limitados en rate). Son útiles para testing pero no para producción.

---

*→ Siguiente: [9.2 Modelos premium](../02-modelos-premium/README.md)*
*↑ Volver al capítulo: [Capítulo 9](../README.md)*
