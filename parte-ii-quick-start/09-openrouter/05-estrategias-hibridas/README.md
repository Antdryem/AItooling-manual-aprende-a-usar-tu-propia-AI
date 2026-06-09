# 9.5 Estrategias híbridas

> Parte III — Modelos · Capítulo 9 · Subtema 9.5

---

El stack AItooling más eficiente no elige entre local y remoto — usa ambos de manera coordinada. Local para volumen, velocidad y privacidad. Remoto para calidad máxima en tareas que lo justifican. La clave es tener una política clara de cuándo usar cada uno.

---

## El principio: local por default, remoto cuando importa

```
Pregunta antes de cada request:
  ¿Puede un modelo local hacer esto suficientemente bien?
  → Sí: usa Ollama (gratis, privado, rápido)
  → No: ¿cuánto vale la diferencia de calidad?
       → Mucho: usa el mejor modelo remoto disponible
       → Poco: usa DeepSeek-V3 (remoto pero barato)
```

Este árbol de decisión cubre el 95% de los casos. El 5% restante requiere criterio: tareas donde la frontera entre "suficientemente bien" y "necesita el mejor" no es obvia.

---

## Matriz de decisión local vs. remoto

| Tarea | Local | Remoto | Por qué |
|---|---|---|---|
| Exploración y brainstorming | ✅ Llama 3.1 8B | | Iteración rápida, sin costo |
| Drafts iniciales | ✅ Llama 3.1 8B | | El draft se va a revisar de todas formas |
| Coding rutinario | ✅ Qwen2.5-Coder 7B | | Suficiente para boilerplate y funciones simples |
| Coding crítico / producción | | ✅ Claude Sonnet | Menos errores sutiles en lógica compleja |
| RAG sobre tu base de conocimiento | ✅ Llama 3.1 8B | | El contexto compensa el tamaño del modelo |
| Síntesis de documentos largos | | ✅ Claude Sonnet | Coherencia en 3,000+ palabras |
| Automatizaciones de alto volumen | ✅ Ollama | | Costo cero, escala sin límite de rate |
| Análisis de decisiones importantes | | ✅ Claude Opus | Máximo razonamiento para alta responsabilidad |
| Embeddings para RAG | ✅ nomic-embed-text | | No necesitas modelo remoto para esto |
| Tareas con datos sensibles | ✅ Ollama | | Los datos no salen de tu máquina |

---

## Implementación: el cliente unificado

El patrón que unifica local y remoto en tu backend sin duplicar código:

```python
from openai import OpenAI
from dataclasses import dataclass

@dataclass
class ConfigModelo:
    modelo: str
    base_url: str
    api_key: str

MODELOS = {
    # Locales
    "general":    ConfigModelo("llama3.1:8b",       "http://localhost:11434/v1", "ollama"),
    "coding":     ConfigModelo("qwen2.5-coder:7b",  "http://localhost:11434/v1", "ollama"),
    "razonamiento": ConfigModelo("deepseek-r1:8b",  "http://localhost:11434/v1", "ollama"),
    "embeddings": ConfigModelo("nomic-embed-text",  "http://localhost:11434/v1", "ollama"),

    # Remotos
    "calidad":    ConfigModelo("anthropic/claude-sonnet-4-5", "https://openrouter.ai/api/v1", "sk-or-v1-..."),
    "maximo":     ConfigModelo("anthropic/claude-opus-4-5",   "https://openrouter.ai/api/v1", "sk-or-v1-..."),
    "volumen":    ConfigModelo("deepseek/deepseek-chat",      "https://openrouter.ai/api/v1", "sk-or-v1-..."),
    "vision":     ConfigModelo("openai/gpt-4o",               "https://openrouter.ai/api/v1", "sk-or-v1-..."),
}

def completar(tipo: str, mensajes: list, **kwargs) -> str:
    config = MODELOS[tipo]
    cliente = OpenAI(base_url=config.base_url, api_key=config.api_key)
    response = cliente.chat.completions.create(
        model=config.modelo,
        messages=mensajes,
        **kwargs
    )
    return response.choices[0].message.content

# Uso
borrador = completar("general", [{"role": "user", "content": "Dame ideas para..."}])
codigo_final = completar("calidad", [{"role": "user", "content": "Implementa esto en producción..."}])
```

---

## Estrategia de dos pasos: local luego remoto

Para tareas de alta calidad donde el costo importa, un patrón eficiente es usar el modelo local para el trabajo inicial y el remoto solo para la revisión final:

```python
def generar_con_revision(prompt_usuario: str) -> str:
    # Paso 1: borrador con modelo local (gratis y rápido)
    borrador = completar("general", [
        {"role": "system", "content": "Genera un borrador detallado."},
        {"role": "user", "content": prompt_usuario}
    ])

    # Paso 2: revisión y mejora con modelo remoto (caro pero focalizado)
    resultado_final = completar("calidad", [
        {"role": "system", "content": "Eres un editor experto. Mejora este borrador manteniendo las ideas clave pero elevando la calidad de escritura, precisión técnica y claridad."},
        {"role": "user", "content": f"Borrador a mejorar:\n\n{borrador}"}
    ])

    return resultado_final
```

El costo de este patrón es menor que usar el modelo remoto para todo — el paso 2 tiene menos tokens de entrada (el borrador estructurado es más eficiente que el prompt original expandido por el modelo local).

---

## Privacidad: cuándo los datos no pueden salir

Para algunos casos de uso — datos de clientes, información confidencial, código propietario — los datos no pueden enviarse a APIs externas. En esos casos, el modelo local no es una opción de ahorro: es el requerimiento.

```python
def completar_privado(mensajes: list, datos_sensibles: bool = False) -> str:
    if datos_sensibles:
        # Forzar local independientemente de la calidad
        return completar("general", mensajes)
    else:
        # Routing normal según tipo de tarea
        return completar("calidad", mensajes)
```

Si construyes sistemas para otros o para equipos, este flag debería ser explícito en tu arquitectura — no algo que se decide en cada llamada individualmente.

---

## El balance que funciona en la práctica

Después de calibrar el sistema durante algunas semanas, la mayoría de los usuarios de AItooling personal llegan a un balance similar:

```
~80% del volumen de requests → modelos locales (Ollama)
  → conversaciones de exploración
  → drafts iniciales
  → automatizaciones de alto volumen
  → cualquier cosa con datos sensibles

~15% del volumen → DeepSeek-V3 (remoto, barato)
  → cuando el modelo local no alcanza pero tampoco se necesita frontier

~5% del volumen → Claude Sonnet / GPT-4o (frontier)
  → código crítico de producción
  → decisiones importantes
  → documentos finales de alta responsabilidad
```

Con este balance, el costo mensual en APIs remotas rara vez supera $15–20 para uso personal intensivo. Todo lo demás es el costo fijo del hardware local que ya tienes.

---

*← Anterior: [9.4 Costos](../04-costos/README.md)*
*→ Siguiente capítulo: Capítulo 10 — OpenAI*
*↑ Volver al capítulo: [Capítulo 9](../README.md)*
